# Our own products first: map every step to the family before choosing a route

Owner, 2026-11-23 (dictation part 4, after the Gmail video's recipe page was planned as an itline-web brief when AI+ Studio
makes pages): „mindig csak az adott kontextben saját IQ-ból válaszolsz, és valójában észre se veszed, hogy mondjuk van
ehhez egy termékünk, vagy csináltunk már hasonlót, vagy volt megbeszélés, vagy decision”, „nagyobb látókörben
gondolkozzál, megtaláld az összefüggéseket. Ne kelljen megmondanom”.

**Why it happened:** the search rule (`ask-after-searching.md`) fires before a question to the owner. Nothing fired when a
plan or a readiness list wrote down a route: the 2026-11-20 run sheet said „itline-web brief”, and that wording was
copied forward without asking which of our products does the job.

## The step

Whenever you write a route into a plan, a run sheet, a readiness list or a scene (and whenever a step is „missing”):

1. Name the capability in one verb (make a web page, sign in, drive a screen, search mail, send mail, record a take…).
2. Look it up in the map below. If one of our products does it, that is the route, and in a demo it is **shown** (we
   use our own products on camera; it is free proof).
3. Run `set-kb search` and the family search (`aiplus-family-kb`) on the verb, Hungarian and English: someone may have
   done it already.
4. Only then name an outside tool or a hand-off, with the reason ours does not fit (measured or asked of its session).

## Capability → our product (keep it current; the full list is the umbrella project map in itline-ai-plus)

| Capability | Ours |
|---|---|
| Make or change a web page, a landing page, a menu, a social post | **AI+ Studio** (`itline-ai-studio`; itline.hu itself still on itline-web's older Studio until stb-607) |
| A test sign-in, a password or a token into a field | **devauth** (`itline-ai-devauth`), never typed by a model |
| Drive a Windows or Mac screen, record a screen take | **AI+ desktape**; a desktop program through its UI: **AI+ pilóta** |
| Search the office's own files and mail | **AI+ Kereső** |
| Meeting notes, a live transcript, dictation | **AI+ Meeting Asszisztens** / `set-copilot` |
| Sensitive data leaving for a model | **AI+ Adatvédelmi átjáró** |
| Bank data, invoices, CRM/ERP work, company lookups | **AI+ Bank**, **AI+ Számlázó**, **AI+ Ügyvitel**, **AI+ Cégadat** |
| Office documents, Hungarian spelling | **aiplus-office** (free module), **aiplus-helyesiras** |
| Send an e-mail | the mail route of the global CLAUDE.md |
| Talk to another session | `set-agent-comm` (`sac`) |
