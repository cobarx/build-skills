# 0048. `review`: a report opens with its verdict and at most three conclusions

- **Status:** Accepted
- **Decided:** 2026-12-05, by the owner after reviewing a private project's pull request ("this is
  way too much info to digest and doesn't organize into key assessments and conclusions")
  · **Recorded:** 2026-12-05 · Claude Opus 5.5
- **Affects:** `review`

## Context

On 2026-12-05 an agent reviewed a private project's pull request under the rule then numbered 5,
which said "Return a verdict per point, with the evidence." It did that: a one-line verdict, four
lens-by-lens verdicts and six inline comments, and a chat summary that listed every finding again.
The owner couldn't tell from it which few things decided the verdict.

## Options

- **Rely on `writing-structure` rule 3** ("lead with the point"). Rejected: it was loaded for that
  review, and the review still followed its verdict with every point at equal weight. A
  per-point verdict satisfies both rules without ever saying which points decide it.
- **Cap the number of findings.** Rejected: a real gap left out is worse than a long report. The
  cap belongs on what the reader takes in first, not on what is reported.
- **Open with the verdict and at most three deciding conclusions, with the detail after them or
  inline** (chosen). Three is enough to carry a verdict and few enough to hold in mind. A review
  that needs more is a sign the change is more than one unit, which the gate (0046) judges.

## Decision

`review` rule 7 says to open with the verdict and at most three conclusions that decide it, each
saying what the author must do, and to give each point's verdict and evidence after them or inline,
never in their place.
