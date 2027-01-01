---
name: docs-audit-patterns
description: Audit the docs every seat is told to read before it builds — the reading floor and the role rows — for size and form, and propose a version every seat can read whole, with each rule short and concrete, lookups moved to a companion doc, and a ledger of where every old rule went. Use when a required doc has outgrown one read, when seats are taking the reading list by its headings, or run docs-audit-patterns {doc-path...}.
---

# docs-audit-patterns

The docs a seat reads at its start keep every session in the same lane, and they work only while a seat
can read them whole. **A doc that has outgrown one read is taken by its headings:** each seat opens the
sections it already thinks it needs, so no two seats read the same rules, and the rule a seat did not
know to look for is the one it breaks.

This skill audits those docs for **size and form**, and proposes a version every seat can read whole. It
does not check a doc against code — that is `docs-audit-feature` — and it changes no rule.

**Find the format first.** This repository writes its formats (the doc header and status words, where an effort is filed, its rails) in the sections `rg -n '^#+ .*\(repository-owned\)' docs/_meta/` lists; read the one a step names before that step writes. This skill names the section, never the format.

## What you audit

**The reading list:** the floor `spec-seat` Step 0 names, the standard docs `spec-build` names by role,
and the rows in `docs/_meta/doc-index.md` § Role reading lists. Given paths, audit those. Given none,
audit the whole list, largest first.

## The fences

- **You change no rule.** These are prescriptive docs, so a rule is the owner's decision. Two docs that
  disagree, a rule the code does not follow, a rule you think is wrong: each is a question for the owner,
  never an edit.
- **You delete nothing without the owner's yes.** You propose, and the report says where every line goes.
- **No rule is lost.** Every rule in the old doc is in the new one or at a named place, and the ledger
  shows which.
- **You run no tests, and you move no verified date.** You re-formed the doc; you did not check it against
  code.

## Steps

1. **Find the budget.** The reading list in `docs/_meta/doc-index.md` states a budget for a doc where the
   repository has set one. Where it states none, the bound for one doc is what a single read returns in
   the seat's harness: ask the owner for that number once, and suggest recording it on the list. Running
   with nobody to ask, state the bound you assumed and its unit: characters are not bytes, and a harness
   usually bounds a read in tokens.

2. **Weigh each doc by section,** with a command and not by eye: the size of each `##` section, largest
   first, and the doc's total against its budget. Go down a level inside any section that is past the
   budget by itself. Say what you counted: characters, or tokens at a stated ratio.

3. **Sort every section, and every passage inside a mixed one.** Work in line ranges and sum them with a
   command, so the size of each kind is a measurement; say the grain you worked at.

   | Kind | What it is | Where it goes |
   |---|---|---|
   | **a rule** | what a seat must do, or must not do, here — a behaviour of an outside tool it must act on included | it stays, rewritten short |
   | **a lookup** | a catalogue, a recipe, a numbered list that grows, a table of cases, an exact command set, a tool's manual | the doc's companion, linked from the rule it serves |
   | **a fact about one place in the code** | how one feature or one file works, a current measurement | the descriptive doc that owns that code; where none does, propose one and name it to the owner |
   | **history** | an incident, who decided, what it replaced | out — the filed effort already holds it |
   | **a repeat** | a rule said elsewhere: in another doc that is its authority, or earlier in this one | one line that points at the authority. Open the other docs of the reading list to find these |
   | **the format's own parts** | the header, a table of key files, a list of open issues, a lineage footer | they stay as `docs/_meta/docs-workflow.md` § Templates (repository-owned) prescribes. Weigh them apart, take out an open issue that is marked fixed, and put to the owner any part that has outgrown the doc |

   **Three tests for a passage that fits two kinds.** *Would a seat break it by not knowing it before it
   acts?* Then it is a rule, even when a test enforces it: name that test in the rule. *Does a seat only
   need it when one case arises?* Then it is a lookup. *Does an entry of a catalogue carry an
   instruction?* Then it is two things: lift the instruction out as a rule, stated once, and leave the
   case as its lookup. A worked example belongs to the rule it shows. A rule about keeping the doc itself
   is for whoever patches it, and goes last.

4. **Rewrite each rule so a model can act on it without the rest of the page:**
   - **the situation first** — when this applies, in the words a seat would use for what it is doing;
   - **do this, not that** — the instruction, with the tempting wrong answer beside it;
   - **one line of why;**
   - **the test that holds it,** by name, where one does;
   - **an example as a shape,** never a path into a page that may move.

   **One rule per heading, and the heading names the situation.** A seat finds a rule by listing
   headings: "When you add an endpoint" is found, and a clever title is not.

5. **Build the companion.** Where a doc has lookups, they move to one companion doc beside it, named for
   it, its sections in the order of the rules that link to them. It is read by heading, when a task
   touches it, and it is never on the reading list. Register it where the menu's shape line says
   (`docs/_meta/docs-workflow.md` § The repository-owned sections).

6. **Write the ledger.** One row per rule in the old doc: its old heading · where it is now (the new
   heading, the companion's section, another doc, or out as history) · reworded, or as it was. A rule
   with no row is a rule lost.

7. **Report, then apply on the owner's word.** File the report where `docs/_meta/docs-workflow.md` § The
   archive convention (repository-owned) puts audit reports, and put the proposed docs on a branch. Before
   the owner says yes, name what reads the doc's text: a test that pins one of its tables or headings, a
   tool that parses it, a link into a section that moves. On their yes: one doc per commit, every such
   reader and link moved with it, and the budget written onto the reading list.

8. **The budget holds afterwards.** `docs-process` respects it: a patch that would take a required doc
   past its budget puts the lookup in the companion. `docs-status` flags a doc that is over. Run this
   again on a doc it flags.

## The report

Per doc: its size against its budget, by section · the sort, with the size of each kind · the proposed
outline · the ledger · the questions for the owner (docs that disagree, a rule you could not make short
without changing it) · what reads the doc's text.

## Related

- `docs-audit-feature` (checks a doc against code; this one checks its size and form) · `docs-process`
  and `docs-status` (keep the budget afterwards) · `spec-seat` and `spec-build` (name the reading list).
