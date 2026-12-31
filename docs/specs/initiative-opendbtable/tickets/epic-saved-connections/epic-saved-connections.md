---
type: epic
title: "Keep saved connections"
parent: initiative-opendbtable
covers: [CAP-4]
okrs: [OKR-4]
invariants: [INV-1, INV-4, INV-6, INV-7, INV-8]
sources: [docs/specs/initiative-opendbtable/prd.md]
companions: [docs/specs/initiative-opendbtable/architecture.md, docs/specs/initiative-opendbtable/ux/README.md, docs/specs/initiative-opendbtable/ux/DESIGN.md, docs/specs/initiative-opendbtable/ux/EXPERIENCE.md]
after: [epic-open-sqlite]
refined: true
risk: medium
---

# E02: Keep saved connections

## Description

A person saves a connection once and finds it again after a restart. The use cases already exist in `pkg/connection/manage`; this epic adds the location, the file that keeps them, and the screen.

## Outcome

A person returns to a database in one action, and no failure ever costs them their list.

## OKRs

| ID | Measure | Baseline | Passable | Good | Excellent | How Measured | Owning Stories |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OKR-4 | **First use without help.** People, out of 5 who have never used the app, who open the sample file and run a query within 5 minutes without help | No sessions held | 3 of 5 | 4 of 5 | 5 of 5 | Observed sessions with volunteers, before the first public release and after each redesign | Measured by E07 |

## Invariants

- **INV-1 — Read-only by default:** OpenDBTable shall open every session in read-only mode, including a session whose previous opening used write mode.
- **INV-4 — Secrets stay secret:** OpenDBTable shall keep a secret only in the credential store of the operating system or in memory for the length of a session, and shall exclude it from files, history, messages, and copied details.
- **INV-6 — Nothing leaves the computer:** OpenDBTable shall contact only the servers a person chose to connect to, and shall collect no usage data.
- **INV-7 — Failures are explained:** IF an operation fails, THEN OpenDBTable shall state what failed, whether data changed, and what the person can do next.
- **INV-8 — Database content is only text:** OpenDBTable shall display names, values, and messages that come from a database as plain text, and shall never run or interpret them.

## Requirements

- **E02-REQ-01 — Save a connection:** WHEN a person saves the open session, OpenDBTable shall keep its name, its engine, and its location, and propose the file name as the name.
- **E02-REQ-02 — Find it again:** WHEN the app starts, OpenDBTable shall list every saved connection in the order the person chose.
- **E02-REQ-03 — Open it:** WHEN a person opens a saved connection, OpenDBTable shall start a read-only session on its location.
- **E02-REQ-04 — Edit it:** WHEN a person confirms a new name or location, OpenDBTable shall save it under the same identifier.
- **E02-REQ-05 — Order the list:** WHEN a person moves a connection in the list, OpenDBTable shall keep the new order; a new connection goes to the end.
- **E02-REQ-06 — Delete it:** WHEN a person confirms the deletion of a connection, OpenDBTable shall remove it from the list and leave the database untouched.
- **E02-REQ-07 — Refuse a blank name:** IF a name holds no visible character, THEN OpenDBTable shall refuse it and keep the previous name.
- **E02-REQ-08 — Allow the same name twice:** WHEN two connections share a name, OpenDBTable shall show the location of each beside its name.
- **E02-REQ-09 — Survive a failed save:** IF the list cannot be written, THEN OpenDBTable shall keep the previous file intact and say that the change is not saved.
- **E02-REQ-10 — Protect a file it cannot read:** IF the connections file is damaged or comes from a newer version, THEN OpenDBTable shall leave the file unchanged, say why, and turn saving off for that run.
- **E02-REQ-11 — Respect another window:** IF another running copy of the app changed the connections file, THEN OpenDBTable shall read it again before it writes.
- **E02-REQ-12 — Handle a missing database:** IF the database of a saved connection is missing, THEN OpenDBTable shall say so and offer to choose another location.
- **E02-REQ-13 — Name the environment:** WHEN a person gives a connection the environment Local, Development, Preproduction, or Production, OpenDBTable shall show that word in the list and in the title line of its sessions.
- **E02-REQ-14 — Keep favorites:** WHEN a person marks a connection as a favorite, OpenDBTable shall also list it in the sidebar while no database is open.
- **E02-REQ-15 — Find a connection:** WHEN a person types in the search field of the list, OpenDBTable shall show only the connections whose name, engine, or location contains that text.

## Story Coverage Matrix

| Story | Chunky Vertical Slice | Requirements Covered | Binding Invariants | OKRs Moved |
| --- | --- | --- | --- | --- |
| **S1** | A person saves a connection and finds it after a restart | E02-REQ-01, E02-REQ-02, E02-REQ-03, E02-REQ-09, E02-REQ-10, E02-REQ-11, E02-REQ-12 | INV-1, INV-4, INV-6, INV-7, INV-8 | — |
| **S2** | A person tidies the list of connections | E02-REQ-04, E02-REQ-05, E02-REQ-06, E02-REQ-07, E02-REQ-08, E02-REQ-13, E02-REQ-14, E02-REQ-15 | INV-1, INV-4, INV-6, INV-7, INV-8 | — |

## Done when

- Saved connections are listed in the same order after a restart.
- An interrupted write leaves the previous list readable (INV-7).
- The connections file holds no secret (INV-4), checked by a test that searches it for a known password.
- The existing rules of `connection.manage` still pass their tests.

## Boundaries

- Non-goal: folders, free tags, and custom colors for connections; later, when a list of more than 20 connections is reported as hard to use.
- Non-goal: sharing or synchronizing connections between computers.
- Touch point: `credentials` — a connection holds only a reference; owner: E05.

## References

- parent — [initiative-opendbtable.md](../../initiative-opendbtable.md), section Capabilities
- prd — [prd.md](../../prd.md), epic E02
- architecture — [architecture.md](../../architecture.md#capability-map), line E02
- design — [DESIGN.md](../../ux/DESIGN.md), [information-architecture](../../ux/EXPERIENCE.md#information-architecture), [saved-connections](../../ux/EXPERIENCE.md#saved-connections), [state-patterns](../../ux/EXPERIENCE.md#state-patterns), [tone-of-voice](../../ux/EXPERIENCE.md#tone-of-voice)
- stories — [tickets/tickets.toml](tickets/tickets.toml)

## Notes

- Proposed 2026-12-31 (PRD assumption 8): two connections may share a name, because names belong to people and identifiers belong to the app.
- Proposed 2026-12-31 (PRD assumption 8): the list keeps the person's own order; it is not sorted by name or date.
- Assumption: one file for all connections is enough up to several hundred connections.
