# 0042. `decision-log`: a record keeps only what a later reader needs

- **Status:** Accepted
- **Decided:** 2026-12-05, by the owner in build-skills ("We want a decision record not a legal
  document", "fight to make the decision record simple and short") · **Recorded:** 2026-12-05 ·
  Claude Opus 5.5
- **Affects:** `decision-log`

## Context

An agent wrote 0041 at 63 lines, most of it caveats and test findings, and the owner had it cut to
25. The index asked for terse records, but no rule said what to cut, and the existing records
model the long form.

## Options

- **Only an example of a short record in the index.** Rejected: the agent writing a record loads
  `decision-log`, not the index.
- **Only a rule.** Rejected: the records an agent copies from would still model the long form.
- **A rule in `decision-log` and a short example in the index** (chosen).

## Decision

`decision-log` rule 6: keep the problem, the choice, each option with the reason it won or lost,
and the facts those reasons rest on; cut anything that bears on no option. The decisions index
shows a short example record.
