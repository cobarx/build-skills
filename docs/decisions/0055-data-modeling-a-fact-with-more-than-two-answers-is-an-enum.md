# 0055. `data-modeling`: a fact with more than two answers is an enum

- **Status:** Accepted
- **Decided:** 2026-12-18, by the owner in build-skills · **Recorded:** 2026-12-18 · Claude Opus 5.5
- **Affects:** `data-modeling` (new)

## Context

The owner wanted facts recorded as accurately as the source allows. A boolean forces every answer
into yes or no, so "we couldn't reach the USPS API" and "the USPS doesn't know this unit" are
recorded as a false yes or a false no. An enum can name both and can take a new answer later.
Independent facts (`isLoading`, `isError`) are not the target: each has two answers.

## Options

- **A rule in `contracts`.** Rejected: `contracts` governs what units know of each other, not the
  type of each field within an API.
- **A rule in `naming`.** Rejected: it governs what a name means, not the type behind it.
- **A new skill, `data-modeling`** (chosen), so the rule has a peer home that later rules about
  data shape can join.
- **`boolean | null` for "unknown".** Rejected: null says nothing about intent, so the reader has
  to guess what it means, and any convention for it isn't guaranteed to be the one intended.

## Decision

Model a fact whose honest answer can be other than yes or no as an enum that names every answer,
keep a boolean only for a true yes-or-no fact, and never let null stand for an answer.
