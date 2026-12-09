# Changelog

## 0.1.26 — 2026-12-09

- **The apps' December releases.** The bundled tool lists come from WordCraft 0.21.0, GridCraft 0.20.0, DeckCraft
  0.20.0 and PdfCraft 0.23.2. WordCraft has a new `word_agent_folders` tool (the folders the app opens and saves
  files in for an agent), and its `word_click` (`button`, `ctrl`, `alt`, `command`) and `word_key` (`ctrl`, `command`)
  take new arguments; GridCraft's `grid_insert_chart` knows the `stacked100Markers` chart variant. The connector accepts
  them before the app has started. On Windows x64 and macOS, WordCraft still comes from the build with Hungarian spell
  checking (0.12.0-hu.3): stock WordCraft 0.21.0 checks Hungarian no better than 0.18.1 did (`docs/MEASURED.md`).

## 0.1.25 — 2026-11-13

- **The apps' 2026-11-12 releases.** The bundled tool lists come from WordCraft 0.18.1, GridCraft 0.19.1, DeckCraft
  0.18.1 and PdfCraft 0.21.1. WordCraft has a new `word_insert_table` tool (a filled table in one call), and PdfCraft's
  `pdf_text_extract` (`format`) and `pdf_text_find` (`stop_at_limit`) take new arguments, so the connector accepts them
  before the app has started. On Windows x64 and macOS, WordCraft still comes from the build with Hungarian spell
  checking (0.12.0-hu.3).

## 0.1.24 — 2026-11-08

- **The apps' November releases.** The bundled tool lists come from WordCraft 0.16.0, GridCraft 0.17.0, DeckCraft
  0.16.0 and PdfCraft 0.19.0 (the same tools and notes as before); the module fetches these versions. On Windows x64
  and macOS, WordCraft still comes from the build with Hungarian spell checking (0.12.0-hu.3).
- **The WordCraft skill uses the Hungarian spell check where it exists.** On Windows x64 and macOS, with the Hungarian
  WordCraft build and `aiplus-office dict hu`, Claude runs WordCraft's check as a first pass and still proofreads; on
  other computers it proofreads alone and says so.
- **The PDF password recipe asks for the password.** There is no default word any more, the password stays off every
  command's arguments, and the temporary script that holds it is removed also when a step fails.
- **A stricter, quieter connector.** The `aiplus-office` MCP server checks each call's arguments against the tool's
  description before an app starts, and refuses a malformed request with a fixed sentence that repeats nothing from it.
  A new `office_status` tool tells which apps are installed and running, without starting one. The server's replies
  are no longer cut off when it exits.
- **The plugin is built by the AI+ family release tool** from a commit, through `.aiplus-release.json`.

## 0.1.23 — 2026-11-01

- **One connector instead of four, and no app running until it is used.** The module registered four MCP servers, so
  every Claude session started four Node.js processes (about 87 MB each when fresh) plus the four apps' servers, even a
  Claude Code session that never called them: 18 open sessions held 72 of each. There is now one server,
  `aiplus-office`, for all four apps: one Node.js process per session, and an app's server starts only at the first
  call to it (an app not yet downloaded still starts downloading when the session opens). Its tools carry the app's
  prefix: `word_*`, `grid_*`, `deck_*`, `pdf_*`. Confinement to the project folder (or the „AI+ Iroda” folder in a plain
  Chat) and GridCraft's gateway are unchanged. If you denied the four old servers (`aiplus-office-<app>`), that entry
  no longer matches; remove it.

## 0.1.22 — 2026-10-31

- **WordCraft with Hungarian spell checking is signed and notarized on macOS.** From `itlinekft/wordcraft` 0.12.0-hu.2
  on, the Mac opens the window app without the "Open Anyway" detour, and the module's Gatekeeper check of the fetched
  WordCraft says accepted. The Windows build is still unsigned, so SmartScreen asks once; the guide now says only that.
- **A version-free download.** The GitHub release carries `aiplus-office.zip` beside `aiplus-office-<version>.zip`, so
  `releases/latest/download/aiplus-office.zip` is always the newest manual-install package.

## 0.1.21 — 2026-10-30

- **Hungarian spell checking in WordCraft, on Windows and macOS.** No official WordCraft release checks Hungarian yet.
  Until one does, the module fetches WordCraft on Windows x64 and on macOS from a build that does
  (`github.com/itlinekft/wordcraft`, WordCraft 0.12.0 with the Hungarian proofing, the same release layout, checked
  against its `SHA256SUMS.txt`); other computers and the other three apps are unchanged. That build's desktop app
  updates from the same page, so an update keeps the Hungarian checking.
- **`aiplus-office dict hu`** downloads the Hungarian dictionary (about 4 MB) from LibreOffice's official repository,
  checked file by file, only when you say yes. WordCraft finds it by itself when the module runs it; `status` says
  whether it is there and in which folder, for the desktop app's File › Options › Proofing › Dictionaries folder. Under
  Claude Desktop that folder is Claude's own copy, the one the desktop app can open.
- **An update switches WordCraft over at once.** If you already had the official WordCraft in the cache, the module's
  WordCraft connection used to keep serving it until another command updated the cache; it now fetches the build with
  Hungarian spell checking first.

## 0.1.20 — 2026-10-26

- **Claude installs Node.js for you, on a yes.** When Node.js is missing, „Hogyan kezdjem az AI+ Iroda modult?” no longer
  just sends you to nodejs.org: Claude asks with two buttons and, on „Igen”, installs it with Windows' own installer
  (winget, from nodejs.org) or Homebrew on a Mac, then says to restart Claude and click Reconnect. Without either, or in a
  plain Chat, you get the link as before.
- **Where the apps are kept, said as measured:** Claude Desktop keeps them in its own folder only on some Windows PCs;
  `status` names the one in use.

## 0.1.19 — 2026-10-26

- **`jq` on Windows.** The workflow skills check their steps with `jq`, which Git for Windows lacks. Where there is no
  `jq`, they now run `aiplus-office jq`: a pinned jq 1.8.2, downloaded once (about 1 MB) from `github.com/jqlang/jq`
  and checked against its SHA-256. `status` says whether it is there.
- **The install text says what a user really meets.** The user guide and the README give the Claude Desktop install,
  remove and update clicks as tried on Windows 11, say to quit Claude fully after installing Node.js, and where files
  go in each kind of session; the Claude Code command is the real one. Troubleshooting covers the „Reconnect” state
  (a failed connector is remembered for 15 minutes) and apps still downloading right after the install; two entries
  that no longer applied were corrected.

## 0.1.18 — 2026-10-26

- **Office jobs go to AI+ Iroda first, in every session.** A short start-of-session note (a `cat` hook, no Node.js
  needed) tells Claude to load the AI+ Iroda router for any Word, Excel, PowerPoint or PDF file before Python,
  openpyxl, Office automation or a hand-built file, and to stop and say so when the module cannot run. Measured before:
  with the connectors down, one session in three skipped the module and built the workbook by hand.
- The marketplace line no longer says Excel and PowerPoint need Claude on your own computer: a plain Chat makes all
  four, in Documents › „AI+ Iroda”.

## 0.1.17 — 2026-10-26

- **When Claude Desktop downloads, said as measured.** Its connectors start when Claude starts and when a session opens,
  not when the plugin is added (measured: nothing 60 s after „Add”, the four apps about 10 s after a new session).
  `office-start` says so, and an app still downloading in a Claude Desktop session is reported as downloading, with
  `install --all` offered only if a job then fails. README, user guide and router follow.

## 0.1.16 — 2026-10-26

- **`status` names the folder Claude Desktop really uses on Windows.** Claude Desktop is a packaged app, so the apps it
  downloads land in `%LOCALAPPDATA%\Packages\Claude_…\LocalCache\Local\aiplus-office`, not in the folder File
  Explorer shows empty; `status` now prints it as `desktop cache:`.
- **The copy says when the download happens.** Claude Desktop fetches the four apps by itself, in the background, as
  soon as it starts the module; `office-start` no longer says it asks before every download, and when the apps are
  already there it says how they got there and where they are. The `office-start` description no longer says a plain
  Chat does Word and PDF only.

## 0.1.15 — 2026-10-26

- **A plain Chat in Claude Desktop now works with all four apps.** It has no project folder, and the connectors refused
  to start without one; now they use the „AI+ Iroda” folder in the user's Documents (created on first use;
  `AIPLUS_OFFICE_CHAT_ROOT` overrides). Measured on Windows 11: an XLSX, a DOCX, a PDF and a PPTX made in a plain Chat.
- The copy says so everywhere: a plain Chat does all four, in that folder; a folder of your choice needs Claude Code or
  a „This computer” session.

## 0.1.14 — 2026-10-26

- When the module cannot run (Node.js or an app missing, a connector not running, a session in the cloud), the skills
  stop, say why in Hungarian and English and continue with the first-run check; they never make the file another way
  under the module's name.
- Checks use the module's own tools only, never `python` (an office computer has none; Windows answers with a Store
  stub that failed a correct run).
- A change writes a new file: an earlier result of the session is no longer overwritten (a password step replaced the
  merged PDF).
- First run: Node.js installed while Claude was running is found and the user is told to restart Claude fully;
  connectors that still say „Reconnect” after the restart are reconnected by hand (Claude remembers a failure for
  15 minutes).

## 0.1.13 — 2026-10-26

- GridCraft names a new workbook's sheet in the user's language (for example „Árlista”), not „Sheet1”.

## 0.1.12 — 2026-10-25

- The connectors never make Claude wait: each answers the client at once (within 2 s), downloads and starts its app in
  the background, then announces its tools (`notifications/tools/list_changed`); until then one `<app>_status` tool
  says what is happening, in Hungarian and English. Measured cause: on a Windows box Claude Desktop gave up on the
  connectors after ~30 s, during the first download and again on the first start of the big apps.
- The skills say to prefer AI+ Iroda to generic docx, xlsx, pptx and pdf skills when the plugin is installed
  (a Windows test filled a .docx template with a generic skill instead).

## 0.1.11 — 2026-10-25

- Four connectors: GridCraft (spreadsheets) and DeckCraft (slides) join WordCraft and PdfCraft. DeckCraft runs
  confined to the project folder by its own server; GridCraft's server cannot confine paths, so a gateway in front of
  it offers 20 of its 21 tools (not `screenshot`), keeps every path inside the project folder and refuses links,
  scripts, windows and printing.
- Downloads survive stalls: a transfer that delivers nothing for 45 s is resumed where it stopped (three more
  attempts); a newer release that fails to install falls back to the installed version; the connectors start on the
  installed version at once and the next command outside a connector updates it.
- Shown name: `displayName` „AI+ Iroda” in the plugin and the marketplace entry (Claude Desktop showed „Aiplus office”).

## 0.1.10 — 2026-10-25

- The plugin homepage is the AI+ Iroda page on itline.hu (https://www.itline.hu/ai-plus/iroda/), now live; the
  repository link stays on GitHub. Both READMEs link the page.

## 0.1.9 — 2026-10-25

- English name „AI+ Office” (Hungarian stays „AI+ Iroda”): the English half of the description, both READMEs, the
  user guide and the troubleshooting guide, and the marketplace row. The public-copy lint now allows the name and bans
  „Microsoft Office” in shipped files; the trademark footer is unchanged.

## 0.1.8 — 2026-10-25

- Shown name „AI+ Iroda” (ITLine's naming rule: every AI+ modul is „AI+ <name>” with an `aiplus-` id, free or
  licensed; the id stays `aiplus-office`). The description, both READMEs (with the module mark), the user guide and the
  troubleshooting guide say so.

## 0.1.7 — 2026-10-25

- A user guide (`docs/user-guide.md`, shipped as `USER-GUIDE.md`) from install to the first Hungarian office job, and a
  troubleshooting guide (`TROUBLESHOOTING.md`, shipped) with one entry per user-visible refusal and per measured
  fault, both Hungarian first, then English (C19 rules R7 and R9; C16 entry shape).
- Both READMEs and `office-start` link the two pages; the repository README no longer calls the repository private.

## 0.1.6 — 2026-10-25

- The source is public: `homepage` and `repository` point to `itlinekft/aiplus-office`.

## 0.1.5 — 2026-10-25

- No em dash left in the shipped skill texts and the README (C19 rule R11; 0.1.3 had cleaned only the skill
  descriptions). Headings now read „Step N: …”; the skill test accepts both forms.

## 0.1.4 — 2026-10-25

- `plugin.json` carries `homepage` (this plugin's page in the public `itlinekft/aiplus-plugins` marketplace) and
  `repository` (the marketplace), as the plugin repo frame C19 rule R1 asks; the source repository stays private.

## 0.1.3 — 2026-10-25

Windows and the honest surface line (OpenSpec change `office-windows-local`), after the Windows test PC's measurements
of 2026-10-24 (Windows 11, Claude Desktop 3.6556) and the first macOS run on 2026-10-25.

- Windows: the apps are unpacked with the system's own `%SystemRoot%\System32\tar.exe`, never a `tar` found on PATH.
  From Git Bash the first download hung, because Git for Windows ships a GNU tar that mishandles `C:` paths.
- What works where, as measured: Excel and PowerPoint need Claude running on your own computer (Claude Code, or a
  Claude Desktop session whose environment is „This computer”). A Cowork session that ran in the cloud could not
  download the apps and made no file; a local session on the same PC made and read back an XLSX in about a minute. The
  plugin description, both READMEs, the marketplace row, `office-router` and `office-start` no longer promise Excel or
  PowerPoint in Cowork. Hungarian first, then English.
- `office-start`: the tested block is dated 25 October and names the cloud Cowork result, the local Windows session and
  the macOS run (all four apps and the checks on an Apple-processor Mac mini; Claude Desktop on macOS not tried yet). A
  download that fails in a cloud session is explained as such. New: an app already installed on the computer can be
  used instead of a download (`AIPLUS_OFFICE_<APP>_BIN`, e.g. the GridCraft desktop app's `gridcraft-cli.exe`).
- No em dash left in any skill description (ITLine copy gate H2).

## 0.1.2 — 2026-10-24

Hungarian guards (OpenSpec change `office-hungarian-guards`), after three faults measured in ITLine's own tests (T5–T7) of the
project (T5–T7, GridCraft 0.11.1, WordCraft 0.10.0).

- `aiplus-office verify <pdf> --hu-glyphs <source>`: every word with ő/ű/Ő/Ű in the source (XLSX, DOCX, PPTX or text)
  must be in the PDF's text. GridCraft's own PDF writes those letters through a font it does not embed, so they are
  lost; verify now fails and names the words.
- `aiplus-office verify <xlsx> --hu-numbers`: a Hungarian-format number or date stored as text („1 330,50",
  „2026.10.31.") where a formula reads it or its column holds numbers fails, with the cell list. GridCraft keeps such
  values as text and a `SUM` skips them without an error.
- `office-gridcraft`, `office-data-visual`: numbers as numbers, ISO dates, Hungarian display by number format, no
  Hungarian CSV straight in, totals read back; a sheet with ő/ű gets its PDF through WordCraft and its slide chart from
  DeckCraft; both checks are gates. The `afa-tabla-pdf` recipe now carries „Tűzőgép" and takes that route.
- `office-wordcraft`: WordCraft has no Hungarian spell check; Claude proofreads Hungarian text itself and says so.
- `office-start`: a „good to know" block naming the three limits, in Hungarian and English.

## 0.1.1 — 2026-10-24

First-run guidance and plain words on what works where (OpenSpec change `office-first-run`), after the first Windows
install of 0.1.0.

- New skill `office-start` (Hungarian and English): checks Node.js and the apps (`aiplus-office status`), says where the
  apps come from (official `github.com/storytold/<app>` releases, `SHA256SUMS.txt`, per-user folder, no administrator
  rights), offers `install --all` only after a yes, says that a plain Chat does Word and PDF only while Excel and
  PowerPoint need Cowork or Claude Code, and points to the desktop apps' official release pages. What has been tried so
  far is kept in one marked block (Cowork: not tested yet). `office-router` sends a first-time user there.
- `aiplus-office status` (text) starts with the Node.js version and its verdict (needs 20 or newer) and the host;
  `--json` unchanged.
- Bilingual copy (ITLine's decision, 2026-10-24): the plugin description is Hungarian, then English; every skill description carries
  English and Hungarian triggers; the public README opens with a „Magyarul" section and has an English trademark line
  next to the Hungarian one. The PdfCraft skill no longer says another product is not needed.
- The release script takes the marketplace description from `plugin.json` at the commit (no second copy).

## 0.1.0 — 2026-10-24

First version (OpenSpec change `office-plugin-v1`), synthesised from an MIT-licensed upstream package (see UPSTREAM.md; MIT,
pinned in UPSTREAM.md).

- `aiplus-office` command: checksum-verified provisioning of the WordCraft, GridCraft, DeckCraft and PdfCraft CLIs from
  the official storytold releases into a per-user cache; `apps`, `status`, `install`, `<app> ensure|path|exec|mcp`,
  `verify`, `doc prepare`.
- MCP proxy: WordCraft and PdfCraft confined to the project folder; GridCraft and DeckCraft refused without
  `--allow-unconfined`; a `--root` that holds an unexpanded `${…}` is refused; `--register` writes the project `.mcp.json`.
- Eight skills: `office-router`, `office-wordcraft`, `office-gridcraft`, `office-deckcraft`, `office-pdfcraft`,
  `office-doc-publish`, `office-deck`, `office-data-visual`, with Hungarian triggers and worked Hungarian examples.
- Plugin packaging: `plugin.json`, a local dev `marketplace.json`, `.mcp.json` (confined apps only), a committed bundle.
- Measured on Linux x86_64 with WordCraft 0.10.0, GridCraft 0.11.1, DeckCraft 0.10.0, PdfCraft 0.13.0
  (`docs/MEASURED.md`).
