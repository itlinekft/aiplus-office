# office-onboarding Specification

## Purpose
The first-run guidance of the plugin: before the first office job, the user learns what the plugin needs, where the
apps come from, which Claude surface can do what, and where the optional desktop apps are downloaded.

## Requirements

### Requirement: First-run skill

The plugin SHALL ship a skill `office-start` whose description carries the Hungarian first-run phrases „első indítás",
„telepítés", „hogyan kezdjem" and „mi kell hozzá", and `office-router` SHALL send a first-time user, or a run that failed
because Node.js or an app is missing, to it.

#### Scenario: Hungarian first-run question

- **WHEN** the skill descriptions are searched for „hogyan kezdjem"
- **THEN** `office-start` matches

#### Scenario: Router hand-off

- **WHEN** the router skill is read
- **THEN** it names `office-start` for a first run

### Requirement: Readiness check

Where a shell is available, `office-start` SHALL check Node.js (`node --version`) and run `aiplus-office status`
through the plugin's one command line, explain the result in plain Hungarian, and offer `aiplus-office install --all`
when an app is missing; it SHALL NOT start a download itself before the user agrees. It SHALL say that Claude Desktop
downloads the apps by itself, in the background, when it starts the module, and SHALL NOT claim that the module asks
before every download. Without a shell it SHALL say that the check needs Cowork or Claude Code and continue with the
surface explanation.

#### Scenario: Apps not yet downloaded

- **WHEN** `status` shows an app as `not installed`
- **THEN** the skill tells the user it will be downloaded on first use or now with `install --all`, and asks before
  running it

#### Scenario: Claude Desktop already downloaded them

- **WHEN** all four apps are installed and the user never asked for a download
- **THEN** the skill says Claude Desktop fetched them in the background when it first started the module, names where
  they came from and the folder they are in, and does not offer `install`

### Requirement: Provenance stated

`office-start` SHALL state where the apps come from: the official `github.com/storytold/<app>` releases, each download
checked against the release's `SHA256SUMS.txt`, kept in a per-user cache (`%LOCALAPPDATA%\aiplus-office`, for Claude
Desktop on Windows `%LOCALAPPDATA%\Packages\Claude_…\LocalCache\Local\aiplus-office`,
`~/Library/Caches/aiplus-office`, `~/.cache/aiplus-office`), no installer and no administrator rights. When `status`
prints a `desktop cache:` line, the folder given to the user SHALL be that one.

#### Scenario: Where from

- **WHEN** the user asks where the programs come from
- **THEN** the answer names the GitHub releases, the SHA-256 check and the cache folder `status` printed (the
  `desktop cache:` folder when there is one)

### Requirement: Surfaces said plainly

The plugin description, the public README, the repository README and `office-start` SHALL say plainly that a plain Chat in
Claude Desktop can work only with Word and PDF files (the two registered MCP servers), and that Excel and PowerPoint
files need Claude running on the user's own computer: Claude Code, or in Claude Desktop a session whose environment is
„This computer”. They SHALL say that a session running in the cloud cannot download the apps (measured 2026-10-24), and
SHALL NOT promise Excel or PowerPoint in Cowork.

#### Scenario: Excel request in Chat

- **WHEN** a Chat user without a shell asks for a táblázat in XLSX
- **THEN** the skill says this needs Claude Code or a „This computer” session instead of trying

#### Scenario: Cloud session

- **WHEN** a download fails in a session that runs in the cloud
- **THEN** the skill says the cloud session cannot download the programs and points to a session on the user's own
  computer

### Requirement: Tested status in one place

`office-start` SHALL keep what has and has not been tried in exactly one marked block, dated, in both languages:
Claude Code on Linux (works), Claude Desktop on Windows (installs; Chat connections not measured), Cowork in the cloud
(does not download the apps, measured), a local Claude Code session on Windows (works, measured), macOS (programs
measured on the command line; Claude Desktop not tested). No other sentence of the skill restates it.

#### Scenario: Update after the Cowork test

- **WHEN** the Cowork test result arrives (a cloud session measured 2026-10-24; Cowork on the user's own computer later)
- **THEN** one block of `office-start` changes and no other sentence of the skill contradicts it

### Requirement: Desktop apps pointed to

`office-start` SHALL say that the plugin installs only the command-line tools, not the window apps, and SHALL point to
each app's official download page (`https://github.com/storytold/<app>/releases/latest`), naming the Windows installer
and portable files and the macOS disk image, as verified on a dated reading recorded in `docs/MEASURED.md`.

#### Scenario: The user wants to open the XLSX in a window

- **WHEN** the user asks how to open the made file in GridCraft
- **THEN** the skill gives `https://github.com/storytold/gridcraft/releases/latest` and the file to pick for their system

### Requirement: Bilingual user-facing text

The plugin's user-facing text SHALL be Hungarian and English (ITLine's decision, 2026-10-24): the `plugin.json` description (and so the marketplace entry, which the release takes from it) SHALL hold
the Hungarian text first and then the English one with the same facts, including the Chat vs own-computer line;
every skill description SHALL carry English trigger phrases and Hungarian trigger words, with no em dash; `office-start`
SHALL answer in the user's language and hold both wordings of every user-facing block; the public README SHALL stay
English with a short Hungarian section „Magyarul" at the top (install and what it does). The public-copy rules apply to
both languages, and the trademark footer SHALL appear in both.

#### Scenario: English-speaking user

- **WHEN** a user writes "how do I start?"
- **THEN** `office-start` triggers and answers with its English wording

#### Scenario: Marketplace entry

- **WHEN** the release stages the plugin
- **THEN** the marketplace entry's description equals `plugin.json`'s, Hungarian first, then English

### Requirement: Hungarian limits named at first run

`office-start` SHALL hold a short „good to know" block naming, in one line each and in Hungarian and English: GridCraft's
own PDF and print lose ő/ű (the module routes around it and checks), Hungarian-format numbers typed as text are not
counted (the module writes real numbers and checks), and WordCraft has no Hungarian spell check (Claude proofreads).

#### Scenario: First run

- **WHEN** a user runs the first-run check
- **THEN** the three limits are named once, in the user's language

### Requirement: An installed app reused

`office-start` SHALL say plainly that a program already installed on the computer can be used instead of a download,
by setting `AIPLUS_OFFICE_<APP>_BIN` to its command-line tool, with the GridCraft desktop app's
`C:\Program Files\GridCraft\gridcraft-cli.exe` as the example, and that `status` then shows it as set by hand.

#### Scenario: Download blocked, desktop app present

- **WHEN** the download fails and the user has the GridCraft desktop app installed
- **THEN** the skill offers `AIPLUS_OFFICE_GRIDCRAFT_BIN` with the path of its `gridcraft-cli.exe`

### Requirement: Plain Chat said plainly

The plugin description, the public README and `office-start` SHALL say, Hungarian first, then English, that a plain Chat
in Claude Desktop handles all four file types in the „AI+ Iroda” folder of the user's Documents, and that a folder of the
user's choice needs Claude Code or a Claude Desktop session whose environment is „This computer”. No surface SHALL say
that a plain Chat handles Word and PDF only.

#### Scenario: The description

- **WHEN** a user reads the plugin card
- **THEN** it says „A sima Chatben is megy mind a négy …” and „A plain Chat handles all four …”

### Requirement: Install steps as measured

The user guide and the shipped README SHALL give the Claude Desktop install, remove and update steps as measured on
Windows 11 (Claude mode, Customize › Plugins › Add plugin › Add marketplace › Add from a repository, „Grant access” not
needed; remove under Yours; update by remove and add), SHALL say to quit Claude fully after installing Node.js, SHALL
say where files go in each kind of session, and SHALL give only Claude Code commands that exist. The troubleshooting
guide SHALL have an entry for connectors cached as failed („Reconnect”) and for apps not yet downloaded right after the
install, and SHALL NOT describe a fault the current version no longer has as current.

#### Scenario: A first-time Windows user

- **WHEN** a user follows the user guide on Windows 11 from a computer without Node.js
- **THEN** every click named exists, and the guide covers the „Reconnect” state a Claude started before Node.js shows
