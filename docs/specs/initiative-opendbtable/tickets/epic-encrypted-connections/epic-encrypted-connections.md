---
type: epic
title: "Reach remote servers safely"
parent: initiative-opendbtable
covers: [CAP-8, CAP-12]
okrs: [OKR-5]
invariants: [INV-4, INV-5, INV-6, INV-7]
sources: [docs/specs/initiative-opendbtable/prd.md]
companions: [docs/specs/initiative-opendbtable/architecture.md, docs/specs/initiative-opendbtable/ux/README.md, docs/specs/initiative-opendbtable/ux/DESIGN.md, docs/specs/initiative-opendbtable/ux/EXPERIENCE.md]
after: [epic-redis]
refined: false
risk: high
---

# E08: Reach remote servers safely

## Description

A person connects to a server on another computer through a verified encrypted connection or an SSH tunnel. Until this epic is done, only servers on the same computer are reachable.

## Outcome

A person reaches a remote database, and no one on the way can read or change the traffic.

## OKRs

| ID | Measure | Baseline | Passable | Good | Excellent | How Measured | Owning Stories |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OKR-5 | **Engines that really work.** Engines that pass every applicable case of the shared driver suite | 0 | 1 SQL and 1 NoSQL | 2 SQL and 1 NoSQL | 3 SQL and 2 NoSQL | Suite result, on every change to a driver and before each release | S0 |

## Invariants

- **INV-4 — Secrets stay secret:** OpenDBTable shall keep a secret only in the credential store of the operating system or in memory for the length of a session, and shall exclude it from files, history, messages, and copied details.
- **INV-5 — No secret or data in the clear:** IF a server is not on the same computer and the connection is not encrypted and verified, THEN OpenDBTable shall refuse to connect before it sends any data.
- **INV-6 — Nothing leaves the computer:** OpenDBTable shall contact only the servers a person chose to connect to, and shall collect no usage data.
- **INV-7 — Failures are explained:** IF an operation fails, THEN OpenDBTable shall state what failed, whether data changed, and what the person can do next.

## Done when

- A connection with a wrong name, an expired certificate, or an unknown authority is refused with its own message.
- A capture of the network traffic shows no readable data (INV-5).
- The choice of the cryptography library is recorded as a decision with its review status.

## Boundaries

- Non-goal: a switch that ignores certificate errors.
- Non-goal: a cryptography library written for this project.

## References

- parent — [initiative-opendbtable.md](../../initiative-opendbtable.md), section Capabilities
- prd — [prd.md](../../prd.md), epic E08
- architecture — [architecture.md](../../architecture.md#capability-map), line E08
- stories — [tickets/tickets.toml](tickets/tickets.toml)

## Notes

- Unknown: whether `tls.awslc`, based on AWS-LC, can be trusted from end to end, including the verification of certificates; the first entry is a spike, and it can run as early as anyone is available.
- Unknown: Blood has no SSH client in its own catalog that this work has confirmed; using the `ssh` program of the system is one option.
- Assumption: many servers in use only accept TLS 1.2, which the available library does not offer.
- Parked: the detailed requirements and the list of stories are written when this epic starts, from the points saved for it in the PRD.
