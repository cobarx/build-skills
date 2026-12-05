# 0051. `writing-structure`: leave out what you learned while making it

- **Status:** Accepted
- **Decided:** 2026-12-05, by the owner in build-skills ("yes", to adding it) · **Recorded:**
  2026-12-05 · Claude Opus 5.5
- **Affects:** `writing-structure`

## Context

On one day an end-of-task report, a decision record and a README section each carried the test
findings and caveats from making them, and each was cut to what its reader needed. `decision-log`
rule 6 (0050) covers records; nothing covered other documents.

## Options

- **Rely on rule 2 as it was.** Rejected: it was loaded every time and didn't stop it.
- **A new rule.** Rejected: choosing content from the reader's end is rule 2's subject.
- **A sentence in rule 2** (chosen), with rule 9 narrowed to the findings rule 2 leaves in.

## Decision

`writing-structure` rule 2: leave out what you learned while making a document unless its reader
needs it, and put it where its own reader looks, such as the PR description.
