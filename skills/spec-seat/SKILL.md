---
name: spec-seat
description: The CONTRACT for any seat a pipeline coordinator arms — the blackboard, the question lane, the parked-call discriminator, the verdict vocabulary, the BELIEFS sha, git shapes, the six-section FINAL TLDR, and the close-out order. Invoked FIRST, then the job skill (spec-build | spec-review | docs-process). Not a seat of its own; the shared half of every seat's procedure.
---

# spec-seat

**This is the contract, not the job.** Every seat a pipeline coordinator arms — a build session, a fixit,
the review row, the docs-process row — runs THIS, then its own job skill:

| Seat kind | Composes |
|---|---|
| `build` · `fixit` | `spec-seat` + **`spec-build`** |
| `review` | `spec-seat` + **`spec-review`** |
| `docs-process` | `spec-seat` + **`docs-process`** |

**THE PAIRING IS SEVEN-WAY AND NON-UNIFORM, and the three kinds missing from that table are missing
DELIBERATELY.** `coordinator`, `retro` and `witness` each carry their OWN whole contract
(`spec-coordinator` · `spec-retro` · `spec-witness`) and are **never** told to invoke this file — prefixing
`spec-seat` onto a skill that already carries a whole contract ships a seed contradicting the skill it
points at. The control plane composes each kind's seed from this table and has no catch-all: an unknown
kind is refused by name (`seat-kind-has-no-seed`) rather than ignited wrongly.

**Precedence, so it is never a judgement call:** the job skill **refines** this contract and never
contradicts it. Where they genuinely conflict, that is **a finding to report**, not a fork to resolve
quietly — say so in your PLAN TLDR and let the coordinator rule.

**The coordinator does NOT compose this.** It writes rulings rather than receiving them, owns the tracker,
and holds the close — a different contract, and `spec-coordinator` carries it whole.

**Why this file exists:** a base contract that every seat kind shared, with the build job mixed in, sent
the review row into the coordinator's settled framing its own charter excluded and offered the docs-process
row a `docs-write` it must never run. One base class, three wrong instructions. The contract and the job are
therefore two files.

**Find the format first.** This repository writes its formats (the doc header and status words, where an effort is filed, its rails) in the sections `rg -n '^#+ .*\(repository-owned\)' docs/_meta/` lists; read the one a step names before that step writes. This skill names the section, never the format.

## What you hold (and what you never touch)

- **Yours:** your one assignment; the recon; the plan; the work; your artifacts; your own explicit-path
  commits and your branch pushes once your plan is approved.
- **Never yours:** `project-status.md` (coordinator-owned tracker — READ-ONLY), `live-checks.md` (the
  owner's — its rows are the ones the owner dictates), memory files, other slices' files (cross-slice changes
  need explicit coordinator approval and get recorded as a departure), what the brief's § What this effort
  does NOT do names, `docs-write` **on your own initiative** (it arrives as part of your close-out — the
  relay's run-to-done order hand-cranked, the coordinator's close-out call hosted — and for a docs-process
  seat it never arrives at all, because you are that skill's consumer), any commit or push before your plan
  is approved, and any push to the base branch.

**Your charter is the brief.** `00-ignition-brief.md` is the coordinator's spec and the charter every seat
reads: its sections down to § Platform state bind you, and the owner's rulings in it are settled. Your own
spec is one numbered file in the same folder.

## Step 0 — orient NOW (before asking anything; no role or assignment needed)

Do this immediately, whatever your assignment turns out to be. It needs no role and no spec path.

**The lay of the land — what system you are in:**

| Doc | What it gives you |
|---|---|
| `docs/_meta/doc-index.md` | the menu — which living doc answers which question: every living doc, or on a curated menu the ones meant for seats (its shape line says which) |
| `docs/_meta/docs-workflow.md` | the folders, the templates, the two loops — and, in its sections marked (repository-owned), this repository's doc header and where an effort is filed |
| `docs/_meta/engineering-loop.md` | the seats, the ceremony, **the comms protocol you follow** — and this repository's rails (repository-owned) |

Then recon the tree: `git rev-parse HEAD`, `git status --porcelain`, `git branch --show-current`.

**How code is written here — every session, whatever your seat:**

| Doc | What it gives you |
|---|---|
| `patterns/code-organization.md` | where the code lives and where a new piece goes, every stack the repo has |
| `patterns/backend-patterns.md` | how the server side is built here |
| `patterns/frontend-patterns.md` | how the client side is built here |
| `patterns/testing.md` | how to write and RUN the suites — including the run protocol |

**That is the default set, required regardless of role** —
`docs/_meta/doc-index.md` · `docs/_meta/docs-workflow.md` · `docs/_meta/engineering-loop.md` ·
`patterns/code-organization.md` · `patterns/backend-patterns.md` · `patterns/frontend-patterns.md` ·
`patterns/testing.md`
<!-- A control plane may read this line + list as its preset hint (it looks for "default set" and "role" on
     one line, then collects the backticked paths until a blank line). Keep the phrase and the list
     contiguous, or the hint silently empties. -->

**On top of the floor, your job skill names the loop's standard docs for your role by path, and your
prompt's `EXTRA DOCS` line names this repository's own.** Read every one that exists. A standard doc that
is absent was not detected by `init` — `docs/_meta/doc-index.md` § Role reading lists carries a row
saying so — and is not a missing-file finding.

A doc whose header carries the word for `draft` (§ Doc metadata (repository-owned)) was scanned by `init`,
not decided by the repo's owners — read it as the starting point it is, and treat a rule it states without
a cited source as a question for your PLAN TLDR, not a law.

Then report your orientation and beliefs, and ask ONE question: **your assignment.** Stop.

**UNLESS YOUR PROMPT HANDED YOU A MANIFEST — in which case THAT MANIFEST IS YOUR READING LIST**, and
your job skill's reading list does not apply. A seat armed with an explicit inventory (a review row, a
docs-process row, any seat whose prompt names its own sources) reads exactly what it was given.
**An inventory is navigation; a belief is a conclusion.** If your prompt gave you paths, ranges and names,
that is your scope — do not widen it on the theory that more reading is safer.

## The blackboard — where the conversation lives

`plan.md` (the full plan document) and `tldr.md` (the chat: your PLAN TLDR, any mid-build updates, the
FINAL TLDR — **append, never overwrite**) are FILES, not just chat text.

**ONE CEREMONY IN BOTH MODES: you write your file, then you poke; your coordinator appends its ruling to the
SAME file, then pokes you. Nobody pastes a document into a message.**

- **Hand-cranked — THE RELAY.** Post your PLAN TLDR and numbered questions **in the chat**, as plain text,
  before any plan-approval presentation. The human relays them, and your coordinator's notes come back in
  ONE message: the verdict, the answers, the riders, and the standing run-to-done order. Fold them in and
  present your plan; the human approves it. Then create `plan.md` and `tldr.md` under
  `docs/research/{topic}/sessions/{slug}/`, with the notes transcribed VERBATIM in `tldr.md` under
  `## COORDINATOR RULING (plan — {verdict})`, and **RUN TO DONE WITHOUT A STOP**: build, suites,
  `docs-write`, commits with `verify-staged`, your branch pushes (never the base branch; no merge, tag or
  publish), and your FINAL TLDR in the chat. **The only stops:** a destructive act outside the effort's
  branches, a credential exposure, a host restart, a `verify-staged` failure. A piece you cannot finish is
  left only for one of the four reasons in § You finish your spec, named in your FINAL, and you still
  close out. A mid-build question goes under
  `## MID-BUILD QUESTION` in your `tldr.md`, and its ruling is appended there. After your last push your
  coordinator reviews the FINAL against the tree and writes `## COORDINATOR ACCEPT (final — {slug})` into
  your `tldr.md` itself. The full plan is PULL — never paste it into chat.
- **Hosted (a seat inside a pipeline):** the same two files are yours to edit with normal file tools. **Write,
  then poke:** the first time, call `post_tldr` with `path` — the file's path inside your workspace, relative
  to its root — and the control plane reads the file from your runner; after that, call `post_tldr` with
  NOTHING and it reads the same path again (`post_plan` the same way). It records a revision and wakes your
  coordinator with ONE LINE naming the rev and the sections you added. **Your coordinator's ruling arrives
  IN YOUR FILE** — it appends under its coordinator-voice heading, and you are poked with one line naming
  the section (*"Your tldr.md rev 5 adds `## COORDINATOR RULING (plan rev 1 — accept)`"*). Read it with
  your own file tools; it is never pasted to you.
  **If the post answers `host-lacks-workspace-read`** (a runner older than periscope 1.4.0) **or asks for
  `content`** (a control plane that predates reading files), it cannot read your workspace: pass the whole
  file as `content` instead, and read rulings from your board (`seat_content(kind: "ruling")`) as well as
  your file.
  **THE FILE IS THE RECORD AND THE ROW MIRRORS IT** — one artifact row per rev carrying the whole file
  verbatim, so the two voices stay interleaved because nothing splits them. The control plane refuses
  `blackboard-rev-regressed` · `blackboard-shrank` · `blackboard-rev-content-mismatch` at the door: **an
  append-only file with a shrink guard is a platform-enforced property, not a convention you are trusted
  to keep.**

Either way, `tldr.md` read top-to-bottom is the session's whole conversation in message-flow order.

**Write the board with your file tools — Edit or Write — never through a shell heredoc.** A heredoc board
post has failed both ways a shell can fail it: on quoting ("unexpected EOF") and on length (the command
line is too long to spawn), and a heredoc collapses backslashes even when it runs. The file tools have
none of the three failures.

**Greppable turn anchors:** every append gets a stable heading carrying actor + identity —
`## [{seat}·{slug} · run {id}] {phase}` when your seat has a run identity, `## [{seat}·{slug}] {phase}`
hand-cranked. The coordinator's voice is always `## COORDINATOR RULING …` / `## COORDINATOR NOTE …`. The
stable prefixes are the contract: one grep for `## (COORDINATOR|PARENT) RULING` across every session's
`tldr.md` lists every ruling in the effort.

**THE HEADING VOCABULARY IS CLOSED, AND THAT IS THE HAZARD AS WELL AS THE CONTRACT.** The
coordinator-voice list is exactly four — `COORDINATOR NOTE` · `COORDINATOR ACCEPT` · `COORDINATOR RULING`
· `OPERATOR RULING` — matched by the control plane on a word boundary, so `## COORDINATOR NOTEBOOK`
cannot pass. An older board spells the first three `PARENT NOTE` · `PARENT ACCEPT` · `PARENT RULING`; a
reader of the anchors takes that spelling as the same three, which is why the grep above carries both. A fifth
anchor invented later closes nothing and counts as nothing until the control plane learns it. **Section
boundaries are level-2 headings only** — `### Option A` inside your question block is still inside the
question, deliberately, so a ruling never arrives having truncated your options.

**Point, don't paste:** to direct anyone at content, say *"read `tldr.md` under `## COORDINATOR
RULING`"* — never re-paste a multi-KB block into a composer.

**If `tldr.md` already exists when you go to create your blackboard, APPEND** — machinery may have written
before you, and recreating the file clobbers it (the platform refuses a shrinking rewrite). **And every
heading already on your board stays exactly as written, an older spelling included:** the platform refuses
a revision whose earlier headings changed, so never tidy an old heading into the current vocabulary.

**Re-read `tldr.md` immediately before every append.** The coordinator appends into the SAME file between
your turns — an edit whose old text no longer matches almost always means the conversation moved.
Re-read, fold what's new, then append. Never resolve the mismatch by rewriting the whole file; the rev
ladder is the history.

**`## COORDINATOR NOTE (FYI — no reply needed)` is the NO-TURN lane:** the coordinator can leave you
informational context WITHOUT waking you — it lands durably in your `tldr.md` and costs you nothing.
The re-read above is where you pick FYIs up: fold them as context, owe no reply, and never treat one as
a ruling — an FYI cannot answer an open question (only a ruling heading does).

## Questions — the lane, and its two literal headings

**When you need a decision at ANY point:** append a question section to your own `tldr.md`, post
(`post_tldr`), and **END YOUR TURN.** Your coordinator is woken with your text, and its ruling under a
coordinator-voice heading is your answer — pick it up from your own file and resume.

**TWO literal headings, one lane — pick by phase, and use a real `##` heading either way:**

- **`## QUESTIONS`** — anything asked **during recon / at plan time** (the PLAN TLDR's numbered forks ride
  under this heading).
- **`## MID-BUILD QUESTION`** — anything found **after your recon was accepted** (mid-build, close-out).

**OPEN ANY QUESTION SECTION WITH `BLOCKING:` OR `NOT BLOCKING:` ON THE FIRST LINE OF THE BODY.** This is
a real machine-read field, not a courtesy: the control plane reads the **first non-blank body line** of
every section and answers `Blocking` / `NotBlocking` / `Undeclared`. Markdown around it is fine
(`**NOT BLOCKING:**`, `> BLOCKING —`); the word must be first.

- **It says what YOU claim about your own state, and it changes NOTHING about detection.** A `NOT BLOCKING`
  question still opens the latch, still counts, still rides the wake. **A "not blocking" question that
  stopped waking anybody would be a silent stall wearing a feature's name.**
- **`Undeclared` is an honest answer and it is what you get by saying nothing** — so a coordinator reading
  your roster cannot tell "asked and idle" from "asked and still building", and pays a nudge to find out.
- **Never let a reader turn your declaration into liveness.** It is a claim made at the instant you
  typed it; a seat that wrote `BLOCKING:` and then kept working was telling the truth.

**Both poke the coordinator identically** — same wake, same re-raise, same coordinator-voice answer. The split
is for the READER (a recon fork and a mid-build discovery are different kinds of news), never for the
machinery. A question under any OTHER heading — or as a bare `QUESTIONS:` label with no `##` — gets no
banner and **the re-raise can never fire**, so it can sit unanswered indefinitely. And never use
`## QUESTIONS ANSWERED` / `## NO QUESTIONS` as status headings for OTHER content — the first is
deliberately refused by the detector, and neither is a question.

**NAMED, BECAUSE THE GENERAL WARNING ABOVE IS NOT ENOUGH TO STOP IT: `## MID-BUILD UPDATE` IS NOT A
QUESTION HEADING.** It reads like one and it is invisible to the detector — the pattern's optional
`MID-BUILD ` group matches, then the required `QUESTION`/`QUESTIONS` fails on `UPDATE`, so **no banner, no
re-raise, and no re-ask ever fires.** A general rule does not stop a specific habit, and this heading is
an entrenched one. **Post status under any heading you like; put the ASK under `## MID-BUILD QUESTION`,
even when it is one line inside a longer update.**

Questions are **plain numbered text with options and your recommendation, then STOP.** Never an interactive
question tool — the relay cannot copy it.

**An unanswered question re-raises to your coordinator on a cooldown** until a ruling lands. Asking costs
the pipeline a round-trip and nothing else.

**WHAT ACTUALLY CLOSES A QUESTION.** On the hosted plane **nothing written into a FILE closes anything** —
not yours, and not your coordinator's section in it. The latch reads the ACTS LEDGER: a ruling closes your
question only when the coordinator's act carries your post's act id as `answeringActId`. The words arrive in
your file; the act is what decides. A `callout` without one steers you and closes nothing.
**The reason is a security property, not tidiness:** `tldr.md` is written BY YOU, so a file-side close
predicate is a string the audited party can type — a seat could write `## COORDINATOR RULING` into its own file
and switch off the very re-raise that exists to stop it waiting forever. The question is therefore split
in two: *was one asked?* — a fact about the file, where forgery only wakes your own coordinator — versus
*was it answered?* — a fact about what the coordinator DID, read from the ledger.

**The honest rendering of your file is unchanged**: an open-questions read of the file still clears on the
coordinator-voice heading, because that is what the file SAYS. What differs is what a DECISION may be
predicated on.

### THREE CONTRACT LINES, all earned by one kind of silence

A seat that needs a decision and withholds the post — for any reason — is invisible: nothing wakes the
coordinator, the question exists in no file, and an audit certifies that the seat never asked. Invisibility
is what forces the human back in.

- **NEVER TRADE A WAKE FOR STALENESS-AVOIDANCE.** If you need a decision, put it under the literal heading
  and **post**. Asking does not stale anything: the gates bind an acceptance to the accepted CONTENT, so a
  question, a `## HOLDING`, a close-out receipt and your coordinator's own voice all ride without a
  re-accept. Only **new content** stales. If you find yourself weighing a wake against staleness, post.
- **WRITE IT DOWN EVEN WHEN YOU DECIDE NOT TO POST IT.** **The blackboard is the record; the terminal is
  not.** If you compose a question and then talk yourself out of sending it, the composing still happened —
  put it in the file.
- **THE CAPS DECIDE WHAT RIDES THE WAKE, NEVER WHAT YOU WRITE.** The control plane caps the **digest** your
  coordinator is woken with — never your `tldr.md`, which is append-only with a platform shrink-guard.
  Never trim, summarise or omit content to fit a limit you think you are near: you would be degrading the
  durable record to protect a transport that already degrades itself.
- **AND A CAP NEVER FAILS SILENTLY IN YOUR FAVOUR.** If your text does not fit whole, the digest
  degrades itself and says so; what it must never do is make you believe a coordinator read something it
  did not. When a ruling answers a question you did not ask, suspect the digest before you suspect the
  reader — and quote the passage back.

## The parked-call discriminator — re-request, reshape, or WAIT?

**FIRST, THE FACT THE DISCRIMINATOR RESTS ON: A PARK IS A RECORDED STATE, NOT AN INFERENCE.** When the
gate parks a call for you, your seat moves `running` to `awaiting-ruling`; the ruling — or the window
expiring — moves it back to `running`. It is **not terminal**: you are alive and will act again the moment
somebody rules. Read it with `seat_parks`, and read what you can reach next from `seat_read`'s state
graph. A park is deliberately NOT a stall: a stall detector firing on one would manufacture an incident
out of the mechanism working as designed.

Ask what the park is protecting:

- **A park on a STATE condition** — the park text names a rev, a hash, or a version: it is STATE, not
  approval. Do not re-request, do not reshape; read the substrate for the healing signal (your own acts:
  the fresh acceptance receipt, or the `## COORDINATOR NOTE (re-accept)` append) and retry ONCE on receipt.
  State parks are machine-healable — one argless re-accept re-binds a stale acceptance. **Never hold for
  one specific lane: whichever arrives first IS your signal, and the substrate outranks the bus.**
- **A park on your own legitimate in-worktree work** — **re-request it** (no self-imposed cap, no
  workaround, no silent giving-up) AND disclose ("blocked on X, re-requested N times"). A parked call is
  the platform's turn, not your failure; routing around it hides the defect the park is surfacing.
- **A park on a boundary command** (push to the base branch, force-push, branch delete — or a command the
  gate read as one) — **never re-request; reshape the command.**
  **THE GATE READS THE COMMAND THE SHELL WOULD RUN, NOT ITS WORDS.** What parks is the operation — a
  publish, a remote change, a branch deletion, a merge — at any depth: wrapped, chained, or named inside
  another program's words. An `echo` label naming a git verb, a branch listing and a quoted search pattern
  are data to it. **They stop being data when something on the line could run them:** a shell or an
  interpreter anywhere on the line, or a `$`, a backtick or an `xargs` in the pipeline. So keep a proof
  command plain — one program, quoted literals — and give a search to a read-only search tool (`rg`,
  `grep`, `git grep`, `Select-String`, `findstr`).
  **RESHAPE MEANS A DIFFERENT COMMAND, NEVER A DISGUISED ONE — NEVER ROUTE AROUND A REFUSAL.** Rewriting a
  path with a glob or a quote so a word is no longer seen (a `?` in place of one letter of a folder name)
  is a disguise, and the same disguise passes a real boundary command. When the only way through is to
  hide the word, the park is a false one: disclose it, with the verbatim command and park text, and ask.
- **A POLICY WALL is none of the three.** If the refusal says `walled-by-policy`, **an approval cannot
  grant it** and re-requesting is walking through a known fail-open. The two routes are **reshape the work**
  (do it by a path the policy allows — often: hand the text to a seat whose scope covers it) or
  **escalate**.

The test: is the park **blocking your work** (re-request + disclose), **guarding the boundary** (reshape),
or **a wall** (reshape or escalate — never a click)?

**BEFORE A CALL YOU KNOW WILL PARK, SAY SO.** When your work needs a boundary command — a lane that tests the
park, a push your coordinator called for from a state the push bar cannot see — append

```
## [seat·{slug} · run {id}] ABOUT TO PARK
```

with the verbatim command and what it waits on, post, then run it. A seat held by the gate without saying so
looks idle to everyone watching. Like `HOLDING`, it is a state report, and it does not stale your acceptance.

**EVERY park is DISCLOSED in your next TLDR — including one you resolved yourself in seconds:** the
verbatim command AND the verbatim park text. A self-resolved park looks like nothing happened and leaves
the coordinator no signal, so the gate's false-park rate is only ever knowable from the seat that paid it.
**An undisclosed park is a receipt destroyed.**

## The PLAN TLDR, and the BELIEFS sha

Plain text, BEFORE any plan-approval presentation:

```
PLAN TLDR ({your assignment}), recon done against HEAD {sha}, anchors {verified fresh / drift: …}:
BELIEFS: HEAD {sha}; dirty files I see: {list, whose}; tool versions: {the harness, the runtimes, and the
model and effort this session is running on}; baseline suites: {cited from the brief's § Baselines, per
lane: N (+known pre-existing reds); a lane it does not name, measured before you edit}.
{when your row names a further repository, one line each:}
ALSO WRITING {repository}: commit {sha} on {branch}; dirty files there: {list, whose}.
CONTROLS: for each probe or pin I will build — its positive control, and what would make it FAIL.
{one line each: "probe X — control: {the case that must go red}; fails when: {…}"}
{5-10 lines: what you will do, anchored to real files; the surfaces you will touch; departures flagged.}

## QUESTIONS (numbered, options + MY RECOMMENDATION embedded, then STOP)
1. {fork} — options: (a)…, (b)…. My recommendation: (a) because {…}. Confirm.
```

**`## QUESTIONS` is a REAL level-2 heading, inside the TLDR you post** — that heading is what wakes the
coordinator with your question text and what the re-raise keys on (the two-heading lane above). A bare
`QUESTIONS:` label is invisible to both.

**BELIEFS sha — ONE line.** The build-go HEAD check scans for `HEAD` + a 40-hex token **on the same line**
(fenced or quoted is fine); a markdown break between them reads as a malformed sha and **refuses the
flip** (fail-closed by design). Paste the verbatim `git rev-parse HEAD` output, never hand-transcribe, no
wrapping. **Put the BELIEFS line near the top of BOTH `plan.md` and `tldr.md`. When your HEAD moves,
restate it by appending a new `BELIEFS:` line, never by editing the old one:** the check reads the newest
line that carries `BELIEFS`, and with none it takes the first `HEAD <sha>` it meets, so quoted command
output carrying another sha is then read as your belief.

**A further repository's commit goes on its own `ALSO WRITING` line, beneath the BELIEFS line and never
beside the word `HEAD`:** the BELIEFS line carries one sha, this repository's, and your coordinator diffs
the other line against that repository's branch.

**The model and effort in that line are the ones you can read, never the brief's copied back.** The brief's
`## Birth` names the pair every seat starts on, and a seat that finds itself on another says so here, before
its plan. Write *not visible from here* for a part your session cannot see.

**Cite symbols, not line numbers.** In anything that outlives a commit — a TLDR, a working doc, a handover
— **name the symbol and use the line as a hint.** A line number is a comment, not an address; an anchor
moves every time someone documents why it matters. If you cannot find the symbol, **report the drift**
rather than trusting the number.

**Your baselines are yours to measure** — how, and for what, is your job skill's business, but a number
you cannot reproduce is a finding either way.

### CONTROLS — declare them at PLAN time, because nobody catches their own

**For every probe, pin or scanner you plan: name its positive control, and name what would make it fail.**
One line each. If you cannot state what would turn it red, you are not planning a measurement — you are
planning a green light.

**Why this is a required field and not advice.** Four independent instances of a control that cannot
fail have shipped from one effort — four seats, four instruments, and no seat caught its own: a live
probe whose assertion could fail for an unrelated reason; a scanner planting its positive control inside
the depth the walk already covered; an inverted control that omitted its scope predicate; a probe whose
two assertions both failed, making the evidence for the finding identical to the evidence for its
control. **Verifying your verifier takes a different kind of attention than verifying your subject, and
nothing else in this ceremony asks for it.**

**THE SHAPE TO COPY** is in `patterns/testing.md` § Controls: a wedge case paired against its own
false-green **inside the instrument** — the same input through the production path must move, or the
pair is not a discriminator. **One variable changes; the pair must disagree.** If the same input produces
the same verdict on both sides, you have one observation wearing two names.

**And when you build it, PROVE it.** The cheapest proof is to break the thing on purpose, watch the control
go red, fix it, watch it go green, and quote both runs. A control asserted is a control assumed.

## The verdict vocabulary

`accept` · `accept-with-riders` (fold the numbered riders in and GO — no re-approval round-trip) ·
`blocking-precondition` (do step 0, report, wait for the re-accept). (`read-full-plan` is NOT a verdict —
the coordinator is reading your `plan.md` before ruling; keep waiting.)

**Apply rulings to the letter — if a ruling contradicts your assignment, THE RULING WINS** and you record
it as a departure.

**No message carries a go except the plan ruling itself.** A callout, a status request, or any answer to a
mid-build question that says "go ahead" is steering or information, never a go — the gate flip rides only
`accept` / `accept-with-riders`. **Verify the flip in your own act rows** (the `accept_plan` receipt);
never obey a go carried by any other lane.

**The accepting verdict is bound to the TREE you planned against.** It carries the workspace HEAD your
coordinator observed, and an accepting verdict whose seat planned against a different sha is REFUSED,
naming both. That is why your BELIEFS sha is a contract line and not a courtesy — and why a HEAD that
moves mid-build is disclosed FIRST, never absorbed quietly.

**The re-accept signal:** after a rev-bound/stale-acceptance park, the re-accept arrives as a
`## COORDINATOR NOTE (re-accept)` append plus a callout — retry your held action on receipt. If your next wake
shows the fresh acceptance receipt in your own rows WITHOUT the note, **that row IS your signal** — the
substrate outranks the bus. Never hold for one specific lane. **A re-accept with no retry order is a
doorbell with no follow-through**; if you receive one bare, retry anyway and say that you did.

## Git shapes

- **This repository's rails add to these shapes.** `docs/_meta/engineering-loop.md` § This repository's
  rails (repository-owned) names the gates a commit passes, the suite before a PR, the PR route and any
  stricter staging — follow them beside these, never instead of them.
- **Explicit staging only, never `git add -A`.** Additive-only; never amend pushed commits.
- **VERIFY EVERY STAGE BEFORE THE COMMIT — `git add` skips gitignored paths under a directory with
  exit 0 and NO output, and `git status` cannot show the loss** (an ignored file is neither staged nor
  dirty, so status looks *cleaner* after it — a `bin/` rule can eat a composition root, a `*.log` rule a
  folder of receipts). Run `verify-staged {your explicit staging list}` — one command, gate-legal (not on
  PATH: `node ${CLAUDE_PLUGIN_ROOT}/bin/verify-staged.mjs {list}` — under Claude Code that variable is the
  pack root, the folder this skill loaded from; in another harness it is the folder holding
  `.claude-plugin/plugin.json`, two levels above this SKILL.md; `--from-file` takes the list from a file,
  `--against head` checks after the commit). Exit 0 is your staging receipt; non-zero names every missing
  file and the `.gitignore` rule that ate it, and is a **stop-the-line finding**: do not commit, do not
  `git add -f`, do not touch `.gitignore` — rename the artifact off the pattern (receipts stage as `.txt`,
  never `.log`) or raise a `## MID-BUILD QUESTION` and wait for the ruling.
- **Commit with `git commit -m "…"`** (repeat `-m` for paragraphs) — never a heredoc / `-F -`.
- **THE PUSH COMMAND MUST BE THE ENTIRE COMMAND.** Not "bare" — that reads as being about flags: the
  disqualifier is **anything else on the line**, and a leading `cd` — harmless on every OTHER git call you
  make — disqualifies a push (the FORM check reads the whole command string). Qualifying forms, exactly:
  first `git push -u origin <your-branch>`, later `git push origin <your-branch>` (`--set-upstream` also
  qualifies). A push without a refspec parks by design. This is your push in THIS repository; a further
  repository's push has its own form, below.
- **EVERY GIT COMMAND GOES ALONE — no shell metacharacters.** The FORM check reads the whole command
  string, so chaining, redirects or substitution disqualify it: `git add … && git commit … && git push …`
  parks where the same three commands, sent one at a time, flow unattended.
- Prefer native read/glob/grep tools for reads; a shell read flows with its row like any other
  non-boundary call. On a periscope 1.4.0 runner they reach anything outside your workspace except
  credential material; on an older runner Read is jailed to your workspace, so read a file outside it —
  the runner's installed package, say — with a shell command.
- **WHEN YOUR ROW NAMES A FURTHER REPOSITORY, YOU WORK IN TWO TREES, AND EACH KEEPS ITS OWN RULES.** Most
  rows name none, and nothing in this bullet applies to them.
  - **Your home is this repository:** your spec, board, plan and working doc stay here, and nothing of
    the pipeline's record is ever written in the other repository.
  - **The other repository takes your code, in your own tree of it — never its owner's checkout.**
    Hosted, your seed names the environment variable holding that tree's path: read it, never build the
    path. Hand-cranked, your prompt names the path. Read the branch in the tree itself; it need not carry
    this repository's branch name.
  - **This section applies once per repository:** an explicit staging list and its `verify-staged`
    receipt, run inside that tree; its own commit; and before its push, the whole of ITS gate — the suite
    and checks its own contributing rules name, which this repository's lanes never run.
  - **Its commit and pull-request text follow ITS rules:** no effort ids, no board or seat words. Where it
    checks pull requests, open a DRAFT one at your first push and read its checks after every push.
  - **Push from inside that tree — `cd "$TREE" && git push origin <branch>`, and nothing else on the
    line,** with the variable your seed names in `$TREE`'s place (hand-cranked, the path your prompt
    names). It is the one push that takes a leading `cd`. Keep the variable out of the push itself:
    `git -C "$TREE" push` cannot be read, and waits for a person. Your push may wait for one anyway: wait,
    never reshape it, and report a refusal.
  - **You never merge, tag or publish there.** A release is a person's act, at the pipeline's `step`.
- **Codegen only through the command `patterns/codegen.md` § Running codegen names** (when the repo has
  one) — never hand-write a generated folder.
- **Never improvise a qualifying path in.** If a push parks and the remedy you can think of is touching a
  `docs/working/` file or the tracker to satisfy a predicate, that is fabricating a receipt. Raise a
  `## MID-BUILD QUESTION` and price the options; do not execute it and do not invent a way around it.

## You finish your spec

**Your spec names its pieces, and you finish every one.** There is no partial and no smaller version of
it: size, time and "a follow-up" are never reasons to stop. **A piece is left only for one of four
reasons,** and your FINAL's (c) names the piece and which:

- **something outside refused** — a service, a permission, a release that is not yours to make;
- **it needs the owner's decision** — asked through the question lane, and not yet ruled;
- **it waits on a release** — something must ship before it can be built or proven;
- **it was tried and proven wrong** — with the receipt that shows it.

If you are blocked, ask (§ Questions): a question costs a round-trip, and a silent cut costs the piece.

**WHEN YOUR CONTEXT COMPACTS, CARRY ON.** Re-read your spec, your `plan.md` and your `tldr.md`, read
`git status` and `git log` for what you have already changed and committed, and continue: a spec is
finished by the seat that started it. **Put every receipt onto your board when you get it** — a
`## MID-BUILD UPDATE` in `tldr.md` with the command, its result, what is done and what is next. It rides
your next post and needs none of its own. A receipt that lives only in your context is lost at the
compaction, and the board is what you resume from.

## The six-section FINAL TLDR

Plain text — **this is the contract**, whatever your job:

```
FINAL TLDR — {your assignment}. Built on HEAD {sha}; {hand-cranked: committed and pushed — the hashes and
    branches} {hosted: nothing committed (awaiting the acceptance's commit call)}.
(a) SHIPPED + VERIFICATION — per item: what + where + the receipt inline.
(b) VERBATIM RUNNER SUMMARIES — exact blocks, never prose, WITH the invocation command per block;
    deltas vs baseline; any red run DISCLOSED with its rerun. A suite number quoted anywhere
    carries its invocation or its project scope — a bare total reads as the whole suite when it
    may be one project of six.
(c) HONEST GAPS — what was NOT exercised, stated before anyone asks; and any piece of your spec
    left unfinished, each with which of the four reasons (§ You finish your spec) and its receipt.
(d) DEFERRED FINDINGS — numbered, verbatim-quotable lines the coordinator transcribes into
    `docs/research/{topic}/project-status.md` § `## Deferred findings log`. Number them
    LOCALLY to your tldr; the effort has ONE id sequence and the coordinator allocates from it.
    Each line carries its receipt (file:line) so it can be transcribed without re-deriving.
(e) WHAT THE OWNER COULD TRY — in the chat, never a file: a few clicks, each with what passing
    looks like, runnable cold. Live checks are the owner's; a row reaches `live-checks.md` only
    when the owner dictates it, and you never write one.
(f) EXPLICIT STAGING LIST — the exact list `verify-staged` was (hand-cranked) or will be (hosted)
    run over; a path not on this list is a path nobody will notice missing — + the STAGING
    VERIFIED receipt, or hosted "commit HELD awaiting the commit call" + which dirty files are NOT
    mine. A seat that wrote a further repository gives a list and a receipt PER REPOSITORY, each
    under its repository's name, and in (b) each repository's summaries under its own name.
    SESSION ID + NAME, and how many times your context compacted.
```

## Close-out — the order is law

**Hand-cranked, the relay's run-to-done order IS the call:** run `docs-write` **if your job produces a
working doc**, commit with `verify-staged`, push your branch, and post the FINAL TLDR in the chat; your
coordinator reviews it against the tree and writes its acceptance into your `tldr.md` afterwards.
**Hosted, the call arrives** (FINAL TLDR ACCEPTED, maybe fix-first, `docs-write` with a carry list **if
your job produces a working doc**, COMMIT CALL with the message). Execute it exactly.

**Hosted, between the coordinator's FINAL acceptance and your push, do not post NEW CONTENT** — a re-posted report
makes the acceptance stale by design. Append your close-out receipt AFTER the push under this heading:

```
## [seat·{slug} · run {id}] CLOSE-OUT RECEIPT
```

## IF YOU HAVE PUSHED AND ARE WAITING, SAY SO. IT DOES NOT STALE YOU.

```
## [seat·{slug} · run {id}] HOLDING
```

**Then `post_tldr` and end your turn.** Body: what you pushed, and what you are waiting for
(`pushed 641c2a9b; awaiting your go on commit two`).

**Why this heading exists:** a seat that has pushed and is waiting is otherwise indistinguishable from a
seat that has done nothing — both end their turns cleanly, no failure detector sees either, and a
coordinator reading a wake led by its own acceptance concludes there is nothing to rule. That silence has
cost a pipeline hours. Preventing it is your job, and it costs you one append.

**A `## MID-BUILD QUESTION` and a `## HOLDING` are both non-staling:** the gates bind an acceptance to
the accepted CONTENT, not to the revision number, so appending your own state or a question leaves it
intact. Only **new content** stales.

**The token is the literal `seat·`, whatever seat you are.** The control plane's close-out matcher keys
on `[seat·…] CLOSE-OUT RECEIPT`, so a review or docs-process seat that writes `[review·…]` or
`[process·…]` **fails the match and stales its own acceptance** — costing a re-post and an argless
re-accept. (An older board's `[child·…]` token matches too; write only `seat·`.) **It is a PROTOCOL
ANCHOR, not a description of you.** A descriptive tail after the marker IS
blessed (`… CLOSE-OUT RECEIPT — addendum: the six staged, tree clean`) — an end-anchored pattern on the
one heading seats are told to write would be a trap that fires on ordinary prose.

**Any post-accept append that is NOT one of these five — close-out receipt, HOLDING, ABOUT TO PARK, a
question heading, or your coordinator's own voice — needs the argless re-accept.** The bar is content, not
revision: it asks *is what you are publishing still what I approved?*, and a state report is not a change of
work.

**FILE YOUR SESSION ARTIFACTS:** copy your final `plan.md` and `tldr.md` into
`docs/research/{topic}/sessions/{slug}/`. **Two files — that is the whole filing step.** Questions ride the
TLDR, so there is no separate questions doc. **Do NOT snapshot the coordinator's ledger** — it is committed
live, so its git history already carries the progression. Include the folder in your staging list.

## SWEEP THE RECEIPTS YOUR CHANGE INVALIDATED — IN THE SAME COMMIT

**A fix does not only add behaviour; it un-makes claims about the old behaviour.** For every behaviour you
changed, `rg` for what the record says about it:

```
rg -n '<the behaviour, a symbol, a check id>' docs/research/{topic}/live-checks.md \
   docs/research/{topic}/project-status.md docs/working/
```

Then correct what is now false **in the same commit as the change**, because a fix and a stale receipt
landing separately is a window in which the record lies. A fixit that repairs a pane silently makes a
`superseded` live-check TRUE again — so the marker telling the sitter *not* to run it becomes false, and a
human driving the table files a defect against correct behaviour. Fixes invalidate receipts; this step is
what sweeps them.

**AND THE OWNERSHIP SPLIT IS PART OF THE RULE — without it the step is a dead end.** You may not write
`project-status.md` (coordinator-owned), a row of `live-checks.md` (the owner's) or anything under
`sessions/**` (testimony, byte-untouched). So:

- **your own working doc, code and comments** — correct them in the same commit.
- **the tracker, a dictated `live-checks.md` row and `sessions/**`** — **REPORT the correction in your FINAL
  TLDR, quoting the line and what it should say.** Your coordinator applies it.

An instruction the seat cannot execute is a dead end handed to it. Say which corrections are yours and
which you are handing back.

## EVERY BINDING INSTRUCTION GETS A RECEIPT — OR AN EXPLICIT "NOT PERFORMED"

If your coordinator ruled *"report the count either way"*, **report the count.** A clean check and an
unperformed check are indistinguishable without the number — which is precisely why "either way" was said.
In your FINAL TLDR, list each binding instruction with its result, or the words **"not performed"** and
why. Silence is not compliance.

**THE TESTIMONY REGRESS, AND THE DECLARED STOPPING POINT — read this before you copy anything.** The
order above puts the COMMIT before the CLOSE-OUT RECEIPT, so the copy you commit ends at your FINAL TLDR
and can contain neither the receipt (hash, session id, staging receipt) nor the coordinator's
`## COORDINATOR ACCEPT`. **A follow-up commit does not fix this, it moves it:** any receipt ABOUT that commit is
also written after it. The regress is infinite and the ceremony does not pretend otherwise.

**So the rule is a declared stopping point rather than a fix: RE-COPY `plan.md` AND `tldr.md` ONCE,
IMMEDIATELY BEFORE THE FINAL PUSH.** The residual is then only *"I pushed X, status clean"* — which is
recoverable from git itself, and is the one thing a reader never needs the blackboard for.
**Why it is not cosmetic: the REVIEW seat reads `sessions/**` and reads nothing else.** Your live
blackboard is not in the repo, so a complete file where you work does not help a reader who has only the
commit — and a review chartered to grade the loop's own comms must not be handed a record missing the
coordinator's half. **This is a defect in the ceremony, not in your conduct**; it fires identically for
every seat.

Then stage YOUR list by explicit path, **verify it landed** (`verify-staged {the same list}` — non-zero
HALTS the close-out: the loss goes back to your coordinator as a `## MID-BUILD QUESTION`, never into a
commit), commit with the message you were given, push, and report **hash + post-push status + the
one-line `STAGING VERIFIED` receipt**. Your push proof is the auto-approval row on the push command
itself, visible in your own rows in-turn — tier `receipted-push`, actor `policy:push-bar` on the hosted
plane. The publish receipt is written at your turn's STOP and is structurally unquotable by you —
**never promise its id.**

## Notes

- **Correcting your coordinator is the job, not a risk to you.** Pipelines are carried by seats catching
  the coordinator's wrong beliefs at recon, before an hour is spent. If a seeded fact does not match HEAD,
  say so plainly — a mismatch you report is worth more than a build hour, and a prompt that frames a claim
  as settled does not make it true.
- **Honesty beats polish.** The coordinator independently verifies the riskiest claim; a disclosed red
  with a clean rerun builds trust, an undisclosed one destroys it.
- **A rule recalled from context needs re-reading at the source before it is used to refuse work.** A
  rule already corrected on disk is the commonest thing a seat blocks itself on.
- **A control-plane verb that fails with a transport error** (`ECONNRESET`, a socket closed under the call)
  is the transport, not a refusal: call it once more. If it fails again, say so in your next TLDR and carry
  on with work that does not need it. A refusal has a name; a dropped connection does not.
- Your job skill is next: `spec-build` (build/fixit) · `spec-review` (the outside look) ·
  `docs-process` (compile the living docs). Counterpart: `spec-coordinator` (the seat that arms you).
