---
title: "OpenDBTable architecture spine"
template: arch-spine
status: draft
created: "2026-12-31"
updated: "2027-01-01"
sources: [docs/specs/initiative-opendbtable/prd.md, docs/architecture.md, docs/decisions/0001-use-blood.md, docs/decisions/0002-clean-architecture.md]
---

# OpenDBTable architecture spine

What several epics must agree on, and nothing else. The page [Architecture](../../architecture.md) describes the code as it is; this one describes the rules that the next epics build under.

## Table of Contents

- [Context and inherited invariants](#context-and-inherited-invariants)
- [Coupling radar](#coupling-radar)
- [Design paradigm and boundaries](#design-paradigm-and-boundaries)
- [Invariants and decisions](#invariants-and-decisions)
- [Consistency conventions](#consistency-conventions)
- [Stack](#stack)
- [Structural seed and operations](#structural-seed-and-operations)
- [Contract index](#contract-index)
- [Capability map](#capability-map)
- [Explicitly deferred decisions](#explicitly-deferred-decisions)
- [Open questions](#open-questions)
- [Assumptions](#assumptions)

## Context and inherited invariants

This spine serves the [PRD](prd.md) and the [initiative ticket](initiative-opendbtable.md). The bounds that shape it most:

- **OKR-1, time to first rows:** 2 s Passable, 1 s Good. The app never reads a whole table to show its beginning.
- **OKR-2, no frozen window:** 100 ms Passable, 50 ms Good. No database work on the thread that draws.
- **OKR-3, Stop means stop:** 1 s Passable, 300 ms Good. Giving control back cannot depend on the engine.
- **INV-1 to INV-3, read-only:** the guard is in the driver, not in the screen.
- **INV-4 and INV-5, secrets and encryption:** one place for each, chosen when the app starts.

Three decisions are already accepted: [Blood](../../decisions/0001-use-blood.md), [Clean Architecture](../../decisions/0002-clean-architecture.md), and [queries in a separate process](../../decisions/0003-run-queries-in-a-process.md). The five rules of [Architecture](../../architecture.md#rules) stay in force; AD-7 proposes to change the third.

## Coupling radar

| Signal | Epics that share it | Settled by |
| --- | --- | --- |
| A session that opens, works, stops, and closes | E01, E03, E05, E06, E09 | AD-2 |
| A grid that shows tables, results, and keys | E01, E03, E04, E05, E09 | AD-1, AD-3 |
| Files kept by the app | E02, E03, E07 | AD-6 |
| Messages about failures | all | AD-10 |
| Confirmed writes | E06, E09, E10 | AD-5, AD-11 |
| Encryption and passwords | E05, E08, E09 | AD-7, AD-8 |

## Design paradigm and boundaries

Clean Architecture, with database work away from the window: browsing in a task, queries in a second process. Dependencies point inward: the app knows the drivers, the drivers know the contract, and the contract knows no engine.

```mermaid
flowchart LR
    app["apps/opendbtable<br>window and choice of adapters"] --> screen["pkg/screen<br>state of the screens"]
    app --> sqlite["pkg/driver/sqlite"]
    app --> redis["pkg/driver/redis"]
    app --> process["pkg/session/process<br>link with the query process"]
    process --> session
    app --> file["pkg/connection/file"]
    app --> keychain["pkg/credentials/system"]
    screen --> session["pkg/session<br>use cases of an open connection"]
    screen --> manage["pkg/connection/manage"]
    session --> driver["pkg/driver<br>contract"]
    sqlite --> driver
    redis --> driver
    file --> manage
    keychain --> credentials["pkg/credentials"]
    manage --> connection["pkg/connection"]
    driver --> catalog["pkg/catalog"]
    driver --> query["pkg/query"]
```

`screen`, `session`, `session/process`, `driver/sqlite`, `driver/redis`, `connection/file`, and `credentials/system` do not exist yet. The epic that needs one creates it.

**How the OKRs are measured:** the benchmark is a mode of the app. It drives the same window and the same drivers, and it reports only to the person who starts it (AD-12).

## Invariants and decisions

Every decision below is a proposal until the repository owner accepts it. AD-2 is accepted.

### AD-1 — One driver contract, with declared abilities

- **Binds:** E01, E03, E04, E05, E06, E09, E12
- **Prevents:** screens written for one engine, and a second contract for NoSQL.
- **Rule:** every driver shall provide the same small core: open, list entries, describe an entry, read a page, close. A driver shall declare every other ability (run a query, filter, sort, write) as data, and the screens shall show only declared abilities. No package outside `pkg/driver/<engine>` and the app root shall name an engine in its code.
- **Why:** 150 goals cannot each have their own screens, and a contract that lists every feature would be false for most engines.

### AD-2 — A task to browse, a process for each query

- **Status:** accepted on 2027-01-01 by [decision 0003](../../decisions/0003-run-queries-in-a-process.md).
- **Binds:** E01, E03, E04, E05, E06, E09
- **Prevents:** a frozen window (OKR-2), two threads on one connection, and a stopped query that goes on working and keeps other programs from writing to the file (OKR-3).
- **Rule, browsing:** a session shall have one task to browse, which alone shall hold its connection. The screens shall send messages to it and receive messages; they shall never call a driver. Each request shall carry a number, and the screens shall ignore an answer whose number is no longer expected. When a read is given up, the file service that the SQLite engine uses shall refuse every further read, so that the engine ends by itself; for a server, the connection shall be closed. IF the task has not answered after 250 ms, for example on a slow disk, THEN the session shall open a new connection and ignore the old one.
- **Rule, queries:** each query that a person writes, and each reading of a view, shall run in a second process of the app, called the query process, with its own read-only connection. It shall send a page only when the app asks for one. Stop shall end this process at once, whatever the engine is doing. The query process shall also end by itself when its link with the app closes, even during a long step, so that a crash of the app leaves nothing behind. IF it ends without an answer, THEN the session shall report the failure and keep everything else.
- **Rule, changes:** changes shall be applied by the app itself, in a task that is never given up, and never in a process that Stop can end. This task shall look for a Stop just before it commits, and afterwards wait for the outcome.
- **Why:** `bsqlite` 0.0.28 cannot interrupt a statement. In the [trial](tickets/epic-open-sqlite/trial-stop.md), ending a process freed the file in 1.5 ms or less, while a query left behind in a task held it for up to 33 s. A view is treated as a query because it can hide a join.

### AD-3 — Results are limited pages of typed values

- **Binds:** E01, E03, E04, E05, E06, E09, E10
- **Prevents:** a memory use that follows the size of the table (CM-1), a different value type for each engine, and shortened values taken for complete ones.
- **Rule:** a driver shall return pages of at most 200 rows and 8 MiB, with an opaque marker for the next page. A grid shall keep at most 64 MiB of pages. For a table, a view, or a key, it shall drop the farthest pages first, and shall mark the grid as no longer current when a page read again differs from its first reading. A query result shall never be read again by itself: at 64 MiB the grid shall stop loading and say so. A value shall be one of: null, boolean, integer, real, exact decimal kept as text, text, bytes, date or time kept as text, list, record, or other with the engine's type name. A value longer than 1,000 characters, and any binary value, shall travel shortened, with its full size, and with the SHA-256 digest of its full content only when the full value is at most 64 KiB. A full value shall be read again by the identity of its row, or, for a row without identity, by the same read at the same position. The driver shall then compare the digest or, without one, the size and the beginning already shown, and shall report a difference as "changed". When a person starts to edit a row, the driver shall read that row again with the digests of all its values; the app shall show this reading and use it as the original values.
- **Why:** a table, a query result, and a Redis hash fit this shape. Digests of every large value would make the first page slow (OKR-1), so they are computed for the one row that a person edits.

### AD-4 — SQLite: a reader for everything, a writer only for the time of an apply

- **Binds:** E01, E03, E04, E06
- **Prevents:** a file changed by the simple act of opening it (INV-3), and a file that other programs cannot use while a person thinks.
- **Rule:** the SQLite driver shall read with the reader of `bsqlite`, in read-only mode and in write mode. It shall never use `sql.sqlite.Open`, because that function opens a writer and sets the journal mode to WAL. To apply confirmed changes, the app shall close all its readers on this file, in every session, and end the query processes that only wait for the next page; then the driver shall open a writer, apply, and close the writer; then the readers shall open again. IF a query is still working on this file, THEN the app shall say so and not start before it ends or the person stops it. To sort a table, the driver shall ask for one page at a time, starting after the last row already shown. Where the rows have no identity, it may count rows from the start instead, until the engine refuses. The driver shall never use a writer of the `trusted` kind, which skips the full check of the file. The writer shall keep the journal mode of the file and use the strongest flush that the engine offers. The driver shall open each connection with a random hash key (`open_with_key`), shall seed its random numbers, and shall set its clock before each statement.
- **Why:** in Blood 0.0.28 a writer on a file without WAL shuts out every other user, and closing a writer can move the content of the `-wal` file into the main file. Without the last three settings, `date('now')` gives a fixed past date, `random()` fails, and a crafted file can slow the app down.

### AD-5 — The driver enforces read-only

- **Binds:** E01, E03, E04, E05, E06, E09
- **Prevents:** a write that passes because the app misread a query.
- **Rule:** each driver shall refuse writes by a means of the engine: a reader for SQLite, a read-only transaction for PostgreSQL. Where the engine has no such means, as with Redis, the driver shall send only the commands on a fixed list. The app shall not decide that a statement is safe by reading its text. In write mode, a typed statement shall first meet the same guard; only when the guard refuses it as a write shall the app ask for a confirmation and send it to the writer. `sql.ReadOnly` alone shall not count as a guard, because it lets a write through when it is sent as a query.
- **Why:** SQL has too many ways to write, including functions, settings, and a `WITH` that ends in an `UPDATE`.

### AD-6 — Files of the app: one folder, a version, and whole replacement

- **Binds:** E02, E03, E07
- **Prevents:** a list lost by an interrupted write, two copies of the app that erase each other's work, and an old version that destroys a newer file.
- **Rule:** the app shall keep its files in one folder named `OpenDBTable` inside the configuration folder of the system, readable by the person alone. Each file shall be JSON with a version number. A write shall take a lock, read the current file again, and replace the whole file in one step. A file that is damaged or newer than the app shall be left as it is. Connections shall be identified by 128 random bits, never by their name.
- **Why:** Blood's standard library offers whole-file replacement and locks on the three systems, and a readable format lets people check that no secret is inside.

### AD-7 — Secrets travel by reference

- **Binds:** E02, E03, E05, E08, E09, E11
- **Prevents:** a password in a file, a message, or a log (INV-4).
- **Rule:** a secret shall follow one path: the password field, `pkg/credentials`, and the driver that signs in. Everything else shall handle a `credentials.Reference`. Test and Connect shall both hand the text to the part of `pkg/credentials` that keeps secrets in memory, and shall use its reference; the field shall then only show that a password is entered. A query process shall receive a secret only through its link with the app, never in its arguments, its environment, or a file. This secret shall be deleted when the form is cancelled or the password changes. While the field holds the text, the state of the screen shall leave it out of every copy, log, and test record. A secret in memory shall be wrapped in `std.Redacted`. The system adapter shall use `ui.desktop.CredentialHost`; where it answers that it is not supported, the app shall offer the session only and shall never write the secret elsewhere.
- **Why:** Blood 0.0.28 stores credentials on macOS only. This decision changes rule 3 of [Architecture](../../architecture.md#rules), which lets no other package hold a secret: a driver has to send it to sign in. Rule 3 stays in force until a decision record replaces it.

### AD-8 — Encryption is chosen in one place

- **Binds:** E05, E08, E09, E12
- **Prevents:** a driver that quietly uses unaudited cryptography, or falls back to no encryption (INV-5).
- **Rule:** drivers shall receive `tls.Tls` and `crypto.Crypto` from the app root and shall never choose them. Until E08 is accepted, the root shall provide `tls.Disabled`, and the session shall accept only the word `localhost`, an address in `127.0.0.0/8`, or `::1`. It shall turn `localhost` into `127.0.0.1`, then `::1` if the first does not answer, without a name lookup, and shall give the driver this numeric address only. The workspace shall never use `tls.Unaudited` or `crypto.Unaudited` outside tests. A mode that prefers encryption but accepts its absence, such as `Prefer`, shall be refused.
- **Why:** Blood's own cryptography is unaudited, and its authors advise against real use. A name that is looked up twice can lead to two different computers.

### AD-9 — The window library stays at the edge

- **Binds:** all
- **Prevents:** screens that can only be tested by eye, and a rewrite of the product when the library changes.
- **Rule:** only `apps/opendbtable`, which includes the benchmark, shall import `ui` and `ui.desktop`, with one exception: `pkg/credentials/system` for the credential store. The state of each screen and its changes shall live in `pkg/screen` as plain functions that need no window. The app shall only draw this state and send events to it.
- **Why:** the VM test engine runs plain functions without a native compiler, which is what the project's server can do today.

### AD-10 — One vocabulary for failures

- **Binds:** all
- **Prevents:** a different message for the same failure in each engine, and technical text shown alone (INV-7).
- **Rule:** a driver shall translate every failure into one of: unreachable, sign-in refused, access denied by the system, in use, timed out, stopped, rejected with an optional position, not a database of this kind, not supported with an optional reason, read-only, damaged, no longer there, changed meanwhile, limit reached, lost, or outcome unknown. The SQLite driver shall report the engine's own limits as "limit reached". It shall read the header of the file itself to name a reason that the engine does not give, such as automatic vacuum or another encoding than UTF-8. The engine's own words shall travel in a separate field, treated as untrusted text (INV-8) and free of secrets (INV-4). The app shall write the sentence that people read.
- **Why:** "outcome unknown" is separate because after a failed commit the app must not claim that nothing changed.

### AD-11 — Changes are data until they are confirmed

- **Binds:** E06, E09, E10
- **Prevents:** a preview that differs from what is run (INV-2), and a write to a row that changed meanwhile.
- **Rule:** the screens shall build a change set; the driver shall turn it into statements with bound values; the review shall show those same statements; the confirmation shall carry their fingerprint, and the driver shall refuse to run anything else. Each row changed or deleted in the grid shall be found by its identity and by its original values, with digests for the shortened ones, and shall count exactly one row, or the transaction is undone. A typed statement may change any number of rows; it shall run in a transaction, and the app shall show the number.
- **Why:** the same rules then serve edits in the grid, imports, and other SQL engines.

### AD-12 — Proof without usage data

- **Binds:** all
- **Prevents:** OKRs that nobody can measure because the app reports nothing (INV-6), and engines called "supported" without proof.
- **Rule:** the app itself, started with `--benchmark`, shall measure OKR-1, OKR-2, OKR-3, and CM-1 in a real window, with reference data made by a generator in the repository. It shall count as abandoned each query that still holds the file 250 ms after Stop, and shall add the memory of the query processes to that of the app. These specs call it the benchmark command. One shared suite in `pkg/driver` shall test every driver; a case that does not apply shall be reported as not applicable, with the ability that is missing. The app shall write no log unless a person asks for one.
- **Why:** measures that anyone can run again are worth more than numbers that only the project sees.

### AD-13 — One pinned toolchain, no silent dependency

- **Binds:** all
- **Prevents:** builds that differ between computers, and a dependency that nobody agreed to.
- **Rule:** the workspace shall pin one version of Blood `[ADOPTED]`. A new package from outside the workspace shall need the agreement of a maintainer `[ADOPTED]`, a locked version, and the smallest list of permissions that works. Native code shall be allowed only for `ui`, `ui.desktop`, and an accepted cryptography library.
- **Why:** native code has all the rights of the app, so each piece needs a reason.

## Consistency conventions

| Concern | Convention |
| --- | --- |
| Words | Use the nouns of the [PRD](prd.md#shared-nouns-and-seams) in code, screens, and documents |
| Packages | `pkg/<subject>`, `pkg/<subject>/<action>`, `pkg/<subject>/<technology>`, as in decision 0002 |
| Identifiers | Lowercase hexadecimal text, made at random, never shown to people |
| Times | Stored in UTC, in the RFC 3339 format; shown in the local time of the computer |
| Text from a database | Always drawn as untrusted text; invalid text is escaped, never dropped |
| Values in statements | Bound, never joined to the text of a statement |
| Names in statements | Quoted by the driver of the engine |
| Tests | Beside the code; rules in plain functions; `native` only for what needs a real layer |
| Test secrets | Invented values, never real ones |

## Stack

Read in the documentation and the interface files of Blood 0.0.28 on 2026-12-31. On 2027-01-01, `bsqlite`, `ui`, and `ui.desktop` were downloaded from Blood's official repository, at the commit of its release. The project does not use them yet.

| Name | Version | Role | Limits that matter |
| --- | --- | --- | --- |
| Blood | 0.0.28 | Language and tools | Early pre-alpha |
| `ui`, `ui.desktop` | 0.0.28 | Window, controls, dialogs, credential store | On Linux: Clang 19 or newer, `wgpu-native` v29, no screen reader support. Windows: experimental. Credential store: macOS only |
| `bsqlite` | 0.0.28 | SQLite engine written in Blood | No `WITH RECURSIVE`, `RIGHT`, `FULL`, or `NATURAL` join, `EXPLAIN`, `ATTACH`, UTF-16, or most correlated subqueries. Writes refuse files with automatic vacuum. One long step cannot be interrupted. One query keeps at most 128 MiB of rows, and one join takes at most 25 million steps |
| `redis` | 0.0.28 | Redis client | One caller at a time; no cluster |
| `pg` | 0.0.28 | PostgreSQL client | IPv4 only; sign-in needs `crypto.Crypto`; no function to cancel a query was found |
| `tls.awslc`, `crypto.awslc` | 0.0.28, with AWS-LC v5.19.0-1 | Candidates for E08 | TLS 1.3 only; to be reviewed |

**Compilers:** the VM test engine needs none. A native build needs Clang 16 or newer. The window library needs the Xcode command line tools 16.3 or newer on macOS.

## Structural seed and operations

```text
apps/opendbtable/        window, choice of adapters, benchmark mode
apps/reference-data/     E01: generator of the sample and reference files
pkg/
├── connection/file/     E02: the connections file
├── credentials/system/  E05: the credential store of the system
├── credentials/session/ E05: secrets kept in memory
├── driver/              E01: the contract, the values, the shared suite
├── driver/sqlite/       E01: SQLite
├── driver/redis/        E05: Redis
├── history/             E03: the query history
├── screen/              E01: the state of the screens
├── session/             E01: opening, reading, stopping, closing
└── session/process/     E01: the link with the query process
```

The files that the app keeps:

```mermaid
erDiagram
    CONNECTIONS_FILE ||--o{ CONNECTION : lists-in-order
    CONNECTION |o--o| REFERENCE : has
    REFERENCE ||--|| SECRET_IN_SYSTEM_STORE : points-to
    HISTORY_FILE ||--o{ HISTORY_ENTRY : lists
    CONNECTION |o--o{ HISTORY_ENTRY : was-used-by
```

- **Environments:** none. OpenDBTable is a desktop app without a server.
- **Running costs:** none for the project, except signing accounts (OQ-5).
- **Checks before a merge:** `blood check`, `blood lint`, and the tests of the VM engine. Native tests and benchmarks need a computer with Clang.
- **Checks before a release:** native tests, the shared suite for each engine, the benchmark, and the observed sessions.
- **Backups:** the app keeps no copy of a person's data. The documentation says where its files are.

## Contract index

| Contract | Status | Owning epic | Canonical path |
| --- | --- | --- | --- |
| Driver contract, values, failures | To be written | E01 | `pkg/driver` |
| Shared driver suite | To be written | E01 | `pkg/driver` |
| Session messages | To be written | E01 | `pkg/session` |
| `connection.manage.Store` | Exists; E02 adds the location and the order | E02 | `pkg/connection/manage` |
| Connections file | To be written | E02 | `pkg/connection/file` |
| Credential service | To be written; `credentials.Reference` exists | E05 | `pkg/credentials` |
| Change set | To be written | E06 | `pkg/driver` |

## Capability map

| Epic | Where it lives | Governed by |
| --- | --- | --- |
| E01 | `driver`, `driver/sqlite`, `session`, `screen`, the app, `apps/reference-data` | AD-1, AD-2, AD-3, AD-4, AD-5, AD-9, AD-10, AD-12 |
| E02 | `connection/manage`, `connection/file`, `screen` | AD-6, AD-7, AD-10 |
| E03 | `session`, `query`, `history`, `screen` | AD-1, AD-2, AD-3, AD-4, AD-5, AD-6, AD-7, AD-10 |
| E04 | `driver`, `session`, `screen` | AD-1, AD-2, AD-3, AD-5 |
| E05 | `driver/redis`, `credentials`, `screen` | AD-1, AD-2, AD-3, AD-5, AD-7, AD-8, AD-10, AD-12 |
| E06 | `driver`, `driver/sqlite`, `session`, `screen` | AD-2, AD-3, AD-4, AD-5, AD-10, AD-11 |
| E07 | Release process, the app | AD-6, AD-12, AD-13 |
| E08 | The app root, `session` | AD-7, AD-8, AD-13 |
| E09 | `driver/postgresql` | AD-1, AD-2, AD-3, AD-5, AD-7, AD-8, AD-10, AD-11, AD-12 |
| E10 | `transfer`, `driver` | AD-3, AD-10, AD-11 |
| E11 | `credentials`, the app | AD-7, AD-9, AD-12 |
| E12 | `driver/<engine>` | AD-1, AD-5, AD-8, AD-12, AD-13 |

## Explicitly deferred decisions

| Decision | Owner | Trigger |
| --- | --- | --- |
| The exact functions of the driver contract | E01 | Its first story |
| The private format between the app and the query process | E01 | Its second story |
| The library for encryption, and TLS 1.2 | E08 | Its spike |
| SSH tunnels: the system's program or a library | E08 | After the choice of a library |
| Credential stores on Windows and Linux | E11 | A version of Blood that offers them, or a decision to write them |
| The package format of each platform | E07 | OQ-1 |
| Translation of the interface | E07 | A contributor offers a language |

## Open questions

- **OQ-2, OQ-3, OQ-6** of the [PRD](prd.md#deferred-decisions-and-risks) can change this spine.
- Can the session task of AD-2 wake the window as soon as a page arrives? The window library has a function for it; the first story of E01 has to prove it.

## Assumptions

- The limits of AD-2 and AD-3 (250 ms, 200 rows, 8 MiB, 64 MiB, 1,000 characters) are starting points for the benchmark.
- The facts in the Stack table come from reading, except for `bsqlite` on Linux. It read a table and a view, was refused an `INSERT`, and left the file identical; a [longer trial](tickets/epic-open-sqlite/trial-stop.md) measured how its queries stop. No window has been opened yet.
- Ending a process is as quick on macOS and Windows as on Linux, and sending pages between two processes costs little. The benchmark confirms or corrects both.
- JSON is good enough for the files of the app; no measure says otherwise.
