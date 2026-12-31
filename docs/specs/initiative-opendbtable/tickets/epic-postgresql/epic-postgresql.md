---
type: epic
title: "Connect to a PostgreSQL server"
parent: initiative-opendbtable
covers: [CAP-2, CAP-3, CAP-5, CAP-8, CAP-14]
okrs: [OKR-5, OKR-2, OKR-3]
invariants: [INV-1, INV-2, INV-3, INV-4, INV-5, INV-7, INV-8]
sources: [docs/specs/initiative-opendbtable/prd.md]
companions: [docs/specs/initiative-opendbtable/architecture.md, docs/specs/initiative-opendbtable/ux/README.md, docs/specs/initiative-opendbtable/ux/DESIGN.md, docs/specs/initiative-opendbtable/ux/EXPERIENCE.md]
after: [epic-sql-queries, epic-redis, epic-encrypted-connections]
refined: false
risk: high
---

# E09: Connect to a PostgreSQL server

## Description

A person browses and queries a PostgreSQL database with the same screens. It is the first SQL server, with several schemas, many types, and real concurrency.

## Outcome

A person uses the same habits on a file and on a server, and OKR-5 reaches its Good band.

## OKRs

| ID | Measure | Baseline | Passable | Good | Excellent | How Measured | Owning Stories |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OKR-2 | **No frozen window.** Longest gap between two frames while data loads, a query runs, or a person scrolls | Not measured | ≤ 100 ms | ≤ 50 ms | ≤ 17 ms | Frame timings recorded by the same benchmark, before each release | Measured by E01 benchmark, run again on this epic |
| OKR-3 | **Stop means stop.** Time from pressing Stop to a session that accepts the next query (p95 of 20 runs) | Not measured | ≤ 1 s | ≤ 300 ms, with at most 5 of the 20 queries abandoned | ≤ 100 ms, with none abandoned | Benchmark with the slow-query set, before each release | Measured by E03 benchmark |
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

- The PostgreSQL driver passes every applicable case of the shared driver suite (OKR-5 Good band is reached).
- A read-only session cannot change data, even through a function call, within the limits written in the documentation (INV-3).
- Stop also ends the query on the server.

## Boundaries

- Non-goal: administration of users, roles, and backups.
- Non-goal: other engines that speak the same protocol; owner: E12.

## References

- parent — [initiative-opendbtable.md](../../initiative-opendbtable.md), section Capabilities
- prd — [prd.md](../../prd.md), epic E09
- architecture — [architecture.md](../../architecture.md#capability-map), line E09

## Notes

- Assumption: a server-side read-only transaction is the main guard; it does not stop every side effect.
- Unknown: the Blood client shows no function that cancels a running query; Stop may need a second connection.
- Assumption: the client reaches IPv4 addresses only.
- Parked: the detailed requirements and the list of stories are written when this epic starts, from the points saved for it in the PRD.
