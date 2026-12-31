---
title: "Trial: stopping a long SQLite statement"
status: draft
created: "2027-01-01"
updated: "2027-01-01"
---

# Trial: stopping a long SQLite statement

Entry 3 of [E01](epic-open-sqlite.md). It answers one question: how can the app meet OKR-3 when `bsqlite` has no function to interrupt a statement?

**Recommendation: run each query in a separate process, and end that process on Stop.** It is the only way that always freed the file, in 2.5 ms or less. The repository owner accepted it on 2027-01-01: see [decision 0003](../../../../decisions/0003-run-queries-in-a-process.md) and [AD-2](../../architecture.md#ad-2--a-task-to-browse-a-process-for-each-query).

## What was tried

| Way | How it works |
| --- | --- |
| **A. Wait between rows** | The task looks for Stop after each row, and is abandoned after 250 ms. This was the first version of AD-2 |
| **B. Stoppable reads** | Same as A, and the file service given to the engine refuses every read once Stop is pressed, so the engine gives up from the inside |
| **C. Separate process** | The query runs in a second copy of the program, which is killed on Stop |

Conditions: Blood 0.0.28, optimized build, Linux, 12 processors, a generated file of 1 GB with 2.5 million rows, already in the memory of the system. Each number comes from 20 stops, spread from 8 % to 84 % of the time the query takes. Five trials ran at the same time.

## Results

**Usable again** is the time from Stop to the first 200 rows of a new request (p95). **Freed** is the time until the query no longer holds its memory and the file (longest).

| Query, and its full time | A: usable / freed | B: usable / freed | C: usable / freed |
| --- | --- | --- | --- |
| Sort, first 200 of 2.5 million rows (0.4 s) | 251 ms / 0.35 s | 2.0 ms / 1.1 ms | 2.4 ms / 1.3 ms |
| Count with a filter on long text (2.0 s) | 252 ms / 1.9 s | 3.0 ms / 1.2 ms | 2.5 ms / 1.5 ms |
| Join without an index (2.2 s) | 252 ms / 2.0 s | 252 ms / 1.1 s | 1.7 ms / 0.7 ms |
| Join on long text (3.7 s) | 252 ms / 3.5 s | 252 ms / 3.5 s | 2.5 ms / 1.5 ms |
| **Abandoned, out of 80** | 66 | 35 | 0 |
| **Band of OKR-3** | Passable | Passable, because of the joins | Excellent |

B does nothing for a join, because the engine then works on rows it already holds and reads nothing more.

A new request always worked, even while an abandoned query was still running.

| Question | Answer |
| --- | --- |
| Memory of an abandoned query | 16 MB at most for the whole program in these trials. The engine refuses to keep more than 128 MiB of rows for one query |
| Lock, file without WAL | **Another program cannot write until the abandoned query ends.** A heavier join held the file for 33 s after Stop |
| Lock, file in WAL mode | Other programs can write all the time |
| Quitting during a query | The program ends in about 2 ms and the lock disappears |
| Opening the file again meanwhile | Works, also when another program has replaced the file. The abandoned query ends on the old one |

## What else the trial showed

The engine refuses some ordinary queries with `ResourceLimit`. Its README does not state these two limits:

- **128 MiB of rows kept for one query.** `ORDER BY` over 1 million rows without a `LIMIT` was refused; 500,000 rows passed.
- **25 million steps for one join.** A join of two tables of 60,000 rows without an index was refused after 2.2 s.

Consequences for the specs:

1. **Sorting (E04-REQ-01) must ask for one page at a time.** The first 200 rows of 2.5 million came in 0.4 s. A page in the middle came in 0.7 s when the query started after the last row already shown, and was refused with `OFFSET`.
2. **The message of E03-REQ-18 must cover these limits:** the query is correct, and the engine of the app cannot hold it.
3. The slow-query set of E03 can start with the four queries above.

## What the decision changes

- AD-2 keeps the browsing task, with the stoppable reads of B. The queries that a person writes move to a separate process, and so do views, because a view can hide a join.
- No query is left behind any more, so the limit of two abandoned tasks and the restart message disappear.
- The app needs the permission to start its own program, and a small private format to send pages between the two processes.
- A password for a later engine must reach the second process without appearing in its arguments or its environment (INV-4).

## What it does not tell

- macOS and Windows were not measured.
- The cost of sending pages between two processes was not measured.
- A file on a slow or network disk was not tried: one read that hangs would delay B, and possibly C.
- The trial program is not kept in the project. The queries, the sizes, and the three ways above are enough to write it again.
