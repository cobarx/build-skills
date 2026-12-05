# build-skills

Skills for designing and building high-quality software and physical products with AI assistance.
They help you define your vision, allowing the AI to implement it.

Most were written while building software; however, the principles carry over, and the skills are
designed to be adapted to other domains. Measuring the real part before designing around it is
`fixtures`; building a drawer organizer on the [Gridfinity](https://gridfinity.xyz) grid rather
than inventing your own is `adopting-standards`.

Each skill is a short set of rules, loaded by an AI agent when it applies. They are
deliberately brief: a skill costs context every time it fires, so it holds rules and nothing else.
The reasoning behind them lives in [docs/essays/](docs/essays/).

## Lineage

The skills are a close match for total quality management (TQM). TQM holds that quality is defined
by the customer and built into the work by everyone who does it, not checked for at the end.
[Quality is defined by the customer](docs/essays/quality-is-defined-by-the-customer.md) explains TQM
for a reader new to it and shows where the skills match it. TQM grew from the work of W. Edwards
Deming.

## Skills

| Skill | Purpose |
|---|---|
| [simplicity](skills/simplicity/SKILL.md) | Make every change cheap to understand. |
| [platform-correctness](skills/platform-correctness/SKILL.md) | Meet the conventions of the environment the software runs in. |
| [naming](skills/naming/SKILL.md) | A name tells the truth about the thing it names. |
| [format](skills/format/SKILL.md) | Remove formatting from human judgment. |
| [contracts](skills/contracts/SKILL.md) | Units meet only at explicit contracts, never internals. |
| [fixtures](skills/fixtures/SKILL.md) | Test data comes from the real world, or says that it does not. |
| [skill-versioning](skills/skill-versioning/SKILL.md) | Version the skill library by how its skills changed. |
| [parallel-work](skills/parallel-work/SKILL.md) | Isolate every unit of work at the lowest level that prevents it from colliding with another. |
| [definition-of-done](skills/definition-of-done/SKILL.md) | Done is the goal shown to be met. |
| [essays](skills/essays/SKILL.md) | An essay carries its provenance. |
| [review](skills/review/SKILL.md) | A reviewer tries to break the work against the standard it claims to meet. |
| [skill-review](skills/skill-review/SKILL.md) | Judge a skill by what it makes an agent do, not by how it reads. |
| [writing-skills](skills/writing-skills/SKILL.md) | A skill change shows an agent running it. |
| [skill-format](skills/skill-format/SKILL.md) | Every skill's rules have one shape. |
| [durable-context](skills/durable-context/SKILL.md) | Context lives in the project, where the next reader, human or agent, will find it. |
| [spec](skills/spec/SKILL.md) | Say what the system must do before choosing how. |
| [decision-log](skills/decision-log/SKILL.md) | A decision is reasoned in the open. |
| [decision-analysis](skills/decision-analysis/SKILL.md) | Give the decider what they need to weigh a choice themselves. |
| [adopting-standards](skills/adopting-standards/SKILL.md) | Adopt an existing standard before inventing your own. |
| [dependency-versions](skills/dependency-versions/SKILL.md) | Use the best-supported version of everything the project depends on. |
| [writing-structure](skills/writing-structure/SKILL.md) | Order a document so its reader gets what they need first. |
| [writing-style](skills/writing-style/SKILL.md) | Write sentences a reader understands on the first reading. |

Planned: `linting`, `test-fidelity`, `glossary`, `harness`, `project-setup`, a skill for the *why*
behind a goal (name not settled), plus ports of `tdd` and `error-taxonomy`.

## Installation

### Claude Code

Install from GitHub, for every project on this machine:

```bash
claude plugin marketplace add cobarx/build-skills
claude plugin install build-skills@build-skills
```

Inside a session, `/plugin marketplace add cobarx/build-skills` then
`/plugin install build-skills@build-skills` does the same, and asks for a scope.

#### Updating

Auto-update is off by default for marketplaces outside Anthropic's own. Either turn it on
(`/plugin`, **Marketplaces** tab, select `build-skills`, **Enable auto-update**), or update
by hand:

```bash
claude plugin update build-skills@build-skills
```

`plugin.json` sets a version, so an update arrives when that version changes.

#### From a clone

To work on the skills, point the marketplace at your clone instead, so `git pull` is the update:

```bash
claude plugin marketplace add ./build-skills
claude plugin install build-skills@build-skills
```

Run that from the directory that holds the clone. Edits to an existing skill load in the next
session; after adding or removing a skill, run `/plugin marketplace update build-skills`.
To load a clone for one session without installing, use `claude --plugin-dir ./build-skills`.

#### Keeping the writing skills loaded

To have the rules of `writing-style` and `writing-structure` in context in every session, turn
on the plugin option **Keep the writing skills loaded**. It's off by default. Set it in the
`/config` panel, or run `/plugin configure build-skills@build-skills` inside a session. From the
shell, run:

```bash
echo '{"keep_writing_skills_loaded": "true"}' |
  claude plugin configure build-skills@build-skills --values-stdin
```

Claude Code then adds both skills' purpose and rules to every new session, and again after
`/clear`, a resume or compaction, so every reply and report follows them without anyone loading the
skills. It costs about 1,200 tokens of context per session. The option exists only in Claude Code.
A clone loaded with `--plugin-dir` reads the option under the ID `build-skills@inline`, not
`build-skills@build-skills`. Decision
[0041](docs/decisions/0041-writing-style-writing-structure-opt-in-to-keep-them-loaded.md) says why
it is opt-in.

### Other agents

OpenAI Codex, GitHub Copilot (CLI, VS Code, JetBrains), Cursor, and Gemini CLI read the same
[Agent Skills](https://agentskills.io) format, and all four load skills from `~/.agents/skills/`.
Install there with the GitHub CLI:

```bash
gh skill install cobarx/build-skills --all --dir ~/.agents/skills
```

Update with `gh skill update --all`. For an agent with its own directory, swap `--dir` for
`--agent <name> --scope user`; `gh skill install --help` lists the names. `gh skill` is in preview
in the GitHub CLI.

Without the GitHub CLI, copy each folder under `skills/` into `~/.agents/skills/`, one folder per
skill, directly under that directory.

## How these are written

Two conventions do most of the work:

**The outline is the skill.** No expanded rationale, no worked examples where the rule is already
unambiguous. No skill's rules run past fifty lines, counting every section from the first heading
up to "Not here" ([0031](docs/decisions/0031-fifty-lines-of-rules.md)), except `skill-review`, a
checklist, at seventy ([0036](docs/decisions/0036-skill-review-rules-limit-seventy.md)).

**Draft long, then keep only what is a rule.** The long draft is a discovery tool, not the
deliverable. The test applied to every line: does this change what anyone does? See
[docs/essays/outline-is-the-skill.md](docs/essays/outline-is-the-skill.md).

## License

The skills and documentation are licensed under [CC BY 4.0](LICENSE), © 2026 Hampton Maxwell.
Everything under `evals/`, prose, data, and code alike, is licensed under
[Apache-2.0](evals/LICENSE) instead. See [0014](docs/decisions/0014-license-cc-by-4-0.md) and
[0019](docs/decisions/0019-evals-take-apache-2-0.md).

To credit a skill you copy or adapt, give its title, author, source, licence, and what you
changed:

> Adapted from "simplicity" by Hampton Maxwell,
> <https://github.com/cobarx/build-skills>, CC BY 4.0. Changes: …
