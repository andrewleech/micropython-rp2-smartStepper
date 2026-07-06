# adrc: Extended State Observer (observer-only detection)

Phase: 5
Depends on: p3_encoder_pio_quadrature, p3_mt6835_spi_driver
Written: 2026-07-06 at HEAD beb9748547
Revalidated: (none yet)

## Context
A discrete ESO estimates the lumped disturbance z3 from encoder position +
commanded input, giving a low-speed load/collision/jam signal that StallGuard
misses. No loop closed — validates the ESO math, numeric approach (Q2), and timing
jitter before granting any control authority. See [[20260706_ladrc_eso.md]].
Closes Q2.

## Scope
In scope: a **2nd-order velocity ESO** (M1 — see below), a periodic driver (fixed
timer or `_thread`) at 500 Hz-1 kHz, and disturbance-state thresholding + debounce
emitting a fault event; plus an explicit core1-jitter de-risk experiment (M9).
Out of scope: any control law that acts on the estimate (P6); DMA ring streaming (P7).

## Model choice (M1 — corrects the earlier 3rd-order-fed-by-frequency mismatch)
The actuator command is a step *frequency* (a velocity). A 3rd-order POSITION ESO
driven by a frequency is the wrong model order — `b0` loses meaning and the mismatch
lands in the disturbance state, muddying the very signatures this phase detects. The
research report ([[20260706_ladrc_eso.md]] §5.2) recommends the **2nd-order velocity
ESO** for observer-only detection: `z1 ≈ velocity`, `z2 ≈ disturbance`, `u` =
commanded frequency. Use that pairing. (The 3rd-order position ESO would need `u` =
commanded *acceleration* — the derivative of the profile frequency, which the code
does not currently expose; 20260706_profile_multiaxis.md notes there is no commanded
profile stream.)

## Files and anchors
- New file `smartstepper/adrc.py` (ESO); consumes `EncoderCounter.value` (P3),
  differenced to velocity, and `u` = commanded frequency (`pulseGenerator.freq`,
  pulseGenerator.py:134-141).
- Fault event consumed by the same stop path as `p2_stall_collision_detect`
  (smartStepper.py:571-593).

## Design constraints
- 2nd-order discrete ESO (forward Euler; ZOH form if wo*T large):
  `e = y - z1; z1 += T*z2 + T*b0*u + T*beta1*e; z2 += T*beta2*e`
  with `beta1 = 2*wo`, `beta2 = wo^2` (poles at (s+wo)^2). y = measured velocity.
- b0 within ~2x is enough (error absorbed into z2). Estimate b0 ≈ Kt/J or
  empirically Δ(y')/Δu.
- RP2040 has NO FPU → viper Q16.16. Run z1 in velocity and the observer in
  ERROR/DELTA coordinates, not absolute position — Q16.16's ±32768 integer range
  overflows against absolute encoder counts (65536/rev) long before beta scaling
  matters (m4). RP2350 has FPU → float acceptable.
- Precompute all coefficients when wc/wo/b0 change; feed saturated u back
  (anti-windup) even though the loop is open in this phase.
- Detection: threshold `|z2 - baseline|` or `dz2/dt = beta2*e` with N-sample
  debounce. Collision = one-sided ramp/step; jam = plateau; missed steps = sawtooth.
- Timing (m6): budget the per-segment `_pulseLengthISR` burst (pulseGenerator.py:
  102-112, one Python soft-IRQ per segment — 100 during an accel ramp) as jitter
  competing with the ESO tick.

## Approach sketch
Implement the 2nd-order ESO in viper fixed-point (error coords) with a float
reference for host validation. Drive it from a timer callback or `_thread`. Log the
disturbance state and compare against induced-fault signatures. Then run the M9
experiment below before trusting core1 for P7.

## Acceptance criteria and tests
- Disturbance-state baseline stable under normal motion.
- Induced collision/jam produce predicted signatures; low-speed collision caught
  where StallGuard is blind.
- **Loop-tick jitter measured against a STATED numeric budget** (e.g. < 10% of the
  sample period) INCLUDING the `_pulseLengthISR` accel-ramp burst (m6).
- **M9 experiment**: measure core1 `_thread` tick jitter while core0 runs GC + a
  filesystem write — a `_thread` viper loop is inside the VM and is frozen during
  core0 flash access (multicore lockout) and not guaranteed immune to core0 GC. This
  is the phase that proves/disproves core1 isolation before P7 relies on it.
- Fixed-point result matches the float reference within tolerance; no z1 overflow
  under a full-speed multi-rev move (m4).

## Workflow shape
Implementation sonnet (viper/C ESO); tests haiku (signature rig + host float ref +
jitter-under-core0-load rig); review opus (adversarial on fixed-point overflow of z1
in absolute vs error coords (m4), beta scaling, and discretization stability at the
chosen wo*T).

## Open questions
Q2 (numeric implementation) — decide viper vs C vs float from measured cost/jitter;
provisionally decided in P0, confirmed here (m1 decide-then-confirm).
The M9 core1-isolation result decides whether P7's core1 streaming loop is viable in
`_thread` or needs a C-level core1 executable.
