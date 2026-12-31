---
type: epic
title: "Filter, sort, and inspect data"
parent: initiative-opendbtable
covers: [CAP-3, CAP-7]
okrs: [OKR-2]
invariants: [INV-1, INV-3, INV-7, INV-8]
sources: [docs/specs/initiative-opendbtable/prd.md]
companions: [docs/specs/initiative-opendbtable/architecture.md, docs/specs/initiative-opendbtable/ux/README.md, docs/specs/initiative-opendbtable/ux/DESIGN.md, docs/specs/initiative-opendbtable/ux/EXPERIENCE.md]
after: [epic-open-sqlite]
refined: true
risk: medium
---

# E04: Filter, sort, and inspect data

## Description

A person finds the rows they need without writing SQL, then looks at one value in full or copies it.

## Outcome

A person who does not know SQL finds a given row in a large table.

## OKRs

| ID | Measure | Baseline | Passable | Good | Excellent | How Measured | Owning Stories |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OKR-2 | **No frozen window.** Longest gap between two frames while data loads, a query runs, or a person scrolls | Not measured | ≤ 100 ms | ≤ 50 ms | ≤ 17 ms | Frame timings recorded by the same benchmark, before each release | S1 |

## Invariants

- **INV-1 — Read-only by default:** OpenDBTable shall open every session in read-only mode, including a session whose previous opening used write mode.
- **INV-3 — Reading changes nothing:** WHILE a session is in read-only mode, OpenDBTable shall leave the stored data of the database unchanged; for a SQLite file, the main file and its `-wal` file stay byte-identical unless another program changes them.
- **INV-7 — Failures are explained:** IF an operation fails, THEN OpenDBTable shall state what failed, whether data changed, and what the person can do next.
- **INV-8 — Database content is only text:** OpenDBTable shall display names, values, and messages that come from a database as plain text, and shall never run or interpret them.

## Requirements

- **E04-REQ-01 — Sort the whole table:** WHEN a person sorts by a column, OpenDBTable shall ask the engine for the rows in that order, one page at a time, and show the first page again.
- **E04-REQ-02 — Filter rows:** WHEN a person applies filters, OpenDBTable shall show only the rows that match all of them.
- **E04-REQ-03 — Offer clear conditions:** OpenDBTable shall offer the conditions equals, does not equal, contains, is less than, is greater than, is NULL, and is not NULL.
- **E04-REQ-04 — Keep values apart from commands:** OpenDBTable shall pass filter values to the engine as bound values, never as query text.
- **E04-REQ-05 — Show active filters:** WHILE a filter or a sort is active, OpenDBTable shall show it above the grid with a control that removes it.
- **E04-REQ-06 — Say when nothing matches:** WHEN no row matches, OpenDBTable shall say so and keep the filters in place.
- **E04-REQ-07 — Handle a rejected filter:** IF the engine rejects a filter, THEN OpenDBTable shall keep the previous rows and show the reason.
- **E04-REQ-08 — Inspect a value:** WHEN a person opens a cell, OpenDBTable shall show its full value, its type, and its size in the inspector.
- **E04-REQ-09 — Limit very large values:** IF a value is larger than 16 MiB, THEN OpenDBTable shall show its first 1 MiB and its full size.
- **E04-REQ-10 — Copy data:** WHEN a person copies selected cells, OpenDBTable shall place their full values on the clipboard as tab-separated text.
- **E04-REQ-11 (OKR-2) — Measure freezes while filtering:** WHILE the benchmark filters and sorts the reference table, the benchmark command shall record the longest gap between two frames.
- **E04-REQ-12 — Never copy half a value:** IF a full value cannot be read again, changed since it was shown, or is larger than 16 MiB, THEN OpenDBTable shall not copy it and say which cell is concerned.
- **E04-REQ-13 — Inspect a row:** WHEN a person selects a row, OpenDBTable shall show the name, the type, and the value of each of its columns in the inspector.

## Story Coverage Matrix

| Story | Chunky Vertical Slice | Requirements Covered | Binding Invariants | OKRs Moved |
| --- | --- | --- | --- | --- |
| **S1** | A person finds rows with filters and sorting | E04-REQ-01, E04-REQ-02, E04-REQ-03, E04-REQ-04, E04-REQ-05, E04-REQ-06, E04-REQ-07, E04-REQ-11 | INV-1, INV-3, INV-7, INV-8 | OKR-2 |
| **S2** | A person inspects a row and copies a value | E04-REQ-08, E04-REQ-09, E04-REQ-10, E04-REQ-12, E04-REQ-13 | INV-1, INV-3, INV-7, INV-8 | — |

## Done when

- The longest frame gap while filtering the reference table is inside the OKR-2 Good band.
- Filter values with quotes, percent signs, and semicolons return the right rows.
- Every action in this epic works with the keyboard alone.

## Boundaries

- Non-goal: grouped conditions with OR; a person can write SQL in E03.
- Non-goal: following foreign keys; later, when E09 brings larger schemas.
- Non-goal: editing a value in the inspector; owner: E06.

## References

- parent — [initiative-opendbtable.md](../../initiative-opendbtable.md), section Capabilities
- prd — [prd.md](../../prd.md), epic E04
- architecture — [architecture.md](../../architecture.md#capability-map), line E04
- design — [DESIGN.md](../../ux/DESIGN.md), [data-grid](../../ux/EXPERIENCE.md#data-grid), [state-patterns](../../ux/EXPERIENCE.md#state-patterns), [accessibility-floor](../../ux/EXPERIENCE.md#accessibility-floor)
- stories — [tickets/tickets.toml](tickets/tickets.toml)

## Notes

- Assumption: conditions joined by AND cover most searches.
- Result 2027-01-01: the engine refuses to sort 1 million rows at once, but gave the first 200 of 2.5 million in 0.4 s. Each page of a sort is therefore a request of its own (AD-4).
