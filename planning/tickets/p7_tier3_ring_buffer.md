# pulseGenerator: Tier-3 DMA ring-buffer streaming + core1 ADRC

Phase: 7 (STRETCH / optional)
Depends on: p6_closed_loop_position
Written: 2026-07-06 at HEAD beb9748547
Revalidated: (none yet)

## Context
A 1-2 kHz control loop on core1 streams step frequency from a DMA ring buffer for
genuine dynamic (tens-of-Hz) disturbance rejection. Largest change; justified only
if loads show dynamics faster than the P6 outer loop can handle, and only pays off
with a high-resolution sensor (MT6835 qualifies). See [[20260706_pulsegen_dma.md]],
[[20260706_ladrc_eso.md]].

## Scope
In scope: DMA ring-buffer / ping-pong streaming mode in `pulseGenerator.py` with a
redesigned completion model; a core1 (`_thread`) control loop topping up the ring
with ESO+ADRC-computed frequencies; reworking `_profile_time`/MultiAxis for
non-precomputable duration.
Out of scope: everything already delivered by P0-P6 (this is an alternative,
higher-bandwidth actuation path, not a replacement for fault detection).

## Files and anchors
- `smartstepper/pulseGenerator.py:166-178` `_configureDMA` — currently
  `pack_ctrl(size, inc_read, inc_write, treq_sel)` only, single linear buffer, no
  ring/chain. Add ring_size/ring_sel (power-of-2 aligned) or chain_to ping-pong.
- `smartstepper/pulseGenerator.py:143-156` `_buildSequence` — the `[len,n-1,...,0,0]`
  sentinel encoding; a refilled ring never presents the 0,0 sentinel.
- `smartstepper/pulseGenerator.py:114-131` completion model
  (`dma.active() or _pulseLength != 0`) — must be redesigned; `dma.active()` stays
  True forever on a continuous ring.
- `smartstepper/smartStepper.py:234-248` `_profile_time` and
  `smartstepper/multiaxis.py` — move duration no longer exactly precomputable.

## Design constraints
- RP2 ring wrap needs a power-of-2-sized, aligned buffer; `array.array` gives no
  alignment guarantee → prefer chain_to ping-pong, or an aligned allocation.
- Segment granularity: a refill mid-segment isn't seen until the segment ends;
  streaming only helps if segments stay short, which multiplies RX-FIFO echo + IRQ
  load — budget it.
- core1 loop must be isolated from GC/asyncio jitter; ESO in viper/C.
- RP2350 preferred (FPU); RP2040 with viper fixed-point.

## Approach sketch
Implement ping-pong (two buffers, chain_to) so the FIFO never drains; redefine
completion as "controller declares done" rather than the sentinel. core1 runs the
ESO+ADRC and writes the next frequency each tick. Define a new MultiAxis sync
strategy for streamed motion (start still hardware-simultaneous; mid-move sync needs
cross-coupled control, cf. contour-error ADRC).

## Acceptance criteria and tests
- Sustained streaming with no FIFO underrun over long moves.
- Dynamic disturbance rejected at a bandwidth measurably above P6.
- core1/GC isolation verified (no jitter-induced underruns).
- MultiAxis streamed sync strategy defined and tested.

## Workflow shape
Implementation sonnet + C usermod; tests haiku; review opus (adversarial on FIFO
underrun, ring alignment, core1/GC interaction, MultiAxis desync).

## Open questions
Whether P7 is needed at all — decide from P6 residual-error measurements under real
loads. Completion-model redesign details. MultiAxis streamed-sync approach.
