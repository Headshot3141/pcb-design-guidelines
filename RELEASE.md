# PCB Design Guidelines v1.1.0

26 December 2026 · [Skill guide](pcb-design-guidelines/SKILL.md) · [Rule index](RULES.md)

An offline skill for PCB layout guidance and advisory reviews. The package contains 1,433 rules across 41 topics. It requires no scripts or network access.

## Install

Copy the [pcb-design-guidelines folder](pcb-design-guidelines/) into your host’s skills directory, or upload `pcb-design-guidelines.zip` to a host that accepts skill archives. Keep `SKILL.md` and the `references` folder together. The rule index and these notes are for readers and can stay outside the installation.

## Changes

- Say “Ask me PCB overview questions for this project.” The [optional questionnaire](pcb-design-guidelines/references/project-overview.md#questions) has 12 prompts and up to three follow-ups. Answer in your own words or skip any question.
- The overview suggests where to start and explains which details affect that choice. Ask what the skill can do to find the prompt. Focused questions and reviews still work directly.
- Ask to save the overview as `PCB_PROJECT_CONTEXT.md` in your project root. Future sessions with access can reuse it as background. Reviews still require evidence for the current revision.
- The 41 technical references and their 1,433 rules are unchanged.

## Using the skill

For guidance, describe the design decision and constraints. For a board review, identify the revision and supply matching evidence such as the stackup, DRC export, fabrication drawings and applicable supplier limits. A screenshot alone cannot establish geometry.

Reviews are advisory and always report `release_ready: false`. For mains or isolation barriers the skill checks clearance and creepage separately. Voltage-spacing tables are absent. The skill leaves unsupported checks unverified and identifies the applicable standards. Only qualified engineers can authorize release.

See [coverage gaps](pcb-design-guidelines/SKILL.md#coverage-gaps) for other limits, including modern interface specifications and process-specific dimensions.

## Archive integrity

The archive contains 43 Markdown files under `pcb-design-guidelines/`. Its size is 814,842 bytes.

SHA-256 for `pcb-design-guidelines.zip`

```text
FD6BA370651987B4EBB13569E664940F124A5AA53933A2C98BE4FF80B625765D
```
