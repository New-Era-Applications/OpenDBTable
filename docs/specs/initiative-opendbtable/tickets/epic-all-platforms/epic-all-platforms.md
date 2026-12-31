---
type: epic
title: "Work on macOS, Windows, and Linux"
parent: initiative-opendbtable
covers: [CAP-9, CAP-15]
okrs: [OKR-4, OKR-1, OKR-2]
invariants: [INV-1, INV-2, INV-3, INV-4, INV-5, INV-6, INV-7, INV-8]
sources: [docs/specs/initiative-opendbtable/prd.md]
companions: [docs/specs/initiative-opendbtable/architecture.md, docs/specs/initiative-opendbtable/ux/README.md, docs/specs/initiative-opendbtable/ux/DESIGN.md, docs/specs/initiative-opendbtable/ux/EXPERIENCE.md]
after: [epic-open-sqlite, epic-redis]
refined: false
risk: high
---

# E11: Work on macOS, Windows, and Linux

## Description

The same app works on the three target systems, with the credential store, the keyboard habits, and the accessibility of each. This epic describes what each system still needs; it does not decide the order of the releases.

## Outcome

A person finds the same features and the same safety on each of the three systems.

## OKRs

| ID | Measure | Baseline | Passable | Good | Excellent | How Measured | Owning Stories |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OKR-1 | **Time to first rows.** Time from confirming a file to the first page of rows on screen (p95 of 20 runs) | Not measured; no such feature exists | ≤ 2 s | ≤ 1 s | ≤ 300 ms | Benchmark on the reference computer with the 1 GB reference SQLite file, before each release; the first run after a restart of the computer is reported apart | Measured by E01 |
| OKR-2 | **No frozen window.** Longest gap between two frames while data loads, a query runs, or a person scrolls | Not measured | ≤ 100 ms | ≤ 50 ms | ≤ 17 ms | Frame timings recorded by the same benchmark, before each release | Measured by E01 benchmark, run again on this epic |
| OKR-4 | **First use without help.** People, out of 5 who have never used the app, who open the sample file and run a query within 5 minutes without help | No sessions held | 3 of 5 | 4 of 5 | 5 of 5 | Observed sessions with volunteers, before the first public release and after each redesign | Measured by E07 |

## Invariants

- **INV-1 — Read-only by default:** OpenDBTable shall open every session in read-only mode, including a session whose previous opening used write mode.
- **INV-2 — No surprise writes:** OpenDBTable shall send a change to a database only after a person confirms the exact change shown on screen.
- **INV-3 — Reading changes nothing:** WHILE a session is in read-only mode, OpenDBTable shall leave the stored data of the database unchanged; for a SQLite file, the main file and its `-wal` file stay byte-identical unless another program changes them.
- **INV-4 — Secrets stay secret:** OpenDBTable shall keep a secret only in the credential store of the operating system or in memory for the length of a session, and shall exclude it from files, history, messages, and copied details.
- **INV-5 — No secret or data in the clear:** IF a server is not on the same computer and the connection is not encrypted and verified, THEN OpenDBTable shall refuse to connect before it sends any data.
- **INV-6 — Nothing leaves the computer:** OpenDBTable shall contact only the servers a person chose to connect to, and shall collect no usage data.
- **INV-7 — Failures are explained:** IF an operation fails, THEN OpenDBTable shall state what failed, whether data changed, and what the person can do next.
- **INV-8 — Database content is only text:** OpenDBTable shall display names, values, and messages that come from a database as plain text, and shall never run or interpret them.

## Done when

- The features of the released epics pass the same tests on the three systems.
- Secrets are remembered on each system, or the app clearly offers the session only (INV-4).
- The accessibility floor is met on each system, or the gap is published.

## Boundaries

- Non-goal: phones, tablets, and the web.
- Non-goal: a promise about the order or the date of a release; owner: repository owner (OQ-1).

## References

- parent — [initiative-opendbtable.md](../../initiative-opendbtable.md), section Capabilities
- prd — [prd.md](../../prd.md), epic E11
- architecture — [architecture.md](../../architecture.md#capability-map), line E11

## Notes

- Unknown: in Blood 0.0.28 the window library has no screen reader support on Linux, and Windows is experimental.
- Unknown: in Blood 0.0.28 stored credentials exist only on macOS.
- Unknown: on Linux the window library needs Clang 19 or newer; the project's server runs Ubuntu 24.04, whose standard packages stop at Clang 18.
- Parked: the detailed requirements and the list of stories are written when this epic starts, from the points saved for it in the PRD.
