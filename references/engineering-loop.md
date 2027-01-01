<!-- naswerks-loop: version=0.11.0 -->
# The Engineering Loop — flow, seats, skills, and the ceremony

> The quick intro to how work gets built with this loop: the two loops (`docs-*` knowledge, `spec-*`
> execution), the seats (Human / Coordinator / Seat, plus the read-only Witness), the ceremony per
> session, and a bare-bones exchange showing the back-and-forth. Point newcomers at this plus
> [doc-index](doc-index.md) + [docs-workflow](docs-workflow.md). Operational templates live in the
> `spec-coordinator` skill; the seat contract in `spec-seat`.
<!-- meta: type=guide; status=current; verified={date}; lineage=1 -->

---

## The loop at a glance

**As states, which is what answers "where is this effort right now" — and the shape decides where
`processed` falls relative to the merge:**

```
idea -> chartered -> AUDITED -> building -> REVIEWED -> fixed? -> retro -> PR'd -> ?

   the pipeline review  -> processed -> READY -> merged <- HUMAN
      (the default)        a session the owner opens after the close: it finishes what the run left,
                           then hands the effort to docs-process on the BRANCH, so the living docs
                           and the archive land WITH the code

   with a P row         -> processed -> READY -> merged <- HUMAN
                           P ran at the coordinator's close, BEFORE a pipeline review could finish
                           the run's leftovers — and its patches are contingent on that merge

   with neither         -> merged <- HUMAN -> processed
                           a cold session later, on the base branch, over one or several finished
                           efforts at once
```

**That fork is where `processed` falls.** The pipeline review buys a finished effort and docs that
describe it; a P row buys a close with no session for the owner to open; neither buys a clean PR diff and
no contingency. `AUDITED` and the pipeline review are sessions the owner opens, and nothing refuses a kick
or a merge without them: the pipeline's own files say whether each happened.

**As skills:**

```
Idea                    -> docs-backlog          -> research doc in docs/research/
Research matures        -> a plan (a plan-approval mode, if the harness has one)
Plan graduates          -> pipeline-create       -> docs/research/{topic}/: the ignition brief (the
                                                    coordinator's spec and the charter every seat
                                                    reads) + one spec per build seat +
                                                    project-status.md (the plan is now throwaway —
                                                    the specs carry every crumb)
Before the kick         -> pipeline-audit        -> a FRESH session reads every spec the way its seat
  (a fresh session)                                 will: it walks the owner through what is being
                                                    built, closes what would stop a seat, and does
                                                    the research the specs left for build time
Then — CHOOSE THE SEAT:
  hand-cranked          -> spec-coordinator      -> this session becomes the COORDINATOR and cuts
                                                    Prompt #1 (you relay every message)
  hosted                -> spec-ignite           -> this session becomes the IGNITION COPILOT:
                                                    verify the brief, derive the stage card, YOU
                                                    click Create, "kick it", a hosted coordinator
                                                    runs the whole pipeline; you own parks +
                                                    completes + the kill-switch
Per spec (new session)  -> BUILD SEAT            -> recon, PLAN TLDR, rulings, build, docs-write,
                                                    commit + branch push (by hand: on the plan's
                                                    approval; hosted: on the call), FINAL TLDR
Builds done, if chosen  -> spec-review           -> the OUTSIDE look, before the retro and before the
  (a pipeline row)                                  PR: code + patterns + composition across seams +
                                                    the loop's own comms; sessions/code-review.md.
                                                    Classifies what the fixit takes
  if it found one       -> FIXIT row             -> one per pipeline MAX, coordinator-ruled: every
                                                    review finding that has a code fix
Close (coordinator)     -> spec-retro            -> the INSIDE look: the ceremony audit, the ledger
                                                    reconciliation, the true economics; then
                                                    BUILD COMPLETE + the PR
PR open, before merge   -> pipeline-review       -> a FRESH session the owner opens: the plan against
  (a fresh session)                                 what shipped, what the run left behind, whether
                                                    the PR can merge; it walks it locally, finishes
                                                    every fix, and hands the effort to docs-process
Effort done             -> docs-process          -> living docs patched (consuming the working docs,
  (from the pipeline                                code-review.md AND the pipeline review); specs +
   review, a fresh session,                         working docs archived together to
   or a row if chosen)                              docs/archive/{topic}/
Then, and ONLY these    -> the human MERGES the PR, and takes the quick pass   <- THE TWO HUMAN GATES
Anytime / periodic      -> docs-status, docs-audit-feature, docs-audit-full  <- NEVER a pipeline row
Alongside, optional     -> spec-witness — a session OUTSIDE the plane, read-only, no credential: a
                           window into a running pipeline so the human can take its pulse without the UI
```

**Two things are the human's, permanently and by design:** the **merge** (a person in the merge path is
the point, not a gap) and the **live checks** (a machine cannot hand-test a UI). Live checks are the
owner's — never a seat's job and never a doc's row: the coordinator offers a short, ordered quick pass in
the chat, and `live-checks.md` holds only the rows the owner dictates. Everything between `idea` and
`archived` a pipeline can do for itself.

**Pipelines never intertwine.** A pipeline's GATE is that its predecessor merged — never a seat of another
pipeline — and no seat waits on another pipeline. Independent pipelines may run at the same time, each on
its own branch, merged one after the other.

**`docs-audit-*` is never a pipeline row.** It runs off-hours and scheduled, over the whole doc tree — not
inside an effort, and not at an effort's close. A stale living doc is not something a pipeline must stop for.

**The pipeline's SHAPE is decided at authoring, not by a runtime flag.** `pipeline-create` asks whether the
effort wants a review row and a docs-process row, and writes them into the brief's sequence — so the coordinator
learns the shape by reading its own sequence, and nothing needs a toggle. A pipeline can be plain,
`+review`, `+review +process`, or `+process`.

**Sections marked (repository-owned), here and in `docs-workflow.md`, are this repository's.** They say
how a doc's header is written, where a finished effort is filed, and which rails a commit passes here.
Every other section is the loop and reads the same in every repository. The coordinator and every seat
read both documents at Step 0, so a repository's conventions reach them without a line in any prompt,
and a skill that writes or files a doc takes those two facts from `docs-workflow.md`, never from its
own text. One grep lists every such section — `rg -n '^#+ .*\(repository-owned\)' docs/_meta/` — and
`docs-workflow.md` § The repository-owned sections lists what each answers and where it is echoed.

## This repository's rails (repository-owned)

What a commit and a PR pass here, beyond the loop. These add to the Hard rules below; they never subtract.

- **Policy.** No policy document recorded — fill this in: the document every seat is bound by, and how a
  seat reaches it.
- **Gates a commit passes.** No commit gates recorded — fill this in: the hooks and checks a commit must
  pass, and what each validates.
- **Before a PR.** No pre-PR suite recorded — fill this in: the suite that runs before a PR, and where its
  commands live.
- **Where a PR goes.** No PR route recorded — fill this in: the base branch, the host, the branch names,
  and how a PR is opened.
- **Staging.** No staging rule recorded — fill this in: anything stricter than the Hard rules' explicit
  paths and `verify-staged`.
- **Skills a seat meets here.** No repository skills recorded — fill this in: the repository's own skills
  a seat invokes by name, and when.
- **What one session carries.** No yardstick recorded — fill this in: whether a seat's harness compacts
  and carries on, what one seat has carried here (the files it changed, the windows it used), and where
  that is measured.

## Two loops — both hand-crankable

- **`docs-*` is the knowledge loop** and runs standalone, forever: small/everyday efforts are
  just *plan, build, `docs-write`, `docs-process`* — no pipeline, no coordinator, a flat working
  doc. This is the default and it never requires a control plane.
- **`spec-*` is the execution loop** for work that is more than one session: `pipeline-create`
  graduates the plan, `spec-coordinator` takes the seat, build seats build one spec each. **Each spec is as
  much as ONE session can finish** — a seat carries on across a compaction where its harness compacts, so
  a spec is never cut to end before one — and the spec count falls out of the reasons to cut
  (`pipeline-create` § The sizing rule): work that comes to one spec is built in one session, with no
  pipeline. It hands off to the knowledge loop at both ends (research docs in, working docs out).
- **`pipeline-*` are the sessions a person opens around a run,** and none is a seat: `pipeline-create`
  writes it, `pipeline-audit` checks it in a fresh session before the kick, `pipeline-review` finishes it
  in a fresh session before the merge.
- **Either loop runs by hand or hosted.** The manual version is this document's ceremony with the human
  relaying; the hosted version is the control plane running the same ceremony, machine-relayed. When they
  drift, this doc + the `spec-coordinator` skill are the requirements; the control plane follows.

## The seats

| Seat | Who | Holds | Never does |
|---|---|---|---|
| **Human** | you | final approvals (plan-approve click, hard questions, publish, the merge, hand-testing), the relay in manual mode | writes feature code mid-pipeline |
| **Coordinator** | one long-lived session per effort | the north star + full pipeline context; cuts each seat prompt from the previous session's *actual* results; judges PLAN/FINAL TLDRs; rules with rationale; verifies load-bearing claims itself; owns `project-status.md` | writes feature code; trusts self-reported "N green" |
| **Seat** | one fresh session per spec | exactly ONE spec; recons the real code first; builds; reports honestly | touches the tracker, `live-checks.md` or memory; commits before its plan is approved; pushes to the base branch; runs `docs-write` unprompted |
| **Witness** *(optional, `spec-witness`)* | a session outside the plane, usually on the runner's machine — never a declared seat, no credential | testifies from git, transcripts, board files and the process table when claims conflict or a pipeline looks wedged; answers "whose turn is it"; drafts messages for the human | writes into the run; injects anything; rules on anything |

The seat, not the chat, is the product: `project-status.md` must stay current enough that a
fresh session can resume as coordinator losslessly (`spec-coordinator {topic}`).

## The skills

| Skill | Loop | When | One line |
|---|---|---|---|
| `docs-backlog` | docs | an idea, no time to build | park it as a research doc |
| `docs-status` | docs | session start | orient: archived / in flight / waiting |
| `docs-write` | docs | end of any build session (in a pipeline: on the coordinator's call) | finalize the working doc into `docs/working/` |
| `docs-process` | docs | effort done, fresh session | patch living docs (verified vs code), archive |
| `docs-audit-feature` / `docs-audit-full` | docs | doc suspected stale / monthly | deep-audit docs against code |
| `docs-audit-patterns` | docs | a doc every seat reads has outgrown one read | audit the reading list for size and form: each rule short and concrete, lookups in a companion doc, and a ledger of where every old rule went. It changes no rule |
| `pipeline-create` | pipeline | a plan came through and you're committing to it | explode the plan into a numbered spec pipeline — *spare no crumb* — each spec as much as one session can finish |
| `pipeline-audit` | pipeline | the pipeline is written and not yet kicked, in a FRESH session | walk the owner through what is being built, close what would stop a seat, do the research the specs left for build time, and say whether it is ready to kick |
| `pipeline-review` | pipeline | the retro is filed and the PR is open, in a FRESH session | the reader of both accounts: the plan against what shipped, what the run left behind, whether the PR can merge; then it walks it locally, finishes every fix, and hands the effort to `docs-process` |
| `spec-coordinator` | spec | right after `pipeline-create` (same session) or fresh with the topic | assume the coordinator seat |
| `spec-seat` | spec | **every** seat the coordinator arms, invoked FIRST | **the CONTRACT, not a seat** — the shared half of every seat's procedure. `spec-coordinator` does NOT compose it: the coordinator writes rulings rather than receiving them |
| `spec-build` | spec | igniting a build or fixit seat — manual (`spec-build {role} {spec}`) or hosted | **the BUILD JOB only** — one spec, the role's adds, the pin taxonomy, the suite protocol, the fixit variant. Its ceremony comes from `spec-seat` |
| `spec-ignite` | spec | when an authored pipeline runs HOSTED (the `spec-coordinator` alternative) | the ignition copilot, and it can run COLD: gates, re-verify the brief's baselines + platform state against live HEAD, derive the stage card (human clicks Create), "kick it" with the brief's own kick text as the task; every UI gap a named finding |
| `spec-review` | spec | a pipeline's builds are done, if it has a review row | the OUTSIDE look, before the retro and before the PR: correctness/security/**composition across session seams** · the patterns, with every departure identified · the loop's own comms. Two independent passes, consolidated. Classifies what the fixit takes: every finding with a code fix; **its value is having none of the pipeline's context** |
| `spec-retro` | spec | the coordinator's LAST act, after any review and any fixit | the INSIDE look: a substrate-verified grade, the ceremony audit (did the acts write rows?), the ledger reconciliation, the true economics, the blindnesses, the ranked fixit backlog — *a retrospective that cannot indict its own author is marketing* |
| `spec-witness` | spec | a pipeline looks wedged, or actors' claims conflict | the outside watcher: read-only, no credential, never a declared seat; its tools ship in `bin/` |
| `init` | — | a repository that has none of this yet | create the `docs/` shape, the method docs, first drafts of every doc the skills read; `init doctor` says what is missing |

### Where a rule lives — policy, procedure, task

The thing that keeps prompts and skills from drifting apart:

| Kind | Home | Why there |
|---|---|---|
| **POLICY** | the policy document § This repository's rails names — and, hosted, the un-skippable system-prompt suffix the control plane supplies at open | cannot be skipped, present on every turn |
| **PROCEDURE — shared** | `spec-seat` | the contract for ANY seat the coordinator arms: blackboard, question lane, parked-call discriminator, verdicts, BELIEFS sha, git shapes, six-section FINAL TLDR, close-out order |
| **PROCEDURE — per job** | `spec-build` · `spec-review` · `docs-process` | what THIS seat does. The job skill **refines** the seat contract and never contradicts it; a genuine conflict is a finding, not a fork |
| **TASK** | the seed prompt + the pipeline's `00-ignition-brief.md` | per-run; dies with the run |

A seed's first act is therefore to **invoke its skills** — `spec-seat`, then the job — not to restate them.
One copy per rule: where a prompt and a skill would say the same thing, the prompt points and the skill
holds it.

**Why the split exists.** A single base contract every seat kind shared, with the build job mixed in,
sends the REVIEW row into the coordinator's settled framing its own charter excludes and offers the DOCS-PROCESS row a
`docs-write` from a build skill's close-out — the row that has just *emptied* `docs/working/`. One base
class, three wrong instructions, and none of it visible until the loop runs end to end.

Session boundaries: plan/spec authoring is one session; the audit before the kick is a *fresh* one; each
spec is one build session; the pipeline review before the merge is a *fresh* one; `docs-process` is
deliberately a *fresh* session, or a helper that has none of its caller's context; the pipeline's final
spec audits the cumulative diff.

## The ceremony (one build session)

1. **Coordinator cuts the seat prompt** from the PREVIOUS session's actual shipped shapes — never
   from the spec's guesses alone. (Template: `spec-coordinator` skill.)
2. **Seat recons, states its beliefs** (HEAD sha, dirty files, versions, baselines), then a
   **PLAN TLDR as plain text** — before any plan-approval presentation — with **questions as
   numbered options + an embedded recommendation, then STOP**. Never an interactive question tool.
3. **Coordinator rules**: verdict (`accept` / `accept-with-riders` — fold in and go /
   `blocking-precondition` / `read-full-plan`), one CAPS ruling per question, decision first
   then the WHY. The coordinator diffs the seat's beliefs against the ledger before ruling.
4. **Plan-approve = the freedom moment** (manual: approve + bypass-permissions; hosted: the gate
   flips). The seat builds uninterrupted; mid-run questions repeat the relay loop. **By hand, the seat
   then runs to done without a stop** — build, suites, `docs-write`, commits with `verify-staged`, its
   branch pushes (never the base branch) — its notes from the coordinator transcribed verbatim into its
   `tldr.md` first. Its only stops: a destructive act outside the effort's branches, a credential
   exposure, a host restart, a `verify-staged` failure.
5. **Seat ends with the six-section FINAL TLDR** — shipped+verification, verbatim runner
   summaries (with invocation commands), honest gaps, deferred findings, what the owner could try
   (in the chat, never a file), staging list + its receipt (hosted: commit HELD) + session cost.
6. **Coordinator verifies one load-bearing claim itself** (receipts compared first; rerun only in
   doubt). By hand it reviews the FINAL against the tree and writes `## COORDINATOR ACCEPT (final —
   {slice})` into the seat's `tldr.md`; hosted it sends the **close-out call**: optional fix/rerun,
   `docs-write` with an itemized carry, COMMIT CALL with the seat's own staging list, then the push.
7. **Coordinator flips the tracker row** to SHIPPED + hash and transcribes deferred findings — the
   seat never writes the tracker. **The coordinator also commits the closing seat's post-push
   close-out append, byte-untouched, as part of closing the row** — the append lands after the
   seat's own commit, so left alone it hands the NEXT seat a dirty tree. Goto 1.

**Hard rules:** no commit or push before the plan is approved, and never a push to the base branch —
approved work includes its commit, its push and the coordinator's PR, and nobody asks for them again;
explicit staging, never `git add -A`, verified
with `verify-staged`; codegen only through the command `patterns/codegen.md` names (when the repo has
one); component files as
`patterns/frontend-patterns.md` states; additive-only, never amend pushed commits; parallel sessions only
when specs share no files — commits sequence regardless; seats run the pipeline's declared default model
(allowlist-exact, set at creation), and an investigation-heavy seat may warrant a reasoning-heavier one.

## The exchange, bare bones (headers only — what a session looks like)

```
COORDINATOR -> Prompt #N: docs preamble, ##PROMPT##, ONE spec + context docs + prior ACTUAL shapes
               + CEREMONY block
SEAT        -> PLAN TLDR (BELIEFS: head/dirty/versions/baselines · the plan, 5-10 lines ·
               QUESTIONS 1..n, options + recommendation), STOP
COORDINATOR -> COORDINATOR RESPONSE — PLAN {ACCEPTED / ACCEPTED-WITH-RIDERS / …} · rulings 1..n
               (DECISION — why) · riders · "Go build."
SEAT        -> (builds free; mid-run question: numbered text, STOP; COORDINATOR ruling; resume)
SEAT        -> FINAL TLDR — (a) SHIPPED+VERIFICATION (b) VERBATIM RUNNER SUMMARIES (c) HONEST GAPS
               (d) DEFERRED FINDINGS (e) WHAT THE OWNER COULD TRY (f) STAGING + receipt + cost
COORDINATOR -> FINAL TLDR ACCEPTED (+ what the coordinator verified itself) · 1. docs-write, carry: …
               · 2. COMMIT CALL — message: … · then push, report hash
SEAT        -> books the working doc, commits, pushes, reports hash + post-push status
COORDINATOR -> tracker row SHIPPED {hash}; transcribes findings; cuts Prompt #N+1
```

## The blackboard — where the exchange lives

The exchange above is not just chat — it is a pair of FILES per build session:

- **`tldr.md` — the chat.** Append-only, two voices: the seat's PLAN TLDR + numbered
  questions, the coordinator's ruling appended beneath them, optional mid-build updates +
  `## COORDINATOR NOTE`s, then the FINAL TLDR. Read top-to-bottom it IS the session's whole
  conversation, greppable by anchor.
- **`plan.md` — the document.** The full plan, posted once, corrected on pushback. PULL-only:
  the coordinator reads it on a `read-full-plan` verdict; it is never force-fed into a wake or chat.

**`sessions/` is the pipeline's conversation, and the whole effort's durable record.** One folder per
pipeline, **brought into existence by the FIRST seat's close-out commit** — never authored when the
pipeline is written, and never with a placeholder — then written into by every later seat, and archived
with the effort:

```
docs/research/{topic}/sessions/         <- per-session work in {spec-slug}/, effort-wide at the root
  {spec-slug}/plan.md           each seat   the full plan, posted once, corrected on pushback (PULL-only)
  {spec-slug}/tldr.md           each seat   the two-voice chat — seat turns AND coordinator rulings interleaved
  docs-process/plan.md + tldr.md  the P row  its board, here from the start — never a gitignored folder
  {step-slug}/receipt.md        a human     a `step` row's receipt, in the step's own commit
  code-review.md                the review  the outside look, if the pipeline had a review row
  coordinator-retrospective.md  the coord.  the close-out audit (the inside look)
  witness-ledger-*.md           a human     the witness writes nothing into the run; its ledger is filed on the human's word
```

Two files per build session; questions ride the TLDR, and there are no status snapshots because the
tracker is committed live. **It is TESTIMONY** — an archive pass repairs links elsewhere and leaves
`sessions/**` byte-untouched, because editing a record to make it tidy is how it stops being one.

Where they live — **hand-cranked:** `docs/research/{topic}/sessions/{spec-slug}/` (ordinary
repo files, staged at close-out; the coordinator appends rulings with its own file tools; the
human's relay is a one-line nudge each way).

<!-- control-plane-specific -->
**Hosted — the same files, read by the controller.** A seat edits its two files with its own tools and
**pokes**: `post_plan` / `post_tldr` with the file's `path` inside its workspace the first time, then with
nothing — the control plane reads the file from the seat's runner and mirrors it (verbs under `acts:write`,
so a witness ticket structurally cannot post). A runner older than periscope 1.4.0 cannot be read; there the
seat carries its bytes as `content`. Everything identifying is **server-derived** — pipeline and seat from
the verified ticket, and **the rev** (newest + 1). *A rev nobody can misstate cannot regress by accident.*
The append-only guard is what survives the transport: the ladder only climbs, a revision that drops a section
is refused, and the same rev with different bytes is refused — so the mirror **cannot be clobbered or rewound
by a caller that lies, even though it can be fed.**

**The coordinator's voice is in the seat's file in both modes.** The coordinator appends its ruling to the
seat's `tldr.md` under its coordinator-voice heading, then calls its verb (`accept_plan` · `accept` ·
`callout`) with a one-line summary: the control plane mirrors the file as a revision in the coordinator's
voice BEFORE it records the act, and the seat is pointed at the section added. **The file says what was
said; the ledger says what was decided** — a question closes only on the coordinator's act, so a seat typing
a coordinator-voice heading into its own TLDR closes nothing, and a revision in the coordinator's voice never
counts as the seat asking. `callout` **refuses when the charge has no live session** — a coordinator must
`seat_spawn` before it can rule — and reports **"RULING RECORDED, NOT DELIVERED"** in those words if the
transport drops it. Where the coordinator cannot write the seat's file (a runner older than 1.4.0, a seat in
its own workspace), the verb carries the words, as before.

The coordinator-voice block (the coordinator writes it in both modes; hand-cranked there is no rev counter,
so the heading is `## COORDINATOR RULING (plan — {verdict})`; the stable grep prefix
`## COORDINATOR RULING` is the contract in both modes, and an older board's `## PARENT RULING` is read as
the same heading):

```
## COORDINATOR RULING (plan rev N — {accept | accept-with-riders | blocking-precondition})

COORDINATOR RESPONSE — PLAN TLDR {VERDICT}. {one sentence naming the best thing in the plan}
Answers:
1. {RULING IN CAPS} — {decision first, then the why}.
...
Go build. Fold the riders in — no re-approval round-trip.
```

Callouts and nudges append as `## COORDINATOR NOTE` (actor-suffixed when known, e.g. `(operator)`).

**The seat's own three anchors:**

```
## [seat·{slug} · run {id}] CLOSE-OUT RECEIPT     <- after the push
## [seat·{slug} · run {id}] HOLDING              <- "I have pushed and I am waiting"
## [seat·{slug} · run {id}] ABOUT TO PARK        <- "the next call waits on a human, and here it is"
```

**A question heading, a HOLDING, an ABOUT TO PARK and a close-out receipt are ALL non-staling** — the gates
bind an acceptance to the accepted CONTENT, not to the revision number, so appending your own *state* leaves
it intact. Only **new content** stales. A seat that has pushed and is waiting is otherwise indistinguishable
from a seat that has done nothing, and a coordinator reading a wake led by its own acceptance concludes
there is nothing to rule — the HOLDING anchor is what prevents that, and ABOUT TO PARK does the same for a
seat the gate is holding. The token is the literal `seat·` whatever seat you are — it is a protocol anchor,
not a description of you.

### Questions ride the same blackboard

**When you need a decision at any point after your plan:** append a `## MID-BUILD QUESTION` section
(during recon/plan time the heading is `## QUESTIONS` — two literal headings, one lane, both poke) —
**that literal heading, in every phase including close-out**, because the detector is heading-matched and a
synonym is a question no banner announces and no re-raise can reach — to your own `tldr.md`, post it, and
**end your turn**. The coordinator is woken with your question, and its ruling *is* the answer — so you
pick it up from your own file and resume. Your turn never stays open waiting, and asking costs the
pipeline nothing but the round-trip. Plan-time questions and mid-build questions are the same lane and the
same shape.

An unanswered question is re-raised to the coordinator on a cooldown until a ruling lands, so if the
coordinator cannot rule yet it appends a note saying so — one append ends the reminder.

<!-- control-plane-specific -->
**The human-touch receipt is the loop's own instrument.** Every hand-delivered message to a seat leaves an
`injected_by_human` row, so "how autonomous was this run" is a number, not a floor. The control plane
mints it on the one authenticated steering door, before the bytes move. The count's credibility rests on
the credential: **a receipt the audited party can mint is not a receipt** — which is why the steering
door takes the human's own token and never a seat's job ticket.

## Lineage
- **Related** — [docs-workflow](docs-workflow.md) · [doc-index](doc-index.md) · the `spec-coordinator` and `spec-seat` skills (the operational templates and the seat contract)
