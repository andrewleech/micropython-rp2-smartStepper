# Context & Design Rules — Closed-Loop / ADRC Roadmap

Date: 2026-07-06 · HEAD: beb9748547

## Goal

Extend micropython-rp2-smartStepper from open-loop DMA/PIO motion into a
closed-loop-capable system using TMC2209 drivers and an optional MT6835 magnetic
encoder, adding Active Disturbance Rejection Control (ADRC) where feedback allows.

## Hardware baseline

- **MCU**: RP2040 initial target, 2 axes (leaves PIO0 SM2-3, PIO1 SM6-7 free).
  RP2350 (PIO2 = 4 more SMs) is the path to 4 axis + 4 encoder later.
- **Drivers**: TMC2209 — single-wire UART (address-selected, shared bus), DIAG pin.
- **Encoder (optional extra)**: MT6835 — 21-bit SPI absolute, 16384 PPR ABZ,
  on-chip self-calibration. Same price as lower-tier parts so specced as the
  optimal option.

## Two feature tracks

- **Without encoder** (TMC2209 only): runtime driver config, StallGuard4
  sensorless homing, stall/collision detection via DIAG IRQ, coarse load
  monitoring. → *fault detection*.
- **With encoder** (MT6835): hardware-rate position via ABZ→PIO quadrature + SPI
  absolute, lost-step detection, auto-recovery, ESO/ADRC observer, verified
  homing, closed-loop position correction via `_replan()`, upgrade path to
  Tier-3 1-2 kHz ADRC control on core1 with DMA ring buffer. → *position truth*.

## Hard prerequisite

The ~35-50 ms gap in `_replan()` (currently under investigation — see commits
e700c55, 602765e, 6f9f553) caps any outer control loop at a few Hz and injects
velocity discontinuities. It must be fixed before closed-loop position correction
(and it strengthens everything else).

**VERIFIED (2026-07-06):** the gap is CPU/allocation, NOT DMA teardown. The fast
stop is ~50 us (pulseGenerator.py:269). The cost is `_buildProfile`
(smartStepper.py:161-232) calling `_accelPoints` twice (lines 215, 230), each a
100-iteration (NB_ACCEL_PTS) Python/native float loop with round()+append, then
`start()` -> `_buildSequence` allocating a fresh `array.array` (possible GC). Fix
direction: precompute the next buffer off the critical path and/or move the hot
loop to viper/C — not a DMA-mode change.

## Settled design rules

- MicroPython-only in `smartstepper/` (machine, rp2, array, asyncio, time, math).
  Host code (tests/, tools/, pio_emulation/) may use CPython extras.
- Preserve the fire-and-forget DMA architecture wherever a feature does not
  strictly require real-time CPU intervention.
- ASCII only in source; format with ruff.
- Coding-workflow model tiering: implementation→sonnet, tests→haiku,
  standard+adversarial review→opus, looped.

## Document index

- `README.md` — operating instructions for a fresh agent (start here).
- `20260706_roadmap.md` — the phased roadmap (phases, current state, open Qs, risks).
- `20260706_*.md` — research reports (one per dimension).
- `tickets/` — per-work-item briefs, stamped Written at date + HEAD SHA.
