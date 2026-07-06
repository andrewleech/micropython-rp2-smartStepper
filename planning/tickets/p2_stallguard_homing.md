# homing: StallGuard sensorless homing via DIAG

Phase: 2
Depends on: p1_tmc2209_uart_module
Written: 2026-07-06 at HEAD beb9748547
Revalidated: (none yet)

## Context
Homing without a physical endstop, using StallGuard4 → DIAG. `homing.py` is already
sensor-agnostic (`sensor.value()`), so a DIAG pin drops in. See
[[20260706_tmc2209.md]], [[20260706_pio_budget_homing.md]].

## Scope
In scope: StallGuard config (SGTHRS, TCOOLTHRS, stealthChop) via the P1 module, and
using a DIAG GPIO as the `sensor` in `homing.py`; SGTHRS tuning helper.
Out of scope: mid-move collision detection + SG_RESULT monitoring (sibling ticket
`p2_stall_collision_detect`); encoder cross-check (P4).

## Files and anchors
- `smartstepper/homing.py:50-51` `triggered()` — DIAG `.value()` drops in, no change.
- `smartstepper/homing.py:84-94` phase 1 fast approach `while not triggered()` →
  stop — StallGuard assertion is the sensor here.
- `smartstepper/homing.py:110` final `stepper.position = 0`.
- TMC config via `smartstepper/tmc2209.py` (P1).

## Design constraints
- StallGuard requires stealthChop (en_SpreadCycle=0) and a velocity above the
  TCOOLTHRS gate; it is BLIND below that gate and at standstill. Homing must cruise
  at a tuned constant velocity inside the usable window — too slow = undetected
  crash. Ignore DIAG during acceleration; act only on the constant-velocity edge.
- DIAG asserts when SG_RESULT <= 2*SGTHRS.
- Preserve homing's save/restore of minSpeed/maxSpeed.

## Approach sketch
Configure stealthChop + TCOOLTHRS below cruise speed + an initial SGTHRS (~50-100).
Accelerate to cruise, ignore DIAG until constant velocity, stop on DIAG rising edge,
zero position. Provide a tuning routine comparing loaded vs unloaded SG_RESULT.
Mirror doHoming from Chr157i4n/TMC2209_Raspberry_Pi.

## Acceptance criteria and tests
- Repeatable position-0 definition against a hard stop within tolerance.
- Homing at too-low speed reproduces the blind-window failure (documents it).
- SGTHRS tuning produces a reliable margin.

## Workflow shape
Implementation sonnet; tests haiku (bench homing rig); review opus (adversarial on
the low-speed blind window and accel-phase false triggers).

## Open questions
None beyond SGTHRS/TCOOLTHRS values, which are per-motor bench-tuned.
