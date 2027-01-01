<p align="center"><img src="assets/dachshund-dark-square.svg" width="96" alt="Relio"></p>

# Relio

[한국어](README.md) · **English**

**A modern, lightweight ERD modeling tool.**
Open ERMaster `.erm` files as they are, catch design problems as you draw, and generate DDL for 12 databases. No Eclipse needed. Ask your own AI tool for a change and see it right in the window.

**[Download (Windows · macOS beta)](../../releases/latest)** · **[Relio website ↗](https://relio.matstudio.dev/en/)** · [Quick start ↗](https://relio.matstudio.dev/en/quick/start) · [User guide](manual/en.md)

<p align="center"><img src="assets/screens/demo-edit.gif" width="860" alt="Drawing tables, naming them, connecting a relationship that adds a foreign key column, then opening the DDL preview"></p>

<p align="center"><sub>Draw a table → rename in place → connect a relationship (foreign key added) → DDL preview (the animations show the Korean interface)</sub></p>

<table>
<tr>
<td width="50%" valign="top"><a href="assets/screens/check-ask-en.png"><img src="assets/screens/check-ask-en.png" alt="The problem list with a money column in a floating-point type expanded, and Copy prompt for AI with all of these on the rule header"></a><br><b>Design check</b>: finds mistakes as you draw and copies a fix prompt for your AI tool</td>
<td width="50%" valign="top"><a href="assets/screens/ai-review-en.png"><img src="assets/screens/ai-review-en.png" alt="Reviewing an AI change in the merge tab first and choosing which conflicting value to take"></a><br><b>Preview AI changes</b>: look first, then choose what goes in</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="assets/screens/compare-en.png"><img src="assets/screens/compare-en.png" alt="The compare view of two models with Generate migration SQL open, showing ALTER statements for only what changed"></a><br><b>Only what changed</b>: get the ALTER for the differences, with unclear ones left for you to review</td>
<td width="50%" valign="top"><a href="assets/screens/lines-en.png"><img src="assets/screens/lines-en.png" alt="The same model's connection lines before tidying (left) and after making all connection lines right-angled (right)"></a><br><b>Tidy connection lines</b>: right-angled in one go, tables stay put</td>
</tr>
</table>

> Please try it and [tell us what you find](#report-a-problem--suggest-an-idea). See [CHANGELOG.md](CHANGELOG.md) for changes in each version (Korean). The installed version gets newer versions from inside Relio.

## Work with your AI tool

<p align="center"><img src="assets/screens/ai-work-en.gif" width="860" alt="While the connected AI reads the model, the canvas edge glows and "AI working" appears; then the change is applied with the changed tables and columns highlighted, and AI change history in the notice shows the before and after values"></p>

Ask your own AI tool (Claude Code, for example) in plain words, and it reads and changes your Relio model. The changes show up right away in the Relio window, with the changed tables highlighted. One Ctrl+Z (⌘Z on a Mac) takes them back, and the file changes only when you save.

<p align="center"><img src="assets/screens/ai-en.png" width="860" alt="The AI changes tab on the right, with an AI change expanded to show before and after values, and the added and changed columns marked on the canvas"></p>

- "Find where the order tables need an index"
- "Find columns that have no comment"
- "Add a payment table"

You usually don't have to say "Relio". Hand it a requirements document and it drafts an ERD and opens it in Relio.

Register once to connect. Paste the line below in a terminal, or copy it from **Tools › Command line & AI connection** in Relio.

```
claude mcp add --scope user relio -- relio mcp
```

- **See what the AI changed, even later.** Open View › Panels › AI change history: each AI change is one row in the AI changes tab of the right panel, and clicking it shows the before and after values. The most recent change can be undone right there.
- **It waits while you type.** While you are editing a cell or dragging, an AI change waits until you stop. If that goes on for a while, it goes to a merge tab where you pick what goes in.
- **Changes from other programs are not called AI changes.** When something like git pull changes the file, Relio says "Reloaded the file after an external change" instead.
- To look before anything is applied, choose "Review first" in **Settings › AI**. You also pick what goes in when a change overlaps your unsaved edits.
- The connection to Relio stays on your PC, and Relio uses no network and no sign-in for it. However, **what the AI reads (table and column names and descriptions) is sent to your AI service.** For company models, register with the access mode set to "Hide names" in **Tools › Command line & AI connection**. Relio then hides names and descriptions in what it passes to the AI, and the AI cannot change the model. "Read-only" only blocks changes.
- Your AI tool can also edit files directly with its own editing features, so keep a backup of important models.

For other AI tools and all options, see the [user guide](manual/en.md#ai-tool-connection-mcp).

**An AI chat works too, with no connection.** Paste the answer from an AI chat such as ChatGPT into **Edit › Paste AI answer…**: Relio picks out the SQL and compares it with your model. A short plain-language summary of what changes comes first (risky changes, such as a column being dropped, at the top), and you apply only what you pick. To ask, right-click a table › **Copy prompt for AI**: it copies the SQL of the selected tables and the names of the tables linked to them, ready to paste into the chat.

## Your ERMaster files, as they are

Open `.erm` files without Eclipse and save them in the same format. Teammates still on ERMaster can keep working on the same files, and opening and saving alone causes no diffs.

## Catches problems while you draw

<p align="center"><img src="assets/screens/check.gif" width="860" alt="A table named with a reserved word gets an error mark and a count in the status bar, then a collapsed info group in the problem list is expanded and a missing foreign key index is created with its Fix button"></p>

No primary key, a foreign key without an index, reserved words and more are checked after every edit. Fix a problem with one button in the problem list, or ignore it. Nothing is blocked, and ignores are recorded on this PC, not in the `.erm`.

It also catches money kept in a floating-point type (float, double) and dates kept as text. **Copy prompt for AI** copies a short note with where and how to fix it, ready to paste into your AI tool.

Columns that should not be kept in plain text, such as passwords, resident registration numbers and card numbers, are flagged too, guessed from names and lengths. **Rename physical names** previews and changes the naming style of physical names (UPPER_SNAKE, camelCase and so on) in one go.

Load a public data standard (word, term and domain CSV files) in **Settings › Design check › Load standard…** and it also finds words not in the standard, forbidden words, synonyms to replace and terms with a different type. The same word is grouped into one row with a count.

## 12 databases, version-aware

<p align="center"><img src="assets/screens/ddl-preview.png" width="860" alt="The DDL export dialog with a PostgreSQL 17 preview"></p>

Pick the target database and version and the DDL preview updates right away. You can import a model from a database and export straight to one.

For a database already in use, apply **only what changed**. Compare two models, or compare a model with the real database in **File › Compare and merge › Compare with database…**, and get migration SQL (ALTER). When it isn't clear whether something was renamed or removed, Relio leaves it for you to review instead of dropping it. Relio never runs this SQL: read it, then run it yourself.

If the database has no foreign keys, **Model › Find likely relationships…** shows columns that match by name and type, with the reason, and creates relationships only for the ones you pick.

<details>
<summary><b>More that makes drawing easier</b>: column suggestions, find, connection highlighting, neighbor view</summary>

**Type a column name and get the columns you already use.** Accepting one fills the name, type and length at once.

<p align="center"><img src="assets/screens/suggest.gif" width="860" alt="Typing PUB in the column dialog lists PUBLISHED_ON and PUBLISHER_ID above the field; accepting one with Down and Enter fills the name and type at once"></p>

**Ctrl+F (⌘F on a Mac) highlights every match, and finds Korean names by their initial consonants.**

<p align="center"><img src="assets/screens/find.gif" width="860" alt="Typing initial consonants in the find bar highlights every order table and dims the rest; Enter moves between results"></p>

**Hover to highlight only the connected lines, tables and columns.**

<p align="center"><img src="assets/screens/hover.gif" width="860" alt="Hovering over a table and a foreign key column highlights the connected lines, tables and referenced column, with a tooltip"></p>

**In a big model, Neighbor view (Ctrl+Shift+F, or ⇧⌘F on a Mac) keeps only the selected table and the tables linked to it sharp.** Press it again to widen by one step.

<p align="center"><img src="assets/screens/focus-en.png" width="860" alt="The Book table selected with Neighbor view on: only linked tables are sharp, the rest fade, and the status bar shows the Neighbor view step 1 chip"></p>

</details>

<sub>The "online bookstore" model is a made-up example.</sub>

## Everything you expect, built in

| | Feature |
|---|---|
| ✅ | **ER diagrams**: tables, views, relationships (1:N, N:M, self-referencing), notes, categories (view several together), word dictionary, column groups |
| ✅ | **DDL for 12 databases**: PostgreSQL, MySQL, MariaDB, Oracle, SQL Server, Db2, H2, HSQLDB, SQLite, Informix, MS Access, standard SQL, with version-specific syntax |
| ✅ | **Live databases**: import from and export to a database (drivers built in for PostgreSQL, MySQL, MariaDB, SQL Server and SQLite), compare a model with a real database, find likely relationships in databases without foreign keys |
| ✅ | **Documents**: Excel table definitions (ERMaster templates work too), HTML, images, Markdown, Java, test data |
| ✅ | **Other formats**: import SQL (`pg_dump`, `mysqldump`), DBML, Mermaid and Markdown; export DBML, Mermaid and JSON |
| ✅ | **Design check**: primary keys, indexes, reserved words and target database syntax, a personal data check, naming checks against a public data standard, and Rename physical names |
| ✅ | **Compare and merge**: compare two models, compare and export points in change history, migration SQL (ALTER; PostgreSQL, MySQL, MariaDB, SQL Server, Oracle), merge by table and column, view Git history |
| ✅ | **Command line**: `relio export`, `import`, `diff`, `merge`, `lint`, `db` and `mcp`, with exit codes for builds and CI |
| ✅ | **Workflow**: reopen the tabs you had open, move around with the hand tool, open the folder of an exported file, a target database version per file |
| ✅ | **Safe**: undo for every edit, automatic backup and recovery (also when you shut down the PC), damaged files repaired as far as possible |
| ✅ | **Storage**: see the space Relio uses on this PC by group and delete it; older backups are cleaned up after 30 days |
| ✅ | **Updates**: one notice when a new version is out, then a mark at the end of the status bar; the installed version downloads it ahead, so "Restart to update" is all it takes |
| ✅ | **Small helps**: see where a column is used, a notice of what else a delete affected, lock a document as read-only, paste copied tables into Excel as a table, preview an AI chat answer and pick what goes in |
| ✅ | **Comfortable**: pick a light theme (Dachs, Sky, Cherry blossom, Lavender) and a dark theme (Dachs, Sky, Lavender, Frost) that follow your system, Korean and English interface, custom shortcuts, built-in user guide |
| ✅ | **Offline and free**: drawing, checking and exporting work without the internet, and Relio sends no usage data or file contents anywhere |

The default theme is Dachs: calm neutral grays with the brown of the logo as an accent. Below is Lavender, a violet theme.

<p align="center"><img src="assets/screens/theme-lavender.png" width="860" alt="The bookstore model in the Lavender theme, with the selected book table's border and the tool buttons in the violet accent color"></p>

## How your edits are kept safe

- **Check before saving**: the file changes only when you save. If another program changed the file in the meantime, Relio asks before writing over it. If you choose to overwrite, the file from before is kept in the backup folder.
- **Automatic backup and recovery**: unsaved edits are backed up every few minutes (5 by default). If Relio stopped unexpectedly, it offers to recover the next time it starts.
- **When you shut down the PC**: if you shut down or sign out with unsaved edits, Relio leaves a backup before it closes and offers to recover next time.
- **Cleaning up older backups**: older backups are removed automatically after 30 days. Backups of open documents and unrecovered edits are kept, and the newest backup of each document always stays. You can also see and clean them up in Settings › Storage.

<p align="center"><img src="assets/screens/storage-en.png" width="860" alt="Settings › Storage showing the size of each group, such as automatic backups and AI change history, with unrecovered and open-document backups shown separately"></p>

**Known limits**
- If Relio is forced to close or the power goes off suddenly, only the last automatic backup remains. The same goes if there is not enough time to back up while the PC shuts down.
- If another tool changes a file you are editing, Relio asks which side to keep. What you choose to discard is not kept.
- If an AI tool edits an `.erm` with its own file editing instead of going through Relio, Relio cannot stop that change.
- Protect important models with Git or a separate backup as well.

## Install

Relio runs on Windows and Mac. The Mac version is a beta. Relio is free.

| System | Supported | File to download |
|---|---|---|
| Windows | Windows 10 and 11 (64-bit) | `Relio_<version>_x64-setup.exe` (or `Relio_<version>_x64_portable.zip` to use it without installing) |
| macOS (beta) | Apple silicon (M1 or later), macOS 14 or later. Intel Macs are not supported at this time | `Relio_<version>_aarch64_beta.dmg` |

### Windows

1. Download the latest installer from **[Releases](../../releases/latest)** and run it. To use Relio without installing, download `Relio_<version>_x64_portable.zip`, extract it and run `relio.exe`.
2. If Windows shows **"Windows protected your PC"** on first run, click **More info → Run anyway**. The installer is not code-signed yet, which causes this warning. Make sure you downloaded it from this repository.
3. Choose the installer language and whether to open `.erm` files with Relio.

- **Updates**: with the new version check on, Relio tells you when a new version is out. The installed version downloads it ahead; click **Restart to update** in the notice, or the mark at the end of the status bar, and Relio asks about unsaved work, installs and opens again. Quitting and reopening Relio yourself does not update it. The portable version takes you to the download page.
- **No administrator rights needed.** Relio installs for the current user only.
- To run `relio` from a terminal or an AI tool, turn on **"Use relio from the command line"** on the last page of the installer (off by default). If you leave it off, or use the portable version, copy the full path from the Command line tab of **Tools › Command line & AI connection**.
- Microsoft Edge WebView2 is built into Windows 10 and 11. If it is missing, the installer downloads it. This is the only time an internet connection is needed.
- If your work PC blocks unsigned programs, ask your IT administrator.
- To uninstall, remove Relio in Windows Settings › Apps. Settings, connections and backups (`%APPDATA%\Relio`) are kept for a reinstall.

### macOS (beta)

1. Download `Relio_<version>_aarch64_beta.dmg` from **[Releases](../../releases/latest)**, open it and drag Relio to the **Applications** folder.
2. Open Relio from Applications. The first time, macOS asks if you want to open an app downloaded from the internet. Click **Open**.

- Relio has passed Apple's automatic malware check, so you don't need to allow it in System Settings.
- **It says the app can't be verified or is damaged.** Versions up to 1.12.1 were not registered with Apple and showed this message. Download the latest version. If the message comes back, let us know.
- If your work Mac blocks apps like this, ask your IT administrator.
- **Updates**: install them from inside Relio, as on Windows. Relio must be in the Applications folder. It can't update while it runs from the dmg.
- Shortcuts use ⌘ instead of Ctrl (⌘S to save, ⌘F to find).
- To run `relio` from a terminal or an AI tool, click **Install relio in the command line** on the Command line tab of **Tools › Command line & AI connection**.
- To uninstall, move Relio from Applications to the Trash. Settings, connections and backups (`~/Library/Application Support/Relio`) are kept for a reinstall.
- This is a beta that has only been through automated tests so far, not hands-on use. If something looks wrong, please [report it](#report-a-problem--suggest-an-idea).

## Getting started

New to Relio? Follow the **[quick start ↗](https://relio.matstudio.dev/en/quick/start)** on the website.

- **Try a sample**: "Open sample" on the start screen. Download: [PostgreSQL](assets/samples/bookstore-postgresql.erm) · [MySQL](assets/samples/membership-mysql.erm)
- **Open a file**: Ctrl+O (⌘O on a Mac), or drag an `.erm` file onto the window
- **Generate SQL**: File › Export › DDL

## Differences from ERMaster

Relio does everything ERMaster does, with known problems fixed. For example:

- DDL that used to fail on some databases is fixed and tested against old and current versions of 9 databases.
- Test data SQL no longer breaks on single quotes or empty values.
- Excel export uses `.xlsx` (ERMaster `.xls` templates still work).
- Table boxes always fit their content. Only the drawing changes; sizes and positions stored in the file stay as they are.

## User guide

Shortcuts, database connections, merging and design checks, the command line, AI tool connection, where settings and backups are stored, and troubleshooting are in the **user guide**.
- In the app: Help › User guide
- On the web: [Relio website ↗](https://relio.matstudio.dev/en/) · [User guide](manual/en.md) · [사용 설명서 (Korean)](manual/ko.md)

## Report a problem · Suggest an idea

- Open an **[issue](../../issues/new/choose)** with the "Bug" or "Idea" form. In the app, **Help › Report a problem** opens the bug form with your Relio version and system version filled in (or use "Copy report details" if you can't use GitHub).
- If the app froze or closed unexpectedly, use **"Copy recent log"** in the Report a problem window to copy the diagnostic log (it contains no file contents, names or paths) and paste it into the issue. It helps us find the cause much faster.
- First check whether **the same problem happens with a sample file**. If it does, we can fix it much faster.
- **Don't attach company `.erm` files or screenshots.** The table structure itself is company information. If a file causes the problem, try to reproduce it with a sample file, or use **"Save copy with hidden names…"** in the Report a problem window to make a copy without names and descriptions (only the structure stays) and attach it as a zip file.
- Report security problems privately via **Security › Report a vulnerability** in this repository, not in a public issue.
- Code contributions (pull requests) are not accepted yet. Please open an issue instead.

## Terms of use

Relio is free for individuals and companies. You may share the unmodified installer; modifying or selling it is not allowed. Relio is provided as is. See [TERMS.md](TERMS.md) for the full terms.

---

Relio is a separate tool, not affiliated with ERMaster. It was written from scratch without using ERMaster source code and is only compatible with the ERMaster file format (.erm). ERMaster is a project of its developers.
Windows, macOS, PostgreSQL, MySQL, Oracle and other product names are trademarks of their respective owners.
