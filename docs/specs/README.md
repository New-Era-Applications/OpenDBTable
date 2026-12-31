# Product specs

What OpenDBTable should become, and how the work is cut. Written with the [BMAD method](https://github.com/bmad-code-org/BMAD-METHOD), version 7.3.0.

> [!IMPORTANT]
> **These are drafts.** They describe intentions, not features: nothing here is available yet, and nothing is promised. The [README](../../README.md) remains the only public statement of what the app does.
> The method's questions were answered in the place of the repository owner. The answers to confirm are in the [PRD](initiative-opendbtable/prd.md#assumptions).

## Read in this order

| Document | It answers |
| --- | --- |
| [Brief](initiative-opendbtable/brief.md) | Why build this, and for whom? |
| [PRD](initiative-opendbtable/prd.md) | What must be true, how is it measured, and how is it cut? |
| [UX system](initiative-opendbtable/ux/README.md) | How does it look and behave? |
| [Architecture spine](initiative-opendbtable/architecture.md) | What must all the parts agree on? |
| [Initiative ticket](initiative-opendbtable/initiative-opendbtable.md) | What is the contract, on one page? |
| [Readiness report](initiative-opendbtable/readiness.md) | Are the specs good enough to start? |

## Epics

| Epic | Outcome | Needs | Detail |
| --- | --- | --- | --- |
| [E01: Open a SQLite file and read it](initiative-opendbtable/tickets/epic-open-sqlite/epic-open-sqlite.md) | A person with a SQLite file sees its first rows within the OKR-1 Good band, and the file is unchanged afterwards. | — | Detailed |
| [E02: Keep saved connections](initiative-opendbtable/tickets/epic-saved-connections/epic-saved-connections.md) | A person returns to a database in one action, and no failure ever costs them their list. | E01 | Detailed |
| [E03: Write, run, and stop SQL queries](initiative-opendbtable/tickets/epic-sql-queries/epic-sql-queries.md) | A person answers their own question with SQL, and a slow or wrong query never costs them the app or their data. | E01 | Detailed |
| [E04: Filter, sort, and inspect data](initiative-opendbtable/tickets/epic-explore-data/epic-explore-data.md) | A person who does not know SQL finds a given row in a large table. | E01 | Detailed |
| [E05: Connect to a Redis server](initiative-opendbtable/tickets/epic-redis/epic-redis.md) | A person browses a Redis database with the same habits as a SQLite file, and their password never reaches a file. | E01, E02 | Detailed |
| [E06: Change data with confirmation](initiative-opendbtable/tickets/epic-safe-editing/epic-safe-editing.md) | A person corrects data without fear: nothing changes before they confirm, and a failure leaves the data as it was. | E03, E04 | Detailed |
| [E07: Install the app and trust it](initiative-opendbtable/tickets/epic-install/epic-install.md) | A person who has never seen the project installs the app and answers a first question within the OKR-4 Good band. | E02, E03, E05, E06 | Detailed |
| [E08: Reach remote servers safely](initiative-opendbtable/tickets/epic-encrypted-connections/epic-encrypted-connections.md) | A person reaches a remote database, and no one on the way can read or change the traffic. | E05 | Outline |
| [E09: Connect to a PostgreSQL server](initiative-opendbtable/tickets/epic-postgresql/epic-postgresql.md) | A person uses the same habits on a file and on a server, and OKR-5 reaches its Good band. | E03, E05, E08 | Outline |
| [E10: Move data in and out](initiative-opendbtable/tickets/epic-import-export/epic-import-export.md) | A person takes data to another tool and back without losing a value. | E04, E06 | Outline |
| [E11: Work on macOS, Windows, and Linux](initiative-opendbtable/tickets/epic-all-platforms/epic-all-platforms.md) | A person finds the same features and the same safety on each of the three systems. | E01, E05 | Outline |
| [E12: Grow the list of engines](initiative-opendbtable/tickets/epic-more-engines/epic-more-engines.md) | Adding an engine no longer needs a change to the screens or to the other engines, and OKR-5 reaches its Excellent band. | E08, E09 | Outline |

**Detailed** means that every requirement and story is listed. **Outline** means that the goal and the limits are set, and that the details are written when the epic starts.

## Identifiers

| Prefix | Meaning | Defined in |
| --- | --- | --- |
| `OKR` | A measured goal | PRD |
| `INV` | A rule that is never broken | PRD |
| `CAP` | Something a person can do | PRD |
| `UJ` | A journey | PRD |
| `OQ` | A question for the repository owner or the maintainers | PRD |
| `AD` | An architecture decision of the specs | Architecture spine |
| `E01-REQ-01` | A requirement of an epic | The ticket of the epic |

An identifier is never reused. An `AD` becomes a [decision record](../decisions/README.md) when it is accepted and code depends on it.
