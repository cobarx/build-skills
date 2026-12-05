# 0053. `review`: a unit with open questions is not ready for review

- **Status:** Accepted
- **Decided:** 2026-12-05, by the owner while an agent reviewed a private project's pull requests
  ("i don't think answering questions is part of review. that's on the author"; "the author
  should supply a completed unit of work. if there are open questions, the pr is not ready for
  review") · **Recorded:** 2026-12-05 · Claude Opus 5.5
- **Affects:** `review`

## Context

The rule then numbered 4 said "Run it, don't just read it", and reported anything the reviewer
couldn't confirm as `blocked`. Reviewing a stack of pull requests whose descriptions said "Not yet
seen", "hasn't run" and "not checked", the agent took those open questions as its own: it fetched
a deployment's build log to settle whether a build step ran, which the pull request had left open.
The verdicts had no word for a unit that wasn't finished.

## Options

- **Keep the rule.** Rejected: the reviewer does the author's remaining work, and in doing it takes
  on the author's stake, which rule 1 forbids.
- **Report each open question as a finding, and review the rest in full.** Rejected: a full review
  of an unfinished unit is spent on work that will change once the questions close.
- **Gate first: a unit with open questions the author could close now is not ready** (chosen). The
  reviewer lists the open items and stops, as the rework gate (0046) does. Defects already seen
  are listed so they aren't lost. An item that waits on a later unit, and says so, doesn't block,
  since no one can close it yet. The gate is on what the change itself says is open, not on gaps
  the reviewer finds: in a trial run, a wording that also covered "a claim it hasn't shown" let
  the reviewer turn its own findings into "not ready" on a change that left nothing open.

## Decision

`review` gains rule 2, a readiness gate that comes before the gate on whether the unit should exist.
Rule 5 (was 4) has the reviewer follow the change's own steps for testing it, and report a claim
the change doesn't show as a finding for the author, not research it. Rule 8 (was 7) adds **not
ready** to the verdicts.
