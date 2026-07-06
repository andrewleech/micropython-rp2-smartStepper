# smartStepper: mid-move stall/collision detection + load monitoring

Phase: 2
Depends on: p1_tmc2209_uart_module
Written: 2026-07-06 at HEAD beb9748547
Revalidated: (none yet)

## Context
Completes the without-encoder fault-detection track: a mid-move stall asserts DIAG
and stops the axis; SG_RESULT gives a coarse load gauge for trending/adaptive feed.
See [[20260706_tmc2209.md]].

## Scope
In scope: DIAG GPIO IRQ during motion → `stop()`; periodic SG_RESULT read exposed
as a load value; adaptive hooks (optional).
Out of scope: homing (sibling `p2_stallguard_homing`); ESO-based low-speed
detection (P5 `p5_eso_observer`).

## Files and anchors
- `smartstepper/smartStepper.py:571-593` `stop()` / `stop(emergency=True)` — the
  IRQ handler calls this.
- `smartstepper/smartStepper.py:418-421` `moving` — gate the IRQ to active moves.
- SG_RESULT 0x41 read via `smartstepper/tmc2209.py` (P1).

## Design constraints
- StallGuard blind below TCOOLTHRS gate and at standstill — this detection is
  speed-gated; document it and defer low-speed coverage to the ESO (P5).
- IRQ handler must be short (schedule the stop, don't do UART in the ISR).
- SG_RESULT is only valid while stepping above the gate.

## Approach sketch
Configure DIAG assertion (SGTHRS/TCOOLTHRS from P1). Attach a GPIO rising-edge IRQ
that, when `moving`, schedules `stop(emergency=True)` via `micropython.schedule`.
Expose a `load` property reading SG_RESULT (polled, not in ISR). Optionally scale
current or feed on a load threshold.

## Acceptance criteria and tests
- Induced mid-move stall fires DIAG and halts the step train within a stated latency
  (M7 — "one control tick" is undefined here; specify e.g. DIAG-edge-to-last-step-edge
  < X ms measured on the logic analyzer, X set from the IRQ→schedule→stop path).
- SG_RESULT tracks applied load monotonically over the valid speed range.
- No false stops during normal accel/decel.

## Workflow shape
Implementation sonnet; tests haiku (induced-stall rig); review opus (adversarial on
ISR safety and false-trigger during accel).

## Open questions
None beyond bench thresholds.
