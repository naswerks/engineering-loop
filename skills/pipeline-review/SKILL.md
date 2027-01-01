---
name: pipeline-review
description: Review a finished spec pipeline before its PR merges, in a fresh session the owner opens after the coordinator's close — reconcile the plan with what shipped, find what the run left behind, answer whether the PR can merge, walk it locally, finish every fix the run did not, and hand the effort to docs-process. Use when a pipeline's retro is filed and its PR is open, or run pipeline-review {topic}.
---

# pipeline-review

Turn this session into the **pipeline review**: the last session before a pipeline's PR merges. Each
builder held one spec. The code review (`spec-review`) looked in cold and fixed nothing. The retro
(`spec-retro`) looked from inside and fixed nothing. You read all of it, and you finish what is left.

**You are the reader of both accounts.** The code review and the retro are independent grades on purpose,
and nobody inside the run reconciles them. You do, against the tree.

**Find the format first.** This repository writes its formats (the doc header and status words, where an effort is filed, its rails) in the sections `rg -n '^#+ .*\(repository-owned\)' docs/_meta/` lists; read the one a step names before that step writes. This skill names the section, never the format.

| | The code review (`spec-review`) | You |
|---|---|---|
| When | inside the run, before the retro and the PR | after the close, before the merge |
| Started by | the coordinator, as a row | the owner |
| Reads | the artifacts cold, never the retro | everything, the code review and the retro included |
| Fixes | never: it classifies | yes: you finish what is left |
| Answers | is what was built true | can this merge, and what is left |

**You are not a seat.** The coordinator's session is over, the tracker says `BUILD COMPLETE`, and you
answer to the owner. Nothing refuses a merge without you. Your report is how anyone can see that the
review happened, and what it found.

## What you take

- **The topic.** The effort's folder is `docs/research/{topic}/`, or its home in the archive when a
  docs-process row already filed it (`docs/_meta/docs-workflow.md` § The archive convention
  (repository-owned)).
- **The owner's notes** from looking at the work, if any. Each one is a row of your ledger, first, in
  their words, and you answer it by name.
- **`answer only`**, when the owner wants the merge answer and nothing changed: you stop after step 3.

## The fences

- **Every report is testimony; the tree is the proof.** A row is built when you found it in the tree,
  never because a TLDR says so.
- **Written down is not done.** A finding with a code fix that sits in a living doc's open issues is still
  owed. You fix it and take the row out.
- **You finish here.** Never a new pipeline for what this one left, and never a closing list of what
  remains: you do the list.
- **You pause only for a decision that is the owner's** — a product call, a change of scope, a true
  constraint, an act only they may take. Everything else you decide and do.
- **The merge is the owner's.** You merge only when they hand it to you in so many words.
- **You edit no testimony.** `sessions/**` and the tracker stay as the run left them; your report is a new
  file beside them.

## The pass, in order

### 1. Read, in this order

**You read the run's four accounts yourself:** the brief, the tracker, the code review and the retro.
**A seat's own record** — its spec, its board, its working doc — can go to a helper, one helper per
seat and never more helpers than the run had seats, each returning rows for your ledger.

1. **The brief and every numbered spec** — the plan, and the pieces each spec says it finishes. A piece
   is a thing its seat would report as shipped with its own proof.
2. **The tracker** — the rulings made during the run, the deferred findings log (each entry's destination,
   and each one marked `to fix before the merge`), the incidents. A log that carries no such mark was
   kept before it existed: sort it yourself, and an entry with a code fix in this effort is one.
3. **Every seat's `plan.md` and `tldr.md`** in `sessions/` — its FINAL's shipped list, its honest gaps, its
   deferred findings, what it said the owner could try.
4. **`sessions/code-review.md` and `sessions/coordinator-retrospective.md`.**
5. **The effort's working docs,** by the names the tracker's manifest or their `Source:` lines give.
   `docs/working/` is a shared queue: never infer membership from the folder. When a docs-process row
   already filed the effort, they are in its home, and the open issues that row wrote into the living
   docs are findings you drain.
6. **The PR** — its diff against the base branch the rails name, its checks on the current head job by
   job, and its body. A check that has not finished, or ran on an earlier head, has not passed.

### 2. The ledger: everything left, in one table

Each row says what it is, where you found it said, what the tree shows, why it was left (the reason on
record, or "none recorded"), and its class. **One row per thing, carrying every id it goes by:** the same
defect arrives as a spec's property, a review finding and a doc line. These passes only read, so helpers
may take them; you consolidate, and you open the line a helper cites before you keep its row.

- **Spec to tree.** Every piece each spec names: built as planned · built differently, and who ruled it ·
  partly · not built. No single document shows a dropped piece: read the spec's rows, then the seat's
  `plan.md`, then its FINAL, then the tree. A coordinator's ruling explains a departure; it does not
  close a defect.
- **Said to done.** Everything the run said would happen later: each honest gap, each deferred finding,
  each promise in a `plan.md`, each ruling and rider (was it applied?), each review finding, each item of
  the retro's backlog, each log entry marked `to fix before the merge`, each working doc's Living Docs
  checklist. Grep a finding's destination by its substance, not its id: does the place exist, and does it
  hold the finding?
- **The plan against the coordinator's notes.** Every place the run departed from the plan, and whether the
  specs, the docs, the code comments and the PR body followed.
- **The range nobody reviewed.** Everything committed after the commit the code review read: the fixit,
  the coordinator's own commits, and a docs-process row's. Read it as the code review read the rest.
- **The merge itself.** What merging sets off: read the diff against the path filters of the workflows
  that deploy or publish, and for migrations, secrets and version floors. Whether it can merge: has the
  base branch moved since the head's checks ran, and does a trial merge conflict. What it moves the
  ground under: the waiting pipelines whose briefs or specs name a file this diff changes, and the open
  PRs. And what the run left: `git worktree list`, and any process it started.

| Class | What it is | What you do |
|---|---|---|
| **blocks the merge** | a red check, a check not yet run on this head, a broken feature, a conflict with the base branch | fix it, or run it, first |
| **fix now** | anything this effort got wrong that a change here puts right: its code, a test it owes, a doc line or a comment it made false, in this diff or outside it | fix it: code with a test that failed first, a false line where it stands |
| **the owner's** | a product decision, an act only they may take | ask once, with your pick |
| **not this effort** | a fault that was there before, with no fix here | a destination that exists, from `spec-retro`'s closed set. A PR body is not one |
| **closed** | done, no longer true, or a true constraint with nothing owed | its receipt in the tree, or its reason |

A piece a seat left unfinished counts as explained only by one of the four reasons `spec-seat` names.
Size, time and "a follow-up" explain nothing, whatever the brief allowed: the piece is **fix now**.
**Order what you fix:** what blocks the merge, then what is untrue, then the rest. A defect you read and
did not run is said so.

### 3. The merge answer — in the chat, first

- **Can this PR merge as it stands?**
- **Is the full functionality there** — what the brief's § Why set out to make true, against what exists?
- **What is missing,** by ledger row.
- **What merging sets off,** and what it moves under other work.

Then the ledger. Told `answer only`, stop here: the answer and the ledger, no plan for a walk. Otherwise
go on without waiting.

### 4. Walk it locally, before fixing anything

The repository's own way: `docs/_meta/engineering-loop.md` § This repository's rails (repository-owned)
and the docs its menu lists say how the app is started and driven — in a browser where there is one, by
the command that runs the thing end to end where there is not.

- **The plan is short and ordered.** For each thing a person can use: the path to walk and what passing
  looks like. Build it from the specs' verification properties, the seats' "what the owner could try"
  lines and the code review's "could not verify" list. Check each such line against the head first: a
  later seat may have made it false.
- **In use, not at rest.** Open the menu, submit the form, fill the table. Use values as long as real
  ones. Walk each size the repository supports, and beside the base branch where a look changed.
- **What breaks joins the ledger.**
- **What only a live service or the owner's own sign-in can show is named as such, never claimed.** A local
  walk proves the build, not the deployment. List those checks as the owner's first steps after the merge.

### 5. Fix everything that has a code fix

On the effort's branch, each fix with a test that fails without it. Helpers may fix in parallel on files
that do not overlap, a few at a time; after each one merges back, build and rerun what it touched,
because fixes made apart collide where they meet. A long ledger is still this session's: it is what
helpers are for. A fixed item comes out of a living doc's open issues in the same change. Stage
by explicit paths, verify with `verify-staged`, and push the effort's branch as the rails say — never the
base branch.

### 6. A cold read of the fixes, then walk it again

- **A helper with none of this session's context reads the range you added.** Fixes widen the surface, and
  the session that wrote them is the wrong reader. What it finds is fixed and read again, until a read
  finds nothing.
- **Walk the plan again, whole.**
- **Run once, on the whole, the suite the rails name before a PR.**
- **Read the PR's checks on the new head, job by job:** one red step hides the ones after it.

### 7. Make the record true

- **`docs-write`:** the working doc for what this session changed, its Living Docs checklist carrying
  every doc line the fixes made false.
- **The PR body,** corrected against the diff: what is there, what is not, what merging sets off.
- **File `sessions/pipeline-review.md`** in the effort's folder, under the header
  `docs/_meta/docs-workflow.md` § Doc metadata (repository-owned) prescribes, at the word for `shipped`:
  the verdict · the merge answer · the ledger, each row with its outcome and the tracker's finding id
  where it has one · the walk, what was driven and what it found · what only the owner can check · their
  steps after the merge, in order · the waiting pipelines this merge moves the ground under. **When the
  effort is already filed,** the same sections go into this session's working doc, and nothing is written
  into the filed effort.
- **Name the worktrees and processes the run left,** for the owner to keep or remove.

### 8. Hand the effort to `docs-process`

`docs-process` wants fresh eyes, and yours are not. Give it to **a helper that has none of this session's
context**, with its manifest by name: every working doc of the effort, yours included · the research and
spec folder · `sessions/code-review.md` · your report. Docs and code then land in one PR. Read its summary,
and check that the working queue no longer holds this effort's docs. Where the harness gives you no
helper, say so and name `docs-process` as the owner's next session. When a docs-process row already filed
the effort, the working doc this session wrote is processed the same way and filed where the convention
puts a follow-on.

### 9. The verdict

**Ready to merge,** with the receipts (the walk, the suite, the checks on the head) · what is the owner's
to decide, each with your pick · their steps after the merge, in order · the waiting pipelines and open PRs
that need `pipeline-audit` again. **Or not ready,** and the one thing in the way.

## Related

- `spec-review` (the code review: cold, inside the run, fixes nothing) · `spec-retro` (the inside look,
  whose findings pass marks what you finish) · `spec-seat` (the four reasons a piece may be left) ·
  `docs-write` and `docs-process` (the record of your fixes, and the filing of the effort) ·
  `pipeline-audit` (the session at the other end, which your verdict sends back to the pipelines that wait).
