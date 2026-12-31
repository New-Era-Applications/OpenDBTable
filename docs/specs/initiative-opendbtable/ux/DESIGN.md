---
name: OpenDBTable
status: draft
updated: "2026-12-31"
raw:
  ink: "#16302B"
  cream: "#F5EDDD"
  paper: "#FFFDF8"
  white: "#FFFFFF"
  green: "#28504A"
  mint: "#7FC4A4"
  amber: "#F5B02E"
  amber-soft: "#FCE7B8"
  amber-dark: "#4A3A14"
  red: "#A83517"
  coral: "#FF9A7C"
  moss: "#4C625C"
  sage: "#B5C4BC"
  stone: "#7E7663"
  lichen: "#6F8F86"
  night: "#0F211D"
  pine: "#1E3D37"
  mint-soft: "#D9EBE2"
  pine-soft: "#2C564D"
colors:
  canvas: { light: "{raw.cream}", dark: "{raw.night}" }
  surface: { light: "{raw.paper}", dark: "{raw.ink}" }
  ink: { light: "{raw.ink}", dark: "{raw.cream}" }
  ink-muted: { light: "{raw.moss}", dark: "{raw.sage}" }
  border: { light: "{raw.stone}", dark: "{raw.lichen}" }
  accent: { light: "{raw.green}", dark: "{raw.mint}" }
  on-accent: { light: "{raw.cream}", dark: "{raw.night}" }
  danger: { light: "{raw.red}", dark: "{raw.coral}" }
  on-danger: { light: "{raw.white}", dark: "{raw.night}" }
  focus: { light: "{raw.green}", dark: "{raw.mint}" }
  selection: { light: "{raw.mint-soft}", dark: "{raw.pine-soft}" }
  write: { light: "{raw.amber}", dark: "{raw.amber}" }
  write-soft: { light: "{raw.amber-soft}", dark: "{raw.amber-dark}" }
  on-write: { light: "{raw.ink}", dark: "{raw.ink}" }
typography:
  ui: { family: "system interface font", size: 13, line: 18 }
  small: { family: "system interface font", size: 11, line: 15 }
  title: { family: "system interface font", size: 17, line: 22, weight: 600 }
  data: { family: "system monospaced font", size: 12, line: 18, figures: tabular }
spacing: { xs: 4, sm: 8, md: 12, lg: 16, xl: 24 }
rounded: { control: 6, panel: 8 }
components:
  button-primary: { fill: "{colors.accent}", text: "{colors.on-accent}", radius: "{rounded.control}", height: 28 }
  button-secondary: { fill: "{colors.surface}", text: "{colors.ink}", border: "{colors.border}", radius: "{rounded.control}", height: 28 }
  button-danger: { fill: "{colors.danger}", text: "{colors.on-danger}", radius: "{rounded.control}", height: 28 }
  text-field: { fill: "{colors.surface}", text: "{colors.ink}", border: "{colors.border}", radius: "{rounded.control}", height: 28 }
  focus-ring: { color: "{colors.focus}", width: 2, offset: 2 }
  grid-row: { fill: "{colors.surface}", text: "{colors.ink}", type: "{typography.data}", height: 26 }
  grid-row-selected: { fill: "{colors.selection}", text: "{colors.ink}" }
  grid-header: { fill: "{colors.canvas}", text: "{colors.ink-muted}", type: "{typography.small}", height: 28 }
  cell-special: { text: "{colors.ink-muted}", type: "{typography.data}", style: italic }
  cell-pending: { fill: "{colors.write-soft}", text: "{colors.ink}", mark: "{colors.write}" }
  write-banner: { fill: "{colors.write}", text: "{colors.on-write}", type: "{typography.ui}", height: 32 }
  message-error: { fill: "{colors.surface}", text: "{colors.ink}", mark: "{colors.danger}" }
---

# DESIGN

## Overview

A quiet frame around the data. The person looks at rows all day, so the interface uses few colors, thin lines, and no decoration. The cream and deep green of the README's artwork give it warmth without taking attention.

Tokens have three levels: `raw` colors, `colors` with a role, and `components` that use the roles. Components never use a raw color.

## Colors

Each role has a light and a dark value. Contrast is computed with the WCAG 2.2 formula: at least 4.5 for text, and at least 3 for borders and marks that carry meaning.

| Pair | Light | Dark | At least |
| --- | --- | --- | --- |
| `{colors.ink}` on `{colors.canvas}` | 12.0 | 14.3 | 4.5 |
| `{colors.ink}` on `{colors.surface}` | 13.8 | 12.0 | 4.5 |
| `{colors.ink-muted}` on `{colors.canvas}` | 5.6 | 9.2 | 4.5 |
| `{colors.ink-muted}` on `{colors.surface}` | 6.4 | 7.7 | 4.5 |
| `{colors.ink}` on `{colors.selection}` | 11.3 | 7.0 | 4.5 |
| `{colors.ink-muted}` on `{colors.selection}` | 5.2 | 4.5 | 4.5 |
| `{colors.ink}` on `{colors.write-soft}` | 11.5 | 9.4 | 4.5 |
| `{colors.on-accent}` on `{colors.accent}` | 7.7 | 8.2 | 4.5 |
| `{colors.on-danger}` on `{colors.danger}` | 6.5 | 8.0 | 4.5 |
| `{colors.on-write}` on `{colors.write}` | 7.4 | 7.4 | 4.5 |
| `{colors.border}` on `{colors.surface}` | 4.4 | 3.9 | 3 |
| `{colors.border}` on `{colors.canvas}` | 3.8 | 4.7 | 3 |
| `{colors.focus}` on `{colors.surface}` | 8.8 | 6.9 | 3 |
| `{colors.focus}` on `{colors.canvas}` | 7.7 | 8.2 | 3 |
| `{colors.danger}` on `{colors.surface}` | 6.4 | 6.8 | 3 |

- **Amber is reserved.** `{colors.write}` appears only when a session can change data, or when a cell has a pending change.
- **Red is rare.** `{colors.danger}` marks failures and the button that deletes.
- **Color never speaks alone.** Each colored state also has a word or a shape.

## Typography

The fonts of the system, so that the app feels at home and downloads nothing. Data uses the monospaced font with figures of equal width, so that numbers line up.

## Layout

Spacing follows `{spacing.xs}` to `{spacing.xl}`. Grid rows are 26 points high: about 20 rows are visible in the smallest window.

## Elevation and depth

Panels are flat and separated by a thin line. Only menus and dialogs have a shadow. At most one dialog is open at a time.

## Shapes

Controls use `{rounded.control}` and panels use `{rounded.panel}`. The grid has square corners.

## Components

| Component | Tokens | Behavior |
| --- | --- | --- |
| Buttons | `{components.button-primary}`, `{components.button-secondary}`, `{components.button-danger}` | [Component patterns](EXPERIENCE.md#component-patterns) |
| Text field | `{components.text-field}`, `{components.focus-ring}` | [Component patterns](EXPERIENCE.md#component-patterns) |
| Data grid | `{components.grid-row}`, `{components.grid-row-selected}`, `{components.grid-header}`, `{components.cell-special}` | [Data grid](EXPERIENCE.md#data-grid) |
| Pending change | `{components.cell-pending}` | [Write mode](EXPERIENCE.md#write-mode) |
| Write-mode banner | `{components.write-banner}` | [Write mode](EXPERIENCE.md#write-mode) |
| Error message | `{components.message-error}` | [State patterns](EXPERIENCE.md#state-patterns) |

## Do and don't

- **Do** let the data take the space. **Don't** add cards, gradients, or illustrations to a working screen.
- **Do** write the state in words. **Don't** rely on an icon alone.
- **Don't** use amber for a warning that has nothing to do with writing.
