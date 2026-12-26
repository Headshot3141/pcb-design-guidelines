# PCB project overview

Help the user describe the project and find a starting point. An overview is optional and gives no review verdict. If asked only for the template, show [the questions](#questions) and stop. For a save request, go directly to [saving](#save-or-update-on-request).

## Run the interview

Follow [Guide the user](../SKILL.md#guide-the-user). Draft a short description first from what the user said and what you can extract from matching records and authorized files. If all you know is that they want to make a board, start with its purpose.

- Draw from the questions below only where an answer would change the next step. Skip what you already know. Ask one small everyday question at a time by default, explain why, and accept partial answers in any order. Show the full list together only on request.
- Update the draft after each answer. As soon as you can give a useful starting point, do so and stop prompting. A change to the project updates the relevant details without restarting the interview.
- Use **at most 15 questions total** across the overview, including **at most three clarifications** within that total. Count file requests too. Examples are optional cues. Never turn the list into a sequence to finish.
- Preserve unknown, undecided, skipped and user-reported “N/A” separately. Never pursue a skip. “Skip the rest” ends every prompt including safety questions and requests for documents. Summarize known facts and risks without confirmation. Withhold advice that depends on open safety issues. Stop altogether if requested.

## Questions

> Answer in your own words, in any order. A rough idea or sketch is welcome. Technical details are optional. Skip anything, or say “unknown,” “undecided” or “N/A.”

### The board and its purpose

1. What would you like the board to do?
2. What do you have so far? A sketch, a circuit diagram or an early board all count.
3. What does the board need to fit into?
4. Will it connect to wall power, carry dangerous voltages or have parts that must stay electrically separate?

### Power, parts and connections

5. What powers the board and what will it run?
6. Are there any parts you already know you want to use?
7. What needs to plug in or communicate with it?
8. Is anything especially sensitive to interference, like a sensor or radio?

### Where it will be used and built

9. What will it be like where the board runs? Heat, moisture or vibration can matter.
10. Does anything need to sit in a particular spot, like a port or a mounting hole?
11. What do you already know about how the board will be made or tested?
12. What would you most like help deciding first?

## Notes for the agent

Read available labels and files for the board name, revision, stage, dimensions, bends, layer arrangement, copper weight, process, supplier, volume and cost constraints. Look for voltage range, loads, heat sources, sensitive circuits, edge times, impedance targets and applicable standards when they matter. These details are optional for the user. Never hand them this list as homework.

## Return a short overview

Lead with any safety issues. Follow [clearance and creepage](clearance-creepage-and-spacing.md) first for mains, hazardous voltage or isolation. Never infer isolation needs or safe spacing from nominal voltage. Otherwise start with the board's purpose, stage and priorities. Distinguish reported facts from estimates, assumptions, conflicts and open questions.

Use the [topic index](../SKILL.md#topic-index) and [coverage gaps](../SKILL.md#coverage-gaps) to suggest one to three useful topics when possible. Explain each in the user's terms, name consequential gaps and needed sources and end with one next step. Reconsider priorities for new tasks. Look up specific rules when giving technical advice and cover all requested areas in a review.

**Example**

> **User** — I'm new to layout. I'm making a temperature logger.
>
> **Agent** — The first decision is where the sensor needs to sit. What do you want to measure the temperature of?
>
> **User** — The air outside the box. I haven't picked a sensor.
>
> **Agent** — The logger needs to measure outside air. Start by reserving a place for the sensor to reach that air. An opening could keep everything on one board. A cable gives you more freedom to keep the sensor away from heat inside the box. We can leave the part number open.

## Save or update on request

Follow the [shared save safeguards](../SKILL.md#save-only-on-request). For an explicit overview save use `PCB_PROJECT_CONTEXT.md`. Include board, revision if known, update date, stage, goals, reported facts, estimates, open questions and skips. Mark suggested topics provisional. Reference separately recorded design criteria instead of copying them. If there are no board details, explain what's missing and leave the file unwritten. Future sessions need access to [reuse the record](../SKILL.md#use-existing-project-context).
