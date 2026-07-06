# smartStepper: lost-step detection, recovery & verified homing

Phase: 4
Depends on: p3_encoder_pio_quadrature, p3_mt6835_spi_driver
Soft-depends on: p2_stall_collision_detect (m2 — only the shared fault→stop plumbing,
a few lines of `micropython.schedule` + `stop()`; encoder-based lost-step detection
does NOT require TMC hardware. Keep the tracks independent per 00_context.md.)
Written: 2026-07-06 at HEAD beb9748547
Revalidated: (none yet)

## Context
Difference commanded position (`PulseCounter`) against measured
(`EncoderCounter`/MT6835); a persistent divergence = lost steps / stall → recover.
Delivers most "closed-loop stepper" value without closing a control loop. See
[[20260706_profile_multiaxis.md]], [[20260706_pio_budget_homing.md]].

## Scope
In scope: a comparator (commanded vs measured, in step-units, same `_OFFSET`),
deadband, and a recovery policy (stop / re-datum via `pulseCounter.value` / re-issue
move); verified homing cross-checking endstop assert against encoder motion.
Out of scope: ESO estimation (P5); closing a continuous control loop (P6).

## Files and anchors
- `smartstepper/pulseCounter.py:208` commanded signed value; `:210-226` live setter
  (4-deep FIFO caveat — apply re-datum at a segment boundary).
- `EncoderCounter.value` (P3) measured position.
- `smartstepper/smartStepper.py:571-593` `stop()`; `:398-404` position;
  `:478-479` moveTo blocks while moving (recovery re-issue must handle this).
- `smartstepper/homing.py:87-90` phase-1 loop — add encoder "motion stopped"
  cross-check; `:110` re-zero encoder at datum.

## Design constraints
- Encoder resolution >> microstep, so compare with a deadband sized to sensor noise
  (ENOB ~17.9 bits) + quantization; do not chase sub-count error.
- Live `pulseCounter.value` writes race the 4-deep FIFO — re-datum at segment
  boundaries or after stop.
- Recovery must not fight an active MultiAxis sync (single-axis recovery only in
  this phase; coordinated correction is P6).

## Approach sketch
Async task (or homing-tick cadence) samples both counters, computes step-unit error,
and on threshold breach: stop, re-datum position from the encoder, optionally
re-issue the remaining move. Verified homing: in phase-1, require encoder delta ≈ 0
to confirm a real endstop (reject false StallGuard triggers while the shaft still
turns); re-zero encoder at datum.

## Acceptance criteria and tests
- Induced lost steps detected and recovered to correct true position within
  tolerance.
- False endstop trigger rejected when encoder still moving.
- Datum repeatability across runs.

## Workflow shape
Implementation sonnet; tests haiku (induced-fault rig); review opus (adversarial on
recovery races and the FIFO caveat).

## Open questions
Deadband sizing — bench-tuned to sensor noise.
