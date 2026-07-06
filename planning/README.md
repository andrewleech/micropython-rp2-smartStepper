# Planning Folder — Closed-Loop / ADRC Roadmap (operating instructions)

This folder is self-contained. An agent picking it up (possibly without the
phased-roadmap skill) can action the roadmap using only what is here.

## Reading order (fresh agent)

1. This file (`README.md`) — conventions + phase-entry procedure.
2. `00_context.md` — goal, hardware baseline, settled design rules, doc index.
3. `20260706_roadmap.md` — current state, open questions, phases, risks.
4. The current phase in the roadmap, then its tickets in `tickets/`.
5. Research reports `20260706_*.md` as needed for detail.

## Document map

- `00_context.md` — context & settled design rules.
- `20260706_roadmap.md` — the phased roadmap (the spine).
- `20260706_pulsegen_dma.md` — DMA/PulseGenerator + verified replan-gap cause.
- `20260706_profile_multiaxis.md` — control-loop hook points, MultiAxis constraints.
- `20260706_pio_budget_homing.md` — free-SM budget, PIO idiom, homing hooks.
- `20260706_tmc2209.md` — TMC2209 UART/registers/StallGuard.
- `20260706_mt6835_quadrature.md` — MT6835 SPI/ABZ/self-cal + quadrature PIO.
- `20260706_ladrc_eso.md` — discrete LADRC/ESO equations, tuning, cost.
- `20260706_review_findings.md` — adversarial review of the roadmap + resolutions.
- `tickets/` — per-work-item briefs (p0..p8).

## Conventions

- Every document is stamped with its date + HEAD SHA.
- Tickets carry an immutable `Written:` stamp and an append-only `Revalidated:`
  history — never overwrite the Written stamp.
- Open questions use `Qk` numbering in the roadmap; closed ones become dated
  DECIDED entries and are never deleted.
- The roadmap is updated in place, never forked.
- Each executed phase writes a `YYYYMMDD_<topic>.md` progress+learnings report here.

## Phase-entry procedure (MANDATORY before authoring a phase's workflow)

For each ticket in the phase, revalidate against drift since its Written stamp:

1. **Code drift**: `git log --oneline <ticket SHA>..HEAD`, then
   `git diff <ticket SHA>..HEAD -- <the ticket's anchored files>`. Re-resolve every
   file:line anchor against the current tree.
2. **Knowledge drift**: read planning docs dated after the ticket's Written stamp,
   plus any `Qk` closed/reopened since, plus completed phases' progress reports.
3. **Update the ticket in place**: refresh anchors, adjust scope/approach/tests,
   resolve/escalate anything invalidated, then append a `Revalidated:` line
   (date + HEAD SHA + one line on what changed, or "no drift").

Only tickets whose latest Revalidated SHA == current HEAD feed a workflow. Drift
large enough to reshape a ticket is a roadmap update, not a silent rewrite.

## Execution model

Each phase's revalidated tickets are the input to a dynamic multi-agent `Workflow`.
Default coding model tiering: implementation → sonnet, test authoring/running →
haiku, standard + adversarial review → opus, looped (review findings → implementer
fixes → re-test → re-review) until reviews are clean and tests pass. A ticket's own
`## Workflow shape` overrides the default when present.

## Ticket template

See any file in `tickets/` (e.g. `p1_tmc2209_uart_module.md`) as the canonical
shape: Phase / Depends on / Written+Revalidated stamps / Context / Scope / Files and
anchors / Design constraints / Approach sketch / Acceptance criteria and tests /
Workflow shape / Open questions.
