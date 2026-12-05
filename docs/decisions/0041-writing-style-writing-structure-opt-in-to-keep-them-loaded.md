# 0041. `writing-style`, `writing-structure`: Claude Code users can opt in to keeping them loaded

- **Status:** Accepted
- **Decided:** 2026-12-05, by the owner in build-skills ("let's not force it on everyone", then
  "just the two writings skills for now and claude code") · **Recorded:** 2026-12-05 · Claude
  Opus 5.5
- **Affects:** `writing-style`, `writing-structure`

## Context

Skills load when a task starts, but an agent writes its report at the end, often without the
writing skills in context. A SessionStart hook keeps them there for the whole session.

## Options

- **A hook that is always on.** Rejected: it forces the skills on everyone.
- **A script that adds the hook to each user's `settings.json`.** Rejected: the hook breaks when
  the plugin updates or moves.
- **A plugin option, off by default, that the plugin's hook checks** (chosen). Claude Code already
  asks for, stores and passes plugin options to hooks.

## Decision

The option `keep_writing_skills_loaded` turns on a hook that adds the purpose and rules of both
skills to every session. It covers only these two skills, and only Claude Code.
