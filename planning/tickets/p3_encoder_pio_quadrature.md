# encoder: ABZ quadrature PIO decoder (EncoderCounter)

Phase: 3
Depends on: nothing (independent of TMC track; parallelizable with P1/P2)
Written: 2026-07-06 at HEAD beb9748547
Revalidated: (none yet)

## Context
Hardware-rate incremental position from the MT6835 ABZ output, decoded in PIO on a
free SM, read via the established DMA-to-buffer idiom. Gateway to the position-truth
track. See [[20260706_pio_budget_homing.md]], [[20260706_mt6835_quadrature.md]].
Closes Q7.

## Scope
In scope: a new `EncoderCounter` class — quadrature `asm_pio` decoder maintaining a
signed count, claiming a free SM, DMA copy of the count to a 1-word buffer, `.value`
property (signed via `_OFFSET`), and a live-writable setter for re-zeroing.
Out of scope: SPI absolute read / self-cal (sibling `p3_mt6835_spi_driver`);
comparison against commanded position (P4).

## Files and anchors
- New class (e.g. `smartstepper/encoderCounter.py`), modeled on
  `smartstepper/pulseCounter.py`.
- Copy idioms from pulseCounter.py: `_OFFSET = 1<<31` (:47), preload via
  `sm.put()` + `sm.active(1)` (:127-128), `mov(isr,x)`/`push(noblock)` (:192-193),
  chained-DMA RX-FIFO → 1-word buffer read (:88-122), `.value` = `buf[0]-_OFFSET`
  (:208).
- Free SM budget (CONFIRMED): PIO0 SM2-3 or PIO1 SM6-7. Use the same pre-increment
  class-counter claim idiom (pulseCounter.py:45,56-61).

## Design constraints
- The reference pico-examples quadrature program keeps count in Y with continuous
  `push(noblock)`; adapt it to this project's X-based idiom or keep Y — either is
  fine as long as the read path matches.
- Two inputs (A, B) via `in_base` pair (PulseCounter uses in_base+jmp_pin).
- Instruction memory (M2 — the earlier "<16 instr fits" was optimistic): 32 slots/PIO;
  PulseCounter=12, PulseGenerator=15. The pico-examples 4x decoder is a 16-entry jump
  table + update code (~24 instr) AND needs `.origin 0` — it fits NEITHER PIO0 (15
  used) NOR PIO1 (12 used) alongside the existing programs, and `.origin 0` conflicts
  with MicroPython's placement when programs share a block. Q7 MUST, at revalidation
  before implementation, name a compact NON-table decoder variant, state its exact
  instruction count and worst-case cycle count, and recompute the edge-rate ceiling.
- Edge rate (recompute per the chosen variant): the ~12.5 M counts/s figure assumes
  the 10-cycle table decoder; a compact variant has a longer worst-case loop and a
  lower ceiling. At 16384 PPR, 50 rev/s = 3.28 M/s — confirm margin against the ACTUAL
  variant, not the table decoder. 32-bit count wraps at 32768 revs; relative deltas
  are two's-complement-safe.
- MicroPython-only; ASCII; ruff.

## Approach sketch
Adapt the pico-examples 4x quadrature decoder into an `asm_pio` mirroring
PulseCounter's structure (invert/dec/invert for the decrement direction). Claim a
free SM, wire DMA identically to PulseCounter, expose `.value`/setter with `_OFFSET`.

## Acceptance criteria and tests
- Count increments/decrements correctly for both rotation directions (sign correct).
- Count matches manual shaft rotation (N revs → N*counts/rev).
- Holds count at max test edge rate with no loss.
- pio_emulation run of the decoder opcodes validates the state transitions.

## Workflow shape
Implementation sonnet (PIO asm); tests haiku (pio_emulation + bench); review opus
(adversarial on count sign, missed transitions at high rate, wrap).

## Open questions
Q7 (host PIO + instruction headroom).
