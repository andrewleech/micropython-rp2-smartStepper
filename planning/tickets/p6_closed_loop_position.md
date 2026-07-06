# adrc: closed-loop position correction (sampled trim loop) via replan

Phase: 6
Depends on: p0_replan_gap_fix (fast gap AND fast _profile_time, C1),
  p5_eso_observer (estimator), p4_lost_step_detect_recovery
Written: 2026-07-06 at HEAD beb9748547
Revalidated: (none yet)

## Context
Capstone of the standard-hardware track: close position on the encoder by injecting
corrections through the (now fast) replan path, rejecting slow disturbances
(cumulative lost-step lag, load-dependent following error). Requires new API
(replan-to-new-target) and a MultiAxis-aware coordinated replan. See
[[20260706_ladrc_eso.md]], [[20260706_profile_multiaxis.md]]. Closes Q1(P6 part),
Q5, Q10, Q11.

## Framing correction (C2 — this is a SAMPLED trim loop, not continuous ADRC)
The actuator here is deadbanded, rate-limited profile REBUILDS — an event-driven,
quantized setpoint adjustment whose dynamics are dominated by the correction period
`Tc` and the deadband, NOT by `(wc, wo)`. The report's continuous single-loop
position ADRC (`kp=wc^2, kd=2wc`) assumes `u→acceleration` applied every sample,
which only exists in P7's streaming mode. Therefore P6 uses the ESO purely as the
position/disturbance ESTIMATOR; the corrective action is a setpoint trim; and
achievable rejection bandwidth is reported as a function of `Tc` and deadband. The
continuous ADRC control-law and its `(wc,wo)` stability claims belong to P7 — do NOT
state "stability margin vs wc/wo tuning" as a P6 criterion (it is unfalsifiable under
sampled actuation).

## Scope
In scope: a sampled trim controller consuming the ESO estimate, outputting a
corrected setpoint via replan-to-new-target; the replan-to-new-setpoint API;
deadbanded, rate-limited correction; a MultiAxis-aware coordinated replan preserving
T_dominant; a defined sensor/driver-fault policy (Q11); the `position`-property
semantics decision (Q10).
Out of scope: high-bandwidth core1 streaming and any continuous (wc,wo) control law
(P7).

## Files and anchors
- `smartstepper/smartStepper.py:595-618` `_replan()` — extend to accept a new target
  (not just stored `_target`); relies on P0's fast, gapless, direction-correct
  version (the M4 direction fix is a P0 prerequisite — a new target behind the
  current position is routine here).
- `smartstepper/smartStepper.py:478-479` `moveTo` while-moving block — the new API
  must permit a mid-move setpoint change.
- `smartstepper/smartStepper.py:413-414` position setter block — may need a no-stop
  re-datum override (counter supports it).
- `smartstepper/multiaxis.py:79` `T_dominant`; `:101-141` `_find_vpeak_for_time`;
  `:95` single-write trigger.
- ESO estimate from `smartstepper/adrc.py` (P5).

## Design constraints
- Actuation: correction only when |error| > deadband (stepper quantization suits
  this); rate-limit replans (period `Tc`) so the DMA buffer is not rebuilt every
  cycle. Bandwidth is f(Tc, deadband) — state it, don't claim (wc,wo) margins (C2).
- **Coordinated-replan cost (C1):** the naive "re-run `_find_vpeak_for_time`" is 30
  binary-search iterations x a full `_profile_time` build PER subordinate axis = 31
  builds/axis. Even after P0 speeds each build, this may dominate `Tc`. Either P0's
  `_profile_time` speedup makes it affordable OR adopt a closed-form/cached
  peak-speed solution (Q5). State a per-correction latency budget and measure it.
- MultiAxis: sync is one-shot at trigger with NO runtime cross-axis coupling. An
  uncoordinated per-axis replan bends the path — the coordinated replan re-derives
  all axes against a shared corrected T_dominant, re-prepares, and re-triggers
  together (Q5).
- NOT belt stretch (M3): a motor-shaft encoder cannot observe motor↔load compliance;
  P6 corrects lost-step lag and driver-side following error only.
- Sensor/driver-fault policy (Q11): on MT6835 CRC-fail / weak-field mid-move, or a
  detected TMC config corruption, define hold-last-estimate vs open-loop vs stop.
- `position` semantics (Q10): decide whether the public property reports commanded or
  measured once the loop is closed.

## Approach sketch
Single axis first: the trim controller computes a corrected setpoint from the ESO
estimate; feed it to the extended (direction-correct) replan. Rate-limit + deadband.
Then MultiAxis: on correction, recompute T_dominant and re-solve subordinate peaks
(via the C1-mitigated path), re-prepare and re-trigger all axes together rather than
replanning one in isolation.

## Acceptance criteria and tests
- Step disturbance rejected to within deadband; sustained load offset corrected;
  rejection bandwidth reported as f(Tc, deadband) (C2).
- Per-correction latency within the stated budget, including the coordinated-replan
  cost (C1).
- MultiAxis straight-line/contour fidelity maintained under asymmetric load (HIL
  multiaxis test); correction does not race the DMA handoff.
- Sensor-fault behaviour exercised (induced CRC-fail/weak-field mid-move → defined
  response) (Q11).

## Workflow shape
Implementation sonnet; tests haiku (disturbance rig + HIL multiaxis); review opus
(adversarial on MultiAxis desync, coordinated-replan latency, correction-vs-handoff
races, and sensor-fault handling).

## Open questions
Q5 (coordinated MultiAxis replan) — design + validate within the latency budget (C1).
Q10 (`position` property semantics). Q11 (sensor/driver-fault policy).
