---
name: OpenDBTable
status: draft
updated: "2027-01-01"
raw:
  ink: "#16302B"
  white: "#FFFFFF"
  mist: "#F5F7F5"
  cream: "#F5EDDD"
  forest: "#14634E"
  mint: "#7FC4A4"
  mint-soft: "#DCF0E6"
  amber: "#F5B02E"
  amber-soft: "#FCE7B8"
  amber-dark: "#4A3A14"
  red: "#A83517"
  coral: "#FF9A7C"
  slate: "#5A6A65"
  sage: "#B5C4BC"
  stone: "#75847F"
  lichen: "#7A9A90"
  hairline: "#D9E0DC"
  hairline-dark: "#2C4A43"
  night: "#0F211D"
  deep: "#0A1714"
  pine-soft: "#2C564D"
  leaf: "#1F5A43"
  leaf-soft: "#E3F3EA"
  violet: "#5B4391"
  violet-soft: "#F1ECFA"
  blue: "#2B5288"
  blue-soft: "#E4EDF8"
  red-soft: "#FDE9E4"
  leaf-dark: "#1D4637"
  leaf-light: "#B9E6CF"
  violet-dark: "#3A2F57"
  violet-light: "#D9CBF5"
  blue-dark: "#223A57"
  blue-light: "#BFD6F5"
  red-dark: "#56281C"
  red-light: "#FFC2AF"
colors:
  canvas: { light: "{raw.mist}", dark: "{raw.night}" }
  surface: { light: "{raw.white}", dark: "{raw.ink}" }
  ink: { light: "{raw.ink}", dark: "{raw.cream}" }
  ink-muted: { light: "{raw.slate}", dark: "{raw.sage}" }
  line: { light: "{raw.hairline}", dark: "{raw.hairline-dark}" }
  border: { light: "{raw.stone}", dark: "{raw.lichen}" }
  accent: { light: "{raw.forest}", dark: "{raw.mint}" }
  on-accent: { light: "{raw.white}", dark: "{raw.night}" }
  danger: { light: "{raw.red}", dark: "{raw.coral}" }
  on-danger: { light: "{raw.white}", dark: "{raw.night}" }
  focus: { light: "{raw.forest}", dark: "{raw.mint}" }
  selection: { light: "{raw.mint-soft}", dark: "{raw.pine-soft}" }
  sidebar: { light: "{raw.ink}", dark: "{raw.deep}" }
  on-sidebar: { light: "{raw.cream}", dark: "{raw.cream}" }
  on-sidebar-muted: { light: "{raw.sage}", dark: "{raw.sage}" }
  sidebar-selection: { light: "{raw.pine-soft}", dark: "{raw.pine-soft}" }
  sidebar-mark: { light: "{raw.mint}", dark: "{raw.mint}" }
  write: { light: "{raw.amber}", dark: "{raw.amber}" }
  write-soft: { light: "{raw.amber-soft}", dark: "{raw.amber-dark}" }
  on-write: { light: "{raw.ink}", dark: "{raw.ink}" }
  tag-local: { light: "{raw.leaf-soft}", dark: "{raw.leaf-dark}" }
  on-tag-local: { light: "{raw.leaf}", dark: "{raw.leaf-light}" }
  tag-development: { light: "{raw.violet-soft}", dark: "{raw.violet-dark}" }
  on-tag-development: { light: "{raw.violet}", dark: "{raw.violet-light}" }
  tag-preproduction: { light: "{raw.blue-soft}", dark: "{raw.blue-dark}" }
  on-tag-preproduction: { light: "{raw.blue}", dark: "{raw.blue-light}" }
  tag-production: { light: "{raw.red-soft}", dark: "{raw.red-dark}" }
  on-tag-production: { light: "{raw.red}", dark: "{raw.red-light}" }
typography:
  ui: { family: "Inter", size: 14, line: 20 }
  small: { family: "Inter", size: 12, line: 16 }
  heading: { family: "Inter", size: 16, line: 22, weight: 600 }
  title: { family: "Inter", size: 24, line: 30, weight: 600 }
  data: { family: "DejaVu Sans Mono", size: 13, line: 20 }
spacing: { xs: 4, sm: 8, md: 12, lg: 16, xl: 24 }
rounded: { tag: 5, control: 7, panel: 14 }
components:
  button-primary: { fill: "{colors.accent}", text: "{colors.on-accent}", radius: "{rounded.control}", height: 36 }
  button-secondary: { fill: "{colors.surface}", text: "{colors.ink}", border: "{colors.border}", radius: "{rounded.control}", height: 36 }
  button-danger: { fill: "{colors.danger}", text: "{colors.on-danger}", radius: "{rounded.control}", height: 36 }
  text-field: { fill: "{colors.surface}", text: "{colors.ink}", border: "{colors.border}", radius: "{rounded.control}", height: 36 }
  segmented: { fill: "{colors.canvas}", text: "{colors.ink-muted}", chosen: "{colors.surface}", chosen-text: "{colors.ink}", border: "{colors.border}", radius: "{rounded.control}", height: 36 }
  focus-ring: { color: "{colors.focus}", width: 2, offset: 2 }
  focus-ring-sidebar: { color: "{colors.sidebar-mark}", width: 2, offset: 2 }
  sidebar: { fill: "{colors.sidebar}", text: "{colors.on-sidebar}", quiet: "{colors.on-sidebar-muted}", width: 240 }
  sidebar-row-selected: { fill: "{colors.sidebar-selection}", text: "{colors.on-sidebar}", mark: "{colors.sidebar-mark}", radius: "{rounded.control}", height: 32 }
  tab: { fill: "{colors.canvas}", text: "{colors.ink-muted}", height: 44 }
  tab-selected: { fill: "{colors.surface}", text: "{colors.ink}", mark: "{colors.accent}" }
  panel: { fill: "{colors.canvas}", text: "{colors.ink}", line: "{colors.line}", radius: "{rounded.panel}" }
  tag-local: { fill: "{colors.tag-local}", text: "{colors.on-tag-local}", radius: "{rounded.tag}" }
  tag-development: { fill: "{colors.tag-development}", text: "{colors.on-tag-development}", radius: "{rounded.tag}" }
  tag-preproduction: { fill: "{colors.tag-preproduction}", text: "{colors.on-tag-preproduction}", radius: "{rounded.tag}" }
  tag-production: { fill: "{colors.tag-production}", text: "{colors.on-tag-production}", radius: "{rounded.tag}" }
  grid-row: { fill: "{colors.surface}", text: "{colors.ink}", line: "{colors.line}", type: "{typography.data}", height: 32 }
  grid-row-selected: { fill: "{colors.selection}", text: "{colors.ink}", mark: "{colors.accent}" }
  grid-header: { fill: "{colors.canvas}", text: "{colors.ink}", quiet: "{colors.ink-muted}", type: "{typography.small}", height: 44 }
  cell-special: { text: "{colors.ink-muted}", type: "{typography.data}", style: italic }
  cell-pending: { fill: "{colors.write-soft}", text: "{colors.ink}", mark: "{colors.write}" }
  editor: { fill: "{colors.sidebar}", text: "{colors.on-sidebar}", quiet: "{colors.on-sidebar-muted}", type: "{typography.data}" }
  write-banner: { fill: "{colors.write}", text: "{colors.on-write}", type: "{typography.ui}", height: 36 }
  message-error: { fill: "{colors.surface}", text: "{colors.ink}", mark: "{colors.danger}" }
---

# DESIGN

## Overview

A deep green frame around a white page. The sidebar carries the identity of the project; the page belongs to the data. The style comes from the first mockups, which take their colors and their tiles from the README's artwork.

Tokens have three levels: `raw` colors, `colors` with a role, and `components` that use the roles. Components never use a raw color.

## Colors

Each role has a light and a dark value. Contrast is computed with the WCAG 2.2 formula: at least 4.5 for text, and at least 3 for borders and marks that carry meaning.

| Pair | Light | Dark | At least |
| --- | --- | --- | --- |
| `{colors.ink}` on `{colors.canvas}` | 13.0 | 14.3 | 4.5 |
| `{colors.ink}` on `{colors.surface}` | 14.0 | 12.0 | 4.5 |
| `{colors.ink-muted}` on `{colors.canvas}` | 5.2 | 9.2 | 4.5 |
| `{colors.ink-muted}` on `{colors.surface}` | 5.6 | 7.7 | 4.5 |
| `{colors.ink}` on `{colors.selection}` | 11.8 | 7.0 | 4.5 |
| `{colors.ink-muted}` on `{colors.selection}` | 4.7 | 4.5 | 4.5 |
| `{colors.ink}` on `{colors.write-soft}` | 11.5 | 9.4 | 4.5 |
| `{colors.on-accent}` on `{colors.accent}` | 7.1 | 8.2 | 4.5 |
| `{colors.on-danger}` on `{colors.danger}` | 6.5 | 8.0 | 4.5 |
| `{colors.on-write}` on `{colors.write}` | 7.4 | 7.4 | 4.5 |
| `{colors.on-sidebar}` on `{colors.sidebar}` | 12.0 | 15.7 | 4.5 |
| `{colors.on-sidebar-muted}` on `{colors.sidebar}` | 7.7 | 10.1 | 4.5 |
| `{colors.on-sidebar}` on `{colors.sidebar-selection}` | 7.0 | 7.0 | 4.5 |
| `{colors.on-tag-local}` on `{colors.tag-local}` | 7.0 | 7.7 | 4.5 |
| `{colors.on-tag-development}` on `{colors.tag-development}` | 6.8 | 8.0 | 4.5 |
| `{colors.on-tag-preproduction}` on `{colors.tag-preproduction}` | 6.6 | 7.8 | 4.5 |
| `{colors.on-tag-production}` on `{colors.tag-production}` | 5.6 | 7.9 | 4.5 |
| `{colors.border}` on `{colors.surface}` | 3.9 | 4.5 | 3 |
| `{colors.border}` on `{colors.canvas}` | 3.6 | 5.4 | 3 |
| `{colors.focus}` on `{colors.surface}` | 7.1 | 6.9 | 3 |
| `{colors.focus}` on `{colors.canvas}` | 6.6 | 8.2 | 3 |
| `{colors.danger}` on `{colors.surface}` | 6.5 | 6.8 | 3 |
| `{colors.sidebar-mark}` on `{colors.sidebar-selection}` | 4.0 | 4.0 | 3 |

- **Amber is reserved.** `{colors.write}` appears only when a session can change data, or when a cell has a pending change. The logo and the engine tiles keep their amber: they are artwork and never show a state.
- **Red is rare.** `{colors.danger}` marks failures and the button that deletes. The Production label is the only other red.
- **The sidebar stays dark** in both themes, and so does the SQL editor.
- **`{colors.line}` only separates.** It is too light to carry meaning; a control that a person must find uses `{colors.border}`.
- **Color never speaks alone.** Each colored state also has a word or a shape.

## Typography

Two fonts come with the app, so that it looks the same on the three systems and downloads nothing. Both are free to distribute, and their notices appear in the About view.

- **Inter** for the interface.
- **DejaVu Sans Mono** for data and SQL. All its figures have the same width, so numbers line up.

IF a font cannot be loaded, THEN the app shall use the font of the system. Blood's window library accepts a font file; the first story of E01 checks it on a real window.

## Layout

Spacing follows `{spacing.xs}` to `{spacing.xl}`. The sidebar is 240 points wide. Above the content come a line of tabs (44 points) and the title line (64 points); below it, a status line (32 points).

Grid rows are 32 points high. A window of 1,440 × 900 points shows about 20 of them, and the smallest window about 11. The mockups use 44 points, which would show a quarter fewer.

## Elevation and depth

The page is flat, and thin lines separate its parts. Only menus and dialogs have a shadow, and a dialog darkens the window behind it. At most one dialog is open at a time.

## Shapes

Controls use `{rounded.control}`, side panels and dialogs `{rounded.panel}`, and labels `{rounded.tag}`. The grid has square corners.

Icons are thin outlines of one single set, always the same for the same action. The mockups use Lucide, whose license allows it. Each engine has a tile of the README's artwork, chosen by its family: tables, documents, keys, embedded files.

## Components

| Component | Tokens | Behavior |
| --- | --- | --- |
| Buttons | `{components.button-primary}`, `{components.button-secondary}`, `{components.button-danger}` | [Component patterns](EXPERIENCE.md#component-patterns) |
| Text field | `{components.text-field}`, `{components.focus-ring}` | [Component patterns](EXPERIENCE.md#component-patterns) |
| Data grid | `{components.grid-row}`, `{components.grid-row-selected}`, `{components.grid-header}`, `{components.cell-special}` | [Data grid](EXPERIENCE.md#data-grid) |
| Pending change | `{components.cell-pending}` | [Write mode](EXPERIENCE.md#write-mode) |
| Write-mode banner | `{components.write-banner}` | [Write mode](EXPERIENCE.md#write-mode) |
| Sidebar | `{components.sidebar}`, `{components.sidebar-row-selected}`, `{components.focus-ring-sidebar}` | [Information architecture](EXPERIENCE.md#information-architecture) |
| Tabs and switches | `{components.tab}`, `{components.tab-selected}`, `{components.segmented}` | [Information architecture](EXPERIENCE.md#information-architecture) |
| Environment label | `{components.tag-local}`, `{components.tag-development}`, `{components.tag-preproduction}`, `{components.tag-production}` | [Saved connections](EXPERIENCE.md#saved-connections) |
| Side panel | `{components.panel}` | [Data grid](EXPERIENCE.md#data-grid) |
| SQL editor | `{components.editor}` | [Query view](EXPERIENCE.md#query-view) |
| Error message | `{components.message-error}` | [State patterns](EXPERIENCE.md#state-patterns) |

## Do and don't

- **Do** let the data take the space. **Don't** put a card around the grid, and don't use gradients.
- **Do** keep the artwork in the sidebar, and only while no database is open. **Don't** show it beside data.
- **Do** write the state in words. **Don't** rely on an icon or a color alone.
- **Don't** use amber for a warning that has nothing to do with writing.
- **Don't** color the values of a column, as the mockups do for the status of an order: the app cannot know what a value means.
