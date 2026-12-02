<!-- GENERATED from the family base's platform/principles.md by devkit/set-core/sync.sh.
     Deployed by the aiplus set-core project type. Edit platform/principles.md, then re-run sync.sh. -->

# AI+ family principles

Every building block of ITLine AI+ follows these. Principles 1–13 are **measured** in both products
(2026-10-13). The evidence is in the umbrella's `docs/plans/2026-10-13-review/` and
`docs/plans/2026-10-13-aiplus-shared-base.md` §6.4. Principles 14–18 are decided family rules the
products are adopting, and `platform/CONFORMANCE.md` tracks 14. A new block starts with all of them.
The `devkit/` module deploys this file into each product repo as a rule; no product had it deployed
on 2026-10-15. Edit it **here**, never in a product's copy.

1. **Local first; exposure is an explicit decision.** Bind to loopback by default. Make no egress the
   person did not ask for. Alerts stay on the machine. Where something does leave the machine, the
   product says what and where: with the gateway on, the model calls are protected, but what is
   *spoken* in a meeting still reaches the speech recogniser.
2. **Fail closed where silence would act wrongly, fail open where it would only cost availability.**
   Protection seams, licence evaluation and config parse errors stop. Refresh, logging, metrics and
   alerts never break the product. An undeclared or ambiguous setting resolves to the **protected**
   reading, with a warning that names the one-field fix (the meeting's wall audience: an over-redacted
   wall is an annoyance, an under-redacted one is the failure).
3. **A secret never appears.** Not in config, logs, repr, status JSON, the conversation or a support
   bundle. Name its source, never its value. Secret files are owner-only (0600 in a 0700 directory) and
   are replaced atomically.
4. **The person's data is the person's.** Transcripts, vaults, traces and caches live under the
   current user. They are never readable by another local user, never in a shared temp directory, and
   are kept only as long as a stated retention allows.
5. **Verify before changing anything; refuse, never improvise.** Check the manifest first, verify
   before writing, allow one writer.
6. **Every refusal names the way out**, in a fixed sentence that never echoes the request. Exit codes
   come from the family registry (`platform/contracts/exit-codes/`).
7. **Reads are never gated.** Existing data stays readable in every licence state. New work is gated by
   default.
8. **Diagnostics report, never repair.** Observability must not break the product, and a log record
   carries codes and counts, never free text that could hold the person's content.
9. **The person's act stays the person's.** Privileged steps, sign-in and the person's own meeting are
   done by the person; the product prints the command. **The test environment is the exception** (owner,
   2026-11-29, in a product session, verbatim: „ezt neked fel kell tudni hozi és még meg is valaszolni devauth és
   desktape ezt tudnia kellene”, „primciple 9-et üti a teszt environment”): on a family test box (box1, box2,
   the Mac mini), in a test on invented data and test accounts, the session brings up and answers a Claude app's
   consent or permission prompt itself, with desktape and devauth (the devkit plugin's test-machine skill, desktape, §3). Principle 9 still
   holds on a customer's machine, on the owner's own machines and accounts (the MacBook), for real data, and for
   anything outward.
10. **Another product's config is not ours to replace.** Read it; never overwrite it. A shared file has
    one owner.
11. **Pin every build input; release only from a commit; sign the release; ship an open box.** A release is
    signed (C5); a development build may skip signing when that makes it faster, a release never does. The box
    is **open** (C13 v2; owner, 2026-11-19, verbatim: „legyen nyitott doboz és ez platform szabály is lesz. nem
    csinalunk zart dobozt felesleges”): a release ships readable code, never obfuscated or shrunk to hide it, and
    the installer is open too. A customer's own custom build is open as well and lives only in that customer's
    private repo. Where a licence applies, it is bound to the release as C3 says.
12. **Closed whitelists** for envelopes, wire bodies, answer shapes and record fields.
13. **Tests are part of the feature.** A behaviour two blocks share gets test vectors here, and each
    block passes them.
14. **Human-facing product output is Hungarian, from keyed catalogues; code and logs are English.**
    The AI-surface copy (tool descriptions, server instructions) is Hungarian by default too, with a
    setting `hu` / `en` / `both` (C12; F10, decided 2026-10-15: „magyar piacra indulunk először").
15. **No unmeasured privacy or legal claim.** One family list of banned claims: „anonimizált", „100%",
    „GDPR-tanúsított / -megfelelő / -kompatibilis", „nem megy ki adat", „a hangot nem mentjük". No customer
    names or real personal data in git. Real content (a meeting transcript, a customer's text) stays
    in a gitignored folder; commit a summary, and from a real-data run keep only the numbers. Projects
    are named, never pathed. Numbers come only from a command. A measurement set that rules were tuned
    against is used up: a new one is written by a separate agent with no access to the engine.
16. **The console reflects the product, in the same change.** A feature the console does not show is
    unexplained to the owner and the customer. A change that adds or alters behaviour carries a
    console task, or states in its proposal why none is needed. In particular:
    - a new config field is shown in the effective-settings view, or listed as deliberately hidden
      (secrets only);
    - a setting that weakens protection gets a warning there;
    - a new audit or log field is shown or aggregated, or named as internal;
    - a change to what is protected updates the plain-language description of the mode.

    The gateway enforces this at `/opsx:verify` (`scripts/check_console_decision.py`, owner,
    2026-10-10: „legközelebb a fejlesztés része legyen"). It is the family rule now (console rows,
    agreed 2026-10-15).
17. **The person has a paid Claude plan.** Pro, Max, Team or higher is the baseline for every AI+ product's user
    (owner decision #364, 2026-11-09, verbatim: „free claude plan nem számít ezt engedjük el fizetős kell ez alap").
    A gap of the Free plan (connectors in artifacts, for example) is not designed around; the product states the paid
    plan as a requirement, in its install text and its listing.
18. **Open source by default, with a private twin.** Every AI+ module's new versions are Apache-2.0 (owner #474,
    2026-11-19, verbatim: „alapból nyílt rendszerek minden is, és opensource max Apache licensszel”); a version
    already released under MIT stays MIT, and work made for one client stays that client's. Only ITLine's own mass
    provisioning stays closed (#475). Every repo that opens has a private twin for meetings, decisions and other
    internal material (#476, verbatim: „kell minden reponak privazt repo is ahol megebszélések, belső anyagok lesznek
    amit nem publikalunk”), set up before its first public push. Opening a block publicly is still the owner's call
    per block. The details are in C19, "Licence and author".
