---
type: epic
title: "Open a SQLite file and read it"
parent: initiative-opendbtable
covers: [CAP-1, CAP-2, CAP-3, CAP-14]
okrs: [OKR-1, OKR-2, OKR-3, OKR-4, OKR-5]
invariants: [INV-1, INV-3, INV-6, INV-7, INV-8]
sources: [docs/specs/initiative-opendbtable/prd.md]
companions: [docs/specs/initiative-opendbtable/architecture.md, docs/specs/initiative-opendbtable/ux/README.md, docs/specs/initiative-opendbtable/ux/DESIGN.md, docs/specs/initiative-opendbtable/ux/EXPERIENCE.md]
after: []
refined: true
risk: high
---

# E01: Open a SQLite file and read it

## Description

A person picks a SQLite file, sees its tables and views, and reads rows page by page. This is the first visible feature, so it also proves the foundations the other epics reuse: the window, the session, the driver contract, and the shared data grid.

## Outcome

A person with a SQLite file sees its first rows within the OKR-1 Good band, and the file is unchanged afterwards.

## OKRs

| ID | Measure | Baseline | Passable | Good | Excellent | How Measured | Owning Stories |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OKR-1 | **Time to first rows.** Time from confirming a file to the first page of rows on screen (p95 of 20 runs) | Not measured; no such feature exists | ≤ 2 s | ≤ 1 s | ≤ 300 ms | Benchmark on the reference computer with the 1 GB reference SQLite file, before each release; the first run after a restart of the computer is reported apart | S2 |
| OKR-2 | **No frozen window.** Longest gap between two frames while data loads, a query runs, or a person scrolls | Not measured | ≤ 100 ms | ≤ 50 ms | ≤ 17 ms | Frame timings recorded by the same benchmark, before each release | S2 |
| OKR-3 | **Stop means stop.** Time from pressing Stop to a session that accepts the next query (p95 of 20 runs) | Not measured | ≤ 1 s | ≤ 300 ms, with at most 5 of the 20 queries abandoned | ≤ 100 ms, with none abandoned | Benchmark with the slow-query set, before each release | S0 |
| OKR-4 | **First use without help.** People, out of 5 who have never used the app, who open the sample file and run a query within 5 minutes without help | No sessions held | 3 of 5 | 4 of 5 | 5 of 5 | Observed sessions with volunteers, before the first public release and after each redesign | Measured by E07 |
| OKR-5 | **Engines that really work.** Engines that pass every applicable case of the shared driver suite | 0 | 1 SQL and 1 NoSQL | 2 SQL and 1 NoSQL | 3 SQL and 2 NoSQL | Suite result, on every change to a driver and before each release | S1 |

## Invariants

- **INV-1 — Read-only by default:** OpenDBTable shall open every session in read-only mode, including a session whose previous opening used write mode.
- **INV-3 — Reading changes nothing:** WHILE a session is in read-only mode, OpenDBTable shall leave the stored data of the database unchanged; for a SQLite file, the main file and its `-wal` file stay byte-identical unless another program changes them.
- **INV-6 — Nothing leaves the computer:** OpenDBTable shall contact only the servers a person chose to connect to, and shall collect no usage data.
- **INV-7 — Failures are explained:** IF an operation fails, THEN OpenDBTable shall state what failed, whether data changed, and what the person can do next.
- **INV-8 — Database content is only text:** OpenDBTable shall display names, values, and messages that come from a database as plain text, and shall never run or interpret them.

## Requirements

- **E01-REQ-01 — Open a file:** WHEN a person confirms a file in the open dialog, OpenDBTable shall open it with the read-only SQLite driver and show the file name as the session title.
- **E01-REQ-02 — List the content:** WHEN a session opens, OpenDBTable shall list the tables and views of the file by name, each with its kind.
- **E01-REQ-03 — Show the structure:** WHEN a person selects a table or view, OpenDBTable shall show each column with its declared type, whether it accepts NULL, and whether it belongs to the primary key.
- **E01-REQ-04 — Show the first page:** WHEN a person opens the data of a table or view, OpenDBTable shall show at most the first 200 rows.
- **E01-REQ-05 — Load the next page:** WHEN a person reaches the end of the loaded rows and more rows exist, OpenDBTable shall load at most 200 more rows below them.
- **E01-REQ-06 — Tell values apart:** OpenDBTable shall display NULL, empty text, numbers, text, and binary values so that a person can tell them apart without relying on color alone.
- **E01-REQ-07 — Shorten long values:** WHEN a cell holds more than 1,000 characters or any binary value, OpenDBTable shall show a shortened form marked as shortened, with the full size.
- **E01-REQ-08 — Refuse another kind of file:** IF the chosen file is not a SQLite database, THEN OpenDBTable shall say so and keep the previous screen.
- **E01-REQ-09 — Name what is unsupported:** IF the driver reports a damaged file or a file format that it does not support, THEN OpenDBTable shall name the reason, or say that the engine gives none, and open no session.
- **E01-REQ-10 — Handle a locked file:** IF another program locks the file, THEN OpenDBTable shall say that the file is in use and offer to try again.
- **E01-REQ-11 — Handle a lost file:** IF the file is moved, replaced, or removed during a session, THEN OpenDBTable shall keep the loaded rows on screen, mark them as no longer current, and offer to reopen the file.
- **E01-REQ-12 — Show an empty database:** WHEN a file holds no table and no view, OpenDBTable shall say that the database is empty.
- **E01-REQ-13 — Show an empty table:** WHEN a table or view holds no row, OpenDBTable shall show its column headings and say that it has no rows.
- **E01-REQ-14 (OKR-1) — Measure time to first rows:** WHEN the benchmark runs, the benchmark command shall record the time from file confirmation to the first page on screen for each of 20 runs, and the first run after a restart of the computer apart.
- **E01-REQ-15 (OKR-2) — Measure frame gaps:** WHEN the benchmark scrolls through 10,000 rows, the benchmark command shall record the longest gap between two frames.
- **E01-REQ-16 (OKR-5) — Prove the driver:** WHEN the tests of the SQLite driver run, the shared driver suite shall report the result of each applicable case.
- **E01-REQ-17 — Start with the first table:** WHEN a session on a file opens, OpenDBTable shall select the first table, or the first view when the file has no table, and show its data.
- **E01-REQ-18 — Handle a view the engine cannot read:** IF the engine cannot read a view or table that the file contains, THEN OpenDBTable shall keep it in the list and say that the app does not support it yet.
- **E01-REQ-19 — Measure memory:** WHEN the benchmark scrolls through 10,000 rows, the benchmark command shall record the peak memory of the app (CM-1).
- **E01-REQ-20 — Forget distant pages:** WHEN the loaded pages of a table or view exceed 64 MiB, OpenDBTable shall drop the pages farthest from the visible rows and load them again when a person returns to them.
- **E01-REQ-21 — Give up a slow read:** WHEN a person presses Stop or selects another entry while a page loads, OpenDBTable shall give up that read and show the new choice.

## Story Coverage Matrix

| Story | Chunky Vertical Slice | Requirements Covered | Binding Invariants | OKRs Moved |
| --- | --- | --- | --- | --- |
| **S0** | Find out how a long SQLite statement can be stopped | — (spike) | — | OKR-3 |
| **[S1](tickets/story-open-file-see-tables.md)** | A person opens a SQLite file and sees its tables | E01-REQ-01, E01-REQ-02, E01-REQ-08, E01-REQ-09, E01-REQ-10, E01-REQ-12, E01-REQ-16 | INV-1, INV-3, INV-6, INV-7, INV-8 | OKR-5 |
| **[S2](tickets/story-read-rows.md)** | A person reads a table page by page | E01-REQ-03, E01-REQ-04, E01-REQ-05, E01-REQ-06, E01-REQ-07, E01-REQ-11, E01-REQ-13, E01-REQ-14, E01-REQ-15, E01-REQ-17, E01-REQ-18, E01-REQ-19, E01-REQ-20, E01-REQ-21 | INV-1, INV-3, INV-6, INV-7, INV-8 | OKR-1, OKR-2 |

## Done when

- A person opens the 1 GB reference file and reads rows within the OKR-1 Good band.
- The longest frame gap while scrolling is inside the OKR-2 Good band, and the peak memory is under the limit of CM-1.
- The main file and its `-wal` file have the same checksum before and after a session (INV-3).
- The SQLite driver passes every applicable case of the shared driver suite (OKR-5).
- Each failure in E01-REQ-08 to E01-REQ-11 shows its own message (INV-7).

## Boundaries

- Non-goal: saving the connection; owner: E02.
- Non-goal: typing SQL; owner: E03.
- Non-goal: filtering and sorting; owner: E04.
- Non-goal: changing data; owner: E06.
- Non-goal: encrypted SQLite files and virtual tables that the driver does not support.

## References

- parent — [initiative-opendbtable.md](../../initiative-opendbtable.md), section Capabilities
- prd — [prd.md](../../prd.md), epic E01
- architecture — [architecture.md](../../architecture.md#capability-map), line E01
- design — [DESIGN.md](../../ux/DESIGN.md), [information-architecture](../../ux/EXPERIENCE.md#information-architecture), [file-session](../../ux/EXPERIENCE.md#file-session), [state-patterns](../../ux/EXPERIENCE.md#state-patterns), [tone-of-voice](../../ux/EXPERIENCE.md#tone-of-voice), [data-grid](../../ux/EXPERIENCE.md#data-grid), [accessibility-floor](../../ux/EXPERIENCE.md#accessibility-floor)
- stories — [tickets/tickets.toml](tickets/tickets.toml)

## Notes

- Proposed 2026-12-31: the read-only path uses the `bsqlite` reader directly, because `sql.sqlite.Open` opens the file as a writer and switches it to WAL (AD-4).
- Result 2027-01-01: the [trial about stopping a query](trial-stop.md) led to AD-2 as it is now: queries and views run in a separate process. The repository owner accepted it the same day.
- Assumption: a page of 200 rows and a preview of 1,000 characters suit most tables; the benchmark confirms or corrects both.
- Assumption: opening a file in WAL mode that another program uses may change its `-shm` file, which holds locks and not data.
