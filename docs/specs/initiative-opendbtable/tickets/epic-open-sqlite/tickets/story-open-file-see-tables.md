---
id: 1
type: story
title: "A person opens a SQLite file and sees its tables"
parent: epic-open-sqlite
covers: [E01-REQ-01, E01-REQ-02, E01-REQ-08, E01-REQ-09, E01-REQ-10, E01-REQ-12, E01-REQ-16]
okrs: [OKR-5]
invariants: [INV-1, INV-3, INV-6, INV-7, INV-8]
context: [docs/specs/initiative-opendbtable/architecture.md, docs/specs/initiative-opendbtable/ux/DESIGN.md, docs/specs/initiative-opendbtable/ux/EXPERIENCE.md]
after: [3]
refined: true
hitl: true
risk: high
---

# A person opens a SQLite file and sees its tables

## Description

OpenDBTable gets its first real screen: a person picks a SQLite file and sees what it contains.

- **What the person sees:** a window with a button to open a file, then the list of tables and views, or a message that says why the file cannot be opened.
- **What it builds underneath:** the window, the session that owns the open file, the driver contract in `pkg/driver`, the SQLite driver in its own package, and the suite that every later driver must pass.
- **What it must protect:** the file. Opening it to look changes neither the main file nor its `-wal` file.

## Requirements

- **E01-REQ-01 — Open a file:** WHEN a person confirms a file in the open dialog, OpenDBTable shall open it with the read-only SQLite driver and show the file name as the session title.
- **E01-REQ-02 — List the content:** WHEN a session opens, OpenDBTable shall list the tables and views of the file by name, each with its kind.
- **E01-REQ-08 — Refuse another kind of file:** IF the chosen file is not a SQLite database, THEN OpenDBTable shall say so and keep the previous screen.
- **E01-REQ-09 — Name what is unsupported:** IF the driver reports a damaged file or a file format that it does not support, THEN OpenDBTable shall name the reason, or say that the engine gives none, and open no session.
- **E01-REQ-10 — Handle a locked file:** IF another program locks the file, THEN OpenDBTable shall say that the file is in use and offer to try again.
- **E01-REQ-12 — Show an empty database:** WHEN a file holds no table and no view, OpenDBTable shall say that the database is empty.
- **E01-REQ-16 (OKR-5) — Prove the driver:** WHEN the tests of the SQLite driver run, the shared driver suite shall report the result of each applicable case.

## Invariants & Boundaries

- Binding invariants: `INV-1` (read-only by default), `INV-3` (reading changes nothing), `INV-6` (nothing leaves the computer), `INV-7` (failures are explained), `INV-8` (database content is only text)
- Must not change: The rules and tests of `connection.manage`, and the start of the app without a file.

## Verification

| Case / ID | Input / Condition | Expected Observable Output | Check Method |
| --- | --- | --- | --- |
| E01-REQ-01 | The sample file, chosen in the dialog | A session opens and its title is `sample.db` | Interface test without a window, then by hand |
| E01-REQ-02 | A file with 3 tables and 2 views | 5 entries by name, each marked Table or View | Test of the driver and of the screen state |
| E01-REQ-08 | A text file named `notes.db` | The message names the file and says that it is not a SQLite database; the previous screen stays | Negative test |
| E01-REQ-09 | A file cut in half, then a file in UTF-16 if the reader refuses it | The message names the reason; no session opens | Negative test for each reason the driver reports |
| E01-REQ-10 | A file held by an exclusive lock from `sqlite3` | The message says that the file is in use; Try again works after the lock ends | Test with a second process |
| E01-REQ-12 | A valid file without a table | The empty state of a database appears | Test of the screen state |
| E01-REQ-16 | The shared driver suite, run on the SQLite driver | One line for each applicable case, all passed | Suite in the project's tests |
| INV-1 | Open the same file twice | Both sessions are read-only | Test of the session |
| INV-3 | SHA-256 of the file and its `-wal` before and after | Identical, for a file in WAL mode and for one that is not | Test with temporary files |
| INV-6 | Permissions listed in the manifests | No package of this story asks for network access | Review, and `blood check` |
| INV-7 | Each failure above | What failed, whether data changed, and the next step | Test of the messages |
| INV-8 | A table named with markup and control characters | Plain text on screen, nothing interpreted | Test of the display rules |

Verify: Open the sample file: its tables and views appear by name. Then open a text file, an empty database, and a locked file: each gives its own message. The checksum of the sample file is the same before and after.

## References

- parent — [epic-open-sqlite.md](../epic-open-sqlite.md), section Requirements
- design — [DESIGN.md](../../../ux/DESIGN.md), [information-architecture](../../../ux/EXPERIENCE.md#information-architecture), [file-session](../../../ux/EXPERIENCE.md#file-session), [state-patterns](../../../ux/EXPERIENCE.md#state-patterns), [tone-of-voice](../../../ux/EXPERIENCE.md#tone-of-voice)
- architecture — [architecture.md](../../../architecture.md#invariants-and-decisions), AD-1, AD-2, AD-3, AD-4, AD-9, AD-10, AD-12

## Notes

- Decision 2027-01-01: the repository owner approved the download of `bsqlite`, `ui`, and `ui.desktop`. A window on Linux still needs what OQ-6 lists.
- Open question: whether the window loads the fonts of [DESIGN.md](../../../ux/DESIGN.md#typography) from a file on each system; the builder answers it here.
- Waits on entry 3 because: the trial confirms or changes AD-2, on which the session is built.
- Open question: whether a layer can hold an engine's connection for the life of a session; the builder answers it first.
