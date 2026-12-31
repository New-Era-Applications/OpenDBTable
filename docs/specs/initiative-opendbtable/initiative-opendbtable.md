---
type: initiative
title: "People look into any database safely, in one desktop app"
okrs: [OKR-1, OKR-2, OKR-3, OKR-4, OKR-5]
sources: [docs/specs/initiative-opendbtable/prd.md, docs/specs/initiative-opendbtable/brief.md]
companions: [docs/specs/initiative-opendbtable/architecture.md, docs/specs/initiative-opendbtable/ux/README.md, docs/specs/initiative-opendbtable/ux/DESIGN.md, docs/specs/initiative-opendbtable/ux/EXPERIENCE.md]
risk: high
---

# People look into any database safely, in one desktop app

## Description

When this initiative is complete, a person opens SQL and NoSQL databases in the same window, on macOS, Windows, or Linux. Reading never changes the data, and writing always waits for a confirmation. The reasons are in the [brief](brief.md) and the [PRD](prd.md).

## Outcome

A person who meets a database they do not know understands it within minutes, inside the OKR-1 and OKR-4 Good bands, and never changes it by accident.

## OKRs

| ID | Measure | Baseline | Passable | Good | Excellent | How Measured | Owning Children |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OKR-1 | **Time to first rows.** Time from confirming a file to the first page of rows on screen (p95 of 20 runs) | Not measured; no such feature exists | ≤ 2 s | ≤ 1 s | ≤ 300 ms | Benchmark on the reference computer with the 1 GB reference SQLite file, before each release; the first run after a restart of the computer is reported apart | E01, E11 |
| OKR-2 | **No frozen window.** Longest gap between two frames while data loads, a query runs, or a person scrolls | Not measured | ≤ 100 ms | ≤ 50 ms | ≤ 17 ms | Frame timings recorded by the same benchmark, before each release | E01, E03, E04, E05, E06, E09, E10, E11 |
| OKR-3 | **Stop means stop.** Time from pressing Stop to a session that accepts the next query (p95 of 20 runs) | Not measured | ≤ 1 s | ≤ 300 ms, with at most 5 of the 20 queries abandoned | ≤ 100 ms, with none abandoned | Benchmark with the slow-query set, before each release | E01, E03, E09 |
| OKR-4 | **First use without help.** People, out of 5 who have never used the app, who open the sample file and run a query within 5 minutes without help | No sessions held | 3 of 5 | 4 of 5 | 5 of 5 | Observed sessions with volunteers, before the first public release and after each redesign | E01, E02, E03, E07, E11 |
| OKR-5 | **Engines that really work.** Engines that pass every applicable case of the shared driver suite | 0 | 1 SQL and 1 NoSQL | 2 SQL and 1 NoSQL | 3 SQL and 2 NoSQL | Suite result, on every change to a driver and before each release | E01, E05, E08, E09, E12 |

## Capabilities

| ID | Capability | Owning Children | OKRs Moved |
| --- | --- | --- | --- |
| CAP-1 | Open a SQLite file | E01 | OKR-1, OKR-4 |
| CAP-2 | See what a database contains: tables, views, keys, or equivalents | E01, E05, E09 | OKR-4 |
| CAP-3 | Read data page by page | E01, E04, E05, E09 | OKR-1, OKR-2 |
| CAP-4 | Save, edit, order, and delete connections | E02 | OKR-4 |
| CAP-5 | Write, run, and stop a query | E03, E09 | OKR-2, OKR-3, OKR-4 |
| CAP-6 | Find a previous query | E03 | OKR-4 |
| CAP-7 | Filter, sort, inspect, and copy data | E04 | OKR-2 |
| CAP-8 | Connect to a server, test the connection, and understand a failure | E05, E08, E09 | OKR-5 |
| CAP-9 | Protect saved secrets | E05, E11 | OKR-4 |
| CAP-10 | Change data with confirmation | E06 | OKR-2 |
| CAP-11 | Install the app and move to a newer version | E07 | OKR-4 |
| CAP-12 | Reach remote servers through encryption or an SSH tunnel | E08 | OKR-5 |
| CAP-13 | Import and export data | E10 | OKR-2 |
| CAP-14 | Add an engine behind one shared contract | E01, E05, E09, E12 | OKR-5 |
| CAP-15 | Work on macOS, Windows, and Linux | E11 | OKR-4 |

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

- OKR-1 to OKR-5 are at the Good band or better in a published release report.
- Every invariant has at least one automated test, and each test fails when its rule is broken on purpose.
- The app works on the three target systems, with every gap published.
- At least two SQL engines and one NoSQL engine pass the shared driver suite.
- A person outside the project has added an engine by following the guide.

## Boundaries

- Non-goal: administration of servers, users, and backups.
- Non-goal: accounts, synchronization, and usage statistics.
- Non-goal: a date or an order of release for the platforms and the engines; owner: repository owner (OQ-1).
- Touch point: the public [README](../../../README.md) — it says what is available, and these specs do not change it.

## References

- prd — [prd.md](prd.md), sections OKRs, Invariants, and Capabilities Matrix
- architecture — [architecture.md](architecture.md), AD-1 to AD-13
- design — [ux/README.md](ux/README.md)
- children — [tickets/tickets.toml](tickets/tickets.toml)
- existing code — [Architecture](../../architecture.md)

## Notes

- Decision 2026-12-31: the repository owner asked that every question of the method be answered in their place. The answers are listed in the [PRD](prd.md#assumptions).
- Open question: OQ-1 to OQ-7 in the [PRD](prd.md#deferred-decisions-and-risks).
- Decision 2027-01-01: the repository owner asked that the interface follow the style of the first mockups. [ux/README.md](ux/README.md#what-comes-from-the-mockups) says what was taken.
- Assumption: every document stays a draft until the repository owner accepts it.
