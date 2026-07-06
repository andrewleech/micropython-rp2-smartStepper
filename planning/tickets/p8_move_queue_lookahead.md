# smartStepper/multiaxis: move queuing & look-ahead blending

Phase: 8 (OPTIONAL, feed-forward)
Depends on: p0_replan_gap_fix (strongly benefits; not strictly required)
Written: 2026-07-06 at HEAD beb9748547
Revalidated: (none yet)

## Context
Consecutive moves currently each accelerate from and decelerate to `minSpeed`,
braking between segments. This ticket adds a move queue and a look-ahead pass that
computes a non-zero junction speed between adjacent segments, so queued moves and
arc chords flow continuously. Pure feed-forward; independent of the closed-loop
tracks. See [[20260706_profile_multiaxis.md]], [[20260706_pulsegen_dma.md]].
Closes Q8 (scheduled here), Q9.

VERIFIED motivation: `arc.py:168-170` executes each chord as a separate
`MultiAxis.move()` + `await wait_done()`; `_buildProfile` (smartStepper.py:230)
always decelerates to `minSpeed` — so every arc brakes at each chord boundary and
re-accelerates. Worse (m8): `arc.py:161-166` drops `minSpeed` to a QUARTER for the
arc's duration, so the per-chord dip is to `minSpeed/4` — the stop-start penalty is
larger than a naive reading suggests. Look-ahead removes it.

## Scope
In scope: a move queue (FIFO of pending targets), a look-ahead junction-speed pass,
blended profile generation where a segment ends at its junction speed instead of
`minSpeed`, seamless queued handoff, and routing arc chords through it.
Out of scope: any feedback/closed-loop control (P5/P6); jerk-limited or time-optimal
profilers (rejected in Q8 — smooth2 already jerk-continuous).

## Files and anchors
- `smartstepper/smartStepper.py:161-232` `_buildProfile` — currently hard-codes the
  decel target as `self._minSpeed` (line 230) and the start as `fromSpeed`; blending
  needs an explicit `to_speed`/`exit_speed` parameter for the decel phase (and the
  distance-fit peak formulas at 187-198/222-224 must use it).
- `smartstepper/smartStepper.py:478-479` `moveTo` blocks while moving — queued moves
  must enqueue rather than block.
- `smartstepper/pulseGenerator.py` `update()` / handoff path — the mechanism for
  appending the next segment without a gap (relies on P0 being fast/gapless).
- `smartstepper/multiaxis.py:47-95` `move()` + `:79` `T_dominant` + `:101-141`
  `_find_vpeak_for_time` — queued MultiAxis segments must each keep straight-line
  time-matching; junction speed is a per-segment boundary condition across both axes.
- `smartstepper/arc.py:168-170` chord loop — reroute through the queue (or a queued
  MultiAxis path) so chord boundaries blend.

## Design constraints
- Junction-speed model (Q9): default to a deviation-bounded scalar max-junction-speed
  (Grbl-style: limit the velocity such that the cornering deviation at the direction
  change stays within a tolerance). A **direction reversal on any axis must force a
  full stop** (junction speed 0) — non-negotiable correctness constraint.
- Junction speed is also bounded by each segment's own feasible entry/exit given
  distance and accel (a short segment cannot sustain a high junction speed).
- Step-count exactness must be preserved: blended profiles must still emit exactly
  the commanded number of steps per segment (the integer-rounding discipline of
  `_accelPoints` and `_profile_time` must hold across the junction).
- MultiAxis desync (m3): today each chord's trigger write RE-synchronizes the axes;
  blending removes those resync points, so the binary search's residual per-chord
  time error (30-iteration tolerance, multiaxis.py:133-141) ACCUMULATES across N
  chords. The junction speed must be a shared constraint solved for both axes, AND
  the acceptance tests must bound cumulative drift (residual x N vs chord tolerance).
  For arcs specifically, all chords are known upfront — a short arc can be
  pre-concatenated into ONE sequence per axis (no runtime handoff at all); memory
  budget decides queue-and-blend vs pre-concatenate.
- MicroPython-only; ASCII; ruff.

## Approach sketch
1. Generalize `_buildProfile` to accept `entry_speed` and `exit_speed` (default
   `minSpeed` preserves current behavior).
2. Add a bounded queue; `moveTo`/MultiAxis `move` enqueue when busy.
3. Look-ahead: for each adjacent pair, compute the max junction speed from the Q9
   model, then a reverse pass clamps it to what the following segment can decelerate
   from — classic two-pass planner (forward accel-limit, backward decel-limit).
4. Feed segments to the generator via the P0 gapless handoff; end-of-queue segment
   decelerates to `minSpeed` normally.
5. Route arc chords through the queue.

## Acceptance criteria and tests
- Logic analyzer: velocity at a queued junction equals the computed non-zero junction
  speed (no dip to `minSpeed`); a full arc shows no per-chord deceleration.
- A direction-reversal junction still fully stops.
- Total path deviation stays within chord tolerance under blending.
- Cumulative MultiAxis time drift across N blended chords stays within chord
  tolerance (residual x N bound, m3).
- Per-segment step counts exact (regression vs `_profile_time`).
- HIL `test_arc_*` pass with an added junction-continuity assertion.

## Workflow shape
Implementation sonnet; tests haiku (HIL arc + logic-analyzer junction check); review
opus — adversarial on junction over-speed / corner overshoot, direction-reversal
safety, MultiAxis desync, and blended step-count exactness.

## Open questions
Q9 (junction-speed model). Whether arcs consume the single-axis queue or a dedicated
queued-MultiAxis path.
