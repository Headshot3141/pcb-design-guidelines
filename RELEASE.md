# PCB Design Guidelines v1.2.0

26 December 2026 · [Skill guide](pcb-design-guidelines/SKILL.md) · [Rule index](RULES.md)

An offline skill for PCB planning, layout guidance and advisory reviews. The package contains 1,433 rules across 41 topics. It requires no scripts or network access.

## Install

Copy the [pcb-design-guidelines folder](pcb-design-guidelines/) into your host’s skills directory, or upload `pcb-design-guidelines.zip` to a host that accepts skill archives. Keep `SKILL.md` and the `references` folder together. The rule index and these notes are for readers and can stay outside the installation.

## Changes

- Start with a goal, a sketch or an existing file. The [optional overview](pcb-design-guidelines/references/project-overview.md) now draws on what you already shared and asks one everyday question at a time when it affects the next step. Say “skip the rest” to end questions.
- Ask for a [roadmap](pcb-design-guidelines/references/design-planning.md#project-roadmap) or just [one next step](pcb-design-guidelines/references/design-planning.md#what-should-i-do-next). The agent explains what the decision resolves.
- Draft [design constraints](pcb-design-guidelines/references/design-planning.md#project-design-constraints) with sources and conflicts, or [prepare for a review](pcb-design-guidelines/references/design-planning.md#review-preparation) by checking which files are usable. Request an actual review directly at any time.
- Only on request, save the overview in `PCB_PROJECT_CONTEXT.md` or criteria in `PCB_DESIGN_CONSTRAINTS.md` in your project root. Ask “Where were we?” to resume from accessible matching records. Reviews still require current evidence.
- The 41 technical references and their 1,433 rules are unchanged.

## Using the skill

For guidance, describe the design decision and constraints. For a board review, identify the revision and supply matching evidence such as the stackup, DRC export, fabrication drawings and applicable supplier limits. A screenshot alone cannot establish geometry.

Reviews are advisory and always report `release_ready: false`. For mains or isolation barriers the skill checks clearance and creepage separately. Voltage-spacing tables are absent. The skill leaves unsupported checks unverified and identifies the applicable standards. Only qualified engineers can authorize release.

See [coverage gaps](pcb-design-guidelines/SKILL.md#coverage-gaps) for other limits, including modern interface specifications and process-specific dimensions.

## Archive integrity

The archive contains 44 Markdown files under `pcb-design-guidelines/`. Its size is 822,883 bytes.

SHA-256 for `pcb-design-guidelines.zip`

```text
0745E1E5834CB5E0F7B797050B8BE1D8400D5265E7C19CF338F7939BE4F25A5D
```
