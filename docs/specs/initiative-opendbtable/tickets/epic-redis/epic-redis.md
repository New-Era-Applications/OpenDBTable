---
type: epic
title: "Connect to a Redis server"
parent: initiative-opendbtable
covers: [CAP-2, CAP-3, CAP-8, CAP-9, CAP-14]
okrs: [OKR-2, OKR-5]
invariants: [INV-1, INV-3, INV-4, INV-5, INV-6, INV-7, INV-8]
sources: [docs/specs/initiative-opendbtable/prd.md]
companions: [docs/specs/initiative-opendbtable/architecture.md, docs/specs/initiative-opendbtable/ux/README.md, docs/specs/initiative-opendbtable/ux/DESIGN.md, docs/specs/initiative-opendbtable/ux/EXPERIENCE.md]
after: [epic-open-sqlite, epic-saved-connections]
refined: true
risk: high
---

# E05: Connect to a Redis server

## Description

A person connects to a Redis server on the same computer, browses its keys, and reads their values. Redis is the first NoSQL engine and the first one with an address and a password, so this epic also brings the connection test and the storage of secrets.

## Outcome

A person browses a Redis database with the same habits as a SQLite file, and their password never reaches a file.

## OKRs

| ID | Measure | Baseline | Passable | Good | Excellent | How Measured | Owning Stories |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OKR-2 | **No frozen window.** Longest gap between two frames while data loads, a query runs, or a person scrolls | Not measured | ≤ 100 ms | ≤ 50 ms | ≤ 17 ms | Frame timings recorded by the same benchmark, before each release | S1 |
| OKR-5 | **Engines that really work.** Engines that pass every applicable case of the shared driver suite | 0 | 1 SQL and 1 NoSQL | 2 SQL and 1 NoSQL | 3 SQL and 2 NoSQL | Suite result, on every change to a driver and before each release | S1 |

## Invariants

- **INV-1 — Read-only by default:** OpenDBTable shall open every session in read-only mode, including a session whose previous opening used write mode.
- **INV-3 — Reading changes nothing:** WHILE a session is in read-only mode, OpenDBTable shall leave the stored data of the database unchanged; for a SQLite file, the main file and its `-wal` file stay byte-identical unless another program changes them.
- **INV-4 — Secrets stay secret:** OpenDBTable shall keep a secret only in the credential store of the operating system or in memory for the length of a session, and shall exclude it from files, history, messages, and copied details.
- **INV-5 — No secret or data in the clear:** IF a server is not on the same computer and the connection is not encrypted and verified, THEN OpenDBTable shall refuse to connect before it sends any data.
- **INV-6 — Nothing leaves the computer:** OpenDBTable shall contact only the servers a person chose to connect to, and shall collect no usage data.
- **INV-7 — Failures are explained:** IF an operation fails, THEN OpenDBTable shall state what failed, whether data changed, and what the person can do next.
- **INV-8 — Database content is only text:** OpenDBTable shall display names, values, and messages that come from a database as plain text, and shall never run or interpret them.

## Requirements

- **E05-REQ-01 — Describe a server:** WHEN a person adds a Redis connection, OpenDBTable shall ask for an address, a port, a database number, and an optional user name and password.
- **E05-REQ-02 — Test before saving:** WHEN a person tests a connection, OpenDBTable shall report success with the server version, or the reason of the failure.
- **E05-REQ-03 — Tell failures apart:** IF a connection fails, THEN OpenDBTable shall say whether the server was unreachable, refused the sign-in, or did not answer within 10 seconds.
- **E05-REQ-04 — Refuse a remote server:** IF the address is neither the word `localhost` nor a numeric loopback address, THEN OpenDBTable shall refuse to connect without looking the name up, and say that encrypted connections are not available yet.
- **E05-REQ-05 — List keys in batches:** WHEN a session opens, OpenDBTable shall list keys in batches with `SCAN`, and never with `KEYS`.
- **E05-REQ-06 — Search keys:** WHEN a person enters a key pattern, OpenDBTable shall list only the keys that match it.
- **E05-REQ-07 — Show each key once:** WHEN `SCAN` returns a key that is already listed, OpenDBTable shall keep a single entry for it.
- **E05-REQ-08 — Show any key name:** IF a key name is not valid text, THEN OpenDBTable shall show it in an escaped form and still open it.
- **E05-REQ-09 — Send only reading commands:** WHILE a session is read-only, the Redis driver shall send only commands from its list of reading commands.
- **E05-REQ-10 — Read a key:** WHEN a person opens a string, hash, list, set, sorted set, or stream, OpenDBTable shall show its type, its time to live, and its value page by page.
- **E05-REQ-11 — Name an unknown type:** IF a key has another type, THEN OpenDBTable shall name the type and say that its value cannot be shown.
- **E05-REQ-12 — Handle a key that disappears:** IF a key expires or is deleted before it is read, THEN OpenDBTable shall say that the key no longer exists.
- **E05-REQ-13 — Remember a password:** WHEN a person chooses to remember a password, OpenDBTable shall store it in the credential store of the operating system and save only a reference to it.
- **E05-REQ-14 — Use a password once:** WHEN a person does not choose to remember a password, OpenDBTable shall keep it in memory until the session closes.
- **E05-REQ-15 — Handle a missing store:** IF the credential store is missing or refuses access, THEN OpenDBTable shall say so and offer to use the password for this session only.
- **E05-REQ-16 — Forget a password:** WHEN a person deletes a connection or chooses to forget its password, OpenDBTable shall delete the stored password.
- **E05-REQ-17 (OKR-5) — Prove the driver:** WHEN the tests of the Redis driver run, the shared driver suite shall report the result of each applicable case.
- **E05-REQ-18 (OKR-2) — Measure freezes while listing keys:** WHILE the benchmark lists a database of 1,000,000 keys, the benchmark command shall record the longest gap between two frames.
- **E05-REQ-19 — Suggest the usual port:** IF a server cannot be reached and the port is not the usual one of its engine, THEN OpenDBTable shall name the usual port and offer to use it.

## Story Coverage Matrix

| Story | Chunky Vertical Slice | Requirements Covered | Binding Invariants | OKRs Moved |
| --- | --- | --- | --- | --- |
| **S1** | A person connects to a local Redis server and lists its keys | E05-REQ-01, E05-REQ-02, E05-REQ-03, E05-REQ-04, E05-REQ-05, E05-REQ-06, E05-REQ-07, E05-REQ-08, E05-REQ-09, E05-REQ-17, E05-REQ-18, E05-REQ-19 | INV-1, INV-3, INV-4, INV-5, INV-6, INV-7, INV-8 | OKR-2, OKR-5 |
| **S2** | A person reads the value of a key | E05-REQ-10, E05-REQ-11, E05-REQ-12 | INV-1, INV-3, INV-4, INV-5, INV-6, INV-7, INV-8 | — |
| **S3** | A person chooses where their password is kept | E05-REQ-13, E05-REQ-14, E05-REQ-15, E05-REQ-16 | INV-1, INV-3, INV-4, INV-5, INV-6, INV-7, INV-8 | — |

## Done when

- The Redis driver passes every applicable case of the shared driver suite (OKR-5 Passable band is reached).
- A capture of all commands sent in a read-only session holds only reading commands (INV-3).
- No file written by the app contains a test password (INV-4).
- A remote address is refused before any data is sent (INV-5).

## Boundaries

- Non-goal: a free command line for Redis; later, once the list of reading commands has proven itself.
- Non-goal: remote servers; owner: E08.
- Non-goal: clusters, Sentinel, publish and subscribe, and modules.
- Non-goal: changing keys; later, once E06 has settled confirmation.

## References

- parent — [initiative-opendbtable.md](../../initiative-opendbtable.md), section Capabilities
- prd — [prd.md](../../prd.md), epic E05
- architecture — [architecture.md](../../architecture.md#capability-map), line E05
- design — [DESIGN.md](../../ux/DESIGN.md), [connection-form](../../ux/EXPERIENCE.md#connection-form), [file-session](../../ux/EXPERIENCE.md#file-session), [state-patterns](../../ux/EXPERIENCE.md#state-patterns), [data-grid](../../ux/EXPERIENCE.md#data-grid), [tone-of-voice](../../ux/EXPERIENCE.md#tone-of-voice)
- stories — [tickets/tickets.toml](tickets/tickets.toml)

## Notes

- Proposed 2026-12-31 (PRD assumption 2): Redis comes first among NoSQL engines because Blood already has a client for it; it has none for document databases.
- Proposed 2026-12-31: the test uses the same code as the real connection, so that it cannot succeed where the connection fails.
- Assumption: the client returns key names as text, so names that are not valid text need the raw command.
- Unknown: Redis has no read-only mode for a client, so the list of commands is the only guard besides the server's own access rules.
