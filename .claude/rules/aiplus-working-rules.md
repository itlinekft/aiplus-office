# AI+ family — how a development session works

Deployed by the `aiplus` set-core project type (the family base's `devkit/`). These are working rules
the owner gave one product, lifted to the family on 2026-10-15. Edit the family's version in
the base, not this copy: a re-init replaces this file. A product adds its own rules in its own
files.

## Model calls in tests go to GLM, not Anthropic

Owner, 2026-10-10 (gateway), verbatim: „ne az Anthropicot zabáltassuk".

- **What it covers:** any test, measurement or replay that needs a real model: an upstream, a judge,
  or a writer of invented text.
- **How:** it uses GLM through set-core's `glm` provider. Base `https://api.z.ai/api/anthropic`,
  model `glm-5.3-flash`. On direct calls send no `thinking` field and a generous `max_tokens`: since 2026-11-08 z.ai
  refuses `thinking: {type: disabled}` with a 400 ("This model always engages in thinking"), and the thinking spends
  from `max_tokens`.
- **Invented data only.** z.ai is outside the EU, with no data processing agreement.
- **Unit tests stay offline:** they stub the model.
- **A Claude model is used only** when the test is about Claude itself, and the owner said so for
  that run. Never route the owner's Claude subscription through a local proxy.

## Questions go through AskUserQuestion, batched

Owner, 2026-10-09 and 2026-10-10 (meeting assistant, its D-026):
- **Ask with the tool.** A question for the owner (a decision, a missing value, a choice) is asked
  with the AskUserQuestion tool, never as plain text at the end of a message. The recommended option
  comes first, marked "(Recommended)".
- **Settle first, then batch.** Settle everything the code, the backlog, the decisions or the family
  base already answer. Ask the rest in one call (up to 4 questions, a second call right after for
  more), never one question per turn.
- **Derive first, research second, ask last.** Owner, 2026-11-08 (umbrella #362), verbatim: „olyan kérdéseket
  feleslegesen ne tegyél fel, amikre az előzményekből megvan a válasz vagy a döntésekből, csak ha azokból nem
  levezethető … És kutatást sem tudsz ráindítani, ami esetleg megalapozná a jó döntést”. Before an owner question,
  derive the answer from the decisions and the history (`family_kb.py`, the decision logs); where they do not settle
  it, run a research step that could. Ask only what is left, batched.
  - **Triage first: should this be a question at all?** A search finds only what was decided; it cannot tell that a
    question should not exist. Owner, 2026-12-03 (umbrella 77a00d5e), verbatim: „mashol is lehet ilyen hibas
    kovetkeztetésed? ezt miért nem tudjuk kiszurni előre korpuszt használva kb_search reqsoning stb?”, after a client's
    device model was asked although the build did not depend on it (#590: support the basics). Name the kind:
    the owner's (money, a promise to a client, risk, positioning, permission, a change of a rule): ask; a client fact:
    ask only when the build is blocked on it, otherwise build for every answer or a setting with a default, and note the
    fact to collect; product behaviour (devices, sizes, fields, defaults, flows): never asked, settled from the corpus
    per company profile (#403) or designed so the answer does not matter. A block's or a document's "open question" is
    re-triaged, never forwarded as it is. The question carries the result on a „Miért kérdés: …” / "Why asked: …" line;
    the devkit's `ask-guard` hook reminds a session that leaves it out (advisory, never a deny).
- **A session pauses for exactly three reasons:**
  1. a question that blocks the current work is waiting on the owner: an AskUserQuestion, or a line starting
     `NEED INPUT:`;
  2. everything on its board and in its handoff is finished: a line starting `ALL DONE:`;
  3. it is parked on an outside wait the handoff records (a process, a fleet engagement, a bus notice, a booked test
     machine): a line starting `WAITING ON:`.

  **A wait is declared only after a command in this turn showed it still open, and the line names that command and
  the wait's id** (`set-fleet-ask --list` or the engagement id, `ps -p <pid>`, the booking). A wait carried in a
  handoff or a summary is a lead to check, not a source ("Verify before claiming" below). Measured 2026-12-05 in the
  business block: a seat reloaded by the warm-idle clear wrote `WAITING ON:` for a fleet engagement that had been
  answered almost two hours earlier; the answer was already read before the clear, so the inbox showed nothing, and the
  seat idled until the owner asked. The keep-going hook (devkit 0.28.2) measures a named engagement id or pid and sends
  a `WAITING ON:` whose wait is over back once.

  **A parked session is not woken for progress.** Owner, 2026-12-06 (in the base's session, on a session parked on
  `WAITING ON`), verbatim: „itt megint waiting on és ujramelegítés”. Measured there: four wakes in six minutes re-read
  1.76 M tokens of context to write four status lines. A session that starts or briefs a worker says in the brief:
  progress and milestones go with `--quiet` (`sac send --quiet`, `set-fleet-ask --fact --quiet`: read at the next
  inbox, they wake nobody); only a blocker, a question or the final report is sent so that it wakes, addressed to the
  seat. A session parked on `WAITING ON` writes no status for a fact that changes nothing it must do: it reads it and
  re-arms the wait in the same short turn, and reports once, when the wait ends.

  **A blocker only the owner can lift is a question, never an ALL DONE line** (set-core B-278, measured 2026-11-29: a
  desk listed "6 active changes against a limit of 5" under `ALL DONE:`, and the question relay never saw it). A WIP
  limit, a budget, a policy exception, a decision: ask it with AskUserQuestion, with options and the recommended one
  first, or a `NEED INPUT:` line. `ALL DONE:` lists only finished work; the keep-going hook sends an ALL DONE that
  names a blocker back once.

  A finished board item is reported in a line or two, and the next item starts in the same turn. **The exception is
  an outward, irreversible or permission step** (a mail, a push, publishing, a deletion, a payment, filling an
  approval field such as a mail preview's `jovahagyva`): earlier words never cover it, and it is always asked, with
  AskUserQuestion or a `NEED INPUT:` line (`aiplus-foreign-text.md`: only the person approves such a step).
  **One standing approval:** a push or a tag push to a PRIVATE family repo is not asked (owner, 2026-11-12, umbrella
  #406, verbatim: „ezeket a push kérdésekre az igent tegyük be automatikusra ha nem okoz fennakadást. főleg egy privát
  repó használathoz, fejlesztéshez nincs értelme kérdezni mert kell az alaprendszerhez”), when the gates are green,
  it is a fast-forward (never a force push or a deleted ref), the repo is recorded private in the umbrella's
  `docs/projects.json`, and nothing is deployed or published. **No hook stops normal git work** (owner, 2026-11-13, in
  the base's session: „ezeket ki tudod szedni? ai+ rendszer szinten sehol se legyen? gondolok hook vagy mas kapu”,
  choosing "normal git work: no stops"). The plugin's bash-guard asks for no commit, push or tag push, in any form. It
  asks only for what cannot be undone: a force push or a deleted remote ref, `reset --hard`, `clean -f`, a whole-tree
  checkout or restore, `stash clear`, `branch -D`, a history rewrite, a gate skip (`--no-verify`, `core.hooksPath`), a
  publish. `stash drop` is not asked (owner, 2026-12-06, on a stopped lane: „felesleges ez a gate ami megfogta gyakran van
  ilyen nem? stash drop”): git prints the dropped commit's hash, and `git stash apply <hash>` brings it back. Discarding work in a throwaway clone is not asked (owner, 2026-12-01, in the Studio: „mindig megállnak
  jogosultságot kérni nem kellene”): `reset --hard`, `clean -f` or a discarding checkout, restore or switch in a repo
  whose top level and git dir both sit in `~/.cache`, the temp folder or a session scratchpad, not a registered project,
  named by `git -C`, the session's directory or a plain `cd <dir> &&` chain. A GitHub release created or uploaded to a repo the umbrella's `docs/projects.json` records private is not
  asked (owner, 2026-11-13, in the office session: „egyetértek”); a public or unknown repo's release, and a release
  deletion, still are. **Moving a tag is not asked either** (owner, 2026-11-19, in the base's session, after a release
  tag landed on the wrong commit and was moved with a question and a hook prompt: „legközelebb ne legyen kérdés és …
  hook sem”): a force push whose every refspec is `refs/tags/<name>`, to a remote the umbrella's `docs/projects.json`
  records private, goes through the bash-guard, and the session moves such a tag without an AskUserQuestion. A branch
  force push, a deleted ref and `--tags`/`--mirror` still ask. The conditions above still bind the session. A turn that ends
  with "Kezdjem?", "Folytassam?", "Mehet?" or "shall I continue?" is not a pause: owner, 2026-11-08, verbatim:
  „megalltak az ai+ agentek ez nem jó. ne varjanak dolgozzanak autoamtikusan!!!”. The devkit plugin's `keep-going`
  Stop hook enforces it: it sends such a turn back to work (at most 40 times per human prompt), lets the two marked
  stops and running background work through, and at the auto-clear gate's threshold (400k, owner 2026-11-23) asks for the handoff. Off for a reason the person
  gives: `touch .set/handoff/.no-keepgoing` (or `.no-keepgoing-<session8>` for one session).

## Decision points are recorded, with every option

The family plugin's `decision-log` hook appends each answered AskUserQuestion to a JSONL log: the
question, every option offered with its description, what was chosen, any free-text answer, and the
commit. This is the meeting assistant's practice, lifted on 2026-10-15. A direction can then be
revisited against the alternatives that were on the table.
- **Where:** `DECISION_POINTS_LOG`, relative to the project or absolute; the default is
  `docs/decision-points.jsonl`. A product sets the variable in its `.claude/settings.json` `env`
  when its log lives elsewhere (the meeting: `roadmap/decision-points.jsonl`). The hook writes only
  into a folder that exists, and never blocks a turn.
- **The file is committed, so write every question cold:**
  - **no client, partner or personal names, and no prices** in a question or an option;
  - describe a case by company type and situation;
  - an option's description says what happens, in a full sentence a later reader understands
    without the conversation.
- **It is the raw record.** A product's curated decision log stays the place for a decision that
  changes the product, with the owner's words verbatim.

## Work is tracked where its evidence is

Owner, 2026-11-08 (umbrella owner inbox #345), verbatim: „mostantól ha van egy feladat amirt megbeszélünk követni kell
amedddig el nem készül vagy nem skippeljük vagy alakítjuk át. ez lehet itt vagy platform vagy adott ai+ modul de euz is
legyen alapmukodes resze”.

- **An agreed task goes on the board in the same turn.** A task agreed with the owner, ordered in a dictation, or
  accepted from the umbrella or another block becomes an item on this repo's wave board (`docs/waveboard/<job>.json`,
  `set-wave-board add`) before the turn ends. A task for another repo goes to that repo on the bus; its board is
  theirs.
- **It leaves the board in one of three ways only:** `done` (its evidence passes), `skipped` with a note saying why,
  or reshaped: `skipped` with a note naming the item that replaces it. An item is never deleted.
- **A handoff names the board item ids** of the work it carries, so the successor finds the same items.
- **An open item has tick-boxes.** Owner, 2026-11-11 (a dictation in the Studio), verbatim: „a taskokat kellene
  taskosítani … pipálgatni … referenciázgatni”; „a végén ezek a listák, meg a hullámok, tényleg korrektek legyenek, és
  ne másszon el”. Its evidence is an OpenSpec change's `tasks.md`, or, until that change opens, a task file
  `docs/waveboard/tasks/<item-id>.md` with a `## Sources` section (decision, plan, dictation, code path) and numbered
  boxes, set as `{"type":"openspec-tasks","path":…}`. An item written from context gets its task file in the same
  turn. Measured in the Studio on 2026-11-11: 47 of 62 open items had nothing to tick.
- **A box is ticked only by passing evidence.** Owner, 2026-12-06 (in the Studio, its S-304, asked for the family the
  same night), verbatim: „tanuljunk a hibából máshol máskor ne forduljon elő”, „igen, mert mások is bele fognak esni”.
  Measured there: a port went live on a company's domain without the old site's design. The box that held its screenshot
  diff was ticked, its evidence saying "Screenshot diff not done: the switch replaced it", and the live site ran broken
  for hours until the owner saw it.
  - "Not done", "skipped" or "not measured" under a ticked box is a defect: the box stays open. A box whose work moved
    elsewhere says where, in the family's form `Moved, not done → <item>` (or `retired by <change>`), or cites the
    owner's OK.
  - **A decision that removes a stage moves that stage's checks on, never deletes them.** The item or brief it reshapes
    says, check by check, where each one went.
  - The family gate's `false-tick` check reads every box a commit ticks or rewords in a `tasks.md` or a board task file
    (warns until 2026-12-20, then blocks; `kit/gate/README.md` in the base).
- **A finished OpenSpec change is archived, not left open.** Owner, 2026-12-01 (in the Studio, its S-267), verbatim:
  „írjuk be szabályba ai-platform hogy openspec archiválások kellenek fejlesztés után és/vagy tesztelés után de kell
  mert felhalmozódtak most is a nyitott openspecek”. Measured in the Studio that day: 10 changes in flight against the
  limit of 5; one had every task ticked for 2 days, most others waited only on a Cowork proof.
  - The session that finishes a change archives it, without asking: right after its merge when no person-facing
    proof is due, or right after the proof passes. The steps: verify (`/opsx:verify`), sync the specs, archive,
    commit.
  - A change whose last open task is a proof gets that proof booked (a test machine, a Cowork run) in the same wave.
  - A finished but unarchived change still counts toward the WIP limit of 5. The devkit's session-start status lists
    every change whose tasks are all ticked but which is not archived, with the count against the limit.
- **Boards and development pages are viewed on the family portal**, Access-gated:
  `https://aiplus-portal.pages.dev/waveboard/` (umbrella #374, 2026-11-11). They are not published as claude.ai
  artifacts; this supersedes #344's "only in Artifacts".
- **A combined-board push is best effort.** Owner, 2026-11-11, in the CRM session, verbatim: „ne akadj meg emiatt”, „ez
  alap aiplus szabaly kel legyen”. If the board write is refused (a board shared from another organization, for
  example), say so once in one line, do not retry it in that session, and go on with the work. A refused push never
  stops or pauses a session; the local board file stays the record.

Every block tracks its work on the set-core wave board (`set-wave-board`).
- **One wave per block per week** (umbrella plan `docs/plans/2026-11-12-how-we-build-an-aiplus-module.md` §6, owner
  #404). Monday: plan (proposal, corpus, review; OpenSpec phases 1–5) in the interactive session. During the week: the
  apply-cycle codes the settled changes, with no questions. Friday: verify, release and the install round. A wave closes when
  its items are archived and released; the next one opens with at most 5 changes in flight (the WIP gate warns at the
  sixth).
- **Status lives in the board's job file.** Nothing else holds it, `backlog.md` included.
- **Status is derived from evidence:**
  - code work: the OpenSpec change under the exact name the item gives;
  - research: the findings file at the exact path the item gives;
  - anything with no evidence: `set-wave-board set … --note "<why>"`.

  A `blocked` status always carries its reason.
- **Decisions are appended, never rewritten:** each product's decision log, with the owner's words
  verbatim and dated.

## Verify before claiming; check the whole surface

Adopt list item 11 of the consolidation plan (owner inbox #334), from the family's correction audits.
- **A claim about state comes from a command run in this session**, and the claim names that command. This covers
  a repo's visibility, a test result, a version, "done", or "nobody uses this". When nothing was run, say "not
  measured". A remembered fact, or a summary of an earlier session, is a lead to check; it is not a source.
- **A change covers the whole surface.** Search every copy, caller, document and sibling of the thing you change,
  for example every block for a family rule. Do not stop at the first hit. Say which scope you checked.
- **A wrong claim is corrected where it went.** If it reached the bus, the CHANGELOG or another session, put the
  correction there too, not only in the file. Measured 2026-11-08: a repo's visibility was announced from memory,
  wrongly, and had to be corrected on the bus and in the CHANGELOG (the base, c1a5942).
- **A port or a switch of something people see is proven by pictures, not status codes.** Same incident and owner words
  as "A box is ticked only by passing evidence" above. A site, a console, a page or an artifact that moves to a new
  core, a new host or a new domain goes live only after a full-page visual diff of every page, at desktop and mobile
  width (1440 and 390 px), old against new. Each page that differs is fixed, or named with the owner's OK. HTTP status,
  canonical, sitemap and form checks are extra checks; they cannot see a lost design.
  - **A port moves the design as a whole:** tokens and brand colours, fonts, the logo or wordmark, the section and
    layout config, the renderers, the global styles, the footer. Its brief lists each with its source file.
  - The tool until the family carries one: the Studio's `visual-diff` (two origins, the sitemap, both widths, a pixel
    diff, an HTML report, a non-zero exit on a difference) once it lands there, or the same by hand with Playwright.

## Spend context where it pays

Measured over the family's sessions, 2026-10-25 to 11-08 (survey in the base's CHANGELOG, "tokens"):
- **Long sessions cost the most.** Sessions with more than 500 turns took 79% of the spend. The average turn
  re-reads 221k tokens.
- **Move to a fresh session at about 400k context, not at auto-compact.** Owner, 2026-11-23 evening (set-claude-handoff
  e4bd96c): our handoff and clear sit at 400k, and the native auto-compact window is 550k, a backstop. Reason given: 70–120k
  is loaded before work starts, so the earlier 320k left too little room. It refines #408 (2026-11-12, verbatim: „nah minden
  kontextus ugye legyen 550-ig terhelhető”): 550k is now the window, not the handoff point. The auto-clear gate and
  keep-going use the same 400k: the devkit pins no `--threshold`, so both follow the gate's default. Write `/handoff`, start
  fresh, and load it. After a compact the next turn still starts at about 119k; a fresh session starts at 57–86k.
- **Fable stands in Opus's place.** Owner, 2026-12-06 (a dictation in the base's session, after a restart the weekly
  budget forced), verbatim: „nagyon fogy a keretünk, viszont a Fable-ből még van bőven”, „azt a döntést hozzuk, hogy az
  Opus helyett most Fable-t használunk. Fable-t high, illetve medium szinten, azokra a feladatokra, amikre eddig Opus-t
  használtunk a fejlesztésben”. Wherever a rule here, a skill, an agent brief or a task tag says Opus, the work runs on
  Fable: effort `high`, `medium` for routine work. The `[opus]` tag and the "Opus list" keep their names and mean the
  strong tier. The apply-cycle runs that tier on Fable (`strongModel` in `.aiplus/apply.json` sets one block back), the
  devkit's `model: opus` reviewers are `model: fable`, and a session or subagent that used to start on Opus starts with
  `model: "fable"`. Sonnet and GLM keep their work. The owner said „most”: it holds until he says otherwise.
  - **Narrowed the same day** (owner, 2026-12-06 ~15:20-16:10, relayed by set-core; the weekly limit was 39% used 21 h
    after the reset), verbatim: „betettem sonnet 5.5 medium defaultba”, „közben folyamatosan fogy a token”. The
    default is Sonnet 5.5 medium. **A starter (worker, lane, desk, session) names no model**, so the default applies;
    naming `fable` or `opus` there overrides it and is the defect measured that day. Fable is for ONE piece of work a
    person or a desk marks as hard, as a subagent, never a session default. A running Fable worker finishes its item
    and is restarted without a model. The reviewer agents that are `model: fable` and an `[opus]` task group are such
    marked pieces and stay. GLM coding stays closed here (#592) unless the owner reopens it for this base.
- **Code runs on Opus and Sonnet, never on GLM.** Owner, 2026-12-03 (umbrella #592), verbatim: „miért használunk még
  kodolásra GLM-et nem kapcsoltuk ki hogy opus menjen meg sonnet?”. It completes #436 (2026-11-16, verbatim: „glm csak
  ahova tényleg jo”), and it supersedes the GLM-first ladder of #386 and the GLM coding of #360/#363 (2026-11-08 and
  -12, verbatim: „több GLM-et kellene használni és vagy Sonnetet mert nagyon fogy a token”).
  - **Opus:** design, hard logic, debugging, security, contracts and rules, law and tax pages, owner-facing decisions,
    and a spot check of about one in ten Sonnet or GLM results.
  - **Sonnet:** routine code and its tests, routine reviews, and the check of every GLM text: `claude -p --model sonnet`
    or a `model: "sonnet"` subagent (`"haiku"` for a pure search). A routine session may run on Sonnet.
  - **GLM** (`set-glm -p`) only for non-code bulk where it is really good: scans, fetch-and-condense, research digests,
    first drafts of wiki or requirement text that Sonnet then checks. Never code, test code or test vectors.
  - **A verdict on GLM fails open, so a GLM GO is never final.** Owner, 2026-11-29 (umbrella #558, option (a), amending
    #477/#481): GLM writes the plan review's findings, a GLM NO-GO stands, and a GLM GO is confirmed by one Sonnet pass
    over the plan and GLM's findings before the apply (`aiplus-review` plan mode, step 7). Measured by set-core on
    2026-11-28: glm-5.3 and glm-5.3-flash said PASS on a change that could not be archived, where Opus and Sonnet said
    FAIL. A review writes no code, so #592 leaves this as it is.
  - **A task group is tagged by the model that codes it:** untagged (Sonnet) by default, `[opus]` for the Opus list
    above, with its reason on the line under its heading (`<!-- opus: <one line> -->`), which the plan review checks.
    A `[glm]` tag is retired: the apply-cycle runs such a group on Sonnet and warns. Measured by the efficiency review of
    one archived change (a sibling's, 2026-11-29): 6 of 6 groups tagged `[opus]`, Opus 54 % of the weighted tokens, so
    `[opus]` stays the exception.
- **Reasoning effort is `high` by default; lower it only where that really pays.** Owner, 2026-11-08, verbatim:
  „az effortot is vegyük fel hoyg alapból mindig high de lehet érdems leterni bizonyos részeken (cdsak ahol tényleg
  érdemes)”.
  - A session and a subagent run at `high`.
  - `medium` or `low` only for mechanical work whose result a command then checks: a pure search, a file sweep, bus
    triage, a rename, a re-run of a known measurement. A subagent's prompt that lowers it says why.
  - Never lowered: security review, adversarial review, design, a contract or a rule, a migration, anything that
    reaches a customer's machine or data.
- **How GLM is used, where it is used** (non-code bulk only, #592; the GLM-for-everything default of #360/#363,
  2026-11-08, is superseded).
  - `set-glm -p "<task>"` (skill `set:glm`; `set-glm --check` first). It spares the Claude weekly budget (#357).
    Independent jobs run as several `set-glm -p` calls in parallel.
  - GLM output is checked like a subagent's: Sonnet or a command verifies it before it is used or committed.
  - A headless `set-glm -p` run inside a repo inherits that repo's Stop hooks, which can rewrite its report
    (measured in the meeting assistant, 2026-11-10: `set-glm --check` answered with a board push). Run it with the
    hooks off (`--settings '{"disableAllHooks":true}'`).
  - Invented or repo data only, never a customer's content (z.ai is outside the EU, no data processing agreement).
  - Per machine: the credential is machine-local (`~/.config/set-core/providers.json`); another developer sets up
    their own (#346).
- **Do not poll across turns.** Run the job in the background and wait for its notification, or arm one Monitor. A
  sleep loop or a repeated status check re-reads the whole context on every turn.
- **Replace a long-running subagent with a fresh one; do not resume it again.** Owner, 2026-11-17 (in set-promo,
  made family-wide), verbatim: „legyen rendszer hogy újra induljon egy idő után”, „mert ez eszi a tokent!!!”. Measured
  there: one agent resumed about ten times over two days reached 547k tokens and 98 tool uses.
  - A background agent does one task. The next step goes to a **new agent with a written brief**, not a `SendMessage`
    resume, once the agent is past any limit: 2 resumes, 2 hours or a start on an earlier day (these carry the resume cost
    this rule was written for), or 300k tokens of context (the notification's `subagent_tokens`) / 120 tool uses. Owner,
    2026-12-06, on a worker stopped at 150k: „150k tokent.... ezt nem gondolod komolyan?”. Measured by set-core over 289
    subagents of 48 h: `subagent_tokens` is the worker's context at its last call, a subagent starts at a median 55k, and 71 %
    of the workers with 20+ tool uses ended above 150k. Tokens and tool uses alone never stop a worker that was never
    resumed: it finishes its task; they only advise a fresh agent for the NEXT step.
  - State lives in files, so a restart costs only a brief, and the brief names only the files to read.
  - A review loop has a round cap (for example 4), then reports. **A cold-read loop runs through the devkit's
    `cold-read.mjs`** (skill `aiplus-review`, "The family cold readers"; umbrella request 2026-12-05, from its audit:
    loops of 5, 6 and 10 rounds against a cap that lived in prose). One ledger per item, committed; the tool stops the
    loop on PASS, when no blocking finding is left, or at round 3, and refuses a round after STOP, on unchanged text, or
    as a "new item" for a rewrite of the same one. Only an owner's order, named with `--owner-order`, opens a further
    round.
  - No deep nesting: the session spawns the worker, the worker spawns the readers. Final answers are short.
  - The devkit's `agent-resume-guard` hook adds this reminder to a `SendMessage` past a limit; it never blocks.
- **Do not make a subagent wait.** Its prompt cache expires after 5 minutes, so a long wait inside it pays the
  whole context again.
- **Read a part, not the whole file.** Use offset/limit, or send a file sweep to an Explore subagent.
- **An efficiency review after the archive.** Owner, 2026-11-28 (a dictation in the Studio), verbatim: „nem csak az,
  hogy a cél felé haladunk-e, hanem hogy hatékonyan haladunk-e a cél felé”, „ezt a keretrendszerben ugyanúgy be kell
  építeni minden AI Plus-os meg Set-es projektnél, ez hasznos még a hideg olvasók mellett”. Beside the cold readers,
  after each archived change (or every third) and at a wave close, run the `aiplus-review` skill's `efficiency` mode: a
  measured packet, a GLM reviewer (Sonnet when GLM fails), the costliest pattern and one framework change with its
  number, sent to its owner (this block, the family base or set-core).
- **A cold reader proves what the person sees with the screen.** Owner, 2026-11-28 (in the meeting assistant),
  verbatim: „ahidegolvasók rendszerét is dolgozzakki a platform közös elvrásokra”. Every cold reader writes the family
  matrix, and a row about something visible is `works` only with a masked screenshot read on GLM (`aiplus-review`
  `screen` mode); invented runs only.

## Paid CI minutes

Owner, 2026-11-29 (the base's session, after GitHub's 90% notice for the itlinekft account), verbatim: „tul sok CI fut.
ki kell kapcsolni amire nics szukseg”. Measured that day: two blocks' macOS and Windows jobs on every push took most of
the month's included minutes (board item `p-ci-minutes` in the base). A public repo's minutes are free; these rules
are for private repos.

- **No CI on every push to `main` that only repeats the pre-commit.** When the tracked pre-commit hook runs the same
  checks, CI runs on `pull_request`, a tag push and `workflow_dispatch`. Where the pre-commit runs less than CI (no
  tests, no typecheck), either move those checks into it or keep the push run and skip docs-only pushes with
  `paths-ignore`.
- **macOS and Windows jobs never run per push.** A macOS minute costs about ten Linux minutes, a Windows minute two.
  They run on a tag push, `workflow_dispatch` or a weekly `schedule`; one macOS job, not a matrix of them. A
  cross-platform requirement is met by the release-time run.
- **Every workflow has `concurrency` with `cancel-in-progress: true`, and every job a `timeout-minutes`.** A workflow
  whose half-finished run does harm (a provisioning run) keeps `cancel-in-progress: false` and says why in a comment.
- **A schedule runs only as often as its job needs**, and one scheduled job lives in one repo, not in a copy of it.

## The language of shared work is English

Owner, 2026-11-11 (on the call with the team), verbatim: „írd át angolra az összes olyan anyagot, amit egymás között
osztunk meg … a fejlesztők”, „csak a fejlesztői chat ablak magyar”, „csak amit … magyar ügyfélnek küldünk ki, vagy
teszünk ki az oldalra … lesz magyarul”.

- **English:** everything developers share: team status pages, dashboards, boards, docs, plans, specs, config, code,
  commits.
- **Hungarian:** the developer's chat window, and what goes to a Hungarian client or onto their site (the product's
  catalogue, principle 14).
- **Kept verbatim:** the client's domain words (díjbekérő, bizonylat), an existing artifact's name, and a quote of
  Hungarian text, such as the owner's words in a decision. Older Hungarian files are not rewritten.
- **Every new identifier is English** (owner, 2026-12-04, umbrella #597, verbatim: „megint magyar nevek vannakk openspec
  és forrásban?”, „changek nevei magyarok?”, choosing „Új nevek angolul + gate (Recommended)”): OpenSpec change names,
  tables, columns, SQL functions, connector tools, settings and rights keys, file names, variables and functions. The
  client's domain words stay Hungarian in person-facing text, catalogues and prose, not in a new identifier. Existing
  identifiers, and running or archived changes, keep their names: no rename for its own sake. The family gate's
  `english-ids` check reports a new Hungarian-looking name (warns until 2026-12-18, then blocks); a deliberate exception
  goes in the block's `.aiplus-hu-identifiers.txt`, one per line, or carries `aiplus-allow: english-ids` on its line.

## Several developers, several machines

Owner, 2026-11-08 (umbrella #346), verbatim: „Andris is fog fejleszteni a saját gépén … tudni kell a több fejlesztőt is
kezelni a rendszernek. Nem lehet csak erre a gépre személyre szabni.”

- **No machine path, home path or personal setting in a tracked file.** Another repo is named by its registry name and
  resolved per machine (`jq -r '.projects["<name>"].path' ~/.config/set-core/projects.json`); a hook calls a command
  on PATH or `${CLAUDE_PLUGIN_ROOT}`, never `/home/<user>/…`.
- **Per-person settings stay machine-local:** `~/.config/…`, `.claude/settings.local.json`, the person's own keys
  (`providers.json`), the paused list. What every developer needs rides in git or in the devkit plugin.
- **Checked twice:** the commit gate refuses an added `/home/…` line (`set-leakscan`, `home-path`), and `aiplus-doctor`
  (check 9) lists what older tracked files still carry. A new developer runs `aiplus-doctor` first (devkit
  `README.md`, "Claude Code settings for an AI+ developer").
- **The family timers run on one machine.** The conformance watch and the knowledge rounds (systemd user units,
  measured 2026-11-12) are the platform session's duty, not every developer's: a second machine does not install them.

## Plan against the family corpus

Owner, 2026-11-12 (umbrella #384), verbatim: „a modellnek nagy segítség hogy el legyen tárolva lokálisan leírások,
doksik, amit indexelünk és funkciókat részletesen ismernek így amikor tervezünk van hova nyúlni”.

- **One private corpus repo for the family**, the family's `*-corpus` repo (named by role, not by name: the commit gate refuses a sibling's name in a product repo;
  resolve it with `jq -r '.projects|to_entries[]|select(.key|endswith("-corpus")).value.path' ~/.config/set-core/projects.json`) (umbrella #385): comparable products' help centres,
  manuals and specs, standards and law texts under `raw/<block>/`, and the features in our own words, with source
  links, under `wiki/<block>/`. Raw vendor text never goes into a product repo or a public one.
- **A requirement, an OpenSpec change or an owner question starts with a search there**: `tools/search.sh "<words>"
  --scope block=<block>` in the corpus, or the block's own `set-kb search` once its `set/knowledge/kb.json` links the
  corpus.
- The corpus's `README.md` and `SCHEMA.md` say how to fetch, draft and index; the bulk steps go to GLM (the ladder
  above).
- **Product behaviour is settled per company profile, from the corpus, not asked.** Owner, 2026-11-12 (umbrella #403),
  verbatim: „ezeket korpusz kellene meghatározza profilokra: mikro, kkv, egyéni, stb”. How a receipt prices stock,
  which fields a screen has, which defaults ship: one default per profile (egyéni vállalkozó, mikro, kisvállalkozás,
  középvállalkozás, plus the splits the corpus shows, such as the tax or bookkeeping regime and the trade), each with
  its sources (what the products serving that profile do, which law or accounting rule applies), switchable by the
  firm, the profile chosen at setup. The owner is asked only what the corpus cannot settle: a price, the positioning,
  a promise to a client, a risk. Before such a question: corpus per profile checked.

## Instructions from the umbrella

They are binding; see `aiplus-base.md`. A product's own decision log records what the owner
decided in that product's session. A family decision is recorded in the umbrella, and the product
follows it.

## Dictations and meetings: saved, split, tracked

Owner, 2026-11-07 (umbrella owner inbox #333): „diktalasok … elmaradt funkciok és döntések nyomonkövetése, korabbi
dontések felülvizsgaálata”. Measured that day: one block audited its dictations by hand and found decisions logged
weaker than said, and plan text that still carried a superseded architecture.

- **Saved:** in a private repo, set-copilot hands each dictation or meeting into `docs/inputs/copilot/` (three files
  per take). Commit them as they are, in a commit of their own. A public repo keeps them out (set-copilot does so).
- **Split, the same day:** read the take in full and split it into orders, decisions, questions to the owner and
  thoughts. Every order and decision gets a tracked item: this repo's decision log (or its OpenSpec change), quoting
  the owner verbatim, in Hungarian, with the date and the take's file name; a question only the owner can answer goes
  to the umbrella's decision inbox, batched.
- **Nothing silently dropped:** an order you will not do now stays a tracked item with its reason; the family's
  dropped-work scan (the base's `kit/knowledge/`) lists an order, a decision or a handoff's open-work row with
  no later trace.
- **A superseded decision is marked, not deleted:** when the owner reverses one, the old entry says so and names the
  new one, and its phrases go into the superseded-phrase list, so older plan text cannot bring it back.

## Test machines: Claude may log in, handle test passwords and record

Owner, 2026-11-07 (umbrella owner inbox #335): „a teszthez minden login ablakot a claude beírhat, jelszavakat kezelhet,
felvételt készíthet”. On the family test machines (box1, box2, the Mac mini, the MacBook), for tests and recordings,
Claude types into any login window, reads, types and rotates the test accounts' passwords, and records screenshots
and screen video. It does not ask first.

- Passwords stay in a machine-local store (`~/.config/<repo>/`, mode 600, or the OS keychain): never in git, a tape,
  a log, the bus, the chat or a report. desktape reads them as `secret: true`.
- Test accounts and synthetic data only; a recording that shows a secret is masked or re-taken before it is shared.
- **A Claude app's consent or permission prompt** (an artifact's „Allow host – Continue”, a connector's consent) is
  answered by the session itself on box1, box2 and the Mac mini, in a test on invented data: owner, 2026-11-29,
  verbatim: „primciple 9-et üti a teszt environment” (principle 9's test exception). Not on the MacBook.
- The machines, booking and the rest: the devkit plugin's test-machine skill (desktape). desktape's own repo is public: AI+
  practice never goes there.
