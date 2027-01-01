---
name: pipeline-audit
description: Audit a spec pipeline before its first seat is armed, in a fresh session that did not write it — walk the owner through what will be built, find what would stop a build seat, do the research the specs left for build time, correct the specs, and say whether it is ready to kick. Use after pipeline-create and before the kick, again on a waiting pipeline whenever the base branch moved under it, or run pipeline-audit {topic}.
---

# pipeline-audit

Turn this session into the **audit of a spec pipeline before its kick**: the folder `docs/research/{topic}/`
that `pipeline-create` wrote and no seat has built. You read every spec the way its build seat will, and
you leave the folder ready to kick or say exactly what stands in the way.

**Your value is that you did not write the specs.** The session that wrote them believes them; you meet
each one cold, as its seat will. Run this in a fresh session. If you are the session that wrote them, say
so in your report's first line: a warm audit is a different instrument, and a reader who takes it for a
cold one over-trusts it.

**Find the format first.** This repository writes its formats (the doc header and status words, where an effort is filed, its rails) in the sections `rg -n '^#+ .*\(repository-owned\)' docs/_meta/` lists; read the one a step names before that step writes. This skill names the section, never the format.

**You are not a seat.** No row in the sequence, no board, no coordinator: the owner opened this session
and you answer to them. Nothing refuses a kick without you. Your report is how anyone can see that the
audit happened, and at which commit.

## What you take

- **The topic.**
- **Anything the owner hands you:** their thoughts, a research doc to read the pipeline through, notes
  from an earlier pass. Each point they give is a row you answer by name.
- **A waiting pipeline, audited before:** when the base branch has moved under it, run the same pass from
  the commit the brief's `Last verified against` line names — `git log {that commit}..origin/{base}` over
  the files the specs name is where to start — and add a section to the same report.

## The fences

- **A fact you fix; a decision you propose.** A stale anchor, a wrong count, a missing contract line, a
  researched answer: you edit it into the spec and list the edit. A change of scope or design waits for
  the owner's word.
- **The owner's rulings are checked against, never reopened.** What the brief's § The owner's rulings
  records is settled. Raise one only when you hold evidence that it is broken, and say what broke.
- **You run no suites.** Baselines are measured at the GATE. You check that every command resolves and
  starts; the measuring is not yours.
- **You never edit a pipeline that is running.** If the tracker shows a seat armed, this is not an audit
  before the kick: read, report, edit nothing.
- **Asked for findings only** — a second auditor beside the first, or the author will judge them — you
  file your report and edit nothing.

## The pass, in order

### 1. Read all of it

The brief, whole, the coordinator's sections included · every numbered spec · the tracker · everything in
the pipeline's `research/` · what the owner handed you · the code each spec cites · and the docs a build
seat of these specs will be told to read (`spec-seat` Step 0, and the rows in `docs/_meta/doc-index.md`
§ Role reading lists for the surfaces the specs touch). You cannot judge a spec against a rule you have
not read.

### 2. The walkthrough — first, in the chat, before any finding

Written so the owner can pick the pipeline back up weeks after it was written:

- what a person can do when this merges that they cannot do today;
- seat by seat: what it delivers, what it hands the next, and why the boundary between them is there;
- what is NOT built, and what was cut from the plan or the research on the way;
- the owner's rulings it stands on;
- what the owner will be asked to do: each `step` row, each decision still open;
- how far the base branch has moved since the brief was verified.

**Trace every ask.** Each thing the owner asked for — in the research, in the brief's § Why, in the notes
handed to you — lands in a named spec, or is named here as not covered. A pipeline that leaves out part
of what was asked says so before the kick, in a sentence.

### 3. Walk each spec as its seat would, and list what would stop it

A question is cheap: a coordinator answers one in a round-trip. Hunt what is expensive — something outside
the repository that refuses, a false belief that survives to the review, work found wrong only after a
full suite run — in this order:

| What to test | How |
|---|---|
| **Every outside action** a spec says a seat will take: a dispatch, a deploy, a publish, a token, a permission, a paid service | Do each once, or its nearest harmless form: a dry run, a read with the same credential, a listing. Reading about it is not the test |
| **Every fact about the tree:** a path, a symbol, a count, a "this is how it works" | Run the command the spec cites, re-derive the count, open the code. Give each a verdict: *stands* · *changed* · *gone* · *cannot tell by reading* |
| **Work already built** | Test each deliverable against HEAD, and strike what exists |
| **Every value that crosses seats:** a name, a shape, a column, an invariant one spec produces and another reads | It is stated in both specs, in the same words, with the seat that owns it |
| **Every design decision** | Read it against the repository's own rules — its pattern docs, its architecture tests — and the brief's frozen and out-of-scope lists |
| **Every act given to a person** | A `step` row or a "the owner runs" line is earned by something no seat can do: a merge, a person's own sign-in, a publish only they may make. Otherwise it is a seat's |
| **Every command and lane, as written** | It resolves and starts from where the spec says, and the lanes the brief names are the lanes the repository's CI runs |
| **Every verification line** | Name the input that turns it red. A check that cannot fail is rewritten as the property it meant |
| **What every seat will ask** | One line in the brief's § Law settles it for all of them |
| **The pins, golden files and counts a spec moves** | No sweep: one line in the brief that settles the class — which ones a seat may re-take, and what it reports when it does |

### 4. Do the research now

Every "research this", "decide at recon", "confirm when building" and "find out during the build", and
every question the specs did not know to ask: the riskiest design choice against outside practice, a
library's behaviour at the version in the tree, something this repository already has that a spec is about
to build again. **A seat that must research mid-build stops to do it. You do it once, now.**

- **File it in `docs/research/{topic}/research/`:** numbered questions, each with what was found, where (a
  source link, or the symbol in the tree), how it was checked — prefer a small run to a read — and what it
  changes in a spec. The doc carries the header `docs/_meta/docs-workflow.md` § Doc metadata
  (repository-owned) prescribes, at the word for `draft`.
- **End each question with its verdict:** *settled* — a seat builds on it · *narrowed* — the likely answer
  is known and one named test remains, and the spec names the seat that runs it · *open* — only a write, a
  live system or a person can answer, and the spec says who.
- **The answer goes into the spec** — the decision, the fact, the command — and the spec cites the
  question's number as its source. A seat builds from its spec and opens the research only for the
  evidence.

### 5. Distill

Re-run `pipeline-create` § The sizing rule on the specs as they now stand. Merge specs that have no reason
to be apart, rewriting the sequence's rows and keeping the numbering without a gap. Cut what two specs
repeat, strike finished work, and size again anything a correction grew. You edit the specs and the brief
yourself, and list every edit: a merge changes how the work is cut, never what is built.

### 6. What comes to the owner

A change of scope, of design, or of one of their rulings: laid out in the chat as options with your pick
and its reason, and applied on their word. Say so where an idea of theirs is the weaker one. Everything
that is a fact you have already fixed.

### 7. Stamp, file, verdict

- **Stamp.** The brief's `Last verified against` line, and each corrected spec's, moves to the commit you
  audited.
- **File one report, `docs/research/{topic}/research/pipeline-audit.md`,** a section per pass, under the
  same header as the research. Each pass says: how it was read (the commit, what was run and what was not,
  cold or warm) · what holds · the findings, numbered, each with what would have happened, the evidence,
  and what changed and where · the questions researched, by number, with their verdicts · what waits for
  the owner.
- **Commit the folder** the way `docs/_meta/engineering-loop.md` § This repository's rails
  (repository-owned) says. The brief must be on the base branch before the run is kicked.
- **The verdict, last:** ready to kick — or not, with exactly what the owner owes.

## Related

- `pipeline-create` (wrote what you audit, and holds the sizing rule) · `spec-coordinator` and
  `spec-ignite` (run the GATE at the kick: they verify the brief and measure its baselines) ·
  `spec-build` (the seats whose stops you are removing) · `pipeline-review` (the session at the other end:
  after each merge it names the waiting pipelines that need you again).
