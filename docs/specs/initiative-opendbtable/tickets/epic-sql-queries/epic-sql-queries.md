---
type: epic
title: "Write, run, and stop SQL queries"
parent: initiative-opendbtable
covers: [CAP-5, CAP-6]
okrs: [OKR-2, OKR-3, OKR-4]
invariants: [INV-1, INV-2, INV-3, INV-4, INV-6, INV-7, INV-8]
sources: [docs/specs/initiative-opendbtable/prd.md]
companions: [docs/specs/initiative-opendbtable/architecture.md, docs/specs/initiative-opendbtable/ux/README.md, docs/specs/initiative-opendbtable/ux/DESIGN.md, docs/specs/initiative-opendbtable/ux/EXPERIENCE.md]
after: [epic-open-sqlite]
refined: true
risk: high
---

# E03: Write, run, and stop SQL queries

## Description

A person writes SQL, runs it, reads the result in the same grid, stops it when it takes too long, and finds it again later. Queries stay read-only until E06.

## Outcome

A person answers their own question with SQL, and a slow or wrong query never costs them the app or their data.

## OKRs

| ID | Measure | Baseline | Passable | Good | Excellent | How Measured | Owning Stories |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OKR-2 | **No frozen window.** Longest gap between two frames while data loads, a query runs, or a person scrolls | Not measured | ≤ 100 ms | ≤ 50 ms | ≤ 17 ms | Frame timings recorded by the same benchmark, before each release | S1 |
| OKR-3 | **Stop means stop.** Time from pressing Stop to a session that accepts the next query (p95 of 20 runs) | Not measured | ≤ 1 s | ≤ 300 ms, with at most 5 of the 20 queries abandoned | ≤ 100 ms, with none abandoned | Benchmark with the slow-query set, before each release | S2 |
| OKR-4 | **First use without help.** People, out of 5 who have never used the app, who open the sample file and run a query within 5 minutes without help | No sessions held | 3 of 5 | 4 of 5 | 5 of 5 | Observed sessions with volunteers, before the first public release and after each redesign | Measured by E07 |

## Invariants

- **INV-1 — Read-only by default:** OpenDBTable shall open every session in read-only mode, including a session whose previous opening used write mode.
- **INV-2 — No surprise writes:** OpenDBTable shall send a change to a database only after a person confirms the exact change shown on screen.
- **INV-3 — Reading changes nothing:** WHILE a session is in read-only mode, OpenDBTable shall leave the stored data of the database unchanged; for a SQLite file, the main file and its `-wal` file stay byte-identical unless another program changes them.
- **INV-4 — Secrets stay secret:** OpenDBTable shall keep a secret only in the credential store of the operating system or in memory for the length of a session, and shall exclude it from files, history, messages, and copied details.
- **INV-6 — Nothing leaves the computer:** OpenDBTable shall contact only the servers a person chose to connect to, and shall collect no usage data.
- **INV-7 — Failures are explained:** IF an operation fails, THEN OpenDBTable shall state what failed, whether data changed, and what the person can do next.
- **INV-8 — Database content is only text:** OpenDBTable shall display names, values, and messages that come from a database as plain text, and shall never run or interpret them.

## Requirements

- **E03-REQ-01 — Write a query:** WHEN a person opens the query view of a session, OpenDBTable shall show a multi-line editor with undo and redo.
- **E03-REQ-02 — Run it:** WHEN a person runs a query, OpenDBTable shall run the selected text, or the whole text when nothing is selected.
- **E03-REQ-03 — Read the result:** WHEN a query returns rows, OpenDBTable shall show them in the data grid, page by page, with the time taken.
- **E03-REQ-04 — Refuse several statements:** IF the text to run holds more than one statement, THEN OpenDBTable shall run none of them and ask the person to select one.
- **E03-REQ-05 — Refuse a write:** IF a statement would change data in a read-only session, THEN OpenDBTable shall not run it and say that the session is read-only.
- **E03-REQ-06 — Show a query error:** IF the engine rejects a statement, THEN OpenDBTable shall show the engine's message and mark the position in the text when the engine gives one.
- **E03-REQ-07 — Keep the window usable:** WHILE a query runs, OpenDBTable shall show the elapsed time and a Stop button, and keep the data and structure views of the session usable.
- **E03-REQ-08 — Stop it:** WHEN a person presses Stop, OpenDBTable shall stop reading the result, discard it, and say that the query was stopped.
- **E03-REQ-09 — Leave nothing behind:** WHEN a person stops a query, closes its session, or quits, OpenDBTable shall end the query and release its lock on the file within 250 milliseconds.
- **E03-REQ-10 — Remember queries:** WHEN a query ends, OpenDBTable shall add its text, connection, start time, duration, and outcome to a history kept on this computer.
- **E03-REQ-11 — Find a query again:** WHEN a person searches the history and picks an entry, OpenDBTable shall copy its text to the editor without running it.
- **E03-REQ-12 — Control the history:** WHEN a person clears the history or turns it off, OpenDBTable shall delete every entry and, while it is off, keep no query text.
- **E03-REQ-13 — Keep results out of the history:** OpenDBTable shall exclude result values from the history.
- **E03-REQ-14 — Survive a history failure:** IF the history cannot be written, THEN OpenDBTable shall show the query result as usual and say that the query was not added to the history.
- **E03-REQ-15 (OKR-3) — Measure stopping:** WHEN the benchmark runs the slow-query set, the benchmark command shall record the time from Stop to a session that accepts the next query, and whether the query still held the file 250 milliseconds after Stop, which counts as abandoned.
- **E03-REQ-16 (OKR-2) — Measure freezes during a query:** WHILE the benchmark runs the slow-query set, the benchmark command shall record the longest gap between two frames.
- **E03-REQ-17 — Use the real time:** WHEN a query asks for the current time or a random value, OpenDBTable shall give it the time of the computer and an unpredictable value.
- **E03-REQ-18 — Own the limits of the engine:** IF the engine does not support a feature that SQLite has, or reaches a limit of its own, THEN OpenDBTable shall say that the limit comes from the app, and not that the query is wrong.
- **E03-REQ-19 — Limit a very large result:** WHEN the loaded rows of a query result reach 64 MiB, OpenDBTable shall stop loading, say that the limit is reached, and suggest a narrower query.
- **E03-REQ-20 — Work in tabs:** WHEN a person opens another table, view, or query, OpenDBTable shall show it in its own tab and keep the query text, the filters, and the position of the other tabs.
- **E03-REQ-21 — Survive a query that crashes:** IF the process that runs a query ends without an answer, THEN OpenDBTable shall say that the query failed and keep the session with its data and pending changes.

## Story Coverage Matrix

| Story | Chunky Vertical Slice | Requirements Covered | Binding Invariants | OKRs Moved |
| --- | --- | --- | --- | --- |
| **S1** | A person runs a query and reads the result | E03-REQ-01, E03-REQ-02, E03-REQ-03, E03-REQ-04, E03-REQ-05, E03-REQ-06, E03-REQ-07, E03-REQ-16, E03-REQ-17, E03-REQ-18, E03-REQ-19, E03-REQ-20 | INV-1, INV-2, INV-3, INV-4, INV-6, INV-7, INV-8 | OKR-2 |
| **S2** | A person stops a slow query | E03-REQ-08, E03-REQ-09, E03-REQ-15, E03-REQ-21 | INV-1, INV-2, INV-3, INV-4, INV-6, INV-7, INV-8 | OKR-3 |
| **S3** | A person finds a previous query | E03-REQ-10, E03-REQ-11, E03-REQ-12, E03-REQ-13, E03-REQ-14 | INV-1, INV-2, INV-3, INV-4, INV-6, INV-7, INV-8 | — |

## Done when

- Every query of the slow-query set gives control back within the OKR-3 Good band.
- The longest frame gap during a query is inside the OKR-2 Good band.
- A set of 20 changing statements, including `PRAGMA` and `ATTACH`, leaves the file unchanged in a read-only session (INV-3).
- The history file holds no result value and is empty after Clear.

## Boundaries

- Non-goal: syntax colors, completion, and formatting; later, when OKR-4 sessions show that people need them.
- Non-goal: running a script of several statements; later, after E06.
- Non-goal: running statements that change data; owner: E06.

## References

- parent — [initiative-opendbtable.md](../../initiative-opendbtable.md), section Capabilities
- prd — [prd.md](../../prd.md), epic E03
- architecture — [architecture.md](../../architecture.md#capability-map), line E03
- design — [DESIGN.md](../../ux/DESIGN.md), [query-view](../../ux/EXPERIENCE.md#query-view), [data-grid](../../ux/EXPERIENCE.md#data-grid), [state-patterns](../../ux/EXPERIENCE.md#state-patterns), [tone-of-voice](../../ux/EXPERIENCE.md#tone-of-voice)
- stories — [tickets/tickets.toml](tickets/tickets.toml)

## Notes

- Proposed 2026-12-31: one statement per run, because it makes errors, Stop, and the read-only rule simple to understand.
- Proposed 2026-12-31 (PRD assumption 9): the history is on by default, stays on this computer, and can be turned off. Query text can contain personal data, so the history screen says so.
- Result 2027-01-01: the engine cannot stop inside one long step, so each query runs in its own process (AD-2). The four queries of the trial can start the slow-query set.
- Open question: whether query text should survive a crash; owner: E03 inception.
- Open question: a result read page by page keeps its query open, which may keep other programs from writing to a file without WAL while the person reads. It has not been measured; owner: E03 inception.
