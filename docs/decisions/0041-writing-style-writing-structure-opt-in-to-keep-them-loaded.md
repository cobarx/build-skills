# 0041. `writing-style`, `writing-structure`: Claude Code users can opt in to keeping them loaded

- **Status:** Accepted
- **Decided:** 2026-12-05, by the owner in build-skills ("let's not force it on everyone. could we
  have a script that installs hooks and allows the person to manually establish them?", then "just
  the two writings skills for now and claude code") · **Recorded:** 2026-12-05 · Claude Opus 5.5
- **Affects:** `writing-style`, `writing-structure`

## Context

On 2026-12-05 the owner compared two end-of-task reports an agent gave him in another repo. The
first opened with a side finding and was full of commit hashes and file names. The second led with
what was done and where the work stood, in his words. Most of what separated them is already in
`writing-structure` and `writing-style`. A skill is loaded when a task starts, though, and the
report is written at the end, after the task has stopped looking like writing; compaction can
also drop a skill loaded earlier. So the skills that govern a report are often not in context
when it is written.

A SessionStart hook runs at startup, `/clear`, resume and compaction, and Claude Code adds its
output to context, so it keeps the rules there without anyone loading them. Hook output is capped
at 10,000 characters, beyond which the model sees only a 2,000-character preview
(<https://code.claude.com/docs/en/hooks.md>); the two skills' purpose and rules come to about
4,700.

## Options

- **A hook in the plugin that is always on.** Rejected: it forces the skills on everyone who
  installs the library, which the owner ruled out.
- **A line in each user's CLAUDE.md telling the agent to load the skills before a report.**
  Rejected: it is the same kind of instruction that was already being skipped.
- **A script that adds the hook to the user's `settings.json`** (the owner's first proposal).
  Nothing in the plugin runs unless the person runs the script. Rejected: the hook has to find the
  plugin's versioned install folder, so it goes stale or breaks when the plugin updates or moves,
  and the script has to merge JSON into a file Claude Code also writes, where a bad merge disables
  every setting in it.
- **A plugin option, off by default, that a hook in the plugin checks** (chosen). Claude Code
  asks for plugin options at install, shows them in `/config` and `/plugin configure`, stores them
  in the user's settings, and passes them to the plugin's hooks as `CLAUDE_PLUGIN_OPTION_<KEY>`
  (<https://code.claude.com/docs/en/plugins/manifest-reference.md>). The hook reads the skills
  from the plugin's own folder, so it always matches the installed version.

## Decision

`plugin.json` declares a boolean option, `keep_writing_skills_loaded`, default false. The plugin's
SessionStart hook, `hooks/print-writing-skill-rules`, exits at once unless the option is on. When
it is on, the hook prints the purpose and rules of `writing-style` and `writing-structure`, without
their footnotes. If that text ever passes 10,000 characters, it prints instead a one-line notice
telling the agent to load both skills.

It covers only these two skills, and only Claude Code. A list of skills to keep loaded was
considered and deferred: the cap fits about four skills' rules, and no other skill has yet shown
the need.

## Consequences

- Everyone who installs the plugin gets the hook's code, which starts and exits in every session
  even with the option off.
- People who install from the shell are not asked about the option; the README says how to set it.
- A plugin loaded with `--plugin-dir` reads its options under `build-skills@inline`.
- Agents other than Claude Code are unaffected. This is the library's first piece that works only
  in Claude Code.
- The library version moves from 0.29.0 to 0.30.0 (`skill-versioning`). The change adds a
  capability without changing any rule or breaking how a skill is loaded, which is closest to
  adding a skill (minor).
