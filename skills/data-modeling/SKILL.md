---
name: data-modeling
description: This skill should be used when adding a field, column, property or type that records a fact about something; when about to type a status, check result or verification outcome as a boolean; when a boolean is nullable or a null is meant to carry an answer; or when a fact's answer turns out to have more than two values. It governs what a field's type can say about the world, not what the field is named or where a unit's boundary falls.
license: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/)
metadata: {author: Hampton Maxwell, source: "https://github.com/cobarx/build-skills/tree/main/skills/data-modeling"}
---

# data-modeling

Shape data so it states only what is true.

## Rules

1. **Model a fact whose answer can be other than yes or no as an enum.** Before typing a field as a
   boolean, list every answer the source can honestly give, including "unknown" and "can't be
   verified", and name each one in the enum. An address's USPS deliverability is
   `deliverable`, `undeliverable`, `unknown` (the USPS API could not be reached) or `unverifiable`
   (the USPS has no record of the unit). Keep a boolean only when yes and no are the only answers.
   Keep independent facts, such as `isLoading` and `isError`, as separate booleans.

2. **Never let null or a missing value stand for an answer.** Replace a `boolean | null` field, an
   optional field, or a null in an enum field with an enum value that names what the gap meant,
   such as `unchecked` or `unknown`.

## Not here

What a field is called is `naming`; a boolean that stays a boolean reads as an assertion there.
Which types cross a unit's boundary is `contracts`. Enforcement is `linting` (planned).

---

Decisions affecting this skill: `docs/decisions/*-data-modeling-*.md`
