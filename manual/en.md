# Relio User Guide

Relio is an ERD and database modeling tool that opens and saves ERMaster (`.erm`) files as they are. This guide is built into the app, so you can read it without an internet connection.

## Getting started

- **Open an existing file**: File › Open… (Ctrl+O), or drag an `.erm` file onto the window. Opening a file that is already open takes you to its tab. Several files open as tabs.
- **Create a new one**: File › New diagram (Ctrl+N) and choose the database type and the target version (for MySQL, also MySQL or MariaDB). Without a version it shows "version not set", and design checks and DDL use the syntax available from the lowest supported version of that database (for example PostgreSQL 9.4) — if unsure, leave it as is. You choose the location and name when you save for the first time. The target version is not stored in the `.erm`; it is remembered per file in this PC's settings, and you can change it at any time by clicking the left end of the status bar (for example "PostgreSQL 16").
- **Open a sample**: on the start screen or in Help › Open sample, choose PostgreSQL (online bookstore, 19 tables) or MySQL (users and permissions, 16 tables). The samples are built into the app, so they open without an internet connection, and they open as a new untitled document (a copy), so your edits never touch the sample. Saving opens the Save as dialog. When you report a problem, reproducing it with a sample helps us check it quickly.
- **Physical name, logical name and word**: the **physical name** is the name the database uses (`EMP_NO`: it goes into the DDL, usually letters, digits and `_`). The **logical name** is the name people read (`Employee number`: shown on screen, in documents and in DDL comments, any language). The View menu chooses which one the canvas shows. A **word** is an entry of the word dictionary (physical name, logical name, type, length and description together); columns point to a word, so columns that share a word change together. When you type only the physical name, the logical name follows it (or takes the logical name of a dictionary word with the same physical name) until you edit the logical name yourself.
- **Save**: File › Save (Ctrl+S) · Save as… (Ctrl+Shift+S). Relio writes a temporary file completely and then swaps it in, so the original file is not damaged even if the app stops while saving.
- **Opening damaged files**: a damaged file is repaired as far as possible and opened, and what was repaired is shown in a window and in the problem list. Items marked "Needs review" are shown first in yellow.
- **Automatic backup**: while there are unsaved edits, Relio keeps the latest 10 copies per file in the `backup` folder of the settings folder at a set interval (5 minutes by default). If Relio stopped unexpectedly, it offers to recover the next time it starts. If you shut down or sign out of Windows with unsaved edits, Relio leaves a backup before it closes and offers to recover the next time it starts (not when automatic backup is turned off). If that backup can't be made (not enough time or a write error), or if Relio is forced to close or the power goes off suddenly, only the last automatic backup remains. If a backup or the recovery record can't be saved, a one-line notification tells you (once while it keeps failing).
- **Recent files**: File › Recent files shows each file name with its folder. "Clear list" at the bottom empties it.
- **After a restart**: the files that were open when you quit are reopened in the same tab order, with the tab you were viewing in front. Files that no longer exist are skipped, and if none are left you get the start screen. To turn this off, clear "Reopen last session's documents at startup" in Tools › Settings › General.
- **Back to the start screen**: with files open, choose View › Start screen to see the start screen again (new, open, samples, recent files). Open documents stay open; click a tab or press Esc to go back.

## Keyboard shortcuts

Help › Keyboard shortcuts lists them all; change them in Tools › Settings › Shortcuts. Frequently used keys:

| Action | Keys |
|---|---|
| New diagram / open | Ctrl+N / Ctrl+O |
| Save / save as | Ctrl+S / Ctrl+Shift+S |
| Close / print | Ctrl+W / Ctrl+P |
| Undo / redo | Ctrl+Z / Ctrl+Y (or Ctrl+Shift+Z) |
| Cut / copy / paste / select all | Ctrl+X / Ctrl+C / Ctrl+V / Ctrl+A |
| Delete | Delete |
| Find bar / find and replace dialog | Ctrl+F / Ctrl+H |
| Next / previous find result | Enter·F3 / Shift+Enter·Shift+F3 |
| Change the find bar match mode (Contains → Word → Exact) | Alt+W |
| Next / previous design check finding | F8 / Shift+F8 |
| Merge view: next / previous conflict · keep / accept / accept both · apply | F8 / Shift+F8 · 1 / 2 / 3 · Ctrl+Enter |
| Compare view: switch change list grouping (by table ↔ by type) | Ctrl+Shift+G |
| Rename in place / open properties | F2 / Enter |
| Cancel the tool or clear the selection | Esc |
| Zoom in / zoom out / 100% | Ctrl+= / Ctrl+- / Ctrl+0 |
| Zoom (mouse) | Ctrl+mouse wheel |
| Pan the view | Hold Space and drag, or drag with the Hand tool (H) |
| Next / previous document tab | Ctrl+Tab / Ctrl+Shift+Tab |
| Show or hide right panel / bottom panel · Maximize canvas | Ctrl+Alt+B / Ctrl+J · Ctrl+Shift+M |
| Tools: select · table · view · 1:N relationship · note · category | V · T · W · R · N · C |
| Move the selection | Arrow keys (1) / Shift+arrow keys (10) |
| User guide | F1 |
| Find command (find and run menu actions, tables and columns by name) | Ctrl+K / Ctrl+Shift+P |

## The window

- **Menus**: File · Edit · View · Arrange · Model · Tools · Help.
- **Toolbar**: frequent actions such as save, undo and zoom.
- **Palette** (left): select, table, view, 1:N relationship, relationship using existing columns, N:M relationship, self-referencing relationship, note, note connection, category, insert image.
- **Canvas**: where you draw. Hold Space and drag to move the view; Ctrl+mouse wheel zooms in and out.
- **Outline** (right): group columns, word dictionary, tables, views, triggers, sequences, indexes and tablespaces. Find by name; double-click to open the properties dialog. Drag a word or group onto a table on the canvas to add it as a column.
- **Problem list** (bottom): design check findings (errors, warnings and info), file repairs, and DDL export warnings. Click an item to go to the object and highlight it briefly; double-click to open its properties. Clicking "Problems: Error n · Warning n" in the status bar also opens it (or View › Panels › Problem list).
- **Document tabs** (top): one tab per open file. Drag a tab to reorder. Right-click a tab for Close · Close other tabs · Close all · Copy path · Show in folder. Close other tabs and Close all keep documents open if they have unsaved edits or edits still being applied, and tell you which ones. Close those tabs separately. A middle click closes the tab.
- **Category tabs** (bottom): "All" plus one tab per category. A category tab shows only the objects in that category (turn on Model › Category › Show referencing tables to also show referencing tables, dimmed). **Ctrl+click** (⌘+click on macOS) a category tab to add or remove it and view several categories together — the tab with the bold underline is the main category, and objects you create or paste in this view go into the main category only. The file remembers only the main category.
- **Hiding panels**: the two buttons at the right end of the document tab bar (or Ctrl+Alt+B and Ctrl+J, or View › Panels) show or hide the right panel (outline and minimap) and the bottom panel (problem list) separately. Double-click a document tab to hide both at once and give the canvas the whole window; double-click again to go back to how the panels were. The state is kept the next time you start.
- **Status bar**: target database and version (click to change), number of tables, columns and relationships, and zoom.
- **Git history** (View › Panels › Git history, or the branch name in the status bar; it opens as the **Git history** tab of the right panel): the **Latest commit** card at the top summarizes the change from the previous version (`Tables +1 · Columns +2 ~3`). Click the card to compare with the previous version, or click a chip to open it with that type expanded. In the compare view, **Group: By table / By type** switches the change list, and Markdown export and copy follow it. Nothing is written to the repository.

## Drawing and editing

- **Tables, views, notes**: pick from the palette (T · W · N) and click on the canvas. Double-click or press Enter for the properties dialog; press F2 to rename in place.
- **Relationships**: with 1:N relationship (R), drag from the parent table and drop on the child table, or click the parent table and then the child table; FK columns are created following the parent's primary key (an empty spot or Esc cancels). To use columns that already exist, use "Relationship using existing columns". An N:M relationship creates an intersection table between two tables. A self-referencing relationship uses one table.
- **Categories**: drag with the category tool (C) to make an area. Objects placed inside the area belong to that category.
- **Select and move**: click, Shift+click to add, drag on empty space to select several. Arrow keys move by 1, Shift+arrow keys by 10. Drag a connector to add bend points; Arrange › Right-angle connectors · Restore defaults.
- **Table size**: select a table or view and drag the left or right handle to change its width. You can widen it freely, and narrow it down to the width that shows all of its content. The height always fits the columns. A table with no columns shows a faint "Double-click to add columns".
- **Arrange menu**: align (left, center, right, top, bottom), match width or height, distribute horizontally or vertically, auto size, background color, font.
- **Copy and paste**: objects can be pasted into another document as well. Copy selected columns to paste them into another table.
- **Undo**: every edit can be undone with Ctrl+Z and redone with Ctrl+Y.
- **Find and replace**: Ctrl+F opens the find bar over the canvas (see "Find and highlight" below), and Ctrl+H opens the find and replace dialog. The dialog searches names, comments, types and more, and replaces them in one go. Edit › Edit all properties edits column properties of many tables in one grid.
- **View menu**: view mode (logical, physical or both), notation (IE, IDEF1X), notation level, design, show in upper case, stamp, curved connectors, grid. These settings are saved in the document and can be undone.

## Properties dialogs

- **Table**: names and comment, columns (add, delete, reorder, primary key, NOT NULL, unique, auto increment, default), indexes, composite unique keys, and advanced settings (tablespace, schema, database options). Columns share words from the word dictionary, so renaming a word in one place renames every column that uses it.
- **Relationship**: name, referenced key (primary key or a unique key), update and delete actions, parent and child cardinality. When you delete a relationship, Relio asks whether to delete its FK columns too.
- **Note connection**: double-click it to open the connection properties dialog and change the line color.
- **Model menu**: manage categories, manage groups (column sets shared by several tables), word dictionary, change history (view the data of that time or restore it, compare it with the current document, Ctrl+click to compare two points, and export that point as an image or DDL as it was; exporting does not change the current document. Each point stores a full copy of the diagram in the file, so Relio tells you once when the file gets much bigger; you can delete old points in this window), translation management, test data, options (target database, defaults for new tables, turning off the design check for this file and more, saved in this file), and model properties (author, version and other stamp contents).
- **Sequences, triggers, tablespaces, indexes**: add them by right-clicking in the outline and edit them by double-clicking.

## Find and highlight

| To do this | Use |
|---|---|
| Jump to a menu action, table or column | Find command (Ctrl+K) |
| Find names on the canvas and highlight them | Find bar (Ctrl+F) |
| Find names, comments and more and replace them all at once | Find and replace window (Ctrl+H) |
| Narrow the list on the right by name | Name filter in the outline |

- **Find command** (Ctrl+K or Ctrl+Shift+P, Help › Find command): type a name in the box at the top center to see menu actions (with their menu path and shortcut), tables and views, columns (with their table) and open or recent files, grouped by kind. Narrow the list with the tabs at the top (All, Actions, Tables and views, Columns), select with Up and Down, and press Enter to run. Tab moves to the next group, Ctrl+Tab to the next tab, and Esc closes. Actions run exactly as from the menu, and actions you can't use right now are dimmed with the reason. Selecting a table or column moves the canvas there and selects it. Korean initial consonants work, and so do menu names in the other display language. Words separated by spaces are matched one by one (for example "export ddl"). With an empty box, recently used items come first (cleared when the app closes). If you set either key for another action yourself, that key stays with your action and Find command opens with the other key (or from the Help menu if both are taken).
- **Find bar** (Ctrl+F): a bar opens over the canvas. As you type, every matching table, column, relationship and note name (physical or logical) is highlighted and everything else is dimmed. Korean initial consonants also match. Turn on the bar option to search descriptions too.
- **Match mode**: each click on the mode button on the bar (or Alt+W) switches between **Contains** (default, anywhere in the name), **Word** (a piece split at `_`, spaces, symbols or a case change must match: `ID` matches `MEMBER_ID` but not `VALID`) and **Exact** (the whole name must match). The chosen mode is remembered. Word and Exact do not use Korean initial-consonant search.
- **Moving between results**: Enter or F3 goes to the next result and Shift+Enter or Shift+F3 to the previous one; the result flashes once. Enter pressed while composing Korean text does not move. Esc closes the bar and clears the highlight. Open the original find and replace dialog with Ctrl+H or the button on the bar.
- **Connection highlight**: hover over a table, relationship line or column, and the connected lines and tables and the matching PK and FK columns become slightly stronger (the rest stays as it is). Click to select it, and only the connected objects stay sharp while the rest is dimmed. Selecting a category area only shows its selection border. Hovering over a table or column shows its type, NOT NULL, FK target and description in a tooltip.
- **Settings**: in Tools › Settings › Canvas display, turn off hover or selection highlight and dimming when finding or selecting, and choose the dim level (light, medium, strong) and the flash count and length. With **Reduce motion** on (default: follow the system setting), nothing flashes and only a thick outline is shown. Motion always ends within 3 seconds.
- Highlights exist only on screen; they never appear in image or HTML exports or in print.

## Design check and suggestions

- **Design check**: the model is checked after every edit. Table headers on the canvas get a mark (error ●, warning ▲) and column rows get a wavy underline; hover to read the finding. Info findings (i) are only in the problem list by default; turn on View › Show info marks on canvas to draw them there too. View › Show design check marks turns all marks on or off. The "Problems" button in the status bar counts only errors and warnings and hides when there are none. Errors make DDL fail when run, warnings are worth fixing, and info is good to know. None of them blocks saving or exporting.
- **Rules**: no primary key, foreign key without an index, columns with the same name but different types, reserved words as names (tables, columns, indexes, sequences, triggers), empty physical name, empty type, tables with the same name, Korean letters or spaces in a physical name, relationship actions the database doesn't accept (for example ON UPDATE CASCADE on Oracle), UUID columns too short to hold one, and the earlier checks such as no columns and duplicate names. Empty description, empty logical name and unconnected table are off by default; turn them on in Settings › Design check.
- **Personal data check**: warns only about common cases, judged from the column name (physical and logical) and its type and length: a password column too short for a hash (bcrypt needs 60 characters; 32 or 40 matches MD5 or SHA-1), a resident registration number with a plain length (13 to 20) or a number type, a card or bank account number with a plain length or a number type, a card security code (CVC, CVV) column, and biometric data (fingerprint, face and so on) with no sign of encryption in the name or description. If a column's description says "encrypted" or "hash" (or the Korean word for encryption), resident registration, card, account and biometric checks skip it. The basis is Article 7 of Korea's personal information security standards and the OWASP password storage guidance. These are guesses from names, so check how the data is actually stored. Names with a word for a date, flag, count, type, code or ID, such as `PWD_CHG_DT`, are skipped. Passport, driver's license and alien registration numbers, and default values on secret columns, are info and off by default. Nothing is written to the file; the check runs each time. For a list of personal data columns, select those rows in the problem list (grouping by rule makes it easy) and right-click to copy them as Markdown or CSV (not an official form). Hide a finding that doesn't apply with "Ignore here". The two below are warnings but off by default; turn them on in Settings › Design check (`relio lint --enable` on the command line, `enable` of the AI connection's `lint`).
- **Encrypted column too short**: a column whose name or description says it is encrypted (`ENC`, `ENCRYPTED`, `CIPHER`, or the Korean words for encryption) but is too short or a number type for encrypted data. A block cipher mode such as AES-CBC pads to 16-byte blocks, so even short plain text becomes 16 bytes, 24 characters in Base64 (44 with the IV); a resident registration number is flagged below 24 characters and a card number below 44. Columns for the encryption key, method or target, hash columns, and text without a length or binary types are skipped. If it uses format-preserving encryption (FPE), hide the finding with "Ignore here".
- **Token or key stored as plain text**: a column that looks like a token, session key, API key or client secret but is shorter than 44 characters (a SHA-256 hash or AES with the IV, in Base64). Lengths 32 and 40 are skipped because they may be hashes, and card tokens, push, device, CSRF and page tokens, and expiry, type and ID columns are not checked.
- **Problem list**: toggle each severity, filter by name, and group by rule. Use the **Fix** button on an item (for example, create the FK index or match the type) or **Fix all** on a rule header; one undo reverts it. Select several rows with Ctrl or Shift and right-click to fix, ignore, or copy as Markdown or CSV. Info findings are folded into one line per rule; click it to expand. Right-click an object on the canvas to fix it from "Findings (n) ▸" at the bottom of the menu.
- **F8 / Shift+F8**: go to the next or previous finding.
- **Ignore**: "Ignore here" hides that finding, and "Turn off '…' for this file" turns that rule off for the file. Ignores are recorded per file in the app settings on this PC, and the `.erm` is not changed (the document is not marked as modified). Undo them from "Show ignored" in the problem list.
- **Tools › Settings › Design check**: turn each rule on or off and change its severity, and turn off suggestions while typing and relationship name matching (saved on this PC). Canvas marks are turned on and off from the View menu above. To turn the whole design check off for one file only, use **"Turn off the design check for this file"** in Model › Options › Options (ERMaster's "Turn off validation", saved in the file).
- **Notes where you type**: the table and column properties dialogs show a line under the field for an empty physical name, a table with the same name, Korean letters, spaces, reserved words and an empty type (nothing is blocked). The DDL dialog shows how many errors will make the DDL fail. In a new column dialog, notes for fields you have not touched wait until you type in that field or leave it once.
- **Suggestions while typing**: when you type a physical or logical name in the column properties dialog, candidates come from the word dictionary and the columns of other tables. The list opens above the field so it does not cover the fields below. Pick with ↓/↑ and accept with Enter or Tab to fill the name, type, length and logical name at once (Enter accepts only a row picked with ↓; hovering a row does not pick it, and clicking a row accepts it). Click "Undo fill" if it was the wrong one.
- **Relationship name matching**: with the 1:N relationship tool, clicking the parent table highlights child tables that have columns with matching names. If a new relationship leaves two columns with the same name, the button on the notice bar turns the existing column into the foreign key in one step.

## Merge (three-way merge)

When the same `.erm` was changed in two places, Relio merges by model object (tables, columns, relationships and their fields), not by line. Tables added on both sides merge without conflicts, and you only choose where the same field was changed differently. The result is always a valid `.erm`.

- **When another program (Git, an AI tool, etc.) changed the file**: click **Merge…** in the check before saving, or in the notice shown when you return to the window, to open a merge tab that combines your unsaved edits with the external changes.
- **Resolve a Git merge conflict**: File › Compare and merge › Resolve Git merge conflict…. An `.erm` that still has conflict markers (`<<<<<<<`) can be resolved right from the notice that appears when you open it. A notice bar appears at the top when you open a file in a conflicted state.
- **Merge with another branch**: choose a branch in File › Compare and merge › Merge with another branch version…. A file that shows traces of a line-based merge can be merged again with "Redo the merge at the model level" on the notice bar.
- **Merge tab**: opening a merge tab folds the outline and shows a list of conflict cards on the left and a one-line header (title · three version chips · conflicts left n / m with a progress bar · [Apply] · [Cancel] · ⋯). The three versions are named after where the merge came from. External changes: **Original file · Unsaved edits · External changes**; AI changes: **Before AI changes · Unsaved edits · AI changes**; Git conflicts and other branch versions: **Common base · Current · Incoming change** (for example main (Current) · feature/x (Incoming change)). Click a chip to show that version on the canvas, click it again to go back to the result. Each card says what changed and has two value buttons (**Current value** · **Incoming value**; for external and AI changes Edited value · External value · AI value). Items merged automatically and items to review are folded into one line each below (click to open the Automatic or Review tab). While conflicts are left, [Apply] is disabled and the tooltip says why. The ⋯ menu has Use Current value / Incoming value for all remaining conflicts, Copy list and Go to document tab (choosing for all remaining conflicts is undone in one step). Yellow dots in the minimap are conflicts left. If a document still has unresolved conflicts, a band "n conflicts · m merged automatically [Resolve in merge tab]" and a yellow glow on the conflicting tables lead you to the merge tab. Keys: ↑↓ move, 1 current value · 2 incoming value · 3 accept both, F8 / Shift+F8 next or previous conflict, Ctrl+Enter apply.
- **Apply**: when no conflicts remain, **Apply** puts the result into the document. The whole merge is undone with a single Ctrl+Z. After you resolve a Git conflict and save, the status bar reminds you to run `git add` — Relio never writes to the Git repository.
- Register the command-line `relio merge` as a Git merge driver to merge by model object automatically during `git merge` (see "Command line" below).

## DDL

- File › Export › DDL. Choose the database and version, and the preview updates immediately. Supported: PostgreSQL · MySQL · MariaDB · Oracle · SQL Server · Db2 · H2 · HSQLDB · SQLite · Informix · MS Access · standard SQL.
- Choose what to create (drop statements, tables, indexes, FKs, sequences, triggers, views, comments and so on), the environment, the encoding and the line ending. The settings are saved in the document and used next time.
- Syntax that the chosen version cannot run is removed or changed, with a warning. Warnings are also listed in the problem list.
- On a fresh database, drop statements can fail with "does not exist". Databases with an existence check syntax use it; for the others a note is added at the top.

## Export

- Choose the kind in File › Export. For image, Excel, HTML, test data, Java and DDL, the settings you choose are saved in the document (small "Saved in this file" mark at the bottom of the window; only the Java type and JPA choices stay on this PC). The word dictionary and translation dictionary exports don't remember their settings. When a file is created, a short notice appears at the bottom right; **Open folder** opens the folder in the file manager with that file selected (the same goes for Save as and saving an anonymized copy).
- **Excel**: 4 built-in templates (Korean table definition, English, Japanese, Chinese) and your own templates (`.xlsx`, or ERMaster `.xls`). The output is `.xlsx`. Register your templates in Tools › Settings › Excel template; you can also save a built-in template to a file and edit it.
- **HTML**: a static document you can read offline (diagram, tables, columns, indexes).
- **Image**: PNG · JPG · BMP · SVG, with margins and per-category images.
- **Word dictionary (CSV)**: the word dictionary as CSV (ERMaster's "Dictionary" export). **Translation dictionary**: pairs of physical and logical names (used to fill logical names when importing from a database).
- **Test data**: SQL (INSERT) · DBUnit XML. **Java**: class sources and Hibernate mappings, or the "JPA Entity" format (`@Entity` classes — package `jakarta` or `javax`, dates as `java.time` or `java.util.Date`, child list fields, foreign keys as value fields).
- **Print**: File › Page setup, File › Print (Ctrl+P). Check the page breaks in the preview, then send it to the system print dialog.

## Other formats

- **Export**: File › Export › DBML · Mermaid · Markdown document · Model JSON. Choose the scope (all, a category, or the tables selected on the canvas), the output file, the encoding, the line ending and the format options. For DBML, Mermaid and Markdown, "Copy to clipboard" lets you paste the result without a file.
- **DBML**: the text format used by dbdiagram.io and other tools. Column groups are written as TablePartial and notes as sticky notes.
- **Mermaid**: an `erDiagram` that GitHub, Notion and other tools render as a diagram. Logical names can be used as aliases, and each category can go to its own file.
- **Markdown document**: a schema document with a table of contents, a Mermaid diagram, and column, foreign key and index tables for each table. You can export only the tables or group them by category.
- **Model JSON**: the whole model as JSON, with a JSON Schema that describes it (command line `--print-schema`). Use it to integrate with other tools.
- The last settings of these exports are remembered per file in the app settings on this PC. The document (`.erm`) is not changed, so exporting does not mark it as changed (small "Saved on this PC" mark at the bottom of the window).
- **Import**: File › Import › From SQL, DBML, Mermaid or Markdown. Pick a file or paste text, and choose the format (detect automatically, SQL, DBML, Mermaid, Markdown) and the SQL dialect (PostgreSQL, MySQL/MariaDB, Oracle, SQL Server, standard SQL — detected automatically). Files with `CREATE TABLE` statements, such as `pg_dump`, `mysqldump`, SSMS scripts or Oracle DDL, are read as they are.
- **Import into**: a new document (a new untitled tab) or the current document (merge). When merging tables with the same name, choose overwrite, skip or add with a new name. The whole merge is one undo step.
- **Preview**: before anything is added, see how many tables, columns, relationships and indexes were found, and the warnings. After the import, the result window lists the warnings (line, column, message, skipped text); "Copy list" copies them, and they are also kept in the problem list.
- Drag an `.sql`, `.ddl`, `.dbml`, `.mmd` or `.md` file onto the window to open the import dialog with that file (nothing is added until you confirm).
- Safety: files up to 32 MB and pasted text up to 8 MB. The encoding is never guessed (for a file that is not UTF-8 and has no BOM, you are asked to choose one). Statements that cannot be read are skipped with a warning.

## Working with databases

- **Import**: File › Import › From DB: connect → choose schemas → choose objects → add to the document. When names already exist, choose skip, rename or overwrite. Logical names can be filled from translation dictionaries. The whole import is one undo step.
- **Export to DB**: File › Export to DB… (also on the toolbar). The SQL to run is shown first; on databases that support it, everything runs in one transaction and is rolled back if a statement fails.
- **Import from another file**: File › Import › From file: pick objects from another `.erm`.
- **Direct connection**: the drivers for PostgreSQL · MySQL · MariaDB · SQL Server · SQLite are built into the app, so nothing else needs to be installed.
- **Oracle**: download Oracle Instant Client (Basic or Basic Light) from the Oracle website, unzip it, and register that folder (the one with `oci.dll`) as "Oracle Instant Client folder" in Tools › Settings › DB connections. If none is registered, PATH is searched.
- **Db2 · Informix · MS Access**: install the database's ODBC driver and enter a DSN or driver name (as shown in the ODBC Data Source Administrator) in the connection dialog. Set the default driver name for each database in Tools › Settings › DB connections. To use a driver **file** (`.dll`) directly, register it there.
- **H2 · HSQLDB**: no direct connection. Export a DDL file and run it.
- **Passwords**: stored in the Windows Credential Manager by default (entries starting with `relio:`). You can also choose not to store them and be asked each time. To store them inside the `.erm` like ERMaster, turn it on per file (anyone you give the file to also gets the password). See and delete stored passwords in Tools › Settings › Password.
- **Security**: driver files, network paths (`\\server\…`) and DSN files specified in an `.erm` you received are not used. Enter the values you need directly in the connection dialog, or register them in Settings.

## Settings

Tools › Settings. Changes are saved immediately.

- **General**: display language (한국어 · English · 日本語 · 中文; empty means the system language; Japanese and Chinese only have the text translated up to 0.12.0, and newer text appears in English), theme (System, Light, Dark, Cherry blossom, Lavender, Catppuccin Mocha or Frost; node colors such as tables are drawn as in the Light theme for light themes; the dark themes (Catppuccin Mocha and Frost) keep the default dark canvas background; selection, connected lines, find results and the OK button use the theme color (Relio blue in Light and Dark); exports and printing always use light colors. On Windows 11, Cherry blossom, Lavender, Catppuccin Mocha and Frost also color the window title bar), canvas colors (Theme or Light; Light keeps the canvas light with a dark theme), automatic backup interval, reopening the last documents, and cleaning up per-file records.
- **Canvas display**: highlight (connection highlight, dim level, flashing, reduce motion).
- **AI**: whether AI changes go in right away or wait for your review, and keeping AI change history. Registering AI tools and their access is in Tools › Command line & AI connection.
- **Design check**: turn each rule on or off and set its severity; suggestions while typing and relationship name matching (canvas marks are in the View menu).
- **Global groups**: column groups shared by several files.
- **Translation dictionary**: the list and order of dictionaries used for database import.
- **Excel template**: save built-in templates to files, register your own templates.
- **DB connections**: rename or delete saved connections, the Oracle Instant Client folder, and the ODBC driver for each database.
- **Shortcuts**: view and change shortcuts. Keys used twice are flagged.
- **Password**: passwords in the secure store, and deleting them.
- **Storage** (also Tools › Storage…): the total space Relio uses on this PC and the size of each group (automatic backups, AI change requests, AI change history, diagnostic logs, display cache, other), with deleting per group. Backups of documents open now are never deleted by any button. If there are backups with edits that were never recovered, Relio lists them and asks first; the default button is **Delete, keep unrecovered**. The display cache is cleared on the next start; search history and window sizes stay. Older backups are removed automatically at start after 30 days (except backups of open documents and unrecovered edits; the newest backup of each document always stays, and removal starts 30 days after you first run this version). Copies taken right before a file was overwritten also count as older backups. Your `.erm` files are never touched. At the bottom, turn **Keep a diagnostic log** on or off.
- Settings are kept in `%APPDATA%\Relio`. They remain after uninstalling and reinstalling the app.

## Command line

The same executable (`relio`) exports, imports, compares, merges, checks and works with databases without a window. It fits well in build scripts and CI.

To run it as plain `relio`, turn on **"Use relio from the command line"** on the last page of the installer (off by default). It adds the install folder to your own user PATH only (no administrator rights needed), and uninstalling removes just that entry. It takes effect in newly opened terminals. If you left it off, or use the portable version, use **"Copy path"** in the Tools › Command line & AI connection window to copy the full path of the `relio.exe` you are running, already in quotes.

```
relio export ddl --input model.erm --output model.sql --db-version 17
relio export excel --input model.erm --output model.xlsx --template default_en
relio export dbml --input model.erm --output model.dbml
relio export mermaid --input model.erm --output - --category Sales
relio export json --input model.erm --output model.json --include images,history
relio export java --input model.erm --output-dir src --style jpa
relio import auto --input schema.sql --output schema.erm
relio diff old.erm new.erm --format markdown --output diff.md --exit-code
relio merge ancestor.erm yours.erm other.erm -o merged.erm --report -
relio lint model.erm --format markdown --fail-on error
relio rename model.erm --style snake --tables ORDERS
relio db test --db PostgreSQL --server localhost --database app --user dev --password-env PGPASSWORD
relio db import --db MySQL --database shop --user dev --output shop.erm
```

- **Export kinds**: `ddl` · `image` · `html` · `excel` · `testdata` · `dictionary` · `translation` · `java` · `dbml` · `mermaid` · `markdown` · `json`. Without options, the last export settings saved in the `.erm` are used.
- **Text format options**: `--category <name>` (only that category), `--line-feed crlf`, Mermaid `--split-categories` (one `<name>-<category>.mmd` per category), JSON `--include images,history` · `--exclude layout` · `--timestamp` · `--print-schema` (prints the JSON Schema), Java `--style jpa` with `--jpa-namespace javax` · `--jpa-legacy-date` · `--jpa-collections` · `--jpa-fk-as-value`.
- **Output path rules**: an existing output file is overwritten without asking, and a missing output folder is created. If the output path is the input `.erm` (or another open `.erm`), nothing is written and the command fails. Without `--output`, the path saved in the `.erm` is used only when it points inside the folder of the `.erm` — an absolute path outside it, another drive, a network path or `..` fails with a request to use `--output` (so an `.erm` from someone else cannot overwrite other files). If the extension does not match the kind, a warning is shown and the file is written.
- **Standard output**: `--output -` writes to standard output for the text kinds (`ddl` · `dictionary` · `translation` · `dbml` · `mermaid` · `markdown` · `json`).
- **`--encoding`**: UTF-8 (default) · UTF-8 BOM · UTF-16LE · UTF-16BE · EUC-KR · CP949 (MS949) · Shift_JIS · GBK. An unknown name is an error (it is never silently replaced by UTF-8).
- **`relio import <format>`**: the format is `auto` · `ddl` · `dbml` · `mermaid` · `markdown`; `--input` is a file or `-` (standard input); `--output` is a new `.erm` (an existing one is overwritten only with `--force`). Also `--dialect` (SQL dialect) · `--db` (database of the new document) · `--comment auto|description|logical` · `--name-case asis|db` · `--encoding` · `--strict` (nothing is created if there are warnings). Warnings go to standard error as `<input>:<line>:<column>: warning: <message>`.
- **`relio diff`**: `relio diff A.erm B.erm`, `relio diff --rev REV file.erm` (that version in the Git repository ↔ the disk), `relio diff --rev REV1 --rev REV2 file.erm`. `--format markdown|json|csv|sql` (sql = migration SQL that changes a database from A's structure to B's — same as Export ▾ › Generate migration SQL in the compare view), `--group-by table|kind` (group Markdown by table or by type, default table), `--output` (`-` for standard output), `--include structure,docs,layout,settings`, `--lang`, `--exit-code` (4 when there are differences). Nothing is written to the repository and no network is used. It works as a Git diff tool: `git difftool -x "relio diff" -- model.erm`.
- **`relio merge`**: `relio merge ancestor.erm yours.erm other.erm -o result.erm` — the common base, the current file and the incoming file, in the order Git passes them to a merge driver. The result never contains conflict markers (always a valid `.erm`); when conflicts remain, the value from `--on-conflict ours|theirs` (default `ours`) is used and the command ends with exit code 5. Also `--keep-numbers ours|theirs` (the side whose numbers are kept), `--report <path|->` · `--report-format markdown|json` (report of conflicts and automatic items), `--label-base` · `--label-ours` · `--label-theirs` (labels), `--no-sort` (turn off sorted saving) and `--lang`. `-o` may be the same path as the current file. Nothing is written to the repository.
- **Git merge driver**: add one line to `.gitattributes` in the repository and register the driver in the Git configuration, and `git merge` and `git rebase` merge `.erm` files by model object. When conflicts remain (exit code 5), Git leaves the file conflicted; open it in Relio and finish with File › Compare and merge › Resolve Git merge conflict…. If you did not turn on "Use relio from the command line" during setup, `relio` is not on the PATH, so on Windows write the full path of `relio.exe` with `/` and wrap it in quotes (the first example below; copy it with "Copy path" in the Tools › Command line & AI connection window and change `\` to `/`). Also put `text eol=lf` in `.gitattributes` so line endings inside commits are always LF. In teams that mix ERMaster (CRLF) and Relio (LF), every merge and save would otherwise show the whole file as changed because of line endings. `--label-base %S` labels the common base with its name instead of Git's temporary file name in the report. The driver is Git configuration and does not travel with the repository, so **everyone who merges, including teammates who use ERMaster**, must register it on their own PC (without it, `git merge` merges by line and leaves conflict markers). **Caution**: if the driver is registered but Git cannot find it (wrong path, shown by a line such as `relio: command not found` in the output), Git marks the file conflicted but **leaves only the current file, with no conflict markers**. Running `git add` as is would drop the incoming file's changes, so after registering, check that the path from `git config --get merge.relio.driver` prints a version with `"…/relio.exe" --version`, and that `git check-attr merge -- model.erm` shows `merge: relio`.

```
# .gitattributes
*.erm text eol=lf merge=relio

git config merge.relio.name "Relio model merge"

# Windows (Git Bash) — full path of the installed relio.exe
git config merge.relio.driver '"C:/Users/<user>/AppData/Local/Relio/relio.exe" merge %O %A %B -o %A --label-base %S --label-ours %X --label-theirs %Y'

# when relio is on the PATH
git config merge.relio.driver "relio merge %O %A %B -o %A --label-base %S --label-ours %X --label-theirs %Y"
```

- **`relio lint`**: `relio lint model.erm`. `--format text|markdown|json`, `--output` (default `-`, standard output), `--fail-on error|warning|info|none` (exit code 6 when there are findings at or above this severity; default warning), `--disable` and `--only` (comma-separated rule IDs, for example `pk-missing`, `fk-no-index`, `reserved-word`, `privacy-password`), `--enable` (turn on rules that are off by default, for example `description-empty`, `logical-name-empty`, `isolated-table`, `privacy-encrypted-length`, `privacy-token-plain`), `--db-version` and `--lang`. Ignores made in the app are not applied, so the result is the same on every PC; turn rules off with `--disable`. `relio export ddl` also prints one line to standard error when there are errors that will make the DDL fail.
- **`relio rename`**: `relio rename model.erm`. Renames physical names in bulk with the same calculation as Model › Rename physical names. `--style upper-snake|snake|camel|pascal|upper|lower` (default upper-snake), `--from-logical` (rebuild from logical names using the file's word dictionary), `--tables` (comma-separated table and view names; default all), `--names all|tables|columns`, `--format text|markdown|json`, `--output`, `--db-product` and `--db-version` (the target database and version for reserved words and name length limits; default: the file's database and its lowest version), `--no-sort` (turn off sorted saving) and `--lang`. **It only previews by default**: it shows the changes and the words missing from the dictionary and leaves the file as it is. To change the file, pass `--write` (save to that file) or `--write-to new.erm` (the original stays as it is; an existing file is overwritten only with `--force`). A result that would break references when saved is not written. Blocked rows (duplicate names, reserved words, words not in the dictionary and so on) are skipped. There is no undo on the command line, so keep a way back such as Git. Edit the word dictionary in the app.
- **`relio db`**: `test` (connection test) · `export` (export to a database) · `import` (import from a database) · `roundtrip` (round-trip test). Pass the password with `--password-env <environment variable>`.
- See the options with `relio --help`, `relio export <kind> --help`, `relio import --help`, `relio diff --help`, `relio merge --help`, `relio lint --help`, `relio rename --help`, `relio db <command> --help` and `relio mcp --help`. Output follows the app language; set `RELIO_LANG` (ko · en · ja · zh) to change it.

| Exit code | Meaning |
|---|---|
| 0 | Success (including warnings); with `diff --exit-code`, no differences |
| 1 | Input or option error (import: no tables found, or warnings with `--strict`) |
| 2 | Output write failure (import: an existing `.erm` without `--force`) |
| 3 | Cannot convert to this database |
| 4 | Differences found (`db roundtrip`, `diff --exit-code`) |
| 5 | Merge conflicts remain (`merge`) |
| 6 | Findings at or above the `--fail-on` level (`lint`) |

## AI tool connection (MCP)

Let **your own AI tool** — Claude Code, Codex, Gemini CLI and others — read Relio models, draft new models from requirement documents, and change open models. Changes from the AI **appear right away in the Relio window** (not saved yet); the file changes only when you save. Relio itself has no AI, no network access, no sign-in and no Relio server.

**Registering by AI tool (once)**: Relio is an MCP server that runs over standard input/output (stdio), `relio mcp`, so any AI tool that uses MCP can connect.

| AI tool | Register (once, in a terminal) | Check | Remove |
|---|---|---|---|
| Claude Code | `claude mcp add --scope user relio -- relio mcp` | `claude mcp list` | `claude mcp remove relio --scope user` |
| Codex | `codex mcp add relio -- relio mcp` (no scope to choose; used in every folder on this PC) | `codex mcp list` | `codex mcp remove relio` |
| Gemini CLI | the `relio` entry below under `mcpServers` in `settings.json` (`~/.gemini/settings.json` for every folder, `.gemini/settings.json` for this project folder only). Newer versions also take `gemini mcp add`. | `/mcp` inside Gemini | delete that entry |
| Other tools (Claude Desktop, Cursor and others) | an entry for the stdio command `relio mcp` under `mcpServers` in that tool's settings file (shape below; see that tool's docs for where the file is) | that tool's docs | delete that entry |

Command shapes can differ between versions of an AI tool — check that tool's help (`--help`). The first time, your AI tool may ask whether it may use Relio's tools.

**Getting started**

1. **Register (once)**: before starting your AI tool, paste the registration line below in a terminal. For Claude Code, registering with `--scope user` makes it available whichever folder you start the AI tool in. If the check command in the table above shows `relio`, you are done. If `relio` is not on your PATH (you did not turn on "Use relio from the command line" when installing, or you use the portable version), put the full path from **"Copy path"** in the Tools › Command line & AI connection window in place of `relio`, quotes included (`relio mcp --help` also shows the registration line for that executable when it is not on your PATH).
2. **Start your AI tool again**: only a newly started AI tool sees the registration (run it in your model folder, such as `claude`, `codex` or `gemini`). If you turned on "Use relio from the command line" after installing, also restart any terminal, Claude Desktop or Cursor that was already running, so it can find `relio`.
3. **First request, inside the AI tool**: for example, "Use Relio to explain the tables in shop.erm", "Read the requirement documents in this folder, draft an ERD and open it in Relio", or "Add audit columns to the selected table". You usually do not have to mention Relio: for `.erm`, table, column or index requests the AI tool uses Relio's tools. In Claude Code the suggested prompts also show up as slash commands such as `/mcp__relio__explain_model`.

```
# Claude Code (in a terminal — the folder you start the AI tool in is the folder the AI can see)
claude mcp add --scope user relio -- relio mcp
claude mcp add --scope user relio -- "C:\Users\<user>\AppData\Local\Relio\relio.exe" mcp --root "C:\work\models" --anonymize
claude mcp list

# Claude Desktop (claude_desktop_config.json) · Cursor (.cursor/mcp.json) — same shape, --root required
{ "mcpServers": { "relio": { "command": "C:\\Users\\<user>\\AppData\\Local\\Relio\\relio.exe", "args": ["mcp", "--root", "C:\\work\\models"] } } }

# Codex (in a terminal, no scope)
codex mcp add relio -- relio mcp
codex mcp list

# Gemini CLI (settings.json) · other tools (when relio is on your PATH)
{ "mcpServers": { "relio": { "command": "relio", "args": ["mcp"] } } }
```

- **Claude Desktop · Cursor**: these apps start `relio mcp` somewhere other than your model folder, so **always give your model folder with `--root`**. Inside JSON, write each `\` twice (`\\`). "Copy path" in the Command line & AI connection window copies the path with quotes, so for JSON leave out the outer quotes and change `\` to `\\`.
- **Options**: `--root <folder>` (a folder the AI can see; repeat for more; without it, the current folder the AI tool started in), `--anonymize` (answers only with a model whose table, column and other names are replaced with numbers such as `T1` and `C1` and whose descriptions, notes and default values are empty; types, lengths, keys, relationship structure and file names are still sent, and there are no write tools), `--read-only` (removes the write tools `create_draft` and `propose_change`; what the AI reads is still sent). Run `relio mcp --help` for registration examples. Instead of typing the options, choose **Read and change (default) · Read-only · Hide names** under **Access for new registrations** in the Command line & AI connection window, and the registration line shown there ends with `--read-only` or `--anonymize` (saved on this PC; the line in "Open in AI tool" follows it too). AI tools you already registered keep their old setting: to change it, remove the registration, register again with the new line, and restart the AI tool.
- **Connection scope (Claude Code)**: the scope decides **in which folders Relio is connected when you start your AI tool**. Codex has no scope and connects in every folder on this PC; Gemini CLI connects according to where its settings file is (your user folder or the project folder). It does not change what Relio can read (see "Files the AI can see" below). Choose it and copy the line in Tools › **Command line & AI connection…**.

  | Scope | Meaning | Registration line |
  |---|---|---|
  | In every folder `user` (default) | Relio is connected wherever you start your AI tool. | `claude mcp add --scope user relio -- relio mcp` |
  | Only in this project folder `local` | Paste the line in a terminal opened in that folder. | `claude mcp add --scope local relio -- relio mcp` |
  | With your team `project` | Creates `.mcp.json` in that folder; commit it and teammates are connected too. Each teammate must install Relio and turn on the command line (relio), and Claude Code asks for permission the first time. Always uses `relio mcp` because install paths differ. | `claude mcp add --scope project relio -- relio mcp` |

- **Removing the registration**: run `claude mcp remove relio --scope user` for the scope you chose (`--scope local` or `--scope project` in that folder) and check with `claude mcp list`. For Codex run `codex mcp remove relio`; for tools registered in a settings file, delete the `relio` entry there. This leaves the Relio app and your files as they are.
- **Files the AI can see**: ① **`.erm` files open in Relio** — the AI can read and change them whichever folder you start the AI tool in. Only that file is open to the AI: not other files in its folder, and no new files next to it. Closing it in Relio removes it. ② the folder you started the AI tool in (and the `.erm` files under it) ③ folders added with `--root`. `list_models` shows where each file comes from (open in Relio or folder).
- **Folders that are refused**: the top of a drive (`C:\`), the top of your home folder and the folders above it (`C:\Users`), the Windows folder, Program Files, Program Files (x86) and ProgramData and everything in them, and network folders (UNC paths and mapped network drives). If you give one of these with `--root`, or start the AI tool in one, that folder is not allowed. **If you start the AI tool in your home folder, it connects and sees only the files open in Relio** — to use a whole folder, start it again from the project folder that contains your `.erm` files, or register with `--root <folder>`.
- **Read tools**: `list_models` (`.erm` files in the folders the AI can read and files open in Relio) · `model_summary` (database, counts, categories, table list, design check counts) · `list_tables` (tables and views) · `get_table` (all columns, indexes and relationships) · `find` (search names and descriptions, Korean initial consonants included) · `related` (tables linked by relationships, up to depth 3) · `lint` (design check) · `export_ddl` (DDL text) · `diff` (compare with another file or a Git version) · `get_selection` (the tables selected in the Relio window — just say "the selected table").
- **Window and write tools**: `open_in_relio` (open in the Relio window and highlight a table) · `create_draft` (a **new** `.erm` draft from DBML, Mermaid or SQL, opened in Relio — never overwrites an existing file; DBML whose first line is `// Relio DBML v1` also carries logical names and descriptions) · `propose_change` (change an open model). Suggested prompts: `explain_model` · `review_ddl` · `change_impact` · `draft_from_requirements` (a draft from requirement documents). The AI tool does not create files outside the folders it may use — started in your home folder, it asks which project folder to use.
- **AI changes apply right away**: changes from `propose_change` go **straight into the open document** in the Relio window (Relio opens the file, or starts, if needed). One undo takes it back, the changed tables are briefly highlighted (added columns get a green bar and "+", changed columns a small dot), and a notice "AI changed ORDERS and 2 more [Undo] [Show changes]" appears. The document is marked unsaved, so **the file changes only when you save**. If you have unsaved edits that overlap the AI change, it opens in a merge tab "Merge: <file> — AI changes" where you pick and [Apply] (Relio waits while you are editing a cell, dragging or in a dialog; after 10 seconds it uses a merge tab). Choose "Review first" in Settings › AI to always open a merge tab. The AI gets only the outcome, such as "applied (not saved)" or "needs review". Copies of AI changes are kept in the settings folder (`%APPDATA%\Relio\mcp\proposals`). Relio removes the model copies (two per change), oldest first, once they pass 300 MB or 50 changes in total or are older than 7 days, and keeps the small records (`.json`) for 30 days. Copies used by an open merge tab or still being processed are kept, and your own `.erm` files are never touched. An **AI change log** is kept in `%APPDATA%\Relio\mcp\history` in the settings folder, one file per month, for 90 days (5 MB in total): when, which tables of which file, and the outcome (applied, merge tab, undone) — no column definitions or DDL, and it is never sent anywhere.
- **Reviewing AI changes**: **[AI change history]** in an AI notification or the notification history, View › Panels › **AI change history**, or the link at the end of the top line of the Command line & AI connection window opens the **AI changes** tab in the right panel (closed at first). Each AI change is one row (newest first). Click a row to expand the before and after values of its tables and columns (a table the AI deleted shows its name with "Removed"); the change marks on the canvas stay instead of fading. Pick another row, press Esc, or close the panel to clear them. [Undo] appears only on the most recent change made since you started Relio, and columns you changed again afterwards show "Differs now". The before and after values (column names, types, defaults and descriptions, no actual data) are kept in the settings folder `%APPDATA%\Relio\mcp\history\detail` for 90 days (20 MB in total, oldest removed first), so you can still see them after restarting. Turn off **"Keep AI change history"** in Settings › AI to stop keeping new before and after values. The change list (file path, table names, the AI's description) and values already kept stay; you can delete them in Settings › Storage.
- **The AI tool's own editing**: apart from Relio, your AI tool can edit `.erm` files directly with its own file editing features. Keep your model folder in Git or keep a backup.
- **Live updates in the open window**: while an AI tool is connected, **"AI connected"** shows at the right of the status bar (**"AI connected · Names hidden"** when it was connected with Hide names, **"AI connected · Read-only"** with Read-only; hover for a one-line explanation. It covers every AI connection on this PC, so every Relio window shows the same; with several connections it is added only when all of them, idle ones included, use that mode, and the tooltip shows the counts when modes are mixed), and a notice appears once the first time (after you close the What's new window, if it is open). When the AI tool exits (even if it crashes), the indicator soon goes away. If another program changes an open file while the AI is connected — including changes by programs other than the AI tool — and you have no unsaved edits, Relio reloads it without asking, highlights the changed tables for 3 seconds and shows a line such as "Reloaded the file after an external change: ORDERS and 2 more" (it does not tell whether the AI tool or another program made the change) as a notification (**[Show changes]** goes to the table; it stays in the notification history, with the file name, after it disappears). If you have unsaved edits, it asks with [Merge…] as before.
- **Open in AI tool**: **"Open in AI tool…"** at the top of the Tools menu (also on the document tab's right-click menu) only opens a terminal (Windows Terminal, or PowerShell if it is missing) in the folder of that `.erm` (it never runs a command for you) and shows the steps in order with [Copy] buttons: ① the registration line to paste in the terminal (first time only, already on the clipboard), ② start the AI tool (`claude`), ③ your first request inside the AI tool. If the terminal cannot be opened, it shows the folder path so you can open a terminal there yourself. The registration line follows the scope chosen in the Command line & AI connection window.
- **Command line & AI connection window**: Tools › **Command line & AI connection…** (or click the AI chip in the status bar) shows the connection status. The **AI connection** tab has the access for new registrations (Read and change · Read-only · Hide names) and the registration scope with the lines to register and remove Relio; the **Command line** tab has the command-line path and whether relio is available from the command line. If it is off, run the installer again and select the third box on its last page, "Use relio from the command line". For the portable (zip) version, add its folder to PATH yourself.
- **Safety**: model contents the AI reads (table and column names and descriptions) are **sent to your AI service**. For company models, choose **Hide names** (`--anonymize`) in the Command line & AI connection window to hide names and descriptions in what Relio gives the AI, and narrow the folders with `--root` (**Read-only** `--read-only` only blocks writing, not sending). If the AI tool reads the .erm file directly, names are not hidden. The status bar chip's "· Names hidden" tells you whether the current connection hides them. The chip sees only the connections that Relio windows on this PC know about; an MCP started with a different settings folder (for example, run inside another app) does not show. Relio writes only new draft files and `mcp\` in the settings folder.
- **Passing a file or location**: copy with **"Copy current file path"** in the Tools menu ("Copy path" on the document tab's right-click menu does the same) or **"Copy location for AI"** on a table's right-click menu (`ORDERS table in "C:\…\shop.erm"`) and paste it into your AI tool. With several models and no file named, the AI asks first.
- **Limits**: the AI reads saved files (it does not see what you have not saved in the window yet — that is why overlaps go to a merge tab). To change the style of physical names in bulk or rebuild them from logical names, the AI uses `rename_physical` (the same calculation as Model › Rename physical names). It first shows the list of changes and, once you agree, applies them to the open document as above (3 or more names wait for your confirmation in the Relio window). Reserved words and name lengths are checked for the lowest version of the file's database, so tell the AI the target database and version if yours differs. On a Read-only or Hide names connection it only shows the list and changes nothing. Otherwise, when the AI renames a single table or column it may apply as a delete plus an add.

## Where your data is stored

| What | Where |
|---|---|
| Models | The `.erm` files you save |
| App settings · connection list · recent files · per-file records (DDL target version, text export settings and so on) | `%APPDATA%\Relio` |
| Automatic backups (latest 10 per file, 30 days) | `%APPDATA%\Relio\backup` |
| Database passwords | Windows Credential Manager (entries starting with `relio:`), or inside the `.erm` if turned on per file |

Apart from checking for and downloading new versions (only when you turn it on or check yourself), Relio never connects to the internet on its own, and never sends usage data, error reports or file contents anywhere. The update check only downloads version information from the public releases page and sends nothing.

## Installing and uninstalling

- **Install**: run the installer (`Relio_<version>_x64-setup.exe`). It installs for the current user only, without administrator rights. On the last page of setup you choose whether to add a desktop shortcut and whether to "Use relio from the command line" (adds the install folder to your user PATH, off by default); reinstalls and updates keep those choices. The portable version (`Relio_<version>_x64_portable.zip`), which needs no installation, uses the same settings folder.
- **Supported**: Windows 10 · 11 (64-bit). Microsoft Edge WebView2, which Relio uses to display its interface, is built into Windows 10 and 11.
- **Update**: turn on "Check for new versions automatically (once a day)" in Tools › Settings › General to be told when a new version is out, or use Help › Check for updates… at any time. When a new version is available, "Install now" downloads and installs it inside Relio and reopens it (only if the downloaded file's signature is valid). The portable version is not installed automatically; download the new zip and replace it. You can also run a new installer yourself; it installs over the old version and keeps your settings.
- **Uninstall**: remove Relio in Windows Settings › Apps. Settings, connection list and backups (`%APPDATA%\Relio`) remain and are used again if you reinstall.
- **Remove everything**: after uninstalling, delete the `%APPDATA%\Relio` folder and the Windows Credential Manager entries starting with `relio:` (you can also delete them first in Tools › Settings › Password).

## Troubleshooting

- **A file does not open**: the error shows the line and column. Files with an abnormal structure, such as extremely deep nesting, are refused for safety. If a file was repaired while opening, review the repairs.
- **Another program (Git, an AI tool, etc.) changed the file**: when you return to the window, Relio asks whether to reload. If you have unsaved edits, choose between **Merge…** (combine your unsaved edits with the external changes by model object), "Reload (discard unsaved edits)" and "Keep unsaved edits". If you are typing (a name, for example), Relio waits until you finish before asking or reloading. If an input box or dialog stays open for more than 30 seconds, it shows a notice and a yellow dot on the tab instead.
- **Relio says the file you are saving cannot be read**: Relio could not check whether the file changed, so it did not save. Your edits are still here. Check whether another program is using the file, the network or cloud connection, and your permission to read it. Then save again, or choose **Save as…**.
- **A file does not open after a Git merge**: if it still has conflict markers (`<<<<<<<`), the notice takes you straight to resolving the Git merge conflict. For a file broken by a line-based "accept both", the repairs show which table and column were affected, and "Redo the merge at the model level" merges it again.
- **Relio stopped unexpectedly**: when you start it again, it offers to recover from the automatic backup. Backups are also in the `backup` folder of the settings folder. The `.base` file next to a backup is the original file from when the backup was made. After recovery, Relio uses it to check whether the original file changed before saving and to merge external changes. This file can stay after you close the document. It is cleaned up the next time a file with the same name is backed up, so until then one may remain for each file name. This file holds the same content as the original file, so if the original must not leave your company (for example, a company design file), handle the backups in the settings folder the same way.
- **Relio says a file already exists at this location**: the recovered backup has no original file to compare with (for example, it was made by an earlier version), so Relio cannot tell whether the current file has changed. External changes cannot be merged. Check the differences, then overwrite the file or choose **Save as…**.
- **Cannot connect to a database**: check the server, port, database name and firewall. For servers with a self-signed certificate, turn on "Trust server certificate (self-signed)" in the connection dialog. For Oracle, check the Instant Client folder; for Db2 · Informix · MS Access, check that the ODBC driver is installed.
- **"For security, … are not used"**: a driver file, network path or DSN file written in the document was blocked. If you trust the value, register it in Settings or enter it directly in the connection dialog.
- **Windows warning when running the installer**: the Relio installer (`Relio_<version>_x64-setup.exe`) is not code-signed yet, so the first run may show a "Windows protected your PC" window. Check that the file came from where you expected, then click **More info → Run anyway**. If your company PC blocks unsigned programs, ask your IT administrator.
- **Screen text is in the wrong language**: choose the display language in Tools › Settings › General.
- **Diagnostic log**: Relio keeps diagnostic information such as errors and start-up time only in the `logs` folder of its settings folder on this PC (last 7 days, 5 MB in total). It is never sent over the internet and contains no file contents, table names, paths or user names. In Help › Report a problem, use "Open diagnostic log folder" to see the files or "Copy recent log" to copy the last 200 lines and paste them into your report — it helps find the cause quickly. If Relio closed unexpectedly, it tells you once the next time it starts. To stop it, turn off "Keep a diagnostic log" at the bottom of Tools › Settings › Storage, and remove existing files with Delete on the Diagnostic logs row of the same page.
- **To report a problem**: Help › Report a problem opens a report form with the version filled in, or copies its content. If you worry about company files, attach a copy made with "Save copy with hidden names…" in that dialog, which removes names and descriptions.

## Differences from ERMaster

- Runs on its own without Eclipse. Files stay compatible: files saved in Relio open in ERMaster too.
- Known ERMaster problems are fixed. For example: saving and reopening files with views or self-referencing relationships, DDL syntax that failed on some databases, quotes and empty values in test data SQL, objects from other databases mixed into a MySQL import, and the translation dictionary changing letter case.
- Excel output is `.xlsx` (ERMaster `.xls` templates still work).
- Database passwords are stored in the Windows Credential Manager by default, not in the `.erm`.
- The interface is in Korean and English. Japanese and Chinese are partial; untranslated text appears in English. You can choose light, dark, Cherry blossom, Lavender, Catppuccin Mocha or Frost themes.
- Git merge conflicts are resolved by model object (`relio merge` also works as a Git merge driver), and there are design checks, suggestions while typing and find bar highlights.
- You can export to DBML, Mermaid, Markdown and model JSON, and import from SQL (`CREATE TABLE`), DBML, Mermaid and Markdown.
- Usage data, error reports and file contents are never sent anywhere. Apart from checking for and downloading new versions (only when you turn it on or check yourself), every feature works without the internet.
