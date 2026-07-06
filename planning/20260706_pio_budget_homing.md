# PIO/State-Machine Budget & Homing Survey — Closed-Loop Encoder Roadmap

Date: 2026-07-06 · HEAD: beb9748547
Scope: pulseGenerator.py, pulseCounter.py, homing.py
(Persisted by main agent from read-only Explore findings.)

## 1. PIO state-machine budget

RP2040/RP2350: 2 PIO blocks x 4 SMs. MicroPython `rp2.StateMachine` uses a flat
global index: 0-3 = PIO0 SM0-3, 4-7 = PIO1 SM0-3.

PulseGenerator (PIO0, global 0-3): `_num = -1` (pulseGenerator.py:36), pre-inc
(:40), cap >3 (:41), `self._smNum` (:45), `rp2.StateMachine(self._smNum,...)`
(:52-54). Two axes claim SM0,SM1.

PulseCounter (PIO1, global 4-7): `_num = 4-1` (pulseCounter.py:45), pre-inc (:56),
cap >7 (:57), `sm_idx = _num` (:60), `pio1_sm = sm_idx-4` (:61),
`rp2.StateMachine(sm_idx,...)` (:77-82). Two axes claim global 4,5.

| PIO  | Global SM | Used by        | State |
|------|-----------|----------------|-------|
| PIO0 | 0,1       | PulseGenerator | used  |
| PIO0 | 2,3       | —              | FREE  |
| PIO1 | 4,5       | PulseCounter   | used  |
| PIO1 | 6,7       | —              | FREE  |

CONFIRMED: PIO0 SM2-3 and PIO1 SM6-7 free — 1 SM/axis needed for quadrature, so a
2-axis decoder fits on either PIO's two free SMs. Instruction-memory caveat: each
PIO has 32 instruction slots shared by its SMs; PulseCounter uses 12
(pulseCounter.py:146), PulseGenerator ~15. A compact quad decoder (<16 instr)
fits, but headroom on the chosen PIO must be verified at integration.

## 2. Instantiate + counter-read idiom (copy for encoder decoder)

- Program: `@staticmethod @rp2.asm_pio()` (pulseCounter.py:133-196).
- Construct: `rp2.StateMachine(idx, prog, in_base=stepPin, jmp_pin=dirPin)`
  (:77-82) — in_base + jmp_pin are exactly the two inputs a quad decoder needs.
- Seed X: `sm.put(seed)` then `sm.active(1)` (:127-128); program `pull(noblock);
  mov(x, osr)` (:167-168). Live write: `sm.put(raw)` (:226).
- Read X: no direct register read — program does `mov(isr, x); push(noblock)`
  (:192-193). Consumers: (a) chained DMA copies RX FIFO -> 1-word buffer, read
  `buf[0]` (:88-122, :208) [preferred, zero CPU stall]; (b) FIFO poll
  `sm.rx_fifo()`/`sm.get()` (pulseGenerator.py:111-112).
- Signed offset: `_OFFSET = 1<<31` (:47); signed = `buf[0]-_OFFSET` (:208); write
  `_OFFSET+val` (:224-226). Encoder decoder should reuse this offset so measured
  position can go negative and compare directly against commanded.

Recommended encoder-decoder shape: mirror PulseCounter — asm_pio maintaining
quadrature count in X (invert/dec tricks for +/-1 as pulseCounter.py:184-188),
push X each edge, DMA into 1-word buffer, `.value` property with 2^31 offset,
claim a free SM with the same pre-increment class-counter idiom.

## 3. Homing hook points (homing.py)

Sensor is abstracted: `sensor` only needs `.value()` (:38, :50-51). A TMC DIAG pin
has `.value()`, so **sensorless homing needs no code change — pass DIAG as sensor**.

- `triggered()` abstraction :50-51.
- Speed save/restore :47-48, :62-63, :108-109; minSpeed lowered :67-69.
- abort()/restore :60-65.
- Phase 0 backoff, `while triggered()` :75, poll+sleep_ms(5) :71-83.
- Phase 1 fast approach, `while not triggered()` -> stop :87-92. **PRIMARY hook**:
  StallGuard/DIAG assertion is the sensor; encoder "motion stopped" cross-check
  (commanded advancing but encoder delta ~=0) belongs at :87-90.
- Phase 2 slow backoff, `while triggered()` + emergency stop on de-assert edge
  :99-104; ensure step low via `sm.exec("nop().side(0)")` :106.
- Final zeroing `stepper.position = 0` :110 — re-zero encoder here too.

All poll loops yield `await asyncio.sleep_ms(5)` — natural cadence to sample an
encoder and run cross-checks.

## 4. Direction & commanded-vs-measured comparison

Intent level: 'up'/'down', reverseDir (:45), applied via `stepper.jog()` (:74,86,98).
Hardware level: DIR HIGH=inc, LOW=dec (pulseCounter.py:15-16); decode
`jmp(pin,"inc")` (:175), dec path :180-181, inc path (invert/dec/invert) :184-188.
Commanded signed position = `counter.value` (:208).

Comparison: both counters use the same 2^31 offset, so
`error = PulseCounter.value(commanded) - EncoderDecoder.value(measured, step units)`.
Persistent nonzero error while commanded advances = lost steps/stall; near-zero
encoder motion during Phase 1 = encoder-based hard-stop signal.
