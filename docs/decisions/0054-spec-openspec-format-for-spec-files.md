# 0054. `spec`: a spec kept in files uses OpenSpec's format, unless the project has its own

- **Status:** Accepted
- **Decided:** 2026-12-14, by the owner after reviewing the research in #207 ("i am good to move
  ahead with openspec") · **Recorded:** 2026-12-14 · Claude Opus 5.5
- **Affects:** `spec`

## Context

`spec` said what a spec must contain and how deep to go, but not what form a spec file takes or
how specs are organized. Each project invented its own, and the owner named that as a weak point.
The research in #207 scored 22 formats on how easy a spec is to read cold, how developers regard the
format, and whether it keeps intent (why, goals, what is out of scope) in the current spec. No
candidate averaged 8 out of 10, and the owner accepted 7.7 for a well-documented standard.

## Options

- **OpenSpec's format, without its tool** (chosen). It scored 7.7: the easiest to read cold (plain
  Markdown, one SHALL sentence per requirement, WHEN/THEN scenarios, no IDs), with 77,077 stars and
  a Trial rating on the Thoughtworks Radar (both 2026-12-14). It keeps one living spec per
  capability. It scored 6 on intent, so Goals and Non-goals are added inside Purpose, in the
  Kubernetes KEP template's wording. Its parser ignores sections other than Purpose and
  Requirements, so Open questions can sit after the requirements.
- **OpenSpec's tool as well.** Rejected: in a pull-request workflow the PR's diff of the living spec
  shows what a change's delta file would, and the tool's propose, apply and archive commands would
  compete with the process these skills already set. It has had three major versions since
  2025-09-06.
- **The Google-style design doc.** Also 7.7. Rejected: it has no hierarchy, and the research found
  no adoption figures for it.
- **GitHub Spec Kit.** The most stars (155,547), but 6.0. Rejected: one long, ID-numbered spec per
  feature, never merged into a spec of the whole product.
- **Gherkin's Given/When/Then, as draft #51 proposed.** 6.3. Rejected: above the file it has only
  directories and tags, and OpenSpec's Requirement and Scenario headings give the same
  rule-and-example shape.
- **A separate `spec-openspec` skill, or no default at all.** Rejected: a skill named after a
  tool makes leaving it costly, and without a default each project repeats the research.

## Decision

`spec` gains rule 11. A spec kept in files uses the project's own spec format, or OpenSpec's if the
project has none, following `skills/spec/references/openspec.md`, and is edited in the same pull
request as the change it describes. A spec that is never written to a file, such as the goal
behind a question in chat, is not affected.

Revisit if living specs drift from the code even though they are reviewed in the same PR, if
OpenSpec changes its file format incompatibly or stops being maintained, or if several agents'
PRs keep conflicting in one spec file.
