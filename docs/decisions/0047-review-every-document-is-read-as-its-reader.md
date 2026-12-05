# 0047. `review`: every document in a change is read as its reader

- **Status:** Accepted
- **Decided:** 2026-12-05, by the owner after reviewing a private project's pull request ("i want
  you the review skill to not only analyze technical decisions but also whether documents are
  readable and follow the writing skills guidelines") · **Recorded:** 2026-12-05 · Claude Opus 5.5
- **Affects:** `review`

## Context

On 2026-12-05 an agent reviewed a private project's pull request, a 452-line analysis written for
the owner. The review checked the analysis's technical claims and said nothing about how it read: its
point came after background, its summary ran about 70 lines, and it said most things three times.
In two example runs of `review` as it stood on `main`, neither review mentioned readability, length
or repetition.

`review` named docs as a lens to add "as the work warrants", so nothing made the reviewer take it.
`writing-structure` and `writing-style` load for the author while writing, not for a reviewer
judging what was written.

## Options

- **Leave docs as an optional lens.** Rejected: that is the wording that review ran under.
- **Add a rereading rule to `writing-structure`.** Rejected: it would bind the author, who had the
  writing skills loaded and wrote the document anyway. The check that failed was the reviewer's.
- **Fold it into the gate (0046).** Rejected: the gate asks whether a unit should exist. A unit
  that should can still read badly, and that is a finding on a part, not a rework.
- **A rule in `review`** (chosen). Any document in a change is held to the writing skills, with a
  named disproof, as the lens rule asks.

## Decision

`review` gains rule 6: read every document in the change as the person it is for, hold it to
`writing-structure` and `writing-style`, and try to disprove that a reader who stops after its
opening has its point. Rule 5 drops "docs" from its optional lenses. The old rules 6 and 7 become 7
and 8.

## Consequences

- Every PR with a document in it gets a readability verdict, including the PR description.
- Length, repetition and settled material are the gate's to judge when they put the whole unit in
  question (0046); this rule covers how the document reads.
- Rules: 38 counted lines against the limit of 50 (0031).
- The library version moves from 0.31.0 to 0.32.0: a rule is added (`skill-versioning`).
