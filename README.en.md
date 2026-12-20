![Orga — A Friendly Org-mode Editor · Plain text. Peace of mind. · Windows · Free · Kotlin · Local-first](assets/orga-cover-en.png)

**Currently free and ready to use. No Emacs installation required.** Take outline notes and manage tasks on Windows. Orga saves your notes locally as plain-text `.org` files.

[简体中文](README.md) · **English**　｜　[Releases](https://github.com/heynoodles/orga-desktop/releases) · [Quick start](docs/start.en.md) · [Sample file](examples/day.en.org) · [Org compatibility](docs/compatibility.en.md) · [Feedback](https://github.com/heynoodles/orga-desktop/issues/new/choose)

**[Download Orga 0.9.18 Beta for Windows (.exe)](https://github.com/heynoodles/orga-desktop/releases/download/v0.9.18/Orga-0.9.18.exe)** · [Release notes and SHA-256](https://github.com/heynoodles/orga-desktop/releases/tag/v0.9.18)

## How Orga works

I built Orga in **Kotlin** with **Compose Multiplatform** for the desktop UI. It runs on the JVM.

I wrote an editor specifically for Org files. It parses headings, lists, tables and inline markup so you can fold outlines, work with aligned tables and see images as you edit. Notes stay in local, plain-text `.org` files with standard `file:` links to images.

### Performance · 0.9.18

| Operation | Workload | Time |
| --- | --- | ---: |
| Edit a node’s body (engine P95) | 3,000 nodes | 4.25 ms |
| Save the entire document | 3,000 nodes | 80 ms |
| Build Agenda for the first time | 3,000 tasks across 100 files | 342 ms |

Windows 11 · Ryzen 9 8945HX · 64 GB · Java 17. Median results across runs with synthetic notes, excluding UI rendering.

## The familiar Org workflow

![Weekly review with Pomodoros and slash command suggestions across four themes](assets/weekly-review-en.gif)

| Feature | In Orga |
| --- | --- |
| Outlines and checklists | Local and global folding with `Tab` and `Shift+Tab`, heading levels, subtree moves and archiving, checkboxes and progress cookies |
| Capture and refile | Capture to the Inbox with `Ctrl+Alt+I`. Move subtrees across files using a default target or choose one on the spot. |
| Tasks | Six Norang states, `SCHEDULED`, `DEADLINE`, repeaters, `CLOSED` and `LOGBOOK` |
| Agenda | See overdue, upcoming and waiting tasks across files. Change a state in place or jump to the source heading. |
| Tables | Columns align automatically, even with mixed Chinese and Latin text. `Tab` advances to the next cell and adds a row at the end. Optional row numbers and `/color` for matching values in a column. |
| Text formatting | Headings and body text support native Org markup, including `*bold*`, `/italic/`, `_underline_`, `+strikethrough+`, `~inline code~` and `=verbatim=`. |
| Editing and search | Full-text search, tags, templates, links to notes and headings, code block highlighting, document outline and line numbers |
| Interface and controls | Tabs, `Ctrl+X` key sequences, optional Vim mode, collapsible preview, Zen mode, themes, fonts and per-document line width |
| Saving and sharing | Autosave, local history with preview and restore, PDF export, note import, and ZIP import and export with images |

Under **Settings → Editing**, choose **Hide markers** to reveal markers only for the text being edited, or **Dim markers** to keep all markers visible in a lighter color.

**Bringing existing Org files?** Orga uses a fixed workflow and does not read custom `#+TODO` sequences. [Check a round trip](docs/compatibility.en.md) on a copy first.

## Working in Orga

### Set a time and place, then start a Pomodoro

Type `/` to see available commands, then `sch` to find `/scheduled`. For a weekly tech talk, enter `/scheduled tomorrow 13:00 +1w` to schedule the first session for 1 pm tomorrow and repeat it weekly.

Add `/place Building 2, Room 301` under the same heading. The room appears below the task title and alongside the time in Agenda, so you can see where to go without digging through meeting notes.

When you're ready to work, `/pomo 25` adds a 25-minute timer to that task. Start it from the note or Agenda. For your weekly review, Focus Stats shows completed sessions by day and total time spent.

### Paste screenshots and keep diagrams editable

**Screenshots**　Press `Ctrl+V` to paste a screenshot and resize it in the note. Orga saves the image in the adjacent `assets/` folder and writes a standard `file:` link.

**draw.io**　Set the path to your local draw.io desktop app, then type `/drawio` to create or insert a diagram. The order export diagram below is a PNG with its source data embedded. When the pipeline changes, double-click it in Orga to reopen it in draw.io.

![Release plan with a draw.io diagram, checklist and Org table](assets/release-plan-en.png)

At the bottom right of the screenshot above, you can see the Pomodoro countdown, Vim mode (`NORMAL`) and file encoding.

### One bar that changes with the task

I borrowed this idea from the Emacs minibuffer and Apple's Touch Bar. Type `/link` in a note and press Enter. The toolbar at the bottom turns into a link picker. Choose **Web page**, enter the URL and link text on that same line, and confirm. The link appears in your note and the toolbar returns.

The same bar lets you add a tag, start or pause a Pomodoro, or search for commands with `Alt+X`.

![Insert a web link, add a tag, then start, pause and resume a Pomodoro in Orga](assets/minibuffer-en.gif)

## Why I built Orga

I've used Org mode in Emacs for over a decade. Years of taking notes and planning my day gave me a few very specific wishes. I wanted to paste a screenshot right next to a bug report and start a Pomodoro from the very TODO I was about to work on. When writing documentation, I also wanted to see draw.io diagrams right in the text and double-click them to keep editing in draw.io.

Then work required me to use Windows. Many Electron apps feel a little too much like websites to me, so I built Orga. I wanted a desktop editor that felt at home on Windows and let me keep organizing my work and personal life in `.org` files.

I had the first demo working in two or three weeks. I then spent more than six months refining the features and how they feel in everyday use. I'm sharing Orga now to give others who love Org mode as much as I do one more option.

---

[FAQ](docs/faq.md#english) · [Privacy](docs/privacy.md#english) · [Changelog](CHANGELOG.md#english) · [Distribution](releases/README.md#english) · [Third-party notices](THIRD_PARTY_NOTICES.md)
