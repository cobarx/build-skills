# Decisions

What has been settled, one record per decision: terse, dated, append-only. The narrative behind a
decision lives in [docs/essays/](../essays/); what is still open lives in
[docs/context/](../context/).

Records follow [MADR](https://adr.github.io/madr/): `NNNN-title-with-dashes.md`, numbered in order
and never reused. The title starts with the name of each skill the decision governs, so the glob at
the foot of a skill (`docs/decisions/*-<skill>-*.md`) finds it; a library-wide decision names no
skill. A reversed decision gets a new record, and the old one is marked superseded. See 0001.

A record keeps only what a later reader needs to audit or revisit the decision (`decision-log`
rule 6). A whole record can be this short:

```markdown
# NNNN. `naming`: test files sit beside the code they test

- **Status:** Accepted
- **Decided:** 2026-12-05, by the owner · **Recorded:** 2026-12-05 · Claude Opus 5.5
- **Affects:** `naming`

## Context

Tests lived in a separate `tests/` tree, and a renamed module left its tests behind twice.

## Options

- **A mirrored `tests/` tree.** Rejected: nothing moves a test when its module moves.
- **`<module>.test.ts` beside the module** (chosen). A rename moves both, and a missing test shows
  in the directory listing.

## Decision

Each module's tests sit beside it as `<module>.test.ts`.
```

| # | Decision | Status |
|---|---|---|
| [0001](0001-decision-log-durable-context-record-decisions-as-madr.md) | Record decisions as numbered MADR files | Accepted |
| [0002](0002-outline-is-the-skill.md) | The outline is the skill | Accepted |
| [0003](0003-linting-owns-mechanism-not-policy.md) | `linting` owns the mechanism, not the policy | Accepted |
| [0004](0004-definition-of-done-simplicity-kept-apart.md) | `definition-of-done` stays apart from `simplicity` | Accepted |
| [0005](0005-simplicity-essential-and-accidental-complexity.md) | Brooks's essential and accidental complexity, not a coinage | Accepted |
| [0006](0006-glossary-industry-terms-over-coinage.md) | Industry terms over our own | Accepted |
| [0007](0007-review-adversarial-stance-is-not-a-skill.md) | The adversarial stance is not a skill | Accepted |
| [0008](0008-durable-context-essays-three-documentation-classes.md) | Three documentation classes, not two | Accepted |
| [0009](0009-seventy-line-limit.md) | No skill runs past seventy lines | Accepted, amended by 0013 and 0031 |
| [0010](0010-platform-correctness-look-for-a-standard-before-inventing-one.md) | Look for a standard before inventing one | Superseded by 0012 |
| [0011](0011-durable-context-file-problems-by-default.md) | A problem you notice is filed by default | Accepted |
| [0012](0012-adopting-standards-a-peer-skill.md) | Adopting standards is a peer skill, not a platform rule | Accepted |
| [0013](0013-cite-sources-in-footnotes.md) | Cite sources in footnotes, outside the line limit | Accepted, amended by 0031 |
| [0014](0014-license-cc-by-4-0.md) | License the text under CC BY 4.0; code takes a software licence | Accepted |
| [0015](0015-skill-evals-cases-sit-under-their-skill.md) | `skill-evals`: cases sit under the skill they test | Accepted |
| [0016](0016-skill-evals-each-case-explains-itself.md) | `skill-evals`: each case explains itself in a README | Accepted |
| [0017](0017-skill-evals-llm-graded-cases-ship-known-bad-and-known-good-controls.md) | `skill-evals`: an LLM-graded case ships a known-bad and a known-good control | Accepted |
| [0018](0018-skill-evals-judges-are-pinned-and-qualified.md) | `skill-evals`: a judge is a pinned model, approved by a repeatable qualification | Accepted |
| [0019](0019-evals-take-apache-2-0.md) | The evals directory takes Apache-2.0 | Accepted |
| [0020](0020-spec-triggers-on-events-and-builds-the-goal-with-its-owner.md) | `spec` triggers on observable events, and builds the goal with its owner | Accepted |
| [0021](0021-decision-analysis-decision-log-analysis-is-a-peer-of-the-record.md) | Decision analysis is a peer skill of the decision log | Accepted |
| [0022](0022-simplicity-thresholds-move-to-a-reference.md) | `simplicity`'s thresholds move to a reference | Accepted |
| [0024](0024-skill-evals-a-judge-is-pinned-by-its-model-alone.md) | `skill-evals`: a judge is pinned by its model alone | Accepted |
| [0027](0027-durable-context-working-notes-stay-on-their-branch.md) | `durable-context`: working notes stay on their branch | Accepted |
| [0028](0028-a-failures-impact-decides-when-it-earns-a-rule.md) | A failure's impact decides when it earns a rule | Accepted |
| [0029](0029-writing-structure-writing-style-two-skills-project-guide-first.md) | Writing is two skills, and the project's own guide comes first | Accepted |
| [0030](0030-writing-style-punctuation-names-the-relation.md) | Punctuation names the relation, rather than banning the dash | Accepted |
| [0031](0031-fifty-lines-of-rules.md) | No skill's rules run past fifty lines | Accepted, amended by 0036 |
| [0032](0032-dependency-versions-a-peer-skill.md) | Which version to use is a peer skill, and the answer is the best-supported one | Accepted |
| [0033](0033-skill-review-judged-by-running-it.md) | `skill-review`: a skill is judged by running it, and a failure stops the merge | Accepted |
| [0034](0034-definition-of-done-say-how-a-person-evaluates.md) | `definition-of-done`: say how a person evaluates the output | Accepted |
| [0035](0035-skill-review-repeats-are-reported-not-condensed.md) | `skill-review`: repeated rules are reported, and condensing stays with the author | Accepted |
| [0036](0036-skill-review-rules-limit-seventy.md) | `skill-review`: its rules may run to seventy lines | Accepted |
| [0037](0037-writing-skills-a-skill-change-shows-an-agent-running-it.md) | `writing-skills`: a skill change shows an agent running it | Accepted |
| [0038](0038-skill-format-every-skills-rules-have-one-shape.md) | `skill-format`: every skill's rules have one shape | Accepted |
| [0039](0039-parallel-work-assume-parallel-by-default.md) | `parallel-work`: assume parallel by default, so every change gets a worktree | Accepted |
| [0040](0040-definition-of-done-a-decision-ships-with-its-record.md) | `definition-of-done`: a change that carries out a decision ships with its record | Accepted |
| [0041](0041-writing-style-writing-structure-opt-in-to-keep-them-loaded.md) | `writing-style`, `writing-structure`: Claude Code users can opt in to keeping them loaded | Accepted |
| [0046](0046-review-decide-first-whether-the-unit-should-exist.md) | `review`: decide first whether the unit should exist | Accepted |
| [0047](0047-review-every-document-is-read-as-its-reader.md) | `review`: every document in a change is read as its reader | Accepted |
| [0048](0048-review-a-report-opens-with-its-conclusions.md) | `review`: a report opens with its verdict and at most three conclusions | Accepted |
| [0049](0049-simplicity-refine-dont-append.md) | `simplicity`: refine, don't append | Accepted |
| [0050](0050-decision-log-keep-only-what-a-later-reader-needs.md) | `decision-log`: a record keeps only what a later reader needs | Accepted |
| [0051](0051-writing-structure-leave-out-what-you-learned-making-it.md) | `writing-structure`: leave out what you learned while making it | Accepted |
| [0054](0054-spec-openspec-format-for-spec-files.md) | `spec`: a spec kept in files uses OpenSpec's format, unless the project has its own | Accepted |
| [0055](0055-data-modeling-a-fact-with-more-than-two-answers-is-an-enum.md) | `data-modeling`: a fact with more than two answers is an enum | Accepted |
