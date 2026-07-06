# PulseGenerator / DMA core survey

Date: 2026-07-06
HEAD SHA: beb9748547

Scope: DMA and pulse-generation core of micropython-rp2-smartStepper, in
service of a closed-loop control roadmap. Files surveyed in depth:
`smartstepper/pulseGenerator.py`, `smartstepper/smartStepper.py`.

---

## 1. How the (freq, n_pulses) profile is encoded and driven

### 1.1 Word array encoding (`_buildSequence`, pulseGenerator.py:143-156)

A profile is a Python list of `(freq, nbPulses)` tuples. `_buildSequence`
(decorated `@micropython.native`) converts it into a flat `array.array("I")`
of 32-bit words:

- Allocation: `array.array("I", bytearray(len(points) * 8 + 8))`
  (pulseGenerator.py:148) — 2 words per point plus one extra 8-byte
  (2-word) pad that becomes the end-of-sequence sentinel.
- For each point:
  - `sequence[i]   = round(SM_FREQ / freq / 2)` → the **pulseLength**
    (half-period in SM clock ticks; `SM_FREQ = 10_000_000`, line 11).
  - `sequence[i+1] = nbPulses - 1` → pulse count minus one (the PIO uses
    `jmp(y_dec,...)` which runs one extra time).
- Segments with `nbPulses < 1` are skipped (pulseGenerator.py:151) to avoid
  a `0-1 = 0xFFFFFFFF` underflow that would command 2^32 steps.
- The trailing pad words stay 0. A pulseLength of 0 is the sentinel the PIO
  detects (`jmp(not_y, "top")`, PIO instr 7) as end-of-sequence.

So the encoded stream is: `[len0, n0-1, len1, n1-1, ..., 0, 0]`.

### 1.2 PIO program (`_pioCode`, pulseGenerator.py:58-100)

One SM per axis, SM 0-3 on PIO0. Sideset drives the step pin. Per segment
the SM pulls pulseLength then nbPulses from the TX FIFO, echoes pulseLength
back into the RX FIFO + raises an IRQ (instr 2-4) so the ARM side can read
the current speed, then emits `nbPulses` square pulses at `pulseLength`
half-period. A pulled pulseLength of 0 (with Y==0) routes back to `top`
(instr 7) = end of sequence.

### 1.3 DMA configuration (`_configureDMA`, pulseGenerator.py:158-178)

- `pack_ctrl(size=2, inc_read=True, inc_write=False, treq_sel=_PIO0_TX_DREQ[smNum])`.
  - `size=2` → 32-bit word transfers.
  - `inc_read=True` → walk through the source array.
  - `inc_write=False` → always write the same TX FIFO address.
  - `treq_sel` = PIO0 TX DREQ 0-3 (line 21) → paced by FIFO space.
- `config(read=sequence, write=_PIO0_TXF_ADDR[smNum], count=len(sequence),
  ctrl=ctrl, trigger=False)`.
  - TX FIFO addresses are hard-coded per SM: `0x50200010 + 4*n`
    (`_PIO0_TXF_ADDR`, line 25).
  - `count=len(sequence)` is the total word count including the sentinel pad.

### 1.4 GC pinning (`_sequence`)

`_configureDMA` stores `self._sequence = sequence` (pulseGenerator.py:165)
purely to keep the array alive: DMA reads it by physical address via the
buffer protocol, and MicroPython GC has no knowledge of that reference, so
without the attribute the array could be collected/moved mid-transfer.

### 1.5 `_num` / `_smNum`

`PulseGenerator._num` (class var, line 36, starts at -1) is bumped in
`__init__` (line 40) to allocate the next SM index (0-3, capped at line 41).
`self._smNum` (line 45) captures that per-instance at construction time,
because the class var keeps changing as more instances are created. `_smNum`
indexes the DREQ tuple, the TX FIFO address tuple, and the SHIFTCTRL XOR
offset used by `stop()`. Note the DMA channel itself is claimed independently
from the MicroPython pool (`rp2.DMA()`, line 49) and is unrelated to `_smNum`.

### 1.6 Handoff variants

- `start` (217-223): stop DMA, build sequence, configure + trigger.
- `prepare` (204-215): stop DMA, build + configure, no trigger — for
  multi-axis simultaneous `trigger_channels()` (line 194-202, single AHB
  write to `DMA_MULTI_CHAN_TRIGGER` 0x50000430).
- `update` (225-241): `dma.active(False)` then build + start. Relies on the
  1-2 segments already in the TX FIFO to keep the motor moving while the new
  DMA takes over. Only effective **between** PIO segments (a long cruise
  segment must finish first — see docstring 233-237).
- `interrupt_with` (243-259): same, but first `sm.exec("mov(y, null)")` to
  force the current segment to end after the current half-period.
- `stop` (261-285): the fast (~50 us) hard stop — DMA off, SM freeze, clear
  both FIFOs by toggling SHIFTCTRL.FJOIN_RX twice via the PIO0 XOR alias
  (lines 276-278), restart PC, re-enable, clear `_pulseLength`.

---

## 2. Question 1 — Where the ~50 ms gap comes from

Path from a setter to the hardware restart:

`maxSpeed.setter` (smartStepper.py:315-330, also `minSpeed` 290-305 and
`acceleration` 353-362) → `self._replan()` (595-618).

`_replan` step by step:

1. `currentSpeed = self.speed` (607) — reads `_pulseGenerator.freq`; cheap.
2. `self._pulseGenerator.stop()` (609) → pulseGenerator.py:261-285.
   **~50 us** per its own docstring (line 269) — register pokes only. This is
   NOT the source of the gap.
3. `remaining = self._target - self.position` (611) — one pulse-counter read;
   cheap.
4. `points = self._buildProfile(currentSpeed, remaining)` (616) →
   smartStepper.py:161-232. **This is the dominant cost.**
5. `self._pulseGenerator.start(points)` (618) → `_buildSequence` +
   `_configureDMA` + `_triggerDMA`. Second-largest cost.

### The cost is Python-level profile construction, not DMA

- `_buildProfile` calls `_accelPoints` up to **twice** (accel phase line 215,
  decel phase line 230).
- `_accelPoints` (105-159, `@micropython.native`) runs a
  `for i in range(NB_ACCEL_PTS)` loop with `NB_ACCEL_PTS = 100`
  (smartStepper.py:30). Each iteration does float multiply, `round()`, and a
  list `append` (lines 137-143). Two calls → ~200 iterations plus the trim
  loop (145-158).
- `_buildSequence` (pulseGenerator.py:143-156) then iterates the resulting
  point list **again**, allocating a fresh `array.array` (line 148) and doing
  a `round(SM_FREQ/freq/2)` division per point.

So the gap is dominated by:
- **Python/native iteration building the point list** (2x 100-point loops in
  `_accelPoints`) — smartStepper.py:137-143.
- **Array (re)allocation + a second full iteration** in `_buildSequence` —
  pulseGenerator.py:148-155, plus the allocation itself can trigger a **GC
  pass**.
- The `array.array(...)` allocation and the transient `points` list are heap
  allocations that make a GC sweep likely on constrained RP2 heaps.

The DMA stop/restart (`stop()` ~50 us + `_configureDMA`/`_triggerDMA` register
writes) is negligible by comparison. The `_replan` docstring itself now claims
"~35 ms ... dominated by _buildProfile + start" (smartStepper.py:601); the
older "~50 ms" figure is the same source — Python-level profile math and
allocation, not hardware.

**Conclusion (Q1):** the gap is CPU time spent in `_accelPoints` /
`_buildProfile` (smartStepper.py:161-232, esp. the two 100-iteration loops at
137-143) and `_buildSequence` allocation (pulseGenerator.py:148), plus
incidental GC. It is a compute/allocation cost, not a DMA stop/restart cost.

---

## 3. Question 2 — Ring/wrap support today, and what streaming would take

### Today: single linear buffer, run to completion

`_configureDMA` (pulseGenerator.py:166-178) uses `pack_ctrl` with only
`size`, `inc_read`, `inc_write`, `treq_sel`. There is **no `ring_size` /
`ring_sel`** argument and **no chaining** (`chain_to` is left at default =
self, i.e. no chain). `count=len(sequence)` (line 176). Therefore each move
is a **single linear DMA buffer that runs once to completion** and stops. The
only "continuation" mechanism is software: `update()`/`interrupt_with()` abort
and reconfigure a brand-new buffer.

### What a ring-buffer streaming mode would require

- Use `pack_ctrl(ring_sel=False, ring_size=k)` so the **read** address wraps
  every 2^k bytes. The source array would have to be **2^k bytes and aligned**
  to that boundary — `array.array` gives no alignment guarantee, so a manual
  aligned allocation (or an over-allocated buffer + offset) is needed.
- Or a **two-channel ping-pong**: channel A `chain_to` channel B and vice
  versa, each pointing at half the profile, refilled alternately. This avoids
  alignment constraints and is the more common RP2 pattern.
- A producer (the control loop / an IRQ or timer) that tops up the not-in-use
  half faster than the PIO drains it, tracking DMA `count`/position
  (`dma_count`, pulseGenerator.py:287-290) to know how far the reader has got.

### What contradicts "ring-buffer streaming is straightforward"

1. **The sentinel/completion model is incompatible with a never-ending ring.**
   End-of-move is signalled by a pulseLength==0 word (PIO instr 7) which the
   ISR turns into `_pulseLength = 0`, and `moving` (pulseGenerator.py:114-131)
   is `dma.active() or _pulseLength != 0`. A continuously-refilled ring never
   presents a sentinel and `dma.active()` stays True forever, so "move
   complete" detection must be redesigned (e.g. producer writes the sentinel
   as the last real segment, or completion tracked in software by target
   position).
2. **Alignment.** RP2 DMA ring wrap requires a power-of-2-sized, correspondingly
   aligned buffer; `array.array`/`bytearray` do not guarantee this in
   MicroPython.
3. **Per-segment granularity is coarse.** The PIO consumes a whole
   `(pulseLength, nbPulses)` segment before touching the FIFO again. If a
   refill lands while a long cruise segment is executing, the new data is not
   observed until that segment ends — the same limitation documented for
   `update()` (pulseGenerator.py:233-237). A streaming ring only helps if
   segments are kept short (many small nbPulses), which multiplies FIFO/DMA
   traffic.
4. **RX-FIFO echo + IRQ per segment.** Every segment pushes pulseLength back to
   the RX FIFO and raises an IRQ (PIO instr 2-4); `_pulseLengthISR`
   (pulseGenerator.py:102-112) drains it. Short streamed segments raise the IRQ
   rate proportionally, adding ARM-side load that competes with the refill
   producer.

Ring streaming is feasible but is a redesign of the completion-detection and
buffer-management model, not a config tweak.

---

## 4. Question 3 — Starting a move and injecting mid-move

### Starting

`moveTo` (smartStepper.py:460-517) / `jog` (423-458) build a profile and call
`self._pulseGenerator.start(points)` → `_startDMA` → `_configureDMA` +
`_triggerDMA` (`dma.active(True)`, pulseGenerator.py:180-187). For multi-axis:
`_prepare_move` (519-569) → `prepare()` on each axis, then a single
`trigger_channels(bitmask)` (pulseGenerator.py:194-202) starts them together.

### Injecting a new profile mid-move (current tools)

- `update(points)` (pulseGenerator.py:225-241): abort DMA, build + restart.
  Seamless **only between segments**; a long remaining segment delays it.
- `interrupt_with(points)` (243-259): `sm.exec("mov(y, null)")` forces the
  current segment to end after at most one half-period, then restarts DMA —
  used by the smooth `stop()` (smartStepper.py:589-591).

### How a control loop could inject without a gap

The gap today is the ~35-50 ms of Python-side rebuild between `dma.active(False)`
and `start()` (section 2), not the hardware switch. Options:

1. **Pre-compute the next buffer off the critical path**, then only do the cheap
   `dma.active(False)` + `_configureDMA` + trigger at the injection point —
   removes the `_buildProfile`/`_buildSequence` cost from the gap.
2. **DMA chaining** (`chain_to`): queue the next buffer's address so the PIO
   never sees an empty FIFO — true gapless handoff, but needs the chain
   register set up ahead of time.
3. **Ring/ping-pong streaming** (section 3), with segments kept short so the
   control loop's new setpoint is picked up within a bounded number of small
   segments.
The `interrupt_with` `mov(y, null)` trick already bounds latency to one
half-period **once the new buffer is ready**; the remaining problem is purely
getting that buffer ready without a Python stall.

---

## 5. Question 4 — What `_profile_time` computes and why

`_profile_time` (smartStepper.py:234-248):

```
points = self._buildProfile(self._minSpeed, distance, forced_peak=forced_peak)
if not points: return 0.0
return sum(n / f for f, n in points)
```

It builds the **actual** profile (same call the real move uses) and sums
`nbPulses / freq` over every segment = the real total move duration in
seconds. It does not use a closed-form kinematic time.

**Why (integer-step rounding):** `_accelPoints` rounds each segment's pulse
count to an integer (`pulses = round(speed_spu * dt)`, smartStepper.py:140) and
then trims/pads to hit the exact integer `accelSteps` (lines 145-158). Because
of that per-segment rounding, the discretised profile the hardware actually
executes has a slightly different duration than the continuous-time integral.
`_profile_time` sums the **realised** integer segments so the number matches
what the PIO will run. It exists for MultiAxis: to get an accurate
`T_dominant` and to drive the binary search that picks subordinate-axis peak
speeds so all axes finish together (docstring lines 240-244).

---

## 6. Roadmap-relevant summary

- The 50 ms is **CPU/allocation**, addressable by moving profile computation
  off the injection critical path (precompute, table-cache, or C).
- DMA is currently **single-shot linear**; ring/chain streaming is possible but
  requires solving completion-detection (sentinel vs. never-ending stream),
  buffer alignment, and short-segment IRQ load.
- `interrupt_with`'s `mov(y, null)` already gives bounded (one half-period)
  latency for the hardware switch; the software rebuild is the real bottleneck.
