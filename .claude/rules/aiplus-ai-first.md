# AI+ family — the AI holds the product, built on today's Claude

Deployed by the `aiplus` set-core project type (aiplus-platform `devkit/`). Edit the family's version in
aiplus-platform, not this copy: a re-init replaces this file. It names no sibling repo on purpose (the commit gate,
`set-leakscan` `consumer-name`); the block that proposed it is the family's site builder, its decision S-234.

Owner, 2026-11-27 (a dictation in the site builder; he said the platform needs it too), verbatim: „úgy fejlesztünk
funkciót, úgy hozunk át funkciót, CMS-ből, korpuszból, bárhogy, amit nálunk megcsinálunk, hogy az tükrözze a Claude
Desktop, a Claude felhasználásnak a jelenlegi legjobb bevált megoldásait, tehát nehogy régi technológiákat
implementáljunk feleslegesen, meg régi rossz módon”, „mindig törekszünk az artifaktokra, ahol tudunk”, „nem a CMS-be
tesszük az AI-t, hanem az AI-ba tesszük a CMS-et, tehát ezt ilyen alap direktíváknak mentsd el”.

It sits on principle 17 (the person has a paid Claude plan, so the plan's features are there to build on) and principle
9 (the person's act stays the person's).

## The directives

1. **The AI holds the product.** The person works in their own Claude: Desktop, Cowork, Claude Code, Claude Design. The
   block is what that Claude reaches: MCP tools, skills, a plugin, the block's own store. A function is designed as
   "what the person asks their Claude, and what Claude then does", not as a form or a settings page with an AI button
   on it. The product is not wrapped around the AI; the AI is given the product.
2. **Today's Claude, not yesterday's technique.** Before building a function, above all one taken over from a
   comparable product or from the family corpus, name the current Claude feature that carries it best and use that:
   an artifact (also as an app that keeps data and calls connectors), a Cowork task, a skill, an MCP tool or MCP app,
   Claude Design, a connector, a scheduled task. Re-implementing what Claude itself already does (an in-product
   editor, a chat box, a text generator, a template wizard, a report builder) is the old way and needs a stated reason.
   - **Checked against Anthropic's current documentation**, with the date. Claude changes fast: a remembered feature
     list, or a research page from an earlier month, is a lead to check, not a source (`aiplus-working-rules.md`,
     "Verify before claiming").
   - Our own products come before an outside tool (`aiplus-products-first.md`); a Claude feature comes before code of
     our own that does the same.
3. **Artifacts wherever they fit, for what the person sees and uses:** a preview, a report, a form, a gallery, a
   dashboard, an approval page. This is about the product. Developer material (wave boards, team pages, development
   reports) stays on the family portal (umbrella #374).
4. **The block keeps what only it can do.** What stays ours is what Claude cannot do alone: the person's data held
   locally, the contracts (licence, secrets, protection, exit codes), deterministic checks, the Hungarian domain
   rules. That part is a thin, tested layer the person's Claude calls; it is not a second user interface beside Claude.

## How it is checked

- **A plan, a proposal or an OpenSpec change** that adds or takes over a function says in its proposal, under
  "AI first": which Claude feature carries it and the date it was checked against Anthropic's current documentation;
  what the block itself adds (directive 4); and, where it builds its own screen, editor or generator anyway, the reason
  a Claude feature does not carry it. A change with no person-facing function says so in one line.
- **The plan checker** (`aiplus-plan-checker`, the `aiplus-review` skill's plan mode) judges it: a function built the
  old way where a current Claude feature would carry it is a finding, and so is a feature claim with no dated check.
- A block may add its own specifics in its own rule file (no `aiplus-` prefix): its infrastructure, its hosting lines,
  its content model. Those are not family rules.
