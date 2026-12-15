# Spec formats and spec hierarchies

*Research report, 2026-12-14, compiled by Claude Opus 5.5 from four research threads (AI spec-driven development tools, executable specifications, proposal processes in open-source projects, and requirements-as-code tools).*

## Summary: adopt OpenSpec's format and change model, with Goals and Non-goals inside its Purpose section

No candidate averages 8 out of 10. The closest are OpenSpec (7.7) and the Google-style design doc (7.7): OpenSpec falls short on expressing intent, and the design doc on evidence of developer regard and on having no hierarchy at all. The owner judged 7.7 good enough, on the ground that following a mature, well-documented standard is worth more than a perfect fit.

The recommendation is one adoption: **take OpenSpec's spec format and its change model as published, and write two short lists, Goals (with how success is told) and Non-goals, inside each living spec's existing `## Purpose` section.** The lists add the intent OpenSpec otherwise archives, and putting them inside Purpose rather than under new headings keeps the files in OpenSpec's published shape. The pros and cons are weighed in [Goals and Non-goals are worth adding inside Purpose](#goals-and-non-goals-are-worth-adding-inside-purpose). OpenSpec is an open-source tool for AI-assisted development that keeps one *living spec* per capability (a spec that always describes the system as it is now) and records each change as a *delta spec* (a file listing only the requirements a change adds, modifies or removes), merged into the living spec when the change is archived. Three reasons decide it:

1. It is the easiest format to read cold: plain Markdown, one "SHALL" sentence per requirement, WHEN/THEN scenarios, and no IDs ([OpenSpec README](https://github.com/Fission-AI/OpenSpec)).
2. It is the only surveyed tool that answers the hierarchy question over time as well as on disk, which is what Thoughtworks names as its "key differentiator over competitors like GitHub Spec Kit and Kiro" ([Thoughtworks Radar](https://www.thoughtworks.com/en-us/radar/tools/openspec)).
3. It has both adoption (77,077 stars, 151 contributors on 2026-12-14) and expert regard (moved to Trial on the Thoughtworks Radar in November 2026).

It loses on intent. The living spec keeps only a one-paragraph Purpose; the "Why" lives in the change proposal and goes to the archive with it, and there is no slot for what is out of scope. The Goals and Non-goals lists close that gap at the cost of two short lists per capability. It also loses on maturity, the owner's own criterion: it is 16 months old, while Gherkin (2008), Python PEPs (2000) and EARS (2009) are not. It still wins because none of the mature candidates organizes specs over time, and because `adopting-standards` rule 3 allows a young standard when leaving is cheap, which it is here: the format is plain Markdown, so switching away is a rewrite of headings, not a migration of a database. It loses to GitHub Spec Kit on stars (about twice as many) and still wins because Spec Kit has no living spec to organize.

Revisit the recommendation if any of these become true. OpenSpec's living specs in the owner's projects drift from what was built after a few changes, which is the caution Thoughtworks attaches ("maintaining the persistent spec still requires discipline"). OpenSpec changes its file format incompatibly, stops being maintained, or moves to Hold on the Radar. OpenSpec's validator rejects lists inside Purpose, or the Goals and Non-goals in the owner's specs go stale while the requirements below them change; either is a reason to drop the lists and leave intent in the proposal, as OpenSpec intends. Or the owner finds the specs need checked parent links between levels (a requirement in one spec answering to one in another), which OpenSpec does not have and OpenFastTrace does.

The owner alone can settle these questions:

1. Is the format for specs of the skills in build-skills itself, for the specs the `spec` skill tells agents to write in any project, or both?
2. Is the adoption the format only, or the OpenSpec command-line tool and its propose, apply and archive workflow as well? The notes do not confirm whether the format is practical without the tool.
3. Is one level of capability folders deep enough, or do the owner's products need capabilities grouped under larger areas?

## No candidate averages 8 or higher across the three criteria

The scores below rate each candidate 1 to 10 on three criteria. *Ease* asks whether a newcomer can read a real spec cold and know what it requires. *Regard* weighs adoption (stars with date, contributors, notable users, longevity) against praise and criticism, and criticism lowers it. *Intent* asks whether the format has a slot for why, the user goal and what is out of scope, and whether that survives in the current spec rather than only in an archive. Star counts were read from the GitHub API on 2026-12-14.

| Candidate | Ease | Regard | Intent | Average | Reason it lands here |
|---|---|---|---|---|---|
| OpenSpec | 9 | 8 | 6 | 7.7 | Easiest to read and best regarded for real use, but the why is archived with each change and there is no out-of-scope slot. |
| Google-style design doc ([Ubl](https://www.industrialempathy.com/posts/design-docs-at-google/)) | 9 | 6 | 8 | 7.7 | Strong Goals and Non-goals guidance, but no adoption figures in the notes, its author calls it "overhead", and it has no hierarchy. |
| Shape Up pitch ([Basecamp](https://basecamp.com/shapeup/1.5-chapter-06)) | 9 | 5 | 8 | 7.3 | Problem, Appetite and No-gos carry intent well; a pitch is not kept current, and the notes hold no adoption or sentiment evidence. |
| Python PEP ([PEP 12](https://github.com/python/peps/blob/main/peps/pep-0012/pep-NNNN.rst)) | 7 | 7 | 7 | 7.0 | 748 PEPs since 2000 with typed Requires and Replaces links; no non-goals slot, and 16 header fields to read past. |
| Swift Evolution ([template](https://github.com/swiftlang/swift-evolution/blob/main/proposal-templates/0000-swift-template.md)) | 8 | 6 | 7 | 7.0 | A 50-word summary cap and vision documents above proposals; no non-goals, and no developer sentiment gathered. |
| Go design doc ([TEMPLATE.md](https://github.com/golang/proposal/blob/master/design/TEMPLATE.md)) | 9 | 6 | 6 | 7.0 | Seven short sections; only 136 docs because most proposals stay as issues, no goals or non-goals, and a flat hierarchy. |
| Kubernetes KEP ([template](https://github.com/kubernetes/enhancements/blob/master/keps/NNNN-kep-template/README.md)) | 5 | 6 | 9 | 6.7 | Best intent slots of any candidate, but an 830-line template, called "too complex" by its own subproject (via search summary), with metadata drift across 643 KEPs. |
| Rust RFC ([template](https://github.com/rust-lang/rfcs/blob/master/0000-template.md)) | 8 | 6 | 6 | 6.7 | Motivation is "one of the most important sections", but a maintainer calls the process draining and "It is impossible to tell from reading an accepted RFC whether it was implemented" ([Cameron](https://www.ncameron.org/blog/the-problem-with-rfcs/)). |
| Gherkin and Cucumber ([reference](https://cucumber.io/docs/gherkin/reference/)) | 8 | 6 | 5 | 6.3 | The only cross-language executable standard (since 2008), but criticised as "another layer of indirection" ([Liddle](https://8thlight.com/insights/a-case-against-cucumber)), and its intent narrative is optional and drifts to UI scripts. |
| GitHub Spec Kit ([spec-template.md](https://github.com/github/spec-kit/blob/main/templates/spec-template.md)) | 6 | 6 | 6 | 6.0 | 155,547 stars, but long, ID-numbered, criticised as heavy and waterfall-like, and "spec-first only, not spec-anchored over time" ([Böckeler](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html)). |
| EARS ([Mavin](https://alistairmavin.com/ears/)) | 9 | 7 | 2 | 6.0 | One sentence template used by Airbus, NASA and Rolls-Royce, but it states behaviour only, never the motive. |
| StrictDoc ([repo](https://github.com/strictdoc-project/strictdoc)) | 5 | 5 | 7 | 5.7 | A `RATIONALE` field and typed parent links, but metadata blocks dominate and its flagship adopter Zephyr dropped rationale. |
| OpenFastTrace ([repo](https://github.com/itsallcode/openfasttrace)) | 7 | 3 | 7 | 5.7 | Plain Markdown with `Rationale:` and checked `Covers:`/`Needs:` links up and down; 227 stars and no independent discussion found. |
| Serenity BDD hierarchy ([docs](https://serenity-bdd.github.io/docs/reporting/living_documentation)) | 8 | 3 | 6 | 5.7 | Directory per requirement level with a `readme.md` at each level; 754 stars and no sentiment found. |
| BMAD Method ([repo](https://github.com/bmad-code-org/BMAD-METHOD)) | 4 | 5 | 7 | 5.3 | The deepest hierarchy and outcome slots, but ID-dense front matter, no license detected, and almost no independent discussion. |
| Kiro ([docs](https://kiro.dev/docs/specs/)) | 8 | 4 | 4 | 5.3 | Readable EARS requirements, but not open source, and reported to turn a small bug fix into 16 acceptance criteria. |
| Gauge ([docs](https://docs.gauge.org/writing-specifications.html)) | 8 | 4 | 4 | 5.3 | Markdown specs that render as documents; niche (3,201 stars), and steps carry mechanics rather than why. |
| Sphinx-needs ([repo](https://github.com/useblocks/sphinx-needs)) | 4 | 6 | 6 | 5.3 | Well liked on Hacker News for docs-as-code, but nine option lines sit above a one-sentence requirement. |
| Concordion ([site](https://concordion.org/)) | 5 | 3 | 7 | 5.0 | Prose comes first, but raw link syntax is hard to read and the repo has been quiet since May 2025. |
| ISO/IEC/IEEE 29148 ([via Wikipedia](https://en.wikipedia.org/wiki/Software_requirements_specification)) | 5 | 4 | 5 | 4.7 | A document outline, not a requirement format; paywalled and known in the notes only second-hand. |
| TRLC ([repo](https://github.com/bmw-software-engineering/trlc)) | 4 | 3 | 4 | 3.7 | A typed language for safety-critical requirements that reads like code. |
| Doorstop ([repo](https://github.com/doorstop-dev/doorstop)) | 3 | 5 | 2 | 3.3 | Hashes and levels before the text, one YAML file per requirement, and no rationale field. |

Six other sources in the notes were not scored because they are not spec formats or the notes do not show their format: TC39 (a staged process without a prose template), MADR and arc42 (a decision record and an architecture template), Oxide's RFDs (only their states are documented), Tessl (no spec text could be extracted) and Agent OS (its README shows no spec file).

## OpenSpec scores highest because its specs read like plain requirements

OpenSpec's scores rest on the following evidence:

- **Ease, 9.** A living spec is a title, a `## Purpose` paragraph, and `### Requirement:` headings that each state one SHALL sentence with `#### Scenario:` blocks in WHEN/THEN bullets; the README calls it "Plain Markdown, requirements with concrete scenarios, no special syntax to learn" ([README](https://github.com/Fission-AI/OpenSpec)). A newcomer needs no tool docs to read the excerpt below.
- **Regard, 8.** It has 77,077 stars and 151 contributors (2026-12-14), Thoughtworks teams "have reported success with it", and a Hacker News user called it the framework with "the most sane ceremony" ([HN](https://news.ycombinator.com/item?id=49734964)). Criticism keeps it from 9: it is only 16 months old, one commenter asked "Why does it need to have an entire CLI?" ([HN](https://news.ycombinator.com/item?id=49734751)), and Thoughtworks warns that "spec files are Markdown that agents generate prolifically" ([Radar](https://www.thoughtworks.com/en-us/radar/tools/openspec)).
- **Intent, 6.** The living spec keeps a Purpose, but the proposal's "## Why" is archived with the change, there is no Non-goals slot, and OpenSpec's own spec mixes in mechanics such as "ora spinners" ([cli-init spec](https://github.com/Fission-AI/OpenSpec/blob/main/openspec/specs/cli-init/spec.md)).

This is the opening of OpenSpec's own living spec for its `init` command ([openspec/specs/cli-init/spec.md](https://github.com/Fission-AI/OpenSpec/blob/main/openspec/specs/cli-init/spec.md)):

```markdown
# CLI Init Specification

## Purpose

The `openspec init` command SHALL create a complete OpenSpec directory structure in any project, enabling immediate adoption of OpenSpec conventions with support for multiple AI coding assistants.

## Requirements

### Requirement: Progress Indicators

The command SHALL display progress indicators during initialization to provide clear feedback about each step.

#### Scenario: Displaying initialization progress

- **WHEN** executing initialization steps
- **THEN** validate environment silently in background (no output unless error)
- **AND** display progress with ora spinners:
```

The grammar is close to EARS (the Easy Approach to Requirements Syntax, a sentence template of the form "When <trigger>, the <system> shall <response>", developed at Rolls-Royce and published in 2009 ([Mavin](https://alistairmavin.com/ears/))). The same WHEN/SHALL shape recurs in Kiro and BMAD, so it is the nearest thing to a sentence format the AI spec tools have converged on. Its scenarios also do the work of BDD (behaviour-driven development, where examples in Given/When/Then form specify behaviour) without the step-definition code that draws most of the criticism of Cucumber.

## OpenSpec organizes specs by capability on disk and by change over time

OpenSpec keeps two trees: `specs/` holds the current truth, one folder per capability, and `changes/` holds work in progress, each change with its own proposal, design, tasks and delta specs. Archiving a change merges its deltas into the living specs and moves the change folder to `changes/archive/` under a dated name ([README](https://github.com/Fission-AI/OpenSpec)). The tree below is assembled from paths in OpenSpec's own repository as the notes record them; OpenSpec held 48 capability specs on 2026-12-14.

```text
openspec/
  specs/
    cli-init/spec.md
    ai-tool-paths/spec.md
    ...                                   (48 capabilities)
  changes/
    add-tool-command-surface-capabilities/
      .openspec.yaml                      (schema: spec-driven, created: <date>)
      proposal.md                         (## Why, ## What Changes)
      design.md                           (technical approach)
      tasks.md
      specs/cli-init/spec.md              (delta against the living cli-init spec)
    archive/
      YYYY-MM-DD-<change>/                (merged changes, "Specs updated")
```

One change can touch many capabilities; `add-presets` carries deltas for 11 capability specs ([changes/add-presets](https://github.com/Fission-AI/OpenSpec/tree/main/openspec/changes/add-presets)). A delta uses operation headings over the same requirement grammar. This one is from a real in-flight change ([delta spec](https://github.com/Fission-AI/OpenSpec/blob/main/openspec/changes/add-tool-command-surface-capabilities/specs/cli-init/spec.md)):

```markdown
## ADDED Requirements

### Requirement: Command surface capability resolution
The init command SHALL resolve each selected tool's command surface using explicit metadata first, then deterministic inference.

#### Scenario: Explicit command surface override
- **WHEN** a tool declares an explicit command-surface capability
- **THEN** init SHALL use that explicit capability
- **AND** SHALL NOT override it based on adapter presence
```

The README shows only `ADDED`; MODIFIED, REMOVED and RENAMED are the other operations according to OpenSpec's docs, which the notes did not fetch. For specs shared across repositories, OpenSpec's "Stores" (in beta) put the same `openspec/` tree in a separate planning repo that "a platform team owns" and product teams "reference read-only" ([README](https://github.com/Fission-AI/OpenSpec)).

The hierarchy has one weakness: capability folders are flat. There is no nesting of capabilities under product areas and no checked link from one requirement to a parent requirement. The other tools show what depth would cost. BMAD links stories to epics to initiatives through `parent:` and `covers:` IDs, which is why it scores 4 on ease ([story template](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/skills/method/bmad-agent-po/assets/story-template.md)). Serenity BDD nests directories to any depth with a `readme.md` describing each level, for example `customer_due_diligence/customer_acceptance_policy/business_activities.feature` ([Serenity docs](https://serenity-bdd.github.io/docs/reporting/living_documentation)), and that convention could be applied to OpenSpec's `specs/` folder without Serenity itself if the owner answers question 3 with "deeper".

## Goals and Non-goals are worth adding inside Purpose

Adopt them, as two short lists inside each living spec's `## Purpose`, worded as the Kubernetes KEP template words them. They add the one thing OpenSpec's living spec lacks, and placing them inside an existing section keeps the files in OpenSpec's published shape. Confidence is moderate: the reasons rest on the KEP and design-doc evidence below, but the combination is untested, and the notes did not check whether OpenSpec's validator inspects the contents of Purpose.

The case for adding them rests on these points, strongest first:

- **They keep the reason in the file a reader opens.** Without them the why of a requirement lives in an archived proposal, `changes/archive/YYYY-MM-DD-<change>/proposal.md`, which a reader of `specs/<capability>/spec.md` has no pointer to.
- **Non-goals stop the convenient guess.** An agent builds what is written and fills gaps with the plausible reading (`spec` rule 9); a non-goal such as KEP-753's "support arbitrary dependencies graphs between containers" names the plausible reading and rules it out.
- **They make the spec checkable against its goal.** The `spec` skill's rule 10 calls a spec complete when it cannot be met while missing the goal, and that test needs the goal in the spec.
- **They are borrowed, not invented.** The headings and prompts come from two mature sources (the KEP template, in use across 643 KEPs, and Google's design-doc practice as Ubl describes it), which fits the owner's preference for a mature standard.
- **They cost little.** Two lists of a few lines per capability, against an 830-line KEP template whose other sections are left behind.

The case against them:

- **They depart from OpenSpec, slightly.** OpenSpec's own specs keep Purpose to one paragraph, so the owner's specs would look different from its examples, and the repo would have one convention to explain. Keeping the lists inside Purpose, with no new headings, keeps the departure small.
- **They can go stale.** A living spec is edited by deltas, and OpenSpec's delta operations (ADDED, and by its docs MODIFIED, REMOVED and RENAMED) act on requirements, not on Purpose. A change that shifts a goal must edit Purpose by hand, and nothing reminds it to.
- **They duplicate the proposal's Why.** A change proposal states why the change is made; a goal in the living spec states why the capability exists. Written carelessly, the two say the same thing twice.
- **Bad non-goals are noise.** A negated goal ("The system shouldn't crash") adds length and rules nothing out.

The cons are real but small, and each has a cheap answer: keep the lists inside Purpose, update them when a change alters what the capability is for, and write each non-goal as something a reader could plausibly have expected. The pros go to the criterion OpenSpec scores lowest on, so the addition raises the weakest part of the recommendation at the lowest cost found in the research.

The Kubernetes KEP template has the strongest intent slots of any candidate, which is why its wording is the part to borrow. Its Goals prompt asks "What is it trying to achieve? How will we know that this has succeeded?", its Non-Goals prompt says "Listing non-goals helps to focus discussion and make progress", and its Proposal section "should not include things like API designs or implementation" ([KEP template](https://github.com/kubernetes/enhancements/blob/master/keps/NNNN-kep-template/README.md)). The rest of the KEP, an 830-line template with a production-readiness questionnaire that runs to about 480 lines in a real KEP, is what to leave behind.

A real KEP shows the slots working. In KEP-753, each non-goal is something a reader could plausibly have expected the feature to do ([KEP-753, Sidecar Containers](https://github.com/kubernetes/enhancements/blob/master/keps/sig-node/753-sidecar-containers/README.md); the "..." is the template's HTML comment, which the KEP keeps):

```
This proposal aims to:
- make containers implementing the sidecar pattern first class citizens inside a
  Pod
- solve a Job completion issue when sidecars should run continuously
- allow mixing initContainers and sidecars for a choreographed startup sequence
- allow easy injection of sidecar containers in any Pod
- (to be evaluated after alpha) allow to implement sidecar containers that will
  guaranteed to be running longer than regular containers 

### Non-Goals
...
This proposal doesn't aim to:
- support arbitrary dependencies graphs between containers
- act as a security control to enforce that pod containers only run while the
  sidecar is healthy. Restart of sidecar containers is a best effort
- allow to enforce security boundaries to sidecar containers different that
  other containers. For example, allow Istio to run privileged to configure ip
  tables and disable other containers from doing so
- (alpha) support containers termination ordering
```

Ubl's design-doc guidance adds the test for a good non-goal: not a negated goal such as "The system shouldn't crash", but something the system could reasonably have wanted, such as "ACID compliance" ([Ubl](https://www.industrialempathy.com/posts/design-docs-at-google/)). The notes hold no example of an OpenSpec living spec carrying these lists, so the gain in intent is a target, not a measurement.

## Spec Kit and Gherkin have real claims, and neither fits the hierarchy need

GitHub Spec Kit is the option the ecosystem has converged on by stars (155,547 stars, 387 contributors), and `adopting-standards` rule 4 favours convergence. It exists to turn a feature request into a gated plan an agent can build from: a spec of prioritized user stories, each with "Why this priority" and Given/When/Then acceptance scenarios, then a plan, then tasks ([spec-template.md](https://github.com/github/spec-kit/blob/main/templates/spec-template.md)). Its strongest argument is that more people already read its format than any other. That applies, but convergence buys readers of a feature spec, and the owner's gap is organizing specs. Spec Kit has one folder per feature and no merge into a whole-product spec; one user "was always left wondering 'when does it merge all this specs into a single ground truth'" ([HN](https://news.ycombinator.com/item?id=45612783)), and Thoughtworks lists it at Assess while OpenSpec is at Trial.

Gherkin, the language of Cucumber and the oldest cross-language spec standard here, has a `Feature > Rule > Example` structure that mirrors Example Mapping, a workshop practice of story, rules, examples and open questions ([Wynne](https://cucumber.io/blog/bdd/example-mapping-introduction/)). Its claim is longevity and a fixed grammar parsed the same way in Ruby, JavaScript, Java, Go, Python, PHP and .NET. It does not apply here as strongly: its organization above the file is only directories and tags, its intent narrative is "ignored by Cucumber at runtime" ([reference](https://cucumber.io/docs/gherkin/reference/)), and OpenSpec's Requirement and Scenario headings already give the rule-and-example shape in plain Markdown.
