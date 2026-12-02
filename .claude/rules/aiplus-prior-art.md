# AI+ family — prior art first

Deployed by the `aiplus` set-core project type (the family base's `devkit/set-core/`). This generalises the
meeting assistant's rule of 2026-10-09 (check the privacy gateway block for an example, pulled fresh) to
the whole family. Edit the family's version in the base, not this copy: a re-init replaces this file.
It names no sibling repo on purpose: the commit gate (`set-leakscan`, `consumer-name`) refuses one in every
product repo, so a sibling is described by its role.

**Before designing or implementing anything** (an OpenSpec proposal, a spike, an ADR, a script), check
the family for prior art, and say what you found or that there is none:

1. **The shared base**, its `platform/` and `kit/` (resolve the base with
   `jq -r '[.projects|to_entries[]|select(.key|endswith("-platform")).value.path] | if length == 1 then .[0] else error("not exactly one -platform key") end' ~/.config/set-core/projects.json`):
   - `principles.md`, `building-block.md`;
   - `contracts/` (console auth, licence and fingerprint, installer, release, secrets, config,
     ports, diagnostics, Claude surface, copy protection, exit codes, UX language);
   - `installer-kit/`, `release-kit/`, `console/shell/`.

   Where a contract covers the behaviour, **follow it and pass its vectors**; do not write a second
   rule.
2. **The sibling blocks**: every registered `aiplus-*` repo. A sibling may be ahead on shared ground.
3. **The family's knowledge**, not only this repo's: `python3 <base>/kit/knowledge/family_kb.py "<topic>"`
   searches every block's decisions, docs and specs, the session handoffs of every AI+ family repo on this machine
   (`aiplus-*`, the umbrella, the base, the Studio; owner, 2026-11-08: „fontos ai+ a scope nem minden régi projekt a
   gépen!!”: never the machine's other projects) and the owner's dictations (owner, 2026-11-07: „kb_search akár cross projektekből tapasztalat nem csak adott projectben
   keresés”). Query in Hungarian and English; cite a decision that answers the question instead of asking again
   (skill `aiplus-family-kb`).
4. **The family corpus**, the family's `*-corpus` repo (named by role, not by name: the commit gate refuses a sibling's name in a product repo;
   resolve it with `jq -r '.projects|to_entries[]|select(.key|endswith("-corpus")).value.path' ~/.config/set-core/projects.json`): comparable products' documentation, standards and law texts, with the
   features in our own words under `wiki/<block>/` (owner, 2026-11-12, umbrella #384/#385).
   `tools/search.sh "<words>" --scope block=<block>` there, before a requirement, an OpenSpec change or an owner
   question. A product repo never holds the raw vendor text.

**Pull first, every time.** The `aiplus-devkit` plugin's hook pulls the family (`pull --ff-only`)
before every planning skill. Without the plugin, pull by hand. A failed pull (a dirty tree, a diverged
branch, offline) is reported as "the check ran on a possibly stale checkout", never "fixed".

**Resolve paths per machine**: `jq -r '.projects["<name>"].path' ~/.config/set-core/projects.json`.
Never write a path into a tracked file.

**Read, do not change.** Every sibling repo and the base belong to their own sessions. Reuse means
following the contract, or copying the pattern and naming its source in the proposal. A change to a
shared rule is built in the base on a branch and merged by the platform session (its `CONTRIBUTING.md`).
