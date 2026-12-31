---
type: epic
title: "Move data in and out"
parent: initiative-opendbtable
covers: [CAP-13]
okrs: [OKR-2]
invariants: [INV-2, INV-4, INV-7, INV-8]
sources: [docs/specs/initiative-opendbtable/prd.md]
companions: [docs/specs/initiative-opendbtable/architecture.md, docs/specs/initiative-opendbtable/ux/README.md, docs/specs/initiative-opendbtable/ux/DESIGN.md, docs/specs/initiative-opendbtable/ux/EXPERIENCE.md]
after: [epic-explore-data, epic-safe-editing]
refined: false
risk: medium
---

# E10: Move data in and out

## Description

A person exports a table or a result to a file, and imports a file into a table after a preview.

## Outcome

A person takes data to another tool and back without losing a value.

## OKRs

| ID | Measure | Baseline | Passable | Good | Excellent | How Measured | Owning Stories |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OKR-2 | **No frozen window.** Longest gap between two frames while data loads, a query runs, or a person scrolls | Not measured | ≤ 100 ms | ≤ 50 ms | ≤ 17 ms | Frame timings recorded by the same benchmark, before each release | Measured by E01 benchmark, run again on this epic |

## Invariants

- **INV-2 — No surprise writes:** OpenDBTable shall send a change to a database only after a person confirms the exact change shown on screen.
- **INV-4 — Secrets stay secret:** OpenDBTable shall keep a secret only in the credential store of the operating system or in memory for the length of a session, and shall exclude it from files, history, messages, and copied details.
- **INV-7 — Failures are explained:** IF an operation fails, THEN OpenDBTable shall state what failed, whether data changed, and what the person can do next.
- **INV-8 — Database content is only text:** OpenDBTable shall display names, values, and messages that come from a database as plain text, and shall never run or interpret them.

## Done when

- A table exported and imported again holds the same values, including NULL, empty text, and binary values.
- An export of 1,000,000 rows keeps the window inside the OKR-2 Good band and can be stopped.
- A failed import leaves the table unchanged (INV-2).

## Boundaries

- Non-goal: scheduled jobs.
- Non-goal: copying a whole database from one engine to another.

## References

- parent — [initiative-opendbtable.md](../../initiative-opendbtable.md), section Capabilities
- prd — [prd.md](../../prd.md), epic E10
- architecture — [architecture.md](../../architecture.md#capability-map), line E10

## Notes

- Assumption: export matters more than import and comes first inside this epic.
- Parked: the detailed requirements and the list of stories are written when this epic starts, from the points saved for it in the PRD.
