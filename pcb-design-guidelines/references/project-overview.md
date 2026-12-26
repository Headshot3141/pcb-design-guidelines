# PCB project overview

Use this optional interview to help the user choose a starting point. An overview alone has no review verdict. If the user only wants to see the template, show the questions and stop. For a save request, go directly to [saving](#save-or-update-on-request).

## Run the interview

- Briefly summarize what is already known about this board from the conversation and authorized inputs. Send the remaining questions together in the groups below. Accept free text in any order. Follow requests for the full list or one question at a time.
- For updates, incorporate the stated changes and ask only about consequential unknowns introduced by the change. Do not restart the interview.
- Use **at most 15 questions total** across all turns. After the initial questions, ask up to three clarifications in one batch only if answers could change topic selection or resolve a safety issue. Examples in the prompts are optional. Do not turn them into separate questions.
- Accept partial answers. Never repeat skipped questions. While the user is still answering, a newly disclosed hazard may warrant one of the three follow-ups. Keep skipped, unknown, undecided and user-reported “N/A” distinct. None rules out a check.
- **“Skip the rest” or any request to end the interview stops all questions immediately**, including safety follow-ups. Summarize what is known, flag open risks and withhold advice that depends on missing details. Do not ask for confirmation.

## Questions

> Short answers are fine. Reply in your own words or by number. Estimates are welcome. Skip anything you like, or say “unknown,” “undecided,” or “N/A.”

### The board and its purpose

1. What does this board do in the product? Include its name and revision if you know them.
2. How far along is the design? You can mention any schematic, layout, stackup, design rule check report or prototype you already have.
3. What kind of board are you designing? Useful details include rigid, flex, rigid-flex, HDI, size, layers, stackup and copper weight.
4. Does the design involve mains, hazardous voltages or circuits that must stay electrically isolated?

### Power, components and signals

5. How is the board powered and what does it drive? Useful details include normal and maximum voltages, steady and peak currents, converters and motor loads.
6. Which components or modules shape the layout? Mention any fine-pitch packages, BGAs or parts that run hot.
7. Which interfaces, clocks or fast signals matter? Flag any that leave the board through cables or connectors. Add data rates, edge times or impedance targets if known.
8. Which circuits are sensitive to noise or interference? Examples include sensors, precision analog inputs and radios.

### Operating conditions and constraints

9. Where will the board operate? Mention any heat, cooling, moisture, vibration or other environmental concerns.
10. What physical constraints affect the layout? Examples include bends, enclosure space, connector locations, mounting points and height limits.
11. What fabrication, assembly or test constraints do you know about? Supplier limits, production volume and cost targets can help.
12. What matters most for this project? Include any standards, reliability goals, known concerns or decisions you want help with first.

## Return a short overview

Use the [topic index](../SKILL.md#topic-index) and [coverage gaps](../SKILL.md#coverage-gaps). Save rule lookups and engineering limits for a specific guidance or review request. Aim for one screen and skip any confirmation round.

- **Board and goal.** Summarize the board, revision if known, stage, main concern and constraints. Distinguish estimates, assumptions and conflicting details from stated facts.
- **Safety.** Put clearance and creepage first for mains, hazardous voltage or isolation. Flag missing or conflicting safety details prominently. Never infer isolation requirements or safe spacing from nominal voltage alone. Follow the [safety instructions](../SKILL.md#pcb-design-guidelines) before giving technical advice.
- **Where to start.** Suggest one to three topics in plain language when there is enough context. Tie each to an answer. Mention later work only when useful. Reconsider priorities for each new task and cover every requested review area.
- **Gaps and next step.** Name consequential unknowns, limited or absent guidance and the documents needed. End with one useful next step.

For example, a motor controller described as “48 V, 15 A, CAN FD” leaves the maximum bus voltage during regeneration, isolation and the current path unresolved. Record unanswered details as open gaps without asking again. Trace sizing for steady DC cannot size switched motor phases. Motor guidance is limited and CAN FD rules are absent. Point to the driver and transceiver guides and the governing interface specification.

## Save or update on request

Keep answers in the conversation by default. On an explicit request to write the file, use the existing overview. If none exists, save the known facts and gaps and offer the questionnaire without starting it. If there are no board details at all, explain what is missing and offer the questionnaire instead of writing an empty file.

Name the destination and create or update `PCB_PROJECT_CONTEXT.md` in the user's project root. Preserve unrelated text and other boards. Keep project data out of the installed skill. Do not commit automatically. Flag the risk of sharing confidential details in a shared project.

Include the board name and revision if known, date updated, design stage, goals, stated constraints, estimates and open questions. Label suggested topics as provisional. If writing is unavailable, provide copyable Markdown. Future sessions need access to the file to [reuse it](../SKILL.md#use-existing-project-context).
