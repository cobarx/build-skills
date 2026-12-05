# 0049. `simplicity`: refine, don't append

- **Status:** Accepted
- **Decided:** 2026-12-05, by the owner after reviewing a private project's pull request ("the agent
  that wrote the doc kept adding, rather than refining. we want simplicity") · **Recorded:**
  2026-12-05 · Claude Opus 5.5
- **Affects:** `simplicity`

## Context

In a private project, a pull request added an analysis for the owner. Its first commit was 284
lines. Over the next five commits, in 27 minutes, the authoring agent folded in each of the owner's
answers as they came: +115 −45, +284 −257, +0 −2, +67 −16, +90 −68. The document ended at 452
lines, most of it choices already made, with an 11-item list of settled answers ahead of its one
open question. The owner judged that the PR should not exist in that form.

`simplicity` rule 8 says the cheapest change is the one not written, and to delete before adding.
It speaks to writing a unit, not to revising one, and the agent read each answer as something to
add.

## Options

- **Leave it to review.** The gate (0046) now fails a unit whose history only adds. Rejected as the
  only check: it catches the problem after the work, and `simplicity` exists so the author keeps
  changes cheap to understand in the first place.
- **A rule in `decision-analysis`** that the decider's answers move to records. Rejected as too
  narrow: code, specs and PR descriptions grow by accretion in the same way, and an analysis is
  only one case.
- **A rule in `simplicity`** (chosen). Any unit changed by new information is rewritten as if the
  information had been there from the start.

## Decision

`simplicity` gains rule 9: refine, don't append. Rewrite a unit changed by new information as if it
had been known from the start, cut what it made obsolete, and move a settled choice to its decision
record. A revision that only adds fails.
