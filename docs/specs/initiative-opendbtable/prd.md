---
title: "OpenDBTable PRD"
template: prd
status: draft
created: "2026-12-31"
updated: "2027-01-01"
sources: [docs/specs/initiative-opendbtable/brief.md, README.md, docs/architecture.md]
---

# OpenDBTable PRD

## Table of Contents

- [Problem and users](#problem-and-users)
- [OKRs](#okrs)
- [Scope and non-goals](#scope-and-non-goals)
- [Invariants](#invariants)
- [Shared nouns and seams](#shared-nouns-and-seams)
- [Journeys](#journeys)
- [Capabilities Matrix](#capabilities-matrix)
- [Epic map](#epic-map)
- [Deferred decisions and risks](#deferred-decisions-and-risks)
- [Assumptions](#assumptions)

## Problem and users

This document is for the people who build OpenDBTable. It builds on the [brief](brief.md) and on the public [README](../../../README.md).

People who work with databases need a quick and safe look inside them. Today they change tools with each kind of database, and they work in windows where a slip can change real data. OpenDBTable gives them one app where reading is always safe and writing is always deliberate.

- **Developers who work alone or in a small team** come first. Their job: open a local database, understand it, fix a value.
- **People who analyse data** come next. Their job: answer a question with a query and take the result elsewhere.
- **People who run shared servers** come once encryption is ready.
- **Not served:** people whose main work is to administer servers, accounts, and backups.

## OKRs

The app collects no usage data (INV-6). Every measure therefore comes from tests, benchmarks, and observed sessions with volunteers. All bands are proposals: nothing has been measured yet.

| ID | Measure | Baseline | Passable | Good | Excellent | How Measured | Epics |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OKR-1 | **Time to first rows.** Time from confirming a file to the first page of rows on screen (p95 of 20 runs) | Not measured; no such feature exists | ≤ 2 s | ≤ 1 s | ≤ 300 ms | Benchmark on the reference computer with the 1 GB reference SQLite file, before each release; the first run after a restart of the computer is reported apart | E01, E11 |
| OKR-2 | **No frozen window.** Longest gap between two frames while data loads, a query runs, or a person scrolls | Not measured | ≤ 100 ms | ≤ 50 ms | ≤ 17 ms | Frame timings recorded by the same benchmark, before each release | E01, E03, E04, E05, E06, E09, E10, E11 |
| OKR-3 | **Stop means stop.** Time from pressing Stop to a session that accepts the next query (p95 of 20 runs) | Not measured | ≤ 1 s | ≤ 300 ms, with at most 5 of the 20 queries abandoned | ≤ 100 ms, with none abandoned | Benchmark with the slow-query set, before each release | E01, E03, E09 |
| OKR-4 | **First use without help.** People, out of 5 who have never used the app, who open the sample file and run a query within 5 minutes without help | No sessions held | 3 of 5 | 4 of 5 | 5 of 5 | Observed sessions with volunteers, before the first public release and after each redesign | E01, E02, E03, E07, E11 |
| OKR-5 | **Engines that really work.** Engines that pass every applicable case of the shared driver suite | 0 | 1 SQL and 1 NoSQL | 2 SQL and 1 NoSQL | 3 SQL and 2 NoSQL | Suite result, on every change to a driver and before each release | E01, E05, E08, E09, E12 |

**Counter-metrics.** They must not get worse while the OKRs improve.

- **CM-1, memory:** the app stays under 500 MB while it browses the 1 GB reference file.
- **CM-2, honest support:** no case of the shared driver suite is removed or weakened to make an engine pass.
- **CM-3, one confirmation:** applying a set of changes takes exactly one confirmation, so that people keep reading it.

## Scope and non-goals

**In now** (epics E01 to E07)

- SQLite files: open, browse, query, filter, and edit.
- Redis servers on the same computer: connect, browse, and read.
- Saved connections, stored passwords, query history.
- A package that people can install and check.

**Later, and what brings it in**

| Later | Trigger |
| --- | --- |
| Remote servers, SSH tunnels (E08) | A cryptography library is accepted (OQ-2) |
| PostgreSQL (E09) | E08 is done |
| Import and export (E10) | Filters and confirmed writes are done |
| The three platforms at the same level (E11) | The missing parts exist in Blood, or the project decides to write them |
| More engines (E12) | The driver contract has carried three different engines |
| Completion and colors in the editor | Observed sessions show that people need them |
| Changing data in Redis | Safe editing has proven itself on SQLite |

**Never**

- Usage statistics, accounts, or advertising.
- Synchronizing connections or secrets through a server.
- Administration of servers, users, and backups.
- A setting that ignores certificate errors.

## Invariants

- **INV-1 — Read-only by default:** OpenDBTable shall open every session in read-only mode, including a session whose previous opening used write mode.
- **INV-2 — No surprise writes:** OpenDBTable shall send a change to a database only after a person confirms the exact change shown on screen.
- **INV-3 — Reading changes nothing:** WHILE a session is in read-only mode, OpenDBTable shall leave the stored data of the database unchanged; for a SQLite file, the main file and its `-wal` file stay byte-identical unless another program changes them.
- **INV-4 — Secrets stay secret:** OpenDBTable shall keep a secret only in the credential store of the operating system or in memory for the length of a session, and shall exclude it from files, history, messages, and copied details.
- **INV-5 — No secret or data in the clear:** IF a server is not on the same computer and the connection is not encrypted and verified, THEN OpenDBTable shall refuse to connect before it sends any data.
- **INV-6 — Nothing leaves the computer:** OpenDBTable shall contact only the servers a person chose to connect to, and shall collect no usage data.
- **INV-7 — Failures are explained:** IF an operation fails, THEN OpenDBTable shall state what failed, whether data changed, and what the person can do next.
- **INV-8 — Database content is only text:** OpenDBTable shall display names, values, and messages that come from a database as plain text, and shall never run or interpret them.

## Shared nouns and seams

| Noun | What it is | Main states | Where its record lives |
| --- | --- | --- | --- |
| **Connection** | A saved way to reach a database: name, engine, location, reference to a secret. In code: `connection.Profile` | Saved, deleted | The connections file of the app |
| **Secret** | A password or a key | Remembered, for this session, absent | The credential store of the system, or memory |
| **Engine** | A kind of database and what it can do | Supported when it passes the suite | The code of its driver |
| **Session** | An open connection | Opening, read-only, write mode, busy, lost, closed | Memory |
| **Entry** | What a database contains: a table, a view, a key, a collection. In code: `catalog.Kind` | Listed, gone | The database |
| **Page** | A limited group of rows or items, with a way to get the next one | Loading, loaded, no longer current | Memory |
| **Value** | One typed piece of data, possibly shortened | Complete, shortened | The database |
| **Query** | Text that a person runs, with its result | Running, done, failed, stopped | Memory; its text in the history |
| **Change set** | Pending changes to apply together | Pending, reviewed, applied, refused | Memory until applied |

```mermaid
erDiagram
    CONNECTION }o--|| ENGINE : uses
    CONNECTION |o--o| SECRET : refers-to
    CONNECTION |o--o{ SESSION : opens
    SESSION ||--o{ ENTRY : lists
    SESSION ||--o{ QUERY : runs
    SESSION ||--o| CHANGE_SET : prepares
    ENTRY ||--o{ PAGE : is-read-by
    QUERY ||--o{ PAGE : returns
    PAGE ||--o{ VALUE : holds
```

**Seams**

- **The driver contract** separates the app from every engine. It belongs to E01; E05 and E09 are the tests of its shape.
- **The operating system** gives file dialogs, a credential store, and windows. Blood 0.0.28 does not cover them equally on the three systems.
- **Files written by other programs** can be locked, moved, or changed at any moment. OpenDBTable never assumes that it is alone.

## Journeys

### UJ-1: Nora looks into a file

Nora, a developer, receives a SQLite file from a colleague. She opens it (E01), sees its tables, and scrolls through the largest one (E01). She filters it to one customer (E04), reads a long text in full (E04), and saves the connection for tomorrow (E02). The file has not changed.

### UJ-2: Malik answers a question

Malik analyses data. He opens a saved connection (E02) and writes a query with two joins (E03). It takes too long, so he stops it (E03), corrects it, and runs it again. The next week he finds it in the history (E03).

### UJ-3: Aïcha checks a cache

Aïcha works on a web service that uses a local Redis server. She adds the connection, tests it, and chooses to remember the password (E05). She searches for the key of a session, reads its value and its time to live, and understands why her user was signed out (E05).

### UJ-4: Tom corrects a price

Tom keeps the catalog of a small shop in SQLite. He turns on write mode (E06), corrects three prices, and reviews them. One breaks a rule of the table, so nothing changes and the app names it. He fixes it and confirms: the three prices change together.

```mermaid
flowchart LR
    A[Open read-only] --> B[Turn on write mode]
    B --> C[Prepare changes]
    C --> D[Review exact statements]
    D -->|Confirm| E{All succeed?}
    E -->|Yes| F[All applied]
    E -->|No| G[None applied, reason shown]
    G --> C
    D -->|Go back| C
```

### UJ-5: Inès tries the app for the first time

Inès has never seen the project. She installs the app, opens it without a warning, and starts with the sample file (E07). Five minutes later she has run her first query (E03).

## Capabilities Matrix

| ID | Capability | Owning Epics | OKRs Moved |
| --- | --- | --- | --- |
| CAP-1 | Open a SQLite file | E01 | OKR-1, OKR-4 |
| CAP-2 | See what a database contains: tables, views, keys, or equivalents | E01, E05, E09 | OKR-4 |
| CAP-3 | Read data page by page | E01, E04, E05, E09 | OKR-1, OKR-2 |
| CAP-4 | Save, edit, order, and delete connections | E02 | OKR-4 |
| CAP-5 | Write, run, and stop a query | E03, E09 | OKR-2, OKR-3, OKR-4 |
| CAP-6 | Find a previous query | E03 | OKR-4 |
| CAP-7 | Filter, sort, inspect, and copy data | E04 | OKR-2 |
| CAP-8 | Connect to a server, test the connection, and understand a failure | E05, E08, E09 | OKR-5 |
| CAP-9 | Protect saved secrets | E05, E11 | OKR-4 |
| CAP-10 | Change data with confirmation | E06 | OKR-2 |
| CAP-11 | Install the app and move to a newer version | E07 | OKR-4 |
| CAP-12 | Reach remote servers through encryption or an SSH tunnel | E08 | OKR-5 |
| CAP-13 | Import and export data | E10 | OKR-2 |
| CAP-14 | Add an engine behind one shared contract | E01, E05, E09, E12 | OKR-5 |
| CAP-15 | Work on macOS, Windows, and Linux | E11 | OKR-4 |

## Epic map

The build order is the order of this list. E01 to E07 are detailed and ready to be reviewed. E08 to E12 are described on purpose in less detail: they will be refined when they start, with what the first epics have taught.

### E01: Open a SQLite file and read it

A person picks a SQLite file, sees its tables and views, and reads rows page by page. This is the first visible feature, so it also proves the foundations the other epics reuse: the window, the session, the driver contract, and the shared data grid.

**Needs:** nothing. **Covers:** CAP-1, CAP-2, CAP-3, CAP-14. **Ticket:** [epic-open-sqlite](tickets/epic-open-sqlite/epic-open-sqlite.md).

**Saved for this epic:** the exact columns of the structure view; the format of the reference files and the generator that creates them; how the grid keeps its scroll position while pages load.

### E02: Keep saved connections

A person saves a connection once and finds it again after a restart. The use cases already exist in `pkg/connection/manage`; this epic adds the location, the file that keeps them, and the screen.

**Needs:** E01. **Covers:** CAP-4. **Ticket:** [epic-saved-connections](tickets/epic-saved-connections/epic-saved-connections.md).

**Saved for this epic:** the exact fields of the connections file; keyboard shortcuts for moving a connection; how long to wait for the file lock.

### E03: Write, run, and stop SQL queries

A person writes SQL, runs it, reads the result in the same grid, stops it when it takes too long, and finds it again later. Queries stay read-only until E06.

**Needs:** E01. **Covers:** CAP-5, CAP-6. **Ticket:** [epic-sql-queries](tickets/epic-sql-queries/epic-sql-queries.md).

**Saved for this epic:** the keys that run and stop a query; the number of history entries to keep; the contents of the slow-query set.

### E04: Filter, sort, and inspect data

A person finds the rows they need without writing SQL, then looks at one value in full or copies it.

**Needs:** E01. **Covers:** CAP-3, CAP-7. **Ticket:** [epic-explore-data](tickets/epic-explore-data/epic-explore-data.md).

**Saved for this epic:** how `contains` treats upper and lower case; the display of dates kept as numbers; the shape of a JSON value in the inspector.

### E05: Connect to a Redis server

A person connects to a Redis server on the same computer, browses its keys, and reads their values. Redis is the first NoSQL engine and the first one with an address and a password, so this epic also brings the connection test and the storage of secrets.

**Needs:** E01, E02. **Covers:** CAP-2, CAP-3, CAP-8, CAP-9, CAP-14. **Ticket:** [epic-redis](tickets/epic-redis/epic-redis.md).

**Saved for this epic:** how key names are grouped by a separator; the exact list of reading commands; the size of a batch of keys.

### E06: Change data with confirmation

A person turns on write mode for one session, prepares changes in the grid, reviews exactly what will happen, and applies everything or nothing. It starts with SQLite.

**Needs:** E03, E04. **Covers:** CAP-10. **Ticket:** [epic-safe-editing](tickets/epic-safe-editing/epic-safe-editing.md).

**Saved for this epic:** how a person types NULL, an empty text, or a binary value; the wording of the confirmation; the largest number of pending changes.

### E07: Install the app and trust it

A person downloads the app, opens it without a security warning, and learns it with a sample file. A release leaves only when the measures pass. The platforms of the first release are chosen by the repository owner (OQ-1).

**Needs:** E02, E03, E05, E06. **Covers:** CAP-11. **Ticket:** [epic-install](tickets/epic-install/epic-install.md).

**Saved for this epic:** the content of the sample database; the package format of each platform; the script of the observed sessions.

### E08: Reach remote servers safely

A person connects to a server on another computer through a verified encrypted connection or an SSH tunnel. Until this epic is done, only servers on the same computer are reachable.

**Needs:** E05. **Covers:** CAP-8, CAP-12. **Ticket:** [epic-encrypted-connections](tickets/epic-encrypted-connections/epic-encrypted-connections.md).

**Saved for this epic:** how a person adds a private certificate authority; client certificates; SSH keys, agents, and known hosts; servers that only speak TLS 1.2.

### E09: Connect to a PostgreSQL server

A person browses and queries a PostgreSQL database with the same screens. It is the first SQL server, with several schemas, many types, and real concurrency.

**Needs:** E03, E05, E08. **Covers:** CAP-2, CAP-3, CAP-5, CAP-8, CAP-14. **Ticket:** [epic-postgresql](tickets/epic-postgresql/epic-postgresql.md).

**Saved for this epic:** the versions of PostgreSQL to support; how schemas appear in the list; the display of arrays, ranges, and custom types.

### E10: Move data in and out

A person exports a table or a result to a file, and imports a file into a table after a preview.

**Needs:** E04, E06. **Covers:** CAP-13. **Ticket:** [epic-import-export](tickets/epic-import-export/epic-import-export.md).

**Saved for this epic:** the formats to start with; CSV and JSON are the candidates; text encodings and separators; how an export marks NULL; protection against cells that a spreadsheet would run as formulas.

### E11: Work on macOS, Windows, and Linux

The same app works on the three target systems, with the credential store, the keyboard habits, and the accessibility of each. This epic describes what each system still needs; it does not decide the order of the releases.

**Needs:** E01, E05. **Covers:** CAP-9, CAP-15. **Ticket:** [epic-all-platforms](tickets/epic-all-platforms/epic-all-platforms.md).

**Saved for this epic:** the Linux distributions and the minimum versions; a credential store for Linux and for Windows; file locks on Windows.

### E12: Grow the list of engines

Contributors add engines from the README's list of goals, one package at a time, and each one proves itself with the same suite.

**Needs:** E08, E09. **Covers:** CAP-14. **Ticket:** [epic-more-engines](tickets/epic-more-engines/epic-more-engines.md).

**Saved for this epic:** the way to choose the next engine; engines whose license or access prevents automatic tests; engines that share a protocol with a supported one.

## Deferred decisions and risks

**Decisions that belong to the repository owner.** These specs work without them until the date given, but cannot take them.

| ID | Question | Owner | Needed before |
| --- | --- | --- | --- |
| OQ-1 | Which platforms does the first release cover, and in what order do the others follow? | Repository owner | E07 starts |
| OQ-2 | Who has the experience to review the choice of cryptography library? | Repository owner | E08 starts |
| OQ-3 | Is a public release acceptable while Blood is pre-alpha, and under what label? | Repository owner | E07 starts |
| OQ-4 | What is the private channel to report a vulnerability? | Repository owner | First release |
| OQ-5 | Who pays for and holds the signing accounts that the chosen platforms require? | Repository owner | E07 starts |
| OQ-6 | Can the project also download Blood's `redis` package and, to open a window on Linux, `wgpu-native` v29 and the development packages of the window library? `bsqlite`, `ui`, and `ui.desktop` were approved on 2027-01-01. | Repository owner | E05 starts; first window built on Linux |
| OQ-7 | Which computer is the reference for the measures? | Maintainers | End of E01 |

**Risks**

| Risk | What it could cost | What is done about it |
| --- | --- | --- |
| Blood is early pre-alpha and its packages change | Rewrites at each version | One pinned version; engine and window packages used in one place each (AD-9, AD-13) |
| The window library cannot carry a fast data grid | The whole plan | E01 meets it first, with a benchmark |
| A long step in the SQLite engine cannot be interrupted | OKR-3 | Settled by a [trial](tickets/epic-open-sqlite/trial-stop.md): each query runs in a separate process, which Stop ends (AD-2). Measured on Linux only |
| The SQLite engine refuses large sorts and joins | Trust, and the use of large files | Sorting asks for one page at a time; the app says that the limit is its own |
| The SQLite engine refuses some valid files and queries, such as `WITH RECURSIVE` | Trust: a person thinks that their query is wrong | The app says that the limit is its own; the list of limits is public. If too many people meet one, the native SQLite library becomes an option |
| A defect in the SQLite engine damages a file | Data loss, and the end of trust | Reading uses a reader that cannot write; the tests of E06 stop the process at random moments |
| Cryptography is not audited | Leaked secrets | Remote servers stay refused until E08 (INV-5) |
| One maintainer, twelve epics | Nothing ships | E01 to E03 are already useful when run from the source code. A release needs E01 to E07 |

## Assumptions

Answers given in the place of the repository owner during this run. Each one can be changed; the last column says what it would affect.

| # | Assumption | If it is wrong |
| --- | --- | --- |
| 1 | SQLite is the first SQL engine: no server, no password, no network | E01 to E04 and E06 change their engine |
| 2 | Redis is the first NoSQL engine, because Blood already has a client for it | E05 is rewritten |
| 3 | PostgreSQL is the third engine | E09 is replaced; the rest stays |
| 4 | Remote servers are refused until encryption is accepted | INV-5 and E05 change |
| 5 | The app collects nothing and never looks for updates | INV-6, OKR measures, and E07 change |
| 6 | Every session starts read-only | INV-1 and the promise of the brief change |
| 7 | The bands of the OKRs are reachable | Bands change after the first benchmark |
| 8 | Two connections may share a name, and the list keeps the person's own order | E02 changes |
| 9 | The query history is on by default and stays local | E03 changes |
| 10 | The interface is in English first | Every text of the app moves to a translation file earlier |
| 11 | Development can start on one system without deciding the order of the releases | OQ-1 becomes urgent |
| 12 | Where the first mockups and these specs disagree, the specs keep four rules: amber only for writing, no total that nobody has counted, only supported engines, and changes applied together | The [interface](ux/README.md#what-comes-from-the-mockups), E04, E05, and E06 change |
