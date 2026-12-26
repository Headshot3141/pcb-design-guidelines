# PCB Design Guidelines

This skill helps your AI agent walk you through planning a PCB, answer layout questions and review a board before you send it to the fab. For technical recommendations, the agent cites the rule, explains when it applies and tells you how to check it.

The skill includes 1,433 rules across 41 topics for rigid, HDI, flex and rigid-flex boards. You can also [browse the topics](pcb-design-guidelines/SKILL.md#topic-index) or [look up a rule by ID](RULES.md) without installing anything.

## Install

If your agent accepts skill archives, [download the skill ZIP](https://raw.githubusercontent.com/Headshot3141/pcb-design-guidelines/main/pcb-design-guidelines.zip) and upload it as is.

For a folder install, unzip the archive and copy [`pcb-design-guidelines/`](pcb-design-guidelines/) into your agent's skills directory. Keep `SKILL.md` and `references/` together. The skill uses local Markdown files and needs no scripts or network access.

The [release notes](RELEASE.md) include the ZIP's SHA-256 checksum.

## Start with what you know

Describe what you want the board to do, share a sketch or point to a file. For example, you could say

> I'm making a temperature logger for the air outside a box. I've never laid out a board. Where do I start?

The first decision is how the sensor will reach the outside air. An opening might let you keep it on the board. A cable gives you more freedom to place it away from heat inside the box. You can start planning before you know the part number.

For a short project description and suggested starting points, try “Ask me PCB overview questions for this project.” The agent uses what you've already shared, asks one everyday question at a time when it matters and stops as soon as it can help. Estimates are fine. Skip anything or say “skip the rest.” You can also [see the full list](pcb-design-guidelines/references/project-overview.md#questions).

## Plan the next step

You can go straight to any of these requests.

| Try asking | What you'll get |
| --- | --- |
| “We have a schematic. What needs to happen before we place parts?” | A [roadmap](pcb-design-guidelines/references/design-planning.md#project-roadmap) with the decisions that come first and the checks to plan for later. |
| “Help me set up design rules. I haven't picked a board shop.” | [Design constraints](pcb-design-guidelines/references/design-planning.md#project-design-constraints) with sources, conflicts and the limits that still need confirmation. |
| “I have Rev C artwork and a Rev B report. What can you check?” | [Review preparation](pcb-design-guidelines/references/design-planning.md#review-preparation) showing what the files cover and which missing evidence matters. |
| “Placement is done. What should I do next?” | [One action and why](pcb-design-guidelines/references/design-planning.md#what-should-i-do-next), such as checking connector fit before routing. |

Plans stay in the conversation unless you ask to save them. The agent can save your overview in `PCB_PROJECT_CONTEXT.md` or design criteria in `PCB_DESIGN_CONSTRAINTS.md` in your project folder. Check for confidential details before sharing either file. Later, ask “Where were we?” A session with access to the matching records can pick up from there. Earlier safety concerns stay visible until resolved. Each review needs evidence for the current revision.

## Ask a layout question

Describe the choice you're facing and what's getting in the way.

> There's no room for a bypass capacitor next to the microcontroller's power pin. I can put it directly under the pin on the back of the board, or about 5 mm away on the same side. What do you need to know about my stackup to compare the two options?

On a board with power and ground planes, [DCP-11](pcb-design-guidelines/references/decoupling-and-loop-inductance.md#board-side-and-plane-pair-for-capacitors) looks at how far the vias travel to reach those planes. If the planes sit close together near the microcontroller side, moving the capacitor a little farther out on that side can keep the vias short.

## Review a board

Name the board and revision. To check distances, attach a design rule check (DRC) report or layout export from that revision with layers and units. A screenshot can help locate a problem, but it can't establish a distance.

> Review the copper setback on every layer of the Rev C controller board. I've attached the DRC report, routed outline and fab limits. Flag any exceptions and tell me what to recheck.

Suppose the report shows an L1 pour 850 µm (0.85 mm) from an ordinary routed edge. With no agreed reduction, that **fails** the [CLR-16 default of 1 mm](pcb-design-guidelines/references/clearance-creepage-and-spacing.md#copper-to-board-edge-and-cut-lines). Pull the pour back and rerun DRC. If the report only covers L1, the other layers remain **unverified**.

## Review limits

Every review is advisory and reports `release_ready: false`. Only qualified engineers can authorize release. Ask for a copyable review report to keep the findings separate from your planning files.

For mains or isolation barriers, the skill checks clearance through air and creepage along the surface separately. Reserve space for any required isolation barrier before settling the board outline or placing parts. The skill includes no voltage-spacing tables. Use the applicable safety standard for both limits. See [coverage gaps](pcb-design-guidelines/SKILL.md#coverage-gaps) for other checks that need an external specification or supplier data.
