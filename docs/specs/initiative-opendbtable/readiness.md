---
title: "OpenDBTable readiness report"
status: draft
created: "2026-12-31"
updated: "2027-01-01"
---

# OpenDBTable readiness report

**Verdict: the specs are ready for the repository owner to review, and not yet for building.** They hold together, but most answers in them were given in the owner's place. The packages that E01 needs are approved and downloaded, and the trial about stopping a query is done. Its first story can start.

## What was checked

| Check | Result |
| --- | --- |
| Every identifier used is defined once | Pass: 5 OKR, 8 INV, 15 CAP, 13 AD, 7 OQ, and 120 requirements |
| Every requirement belongs to exactly one story | Pass, for E01 to E07 |
| Every capability has an epic, every rule a story, every measure a requirement | Pass |
| No cycle between epics or stories | Pass |
| Links, anchors, and design tokens | Pass |
| Color contrast | Pass, in light and dark |

These checks ran with a script made for the occasion, which was first tried on seven faults introduced on purpose: it found all of them. The project does not keep this script.

## Grades

A separate reviewer, who had not written the specs, read them against the criteria of the method and found 15 problems. After the corrections, the reviewer read the result again and found 6 contradictions that the corrections had brought. These were corrected too; the automatic checks were run again after that, but the reviewer has not read the specs a third time. The changes of 2027-01-01, which follow the style of the first mockups and the result of the trial, have passed the automatic checks only.

| Document | Strong | Adequate | Thin |
| --- | --- | --- | --- |
| Brief and PRD | Decisions, honest scope | Use by the next steps | Proof: no person has been interviewed, and no measure has a baseline |
| Architecture | Few rules, clear limits | Enforceable rules | Reality: only `bsqlite` was tried, on Linux; the other facts about Blood were read, not run |
| UX | Colors, words, states | Journeys | The first mockups exist, but no user has tried them, and several screens are missing |

## What the review changed most

- **Writing no longer holds the file.** The first version opened a writer for the whole of write mode, which would have shut out other programs. It now opens only to apply confirmed changes (AD-4).
- **Shortened values carry a digest,** or are compared by size and beginning, so that the app never overwrites or copies a value that it only knows in part (AD-3).
- **A query that writes is recognized by the engine's refusal,** not by guessing from its text (AD-5).
- **The limits of the SQLite engine are stated.** It does not support `WITH RECURSIVE` or some joins, and the app must say that the limit is its own.
- **The trial about stopping a query moved** from E03 to the very beginning, because the session depends on it.

## Before the first story

1. The repository owner reads the 12 [assumptions](prd.md#assumptions) and changes the wrong ones.
2. They answer OQ-6 if the first window is built on Linux: it needs `wgpu-native` and several development packages.
3. Done on 2027-01-01: the [trial about stopping a query](tickets/epic-open-sqlite/trial-stop.md) changed AD-2, and the repository owner accepted the change.

The other questions can wait until the epic named beside each of them in the [PRD](prd.md#deferred-decisions-and-risks).

## What these specs cannot tell

- Whether people want this app. The first evidence comes from the observed sessions of OKR-4.
- Whether the bands of the OKRs are reachable. The first benchmark of E01 says so.
- Whether Blood can carry the app. E01 meets its two largest unknowns first: the window library and the SQLite engine.
