# Review findings & resolutions — roadmap adversarial review

Date: 2026-07-06 · HEAD: beb9748547
Reviewer: fable agent (critical principal-engineer pass over roadmap + all tickets +
source). Findings ranked by severity; each folded into the living docs as noted.

## Critical

- **C1 — Coordinated MultiAxis replan latency unbudgeted.** `_find_vpeak_for_time`
  (multiaxis.py:101-141) = 30 iterations x a full `_profile_time` build = 31
  builds/axis per correction; P0 only scoped the single replan. RESOLVED: P0 goal +
  ticket now cover `_profile_time` wall-clock; P6 states a per-correction latency
  budget and a closed-form/cached fallback (Q5); risk row added.
- **C2 — ADRC framing mismatches the actuator.** P6 actuates via deadbanded,
  rate-limited profile rebuilds, so `(wc,wo)` pole-placement stability claims are
  unfalsifiable; continuous ADRC only exists in P7's streaming. RESOLVED: P6 reframed
  as a SAMPLED trim loop (ESO = estimator, bandwidth = f(Tc, deadband)); Q1 split by
  actuator mode; continuous control-law moved to P7.

## Major

- **M1 — P5 ESO order/input incoherent.** Was 3rd-order position ESO fed by
  frequency; report recommends 2nd-order VELOCITY ESO for detection. RESOLVED: P5
  phase + ticket switched to 2nd-order velocity ESO, `u`=commanded frequency,
  `beta1=2wo, beta2=wo^2`.
- **M2 — P3 PIO instruction budget optimistic.** pico-examples table decoder ~24
  instr + `.origin 0`, fits NEITHER block. RESOLVED: Q7 + P3 + ticket + risk row
  now require naming a compact non-table variant and recomputing edge rate before
  implementation.
- **M3 — belt stretch unobservable from motor-shaft encoder.** RESOLVED: removed from
  P6 goal/ticket; load-side mount noted as a separate option.
- **M4 — `_replan` never re-derives direction (latent bug).** VERIFIED in code
  (smartStepper.py:604-618 vs `_updateDirection` :250). RESOLVED: added to P0 scope +
  regression test; flagged as P6 prerequisite.
- **M5 — no test-infrastructure tickets.** RESOLVED: rig/HIL-extension work items
  added to P1 (UART capture), P2 (induced-stall fixture), P3 (encoder capture).
- **M6 — runtime MRES change breaks position coherence.** RESOLVED: P1 ties MRES to
  `stepsPerUnit`/datum/encoder-scale or forbids it; Q4 + risk row updated.
- **M7 — untestable acceptance criteria** (INL, "one control tick", jitter budget).
  RESOLVED: P3 INL → SPI-vs-ABZ repeatability proxy; P2 → ms latency on logic
  analyzer; P5 → stated jitter budget.
- **M8 — P0 criteria tension; strategy (b) unimplementable for user setters.**
  RESOLVED: P0 criteria quantified (no-pulse interval < 5 ms, bounded |Δf|); primary
  strategy restated as build-before-stop + `interrupt_with`.
- **M9 — core1 `_thread` not truly isolated.** RESOLVED: risk row added; P5 now runs
  an explicit jitter-under-core0-GC+flash experiment to prove/disprove before P7.

## Minor (all folded in)

m1 Q1/Q2 decide-then-confirm ownership clarified. m2 P4→P2 dependency downgraded to
soft. m3 P8 cumulative desync bound + arc pre-concatenation added. m4 ESO run in
error/delta coords to avoid Q16.16 z1 overflow. m5 p0 anchor span corrected to
105-159. m6 per-segment `_pulseLengthISR` burst added to P5 jitter budget. m7 new
Q10 (`position` semantics) + Q11 (sensor/driver-fault policy) + risk rows. m8 arc
drops minSpeed to 1/4 (worse penalty) noted in P8.

## Verified-correct (spot-checked against source, no change needed)

Replan-gap cause (CPU/alloc), SM budget (PIO0 SM2-3 / PIO1 SM6-7 free), MultiAxis
T_dominant + one-shot trigger, "arc brakes every chord", and all other ticket
file:line anchors (only p0's `_accelPoints` span was off, fixed).
