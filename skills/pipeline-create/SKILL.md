---
name: pipeline-create
description: Graduate a plan into a numbered spec pipeline in docs/research/{topic}/ — one ignition brief (the coordinator's spec and the charter every seat reads) plus one self-contained spec per build seat, each sized to the most one session can finish. Use when a research idea is "really getting into it" and a plan has come through (a plan-approval mode, if your harness has one) and you want to commit it as specs instead of executing it directly, or run pipeline-create.
---

# pipeline-create

Turn a *plan* into a durable, numbered **spec pipeline** in `docs/research/{topic}/`. This is phase 2 of
the two-phase backlog model: `docs-backlog` parks an idea; `pipeline-create` graduates the plan behind it
into specs. **The plan is throwaway — the specs carry every crumb.** A future session reads ONE spec + the
brief and can build without the plan or the original conversation.

**Find the format first.** This repository writes its formats (the doc header and status words, where an effort is filed, its rails) in the sections `rg -n '^#+ .*\(repository-owned\)' docs/_meta/` lists; read the one a step names before that step writes. This skill names the section, never the format.

## Where this sits

`pipeline-*` are the sessions a person opens around a run; `spec-*` are the seats inside it.

| Phase | When | Skill | Output |
|---|---|---|---|
| 1 — park the idea | a thought, no time to build | `docs-backlog` | a research doc in `research/` |
| 2 — graduate to specs | research exists, you're getting into it (a plan has come through) | **`pipeline-create`** | numbered specs in `research/{topic}/`; **the plan is now ephemeral** |
| 3 — audit | before the kick, in a fresh session | `pipeline-audit` | the gaps that would stop a seat closed; the research done and filed |
| 4 — build | per spec | a seat builds, then `docs-write` | working doc that `Source:`s its spec |
| 5 — finish | the run closed, before the merge, in a fresh session | `pipeline-review` | what the run left is finished; whether the PR can merge |
| 6 — compile | effort done | `docs-process` | living docs patched; specs + working docs archived together |

## What a pipeline folder contains

> **THIS FOLDER IS THE CREATE PAYLOAD.** Ignition does not compose a pipeline from memory or from a
> conversation — it DERIVES one from these files: the folder name is the topic, the brief's H1 is the
> title, its `## The sequence` is the seat list (a `step` row is shown, never a seat), and the numbered
> specs are the build seats. Author them knowing they will be read mechanically, and the ignition step
> becomes a verification rather than a transcription. The mapping is the table in `spec-ignite` § *the
> stage card is derived*; keep the two in step if either moves.

```
docs/research/{topic}/
  00-ignition-brief.md   the coordinator's spec AND the charter every seat reads (template below);
                         never a session
  01..NN-{slice}.md      one self-contained spec per build seat, in build order: every numbered
                         file is one seat's spec
  project-status.md      the living tracker — the coordinator's journal (template below)
  live-checks.md         created with NO rows: it holds only the rows the owner dictates
  research/              the inputs the plan came from, and what `pipeline-audit` files: its
                         report and the questions it researched. A seat opens a doc here only
                         when its spec points at it — the answer a seat needs is in its spec
  sessions/              the CONVERSATION — see below. NOT authored here: the FIRST seat
                         brings it into existence when it files, so a fresh folder has none
```

**Every numbered file is one seat's spec, and the brief is the coordinator's.** The brief carries what
binds the whole run — why it exists, the sequence, the owner's rulings, the law, the reference facts, what
it does not do, the baselines, the platform state — so a seat reads its own spec and the brief, and nothing
else is a charter. The sequence is written once, in the brief.

### `sessions/` — the conversation, and its durable record

**Nobody creates this folder as an act.** The FIRST seat brings it into existence by committing its two
files at close-out; every later seat writes into the folder that is already there. So: **do not author it
here, and never place a `.gitkeep` in it** — git tracks files, not directories, so a placeholder is the only
way to commit an empty one and there is nothing to commit. **A freshly authored pipeline folder has no
`sessions/`, and that is correct.**

It is a DESTINATION MAP, described here because four seats need to know where their artifact goes:

```
sessions/                        WHO PUTS IT THERE
  {spec-slug}/plan.md            each build seat, in its own close-out commit — the full plan, posted
                                 once, corrected on pushback (PULL-only)
  {spec-slug}/tldr.md            each build seat, same commit — the two-voice CHAT: its TLDRs and
                                 questions with the coordinator's rulings appended beneath them. Read
                                 top-to-bottom it IS the session's whole conversation, in message order
  docs-process/plan.md + tldr.md the docs-process row's board, same shape; it lives here from the start,
                                 never in a gitignored folder, so it moves with the effort when P files it
  {step-slug}/receipt.md         a human `step` row, in its own commit — see "A HUMAN STEP OWES A RECEIPT"
  code-review.md                 the review seat, in its own commit, if the run has a review row
  coordinator-retrospective.md   the coordinator, at the close
  witness-ledger-*.md            a human commit — the witness writes nothing into the run, so its
                                 testimony reaches the repo by someone else's hand, on the human's word
```

- **Per-seat artifacts go in a `{spec-slug}/` subfolder; effort-wide artifacts sit at the `sessions/`
  root.** The first seat creates its subfolder and, incidentally, `sessions/` itself; everything after
  writes into what exists.
- **RE-COPY BOTH FILES ONCE, IMMEDIATELY BEFORE THE FINAL PUSH.** A seat's close-out receipt is written
  AFTER the commit that carries its testimony, so a single copy always lands truncated — and a follow-up
  commit only moves the truncation, because a receipt about THAT commit is also written after it. The
  regress is infinite; the declared stopping point is one re-copy, leaving a residual of "I pushed X,
  status clean" that git already records. `spec-seat` carries the rule; it is stated here because THIS
  file is where the destination map lives.
- **Two files per build session — `plan.md` and `tldr.md`.** Questions ride the TLDR, so there is no
  separate questions file, and there are no status snapshots: the tracker is committed live, so its git
  history already carries the progression a snapshot would fake.
- **Append-only.** `tldr.md` grows; nobody rewrites it. The rev ladder is the history.
- **Who READS it:** the coordinator reads each TLDR and appends its rulings under `## COORDINATOR RULING` · the
  review seat reads every session's TLDR as testimony **and reads nothing else** · the retro greps it for
  acceptance anchors and unanswered questions · the witness uses rev counts and mtimes as a zero-cost
  heartbeat.
- **It archives with the effort**, and it is TESTIMONY: an archive pass repairs links elsewhere and
  leaves `sessions/**` byte-untouched. Editing testimony to make it tidy is how a record stops being one.

## The sizing rule

**The reason first.** Every seat pays a fixed cost before its first edit: its reading, its recon and its
plan. A seat that carries on after a compaction pays a small part of that again. So the later part of a
long spec is the cheapest building there is, and every boundary pays the fixed cost again and adds a seam
between two sessions, which is where reviews find their defects.

- **A spec is the most one session can build and verify.** Where the seat's harness compacts and carries
  on, a session does not end when its context compacts: it finishes its spec, and a spec that takes two
  compactions is a full spec, not an oversized one. Where the harness does not carry on, a spec is what
  one window holds.
- **Start with the whole plan in one spec. Every cut needs one of three reasons,** written in the
  sequence's `Why it sits here` cell:
  - **a hand-off** — something the seat cannot do, and cannot wait for inside its own run, must happen
    first: another effort's merge, the owner's decision, a release only a person makes. A suite or a
    release the seat starts and waits on is not one;
  - **parallel** — the halves share no source files and are wanted at the same time, and neither is a
    piece a helper could take inside one spec;
  - **capacity** — the spec is past what one session carries, by the repository's yardstick. Cut at
    capacity, never down to the usual size.

  A reason allows a cut. It never requires one.
- **Never a reason:** another layer or language, another heading in the plan, a release's name, tests
  apart from the code, "risky", a long list, many files, or fear of compaction.
- **Count from the tree, never in a person's hours or days:** the pieces (each thing the seat will report
  as shipped with its own proof), the files that change, the surfaces crossed (projects, apps, layers) and
  the fronts of new design. Turning that count into windows is a judgement: the fronts of new design
  weigh most, a file count alone never cuts a spec, and the retro corrects the judgement.
- **Weigh the count.** Mechanical breadth is cheap: a sweep, a move, generated files or a deletion over
  hundreds of files costs little, unless every site must be proven again on screen or needs a decision of
  its own. A verify-and-fix walk over many screens fills a session whatever its diff, and it walks what
  is left: each seat still proves the screens it built. Waiting on suites, releases and approvals adds
  hours and no context.
- **Helpers widen a session.** Pieces on files that do not overlap can go to helpers, each in its own
  tree. What the seat carries of such a piece is its hand-off and its merge, so count a spec by what the
  seat itself must hold: the design that crosses pieces, and the merged whole it proves. The spec names
  the pieces that are a helper's.
- **A spec expected to end inside its first window merges into its neighbour,** unless a hand-off stands
  between them or the neighbour is at capacity.
- **Cut along deliverables, never through one.** The seat that changes an endpoint proves the screen that
  reads it. Where capacity forces a cut, it goes where the fewest values cross.
- **It is not a pipeline when one spec is left, or when each step's answer decides the next.** A spec
  fixes its work before its seat starts, so exploring is one session's work, with helpers. Say so and
  offer to build it in one session, unless the owner wants it hosted or reviewed. One exploring step
  inside fixed work stays in its spec, with both of its outcomes named.
- **The yardstick is the repository's own:** what one session carries here, as
  `docs/_meta/engineering-loop.md` § This repository's rails (repository-owned) records it. The retro
  feeds it, by listing each seat's windows beside its spec's estimate. Where the rails record none yet,
  size by this rule alone and record the first run.
- **Riders add work to a running spec; they never split it.** Check the size again after every
  correction. The rule counts build specs: the review and docs-process rows are the pipeline's shape
  (step 2b).

## Steps

1. **Gather the inputs.** You need the *plan* (from a plan-approval mode, a conversation, or a written
   one) and the *research doc(s)* behind it. Pick the `{topic}` folder name (kebab-case; reuse an existing
   `research/{topic}/` if extending one).

2. **Decide the slices, by § The sizing rule.** Each numbered spec is **one self-contained build seat**,
   and the rule decides how many there are: there is no target count. Put them in build order.

2b. **Decide the pipeline's SHAPE — ask the human both questions, with your recommendation.** The bookends
   are rows in the brief's sequence like any other seat, which is why the decision belongs here: nothing
   downstream needs a flag, and the coordinator learns the shape by reading its own sequence.

   **"Do you want a REVIEW row?"** Recommend YES when the run ships a lot of code, touches security or
   an authorization/identity path, spans many sessions whose seams nobody owns, or repairs the machinery
   it runs on. Recommend NO for a docs-only effort or a single narrow slice. Say which and why — this is a
   judgement about *this* code, so make the case and let the human rule.

   **"Do you want DOCS-PROCESS as a row?"** Recommend NO whenever a `pipeline-review` will run before the
   merge, which is the default. A row runs at the coordinator's close, before that review has finished
   what the run left: it patches living docs for code the review then changes, and it files the effort
   before the review's own report exists. Out of the run, `docs-process` follows the review on the same
   branch, so docs and code still land in one PR. **When the human keeps the row, state the trade
   honestly:** it buys a zero-touch close, it patches living docs against code that is only **about to
   be** merged, and the move from `research/{topic}` into the archive home rides the same PR. **Say in
   the brief that the living-doc patches are contingent on the merge.**

   **Each row's KIND is a real vocabulary, not a label** — `build` · `fixit` · `review` · `docs-process`
   · `coordinator` · `retro` · `witness`. The kind decides which skills a seat is seeded with and which
   verbs its credential admits, and a kind nobody has heard of composes NOTHING rather than something
   plausible. Name rows in those words.

   **What is not a seat is a `step` row** — a human act in its place in the order (a publish, a merge, a
   sitting). Its `Kind` cell says `step`, and nothing is staged or seeded for it. `step` is the one
   non-seat word on purpose: no misspelled seat kind can equal it, so a row whose kind is misspelled is
   still refused by name rather than read as a step. A PR the coordinator opens at its close is its own
   close-out, not a row.

   **A seat row may carry a role** — `backend` · `frontend` · `mixed` — in a `Role` column, when the
   reading list of a build seat should not be left to the default. Leave the column out when no row needs
   it.

   **A seat row may name the repositories it ALSO writes in** — in a `Repository` column, when the seat
   builds something that lives in another repository: a package this repository consumes, say. The cell
   holds one or more names, as the runner that carries the seat serves them, separated by ` · ` or `,`;
   an empty cell, `-` or `—` means none. **The column never moves a seat:** its home is always the
   pipeline's own repository, where the specs, the boards and the tracker are. The pipeline still closes
   on ONE pull request, its own repository's; a release of the other repository is a `step` row. Leave
   the column out when no row needs it — most pipelines write one repository, and nothing about them
   changes.

   **A seat row may name what it runs on** — in `Runtime`, `Endpoint` and `Model` columns, when its seats
   do not all run on the launcher's default: the runtime by the runner's name for it, the model endpoint
   it reaches its model through, and the model id as that runtime's catalog or that endpoint lists it.
   A cell's value is its backticked word, so write each in backticks; a cell with none names nothing and
   its words are a remark for the reader (`—`, *its own sign-in*), and the seat then takes the runtime's
   own route or its own default model. Leave a column out when no row needs it.

   Then write the rows into the brief's sequence, in this order:

   ```
   0        the coordinator, with the brief as its spec
   01..NN   the build seats, with any `step` rows in their places
   {R}      REVIEW      — spec-review, if chosen. Runs on `git diff origin/{base}...<branch>` (the rails' base branch); no PR yet
   {F}      FIXIT       — MAY materialise, one maximum: it takes every review finding that has
                          a code fix, once the coordinator rules it in. Not authored up front; the
                          coordinator charters it from the review's named list. Listed as a row
                          only when it must write a further repository: then directly after the
                          review row, with its `Repository` cell — anywhere else a launcher reads
                          a second fixit beside the one the review implies
   —        the coordinator's retro + PR (its own close-out, not a row)
   {P}      DOCS-PROCESS — if chosen
   ```

   **The REVIEW row's seed carries NO coordinator beliefs** — no provenance list, no prior-shapes
   bullets, no framing about what is already settled. Every other seat's prompt deliberately carries those;
   this one must not, because the seat's whole value is the absence of the run's context. It reads the
   brief's sections down to § Platform state and every numbered spec **as claims**, and never the
   coordinator's sections after it. **Write that instruction into the brief**, or it will be seeded
   helpfully and destroy what it is buying.

   **The sequence is written ONCE, in the brief.** The tracker's `## Session status` carries one status
   line per row, by the brief's ids, and copies nothing else: no second table, no settled-decisions list.
   **The coordinator compares the two at ignition and before its retro** — a status line with no row, or a
   row with no status line, is a finding.

3. **Write the specs**, using the spec-doc template in `docs/_meta/docs-workflow.md`. Each per-seat
   spec opens with the spec-doc blockquote (`Builds on [prior]` + `Source: [brief / research]`) and the
   machine header `docs/_meta/docs-workflow.md` § Doc metadata (repository-owned) prescribes, at the word for
   `draft`, so the set stays navigable.

   **Six things every slice carries**, each earned by a session that did not have it:

   - **THE FINISH LINE — `**Finishes:** every piece this spec names.`** Name the pieces, each a thing the
     seat will report as shipped with its own proof, and write that line. A spec defines no partial and
     no smaller version of itself: its seat finishes it, carrying on across a compaction when it must.
     A seat leaves a piece only for one of the four reasons `spec-seat` names (something outside refused,
     it needs the owner's decision, it waits on a release, it was tried and proven wrong), and says which.
   - **Its size, counted from the tree — even a wrong count.** The pieces, the files that change, the
     surfaces crossed, and the windows it expects, by § The sizing rule. Never a person's hours or days.
     A builder can correct a count at recon and will say so; it cannot correct silence.
   - **The population, not an instance — and DERIVE it wherever you can.** *"Rename the verb at its 9 call
     sites"* and *"rename the verb across its 433 occurrences in 86 files"* are different sessions. Count
     the real population when you author the spec and write the number down; a census stated in instances
     will be read as the whole job.

     **A written count decays silently; a derived one cannot.** Prefer a spec that says *"derive the set
     with this command and report what you got"* over one that hands over a number. A documented count
     and a re-derived one have disagreed by a factor of two, and a correction has inherited the defect it
     was correcting — because nobody re-ran the command.

     **And say what produces the number you cite.** A count over rows measures only the paths that write
     rows — a probe that logs failures and returns silently on success will read as *"never worked"* from
     its row count when every silent run succeeded. **State the instrument before you state the figure.**
   - **Verification stated as a PROPERTY, not a mechanical result.** Say what must be TRUE when the slice
     is done, then offer commands as evidence for it. A prescribed result can be unsatisfiable by
     construction — *"these three greps return zero"* cannot hold for a ban that must quote the thing it
     bans, and the builder is then forced to choose between the letter and the point. State the property
     and the letter can never contradict it.
   - **A `last verified against` line — the date AND the sha the spec was checked against.** The
     header's verified date records authoring; this tells the BUILDER what the spec's facts are relative
     to. **Recon's first act is to test whether the slice is already satisfied** — specs do get overtaken
     between authoring and build, and a session that discovers this at recon closes in minutes while one
     that assumes the work is pending rebuilds what already exists.
   - **Cross-spec contracts written AS contracts.** When a slice produces something a later slice consumes
     — a name, a shape, a column, an invariant — state it in both specs, in the same words, and mark it as
     the contract. A dependency mentioned in prose in one spec and assumed in the other is not a contract;
     it is two beliefs that happen to agree today.

   **Cite symbols, not line numbers.** A spec outlives many commits, so name the symbol and use the line
   as a hint. A line number is a comment, not an address: an anchor can drift several times inside a
   single effort, invalidated each time by a seat documenting why the line mattered, and the only
   citations that survive are symbol-named.

   **When a slice REMOVES something, its census covers the copy that ADVERTISES it.** Not just the
   plumbing — the system prompts, wake digests, tool catalogs, and doc counts that offer the thing to a
   seat. A census that lists a tool's implementation and misses the two surfaces telling a seat the tool
   exists has a blind spot. **A count pinned in a doc needs a named owning session**, or it rots: say
   which spec moves it, and have the others leave it alone.

4. **Name the RESEARCH the effort came from, in the brief, by path** — its `## Where it came from`. The
   idea that fed this work archives *with* it — that is how its archive home ends up holding the whole arc
   from "thing we'd like to do" to "done." When the research doc already lives at `research/{topic}/`, it
   travels for free. **When it does not** — a standalone `research/{something}.md`, or several — the
   brief's `## Where it came from` and its Lineage are the only record that it belongs to this effort.

   **Say it plainly, because a later seat has to act on it:** whoever archives this gets handed that
   list, and a research doc nobody named is one that stays behind in the running tab after its effort has
   shipped. Two lines in the brief now saves a hunt through a shared folder later.

5. **Name the archive destination when only you can.** Read `docs/_meta/docs-workflow.md` § The archive
   convention (repository-owned). If where a pipeline files depends on something only this session knows
   (which living feature the effort belongs to, say), resolve it now and write the path into the brief's
   `## Where it came from` as an `Archive:` line; `spec-coordinator` hands it to the docs-process row and
   `docs-process` files there. A convention that needs nothing from you needs no line.

6. **Stop, and say what comes next.** The specs stay in `research/{topic}/`. Do NOT implement, do NOT
   touch living docs, do NOT archive — those are later phases. Output the new files only, then name the
   next step: **`pipeline-audit {topic}` in a fresh session, before the kick.** The session that wrote the
   specs believes them; one that did not meets each spec the way its build seat will.

## The `00-ignition-brief.md` template

The coordinator seat's spec and the charter every seat reads, and **you write all of it here — every
section, nothing left blank.** The sections down to § Platform state bind every seat; the three after it
are the coordinator's orders, and a seat whose charter excludes them (the review row) stops at § Platform
state.

**Why here and not at ignition:** this is the hot session. You just placed the specs, counted the
populations, and read the code they cite, so you are the only seat that can state the baselines and the
platform state without guessing. **Ignition may be a cold session** — a different window, a different day —
whose job is to *verify* this brief against live HEAD and correct any drift, not to author it. Every
authoring act belongs to the session that has the context; every verifying act belongs to the one standing
next to the running system.

That includes the **kick text**: write the coordinator's task string here, ready to paste, so igniting
requires no authoring at all.

```markdown
# {The pipeline's title}

> **Every seat reads this file.** It is the coordinator seat's spec and the charter this pipeline stands on,
> and it is never a session. The sections down to § Platform state bind every seat; the sections after it
> are the coordinator's orders. The numbered files `01`–`{NN}` are the build seats' specs.
{the machine header docs/_meta/docs-workflow.md § Doc metadata (repository-owned) prescribes, at the word for `draft`}

**Last verified against:** {date}, `{sha}`. Ignition re-verifies this brief against live HEAD and
corrects drift; it does not re-author it.

## Why
What is wrong today and what the effort makes true — the vision a seat builds toward.

## Birth
Topic · spec path · receipt prefix · mode (hosted, or by hand) · shape · the effort's branch · **the model
and the effort every seat starts on** · the rows chosen at authoring (review? docs-process?) and why ·
**the GATE**: only that the predecessor merged, then re-verify this brief's § Reference and re-measure
§ Baselines.

**Name the model and the effort, each in backticks** — the word model then the id, the word effort then the
level (*every seat starts on model `{id}` at effort `{level}`*) — because the launcher reads both from this
section. Write the id as the runner's catalog offers it. A brief that names neither leaves both to the
launcher's default; hand-cranked, the same line tells the human which model to open each seat's session on.

## The sequence
| Seat | Spec | Kind | Why it sits here |

**THE `Kind` COLUMN IS THE VOCABULARY WORD, VERBATIM** — `build` · `fixit` · `review` ·
`docs-process` · `coordinator` · `retro` · `witness`, or `step` for a row that is not a seat — **not a
prose role.** This table is READ, not just read by people: ignition derives the create payload from it
(`spec-ignite` § the stage card is derived), the create door validates the kind against a closed set and
refuses an unknown by name, and the doctor fails a row whose kind is none of these. A cell saying "the one
that reviews" composes nothing. An optional `Role` column carries `backend` · `frontend` · `mixed` for a
seat whose reading list should not be left to the default. An optional `Repository` column names the
repositories a seat also writes in, by the runner's names; a seat's home is always this repository.
Optional `Runtime`, `Endpoint` and `Model` columns name what a seat runs on, each value in backticks. No
such column's cell may hold a kind word or `step`: the table is read by kind value, and a kind word anywhere
in a row is read as that row's kind.

**This is the only copy of the sequence.** The tracker's status lines name these rows by id and copy
nothing else.

**AND THE COORDINATOR IS A ROW.** It is a seat on the create payload like any other, it is not one
of the numbered specs, and a pipeline without exactly one is refused at start
(`pipeline-has-no-coordinator` / `-has-many-coordinators`). List it first, at stage 0, with this brief
as its spec.

Include the REVIEW and DOCS-PROCESS rows if the pipeline has them, and say which it does NOT have —
the coordinator needs to know whether a review precedes its retro. If there is a review row, add:
**its seed carries no coordinator beliefs, no provenance, no already-settled framing, and it reads this
brief down to § Platform state as claims** · a FIXIT row may follow it (one maximum, coordinator-ruled
from the review's named candidates) · **the retro comes after the review and after any fixit**, never
before. If docs-process is a row, note that its living-doc patches are contingent on the merge.

## The owner's rulings — settled, don't relitigate
Each decision the owner made while the plan came through, and its consequence for the run. A seat that
needs one overturned asks; it never rebuilds an argument the owner already ruled on.

## Law — what binds every seat beyond the skills
Only what OVERRIDES a default, in one section: the relay or the hosted ceremony this run uses, the suite
and coverage lanes, spend fences, ordering constraints that are not obvious from the specs, the stack
rules, what is frozen. Never a restatement of a skill.

## Reference — the facts the specs stand on
The symbols, files and states every spec cites, each read against the tree on a stated date. The specs
point here instead of each re-deriving them.

## Where it came from
The research that fed this effort, by path — it archives with the effort — and an `Archive:` line when
only this session can name the archive home (step 5).

## What this effort does NOT do
The out-of-scope list, each item with where it lives instead. A seat never touches what is named here.

## Baselines
MEASURE these — run the suites and quote the real numbers. The GATE re-measures them; every seat cites
them and measures only a lane this section does not name. Per lane: the result, **the exact invocation**,
**the environment it was measured in**, and **its duration**. Three things that each cost a live run:
- **A number without its invocation is not a receipt** — it invites the next reader to widen its scope.
  Say which projects ran, not just a total.
- **State the environment.** A baseline measured with the stack down is a different number from one
  measured with it up, and a seat that runs the wrong one sees a wall of red and suspects its own diff.
  If a lane cannot run without infrastructure, say so and say what to do instead — do not invent a total.
- **A KNOWN-RED gets its own block, and it says "this is not your regression."** Quote the failure, name
  why it fails, and say which count means fixed vs newly-broken. A seat meeting an undisclosed red will
  reasonably suspect itself and burn a turn proving otherwise.
- **Name the LOAD ARTIFACTS and the tests that flake, individually.** A lane can be green in substance and
  unstable under load — five failures that are all `Test timed out in 5000ms` with zero assertion failures
  are a machine artifact, not a defect, and a runner that crashes outright on 1 of 2 runs is a third state
  again. **List the flaky tests by name**, because "5 timeouts" is indistinguishable from a seat's own
  breakage, and the ones nearest the session's subject are exactly where it will misattribute. Say what to
  do: run the lane unloaded, never beside another suite, re-run once on a crash and stop on two.

## Platform state
What is known-broken or known-fixed in the machinery this pipeline stands on, and what a seat should do
when one of them misbehaves. VERIFY each claim against the code or a row; never write it from memory.
A brief that calls a fixed defect broken teaches the coordinator to work around nothing.

If this pipeline CHANGES the machinery it runs on — the ledger, the wake digest, the audit lane, the
sentinel, the gate — say so here, and tell the coordinator to expect to meet that defect while fixing it.
Meeting it is a first-hand receipt worth more than the spec's analysis: journal it and cite it in the fix.

## The coordinator's beliefs, with provenance
Each load-bearing claim and which pipeline, row, or commit established it. A seat that finds a mismatch
has produced something worth more than a build hour. **Never head this section with a claim that
questioning it counts against the session** — that framing gets pointed at exactly the claims that
turn out to be wrong.

## Close-out
Per-seat artifact filing · what the PR must say · the owner's quick pass (short and ordered, offered in
the chat) · the receipt this pipeline owes about itself · **the step before the merge: `pipeline-review
{topic}` in a fresh session**, which finishes what the run left and answers whether the PR can merge.

**A HUMAN STEP OWES A RECEIPT, NOT A NARRATION.** If the sequence has a human `step` row, carry this rule
into the brief verbatim: the step is exempt from `plan.md` (there is no build to plan) and is **NOT**
exempt from an independent record. It files `sessions/{step-slug}/receipt.md` in its own commit — each
check id, what was run, the literal result, and who observed it. Every seat has TWO voices, the seat's
tldr and the coordinator's tracker, and the retro's ceremony audit is built on cross-reading them; a step
recorded only by the coordinator has ONE, and the one voice is the one whose errors nobody else catches.

## The kick — paste this verbatim as the coordinator's task
> You are the COORDINATOR of the {topic} pipeline. Invoke the `spec-coordinator` skill, then read
> `docs/research/{topic}/00-ignition-brief.md` and follow it. Your branch is `{the effort's branch}`.

Deltas true of THIS kick only (a concurrent pipeline, a model override, a one-off probe) go here as a
short list. Everything else is already in this brief — the task string is a POINTER, not a copy, and it
stays short because a task buried in a run row cannot be diffed or reviewed the way this file can.
```

**Do not restate the ceremony here.** The coordinator's procedure lives in `spec-coordinator` and its policy
is the one § This repository's rails (repository-owned) names, which a hosted run also carries in the
un-skippable policy suffix the control plane supplies; a brief that re-teaches them accretes
into prompt-law that breaks the coordinator it was meant to steer. The brief carries THIS RUN's
choreography and nothing else.

**The brief must be committed to the base branch before the run is kicked.** The coordinator reads it
from its worktree checkout, and the kick text points at it — so an uncommitted brief leaves it with almost
nothing. That makes it ignition's first gate, and it is the reason this file is worth authoring carefully.

## The `project-status.md` template

Not a spec — the **living tracker**, the coordinator's live journal. Ship it with its section
notes intact: they are where the tracker's own rules live, and they render invisibly in a markdown
viewer because they are instructions to the coordinator, not content for the human reading it.

```markdown
# {Topic} — Project Status

> The coordinator's ledger. Advanced at every session boundary, never reconstructed at close.
{the machine header docs/_meta/docs-workflow.md § Doc metadata (repository-owned) prescribes, at the word for `wip`}

## What this is
{one paragraph}

## Session status
<!-- ready -> building -> SHIPPED {sha} / PARKED {sha}. One line per row, by the brief's ids; the sequence
     itself lives in the brief and is never copied here. -->

## Rulings made during the run
<!-- Append-only. What was settled at authoring is the brief's; this section holds only what the run rules. -->

## What's verified (trust basis)
<!-- What a build session may take on faith, and what it must re-check itself. -->

### Session {X} — spec {NN}
<!-- The journal, one prose section per session. The ruling AND its reasoning, recon corrections,
     what the coordinator verified itself, mid-build directives, anything worth not forgetting.
     Every entry stays independently readable by an ordinary offset/limit read — a section can be
     paged and addressed by heading index; a table cell cannot be split by any reader that exists.
     This is the raw material the retro is written FROM. -->

## Deferred findings log
<!-- THIS HEADING IS VERBATIM AND MUST NOT BE RENAMED. It is the destination every seat, review
     and retro is pointed at by path + heading; a pipeline that renames it makes its own findings
     unroutable to anyone who does not already know it — a review seat, whose entire value is having
     none of the run's context, files to the name it was given and nowhere else.

     {PREFIX}-n from ONE sequence for the whole pipeline, allocated by the coordinator only. One record per
     finding; tag category INSIDE the record rather than opening a second log with its own numbering.
     A SEAT OR REVIEW NEVER MINTS ITS OWN ID NAMESPACE — a second sequence beside the coordinator's
     produces two findings under one id, and a reader who sees the id believes it handled.
     Written at the moment of the finding, never batched at close.

     Each record carries FIVE fields, and the fourth is what makes it a record rather than a note:
       {PREFIX}-n · what is untrue or at risk · the receipt (file:line) · DESTINATION · status
     A record with no DESTINATION is a note. The legal destinations are the closed set in
     `spec-retro`'s findings disposition pass — this log is a HOLDING PEN, not an exit, and
     "deferred log" is therefore never itself a destination.

     A FINDING WITH A CODE FIX IN THIS EFFORT'S OWN CODE NEVER GOES TO A LIVING DOC. Its destination
     is the fixit, or `to fix before the merge`, which the pipeline review drains.

     THIS LOG IS DRAINED AT PIPELINE CLOSE by the retro's disposition pass: every entry leaves with a
     destination or an explicit CLOSE, and the tally is published. Author the log knowing it must
     drain — a log that is never drained outlives its pipeline and is read by nobody. -->

## Process incidents log
<!-- The moment behaviour is wrong — including the coordinator's own slips. -->

## Session-ID ledger
<!-- Seat -> the harness's session id -> window name. Written as each seat is armed. -->

## Working-doc manifest   <- INCLUDE THIS SECTION ONLY IF THE PIPELINE HAS A P ROW
<!-- Row P is handed a LIST, never a directory: docs/working/ is a shared queue, and a seat that infers
     membership from the folder can archive a neighbouring effort's docs — which it cannot undo.
     DERIVE this as the pipeline runs; do NOT budget it at authoring. You cannot know the names up front
     (each seat creates its working doc at close-out) and you cannot know the COUNT either — a
     conditional fixit row adds one.
     The coordinator writes each name at the reap that creates it, in the same pass as the SHIPPED row.
     Rows that produce NO working doc — the review row — are recorded as such, not left blank. -->

| # | Working doc | Produced by | Status |
|---|---|---|---|
```

**Never generate a `## Checkpoint ledger` or a `## Coordinator decisions` section.** The session section
*is* the decision record; a parallel section splits one narrative across two places.

## `live-checks.md`

One file at the effort's root, **created with no rows**. **Live checks are the owner's**: the file holds
only the rows the owner dictates, the coordinator writes a row only when the owner dictates it, and nothing
is aggregated into it — a seat's FINAL TLDR section (e) is what the owner could try, said in the chat, and
never a row. Create the file at authoring time so nobody invents a second one.

**The status vocabulary carries a PARTIAL, not just pass/fail:**
`owed` · `passed` · `failed` (a failure is a finding, not a retry) · `not exercised` (with the reason — an
honest and useful result) · **`partly` (with which half held and which did not)** · `superseded` (with
what replaced it).

**And a row whose subject decomposes into halves owned by different actors is authored as TWO rows.** A
single passed/failed cell over a check whose seed half was clean and whose platform half defeated it has
to invent a status to record the truth. **If you can name two owners while writing the row, write two
rows.**

**ONE WRITER, ON ONE PERSON'S WORD.** A seat never authors or edits a row. A seat whose change makes a
dictated row false says so in its FINAL TLDR, quoting the row, and the coordinator corrects it. Author no
instruction that sends a seat's checks into this file.

## Notes

- **Cardinal rule — *spare no crumb*.** `pipeline-create` is an **exploder**, not a condenser. Carry every
  decision, every rejected alternative, every verified fact, every gotcha out of the plan and into the
  specs. If a spec is *shorter* than the plan section it came from, it probably dropped a crumb.
- **Self-contained, like `docs-backlog`.** Assume the plan file (a scratch file under the harness's own
  folder), the chat transcript, and any subagent reports vanish. Inline their load-bearing content; never
  point at ephemeral state as the source of truth. Cross-links to *other durable docs* are fine.
- **Lifecycle.** Specs live in `research/{topic}/` through the build. When the effort ships, `docs-process`
  archives the brief + every spec + the working docs together into the home `docs-workflow.md` § The
  archive convention (repository-owned) names, in its shape — the spec set *is* the design history.
- **Anti-fabrication.** A spec's header verified date is the date it was *authored against the code it
  cites*, not a promise the code stays unchanged. Only write facts you actually checked this run.
- **Author against the HEAD the run will start from — and know what that does not buy you.** Authoring close
  to HEAD reduces drift; it does not substitute for a seat reading the code. Specs authored against the
  exact HEAD they ran on have still had a load-bearing claim overturned at recon in every one. So write
  specs as HYPOTHESES: state assumptions explicitly, because they are the first things recon tests, and
  make them easy to correct.
- **Anchor-checking isn't design-checking.** A spec can ship with every anchor verified and a genuine
  arithmetic bug. Work the DESIGN against real seeded state, not just the citations.
- **Settle what reading or research can settle; leave one genuine fork OPEN per spec.** A "find out
  during the build" is work for now, or for `pipeline-audit`: a seat that must research an outside fact
  mid-build stops to do it. What stays open is one real design fork per spec, with an embedded
  recommendation (options a/b + "my recommendation, confirm"). It guarantees the judging seat actually
  judges, and the builder's answer has beaten both the spec's and the coordinator's designs.
- Does NOT create working docs, patch living docs, or archive anything.
