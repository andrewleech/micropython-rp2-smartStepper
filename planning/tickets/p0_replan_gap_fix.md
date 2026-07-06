# smartStepper: eliminate the _replan() CPU/allocation gap

Phase: 0
Depends on: nothing (pure software; hard prerequisite for P6/P7)
Written: 2026-07-06 at HEAD beb9748547
Revalidated: (none yet)

## Context
`_replan()` is the only mid-move correction primitive and the intended actuation
path for a closed-loop outer loop. Its ~35-50 ms gap caps outer-loop bandwidth at
a few Hz and injects a velocity discontinuity. VERIFIED the gap is CPU/allocation,
not DMA teardown (see [[20260706_pulsegen_dma.md]], [[20260706_profile_multiaxis.md]]).
Closes Q3.

## Scope
In scope: (1) restructure `_replan` to build the new profile BEFORE stopping and swap
via `interrupt_with` (the actual gapless architecture — a stop→rebuild→restart is
inherently f→0→f, so "no discontinuity" is only achievable this way, M8); (2) reduce
the rebuild cost so the no-pulse interval is < 5 ms and |Δf| across the handoff is
within one accel step, with numerically identical profile output; (3) ALSO speed
`_profile_time` wall-clock — P6's coordinated replan runs it 31x/axis, so this
ticket's optimization must cover it, not only the single replan (C1); (4) re-derive
direction in `_replan` (M4 latent bug).
Out of scope: DMA ring-buffer streaming (P7 `p7_tier3_ring_buffer`); the
replan-to-new-target API itself (P6 `p6_closed_loop_position`) — but the direction
fix here is its prerequisite.

## Bug: _replan never re-derives direction (M4)
VERIFIED: `_replan` (smartStepper.py:604-618) computes `remaining = _target - position`
and calls `_buildProfile` (which takes `abs(remaining)`) but NEVER calls
`_updateDirection` (defined :250, only called from jog :443 and moveTo/_prepare_move
:496/:499/:551/:553). Today a sign flip only happens on overshoot during the stop
window (rare). Once P6 injects new targets, targets behind the current position are
routine and the axis will step the WRONG way while PulseCounter counts stale. Fix:
call `_updateDirection` from `_replan` based on `sign(remaining)`; regression test
with an overshoot-induced sign flip in `test_replan_profile`.

## Files and anchors
- `smartstepper/smartStepper.py:595-618` `_replan()` — fast stop is ~50 us; cost is
  downstream.
- `smartstepper/smartStepper.py:161-232` `_buildProfile` — calls `_accelPoints`
  twice (lines 215, 230).
- `smartstepper/smartStepper.py:105-159` `_accelPoints` — 100-iteration
  (`NB_ACCEL_PTS`, defined :30) float loop: `round()` + list append per point;
  trim/pad tail.
- `smartstepper/smartStepper.py:250-261` `_updateDirection` — must be called from
  `_replan` (M4).
- `smartstepper/pulseGenerator.py:143-156` `_buildSequence` — allocates a fresh
  `array.array` per start (possible GC).
- `smartstepper/pulseGenerator.py:243-259` `interrupt_with` — hardware segment end
  within one half-period (already bounded).
- `smartstepper/smartStepper.py:234-248` `_profile_time` — MUST stay behaviorally
  identical (MultiAxis depends on it).

## Design constraints
- Profile output must be numerically identical to today's (same `(freq, nbPulses)`
  sequence) — MultiAxis `T_dominant`/binary-search rely on exact `_profile_time`.
- ASCII only; ruff format; MicroPython-only imports.
- Preserve the sentinel-based completion model (pulseGenerator.py:114-131).

## Approach sketch
PRIMARY (M8): restructure `_replan` to build the new profile from a position estimate
with slack WHILE the current segment still runs, then swap via `interrupt_with`
(pulseGenerator.py:243-259) so the FIFO never fully drains — the only architecture
giving a bounded, near-gapless handoff. The "anticipate the setter" idea does NOT
work for user-initiated setters (no anticipation signal); it applies only to the P6
controller, which computes its own corrections.
SUPPORTING (Q3): optimize the shared hot path so both the single rebuild AND
`_profile_time` are fast (C1) — precompute `accelTable` (already done :72-86; hoist
lookups), move `_accelPoints` into `@micropython.viper`/fixed-point, reuse a
preallocated points buffer to avoid per-call allocation.
If speeding `_profile_time` alone cannot make the coordinated replan affordable (31
builds/axis, C1), flag a closed-form/cached peak-speed solution as a Q5 follow-up.

## Acceptance criteria and tests
- HIL `test_replan_profile`: logic-analyzer shows no-pulse interval < 5 ms AND |Δf|
  across the handoff within one accel step (quantified, replaces "no discontinuity").
- Overshoot-induced sign-flip replan steps the correct direction (M4 regression).
- `_profile_time` output numerically unchanged (regression) AND its wall-clock
  measured before/after, fast enough that 31 builds/axis fit P6's budget (C1).
- `tools/plot_profiles.py` before/after diff shows identical profile.

## Workflow shape
Implementation sonnet; tests haiku (HIL + pio_emulation); review opus (standard +
adversarial on numeric equivalence and discontinuity). Loop until gap target met.

## Open questions
Q3 (fix strategy) — decide by measuring loop cost vs allocation cost first.
