# Search what was already decided or said before asking the owner

Owner, 2026-11-21, verbatim: „ezekre nem tudod a valaszt miért negem kérdezel? nicns elég info korabbi dfötésekből?”,
„kontestbe be kellene olvasni”, „a dontési mechanizmusba be kell tenni ezt a korabbi dontesek megviszgalatasa”, „de nem
csak decisiont hanem lehte hogy beszelgetest is kellene szintetizalni. kbserach pl stb”, „érted ugyanazokat a döntéseket
fusun tök feleslegesen”. The point: a decision once made is not run past the owner again. The owner ordered the rule
into every AI+ repo the same day („ird bele itt egy külon agenttel mindne ai+ -ba az a biztos”).

Measured the same morning in one block: of eight questions batched for the owner, four were already answered (an
alert mail on a failed daily run, writing to the family research corpus, the person's read-through of test fixtures,
and a rule the owner had given in the same conversation). The family rule "settle first, then batch"
(`aiplus-working-rules.md`) was in force and was not followed, because nothing made the search a step.

## The step, before every question to the owner

This covers an AskUserQuestion, a `NEED INPUT:` line, and a question sent to the umbrella's decision inbox.

1. **Decisions:** read this repo's decision log, if present (the plan or decision file its `CLAUDE.md` names) into context, at least every row on the topic and every row
   since the last time it was read in this session. A grep alone is not enough: an answer often sits in a row about
   another topic (a row filed under alerting can hold the answer to a question about a timer). Also check
   the repo's decision-points log, if present, which holds every earlier AskUserQuestion with its options and the answer.
   The family's owner decisions sit in the umbrella (itline-ai-plus `docs/decisions/owner-decisions.md`); the family
   search in step 3 reaches them.
2. **Conversations:** synthesise what the owner said, not only what was logged:
   - this conversation, including the summary of its compacted part;
   - the session handoffs the handoff skill writes, if present;
   - the dictations (the copilot dictation folder, if present).

   An order said in a dictation or a chat and never logged still binds.
3. **Search:**
   - `set-kb search "<topic words>"` over this repo;
   - the family search (`aiplus-family-kb` skill) over the other blocks' decisions, handoffs and the umbrella's owner
     inbox;
   - the family research corpus (`itlinekft/aiplus-corpus`) for product defaults, where this block has a folder there.

   Search in Hungarian and English.
4. **Standing approvals and memory:** this repo's `CLAUDE.md` (its standing approvals, if it has any), the memories in
   `MEMORY.md`, and the repo's rules.

## Then

- **Answered:** act on it, and cite the source in the report or the commit (the decision's id or date). Do not ask
  again to confirm.
- **Partly answered:** ask only the missing part. Name what settled the rest.
- **Not answered:** ask. Each question's text says in one line what was searched, so the owner sees it is new. For
  example: "Not settled by this repo's decision log, the handoffs, or set-kb search 'X'."
- **Unsure whether an earlier answer still covers the case:** say which decision you would apply, and why it may not
  fit, in the same question. Do not leave it out.

This step does not replace the exceptions in the family working rules (`aiplus-working-rules.md`): an outward,
irreversible or permission step outside the standing approvals is still asked at the time, even when a similar one
was approved before.
