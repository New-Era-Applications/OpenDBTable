---
type: epic
title: "Grow the list of engines"
parent: initiative-opendbtable
covers: [CAP-14]
okrs: [OKR-5]
invariants: [INV-1, INV-2, INV-3, INV-4, INV-5, INV-7, INV-8]
sources: [docs/specs/initiative-opendbtable/prd.md]
companions: [docs/specs/initiative-opendbtable/architecture.md, docs/specs/initiative-opendbtable/ux/README.md, docs/specs/initiative-opendbtable/ux/DESIGN.md, docs/specs/initiative-opendbtable/ux/EXPERIENCE.md]
after: [epic-encrypted-connections, epic-postgresql]
refined: false
risk: high
---

# E12: Grow the list of engines

## Description

Contributors add engines from the README's list of goals, one package at a time, and each one proves itself with the same suite.

## Outcome

Adding an engine no longer needs a change to the screens or to the other engines, and OKR-5 reaches its Excellent band.

## OKRs

| ID | Measure | Baseline | Passable | Good | Excellent | How Measured | Owning Stories |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OKR-5 | **Engines that really work.** Engines that pass every applicable case of the shared driver suite | 0 | 1 SQL and 1 NoSQL | 2 SQL and 1 NoSQL | 3 SQL and 2 NoSQL | Suite result, on every change to a driver and before each release | Measured by the shared suite |

## Invariants

- **INV-1 — Read-only by default:** OpenDBTable shall open every session in read-only mode, including a session whose previous opening used write mode.
- **INV-2 — No surprise writes:** OpenDBTable shall send a change to a database only after a person confirms the exact change shown on screen.
- **INV-3 — Reading changes nothing:** WHILE a session is in read-only mode, OpenDBTable shall leave the stored data of the database unchanged; for a SQLite file, the main file and its `-wal` file stay byte-identical unless another program changes them.
- **INV-4 — Secrets stay secret:** OpenDBTable shall keep a secret only in the credential store of the operating system or in memory for the length of a session, and shall exclude it from files, history, messages, and copied details.
- **INV-5 — No secret or data in the clear:** IF a server is not on the same computer and the connection is not encrypted and verified, THEN OpenDBTable shall refuse to connect before it sends any data.
- **INV-7 — Failures are explained:** IF an operation fails, THEN OpenDBTable shall state what failed, whether data changed, and what the person can do next.
- **INV-8 — Database content is only text:** OpenDBTable shall display names, values, and messages that come from a database as plain text, and shall never run or interpret them.

## Done when

- A contributor adds an engine by following a guide, without a change outside its package and the list of engines.
- Each supported engine has a public page of what works, produced by the suite.
- OKR-5 reaches its Excellent band.

## Boundaries

- Non-goal: a promise that all 150 goals will be reached.
- Non-goal: engines loaded from outside the app while it runs.

## References

- parent — [initiative-opendbtable.md](../../initiative-opendbtable.md), section Capabilities
- prd — [prd.md](../../prd.md), epic E12
- architecture — [architecture.md](../../architecture.md#capability-map), line E12

## Notes

- Assumption: demand in public issues, an available client, and a free test server decide the order.
- Unknown: Blood 0.0.28 has no client for MongoDB or MySQL in its own catalog.
- Parked: the detailed requirements and the list of stories are written when this epic starts, from the points saved for it in the PRD.
