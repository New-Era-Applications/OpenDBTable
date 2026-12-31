---
title: "OpenDBTable UX system"
template: ux-system
status: draft
created: "2026-12-31"
updated: "2026-12-31"
sources: [docs/specs/initiative-opendbtable/prd.md, docs/specs/initiative-opendbtable/brief.md]
companions: [docs/specs/initiative-opendbtable/ux/DESIGN.md, docs/specs/initiative-opendbtable/ux/EXPERIENCE.md]
---

# OpenDBTable UX system

The shared rules of the interface. [DESIGN.md](DESIGN.md) says how it looks; [EXPERIENCE.md](EXPERIENCE.md) says how it behaves. When a drawing disagrees with them, these two documents win.

- **Form:** a native desktop window for a mouse and a keyboard, from 900 × 600 points upward.
- **Base:** the controls of Blood's `ui.kit`, with the colors below. The data grid is the one large component the project has to build.
- **Look:** calm and dense. The palette comes from the artwork of the [README](../../../../README.md), so that the project has one face.
- **One strong signal:** amber means write mode, and nothing else.
- **Themes:** light and dark, following the system.

## Where to find what

| Need | Section |
| --- | --- |
| The parts of the window and how to move between them | [Information architecture](EXPERIENCE.md#information-architecture) |
| Loading, empty, error, stopped, lost | [State patterns](EXPERIENCE.md#state-patterns) |
| Words and messages | [Tone of voice](EXPERIENCE.md#tone-of-voice) |
| Keyboard, contrast, screen readers | [Accessibility floor](EXPERIENCE.md#accessibility-floor) |
| Colors, type, spacing | [DESIGN.md](DESIGN.md) |

## Open questions

- No person has seen or tried this design. The observed sessions of OKR-4 are its first test.
- The logo and the icon of the app are not designed; E07 needs them.
- On Linux, the window library of Blood 0.0.28 has no screen reader support; E11 has to face it.
