<p class="eyebrow">Technical note · CMSIS-DAP JTAG probe on the RP2040</p>

# JTAG, from wire to PIO

<p class="deck">The protocol, the 16-state TAP, and how <code>JTAGprobe_smp_pio_std_weact</code> turns <code>DAP_JTAG_Sequence</code> entries into TCK edges on a WeAct RP2040</p>

<p class="byline">Dan Maio · 10 December 2026 · every claim checked against the source in this repository</p>

> This is two explanations in one. The first is **JTAG** (IEEE 1149.1): what the
> four wires do, what the TAP state machine is, and what a scan actually looks
> like on the wire. The second is **how this firmware implements it** using the
> RP2040's **PIO** state machine and its **two Cortex-M0+ cores** — no DMA, no
> target-specific engine, just a 13-instruction bit pump fed by core 1.
>
> Every code snippet is taken from this repository (a few are shortened with
> `...`). The point is to explain *why* each piece exists and *what would break*
> if you removed it.

<div class="pagebreak"></div>

<nav class="toc">
<p class="toc-title">Contents</p>
<ol>
<li><a href="#jtag-in-one-page">JTAG in one page</a></li>
<li><a href="#the-tap-state-machine">The TAP state machine</a></li>
<li><a href="#a-scan-on-the-wire">A scan on the wire</a></li>
<li><a href="#why-a-pio">Why a PIO</a></li>
<li><a href="#the-program-instruction-by-instruction">The program, instruction by instruction</a></li>
<li><a href="#the-word-stream">The word stream</a></li>
<li><a href="#the-cpu-side">The CPU side</a></li>
<li><a href="#from-usb-to-pins">From USB to pins</a></li>
<li><a href="#pins-and-wiring">Pins and wiring</a></li>
<li><a href="#performance-and-limits">Performance and limits</a></li>
<li><a href="#glossary">Glossary</a></li>
<li><a href="#checking-the-claims">Checking the claims</a></li>
<li><a href="#further-reading">Further reading</a></li>
</ol>
<p class="toc-note">Sections 1–3 are the protocol; 4–7 are the RP2040 machinery;
8–10 are this firmware end to end. Section 12 lists every claim that was
checked against the source, plus the details that are easy to get wrong.</p>
</nav>

<div class="stats">
<div class="stat"><span class="stat-num">16</span><span class="stat-lab">TAP states</span></div>
<div class="stat"><span class="stat-num">4</span><span class="stat-lab">PIO cycles per JTAG bit</span></div>
<div class="stat"><span class="stat-num">13</span><span class="stat-lab">PIO instructions</span></div>
<div class="stat"><span class="stat-num">292</span><span class="stat-lab">µs JTAG work per 512-byte packet</span></div>
</div>

<div class="pagebreak"></div>

## JTAG in one page

JTAG (IEEE 1149.1, "Joint Test Action Group") began as *boundary scan*: a way to
test a soldered board without a bed-of-nails fixture. It survived because the
same four wires turned out to be a good **debug port**. Every microcontroller
vendor puts a TAP behind them, and the debugger only has to move that TAP
through the right states.

### The signals

| Signal | Direction at the target | Meaning |
|---|---|---|
| **TCK** | input | Test clock. TMS and TDI are sampled on the **rising edge**. |
| **TMS** | input | Test Mode Select. Chooses the next TAP state on every rising edge. |
| **TDI** | input | Test Data In. Serial data *into* the target, **LSB first**. |
| **TDO** | output | Test Data Out. Serial data *out of* the target, **LSB first**. |
| nTRST *(optional)* | input | Active-low TAP reset. Not required by 1149.1. |
| nRESET *(optional)* | bidirectional | Target system reset. Not part of 1149.1 itself. |

There is no packet, address or handshake beyond the TAP state machine. You move
the state machine with TMS and shift bits through TDI while watching TDO. A JTAG
adapter is, at bottom, a synchronous serial shift-register driver.

### The mental model: IR and DR

Think of the target as having two shift registers:

- the **IR** (Instruction Register) selects *which* data register the next DR
  scan talks to;
- the **DR** (Data Register) is the actual data — an IDCODE, a CPU register, a
  memory-mapped value, a test vector.

A "JTAG operation" is almost always the same primitive: *move the TAP to
Shift-IR or Shift-DR, shift N bits in on TDI, shift N bits out on TDO, move the
state machine back to Idle.* OpenOCD, CMSIS-DAP, boundary scan and CPU debug are
layers of meaning built on top of that one primitive.

### The scan chain

When several devices share TCK/TMS/TDI, TDO is a **daisy chain**: what device 1
shifts out of TDO is what device 2 receives on TDI. The IR and DR of the whole
chain form one long shift register.

![Two TAPs in a daisy chain. TCK and TMS go to every device; TDI enters the first TAP and TDO leaves the last one. A device that is not selected contributes one bypass bit to the DR path and its own IR length to the IR path.](images/scan-chain.svg)

A device you are *not* talking to still advances its state machine — it sees
every TCK and TMS — but its TDI-to-TDO path is one bit (the **BYPASS**
instruction), so it only delays the stream by one clock per device. That is why
the host must know the IR length and the number of bypass bits of every device
in the chain.

`DAP_JTAG_DEV_CNT` is **8** in this firmware (`include/DAP_config.h`): that is
the *maximum* number of devices CMSIS-DAP can be configured for, not the length
of the chain. The actual chain comes from the host's `DAP_JTAG_Configure`
command, and the per-device lengths live in `DAP_Data.jtag_dev`. On a
single-TAP target such as the Raspberry Pi Pico used in the tests, the index is
0 and no bypass clocks are inserted.

## The TAP state machine

The TAP is a 16-state finite state machine. On **every rising edge of TCK**, the
level on **TMS** decides the next state. That is the entire control mechanism:
TMS is a one-bit program counter.

![The IEEE 1149.1 TAP state machine. The DR half (blue) and the IR half (violet) mirror each other; only the four states at the top are shared. Every edge is one TCK rising edge.](images/tap-fsm.svg)

### The transition table

| State | TMS=0 → | TMS=1 → |
|---|---|---|
| Test-Logic-Reset | Run-Test/Idle | Test-Logic-Reset |
| Run-Test/Idle | Run-Test/Idle | Select-DR-Scan |
| Select-DR-Scan | Capture-DR | Select-IR-Scan |
| Capture-DR | Shift-DR | Exit1-DR |
| Shift-DR | Shift-DR | Exit1-DR |
| Exit1-DR | Pause-DR | Update-DR |
| Pause-DR | Pause-DR | Exit2-DR |
| Exit2-DR | Shift-DR | Update-DR |
| Update-DR | Run-Test/Idle | Select-DR-Scan |
| Select-IR-Scan | Capture-IR | Test-Logic-Reset |
| Capture-IR | Shift-IR | Exit1-IR |
| Shift-IR | Shift-IR | Exit1-IR |
| Exit1-IR | Pause-IR | Update-IR |
| Pause-IR | Pause-IR | Exit2-IR |
| Exit2-IR | Shift-IR | Update-IR |
| Update-IR | Run-Test/Idle | Select-DR-Scan |

Two entries are easy to get wrong:

- **Select-IR-Scan with TMS=1 goes to Test-Logic-Reset**, not back to
  Select-DR-Scan. That is the fast way to dump the whole TAP to a known state,
  and it is why holding TMS high for five clocks always resets the TAP.
- **Update-DR with TMS=1 goes to Select-DR-Scan** (and Update-IR likewise), so
  the next scan can start without passing through Idle.

### Reading the table

- **TMS=1 walks toward the exit.** In a `Shift-*` state, holding TMS low keeps
  you shifting forever; raising it for one clock takes you to `Exit1`, and one
  more clock (TMS still high) to `Update`, which latches whatever you shifted
  in. A final TMS=0 returns to `Run-Test/Idle`.
- **`Capture-*` is one clock wide** and is where the target loads the value you
  are about to read (the IDCODE, or a CPU register). You cannot skip it if you
  want a correct capture.
- **`Update-*` is one clock wide** and is where a write you shifted in actually
  takes effect.
- **`Pause-*` exists** so a shift can be stalled in the middle without losing
  the register contents.

### Two sequences that come up constantly

- **Reset:** hold TMS high for five TCK clocks. The TAP walks
  `… → Select-IR → Test-Logic-Reset` and stays there; TMS=0 then reaches
  `Run-Test/Idle`.
- **Read a DR:** from Idle, `TMS = 1, 0, 0` gives
  `Select-DR → Capture-DR → Shift-DR`; shift N bits; the last bit goes in with
  TMS=1 (`Exit1-DR`); then TMS=1 (`Update-DR`) and TMS=0 (`Idle`).

The bit-banging fallback in `src/JTAG_DP.c` spells these paths out literally:
`JTAG_ReadIDCode()` drives TMS/TDI one clock at a time, and `JTAG_IR()` walks
the IR path with `JTAG_CYCLE_TCK()` macros. In normal JTAG operation, however,
OpenOCD does almost all of its work through `DAP_JTAG_Sequence`, which this
firmware streams through the PIO.

## A scan on the wire

### Bit timing

JTAG is synchronous: the target samples **TMS and TDI on the rising edge** of
TCK, and changes **TDO after the falling edge**. In this PIO program each bit is
exactly **four PIO cycles**: two with TCK low, two with TCK high.

1. **TDI changes while TCK is low.** `out pins, 1` runs in the second low cycle,
   so TDI is stable well before the rising edge — the setup time the target's
   1149.1 input needs.
2. **TMS is a level, not a data bit.** One stream entry has a single TMS level
   (header bit 7). The state machine stays in the same direction for the whole
   run of clocks, which is exactly why the host splits a scan into entries of
   equal TMS.
3. **TDO is sampled on the rising edge.** `in pins, 1` runs in the first high
   cycle, at the same moment the target samples TMS/TDI. The target has had the
   two low cycles — half a TCK period — to drive TDO since the previous falling
   edge.

![One entry on the wire. TDI is stable before every rising edge; TDO is sampled by the PIO on the rising edge, half a TCK period after the target changed it.](images/bit-timing.svg)

The PIO cycle mapping is therefore:

| PIO cycle | Instruction | TCK | What happens |
|---|---|---|---|
| 0 | `pull ifempty` | low | Refill the output shift register every 8 bits |
| 1 | `out pins, 1` | low | Drive the next TDI bit |
| 2 | `in pins, 1` | high | Sample TDO; target samples TMS/TDI |
| 3 | `jmp x--, loop` | high | Count down and repeat |

The TCK duty cycle is exactly 50 % while the machine is clocking, because
side-set is attached to every instruction in the loop. If the CPU starves the
TX FIFO, `pull ifempty block` stalls with TCK **low**; if the RX FIFO fills,
`push block` stalls with TCK **high**. Both only stretch the clock — JTAG is
fully static, so a longer low or high phase is legal.

<div class="callout">
<p><strong>The timing trade-off in this build.</strong> Sampling TDO on the
rising edge is the straightforward 1149.1 timing, and it works at the speeds
measured here (10 and 15 MHz). It gives the target only half a TCK period to
drive TDO. At the PIO's arithmetic ceiling of 31.25 MHz that is about 16 ns,
which many targets cannot meet. The 31.25 MHz figure in the divider table is
therefore a <em>ceiling</em>, not a validated target speed. A later variant of
this firmware samples one PIO cycle later, in the cycle that drives the next
falling edge, to give the target nearly a full period; this tree keeps the
earlier, simpler sample point.</p>
</div>

### What a CMSIS-DAP sequence looks like

`DAP_JTAG_Sequence` is the CMSIS-DAP command that carries the TAP path. Its
request is:

```text
count
  entry 0: info, TDI byte 0, ... TDI byte ceil(n/8)-1
  entry 1: info, ...
  ...
```

`info` is one byte:

| Bits | Mask | Meaning |
|---|---|---|
| 5..0 | `0x3F` | TCK count, 1–64 (`0` means 64) |
| 6 | `0x40` | TMS level for the whole entry |
| 7 | `0x80` | Capture TDO for this entry |

The host composes the path. For example, a DR read is five entries: three
clocks to reach Shift-DR, one long entry with the data bits, then two clocks to
Update and Idle. The firmware does not decide any of that; it only clocks what
the entries say.

## Why a PIO

### The bit-banging problem

The obvious way to do JTAG is to toggle GPIOs from a loop:

```c
while (n--) {
    PIN_TDI_OUT(bit);   // set TDI
    PIN_TCK_CLR();      // TCK low
    PIN_DELAY();
    PIN_TCK_SET();      // TCK rising edge: target samples TDI/TMS
    PIN_DELAY();
}
```

On a 125 MHz Cortex-M0+ each iteration is several bus cycles, and the M0+ has
no 64-bit shifter and a slow multi-word barrel shifter. The CPU is also then
unavailable for USB, UART or the next packet. Measured in this project, CPU
bit-banging costs **581 µs** of JTAG work per 512-byte packet at 4 MHz; the PIO
path costs **292 µs** at 10 MHz.

### What the PIO is

The RP2040 has **two PIO blocks** (PIO0, PIO1). Each block has **four state
machines** and one **32-instruction program memory shared by those four**
(each machine has its own instruction pointer, wrap target and clock divider,
so the four can run different programs or different parts of the same one). A
state machine is a small deterministic coprocessor:

- it executes 16-bit instructions from that shared program memory;
- it has its own **clock divider** (16.8 fixed point), so its cycle need not be
  the system clock;
- it has **TX and RX FIFOs**, four 32-bit entries each, that the CPU can read
  and write independently;
- it moves data between pins, FIFOs and its registers (`OSR`, `ISR`, `X`, `Y`,
  `P`) with **autopull/autopush** — hardware that refills the OSR from the TX
  FIFO and pushes the ISR to the RX FIFO.

The crucial property: **a PIO state machine runs at a constant rate,
independent of the CPU.** Once its program is loaded and its FIFOs are fed, it
clocks TCK/TMS/TDI/TDO without the M0+ doing anything. That is what lets the
probe reach the PIO's maximum TCK while core 0 is still serving USB.

### Mapping JTAG onto PIO resources

The PIO has four ways to touch a pin, and `src/jtag.pio` uses one of each:

| JTAG signal | PIO mechanism | Instruction |
|---|---|---|
| TCK | **side-set** | `side 0` / `side 1` on every instruction |
| TDI | **OUT** pins | `out pins, 1` |
| TMS | **SET** pins | `set pins, 0/1` |
| TDO | **IN** pins | `in pins, 1` |

Side-set is the clever one: it drives a pin level *along with* every
instruction, without consuming an `out` or `set` slot. That is how TCK gets its
precise 50 % duty cycle — every instruction in the loop carries `side 0` or
`side 1`, so the clock is never left to chance.

## The program, instruction by instruction

Here is the whole program (`src/jtag.pio`): the comment block at the top — the
design document for the stream protocol and the shift configuration — then the
thirteen instructions.

```asm
.program jtag_tdo
.side_set 1

; Pin assignments:
; - TCK: side-set pin 0 (GPIO 2), default HIGH
; - TDI: OUT pin 0 (GPIO 6)
; - TMS: SET pin 0 (GPIO 3)
; - TDO: IN pin 0 (GPIO 7)
;
; Autopull: DISABLED; pull threshold 8, shift_right: true (LSB first).
; Autopush: enabled, threshold: 8, shift_right: true (LSB first).
;
; Stream protocol, one DAP_JTAG_Sequence entry after the other:
; 1. Header word: bits 0..6 = TCK count - 1 (0..63), bit 7 = TMS level
; 2. ceil(count / 8) TDI data bytes (LSB first), one per TX FIFO word
; 3. RX FIFO: count / 8 + 1 words per entry: the full TDO bytes, then one
;    word with the last r = count % 8 bits (empty when r = 0)

.wrap_target
    pull block          side 1      ; Header, hold TCK high
    out x, 7            side 1      ; X = TCK count - 1
    out y, 1            side 1      ; Y = TMS level
    jmp !y tms_low      side 1
    set pins, 1         side 1      ; TMS high while TCK is high
    jmp bits            side 1
tms_low:
    set pins, 0         side 1      ; TMS low while TCK is high
bits:
    out null, 32        side 1      ; Empty the OSR, so the first pull fetches TDI

loop:
    pull ifempty block  side 0      ; Next TDI byte every 8 bits, TCK low
    out pins, 1         side 0      ; Shift 1 bit to TDI (2 cycles low)
    in pins, 1          side 1      ; Sample 1 bit from TDO, TCK high
    jmp x--, loop       side 1      ; Decrement X and loop (2 cycles high)

    push block          side 1      ; Push the partial (or empty) last word
.wrap
```

### The header path

1. `pull block` fetches the **header** word into the OSR. If the FIFO is empty,
   the machine waits with TCK high.
2. `out x, 7`, `out y, 1` shift out 7 bits into `X` (the count) and 1 bit into
   `Y` (TMS). After these two instructions the OSR still holds 24 unused bits.
3. `out null, 32` discards the rest of the header, so the OSR is empty and the
   next `pull ifempty` will fetch TDI data rather than shifting header padding
   out as data.
4. `jmp !y` and `set pins` choose the TMS level. Both paths then fall into
   `bits:` with TMS already stable and TCK high.

### The bit loop

Each iteration:

- `pull ifempty block` refills the OSR when the output shift counter reaches the
  threshold of 8 bits, i.e. once per TDI byte. With autopull **off**, this
  explicit pull is what prevents the header, or the next entry's header, from
  being prefetched as TDI data.
- `out pins, 1` shifts one bit to TDI. It runs in the second low cycle, so TDI
  is stable before the rising edge.
- `in pins, 1` samples TDO and raises TCK.
- `jmp x--, loop` keeps TCK high for the second high cycle and repeats until
  `X` underflows.

After the last bit, `push block` pushes the ISR. A full byte has already been
pushed by autopush, so this final push carries the last 0–7 bits (or an empty
word when the count is a multiple of 8). It blocks if the RX FIFO is full
rather than dropping the word.

### Cycle budget

An entry of `n` TCK clocks costs:

| Part | TMS=0 | TMS=1 |
|---|---:|---:|
| Header (pull, out×2, jmp, set, out null) | 6 | 7 |
| Bit loop (`4n`) | `4n` | `4n` |
| Final `push block` | 1 | 1 |
| **Total PIO cycles** | **`4n + 7`** | **`4n + 8`** |

All the header and push cycles run with TCK high. Since there is no TCK edge in
that window, the TAP does not advance: it is a gap in the clock, not extra
clocks. At 10 MHz a 7–8 cycle gap is 175–200 ns; for a 64-clock entry it is
about 3 %, but for the short 1–4 clock runs that make up a TAP path it is a
real part of the cost.

<div class="callout">
<p><strong>What the PIO does not do.</strong> The state machine never decides
<em>which</em> JTAG state to enter. That is the CPU's job, encoded in the header
words and TMS bits. The PIO is a bit pump: it turns a stream of words into a
precise TCK/TMS/TDI/TDO waveform. The corollary is worth remembering when
reading the C code: the PIO has no idea what an "IR scan" is. It only knows
"12 clocks with TMS high, then 8 with TMS low, …", and the host composes those
runs into a valid 1149.1 path.</p>
</div>

## The word stream

The state machine does not know about JTAG entries. It knows a stream of 32-bit
words, and the CPU is responsible for turning CMSIS-DAP requests into that
stream and back.

![The TX and RX word streams for one entry, and the header word's bit fields. The example uses 12 clocks and TMS=1, so TX has a header plus two TDI bytes and RX has one full TDO byte plus one partial word.](images/word-stream.svg)

### TX words, per entry

```text
[ header ]  [ TDI byte 0 ]  [ TDI byte 1 ] ...
```

- `header` = `(count - 1) | (TMS ? 0x80 : 0)` — bits 0..6 are the TCK count
  minus one (0..63, so 1..64 clocks), bit 7 is the TMS level for the whole
  entry. `entry_header()` builds it from the CMSIS-DAP info byte: count is
  `info & 0x3F` (0 means 64) and TMS is `info & 0x40`, moved from bit 6 to
  bit 7. The TDO-capture flag is not part of the header.
- then `ceil(count / 8)` TDI words. Each FIFO word carries **one byte** in its
  low 8 bits, LSB first; the upper 24 bits are ignored by `out pins, 1`.

### RX words, per entry

```text
[ TDO byte 0 ] ... [ TDO byte k ] [ partial last word ]
```

- `count / 8` full TDO bytes, the first bit in bit 24 of the RX word;
- then one word holding the last `r = count % 8` bits in bits `31..32-r`
  (an empty word when `r = 0`).

Because the ISR shifts right, a full byte arrives in bits **31..24** of the RX
word; `pio_jtag_sequences()` extracts it with `(uint8_t)(val >> 24)`. A final
partial word of `r` bits sits in bits **31..32-r**, so the CPU extracts it with
`(uint8_t)(val >> (32 - r))`.

The odd-looking "empty last word" falls out of the hardware: autopush fires as
soon as the 8th bit lands in the ISR, so the final `push block` then pushes an
empty ISR. The receiver must always consume `count/8 + 1` words, or the extra
word would desynchronise the next entry. When the entry has no TDO capture
flag, the CPU still pops and discards the words to stay in step.

### Why one byte per FIFO word

`pull ifempty` refills the OSR every eight bits, so the program consumes one
32-bit FIFO word for every TDI byte. Packing four bytes into a word would save
FIFO traffic, but would also require the CPU to repack the CMSIS-DAP request
and handle entries whose length is not a multiple of 32. The current format is
simpler, and the FIFO is not the bottleneck at the measured speeds.

## The CPU side

`DAP_JTAG_Sequence()` (`src/DAP.c`) hands a whole command to
`pio_jtag_sequences()` when the PIO is enabled. Two independent cursors walk the
same request in a single loop:

```text
while entries or bytes remain on either side:
    TX cursor:  if TX FIFO not full:
                    send the next TDI byte of the current entry, or
                    the next entry's header (and compute its byte count)
    RX cursor:  if no RX words outstanding: parse the next entry's info byte
                    -> words = n/8 + 1, rem = n%8, capture = info & TDO
                if RX FIFO not empty:
                    pop a word; if capture:
                        full-byte word -> *out++ = word >> 24
                        last word      -> *out++ = word >> (32 - rem)  (if rem)
    return (request bytes consumed << 16) | response bytes written
```

The TX cursor runs ahead by up to the FIFO depth, so the PIO always has the
next header or data byte queued; the CPU never waits for an entry to finish.
The single-entry wrapper `pio_jtag_sequence()` packs one entry into a small
buffer and calls the same routine.

### No DMA in this tree

There is **no DMA** in `src/pio_jtag.c`, `src/jtag.pio` or `include/pio_jtag.h`.
Core 1 runs `pio_jtag_sequences()` in a busy loop, checking the FIFO flags and
moving one word at a time. That is enough: the FIFOs are four words deep, the
PIO stalls harmlessly when it starves, and the measured result is still about
twice as fast as CPU bit-banging.

A DMA engine would let the CPU build the next batch while the PIO clocks the
current one, and a later variant of this firmware uses exactly that for bulk
memory access. In this generic `DAP_JTAG_Sequence` path the entries are short
and the request changes every packet, so batching would add complexity without
removing the dominant cost, which is the USB/PC round trip.

## From USB to pins

Putting it all together, one OpenOCD memory read travels through these layers:

![A CMSIS-DAP request from the host to the target's TAP, through both cores, the two lock-free rings, the PIO state machine and the four GPIOs.](images/signal-path.svg)

### The packet path

CMSIS-DAP v2 runs over bulk endpoints:

- `DAP_PACKET_SIZE` is **512** bytes (`DAP_PACKET_COUNT` is 4). A full-speed USB
  packet is 64 bytes, so one DAP packet arrives as up to eight USB transfers.
- `tusb_edpt_handler.c` re-arms the OUT endpoint after each 64-byte packet. A
  request can be exactly 64 bytes, so the driver cannot just wait for a short
  packet; `dap_req_len()` walks the CMSIS-DAP command headers to find where the
  request ends.
- Requests and responses cross between the cores through two 4-slot SPSC rings
  (`USBRequestBuffer`, `USBResponseBuffer`), with `__dmb()` between the payload
  and the index write. No mutex is taken on the fast path.
- On IN, a response whose length is a non-zero multiple of 64 and shorter than
  512 is followed by a ZLP, because the host reads up to 512 bytes.

### The two cores

From `src/main.c`:

- **Core 0** runs the `TUD` thread (tinyusb) and the `UART` thread (the CDC↔UART
  bridge). The UART thread has **higher** priority so characters are not lost.
- **Core 1** runs the `DAP` thread, which does nothing but execute DAP commands.

The priorities are explicit: `UART_TASK_PRIO` is `os_thread_priority_high`,
`TUD_TASK_PRIO` is `os_thread_priority_above_normal`, `DAP_TASK_PRIO` is
`os_thread_priority_normal`. Core 1 runs nothing else, which is why the DAP
thread is allowed to spin for up to 2 ms waiting for the next packet
(`DAP_SPIN_US`) before it blocks on a semaphore. During a transfer the next
packet arrives well inside that window, so the thread never pays for a sleep,
an IPI and two context switches.

This split keeps the UART alive during long JTAG bursts and lets the JTAG work
overlap USB handling. It is a deliberate design choice, not an accident.

### The two JTAG paths

The firmware has **two** ways to clock JTAG, and it is worth being clear about
which is which:

| Path | Used by | How the FIFOs are fed | Code |
|---|---|---|---|
| **PIO** | `DAP_JTAG_Sequence` (OpenOCD's everyday scans) | core 1 busy-loop | `pio_jtag_sequences()` |
| **SIO bit-bang** | `DAP_Transfer`, `DAP_TransferBlock`, `DAP_WriteABORT`, `DAP_JTAG_IDCODE`, `DAP_SWJ_Sequence`, `DAP_SWJ_Pins` | CPU per-bit loop | `JTAG_DP.c`, `SW_DP.c` |

Only `DAP_JTAG_Sequence` uses the PIO. The other JTAG commands still run the ARM
bit-bang code, which writes the pins through SIO. Instead of adding a check to
every per-bit pin macro (which SWD would pay for on every bit), the hand-over
happens once per command.

### Sharing the pins with the bit-bang paths

- **PIO → SIO:** `PIN_TCK_TDI_TO_SIO()` (`include/DAP_config.h`) is called at
  the entry of `JTAG_IR()`, `JTAG_Transfer()`, `JTAG_ReadIDCode()`,
  `JTAG_WriteAbort()`, `DAP_SWJ_Sequence()` and, when it selects TCK/TMS/TDI,
  `DAP_SWJ_Pins()`. It calls `pio_jtag_pins_to_sio()`, which reads the current
  levels with `gpio_get_all()`, loads them into the SIO output latch, sets the
  SIO direction to output and only then switches the function mux to SIO.
  Between commands the PIO is stalled on `pull block` with TCK high, so the
  levels are well defined and nothing glitches.
- **SIO → PIO:** `pio_jtag_sequences()` begins with `pio_jtag_pins_to_pio()`,
  which switches the mux back (`pio_gpio_init`). The PIO's side-set still holds
  TCK high, as the bit-bang code leaves it; TMS and TDI are rewritten by the
  next header and data bit before they matter.
- `g_pio_jtag.pins_pio` records the current owner, so both directions are
  no-ops when nothing changes.

nTRST and nRESET always stay on SIO.

### Lifecycle

| Event | Function | Effect |
|---|---|---|
| `DAP_Connect(JTAG)` | `pio_jtag_init(g_pio_jtag.clock_hz)` | Claims an SM, loads the program, configures pins/shifts/divider, enables the SM. If already enabled, only updates the divider |
| `DAP_SWJ_Clock` | `pio_jtag_set_clock()` | New divider (stored even when the PIO is off) |
| `DAP_Connect(SWD)` / `DAP_Disconnect` | `pio_jtag_deinit()` | Disables the SM, removes the program, unclaims it, returns TCK/TDI/TDO/TMS to SIO high-Z |

If no state machine or no instruction memory is free, `pio_jtag_init()` returns
false, `pio_jtag_is_enabled()` stays false, and `DAP_JTAG_Sequence` falls back
to the original per-entry bit-bang loop.

### PIO initialization

`pio_jtag_init()` (`src/pio_jtag.c`) does the pin and shift setup:

```c
sm_config_set_out_pins(&c, g_pio_jtag.pin_tdi, 1);
sm_config_set_set_pins(&c, g_pio_jtag.pin_tms, 1);
sm_config_set_in_pins(&c, g_pio_jtag.pin_tdo);
sm_config_set_sideset_pins(&c, g_pio_jtag.pin_tck);

// LSB first for CMSIS-DAP. TDI: no autopull, threshold 8;
// TDO: 8-bit autopush.
sm_config_set_out_shift(&c, true, false, 8);
sm_config_set_in_shift(&c, true, true, 8);

float div = (float)clock_get_hz(clk_sys) / (4.0f * (float)clock_hz);
if (div < 1.0f) div = 1.0f;
if (div > 65535.0f) div = 65535.0f;
sm_config_set_clkdiv(&c, div);
```

The initial pin levels are TCK, TDI and TMS **high**; TDO is an input with a
pull-up and its input synchroniser bypassed:

```c
uint32_t outs = (1u << pin_tck) | (1u << pin_tdi) | (1u << pin_tms);
pio_sm_set_pins_with_mask(pio, sm, outs, outs);
pio_sm_set_pindirs_with_mask(pio, sm, outs, outs | (1u << pin_tdo));

gpio_init(pin_tdo);
gpio_set_dir(pin_tdo, GPIO_IN);
gpio_pull_up(pin_tdo);
hw_set_bits(&pio->input_sync_bypass, 1u << pin_tdo);
```

nTRST is driven high, and nRESET is left as an input with a pull-up (the
open-drain released state).

## Pins and wiring

![The WeAct RP2040, the standard 10-pin header and a target TAP. The header is Pico pins 1–10 in order, so the same 10-way ribbon used with a Pico reaches every signal.](images/pinout.svg)

| Header pin | RP2040 GPIO | Signal | Direction | Role |
|---:|---:|---|---|---|
| 1 | GP0 | nTRST | output, held high | JTAG TAP reset (optional) |
| 2 | GP1 | nRESET | open-drain | target system reset |
| 3 | GND | GND | — | ground |
| 4 | GP2 | TCK / SWCLK | output | PIO side-set 0 |
| 5 | GP3 | TMS / SWDIO | output | PIO SET 0 / SIO in SWD |
| 6 | GP4 | UART TX | output | `uart1`, CDC bridge |
| 7 | GP5 | UART RX | input | `uart1`, CDC bridge |
| 8 | GND | GND | — | ground |
| 9 | GP6 | TDI | output | PIO OUT 0 |
| 10 | GP7 | TDO | input | PIO IN 0, pull-up |

The pin numbers are defined once in `include/DAP_config.h`
(`PROBE_PIN_SWCLK_TCK`, `PROBE_PIN_SWDIO_TMS`, `PROBE_PIN_TDI`,
`PROBE_PIN_TDO`, `PROBE_PIN_nTRST`, `PROBE_PIN_nRESET`) and used by both the SIO
helpers and the PIO configuration (`g_pio_jtag`). `include/DAP.h` repeats the
same GPIO numbers as `DAP_SWJ_*`, because the `DAP_SWJ_Pins` command uses those
bit positions.

### Two source quirks worth knowing

- **nTRST is not driven by `DAP_SWJ_Pins`.** `PIN_nTRST_OUT()` is a no-op and
  `PIN_nTRST_IN()` returns 0 in this build (`include/DAP_config.h`). GP0 is
  UART0 TX, and the SDK's stdio UART holds it high from boot; that idle level is
  what keeps nTRST released. `pio_jtag_init()` and `DAP_SETUP()` also drive GP0
  high explicitly. If you need real nTRST control, you must give up the UART0
  TX debug console on GP0.
- **nRESET is emulated open-drain.** `PIN_nRESET_OUT(0)` clears the output latch
  and switches GP1 to output (drive low); `PIN_nRESET_OUT(1)` switches GP1 back
  to input with a pull-up (release). There is no push-pull high drive.

The status LED (GP25 on both the Pico and the WeAct board) is on all the time
and blinks at 10 Hz while TCK/SWCLK is in use. `src/led.c` stamps
`led_tck_last_us` from the DAP thread and toggles the LED from a 50 ms timer
interrupt on core 0.

## Performance and limits

### Measured results

Figures from `README.md`, measured on a Raspberry Pi 4 B target over JTAG with
OpenOCD, 512-byte DAP packets, `smp_mem_test` with `SEMI_PRINTS=1`:

| Probe firmware | `adapter speed` | `load_image` (74,888 B) | JTAG work per packet | Whole test |
|---|---:|---:|---:|---:|
| CPU bit-banging | 4000 | 1,528 ms (49.0 KB/s) | 581 µs | 308.1 s |
| PIO, TMS via SIO, wait per entry | 10000 | 1,578 ms | 621 µs | 315.3 s |
| **PIO, TMS in the stream (this build)** | **10000** | **1,286 ms (58.2 KB/s)** | **292 µs** | **291.5 s** |
| PIO, TMS in the stream | 15000 | 1,287 ms | 291 µs | 285.1 s |

All runs pass. *JTAG work per packet* is the probe's `DAP_ExecuteCommand()`
time, read from its packet counters with the DAP vendor command `0x80`.

The two lessons:

- **Streaming the entries halves the JTAG work** (581 → 292 µs per packet at
  10 MHz). The CPU no longer touches a pin between entries; the PIO takes TMS
  from each header and runs entry after entry.
- **15 MHz loads exactly as fast as 10 MHz** (1,287 ms, 291 µs per packet). The
  TCK clock is no longer the limit; most likely core 1, which feeds the FIFOs
  one byte per word and sorts the replies, is. The whole test took 285.1 s
  against 291.5 s, within the ~8 s spread seen between identical runs.

Two later `smp_mem` runs against a 15 MHz PIO build:

| Test | Loaded bytes | `load_image` | JTAG work per packet | Whole test |
|---|---:|---:|---:|---:|
| smp_mem_test | 75,208 | **1,273 ms (59.1 KB/s)** | 291 µs | **282.9 s, PASS** |
| smp_mem_inter_test | 81,048 | **1,399 ms (57.9 KB/s)** | 291 µs | **537.4 s, PASS** |

### TCK frequency

While it is clocking, every JTAG bit is **4 PIO cycles**, so

`f_TCK = f_sys / (4 × div)`

`pio_jtag_set_clock()` computes the divider from the actual `clk_sys` and clamps
it to 1…65535:

| `adapter speed` | div (125 MHz) | Actual TCK | Notes |
|---:|---:|---|---|
| 1,000 kHz | 31.25 | 1 MHz average | fractional divider |
| 4,000 kHz | 7.8125 | 4 MHz average | fractional |
| 10,000 kHz | 3.125 | 10 MHz average | fractional; measured |
| 15,000 kHz | 2.083 | 15 MHz average | fractional; measured |
| 15,625 kHz | 2 | 15.625 MHz | exact |
| 31,250 kHz | 1 | 31.25 MHz | arithmetic ceiling; not validated |

The RP2040 divider is 16.8 fixed point: a non-integer value produces the
requested *average* frequency, with individual PIO cycles (and so TCK
half-periods) differing by one system clock. That jitter is harmless for JTAG,
but it can upset a target with marginal timing.

### Where the rest of the time goes

A load cycle per packet at 10 MHz is about **1,450 µs**, of which the probe's
JTAG work is **292 µs**. The remaining ≈ 1,150 µs is mostly receiving the
512-byte request as eight 64-byte USB packets and the PC's turnaround. With
`SEMI_PRINTS=1` the whole test is dominated by OpenOCD reading each semihosted
string byte by byte (~0.9 s per line). The probe is no longer the bottleneck;
the USB/PC round trip is.

### What is not implemented here

- **No DMA.** Core 1 feeds the PIO FIFOs in a busy loop. This is simple and
  correct, and it is fast enough for the generic sequence path.
- **No target-specific engine.** This is a CMSIS-DAP probe: it clocks JTAG and
  SWD, not a vendor debug protocol.
- **No SWO.** `SWO_UART` and `SWO_MANCHESTER` are 0; the CDC-ACM bridge is the
  only serial path.
- **SWD does not use the PIO.** `PORT_SWD_SETUP()` calls `pio_jtag_deinit()` and
  drives SWCLK/SWDIO through SIO.

## Glossary

<div class="longtable">

| Term | Meaning |
|---|---|
| **JTAG / IEEE 1149.1** | The standard test/access port protocol (TCK, TMS, TDI, TDO). |
| **TAP** | Test Access Port: the 16-state FSM driven by TMS on each TCK rising edge. |
| **IR / DR** | Instruction Register / Data Register: the two shift registers you scan. |
| **BYPASS** | The one-bit DR of a device that is not selected; it delays the chain by one clock. |
| **IDCODE** | The 32-bit identification register most TAPs load in Capture-DR after reset. |
| **PIO** | RP2040 Programmable I/O: 8 state machines in 2 blocks, running tiny programs against the GPIOs. |
| **SM** | PIO State Machine. |
| **OSR / ISR** | Output / Input Shift Register inside a PIO SM. |
| **Autopull / autopush** | Hardware that refills the OSR from the TX FIFO / pushes the ISR to the RX FIFO automatically. |
| **Side-set** | A pin level driven along with every PIO instruction (used for TCK here). |
| **DREQ** | Dynamic request: the signal a DMA channel waits on before moving a word (not used here). |
| **DAP** | ARM Debug Access Port; CMSIS-DAP is the USB protocol that tunnels it. |
| **CMSIS-DAP v2** | The bulk-endpoint variant of CMSIS-DAP; 512-byte packets in this firmware. |
| **SIO** | RP2040's single-cycle GPIO block, used by the CPU bit-bang paths. |
| **SPSC ring** | Single-producer/single-consumer ring buffer; one writer per index, no lock. |
| **ZLP** | Zero-length packet, used to end an IN transfer whose length is a multiple of 64. |
| **µOS++ III SMP** | The dual-core RTOS this firmware runs on. |

</div>

## Checking the claims

This document was written by reading the firmware, not by trusting the previous
revision. The table below lists what was checked and where the evidence lives,
so a future reader can re-run the audit.

### Verified against the source

<div class="longtable">

| Claim | Evidence |
|---|---|
| Pin numbers and directions | `include/DAP_config.h`, `PROBE_PIN_*`; `pio_jtag_init()` |
| SWD and JTAG both available; default port is SWD | `DAP_SWD 1`, `DAP_JTAG 1`, `DAP_DEFAULT_PORT 1` |
| `DAP_JTAG_DEV_CNT` is a maximum, not the chain length | `include/DAP_config.h`; `DAP_JTAG_Configure()` |
| 512-byte DAP packets, 4 slots, 64-byte USB packets | `DAP_PACKET_SIZE`, `DAP_PACKET_COUNT`, `DAP_EP_SIZE` |
| 13-instruction PIO program | `src/jtag.pio`; `pio_add_program()` |
| 4 PIO cycles per bit, 50 % duty | loop: `pull`/`out` with `side 0`, `in`/`jmp` with `side 1` |
| 4n+7 / 4n+8 PIO cycles per entry | instruction count of the header, loop and `push` path |
| TDO sampled on the rising edge | `in pins, 1 side 1`; `src/jtag.pio` comment |
| One TDI byte per TX FIFO word | `pio_jtag_sequences()`; `pull ifempty` threshold 8 |
| RX word count is n/8+1, byte in bits 31..24 | `pio_jtag_sequences()`; autopush threshold 8 |
| TDO capture flag stays on the CPU | `pio_jtag_sequences()` reads `info & JTAG_SEQUENCE_TDO` |
| Two mirror-image cursors, no per-entry wait | `pio_jtag_sequences()` |
| No DMA in this tree | `src/pio_jtag.c`, `src/jtag.pio`, `include/pio_jtag.h` |
| PIO only for `DAP_JTAG_Sequence` | `DAP_JTAG_Sequence()` hook; `PIN_TCK_TDI_TO_SIO()` callers |
| Core placement and priorities | `src/main.c`, `UART_TASK_PRIO` / `TUD_TASK_PRIO` / `DAP_TASK_PRIO` |
| Lock-free 4-slot rings, `__dmb()` before publish | `src/tusb_edpt_handler.c` |
| 2 ms spin before sleeping | `DAP_SPIN_US`, `USB_SPIN_US` |
| Performance numbers | `README.md` table, measured with vendor `0x80` |
| 31.25 MHz is the divider ceiling | `div = clk_sys / (4 × clock)`, clamped at 1.0 |

</div>

### Details that are easy to get wrong

- **The default port is SWD, not JTAG.** `DAP_DEFAULT_PORT` is `1`
  (`DAP_PORT_SWD`). OpenOCD selects JTAG explicitly with `DAP_Connect(2)`, and
  that is what calls `pio_jtag_init()`.
- **`DAP_JTAG_DEV_CNT` is not the chain length.** It is the maximum number of
  devices CMSIS-DAP can be told about (8 here); `DAP_JTAG_Configure` supplies
  the actual number and the per-device IR lengths.
- **TDO is sampled at the rising edge in this build.** It is not the later
  "sample at the end of the high phase" variant used by the derived
  `pico-d1-probe` firmware. The 31.25 MHz number is the PIO's arithmetic
  ceiling, not a validated speed for this sampling point.
- **`PIN_nTRST_OUT()` is a no-op.** GP0 is UART0 TX; nTRST is held high by the
  UART idle level and by explicit `gpio_put()` calls at setup, not by the
  CMSIS-DAP pin command.
- **`DAP_SWJ_Sequence` takes the pins back to SIO.** Even though it can clock
  JTAG, it is not the PIO path; it calls `PIN_TCK_TDI_TO_SIO()` and bit-bangs.
- **`pull ifempty` is explicit, autopull is off.** With autopull on, the unused
  24 bits of the header would be shifted out as TDI data and the next entry's
  header could be prefetched as data. `out null, 32` empties the OSR so the
  first `pull ifempty` fetches a real data word.
- **The per-entry gap is not extra TCK clocks.** The header and `push` run with
  TCK high, so the TAP does not advance; they only stretch the clock.
- **The PIO program memory is shared per block.** It is 32 instructions for the
  four state machines of a block, not 32 per state machine. Each SM has its own
  pointer, wrap and divider.

## Further reading

- `src/jtag.pio` — the 13-instruction program and its stream protocol comment.
- `src/pio_jtag.c` — init, pin ownership, the CPU-fed sequence path and the
  single-entry wrapper.
- `include/pio_jtag.h` — the driver interface and the `pio_jtag_t` state.
- `src/DAP.c` — `DAP_JTAG_Sequence()` and the rest of the CMSIS-DAP command
  processing.
- `src/JTAG_DP.c` — the bit-banging fallback and the JTAG state paths.
- `src/SW_DP.c` — the SWD path, which does not use the PIO.
- `src/tusb_edpt_handler.c` — the 512-byte packet path and the two SPSC rings.
- `src/main.c` — the thread placement and priorities.
- `include/DAP_config.h` — pins, packet size, clock and the PIO hand-over hook.
- `ARCHITECTURE_AND_IMPLEMENTATION.md` — the broader architecture, including
  the USB, UART, LED and performance details.
- `PERFORMANCE_ANALYSIS_AND_OPTIMIZATION.md` — every measurement and the
  packet-timing counters.
- `README.md` — wiring, build instructions and the measured throughput tables.
