# PCB Design Guidelines v1.0.4

26 December 2026 · [Skill guide](pcb-design-guidelines/SKILL.md) · [Rule index](RULES.md)

An offline skill for PCB layout guidance and advisory reviews. The package contains 1,433 rules across 41 topics. It requires no scripts or network access.

## Install

Copy the [pcb-design-guidelines folder](pcb-design-guidelines/) into your host’s skills directory, or upload `pcb-design-guidelines.zip` to a host that accepts skill archives. Keep `SKILL.md` and the `references` folder together. The rule index and these notes are for readers and can stay outside the installation.

## Changes

- Reviews now distinguish missing limits from related methods. For example, a general pair-skew calculation cannot establish USB 3.2 compliance.
- The [index](RULES.md) links each rule ID to its heading in the rendered references. The skill retains its raw Markdown search markers.
- Shorter examples and a direct route for bypass capacitor placement reduce reading for focused questions.
- Updated guidance covers DC bias, fabrication quotes, panel openings, legend printing, test fixtures and missing units in solder fatigue models.

## Using the skill

For guidance, describe the design decision and constraints. For a board review, identify the revision and supply matching evidence such as the stackup, DRC export, fabrication drawings and applicable supplier limits. A screenshot alone cannot establish geometry.

Reviews are advisory and always report `release_ready: false`. For mains or isolation barriers the skill checks clearance and creepage separately. Voltage-spacing tables are absent. The skill leaves unsupported checks unverified and identifies the applicable standards. Only qualified engineers can authorize release.

See [coverage gaps](pcb-design-guidelines/SKILL.md#coverage-gaps) for other limits, including modern interface specifications and process-specific dimensions.

## Archive integrity

The archive contains 42 Markdown files under `pcb-design-guidelines/`. Its size is 811,474 bytes.

SHA-256 for `pcb-design-guidelines.zip`

```text
EDA7066C21A9D9BF2D863D1E95D826489A35FECB5FBFDDB285D7FA02D86AF2DD
```
