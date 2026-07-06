# mt6835: SPI absolute-angle driver + auto-calibration

Phase: 3
Depends on: nothing (pairs with p3_encoder_pio_quadrature)
Written: 2026-07-06 at HEAD beb9748547
Revalidated: (none yet)

## Context
Absolute angle within one revolution over SPI, plus the on-chip auto-calibration
that corrects magnet/mounting eccentricity. Complements the ABZ incremental decoder:
SPI gives the absolute datum + power-on position; ABZ gives hardware-rate tracking.
See [[20260706_mt6835_quadrature.md]]. Contributes to Q4.

## Scope
In scope: `smartstepper/mt6835.py` — SPI burst-read of the 21-bit angle + status +
CRC check, status-bit decode, register read/write, and the auto-cal procedure.
Out of scope: the ABZ PIO decoder (sibling); scaling encoder→step-units and
commanded comparison (Q4 resolution / P4).

## Files and anchors
- New file `smartstepper/mt6835.py` (uses `machine.SPI`).
- Provides the absolute datum consumed by `EncoderCounter` (sibling) and P4.

## Design constraints
- SPI mode 3 (CPOL=1, CPHA=1), SCK conservative 10 MHz (datasheet allows ~16.6).
- Burst read: opcode 0xA + addr 0x003, clock 4 bytes = regs 0x003-0x006:
  ANGLE[20:13], ANGLE[12:5], ANGLE[4:0]+STATUS[2:0], CRC. Regs latch atomically on
  CSN low. Single-read opcode 0x3, write 0x6.
- CRC-8 poly x^8+x^2+x+1 over the 24 angle+status bits — verify every read.
- Status bits: over-speed / weak-field / under-voltage — surface as warnings.
- Resolution: 21-bit raw, realistic ENOB ~17.9 bits (bottom ~3 bits noise).
- Auto-cal: set AUTOCAL_FREQ[2:0] band, spin at constant speed, CAL_EN high, >64
  revs, poll status (reg 0x113[7:6] or PWM duty: 50% running / 25% fail / >99% ok),
  wait >6 s, power-cycle. Improves INL to <±0.07 deg.
- MicroPython-only; ASCII; ruff.

## Approach sketch
Implement burst-read with CRC verify as the hot path; add register read/write for
config; wrap the auto-cal as a guided routine (caller spins the motor via the
stepper, driver drives CAL_EN and polls status). Reference SimpleFOC MT6835 support.

## Acceptance criteria and tests
- Absolute angle read matches shaft position; CRC rejects corrupted frames.
- Status bits decode correctly under induced weak-field/over-speed.
- Auto-cal completes (>64 revs), status reports success. NOTE (M7): a true INL
  measurement needs an external angle reference more accurate than the device under
  test (>21-bit), which the "MT6835 on a motor shaft" setup lacks — do NOT assert
  "INL improved". Use a measurable proxy: repeatability of SPI-vs-ABZ agreement (and
  SPI-vs-commanded over a constant-velocity rev) before vs after cal, acknowledging
  the shared-error limit.
- SPI absolute agrees with ABZ incremental count over full revolutions.

## Workflow shape
Implementation sonnet; tests haiku (bench cross-check vs ABZ); review opus
(adversarial on CRC, atomic latch assumptions, cal state machine).

## Open questions
Q4 (encoder→step scaling) — settled jointly with the ABZ ticket.
