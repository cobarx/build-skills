# 0046. `review`: decide first whether the unit should exist

- **Status:** Accepted
- **Decided:** 2026-12-05, by the owner after reviewing a private project's pull request ("the
  review skill should push back hard on anti-patterns like this and not be afraid to make the agent
  rework the entire unit if it does not add value or doesn't mean the goal effectively"; and "the
  reviewer should also check things like whether this problem is already solved by something
  already existing in the codebase or would be better served by an off the shelf solution such as
  an open source library") · **Recorded:** 2026-12-05 · Claude Opus 5.5
- **Affects:** `review`

## Context

In a private project, a pull request added a 452-line analysis for the owner to choose how the
project is hosted. It began at 284 lines and grew over six commits in 27 minutes, each folding in
another of the owner's answers. By the end, nearly all of it was choices already made, and its one
open question had been answered. The owner judged that the PR should not exist: it added context and
complexity without value.

An agent's review found four real gaps in the design and posted them. That review, and six example
runs of `review` (two each on `main` and on two draft changes to its rules), all returned "changes
requested" with fixes to the document. None said it should be replaced. The rules had no verdict
for the whole unit: rule 4's "user's purpose" lens was one lens among equals, and rule 5 reported a
verdict per point.

## Options

- **Strengthen the "user's purpose" lens.** Rejected: a lens runs alongside the others, so its
  failure arrives with findings on the parts, and those findings tell the author the unit is worth
  fixing.
- **Leave it to `simplicity`.** Its rules 6 and 8 already say to reuse before building and to
  prefer the platform, and the author had them. Rejected as the only check: `review` rule 1 exists
  because the author can't be the critic.
- **A gate before the lenses, with its own verdict** (chosen). The review first tries to disprove
  that the change is the smallest thing that meets its goal, including whether the codebase, the
  platform or a maintained library already solves it. A failure is **rework**, and the review stops
  there.

## Decision

`review` gains rule 2: decide first whether the unit should exist. The reviewer writes down the
smallest change that would meet the goal as it stands now and marks what the change holds beyond
it: what the codebase already has, what the platform or a maintained library would do, choices
already settled, and material revisions added without cutting. When that is most of the change, the
verdict is **rework**, naming the smaller change, with no findings on the parts. Time spent and
accurate content don't count in its favour. Rule 6 (formerly 5) adds rework to the verdicts it
reports. The other rules move down one.

A first wording asked the reviewer to "disprove that the change is the smallest thing that meets
its goal". In two runs on that pull request's diff, both reviewers accepted the document's goal
(help the owner choose) and said it should exist, though most of what it held was already settled. Writing
down the smaller change "as it stands now" makes the reviewer test the goal's current state, not
the goal the author started with.

## Consequences

- An author can get a whole unit back with no list of fixes. That is the intent, and the review has
  to name what to build instead.
- The reviewer needs to search the codebase and look for an existing library before judging, which
  adds work to every review.
- "History only adds" is read from the commits, so a reviewer looks at them, not only at the final
  diff.
- Rules: 34 counted lines against the limit of 50 (0031).
- The library version moves from 0.30.0 to 0.31.0: a rule is added (`skill-versioning`).
