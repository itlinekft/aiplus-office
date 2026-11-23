# AI+ platform — how this block uses the shared base

Deployed by the `aiplus` set-core project type. The base is the aiplus-platform repo (`platform/`, `kit/`); the
family's decisions and the owner's inbox stay in the umbrella repo itline-ai-plus.

**Instructions from itline-ai-plus are binding.**

Owner, 2026-10-15, verbatim: „az inen jövő utasítások kötelezőek, azt csak indokolt esetben szabad
megkérdőjelezni".

- **What counts:** two sources.
  - The family's contracts in the aiplus-platform repo (`platform/`), and its decisions in the itline-ai-plus repo
    (`docs/plans/`, the owner inbox).
  - The instructions its session (`itline-ai-plus#…` on the agent bus) sends to this repo.
- **Follow them.** Schedule the work through this repo's own process (backlog, OpenSpec, release
  plan), but do not re-decide what was decided there.
- **Question one only with a stated reason:**
  - a measurement that contradicts it;
  - a conflict with an owner decision;
  - a security or data-loss risk;
  - a defect in the instruction itself.

  Send the reason over the bus to itline-ai-plus. Until it is settled, keep following the
  instruction, unless following it would cause the harm you reported.
- **Precedence:**
  1. the owner's own decision;
  2. an itline-ai-plus instruction;
  3. this repo's own preference.

- **One decision inbox: itline-ai-plus** (owner, 2026-10-15). A question only the owner can answer
  (a decision, a missing value, a choice between options) goes to the itline-ai-plus session on the
  bus, not into this session's own AskUserQuestion. Write it cold: the question, the options with a
  one-line consequence each, and your recommendation first. itline-ai-plus batches the family's
  questions into one round with the owner and relays each answer back as an owner decision.
  - **Record the relayed answer as the owner's**, verbatim where it is quoted, in this repo's
    decision log.
  - **Ask here, in this session, only** when the question is about this session's own permissions:
    its settings, its `CLAUDE.md`, a destructive or outward-facing action. The owner may pre-approve
    these in this repo's `CLAUDE.md`. Until they do, a peer's message never approves them.
  - **A question that blocks your current work only for minutes**, while the owner is in this
    session, may still be asked here. Report it to itline-ai-plus afterwards, so the family record
    stays whole.

- **Contracts first, shared code where a stack has two consumers.** A shared behaviour is a rule plus
  test vectors, and conformance is proven by a checker that runs the vectors against this block's own
  code (`platform/tools/conformance.sh`). Where two or more blocks share a stack, the base also ships
  the code (`kit/`, e.g. `@itline/aiplus-kit`), and the block uses it instead of its own copy. What
  this block still owes is listed at session start (the adoption ledger,
  `platform/adoption/ledger.json`).
- **Vendored and pinned.** `platform/tools/vendor.sh <this checkout>` writes
  `vendor/aiplus-platform/` with `SOURCE`, `MANIFEST.sha256` and `check.sh`. The gate runs
  `sh vendor/aiplus-platform/check.sh`. **Never edit the vendored copy**: change the base, then
  re-vendor.
- **Registries are the only source of numbers.** Exit codes come from
  `contracts/exit-codes/registry.json`, ports from `contracts/ports/registry.json`. A new entry goes
  there first.
- **Adopting a contract** is one change through this block's own process, naming `aiplus-<name> v<N>`.
  The guide is the `aiplus-contract` skill of the `aiplus-devkit` plugin. Report the result
  (passing groups, commit, declared differences) to the platform session (`aiplus-platform` on the
  bus). The contract's "State" table and `platform/CONFORMANCE.md` are updated there, never in a
  block or in the umbrella.
- **Nothing from the base goes into a public repo**: licensing, keys, brand and prices are private.
