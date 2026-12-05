---
name: review
description: This skill should be used when reviewing a change, a PR, or another agent's work; when deciding what a reviewer checks or how independent it must be; or when a review needs to report a blocker rather than route around it. It governs the act of reviewing, not the standards reviewed against.
license: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/)
metadata: {author: Hampton Maxwell, source: "https://github.com/cobarx/build-skills/tree/main/skills/review"}
---

# review

A reviewer tries to break the work against the standard it claims to meet.

A review that sets out to approve finds reasons to approve. The reviewer's job is the opposite of
the author's (to find what is wrong), and it cannot be done by the one who built it.

## Rules

1. **Review from outside.** The reviewer is not the author and does not share the author's stake in
   the artifact. The moment it owns the fix, it takes on that stake, and stops being a critic.

2. **Decide first whether the unit is ready for review.** The author hands over a completed unit.
   When the change itself says something is open (a question, a claim not yet shown, a step not
   yet run) that the author could close now, the verdict is **not ready**: list each open item
   with what would close it, and stop. List defects already seen so they aren't lost, but look for
   no more. An item that waits on a later unit, and says so, does not block. A gap you find
   yourself is a finding under the lenses, not a reason for this verdict.

3. **Then decide whether the unit should exist.** Before any lens, write down the smallest change
   that would meet the goal as it stands now, and compare the change with it. Mark what the change
   holds that the smaller one doesn't: what the codebase already has, what the platform or a
   maintained library (open source included) would do (`simplicity` rule 6), choices already
   settled, which belong in a decision record, and material revisions added without cutting. When
   that is most of the change, the verdict is **rework**: name the smaller change, and stop, with
   no findings on the parts. Do not weigh the time spent on it or how accurate its content is.

4. **Check the declared standard, not one you invent.** Hold the change to the skills it is subject
   to (`definition-of-done`, `simplicity`, `naming`, the rest) and to its own stated goal. A
   private preference dressed as a finding wastes the author's time.

5. **Use the work as its person would, and leave the author's work to the author.** Follow the
   change's own steps for testing it and use what they produce, rather than only reading it. Report
   a claim the change doesn't show as a finding for the author to show; don't research it yourself.
   Report a check you cannot carry out as `blocked`, naming what would unblock it, and never let a
   proxy stand in for it. Hand a check that needs a capability you lack (watching playback, using
   hardware) to someone who has it, a human at a player, rather than pass it or let it drop.

6. **Take a viewpoint, and make it break something.** Each pass adopts a lens with a named thing it
   tries to disprove: **correctness** (does it do what it claims), **simplicity** (is it more than
   one thing, is it coupled), the **user's purpose** (does it serve the goal, not merely run). A
   persona with no disproof is costume. More lenses (security) as the work warrants.

7. **Read every document in the change as the person it is for.** Hold a doc, a report or a PR
   description to `writing-structure` and `writing-style`, whatever else it is reviewed for. Try to
   disprove that a reader who stops after its opening has its point.

8. **Report not ready, rework, pass, fail, or blocked, then stop.** Open with the verdict and at
   most three conclusions that decide it, each saying what the author must do. Give each point's
   verdict and evidence after them or inline at the point, never in their place. The fix belongs to
   the author; a review that rewrites the work has reviewed nothing.

9. **One review of record, kept current.** Edit one comment each pass rather than stack new ones:
   the current verdict on top, then a history of what each pass raised and how it was resolved. A
   reader should see the standing verdict without parsing the thread.

## Not here

What "done" means is `definition-of-done`; a review checks against it, never redefines it. Whether a
unit is one thing is `simplicity`; whether a name is true is `naming`. Running several reviews at
once is `parallel-work`. This governs the act of reviewing, not the standards reviewed against.

---

Decisions affecting this skill: `docs/decisions/*-review-*.md`
