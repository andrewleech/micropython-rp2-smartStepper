# Research: Motion-profile & Multi-axis layer — control-loop hooks

Date: 2026-07-06 · HEAD: beb9748547
(Authored by main agent from read-only Explore findings.)

## (a) Reading commanded position/speed "now"

The system is fully open-loop feed-forward; there is no *commanded* setpoint stream.
Instantaneously readable:

- **Measured position** — `SmartStepper.position` getter, `smartStepper.py:398-404`,
  reads the DMA-updated hardware counter (`pulseCounter.value`, `pulseCounter.py:201-208`,
  updated every step edge). Actual step count, not a commanded profile point.
- **Instantaneous speed** — `SmartStepper.speed` getter, `smartStepper.py:332-338`,
  derived from the PIO's current half-period `pulseGenerator.freq`
  (`pulseGenerator.py:134-141`). Reflects the segment the PIO is currently emitting.
- **Direction** — `smartStepper.py:340-343`. **Target** — `smartStepper.py:390-396`.
- **Is-moving** — `smartStepper.py:418-421` -> `pulseGenerator.moving`
  (`pulseGenerator.py:115-131`; true while `_dma.active()` or `_pulseLength != 0`).

No exposed "commanded position at time t". The profile is precomputed as
`(freq, nbPulses)` tuples streamed by DMA; nothing tracks progress along it except
the measured counter. A controller must reconstruct the expected trajectory itself
to compute following error.

## (b) Injecting a correction — reusable vs needs-adding

Reusable today:
- **`SmartStepper._replan()`** — `smartStepper.py:595-618`. The one existing
  "correct mid-move" primitive: captures current speed, fast-stops PIO/FIFO, reads
  accurate position from the counter, rebuilds the profile toward the *same*
  `_target`, restarts. ~35 ms gap. Triggered by `minSpeed`/`maxSpeed`/`acceleration`
  setters (`smartStepper.py:290-306, 315-330, 353-362`). Natural hook for a slow
  outer correction loop, but re-plans to the original target, not a new setpoint.
- **`pulseCounter.value` setter** — `pulseCounter.py:210-226`. Can rewrite the
  position register *while moving* (effective at top of next step loop). The only
  true "inject while running" primitive, but shifts coordinate origin, not the
  trajectory; 4-deep FIFO caveat.
- **`stop()` / `stop(emergency=True)`** — `smartStepper.py:571-593`.
- **`_buildProfile` / `_prepare_move` with `forced_peak`** — `smartStepper.py:161-232,
  519-569` — compose an arbitrary corrected profile before restart.

Needs adding for real closed-loop:
- A `moveTo`/replan variant accepting a **new target mid-move** (`moveTo` blocks while
  moving `smartStepper.py:478-479`; `_replan` only re-aims at stored `_target`).
- A way to read the **commanded profile position** (currently unavailable).
- An override for the position setter's while-moving block (`smartStepper.py:413-414`)
  to re-datum without stopping (counter supports it; wrapper forbids it).

## MultiAxis straight-line guarantee & what breaks under correction

`MultiAxis.move()` (`multiaxis.py:47-95`): computes each axis's actual duration
`_profile_time()` (`smartStepper.py:234-248`), takes `T_dominant = max(...)`
(`multiaxis.py:79`), binary-searches each subordinate axis's `forced_peak` so its
`_profile_time` == `T_dominant` (`_find_vpeak_for_time`, `multiaxis.py:101-141`),
fires all prepared DMA channels in one write to
`_DMA_MULTI_CHAN_TRIGGER = 0x50000430` (`multiaxis.py:26, 94-95`).

Closed-loop correction on one axis breaks:
- **Precomputed T_dominant fixed at launch.** Per-axis `_replan()` re-derives its
  profile with no knowledge of `T_dominant`; corrected axis finish time drifts, path
  bends.
- **Simultaneous-start is one-shot.** Sync exists only at the trigger write; no
  runtime cross-axis coupling.
- **`_replan`'s ~35 ms gap** on one axis while others stream destroys interpolation.
- Subordinate `forced_peak` assumes no accel/target change.

## "Not while moving" constraints & moving detection

Blocks: `position` setter `413-414`; `stepsPerUnit` `372-373`; `reverse` `385-386`;
`jog` `432-433`; `moveTo` `478-479`; `_prepare_move` `538-539`. `stop` requires
moving `580-581`. Mid-move allowed: `minSpeed`/`maxSpeed`/`acceleration` (call
`_replan`).

"Moving" = `pulseGenerator.moving` = `_dma.active() or _pulseLength != 0`;
`_pulseLength` zeroed by sentinel-push ISR only after PIO drains FIFO (avoids
premature done).

## Finish-time alignment & dependence on exact duration

Alignment is by construction at launch; relies on move duration being precomputable.
`_profile_time` sums real integer-rounded PIO segment durations
(`smartStepper.py:234-248`) for accuracy. `_find_vpeak_for_time` raises if
`T_dominant > distance/v_min` (`multiaxis.py:124-130`). **No runtime finish-time
feedback or trim** — exactly the gap a closed-loop layer fills.

## Net for the roadmap

Reusable correction primitive: `_replan()` (single-axis, re-aims stored target) +
live-writable `pulseCounter.value`. Both single-axis, blind to MultiAxis's
precomputed `T_dominant`. Closed-loop correction violates three MultiAxis
assumptions — fixed launch-time `T_dominant`, one-shot trigger with no runtime
coupling, `_replan`'s stop/rebuild gap — so synchronized straight-line motion needs
a new MultiAxis-aware replan path.
