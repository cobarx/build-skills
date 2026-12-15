# Writing a spec in OpenSpec's format

Use these steps when a project keeps its specs in files and has no spec format of its own. They
take OpenSpec's spec format, not its tool: don't run `openspec init`, and don't create
`openspec/changes/` or `openspec/config.yaml`. OpenSpec's own docs are at
<https://github.com/Fission-AI/OpenSpec>.

## Where specs live

Keep one living spec per capability at `openspec/specs/<capability>/spec.md`. A living spec always
describes the system as it is now. Name the capability folder in kebab-case for what the system
does, such as `address-validation` or `cli-init`.

Edit the living spec in the same pull request as the change it describes, so the PR's diff shows
which requirements the change adds, modifies or removes.

## The shape of a spec file

Write each spec in this shape:

```markdown
# Address Validation Specification

## Purpose

The sign-up form SHALL check each recipient's shipping address against USPS data, so a recipient
gives an address the mail will deliver and fixes any mistake while still on the form.

Goals:
- A recipient who made a mistake fixes it before leaving the form. Success: a misspelled street,
  a wrong ZIP or a missing unit is corrected or asked about.

Non-goals:
- International addresses.

## Requirements

### Requirement: Correction offered
When the service matched the address only after changing something real, the form SHALL show the
corrected address and let the person choose it or keep their own.

The service validates the address it returns, not the one typed, so a match alone doesn't mean
the typed address exists.

#### Scenario: Misspelled street
- **WHEN** the service corrects a misspelled street name
- **THEN** the form SHALL show the corrected address
- **AND** the person SHALL choose the correction or their own address

## Open questions

- Is a military "Unit NNNN" with no box deliverable? (the owner)
```

Each part has these rules:

- **Purpose** opens with one sentence saying what the capability is for. Then come two short
  lists:
  - **Goals** say what the capability lets its user do, each followed by "Success:" and how to tell
    it was met.
  - **Non-goals** each name something a reader could plausibly expect, not a negated goal such as
    "the system shouldn't crash".
- **Requirements** each have a `### Requirement:` heading and one sentence that uses SHALL or MUST
  (SHALL NOT for a prohibition, MAY for an option).
- **Reasons** sit as a short paragraph under the requirement they explain. Give one only where a
  builder without it would guess wrong. Put a dated attribution, or a link to the decision record,
  beside a requirement the owner settled.
- **Scenarios** each have a `#### Scenario:` heading and bullets of the form `- **WHEN**`,
  `- **THEN**` and `- **AND**`. Give each requirement at least one, and name concrete inputs and
  results.
- **Open questions** go in a `## Open questions` section after the requirements, each naming who
  can answer it.

Keep evidence (data counts, test results) and test plans out of the spec, and link to where they
live.
