---
type: epic
title: "Install the app and trust it"
parent: initiative-opendbtable
covers: [CAP-11]
okrs: [OKR-4]
invariants: [INV-4, INV-6, INV-7]
sources: [docs/specs/initiative-opendbtable/prd.md]
companions: [docs/specs/initiative-opendbtable/architecture.md, docs/specs/initiative-opendbtable/ux/README.md, docs/specs/initiative-opendbtable/ux/DESIGN.md, docs/specs/initiative-opendbtable/ux/EXPERIENCE.md]
after: [epic-saved-connections, epic-sql-queries, epic-redis, epic-safe-editing]
refined: true
risk: high
---

# E07: Install the app and trust it

## Description

A person downloads the app, opens it without a security warning, and learns it with a sample file. A release leaves only when the measures pass. The platforms of the first release are chosen by the repository owner (OQ-1).

## Outcome

A person who has never seen the project installs the app and answers a first question within the OKR-4 Good band.

## OKRs

| ID | Measure | Baseline | Passable | Good | Excellent | How Measured | Owning Stories |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OKR-4 | **First use without help.** People, out of 5 who have never used the app, who open the sample file and run a query within 5 minutes without help | No sessions held | 3 of 5 | 4 of 5 | 5 of 5 | Observed sessions with volunteers, before the first public release and after each redesign | S2 |

## Invariants

- **INV-4 — Secrets stay secret:** OpenDBTable shall keep a secret only in the credential store of the operating system or in memory for the length of a session, and shall exclude it from files, history, messages, and copied details.
- **INV-6 — Nothing leaves the computer:** OpenDBTable shall contact only the servers a person chose to connect to, and shall collect no usage data.
- **INV-7 — Failures are explained:** IF an operation fails, THEN OpenDBTable shall state what failed, whether data changed, and what the person can do next.

## Requirements

- **E07-REQ-01 — Build from a tag:** WHEN a maintainer starts a release, the release process shall build one installable package for each chosen platform from a tagged commit.
- **E07-REQ-02 — Sign it:** The release process shall sign each package in the way its platform requires to open it without a security warning.
- **E07-REQ-03 — Let people check it:** WHEN a release is published, the release process shall publish the SHA-256 checksum of every file.
- **E07-REQ-04 — Welcome a new person:** WHEN the app starts without any saved connection, OpenDBTable shall show how to open a file and offer a sample database.
- **E07-REQ-05 — Say what it is:** WHEN a person opens the About view, OpenDBTable shall show the version, the license, and the notices of third parties.
- **E07-REQ-06 — Keep data across versions:** WHEN a newer version starts for the first time, OpenDBTable shall read the connections and the history of the previous release.
- **E07-REQ-07 — Never check for updates:** OpenDBTable shall make no network request to look for a newer version.
- **E07-REQ-08 — Name the minimum system:** IF the operating system is older than the minimum, THEN the package or the app shall name the minimum version.
- **E07-REQ-09 — Say where data lives:** The documentation shall list every place where the app stores data and how to remove it.
- **E07-REQ-10 (OKR-4) — Watch five people:** WHEN a release candidate is ready, the maintainers shall record how many of 5 volunteers open the sample file and run a query within 5 minutes without help.
- **E07-REQ-11 — Stop a bad release:** IF a measure of OKR-1 to OKR-5 is below its Passable band, or the peak memory exceeds the limit of CM-1, THEN the release process shall stop.

## Story Coverage Matrix

| Story | Chunky Vertical Slice | Requirements Covered | Binding Invariants | OKRs Moved |
| --- | --- | --- | --- | --- |
| **S1** | A person installs the app and starts with the sample file | E07-REQ-01, E07-REQ-02, E07-REQ-03, E07-REQ-04, E07-REQ-05, E07-REQ-06, E07-REQ-07, E07-REQ-08, E07-REQ-09 | INV-4, INV-6, INV-7 | — |
| **S2** | Maintainers know that a release is good enough | E07-REQ-10, E07-REQ-11 | INV-4, INV-6, INV-7 | OKR-4 |

## Done when

- A person who is not a developer installs the app on a clean computer without a warning.
- The release report shows OKR-1 to OKR-5 at the Passable band or better, and OKR-4 at the Good band.
- The public README, the security policy, and the documentation say what is supported, and nothing more.

## Boundaries

- Non-goal: automatic updates; later, once a signed update channel is decided.
- Non-goal: app stores.
- Touch point: `SECURITY.md` — a private reporting channel must exist before a release; owner: repository owner (OQ-4).

## References

- parent — [initiative-opendbtable.md](../../initiative-opendbtable.md), section Capabilities
- prd — [prd.md](../../prd.md), epic E07
- architecture — [architecture.md](../../architecture.md#capability-map), line E07
- design — [DESIGN.md](../../ux/DESIGN.md), [first-launch](../../ux/EXPERIENCE.md#first-launch), [tone-of-voice](../../ux/EXPERIENCE.md#tone-of-voice), [key-flows](../../ux/EXPERIENCE.md#key-flows)
- stories — [tickets/tickets.toml](tickets/tickets.toml)

## Notes

- Open question: OQ-1, platforms of the first release; owner: repository owner.
- Open question: OQ-3, whether a pre-alpha language is acceptable for a public release; owner: repository owner.
- Source conflict: Blood advises against production use, and a release invites real use. Until OQ-3 is answered, a release is a preview and says so.
