# AI+ family — our own products first

Deployed by the `aiplus` set-core project type (the family base's `devkit/`). Edit the family's version in
the base, not this copy: a re-init replaces this file. It names no sibling repo on purpose: the commit gate
(`set-leakscan`, `consumer-name`) refuses one in every product repo, so the products are listed in one map in the base,
its `devkit/capabilities.md` (resolve the base by its role, the one registry key ending in `-platform`:
`jq -r '[.projects|to_entries[]|select(.key|endswith("-platform")).value.path] | if length == 1 then .[0] else error("not exactly one -platform key") end' ~/.config/set-core/projects.json`).

Owner, 2026-11-23 (dictation part 4, umbrella rule 06296349), verbatim: „mindig csak az adott kontextben saját IQ-ból
válaszolsz, és valójában észre se veszed, hogy mondjuk van ehhez egy termékünk, vagy csináltunk már hasonlót, vagy volt
megbeszélés, vagy decision”, „nagyobb látókörben gondolkozzál, megtaláld az összefüggéseket. Ne kelljen megmondanom”.
Asked for every AI+ repo and every developer's machine: „csak ebbe a projektbe, vagy a többibe is?”.

**Why it happened:** the search rule (`ask-after-searching.md`) fires before a question to the owner. Nothing fired when a
plan or a readiness list wrote down a route. Measured in the umbrella: a run sheet named an outside web brief for a page
that the family's own page builder makes, and the wording was copied forward without asking which of our products does
the job.

## The step

Whenever you write a route into a plan, a proposal, a run sheet, a readiness list or a demo scene, and whenever a step is
"missing":

1. **Name the capability in one verb:** make a web page, sign in, drive a screen, search mail, send mail, record a take.
2. **Look it up in the map** (`devkit/capabilities.md` in the base). If one of our products does it, that is the route.
   In a demo it is **shown**: we use our own products on camera, and that is free proof.
3. **Search on the verb**, in Hungarian and English: `set-kb search` here, and the family search (skill
   `aiplus-family-kb`). Someone may have done it already.
4. **Only then name an outside tool or a hand-off**, with the reason ours does not fit: measured, or asked of that
   product's session on the bus.

## The map stays in one place

- The map is the base's `devkit/capabilities.md`. No repo keeps its own copy, so it cannot drift.
- A capability the map lacks, or a row that is out of date: tell the platform session on the bus (the base's registry key),
  or open a pull request against the base. A new product adds its row in the change that registers it.
