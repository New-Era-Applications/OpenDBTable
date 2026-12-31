---
title: "OpenDBTable experience"
status: draft
updated: "2027-01-01"
sources: [docs/specs/initiative-opendbtable/prd.md]
---

# EXPERIENCE

## Information architecture

One window, three zones. The sidebar says where the person is; the center holds the work, in tabs; the inspector on the right opens only when needed.

```text
┌────────────────┬─────────────────────────────────────────────────────────┐
│ ▦ OpenDBTable  │ products ×   sales.sql    +                             │
│                ├─────────────────────────────────────────────────────────┤
│   Connections  │ shop.db › main                                          │
│ ▌ Explorer     │ products  [Data|Structure]   Local  Read-only ▾  [New…] │
│   SQL editor   ├──────────────────────────────────────────┬──────────────┤
│   History      │ [Filter ▾] [Sort ▾]    country = FR  [×] │ INSPECTOR  × │
│ ────────────── ├────┬──────────┬────────┬─────────────────┤ Row 2        │
│ ▣ shop.db    ⌄ │ id │ name     │  price │ note            │ id   integer │
│ SQLite         │int │ text     │   real │ text            │ 2            │
│ [Filter names] ├────┼──────────┼────────┼─────────────────┤ name    text │
│ ▾ Tables     3 │  1 │ Lamp     │   24.9 │ NULL            │ Chair        │
│   customers    │▌ 2 │ Chair    │   80.0 │ empty           │ note    text │
│   orders       │  3 │ Table    │  150.0 │ Oak, wit…       │ empty        │
│ ▌ products     ├────┴──────────┴────────┴─────────────────┴──────────────┤
│ ▾ Views      1 │ ● Open · SQLite · shop.db    400 rows, more below 0.04 s│
└────────────────┴─────────────────────────────────────────────────────────┘
```

| Surface | Reached from | Epic |
| --- | --- | --- |
| Welcome | Start without a session | E01, E07 |
| Connections | Sidebar, first destination | E02 |
| Content list | Sidebar, under the open connection | E01, E05 |
| Data | Selecting an entry, or Explorer | E01, E04, E05 |
| Structure | Switch in the title line, beside Data | E01 |
| SQL editor | Sidebar, or New query; only if the engine runs queries | E03 |
| History | Sidebar; only if the engine runs queries | E03 |
| Inspector | Selecting a row or opening a cell | E04 |
| Review of changes | The write-mode banner | E06 |
| Connection form | New connection, or Edit | E02, E05 |

- The title line shall always show the connection, the name of the entry, and the mode of the session, and the environment when the person has given one.
- A destination or a switch shall be absent, not grayed out, when the engine does not have the ability or its epic is not built yet.
- The sidebar shows the content of one connection at a time. A selector above the list changes it, and the other sessions stay open.
- Each table, view, key, or query opens in its own tab. Opening one that already has a tab goes back to it. Before E03, a new entry replaces the previous one.
- A hidden tab that shows a table, a view, or a key may drop its loaded rows and read them again when the person returns, so that many tabs stay under the memory limit (CM-1). The rows of a query are never read again without the person (AD-3): when memory runs short, its tab keeps the text and says that the query must be run again.
- The person can hide the sidebar and the inspector. The app shall never hide the sidebar by itself.
- The app shall open at most one dialog at a time.
- Below 1,100 points of width, the inspector shall cover the grid instead of narrowing it.

## File session

1. The person chooses Open, or presses the Open shortcut, and picks a file in the dialog of the system.
2. The window shows the file name and "Opening" within 100 ms.
3. The content list appears, sorted by name. Views carry the word "view".
4. The first table is selected, or the first view when there is no table, and its first rows appear without another action.

IF the file cannot be opened, THEN the window shall keep the previous screen and show the reason in an error message, not in a dialog.

For a Redis session the list holds keys. It loads in batches, shows how many keys are listed so far, and says when the list is complete.

## Data grid

The same grid shows a table, a query result, and the items of a key.

| Value | Display |
| --- | --- |
| NULL | The word `NULL` in the special style |
| Empty text | The word `empty` in the special style |
| Text | As it is, on one line; line breaks shown as `↵` |
| Number | Aligned to the right, with no rounding |
| Binary | `binary, 2.1 MB` in the special style |
| Long text | Its beginning, then `…`; the inspector shows the rest |
| Invalid text | Escaped, for example `\xFF` |

- The text `NULL` typed by a person shall appear in the normal style, so that it differs from a missing value.
- The grid shall load the next page before the person reaches the last loaded row, and shall never move the rows under the pointer.
- The heading of a column shows its name and, under it, its declared type.
- The inspector shows the selected row, one field under the other, with the name and the type of each column. Opening a cell shows its full value and its size there.
- The status line shall say how many rows are loaded and whether more exist. It shall not show a total that nobody has counted.
- Selecting a column heading shall sort: ascending, then descending, then the original order. An arrow in the heading and a word in the filter line show it.
- Copying shall use tabs between cells and new lines between rows, and shall take full values, never the shortened ones.

## Saved connections

The screen has the list on the left and the details of the selected connection on the right.

- Each line shows the tile of the engine, a name, the engine, the environment, and a star for favorites. When two names are the same, each also shows its location.
- The environment is a word chosen by the person: Local, Development, Preproduction, or Production. A connection has none at first. The app never guesses it, and it changes no rule: a Local session is read-only too.
- Favorites also appear in the sidebar while no database is open.
- A field above the list searches names, engines, and locations. A switch shows all connections, the favorites, or the open ones.
- The details show the location, the mode, and three actions: **Open**, **Edit**, and **Delete**.
- A click selects; a double click or Enter opens.
- A person changes the order by dragging, or with a keyboard command, while the whole list is shown.
- Deleting asks once: "Delete the connection *shop.db*? The database itself is not deleted."
- An open session that is not saved shows Save in its line.

## Connection form

- **New connection** first shows one tile for each engine that the app supports, and nothing else. The README keeps the list of goals; the app does not show engines that it cannot open.
- The form shows only the fields of the chosen engine.
- **Test** and **Connect** use the same values and the same code. The panel on the right shows the steps of a test: check the fields, reach the server, sign in, open the database. It names the step that failed, and stays until a field changes.
- When the server cannot be reached and the port is not the usual one of the engine, the panel offers it: **Use port 6379**.
- A failed test does not prevent saving: the server may only be stopped.
- The password field hides its text and has a control that shows it while it is being typed. After a test or a connection, it only says that a password is entered.
- Next to the password, a choice of two: **Remember on this computer** or **Ask each time**. The second is chosen at first.
- IF the system cannot store passwords, THEN the form shall show only "Ask each time", with the reason.
- IF the address is neither `localhost` nor a numeric loopback address, THEN the form shall say, before any test, that remote servers are not available yet.

## Query view

- The editor is above, dark in both themes, with line numbers. The result is below, with a line between them that the person can move.
- Run is a button in the title line and a shortcut. While a query runs, the button becomes **Stop** and shows the elapsed time.
- One query runs at a time in a session. The other tabs stay usable.
- After Stop, the result area says "Stopped after 12 s". The text stays in the editor.
- An error appears under the editor. When the engine gives a position, the editor marks it and the message names the line.
- **History** is a screen of its own. The list is grouped by day and shows the first line of each query, its connection, its time, and its duration. The panel on the right shows the full text and the outcome.
- **Reopen in the editor** opens the text in a new tab and never runs it. **Copy** copies it.
- The history says: "Kept on this computer only. Query text can contain private data."

## Write mode

1. The mode in the title line opens a menu. **Turn on writing** asks once: "You can prepare changes to *shop.db* until you close it. Nothing is written before you confirm."
2. The amber banner appears under the title line and stays: "Write mode. 3 changes pending", with **Review** and **Discard**.
3. A changed cell has the pending style and keeps its original value one click away. A deleted row stays visible, crossed out and marked "deleted".
4. **Review** names the connection, its environment, and the table. For each row it shows the column, the value before, and the value after; then the exact statement. **Back to the data** closes it and keeps the changes. The button names the act: "Apply 3 changes to shop.db".
5. On success, the banner says "3 changes applied" and the marks disappear.
6. On failure, the review opens again on the change that failed: "Nothing was changed. The price of product 12 must be positive."
7. IF the outcome is unknown, THEN the app shall say: "We cannot tell whether the changes were saved. Reopen the file to check." It shall not offer to apply them again before that.

## First launch

- The welcome screen holds two actions: **Open a database file** and **Try with sample data**.
- It has no tour, no account, and no question.
- The sample opens like any other file, in read-only mode, with one ready query that the person can run.

## Component patterns

- **Buttons** name their act with a verb. A dialog has at most one primary button.
- **A button that deletes** is never chosen by the Enter key.
- **Unavailable actions** stay visible only if the person can make them available, with the reason beside them.
- **Menus** repeat every action of the window that has a shortcut, and show the shortcut.
- **Messages** stay until the person closes them or acts. Only a confirmation such as "Copied" disappears alone.

## State patterns

| State | What the person sees | What they can do |
| --- | --- | --- |
| First use | Welcome screen | Open a file, try the sample |
| Loading, under 300 ms | Nothing new | — |
| Loading, longer | "Loading" and the elapsed time, in the place of the content | Stop, change view |
| Empty database | "This database has no tables yet." | Close, open another |
| Empty table | The column headings and "No rows." | Change view |
| No match | "No rows match these filters." | Remove a filter |
| In use | "Another program is using *shop.db*." | Try again |
| Cannot open | The reason in one sentence, then "Details" | Open another, copy the details |
| Stopped | "Stopped after 12 s." | Run again, edit |
| Not supported yet | "OpenDBTable does not support this part of SQLite yet." The feature is named when it is known | Edit, copy the details |
| Too large for the engine | "This query is correct, but it needs more than OpenDBTable can hold." | Add a condition or a limit, copy the details |
| Query failed | "The query ended without an answer. Your data has not changed." | Run again, edit |
| No longer current | The loaded rows, dimmed, under "The file changed or moved." | Reopen |
| Connection lost | The loaded rows, dimmed, under "The connection was lost." | Reopen |
| Secret refused | "The system did not allow access to the saved password." | Type it for this session |
| Remote refused | "This server is on another computer. Encrypted connections are not available yet." | Edit the address |
| Outcome unknown | "We cannot tell whether the changes were saved." | Reopen to check |

- Each failure shall say what failed, whether data changed, and what to do next (INV-7).
- "Details" shall show the engine's own words as plain text, without any secret (INV-4, INV-8).

## Accessibility floor

- Every action shall be possible with the keyboard alone, and the focus shall always be visible.
- Text shall have a contrast of at least 4.5, and marks that carry meaning at least 3.
- Color shall never be the only sign of a state.
- The grid shall tell a screen reader the column, the row, the value, and the state of the current cell, on each system where the window library supports it.
- The app shall follow the system's choice to reduce motion.
- The interface shall stay usable when the text is 200 % of its normal size.
- Arrow keys shall move inside the grid, and Tab shall leave it.

## Tone of voice

Plain, exact, and calm. The app speaks to an adult who is busy.

| Instead of | Write |
| --- | --- |
| "Oops! Something went wrong." | "The file could not be opened: it is not a SQLite database." |
| "Error 26: SQLITE_NOTADB" | The sentence above, with the code under "Details" |
| "Are you sure?" | "Delete the connection *cache*? The database itself is not deleted." |
| "OK" | "Apply 3 changes" |
| "Invalid input" | "The port must be a number from 1 to 65535." |

- Say "table", "view", or "key" when that is what it is, and "entry" only when it can be any of them.
- Never blame the person, and never use an exclamation mark.

## Key flows

### Nora looks into a file (UJ-1)

1. Nora chooses Open and picks `shop.db`. The title line says "Read-only".
2. She selects `products` in the sidebar and reads the first rows at once.
3. She filters `country` equals `FR`. The filter line shows it.
4. **The moment that counts:** she opens a long note, reads it whole, and closes the file with nothing changed.
5. *If it fails:* the file is in use. She closes the other program and chooses Try again.

### Malik answers a question (UJ-2)

1. Malik opens a saved connection and goes to the SQL editor.
2. He runs a query with two joins. After ten seconds he presses Stop.
3. **The moment that counts:** the window answers at once, and his text is still there.
4. He adds a condition and runs it again. A week later, he finds it in the history.
5. *If it fails:* the engine refuses a join that is too large. The app says that the limit is its own and suggests a narrower query; his text is safe.

### Aïcha checks a cache (UJ-3)

1. Aïcha adds a Redis connection and tests it. The server version appears.
2. She chooses to remember the password, and connects.
3. She searches `session:*` and opens a key.
4. **The moment that counts:** she sees the time to live: 0 minutes left. The user was signed out by design.
5. *If it fails:* the key expired between the list and the click. The app says so.

### Tom corrects a price (UJ-4)

1. Tom turns on writing. The amber banner appears.
2. He changes three prices. The banner counts them.
3. He reviews and confirms. One price is negative, so nothing is applied, and the review names it.
4. **The moment that counts:** he corrects it, confirms, and reads "3 changes applied".
5. *If it fails:* another program changed the same row. The app shows both values and lets him choose.

### Inès tries the app for the first time (UJ-5)

1. Inès installs the app and opens it. The system shows no warning.
2. She chooses Try with sample data.
3. She reads a table, then opens the SQL editor, where a ready query waits.
4. **The moment that counts:** she changes one word of it, runs it, and gets her own answer in less than five minutes.
5. *If it fails:* her query has a typing error. The message names the line, and her text stays.
