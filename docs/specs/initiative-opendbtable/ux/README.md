---
title: "OpenDBTable UX system"
template: ux-system
status: draft
created: "2026-12-31"
updated: "2027-01-01"
sources: [docs/specs/initiative-opendbtable/prd.md, docs/specs/initiative-opendbtable/brief.md]
companions: [docs/specs/initiative-opendbtable/ux/DESIGN.md, docs/specs/initiative-opendbtable/ux/EXPERIENCE.md]
---

# OpenDBTable UX system

The shared rules of the interface. [DESIGN.md](DESIGN.md) says how it looks; [EXPERIENCE.md](EXPERIENCE.md) says how it behaves. When a drawing disagrees with them, these two documents win.

- **Form:** a native desktop window for a mouse and a keyboard, from 900 × 600 points upward.
- **Base:** the controls of Blood's `ui.kit`, with the colors of DESIGN.md. The project builds the data grid, the list of entries, and the SQL editor around them.
- **Look:** a deep green sidebar beside a white page, after the first mockups. Colors and tiles come from the artwork of the [README](../../../../README.md), so that the project has one face.
- **One strong signal:** amber means write mode. Only the artwork uses it otherwise.
- **Themes:** light and dark, following the system. The mockups show only the light one.

## Where to find what

| Need | Section |
| --- | --- |
| The parts of the window and how to move between them | [Information architecture](EXPERIENCE.md#information-architecture) |
| Loading, empty, error, stopped, lost | [State patterns](EXPERIENCE.md#state-patterns) |
| Words and messages | [Tone of voice](EXPERIENCE.md#tone-of-voice) |
| Keyboard, contrast, screen readers | [Accessibility floor](EXPERIENCE.md#accessibility-floor) |
| Colors, type, spacing | [DESIGN.md](DESIGN.md) |

## What comes from the mockups

The first mockups are nine screens in French, with sample data. They are not kept in the repository. The repository owner asked on 2027-01-01 that these specs follow their style.

| Subject | Taken from the mockups | Kept from these specs |
| --- | --- | --- |
| Look | Green sidebar, white page, Inter, engine tiles, rounded panels | Dark theme, contrast limits |
| Structure | Four destinations, tabs, list of entries, inspector for a row | Panels that the person can hide |
| Amber | Logo and tiles | Never for Preproduction, a status, or a selection |
| Rows | Headings with types, selected row | Loading while scrolling, and no total that nobody has counted |
| Connections | Favorites, environments, details, steps of a test | Only the engines that the app supports |
| Writing | Destination, values before and after | Several changes reviewed and applied together |

**Shown in the mockups, not planned here:** quick access from the keyboard, charts, copying the definition of a table, choosing columns, the time of the last access, and the view of MongoDB documents. Exporting belongs to E10. Each needs a requirement in an epic before anyone builds it.

**Missing from the mockups:** opening a SQLite file, the welcome screen, the dark theme, the states of failure other than a refused connection, and the Redis screens.

## Open questions

- No person has seen or tried this design. The observed sessions of OKR-4 are its first test.
- The mockups show a logo made from the README's artwork. The icon of the app is not designed; E07 needs it.
- On Linux, the window library of Blood 0.0.28 has no screen reader support; E11 has to face it.
