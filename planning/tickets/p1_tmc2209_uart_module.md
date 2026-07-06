# tmc2209: single-wire UART driver module

Phase: 1
Depends on: nothing (independent of the encoder track)
Written: 2026-07-06 at HEAD beb9748547
Revalidated: (none yet)

## Context
Foundation for the without-encoder fault-detection track. Provides runtime driver
configuration and the UART transport that StallGuard homing (P2) builds on.
See [[20260706_tmc2209.md]]. Closes Q6.

## Scope
In scope: a `smartstepper/tmc2209.py` module — single-wire half-duplex UART
transport, CRC-8-ATM, datagram read/write, node addressing (0-3), and a high-level
config API (motor current via IHOLD_IRUN, microstepping via CHOPCONF MRES+intpol,
stealthChop/spreadCycle via GCONF).
Out of scope: StallGuard/DIAG homing and SG_RESULT monitoring (P2).

## Files and anchors
- New file `smartstepper/tmc2209.py`.
- Integrates alongside `smartstepper/smartStepper.py` (which owns STEP/DIR via
  PIO); TMC2209 UART only configures, it does not drive steps.
- Existing 4-instance ceiling (CLAUDE.md) matches TMC's 4 UART addresses (MS1/MS2).

## Design constraints
- Datagram: sync 0x05, node byte, reg byte (write = reg|0x80), 32-bit data MSB-first
  (writes), CRC-8-ATM poly 0x07 over all preceding bytes. Read request 4 bytes →
  8-byte reply (node 0xFF). Reads echo on the shared line — account for the echo.
- Registers: GCONF 0x00 (pdn_disable bit6=1, mstep_reg_select bit7=1,
  en_SpreadCycle bit2), IFCNT 0x02 (write-verify), IHOLD_IRUN 0x10, CHOPCONF 0x6C
  (TOFF 0-3, vsense 17, MRES 24-27 = 256>>MRES, intpol 28), DRV_STATUS 0x6F.
- Verify writes via IFCNT increment.
- MicroPython-only; ASCII; ruff.

## Approach sketch
Port register/CRC logic from Chr157i4n/TMC2209_Raspberry_Pi (Python, closest fit;
has doHoming for P2). Q6 physical layer: default to a hardware UART with TX→PDN_UART
through a ~1k series resistor and RX tapped on the shared line; fall back to a PIO
software half-duplex UART if echo handling proves fragile.

## Acceptance criteria and tests
- Write→read-back round-trip on GCONF/CHOPCONF/IHOLD_IRUN with IFCNT incrementing.
- Microstep change observably alters step granularity (logic analyzer).
- Current change observable (motor torque / DRV_STATUS CS_ACTUAL).
- CRC rejects a corrupted reply.

## Workflow shape
Implementation sonnet (port register/CRC); tests haiku (round-trip + HIL); review
opus (adversarial on CRC, echo handling, half-duplex timing).

## Open questions
Q6 (UART physical layer).
