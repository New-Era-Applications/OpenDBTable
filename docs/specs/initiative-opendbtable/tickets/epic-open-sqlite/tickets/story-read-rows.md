---
id: 2
type: story
title: "A person reads a table page by page"
parent: epic-open-sqlite
covers: [E01-REQ-03, E01-REQ-04, E01-REQ-05, E01-REQ-06, E01-REQ-07, E01-REQ-11, E01-REQ-13, E01-REQ-14, E01-REQ-15, E01-REQ-17, E01-REQ-18, E01-REQ-19, E01-REQ-20, E01-REQ-21]
okrs: [OKR-1, OKR-2]
invariants: [INV-1, INV-3, INV-6, INV-7, INV-8]
context: [docs/specs/initiative-opendbtable/architecture.md, docs/specs/initiative-opendbtable/ux/DESIGN.md, docs/specs/initiative-opendbtable/ux/EXPERIENCE.md]
after: [1]
refined: true
hitl: false
risk: high
---

# A person reads a table page by page

## Description

A person selects a table, sees its structure, and scrolls through its rows.

- **What the person sees:** the columns of the table and a grid that loads more rows as they scroll. NULL, empty text, and binary values are easy to tell apart.
- **What it builds underneath:** the page reader, the data grid that every later engine reuses, the query process that reads views (AD-2), and the benchmark command that measures OKR-1 and OKR-2.
- **What it must protect:** a responsive window. Reading happens outside the thread that draws.

## Requirements

- **E01-REQ-03 — Show the structure:** WHEN a person selects a table or view, OpenDBTable shall show each column with its declared type, whether it accepts NULL, and whether it belongs to the primary key.
- **E01-REQ-04 — Show the first page:** WHEN a person opens the data of a table or view, OpenDBTable shall show at most the first 200 rows.
- **E01-REQ-05 — Load the next page:** WHEN a person reaches the end of the loaded rows and more rows exist, OpenDBTable shall load at most 200 more rows below them.
- **E01-REQ-06 — Tell values apart:** OpenDBTable shall display NULL, empty text, numbers, text, and binary values so that a person can tell them apart without relying on color alone.
- **E01-REQ-07 — Shorten long values:** WHEN a cell holds more than 1,000 characters or any binary value, OpenDBTable shall show a shortened form marked as shortened, with the full size.
- **E01-REQ-11 — Handle a lost file:** IF the file is moved, replaced, or removed during a session, THEN OpenDBTable shall keep the loaded rows on screen, mark them as no longer current, and offer to reopen the file.
- **E01-REQ-13 — Show an empty table:** WHEN a table or view holds no row, OpenDBTable shall show its column headings and say that it has no rows.
- **E01-REQ-14 (OKR-1) — Measure time to first rows:** WHEN the benchmark runs, the benchmark command shall record the time from file confirmation to the first page on screen for each of 20 runs, and the first run after a restart of the computer apart.
- **E01-REQ-15 (OKR-2) — Measure frame gaps:** WHEN the benchmark scrolls through 10,000 rows, the benchmark command shall record the longest gap between two frames.
- **E01-REQ-17 — Start with the first table:** WHEN a session on a file opens, OpenDBTable shall select the first table, or the first view when the file has no table, and show its data.
- **E01-REQ-18 — Handle a view the engine cannot read:** IF the engine cannot read a view or table that the file contains, THEN OpenDBTable shall keep it in the list and say that the app does not support it yet.
- **E01-REQ-19 — Measure memory:** WHEN the benchmark scrolls through 10,000 rows, the benchmark command shall record the peak memory of the app (CM-1).
- **E01-REQ-20 — Forget distant pages:** WHEN the loaded pages of a table or view exceed 64 MiB, OpenDBTable shall drop the pages farthest from the visible rows and load them again when a person returns to them.
- **E01-REQ-21 — Give up a slow read:** WHEN a person presses Stop or selects another entry while a page loads, OpenDBTable shall give up that read and show the new choice.

## Invariants & Boundaries

- Binding invariants: `INV-1` (read-only by default), `INV-3` (reading changes nothing), `INV-6` (nothing leaves the computer), `INV-7` (failures are explained), `INV-8` (database content is only text)
- Must not change: The list of tables and views, and the messages of story 1.

## Verification

| Case / ID | Input / Condition | Expected Observable Output | Check Method |
| --- | --- | --- | --- |
| E01-REQ-03 | A table with a composite primary key and a column that refuses NULL | Each column shows its type, NULL rule, and key mark | Test of the driver |
| E01-REQ-04 | A table of 1,000 rows, then one of 150 rows | 200 rows, then 150 rows | Test of the driver and of the screen state |
| E01-REQ-05 | Scroll to the end of the first 200 rows | Rows 201 to 400 appear below; no row is missing or repeated | Test that compares all pages with a full read |
| E01-REQ-06 | A row with NULL, empty text, `0`, `NULL` as text, and a binary value | Five displays that differ without color | Test of the display rules, then by hand |
| E01-REQ-07 | A text of 5,000 characters and a binary value of 2 MB | A shortened form, a mark, and the full size | Test of the display rules |
| E01-REQ-11 | Rename the file during a session, then scroll | The loaded rows stay, marked as no longer current; the app offers to reopen | Test with a temporary file |
| E01-REQ-13 | A table without a row | The column headings and the message for an empty table | Test of the screen state |
| E01-REQ-14 | The 1 GB reference file, 20 runs | A printed p95 of 2 s or less | Benchmark command |
| E01-REQ-15 | A scroll through 10,000 rows | A printed longest gap of 100 ms or less | Benchmark command |
| E01-REQ-17 | A file with the tables `b` and `a` | The rows of `a` appear without a click | Test of the screen state |
| E01-REQ-18 | A view that uses `WITH RECURSIVE` | The view stays in the list; the message says that the app does not support it yet | Test of the driver |
| E01-REQ-19 | The same scroll | A printed peak under 500 MB | Benchmark command |
| E01-REQ-20 | A table of wide rows, scrolled to the end and back | The first rows appear again and equal the first reading; the loaded pages never exceed 64 MiB | Test of the screen state |
| E01-REQ-21 | A view with a slow join, then a click on another table | The rows of the other table appear within 1 second | Test with a slow driver made for tests |
| INV-1 | Open the same file twice | Both sessions are read-only | Test of the session |
| INV-3 | SHA-256 of the file and its `-wal` before and after | Identical, for a file in WAL mode and for one that is not | Test with temporary files |
| INV-6 | Permissions listed in the manifests | No package of this story asks for network access | Review, and `blood check` |
| INV-7 | Each failure above | What failed, whether data changed, and the next step | Test of the messages |
| INV-8 | A table named with markup and control characters | Plain text on screen, nothing interpreted | Test of the display rules |

Verify: Open the largest table of the 1 GB reference file, scroll past row 1,000, and compare three rows with another SQLite tool. The benchmark prints a time to first rows and a longest frame gap inside the Passable band.

## References

- parent — [epic-open-sqlite.md](../epic-open-sqlite.md), section Requirements
- design — [DESIGN.md](../../../ux/DESIGN.md), [data-grid](../../../ux/EXPERIENCE.md#data-grid), [state-patterns](../../../ux/EXPERIENCE.md#state-patterns), [accessibility-floor](../../../ux/EXPERIENCE.md#accessibility-floor)
- architecture — [architecture.md](../../../architecture.md#invariants-and-decisions), AD-2, AD-3, AD-4, AD-10, AD-12

## Notes

- Assumption: the reference file is made by a generator, so that it never enters the repository.
- Open question: OQ-7, the reference computer; without it the benchmark reports numbers but no band.
