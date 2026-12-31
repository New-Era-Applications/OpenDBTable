---
type: epic
title: "Change data with confirmation"
parent: initiative-opendbtable
covers: [CAP-10]
okrs: [OKR-2]
invariants: [INV-1, INV-2, INV-4, INV-7, INV-8]
sources: [docs/specs/initiative-opendbtable/prd.md]
companions: [docs/specs/initiative-opendbtable/architecture.md, docs/specs/initiative-opendbtable/ux/README.md, docs/specs/initiative-opendbtable/ux/DESIGN.md, docs/specs/initiative-opendbtable/ux/EXPERIENCE.md]
after: [epic-sql-queries, epic-explore-data]
refined: true
risk: high
---

# E06: Change data with confirmation

## Description

A person turns on write mode for one session, prepares changes in the grid, reviews exactly what will happen, and applies everything or nothing. It starts with SQLite.

## Outcome

A person corrects data without fear: nothing changes before they confirm, and a failure leaves the data as it was.

## OKRs

| ID | Measure | Baseline | Passable | Good | Excellent | How Measured | Owning Stories |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OKR-2 | **No frozen window.** Longest gap between two frames while data loads, a query runs, or a person scrolls | Not measured | ≤ 100 ms | ≤ 50 ms | ≤ 17 ms | Frame timings recorded by the same benchmark, before each release | Measured by E01 benchmark, run again on this epic |

## Invariants

- **INV-1 — Read-only by default:** OpenDBTable shall open every session in read-only mode, including a session whose previous opening used write mode.
- **INV-2 — No surprise writes:** OpenDBTable shall send a change to a database only after a person confirms the exact change shown on screen.
- **INV-4 — Secrets stay secret:** OpenDBTable shall keep a secret only in the credential store of the operating system or in memory for the length of a session, and shall exclude it from files, history, messages, and copied details.
- **INV-7 — Failures are explained:** IF an operation fails, THEN OpenDBTable shall state what failed, whether data changed, and what the person can do next.
- **INV-8 — Database content is only text:** OpenDBTable shall display names, values, and messages that come from a database as plain text, and shall never run or interpret them.

## Requirements

- **E06-REQ-01 — Turn on write mode:** WHEN a person turns on write mode and confirms, OpenDBTable shall let changes be prepared and show a permanent write-mode sign.
- **E06-REQ-02 — Return to read-only:** WHEN a session closes, OpenDBTable shall end its write mode.
- **E06-REQ-03 — Prepare an edit:** WHEN a person edits a cell in write mode, OpenDBTable shall hold the edit as a pending change, mark the cell, and leave the database unchanged.
- **E06-REQ-04 — Change one's mind:** WHEN a person undoes one pending change or all of them, OpenDBTable shall show the original values again.
- **E06-REQ-05 — Review the changes:** WHEN a person opens the review, OpenDBTable shall list every statement to run, with its values and the number of rows it will affect.
- **E06-REQ-06 — Apply all of them:** WHEN a person confirms the review, OpenDBTable shall apply all pending changes in one transaction.
- **E06-REQ-07 — Or none of them:** IF one change fails or affects a number of rows other than one, THEN OpenDBTable shall undo the whole transaction, keep the changes pending, and name the one that failed.
- **E06-REQ-08 — Notice a conflict:** IF a row changed after it was read, THEN OpenDBTable shall not overwrite it, and show the current value beside the pending one.
- **E06-REQ-09 — Explain what cannot be edited:** IF a view or table gives no reliable way to identify one row, THEN OpenDBTable shall keep it read-only and say why.
- **E06-REQ-10 — Explain what cannot be written:** IF the header or the structure of the file shows that the driver cannot write to it, THEN OpenDBTable shall not turn on write mode and name the reason.
- **E06-REQ-11 — Protect pending changes:** IF a person closes a session with pending changes, THEN OpenDBTable shall ask whether to review, discard, or stay.
- **E06-REQ-12 — Admit doubt:** IF the result of a transaction is unknown, THEN OpenDBTable shall say so, close the session, and offer to reopen it to check.
- **E06-REQ-13 — Leave the file as configured:** WHEN the SQLite driver applies changes to a file, the SQLite driver shall keep the journal mode of the file.
- **E06-REQ-14 — Add a row:** WHEN a person adds a row in write mode, OpenDBTable shall hold it as a pending change and show which columns need a value.
- **E06-REQ-15 — Delete a row:** WHEN a person deletes a row in write mode, OpenDBTable shall hold the deletion as a pending change and keep the row visible, marked as deleted.
- **E06-REQ-16 — Confirm a writing query:** WHEN the read-only guard refuses a typed statement in write mode, OpenDBTable shall show the statement and the connection, and run it for writing only after confirmation.
- **E06-REQ-17 — Say what a writing query did:** WHEN a confirmed statement ends, OpenDBTable shall show the number of rows it changed.
- **E06-REQ-18 — Do not hold the file:** WHILE changes are pending, OpenDBTable shall let other programs read and write the file.
- **E06-REQ-19 — Stop before, not after:** IF a person presses Stop while changes are being applied, THEN OpenDBTable shall undo the transaction when its commit has not started, and otherwise wait for its outcome.
- **E06-REQ-20 — Handle a file that cannot be written now:** IF the file cannot be opened for writing when changes are applied, THEN OpenDBTable shall keep them pending, say that nothing changed and why, and offer to try again.

## Story Coverage Matrix

| Story | Chunky Vertical Slice | Requirements Covered | Binding Invariants | OKRs Moved |
| --- | --- | --- | --- | --- |
| **S1** | A person corrects values and applies them together | E06-REQ-01, E06-REQ-02, E06-REQ-03, E06-REQ-04, E06-REQ-05, E06-REQ-06, E06-REQ-07, E06-REQ-08, E06-REQ-09, E06-REQ-10, E06-REQ-11, E06-REQ-12, E06-REQ-13, E06-REQ-18, E06-REQ-19, E06-REQ-20 | INV-1, INV-2, INV-4, INV-7, INV-8 | — |
| **S2** | A person adds and deletes rows, and runs a writing query | E06-REQ-14, E06-REQ-15, E06-REQ-16, E06-REQ-17 | INV-1, INV-2, INV-4, INV-7, INV-8 | — |

## Done when

- With the process killed at any of 50 random moments during an apply, the file holds all of the changes or none (INV-2).
- No path writes to a database without a confirmation, checked by a test that records every writing call (INV-2).
- A file changed by another program between reading and applying is never overwritten.
- The longest frame gap while applying 1,000 changes is inside the OKR-2 Passable band.

## Boundaries

- Non-goal: changing the structure of tables; a person can write the statement in the query view.
- Non-goal: changing Redis data; later, after this epic.
- Non-goal: undoing a transaction that has been applied.

## References

- parent — [initiative-opendbtable.md](../../initiative-opendbtable.md), section Capabilities
- prd — [prd.md](../../prd.md), epic E06
- architecture — [architecture.md](../../architecture.md#capability-map), line E06
- design — [DESIGN.md](../../ux/DESIGN.md), [write-mode](../../ux/EXPERIENCE.md#write-mode), [data-grid](../../ux/EXPERIENCE.md#data-grid), [state-patterns](../../ux/EXPERIENCE.md#state-patterns), [query-view](../../ux/EXPERIENCE.md#query-view)
- stories — [tickets/tickets.toml](tickets/tickets.toml)

## Notes

- Proposed 2026-12-31 (PRD assumption 6): write mode belongs to a session and is never saved.
- Proposed 2026-12-31: conflicts are found by comparing the original values of the whole row when the change is applied, with digests for shortened values (AD-3).
- Assumption: some valid SQLite files cannot be written by the engine, for example files with automatic vacuum; the app says so instead of trying.
