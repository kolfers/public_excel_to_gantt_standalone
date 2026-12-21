# Gantt Chart Builder

**Live App:** [https://kolfers.github.io/public_excel_to_gantt_standalone/](https://kolfers.github.io/public_excel_to_gantt_standalone/)
**GitHub Repository:** [https://github.com/kolfers/public_excel_to_gantt_standalone](https://github.com/kolfers/public_excel_to_gantt_standalone)

Turn your Excel plan into an interactive Gantt chart. One self-contained HTML file: no server, no installation, no network requests. Everything runs in your browser and your file is never uploaded.

Desktop browsers only (Chrome or Edge recommended; see [Saving](#saving)).

## Quick start

1. Open `index.html` (or the live app) in a modern desktop browser.
2. Click **Open Excel file**, or drop an `.xlsx` / `.xlsm` file onto the drop box. Your two most recent files are listed under **Recent** (Chrome / Edge). Use **Try styles** above the drop box to pick dark or light mode and a colour palette.
3. The chart renders immediately. Files that aren't Excel workbooks, or can't be read, are refused with a message saying what to do.

No plan yet? Click **Try example chart**, **Start an empty chart** (the app asks you for your first task, and the first Save asks where to keep the file in Chrome or Edge, or for a name in other browsers), or **Download template** (a workbook with the column names, a note on each, and two example rows to replace). **Download the app (one HTML file, works offline)** saves this page as a single file you can keep.

The example chart opens with a short guided tour of the main features. **Stop tour** ends it, **Don't show again** switches it off (turn it back on in Settings), and the tour button (the signpost at the right end of the nav row) replays the tour for the view you are in. In the views other than the Timeline it gives a short tour of just that view; **Full tour** on its cards shows everything. It also points out undo (Ctrl+Z), the shortcut sheet (?) and where Compare snapshots come from.

## Your Excel file

The workbook can have three sheets:

| Sheet (accepted names) | Purpose |
|---|---|
| `Current Planning` (or `Sheet1`, `Sheet 1`, otherwise the first sheet) | One row per task |
| `Log` (or `Sheet2`, `Sheet 2`) | Snapshot history, written by the app |
| `Gantt Settings` (hidden) | Plan settings shared by everyone who opens the file, written by the app (see [Saving](#saving)). Do not edit it by hand. |

A workbook the app creates (template, example, Save as new file) is set up for Excel: bold frozen header with filter buttons, fitted column widths, Status and Priority dropdowns and a 0–100 Progress rule. Your own workbooks are never restyled.

Only **Title** is required. Header names are matched case-insensitively. Columns you add yourself are kept and written back untouched. Formulas in task columns (for example `End Date` = `Start Date` + 10) are kept as long as you do not change that value in the app; if you do, the cell gets the new value instead of the formula and the save message tells you which one (new tasks always get plain values).

| Column | Description |
|---|---|
| `ID` | Filled in automatically (`T-001`, `T-002`, ...). Leave blank for new rows and do not change existing IDs. Duplicate IDs are renamed on load. |
| `Phase` | Top-level group. Default `Phase 1`. |
| `Category` | Group within a phase. Default `Category 1`. |
| `Title` | **Required.** Add `(milestone)` to mark a milestone; it shows as a diamond on its date. |
| `Status` | `Done`, `On Track`, `Behind`, `Waiting`, `On Hold`. Empty (or `none` / `Not started`) means Not started. |
| `Start Date`, `End Date` | Optional: a task with no dates starts today and ends 6 days later; with one date, the other is set 6 days away. `DD-Mon-YYYY` (for example `12-Mar-2026`), `YYYY-MM-DD` or a real Excel date (workbooks the app creates use real Excel dates, so Excel sorts and filters them as dates). Text like `12/03/2026` is read day first (12 March); the Import report lists such dates so you can check them. |
| `Progress` | 0-100. |
| `Priority` | `High`, `Medium` or `Low` (any case: `high` is read as High). |
| `Dependency` | IDs of the tasks this one depends on, separated by commas, semicolons or line breaks (spaces too when every part is a task ID or title). A task title also works and is converted to the ID. The cell is written back with commas only when that task's dependencies change. |
| `Owner` | Person responsible. Can be filtered and used for grouping. Added to the file the first time a task gets an owner. |
| `Tags` | Comma-separated labels. |
| `Description` | Free text. |
| `Subtasks` | Optional checklist: one line per subtask, `- [ ] text` (open) or `- [x] text` (done). |
| `Focus`, `Focus Order` | Optional, written by the app: the Focus bucket of a task (empty = Unassigned; Later, Next, Today or your own) and its position in the bucket (1 = top). Added to the file the first time a task gets a Focus. Not recorded in the change history. |
| `Comments` | Managed by the app, as `[DD-Mon-YYYY HH:MM:Name] text` entries. |

Rows without a title are skipped (and kept in the file). Missing or unreadable dates get the defaults above, and dates written with slashes are listed so you can check them; an **Import report** summarises what was skipped or filled in, with per-row details on request.

## Using the chart

- **Views:** seven tabs, switched with `l` / `Shift+L`.
  - *Timeline*: tasks as bars on a calendar, each as long as its dates at every zoom (a long bar keeps its title in view while you scroll); milestones are diamonds on their date (green ✓ when done, red when overdue); a red ! on a bar marks a late task (the legend shows it as Late).
  - *Chains*: tasks laid out left to right by what they depend on.
  - *Focus*: your short list of what to work on next: your Focus buckets (Later, Next, Today and your own) as columns, in your order. Drag a card to another bucket, or up and down inside one (or use Alt+←/→ and Alt+↑/↓); ⚠ marks a task placed before an unfinished task it depends on, or one that depends on an unfinished task that isn't in Focus, ✓ marks it done, the eye on a card (or `w`; Buckets layout) shows it in another view. Each bucket shows how many of its tasks are open, how many you finished today (“✓ 3 done today”, starting again at midnight) and an optional limit (Today 6 by default, set per bucket in Buckets ▾) that turns amber when you hold more; the ⋯ menu on a bucket has **Fix order**, which puts its tasks after the unfinished tasks they depend on. Buckets ▾ shows, hides, reorders, adds and renames buckets and sets their limits (the same buckets as the Board's Focus panels). Tasks without a bucket are not a column: the Display panel's Focus view section (Unassigned tasks → Column) shows them first. **Layout: Buckets | List** (also in the Display panel) switches to one ordered list, Today first (drag rows, or Alt+↑/↓, also into another section). **Colour items by** (Display panel → Focus view, a dropdown: Phase, Category, Status, Priority or None) sets the card colour, and **Colour Plan tray rows** shows it as a stripe on the tray rows. The **Plan tray** on the left suggests overdue, due-soon, in-progress and ready tasks and lists the tasks that aren't in Focus yet, with search; its Filter and Sort buttons (the same as the top row's Filter and Order) narrow and order the list without changing the other views: drag a task onto a bucket, use its ☆, or hover it (its details show, like on a bucket card) and press `1`, `2` or `3` (Today, Next, Later); `0` takes it out, or drag the card back onto the tray. Showing a task without a bucket in the Focus view (the eye, or View in the task window) opens the tray at that task and highlights it, so you can press `1`, `2` or `3`. The **Now card** on top shows the first unfinished task in Today with its checklist, **Done** / **Skip** / **Edit** and the next two tasks, plus an optional focus timer (work / break, kept in this browser only); `g` jumps to Now and `t` starts or pauses the timer; the **Focus** button under the timer (or `Shift+F`) puts the Now card alone in the middle of the screen over a blurred backdrop (`Esc`, Exit focus or `Shift+F` leaves; choose the backdrop, animation, a large timer and whether starting the timer enters it in the Display panel → Focus view → Focus mode); **+ Add subtask** on the card (or `a`) adds subtasks (Enter for the next, pasted lines become one each), × deletes one, a double-click edits it and dragging its ⋮⋮ handle (or Alt+↑/↓) reorders them (timer lengths and sound: Settings → Focus view; the timer and the Now card can be switched off in the Display panel). **Plan my day** (top row) walks you through the day in a few skippable steps (review Today, pick suggestions, order Today) and applies it all as one undo step; Settings → Focus view chooses whether it appears by itself on the first open of the day. Its ▾ menu has **Wrap up**, which moves the unfinished Today tasks (they stay, or move to the top of Next, per Settings). In the Focus view, a ▸ on a card unfolds its subtasks so you can tick them in place; **+ Add task** at the bottom of a bucket adds a task from a title (Enter again for the next one, Esc to close); a bucket's ⋯ menu or `Ctrl+Shift+C` copies the bucket (or your selection) as a Markdown checklist or numbered list; the Display panel's Focus view section has the card lines and Compact density, and Settings → Focus view where quick-added tasks go; `j` / `k` move the current task and `Space` marks it done or reopens it.
  - *Roadmap*: one row per phase or category, for the big picture; `t` jumps to today.
  - *Board*: a kanban board by status, priority or your Focus buckets; drag a card to change it; hide and reorder the columns with Panels ▾ or by dragging a column title, restore the default layout with **Reset view**, and create your own statuses with + New status (or Custom… in a task's Status list); the coloured edge of each card shows its phase, category, status or priority (Display panel, Colour items by); click ✓ on a card to mark it done (click again to reopen); the eye on a card (or `w`) shows it in another view. With **Panels → Focus** the columns are Unassigned, Later, Next and Today (add your own with + New bucket in Panels ▾, rename with ✎): drag a card into a bucket (its unfinished parent tasks come along above it) and up or down inside it, or use Alt+←/→ and Alt+↑/↓, to plan your order (the Focus order sort); a ⚠ marks a task ordered before an unfinished task it depends on (or one that isn't in Focus).
  - *Matrix*: urgency by importance, in four quadrants; the coloured edge of each card shows its phase, category, status or priority (Display panel, Colour items by); drag a card to change its priority or due date; click ✓ on a card to mark it done (click again to reopen); the eye on a card (or `w`) shows it in another view; Done tasks are shown (hide them with the Active or Status filter); dropping a Done task on Do or Delegate explains why it can't go there and offers to hide Done tasks; **Reset view** restores the default rules.
  - *Table*: one row per task with sortable, reorderable columns.
- **Reorganise in the left panel:** drag a task onto another category to move it there, a category onto another phase, or a phase above or below another to reorder the phases (one undo step each). If the task has linked tasks (parents or children), you are asked whether to move them too; choose a default in Settings → Chains.
- **Rename, merge, move or delete a phase or category:** Hover a phase or category row and click ✎ (or press r) to rename it, move a category to another phase, or delete it with its tasks. Renaming to a name that already exists (capitals don't matter) offers to merge the two (for a category that exists only under another phase: move into it, rename only, or keep both). + adds a task to that phase or category. Every change can be undone with Ctrl+Z.
- **Collapsed phases and categories:** in the Timeline and Chains charts a collapsed category shows **show category: Category**, and with Phase rows (Display panel) off a collapsed phase shows **show phase: Phase**; click it to expand.
- **Counts and filters in the left panel:** phase and category rows count their active, overdue and done tasks; turning on a filter opens the closed groups that contain matches.
- **Order:** in Timeline and Chains the **Order** button (next to the New Task button) sets how tasks are ordered within each category. Tick the criteria to use (priority, days late, dates, urgency, progress, status and more), flip each between ascending and descending and drag them into priority order; keep tasks with a shared parent or child (direct, or the start or end of their chain) together; use one order for both views or one each. It is saved in this browser, not in the Excel file, and Reset to default restores today's order (priority, days late, start date).
- **Zoom:** Week / Month / Quarter / Year, `+` / `-` or Ctrl + scroll for finer steps (in Chains they make the bars wider or narrower: the Display panel's **Uniform bar size** row follows, and the size is a browser setting, not stored in the workbook), **Fit project**, **Today** (`t`). `v` cycles the levels.
- **Reset view:** appears in the nav row of every view once you change the view's layout or turn on a filter; one click restores the view's defaults and clears all filters (your data and browser settings stay).
- **Edit:** double-click a bar or row (or press `e`) to open the task modal. Drag a bar to move it, drag its edges to resize (snaps to days). `d` adds a task that depends on the hovered one, `n` duplicates, `Shift+N` adds a new task (it opens Quick add: title, dates, phase, category and a Focus bucket (Today when you're in the Focus view); More options… opens the full window; Settings → Tasks → New task opens switches), `s` adds a parent task. Tags are pills: type to add one (new tags too), click a pill to remove it. Subtasks: in the task window, Description has a Subtasks checklist under it (add with +, tick, edit in place, drag to reorder; Enter adds one below, Backspace on an empty one deletes it, Alt+↑/↓ moves it; the Convert button turns the subtasks into separate parents (the suggestion) or children of the task, or a chain of linked tasks before or after it; each subtask also has its own Convert button; when the task is in a Focus bucket, the new tasks join it, next to it). Board and Matrix cards, the Table and the hover cards show how many subtasks are done. Ticking subtasks moves the task's progress up to 90 % (all done); mark the task Done yourself when it's finished; turn the checklist off in Settings → Subtasks. Display panel → Everywhere → Task window places Description, Subtasks and Comments in the middle or the right pane, sets how a pane they share splits its height (Auto, 1/3, 1/2 or 2/3 for the first part) and the window width (Normal, Wide or Full). The **Link** button under the Description inserts a web link (or, in Obsidian, a note link) at the cursor. The Name box of a new comment starts as Owner; change it in Settings → Tasks (empty it to type a name each time). Web links (`https://…`, or `[text](https://…)`) in task titles, descriptions and comments are clickable and open in a new browser tab. Closing the task window with unsaved edits offers Save, Discard or Cancel and can list what changed. Quick add asks before Escape or Cancel throws away what you typed. Add another shows what it added, with Undo. Save keeps the task window open; Save & Close turns green while there are unsaved changes. Converting subtasks with unsaved edits asks to Save, Discard or Cancel first. Mark a task done with the ✓ in its hover menu or the Done switch in the task window. Dates are always day-month-year: type 5/11/2026 or 5 Nov 2026, or use the calendar button.
- **Link tasks:** hover a bar and drag the ◁ at the start of its hover menu onto the task it should wait for (its parent), or the ▷ at the end onto a task that should wait for it. Click a dependency line to remove it.
- **Focus:** pick a short, ordered list of tasks to work on without changing anything else about them. Hover a bar and use the ☆ in its menu (or press `o`; `Shift+O` goes back) to put the task in **Today**, **Next** or **Later**; **Unassigned** removes it. A task you mark done leaves its bucket (undo, or reopening it the same day, puts it back); done tasks still in a bucket in an older plan are cleared once when it opens (save to keep that). Bucket headers count open tasks only and show “✓ N done today” (it starts again at midnight; kept in your browser, not in the file). A task you add goes to the top of its bucket (Settings → Focus: bottom instead), and the unfinished tasks it depends on come along, placed above it so the earliest is on top (turn this off in Settings → Focus). The bulk bar has a Focus ▾ too, and so does the task window (a Focus button next to Done). A ☆ shows on the bars and cards of tasks that have a Focus, the Filter panel can filter by it, and the Table can show a Focus column (Columns ▾, hidden at first). The bucket list and the bucket limits are saved in the file (Gantt Settings).
- **Select several tasks:** Ctrl/Cmd+click, Shift+click for a range, Alt+click for a task and everything downstream. A bulk bar offers Status, Priority, Focus, Move to, Shift dates, Tags and Delete.
- **Undo / redo:** Ctrl+Z, Ctrl+Shift+Z or Ctrl+Y. Every bulk action is one step.
- **Filters and search:** All / Active / Overdue, a filter panel (`f`; Esc closes it) with Status, Priority, Focus, Owner, Tags and more (the Title field suggests matching task titles as you type), group by owner, and task search (`/`).
- **Check dependencies:** finds overlaps, cycles and missing references, and offers fixes with a preview.
- **Compare** (Timeline, Chains and Table): pick a snapshot in the **Compare Snapshot** drop-down (the last control in the nav row; choose **None** or × to stop) to see ghost bars and a Changes panel (added, delayed, completed, ...). Hovering a task shows what changed since the snapshot (old → new). The drop-down is greyed out until the file has a snapshot: every Save adds one. Snapshots can be named and one can be marked as the baseline.
- **Completed Tasks** (the ✓ button right of Compare Snapshot, in every view): a panel on the right lists every finished task (status Done or 100 %), newest first, grouped by day, week or month. The date comes from the saves in the file's Log; a task finished since the last save shows as "unsaved" under today, a task created as Done counts from the save that added it, and tasks that were already done when the file's Log started count from that first save. Hover a task for its details; click it to find it in the current view. The keyboard shortcuts keep working while it is open; Esc closes it.
- **Export:** **Settings → File → Export…** (or `x`) offers 16:9 **slides** (PNG, SVG or clipboard): the timeline (rolled up to phases, categories or tasks), the changes since a snapshot, the milestones and a one-page status; and a read-only **interactive HTML** copy you can share. Slides are made for presentations: pick any of the app's colour palettes, light or dark, add a subtitle, and get a sharp 3840 × 2160 PNG (or Standard 1920 × 1080).
- **Settings** (the gear): grouped into foldable sections (click a section's title to fold or unfold it; only File is open at first): File (save as, **New chart** opens the start screen in a new tab, export, reload, import report, auto-save) and Display (theme and palette buttons and a link to the Display panel), then Tasks (your name for comments), the Subtasks switch, Focus (where a task enters a bucket, bringing unfinished parents along), Chains (check dependencies, moving linked tasks) and Help (keyboard shortcuts and the guided tour). Every setting is tagged (this browser) or (saved in the file) to show where it is saved (explained at the top of the panel), and there are two reset buttons: Reset browser settings and Reset Excel settings. **Info** (`i`) is a built-in guide to the app. Both panels stay docked to the side so the chart remains usable.
- **Display panel** (the **Display** button left of the gear, or `Shift+D`): a panel on the right that narrows the chart instead of covering it, for how the app looks. **This view** holds the settings of the view you are in (phase rows, category rows, colour items by phase, category, status or priority, status indicators left or right of the title; in the Board, Matrix and Focus view also what each card shows (lines, status dot, colour border, ✓ button, progress bar, density), and in the Focus view its layout, Now card, timer and where Unassigned tasks show, the Board's panel width and counts and the Matrix's due tag and quadrant decorations; in the Roadmap and Table also bar, row and cell styles, including the Table's date format (display only); in the Timeline and Chains also the left panel's counters, late tags and owner / priority / progress chips, and each bar's colour, fill style, height, status dot, late styling and title, row stripes and separator lines, the dependency arrows (always, only for the hovered task, off, fainter) and which hover menu buttons show, and in the Timeline the header and grid (month and tick labels, week numbers, grid lines, the Today line) and weekend shading, in Chains the chain level numbers; **Use in all views** copies a value to every view) and **Everywhere** holds the rest (UI scale, motion, which view tabs show and how, which buttons and labels show, filter chips, the legend (with a colour key for the current Colour items by: the phases, categories or priorities on screen; switch it off with Legend: colour key), the Hotkeys strip, the theme buttons, where messages appear). The groups start folded: click a group's title, or use **Unfold all / Fold all** beside the search box (a search opens the groups that match). A dot marks a setting you changed. Pick a preset (Default, Minimal, Detailed, Presentation, Compact, or your own **My presets**), **Reset this view** / **Reset all views**, and **Copy** / **Paste** your display settings as text to move them to another browser or the Obsidian plugin. Display settings are stored only in your browser, never in the Excel file, and changing them does not mark the plan as unsaved. With the legend, Hotkeys strip and theme buttons all off, the bottom row disappears. The Hover card group chooses what the hover card shows in each view (summary, priority, owner, subtasks, tags, description, comments, Focus line and a Last changed line); the left panel's card has its own choices.
- **Appearance:** several colour palettes (Catppuccin, Dracula, Monokai and more), light and dark mode (`m`, `p`), and a narrow left panel for small windows (the Narrow / Wide button in its header). The Hotkeys strip at the bottom (switch it off in the Display panel) shows the keys for what is under the mouse. Press `?` for the full list of shortcuts.

## Saving

- **Save** (Ctrl+S) writes your changes into the original workbook, keeping its formatting, Excel Tables and formulas you did not change (a formula whose value you changed in the app becomes a value, and the message says so), and appends a snapshot to the `Log` sheet. In Chrome and Edge a file opened with **Open Excel file** or **Recent** is saved in place; a dropped file or another browser downloads a copy instead. If you chose Don't allow, or dropped the file, click the plan name and **Save into a file…** to pick the file once; later saves then go into it. Saving with no changes says **Nothing to save** and leaves the file alone. The message after saving shows the exact name of the downloaded file. Without file access the status under the plan name says **Downloaded** and the time, so you know the opened file was not changed. The red **!** on Save stays until your changes are really in the file, also while saving and after a failed save, and the browser tab's title starts with •.
- Task cells you didn't change in the app are left exactly as they are: empty Status, Priority and Progress cells stay empty.
- A new empty chart: in Chrome and Edge the first Save opens the Save dialog and later saves go into that file. In other browsers it asks for a plan name the first time you save and downloads the file (characters a file name can't hold are removed); each later Save downloads a new copy.
- **Excel settings** (Table columns, Board, Matrix and Roadmap layout, custom statuses with their colour and what they count as, ...) are stored in the workbook's hidden `Gantt Settings` sheet, so everyone who opens the file sees the same layout. Personal settings (theme, palette, zoom, filters, compact rows and everything in the Display panel, ...) stay in your browser and never change the Excel file.
- **Auto-save** (optional, Chrome / Edge) saves the planning sheet about a second and a half after each edit.
- If a workbook can't be saved in place (a protected sheet, merged cells in the task rows, a formula in the ID column), the **Import report** says so when you open it, with the way out (for example Unprotect Sheet in Excel). The first time a save is refused, a dialog **Can't save into this file** explains it and offers Save as new file and Download copy; the status then reads "Can't save into file · Why?". Auto-save stops until you act.
- If a save fails the app retries three times, then shows **Not saved** with Retry and What to do?, and opens a dialog with tips and Retry, Save as... and Download copy. The most common cause is the file being open in Excel: close it there and click Retry. If an auto-save fails while you are editing a task, the dialog waits until you close the task window, and a message with What to do? shows meanwhile. While it retries, Why? next to the status says what is probably wrong, and the dialog states the cause in plain words (the browser's own message is under Technical details). Download copy tells you the name of the copy and that your file itself is still not saved. Press Enter in the dialog to retry. A recovery copy is kept in your browser, and the app offers to restore it the next time you open that file, with a list of what changed.
- If your workbook can't be updated in place, **Save as new file** and **Download copy** warn first and then make a new workbook that keeps your tasks, comments, change history and snapshots, and your other sheets (values only). Colours, column widths, Excel Tables, formulas and macros are not kept.
- If the file changed on disk (for example you edited it in Excel), the app merges the changes and asks only about fields that conflict. When you switch back to the app, a short message says how many tasks were updated from the file. With unsaved edits it says what changed in the file and asks whether to merge now; if you choose Not now, the status shows File changed with a Review button. When you open a file that was changed outside the app since your last save, a message says what changed (for example "3 tasks changed (2 dates, 1 status), 1 task added") with a Show changes button that compares the plan with that save.
- Opening the same file in a second tab shows a warning and pauses auto-save there until the other tab is closed; the status line shows "Auto-save paused" meanwhile, and Save still works.
- `.xlsm` files are saved in place with their macros kept. Only if the workbook cannot be patched safely does the app offer a new `.xlsx` copy (without macros).

## Coming from version 2?

Version 3 is a rewrite and opens your v2 workbooks, with these differences:

- The `Log` sheet is now a compact delta log. Old logs are converted on the first save and are no longer readable as plain rows in Excel.
- Rows without an `ID` get one (`T-001`, ...), duplicate IDs are renumbered, and task titles in the `Dependency` column are converted to IDs. The app shows a notice when it does this.
- Weekend shading and the easter eggs are gone, and the app is desktop only.

## Privacy

Your data stays on your machine. The app makes no network requests; fonts and the Excel library are inlined in the page. Recent files, view and display settings and recovery copies are stored only in your browser.

## Changelog

### v3.0.229 — 21 Dec 2026

- Focus view: the Plan tray only lists tasks that aren't in Focus yet; a task leaves it when you give it a bucket and comes back when you take it out.
- Legend: a "! Late" item explains the red mark on late bars; "Days late (list)" now shows only while the task list shows late tags.
- Timeline and Chains: cut titles always end in a visible "…", and short bars show their full title after the bar instead of two or three letters.
- Timeline and Chains: a long bar's title stays in view when its start is scrolled off the left edge.
- Timeline and Chains: a milestone is now a diamond right on its date, green with a ✓ when done and red when overdue; drag it to move the date.
- Timeline: short tasks are drawn at their true length at every zoom, so a bar never seems to run past its end date; a short bar's title follows it.
- Quick add calls the second date End, like the rest of the app. An empty plan's Phase list explains how to add one, and the welcome names the + (New task) button.
- Quick add says what it added: Add another shows “✓ Added …” with Undo, and Add shows a toast with Undo.
- Quick add no longer throws away what you typed: Escape or Cancel asks first, and Escape in a Phase or Category list only closes the list.
- Chrome and Edge: the first Save of a new chart asks where to keep the Excel file, and later saves go into that file instead of downloading a new copy each time.
- After choosing Don't allow (or dropping a file), Save into a file… in the plan name lets you start saving into your workbook, and Save with nothing changed now says Nothing to save instead of rewriting the file.
- Save problems are explained in plain words: Why? while the app retries, the likely cause in the Couldn't save dialog, and Download copy names the copy it made.
- A failed auto-save no longer pops up over the task you are editing: a message waits until you close it, and in the Couldn't save dialog Enter now means Retry.
- After a failed save the Save button keeps its red ! and the tab title shows •, and the status reads "Not saved · Retry · What to do?" without being cut off.
- Focus view: the Plan tray's Filter and Sort buttons moved to the Plan row, which stays in view as you scroll, and the search box now fills the tray's header.

### v3.0.214 — 19 Dec 2026

- Quick add: pick a Focus bucket for the new task; in the Focus view it starts on Today.

### v3.0.213 — 18 Dec 2026

- Subtask boxes on the Now card follow the colour theme.
- Ticking all subtasks now brings a task to 90 %; mark it Done yourself when it's finished.

### v3.0.211 — 17 Dec 2026

- When a workbook can't be saved in place (a protected sheet, merged cells), the app now says so when the file opens and explains it in a dialog the first time a save fails, also in Obsidian.
- Focus view: the Plan tray title now sits at the top of the tray; the space above it only appears while filter chips are shown.
- New Settings → Statuses: rename, merge, recolour or delete your own statuses, keep statuses typed in Excel, all undoable.

### v3.0.208 — 17 Dec 2026

- Reorder subtasks right on the Focus view's Now card: drag the ⋮⋮ handle or press Alt+↑/↓.

### v3.0.207 — 17 Dec 2026

- The legend now explains the item colours: it lists the phases, categories or priorities the current view is coloured by.
- Colour items by can now also colour by Status or Priority (a dropdown in the Display panel); cards' left border can follow priority too.
- Convert subtasks now defaults to "Each as a parent of this task".
- Show in view → Focus on a task that isn't in Focus now opens the Plan tray at that task and highlights it.
- Focus view: the Focus button is now a large button of its own under the timer (and still there when the timer is off).

### v3.0.202 — 16 Dec 2026

- Focus mode settings in the Display panel: five backdrops, animation, a large timer, and an option to enter Focus mode when the timer starts.
- Focus mode: the Focus button under the timer (or Shift+F) puts the Now card alone in the middle of the screen; Escape leaves.
- Focus view: add, edit and delete subtasks right on the Now card (press A to add).
- New task opens a small Quick add window (title, dates, phase, category), as do a new empty chart and the + buttons on phases and categories; More options… opens the full window, and Settings → Tasks can switch back to the full window.
- Hover texts of the buttons at the top now show their keyboard shortcuts, and Shift+N adds a new task.
- New comments start with the name "Owner"; set your own name in Settings → Tasks.

### v3.0.195 — 15 Dec 2026

- Web links in task titles, descriptions and comments (https://… or [text](https://…)) are now clickable and open in a new browser tab.
- Task window: a Link button under the Description inserts a web link (or, in Obsidian, a note link) where the cursor is.
- Task window: choose where Description, Subtasks and Comments go (middle or right pane), how the height is shared, and the window width (Display panel → Everywhere → Task window).
- Focus: a task you mark done leaves its bucket (undo, or reopening it the same day, puts it back); done tasks still in a bucket are cleared once when a plan opens, so Clear done is gone.
- Focus: bucket headers count only open tasks and show how many you finished today (resets at midnight).
- Focus: the Now card has a little more space above it and a soft accent highlight, so it stands out (especially in dark palettes).
- The Display panel opens with its groups folded; Unfold all / Fold all next to the search box opens or closes them all, and the choice is remembered.
- The app file is smaller: fonts are now stored in one format only.

### v3.0.188 — 15 Dec 2026

- Focus: tasks made from a focused task's subtasks join its bucket, next to it, and a ⚠ shows when a focused task waits on an unfinished task that isn't in Focus.
- Cards: the View and Focus menus always open, also on the selected card in a narrow window.

### v3.0.186 — 15 Dec 2026

- Focus view: the Now card lines up with the bucket columns instead of spanning the whole screen.
- Focus view: drag a card back onto the Plan tray to take it out of Focus.
- Task window: a Focus button next to Done sets, changes or clears the task's Focus.
- Cards: a new eye button (or W) jumps to the task in another view, like the View button in the task window.
- Cards: the High-priority "!" now sits at the right end of the title, next to the ✓, on every card.
- Opening a file that was changed in Excel now says what changed since your last save, with a Show changes button.
- The first save of a new chart or the example now keeps its history and plan settings: Compare works on the saved file and custom statuses keep their colours.

### v3.0.179 — 14 Dec 2026

- New workbooks now have a bold, frozen header with filter buttons, fitted column widths and Status / Priority dropdowns.
- New workbooks (template, example, Save as new file) now store dates as real Excel dates, use plain column headers with a note on each, and the template has two example rows.
- Priority typed in lower or upper case in Excel (high, HIGH) is now read as High, Medium or Low.
- Dependencies separated by semicolons or line breaks in Excel (T-001; T-002) are now understood.
- Save as new file and Download copy now keep your change history, snapshots and other sheets, and Download copy warns before it has to make a new workbook.
- Workbooks with formulas in task columns (for example End Date = Start Date + 10) now save in place; formulas you don't change are kept, and the save message tells you when a change replaced one.
- Saving no longer writes "none" into empty Status cells or fills in cells you didn't change, and the Owner column is only added once a task has an owner.

### v3.0.172 — 13 Dec 2026

- Focus view: hovering a Plan tray row shows the task's hover card, like the cards in the buckets.
- The Table view tab moves to the end, after Matrix, and the Focus and Table tabs swap colours (Focus yellow, Table purple).
- Opening the Display panel no longer makes the whole screen jump sideways for a moment.
- The "Save Excel" button is now called "Save".
- Focus view: the Plan tray's filter and sort controls become one Filter and one Sort button that work like the ones in the top row, for the tray only.

### v3.0.167 — 13 Dec 2026

- Focus view: filter the Plan tray by priority, status, phase, owner or tags, and sort its rows by date, priority or title.
- Focus view: colour cards by phase, category or not at all, and show that colour on the Plan tray rows (Display panel).
- Board and Matrix cards have a ☆ button to put a task in a Focus bucket without opening it.
- Display panel: the Chains view's Uniform bar size (Narrow, Medium, Wide) moved here from Settings and is no longer stored in the workbook; Ctrl+wheel still changes it.
- Display panel: hover info (Compact, Full, Side pane or Off, and what the Full card shows) is now set per view, also for Board, Matrix and Focus; it moved there from Settings and is no longer stored in the workbook.
- Display panel: row stripes and separator lines, week numbers, grid lines, the Today line and optional weekend shading for the Timeline, and chain level numbers for Chains.
- Display panel: the Focus view has its own card switches and density, and its Layout, Now card, timer and Unassigned options moved here from Settings.
- The Dependencies view is now called Chains.
- Display panel: show dependency arrows always, only for the hovered task or not at all, make them fainter, and choose which hover menu buttons show (Timeline and Chains).

### v3.0.158 — 12 Dec 2026

- New Display panel (sliders button or Shift+D): choose what each view shows, with presets, reset and copy / paste of your display settings; the legend, hotkeys strip, phase and category rows, colour by and status indicator options moved there from Settings.
- Display panel: Compact rows (Auto, On or Off) is now set per view for the Timeline, Dependencies and Table, and moved there from Settings.
- Display panel: choose what the hover card shows in each view (summary, priority, owner, subtasks, tags, description, comments, Focus line and a new 'last changed' line).
- Display panel: choose what the Board and Matrix cards show (lines, density, colour border, progress bar, due tag) and how Board panels and Matrix quadrants look; each view keeps its own choices.
- Display panel: choose what the left panel rows and the Timeline and Dependencies bars show: counters, late tags, owner / priority / progress chips, and bar colour, fill, height, status dot, late styling and titles.
- Display panel: Roadmap and Table options, such as the bar style, milestone titles, status pills, the progress style, 3-line descriptions and the date format (display only; your file never changes).

### v3.0.152 — 12 Dec 2026

- New **Focus** view (after Dependencies): your Focus buckets as columns, Today, Next, Later and your own, to plan and work through your short list; Settings → Focus view chooses whether Unassigned shows as a column.
- Focus view: tick subtasks right on a card, add tasks to a bucket by typing a title, copy a bucket as a Markdown checklist (Ctrl+Shift+C) for your notes, choose compact cards, and use j / k and Space to move and mark done.
- Focus view: **Plan my day** walks you through reviewing what is left in Today, picking suggested work and ordering it, all as one undo step (offered on the first open of the day, or from its button); **Wrap up** (its ▾ menu) moves or keeps the unfinished Today tasks, per Settings.
- Focus view: buckets count their open tasks and show how many you finished today (“✓ 3 done today”) and an optional limit (Today 6 by default) that turns amber when exceeded; Fix order puts a bucket's tasks after the unfinished tasks they wait for.
- Focus view: a Now card spotlights the first unfinished task in Today, with its checklist, Done / Skip / Edit and the next two tasks, plus an optional focus timer (25 / 5 min by default); press g to jump to Now and t to start or pause the timer.
- Focus view: switch between bucket columns and one ordered list (Today first), and pick tasks from the new Plan tray (suggestions for overdue, due-soon, in-progress and ready work, and your whole plan); 1 / 2 / 3 put a task in Today / Next / Later, 0 takes it out.

### v3.0.146 — 11 Dec 2026

- Board: Panels → Focus shows your Focus buckets (Unassigned, Later, Next, Today) as columns; sort by Focus order and drag cards (or Alt+↑/↓) to plan the order, see a ⚠ when a task waits for an unfinished one later in the list.
- Focus: put tasks in Today, Next or Later from the ☆ in the hover menu, the bulk bar or the `o` key, without changing anything else (unfinished tasks it depends on come along, above it); filter by it, show it in the Table, and see a ☆ on bars and cards. Saved in two new Excel columns.
- Board and Matrix: a ✓ button on each card marks the task done (or reopens it) without opening it; done cards show a green ✓. A ☆ button next to it puts the task in a Focus bucket (Today, Next, Later, your own, or Unassigned); the Display panel can hide it.

### v3.0.143 — 11 Dec 2026

- Programs that embed the app can turn [[links]] in task titles and descriptions into clickable links, with suggestions while typing.
- Programs that embed the app can add a task to the open plan and jump to a task.

### v3.0.141 — 11 Dec 2026

- Programs that embed the app can start a new, empty plan in a file they provide, and can open their start-up file with auto-save on.

### v3.0.139 — 4 Dec 2026

- The open-file error now says when the browser refuses file access.

### v3.0.138 — 29 Nov 2026

- The guide, the Info panel and the tour now explain how to rename, merge, move and delete phases and categories.
- Merging a phase or category into another now keeps the target in its place instead of moving it to where the merged one was.
- Phase and category names that differ only in capitals or spaces are now treated as the same name, so you no longer get "Planning" and "PLANNING" side by side.
- Renaming, merging, moving or deleting a phase or category now confirms what changed, and Keep both shows the new name before you choose.
- Renaming, merging, moving or deleting a phase or category now keeps your filters and collapsed rows in step, so the chart no longer goes empty.
- The phase and category dialogs now show the group and its size, refuse an empty name, and Cancel in Move… goes back to the dialog.
- Renaming a category to a name used in other phases now asks which phase to move into, and never picks one for you.
- Deleting a phase or category now shows which tasks go and which links break, starts on Cancel, and reminds you that Ctrl+Z undoes it.
- Status filters show each status's colour, and the legend no longer cuts items off: the rest are under "+N more".
- Custom statuses can count as Not started, In progress or Done: a task set to "Cancelled" (Done) is no longer shown as late or overdue.
- A status typed in Custom… is now kept when you save the task without pressing Enter.
- A task without a status is now called "Not started" everywhere, and the legend writes "On Track" and "On Hold" like the rest of the app.

### v3.0.126 — 25 Nov 2026

- Left panel: a closed phase or category no longer shows the "N match" pill while a filter is on.

### v3.0.125 — 11 Nov 2026

- Filter panel: press Esc to close it; your filters stay on.
- Tour: outside the Timeline the tour button now explains just that view; click Full tour on its card for the whole tour.
- Filter chips now use the same words as the Filter panel, e.g. "Status: Done" and "Has dependency".
- The tour button at the right of the nav row now shows a signpost instead of "?", so it no longer looks like the shortcuts key.

### v3.0.121 — 10 Nov 2026

- Timeline and Dependencies: when filters hide every task, the left panel now offers Clear filters (or Show all), as the other views do.
- Nav row: turning on a filter no longer shortens the buttons to "Act", "Ovd" and "Comp" on ordinary screens; short labels appear only in narrow windows and show the full name on hover.
- Left panel: a phase's open-milestone flag is now grey, and turns red only when a milestone is overdue.
- Left panel: the Compact / Full button is now called Narrow / Wide, so it is no longer confused with Display panel → Compact rows.
- Left panel: phase rows now count their active, overdue and done tasks, and turning on a filter opens the closed phases and categories that contain matches.
- Hover card: "Last changed: since last save" now reads "Edited, not saved yet" (or "Added, not saved yet"), and the example chart no longer shows a Last changed line.
- Left panel: a task's hover card now opens beside the panel, so it no longer hides the rows below.
- The compact hover card now starts with the task's dates, duration, progress and status, and a milestone's card shows its date.

### v3.0.113 — 8 Nov 2026

- The Completed Tasks button's tooltip now says that it shows or hides the list.
- Roadmap: t jumps to today, as in the Timeline; the Today and rename buttons now show their shortcut keys.
- Settings → File → Export… now shows its shortcut (x) and what it exports when you hover it.
- The tour button's tooltip now says that the ? key opens the keyboard shortcuts.

### v3.0.109 — 7 Nov 2026

- A file open in two tabs: auto-save now comes back on by itself when the other tab is closed, and "Auto-save paused" shows in the status line while it is off.
- When you switch back to the app after editing the file in Excel, a message now says how many tasks were updated from the file.
- "File changed outside the app" now says what changed in the file, and "Not now" no longer asks again on every switch back; use Review next to "File changed" in the status line.

### v3.0.106 — 6 Nov 2026

- Messages after saving and other actions now appear at the bottom right instead of over the controls at the top.
- Saving: two downloads in the same minute now get different names (…_2.xlsx), so the message after saving always names the file you got.
- Clicking the plan name now says why a file can't be saved in place (dropped, or a browser without it) and what to do instead.
- Saving: when the app can't write to your file, the status now says "Downloaded HH:MM" and the unsaved tip says a new copy is downloaded, so it no longer looks as if the opened file was saved.
- Completed Tasks: the keyboard shortcuts of the view keep working while the panel is open (Esc still closes it first).

### v3.0.101 — 5 Nov 2026

- Completed Tasks: tasks that were already done when the file's Log started are now dated by that first save instead of "Earlier (date unknown)".
- Date fields (task window, Matrix move, Export range) now always show and read dates day-month-year, in every browser language; type 5/11/2026 or 5 Nov 2026, or use the calendar button.

### v3.0.99 — 4 Nov 2026

- Completed Tasks: a task created already marked Done now shows under the day it was saved, not under "Earlier (date unknown)".

### v3.0.98 — 4 Nov 2026

- New Completed Tasks panel (✓ in the nav row): every finished task, newest first, grouped by day, week or month; click one to find it.
- The Title field in the Filter panel now suggests matching task titles as you type, like the search box.
- In the Import report, renamed duplicate IDs show the task's title and an Edit link.
- Dates typed with slashes in Excel (03/04/2026) are now read day first (3 April), and the Import report lists the ones that could be read either way.
- Task window: saving with an empty Title now asks for a title instead of creating a task called "New Task", and the welcome line of a new chart explains Phase and Category.
- New charts: the first Save Excel asks for the plan's name and uses it for the downloaded file, instead of always New_Plan.
- Saving: the message after Save Excel now shows the exact name of the downloaded file, and the first save of a new chart says it created a new file.
- The Import report lists missing priorities as one quiet line at the end instead of on every row, so real problems stand out.

### v3.0.90 — 3 Nov 2026

- Guided tour: now mentions undo and redo, the ? shortcut sheet and Hotkeys strip, the Order button, where Compare snapshots come from, and which icon is Save, Info or Settings in a narrow window.
- Guided tour: the step counter now counts only the tips you see, so it no longer skips numbers in Roadmap, Board and Matrix.
- Guided tour: replaying the tour on your own plan no longer calls it an example plan.

### v3.0.87 — 2 Nov 2026
- Order: new Shared parent and Shared child options keep linked tasks together, by their direct parent or child or by the start or end of their chain.
- When the app offers to restore unsaved changes, a Show changes fold lists which tasks were added, removed or changed (and which fields), so you can choose Restore or Discard knowingly.
- Task window: a new Save button saves your edits and keeps the window open, and Convert on subtasks now offers to save or discard unsaved edits (or to save a new task) instead of being blocked.
- Start screen: opening or dropping a file that isn't a readable Excel workbook (or has no Title column) now shows a message and stays put instead of opening an empty chart; the drop box says which column is needed, and the offline download link says what you get.
- Settings: each setting now says where it is saved, "(this browser)" or "(saved in the file)", with a one-line explanation at the top of the panel; clearer hints for Compact rows, Hover info, the theme buttons and Ask before moving linked tasks.

### v3.0.82 — 30 Oct 2026
- The unsaved-changes tip now points to Settings → File → Reload file, and the Info panel and guide describe the File commands, Compare Snapshot and Export correctly.

### v3.0.81 — 29 Oct 2026
- Matrix: dropping a Done task on Do or Delegate now explains why it can't go there, with a button to hide Done tasks.

### v3.0.80 — 28 Oct 2026
- Task window: Save & Close turns green when there are unsaved changes, and so does Save in the unsaved-changes prompt.

### v3.0.79 — 27 Oct 2026
- If saving to your Excel file fails (for example because it is open in Excel), a dialog now explains how to fix it and offers Retry, Save as… or Download copy.

### v3.0.78 — 26 Oct 2026
- Compare: the compact hover card now lists what changed since the snapshot (old → new for dates, status, progress and more).

### v3.0.77 — 26 Oct 2026
- Timeline and Dependencies: the Order button now sits right next to the New Task button.

### v3.0.76 — 25 Oct 2026
- Slide exports have a cleaner, presentation-ready look and can use any of the app's colour palettes, light or dark, as sharp 2x PNGs.
- Timeline and Dependencies: a new Order button sets how tasks are ordered within each category (priority, dates, urgency, progress and more, each ascending or descending, in the order you drag them), for both views or each separately; saved in this browser.
- Settings are regrouped: dependency tools and options share a Dependencies section, Keyboard shortcuts and the tour are under Help, Import report is under File, and choice buttons are only as wide as their labels.
- Board and Matrix: the Show done switch is gone; Done tasks are always shown (hide them with the Active or Status filter, or Panels ▾ on the Board).
- Checkboxes (subtasks, column and panel lists, pickers) follow the colour palette instead of showing white in dark mode.
- Left panel: late tags read "3d late" instead of "(3d late)".
- Search: on a narrow window the results are no longer covered by the date header in Timeline and Dependencies.

### v3.0.69 — 23 Oct 2026
- Left panel: hovering a task shows the same details card as its bar in the chart, shown just right of the panel.
- Hover cards show how many of a task's subtasks are done.
- Subtasks: a task without subtasks shows an empty subtask row, so you can start typing right away.
- Subtasks: Convert can now make each subtask a separate parent or child of the task, and each subtask has its own Convert button.
- Task window: the unsaved-changes prompt now has a Save button and can show a short list of what changed.
- Settings panel: sections fold and unfold (only File is open at first), and their contents are indented for an easier read.

### v3.0.63 — 23 Oct 2026
- Moving a linked task to another phase or category asks whether to move its linked tasks too (just this one, those in the same group, or all); choose a default in Settings → Dependencies.
- Subtasks: give a task a checklist in its edit window (new optional Excel column "Subtasks"); ticking subtasks moves the task's progress, up to 90 % (all ticked); mark the task Done yourself when it's finished. Turn it off in Settings → Subtasks.
- Subtasks: a Convert button turns a task's subtasks into a chain of linked tasks, before or after the task.
- Subtasks: Board and Matrix cards show a done/total subtask count, and the Table has a Subtasks column.
- Left panel: hovering a task shows one hover box again, not two overlapping ones.

### v3.0.58 — 22 Oct 2026
- Timeline and Dependencies: the "show phase:" / "show category:" buttons are now square, dashed-outline bars with a ▶ triangle, so they no longer look like items.

### v3.0.57 — 20 Oct 2026
- Timeline and Dependencies: the "show phase:" and "show category:" buttons now start at the middle of the chart, so they line up.
- Left panel: a late item's "(3d late)" tag now always sits right of its title, whichever side the status dot is on.

### v3.0.55 — 13 Oct 2026
- A clear "New Task" button now sits at the far left of the toolbar in every view (just "+" when space is short).
- Starting an empty chart now welcomes you and opens the New task form for your first task.
- Dependencies view: a bar too narrow for its title now shows the full title next to it, like the Timeline.
- Roadmap bars now use the same phase colours as the other views; a dot in each bar shows its status.
- Status indicators in one place: the status dot, late mark and milestone diamond now sit left of the title in every view (Settings → Display → Status indicators switches them to the right).

### v3.0.50 — 12 Oct 2026
- Colour by phase or category: Settings → Display → Colour items by colours bars, cards and left panel rows in every view by phase (now the default) or by category; choose Category to get the previous look back.
- Board and Matrix: the coloured left edge of each card now shows the task's phase instead of its category.

### v3.0.48 — 12 Oct 2026
- Hover texts: the "!" for a hidden dependency, Matrix pane titles, category counters and Check dependencies now show a bold heading with the details on separate lines or as a list.
- Filter chips are easier to read: Status and Priority chips now have a soft coloured background with normal text, over the chart and in the Filter panel.
- Matrix: dragging a card where only one change is possible (for example into Do, which only sets the priority to High) now applies it at once, with an undo hint, instead of asking first.
- Roadmap, Table and Board: an empty row at the top keeps active filter chips from covering the headers.
- Reset view now appears in every view whenever you change the view or turn on a filter, and one click restores the view's defaults and clears all filters (including Phases / Categories).
- Guided tour: the Left panel step now mentions drag and drop, and the chart steps explain linking with the ◁ / ▷ buttons in a bar's hover menu.
- Export: three new slides: changes since a snapshot (summary numbers, the moved bars and the biggest changes), milestones, and a one-page status summary.
- Roadmap: picking a task in the search box now opens its phase (or category) list with the task highlighted.

### v3.0.40 — 12 Oct 2026
- Task window: the Done and Comments switches now show a checkmark and a comment icon before their labels.
- Timeline: the full title shown after a narrow bar is now solid, so dependency lines and the Today line no longer show through its letters.
- The Info and Settings panels now end above the bottom row, so the legend, hotkeys and theme buttons stay visible while they are open.
- Start screen: the dark/light and palette buttons now sit in a "Try styles:" row just above the drop box.
- Settings: a new **New chart** button below Save as… opens the start screen in a new tab.
- Settings: regrouped into File, Tools and Display sections, with the theme and palette buttons, a (browser)/(excel) tag on every setting, and a new Reset Excel settings button.
- Opening a workbook now only needs a Title column: tasks without dates start today and end 6 days later, and the Import report summarises every default it filled in, with per-row details on request.
- Timeline and Dependencies: phase rows are now hidden by default (a thin line separates phases); Phase rows and Category rows in the chart are now saved in your browser instead of the Excel file, with shorter descriptions in Settings.

### v3.0.32 — 11 Oct 2026
- New guided tour: the example chart walks you through the main features, and the ? button at the right of the nav row replays the tour for the current view (switch it off in Settings).
- Timeline and Dependencies: a collapsed category now shows a clearer "show category: …" button, and with Phase rows in the chart off a collapsed phase shows "show phase: …".
- Timeline and Dependencies: hovering the "!" next to a bar now tells you which predecessor is hidden in a collapsed phase or category and that clicking it shows it.

### v3.0.29 — 10 Oct 2026
- Board: drag a column title left or right to reorder the columns.
- Board and Matrix: the highlighted (current) card now stands out with a coloured outline and a slight lift instead of a fill, so its text stays easy to read.
- Dependency lines: only the task you last hovered or clicked has its lines highlighted; earlier highlights clear right away.
- Timeline: clicking a task bar now just selects it; the chart no longer jumps sideways.

### v3.0.25 — 9 Oct 2026
- Bar hover buttons now open with the edit button above the mouse and follow it along long bars, so they no longer end up off-screen.
- Zooming between Month and Week with Ctrl + scroll or `+` / `-` now goes in smaller steps instead of one big jump.

### v3.0.23 — 9 Oct 2026
- Compact hover card: bold Priority, Owner, Tags and Description labels, the priority in its colour, and when the task last changed (from the Excel Log).
- Timeline: clicking a task in the left panel now scrolls the chart so the task's start is under the Today button, like search, without scrolling up or down.

### v3.0.21 — 9 Oct 2026
- Bar hover menu in Timeline and Dependencies: the link triangles moved into the menu (◁ parent first, ▷ child last), the Comments button is gone (press `c` or open the task), and the eye is no longer accent-coloured.
- Hover info in Timeline and Dependencies now has four modes in Settings: Compact (new default: priority, owner, tags, a bit of the description and the latest comment), Full, Side pane and Off.
- New Hotkeys strip at the bottom: shows the keyboard shortcuts for the task, row or chart space under the mouse (or the current task); fold it like the legend or switch it off in Settings.
- Timeline and Dependencies: the legend row at the bottom now spans the full window width, under the left panel, as in the other views.

### v3.0.17 — 9 Oct 2026
- Timeline and Dependencies: drag from the triangle at either end of a bar onto another bar to link them, and click a dependency line to remove the link.
- Mark a task done in one click: a ✓ in the bar hover menu and a Done switch next to View in the task window.
- Task window: tags are now removable pills, as in the Filter panel; type to add an existing or a new tag.

### v3.0.14 — 8 Oct 2026
- Timeline and Dependencies: a collapsed category now shows "show: Category" in the chart (click to expand), and Settings → Category rows in the chart draws category title rows like the phase rows.
- Board and Matrix: a Reset view button appears in the nav row when you have changed the view's layout, and puts it back to the defaults in one click.
- Clicking the Info button again now closes the Info panel.

### v3.0.11 — 7 Oct 2026
- **Custom statuses.** Pick Custom… in a task's Status list, or + New status in the Board's Panels menu, to create your own status: type the name and press Enter, or just save the task. Pick its colour (eight to choose from) and it is saved in the Excel file. To tidy up later, open Settings → Statuses (or Panels ▾ → Manage statuses… on the Board): rename a status (every task using it changes, and a name that is another status merges the two), change its colour or Counts as, delete it (you choose where its tasks move), or keep a status that was typed in Excel. Each change can be undone with the Undo button in the message or Ctrl+Z. Under the name box, "Counts as" says what the status means: Not started, In progress (the default) or Done. A task with a status that counts as Done (for example "Cancelled") is never shown as late or overdue and counts as finished in the phase badges, Completed tasks, summaries and slides; its progress stays as you set it. Such a status is marked with a ✓ in the legend and on the Board panel title. Names like Cancelled, Closed or Completed start on Done; you can change it before pressing Enter.
- **Board by status or priority.** The Board can now show a column per priority instead of per status, and Panels ▾ lets you hide and reorder the columns; Swimlanes is now a dropdown.

### v3.0.9 — 6 Oct 2026
- **Jump to a task from the eye menu.** Choosing a view from the eye ("Show in view…") now scrolls so the task's start sits under the Today button (or the Uniform button in Dependencies), and the eye is also at the end of the hover buttons on bars in the Timeline and Dependencies views.
- **Zoom the Dependencies view.** Ctrl/Cmd + scroll, a trackpad pinch or `+` / `-` now make the bars wider or narrower (Narrow, Medium, Wide) instead of zooming the whole page.
- **Late items show a red "!".** In the Timeline and Dependencies views, late tasks no longer get an outline; a red exclamation mark appears next to the status dot instead.
- **Left panel Full / Compact is a browser setting.** Your choice now applies to every file you open in this browser and is no longer remembered per file.
- **Filter pills.** Tags, Phase and Category in the Filter panel show your picks as pills you click to remove, and the All button no longer looks selected while a filter is on.
- **Phase and Category pickers in the task window.** They now suggest existing values as you type, show a grey completion that Tab accepts, keep a new value when you press Enter, and have a ▾ arrow that lists everything.
- **Roomier task window.** The title now has its own full-width row, and the Milestone switch sits next to Status and Priority.
- **Custom statuses and import report.** A status such as "In Progress" no longer triggers the import report and can now be picked in the task window, the bulk Status menu and the Filter panel. Unresolved dependencies in the import report have an Edit link that opens the task.
- **Search jumps to the task.** Picking a task in the search box now scrolls the view to it, vertically centred, with its start under the Today button.

### v3.0.0 — 5 Oct 2026
- **A complete rewrite.** Version 3 opens your existing workbooks and adds six views: Timeline, Dependencies, Roadmap, Table, Board (kanban by status or priority) and Matrix (urgency by importance). See "Coming from version 2?" below for what changed.
- Saving writes into your original workbook and keeps its formatting and Excel Tables. Plan settings are shared through a hidden `Gantt Settings` sheet, and the `Log` sheet is now a compact history.
- If a save fails the app retries, offers Save as... and keeps a recovery copy in your browser. If the file changed on disk, changes are merged and you are only asked about real conflicts.
- Compare against a snapshot with ghost bars and a Changes panel, now with a snapshot picker in the navigation row.
- Select several tasks and change them together with the bulk bar; every bulk action is one undo step.
- Better filtering, a docked Settings panel and Info guide, a more compact left panel, and Matrix cards with due tags.
- Timeline and Roadmap header labels now thin out at regular calendar intervals so they never overlap, however far you zoom out or narrow the window.

---
*Released under the MIT License.*
