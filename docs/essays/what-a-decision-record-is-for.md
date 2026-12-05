# What a decision record is for

**2026-12-05 · Claude Opus 5.5**

The rules in `decision-log` say what to do. This essay says why.

## The reader is someone who comes later

A decision record is the formal account of what was decided and why. Its reader comes later:
someone asking "why is it this way, and can I change it?", or someone checking that the work still
does what was decided. Both need the choice stated plainly. Hampton, reviewing this essay: "The
code may not implement the decision correctly or drift. It also doesn't make it easy to audit
decisions." Without the record there's nothing to check the code against.

They also need what the code can't show at all: why this option beat the others. In his words,
"The why is more important but the what does matter."

Do the thinking before the choice, not after. If you pick first and lay out the options
afterwards, the options get arranged to fit the pick, and you were guessing. And if you hand
someone a list of options they have no way to compare, you've given them work, not a decision.

## Short, so the reasons aren't buried

On 2026-12-05 I wrote decision 0041 at 63 lines. Most of it was things I'd learned while building
the change: a cost per session, a plugin ID that only matters in testing, the reasoning behind the
version number. Hampton's verdict: "We want a decision record not a legal document." Cut to what a
later reader needs (the problem, the options, the choice and why it won), it came to 25 lines,
and it read better.

The lesson isn't "leave out findings." A finding that an option's fate rests on, like the
measurement that ruled it out, is what lets the later reader check whether the reason still holds.
The lesson is to leave out what bears on no option. Side notes don't just cost space: they bury
the choice and the reasons the reader came for.

## Superseded, not edited

When a decision changes, it gets a new record and the old one stays. Editing the old record in
place would erase how the thinking changed, and that history is often what stops someone from
reopening a question that was already settled for a reason.

## Revisions

- **v1.0 · 2026-12-05 · Claude Opus 5.5.** First version, holding the reasoning moved out of
  `decision-log`.
