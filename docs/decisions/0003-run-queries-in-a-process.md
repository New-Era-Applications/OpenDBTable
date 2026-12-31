# 0003: Run queries in a separate process

- **Status:** Accepted
- **Date:** 2027-01-01

## Context

A person must be able to stop a query that takes too long. `bsqlite`, the SQLite engine written in Blood, has no function to interrupt a statement, and Blood cannot end a task by force. A [trial](../specs/initiative-opendbtable/tickets/epic-open-sqlite/trial-stop.md) on a 1 GB file compared three ways:

| Way | A stopped query frees the file after | Queries left running, out of 80 |
| :--- | :--- | :--- |
| Look for Stop between two rows | up to 3.5 s | 66 |
| Also refuse the file reads of the engine | up to 3.5 s | 35 |
| End a separate process | up to 1.5 ms | 0 |

One heavier query held the file for 33 s after Stop. During that time, no other program could write to it.

## Decision

Each query that a person writes, and each reading of a view, runs in a second process of the app with its own read-only connection. Stop ends that process.

- Browsing a table stays in a task of the app.
- Changes are applied by the app itself, never in a process that Stop can end.
- The second process also ends by itself when the app closes or crashes.
- A secret reaches it only through its private link with the app.

## Consequences

- **Easier:** stopping any query, whatever the engine does; surviving a crash of the engine; giving back memory.
- **Harder:** the app needs the permission to start its own program, and a private format to carry pages from one process to the other.
- **Limit:** measured on Linux only, with a file already in memory. The cost of carrying the pages was not measured.
- **Reconsider** if Blood offers a way to interrupt a statement, or if a platform makes a second process slow or forbids it.
