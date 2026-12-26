# PCB design planning

Use the section that answers the request. Work from the user's goal, matching project information and authorized inputs. Follow the [conversation and safety guidance](../SKILL.md#guide-the-user) throughout. The tables guide your work. Show only what helps with the current decision, expanding important conditions, conflicts and risks immediately. Cite the relevant [technical rules](../SKILL.md#topic-index) and explain how to check recommendations.

## Review preparation

For “What files do you need?” or “What can you check with these?”, **inspect what is available first**. Say what can start, where the evidence runs out and why. Give no verdicts or counts. If asked to assess the actual design or package, [review it directly](../SKILL.md#review-a-board-or-package).

1. For each relevant input check presence, readability, board, revision and coverage of the requested criterion. Inspect contents and embedded data. Distinguish a filename or reported export from evidence you could inspect. Set aside stale reports for the current check.
2. Use the smallest sufficient set. For geometry use a matching design rule check (DRC) report with settings or a suitable source export with layers and units. Check scope, exclusions, finished outline or cut lines where relevant and coverage on every affected layer, including planes. Verify scale, origin, orientation and coordinate conversions against a known dimension where relevant. If the export suffices, say which checks can start. Stop before judging the board unless a review was requested. Never request a duplicate report or ask the user to certify an export.
3. If blocked, name the one item that would help most and where it might be. Accept a folder pointer or existing export. If the user wants help finding a report, use their known design tool or ask which they use and walk them through it. Avoid guessing menu paths. If unavailable, explain the remaining possibilities and stop asking. A screenshot can locate a concern but cannot establish a measurement.

| Goal | Start with | Check for gaps that matter |
| --- | --- | --- |
| Placement | Part locations, outline, fixed positions | Part dimensions, keepouts, fit tolerances and assembly access |
| Trace or via current | Load profile, layer, copper construction, geometry | Finished dimensions, plating, ambient temperature, allowed rise and a model valid for the load |
| Signal integrity | Layer arrangement, connections, signal transition times and reference layers | Route geometry, impedance and timing targets, tolerances, device and interface specifications |
| Isolation | Circuits involved, working voltages, insulation purpose and applicable standard | Separately sourced air and surface limits and matching geometry for both paths |
| Thermal | Power loss, ambient temperature, cooling and heat path | Package data, copper and via construction, limits and relevant measurements |
| Fabrication, assembly or test | Recipient, revision and contents list | Applicable outputs, accepted formats, supplier requirements and supporting checks |

For packages, map [RLS-01, recipient requirements](fab-assembly-release-and-reviews.md#what-each-receiver-needs) to files or embedded equivalents. For example, locate the CAD nets in an accepted ODB++ or IPC-2581 package. Check that they survive import and match the released design, and distinguish them from independent extraction from copper and drills (RLS-12 and RLS-13). A partial upload cannot establish a complete-package omission. In a review distinguish missing evidence from a required item demonstrably absent from the full inventory.

**Example when the finished outline is missing**

> I can identify the Rev C copper layers. The report covers Rev B, so it can't tell us the Rev C edge distance. Is there an “Outline” or “Edge.Cuts” file alongside the Rev C layers? I can use it to locate the finished edge.

If the user has only the screenshot and those layers, finish with “The image shows where to look. I'll leave the distance open because the finished edge isn't defined in the files I can measure.”

## Project design constraints

Start with what can be set now and what must wait. For example, “I can group connections that need the same layout rules. These groups are called net classes. We can leave the board shop's limits open until you've picked one.” Draft from available information. Leave CAD files unchanged.

**Safety first.** For mains, hazardous voltage, isolation or safety and arcing concerns, start with [CLR-01, path measurement](clearance-creepage-and-spacing.md#measuring-clearance-and-creepage) and [CLR-04, voltage spacing](clearance-creepage-and-spacing.md#spacing-required-by-voltage). Include applicable pairs within a class as well as between classes, and hazardous conductors to the outside of the enclosure. For each target track two separate minima and checks.

- **Clearance** is the shortest distance through air. Measure between the closest applicable points.
- **Creepage** follows insulating surfaces, including around parts, through connectors and along the board. Measure the shortest applicable surface path separately. Same-layer spacing alone cannot establish both.

For a 230 VAC barrier without limits, leave both unresolved. Never derive them from nominal voltage, a CAD default, mechanical setback or process minimum. Look for IPC-2221 and the applicable product safety standard under actual operating conditions.

Also capture these constraints wherever they apply, even if the user only wants net classes.

- **Isolation barrier.** Reserve a copper-free gap on every layer. Identify permitted crossings and check that no chassis connection bridges the gap. At most one side may have a circuit ground bond to the chassis, never the mains side. Account separately for protective earth and permitted filter connections (CLR-07 and CLR-08).
- **Insulation between layers.** Where layers at very different voltages face each other, record the required minimum insulation thickness separately. Compare it with the minimum pressed thickness between copper peaks. Track the glass plies as construction details. Ply count alone cannot establish the limit (CLR-10). For safety testing, verify written agency spacing and insulation requirements before placement (CLR-05).

Offer a short note for a qualified product safety engineer when helpful.

> Please identify the circuits that must stay isolated, permitted crossings and chassis connections. For each applicable pair, document the minimum distances through air and along surfaces and any required insulation thickness between layers. Include maximum working voltage, environment, altitude, insulation assumptions and the standard, edition and table used.

### Draft the criteria

Use [SET-11, net class table](layout-setup-and-routing-strategy.md#technology-table-for-net-class-rules). Group by shared requirements, account for every net and retain individual exceptions, timing and pin order. Use exported settings to identify coverage gaps and setup conflicts. To judge whether an actual design meets the criteria, follow the [review procedure](../SKILL.md#review-a-board-or-package). Keep placement-dependent limits open until locations are known.

For each criterion retain these fields, sharing common details once. Give a compact summary by default. Include the detail in a requested handoff or [explicit save](../SKILL.md#save-only-on-request).

| Field | What to capture |
| --- | --- |
| Target | Board and revision, constraint, affected net, class, pair, layer, component or region |
| Criterion | Operator, value and units, target and tolerance, or qualitative requirement |
| Kind | Engineering requirement, absolute supplier capability, standard-cost process limit, routing default or user preference |
| Source | Rule ID or document title, revision or date and exact page, table or row where available |
| Conditions | Construction, process, load, temperature, exceptions and dependencies |
| State | Proposed for a candidate, confirmed for a criterion supported in this scope, unresolved for missing support or conflicting for incompatible sources. Explain why. Confirmation says nothing about board compliance. |
| Verification | Specific export, calculation, drawing, report or inspection and what to compare |

### Resolve only what the sources support

- **Fabrication.** Under [SET-06, CAD rules](layout-setup-and-routing-strategy.md#cad-design-rules-matched-to-the-fab), distinguish the shop's absolute capability, the minimum it builds at standard cost and the chosen routing width. Compare checked minima with the applicable standard-cost process sheet and document exceptions. Without a shop, leave supplier limits open. Four layers alone do not justify [SET-07 defaults](layout-setup-and-routing-strategy.md#default-trace-widths-spacing-and-via-drill). Offer them provisionally only when foil, plating, continuous signal return, load, temperature rise, drill geometry and other rule conditions permit. Check for overriding impedance, spacing, escape and current requirements. “1 oz” alone leaves base foil versus finished copper open. Check the layer specification.
- **Edges.** Identify the process on each edge. Apply [CLR-16, copper setback](clearance-creepage-and-spacing.md#copper-to-board-edge-and-cut-lines) on every copper layer including planes and pours. Check documented exceptions and fabricator and assembler agreement. For ordinary routed edges propose ≥ 1 mm to the finished edge and strictly greater than routing tolerance. Check the separate rows for breakaway tabs and perforations. These distances address mechanical damage only.
- **V-score.** From the score line use ≥ 1 mm by default, or ≥ 20 mil only under space pressure with agreement. Never use the 10 mil routed-edge option. Exceed routing tolerance and also keep both outer layers outside the groove by the shop's confirmed margin. Under [PNL-14, groove width](panelization-and-board-outline.md#v-groove-width-and-copper-pullback), calculate worst permitted unrounded half-width plus margin using thickness, remaining web, confirmed full angle and actual blade geometry. Check the panel drawing and copper layers. Leave unconfirmed dimensions, tolerances, margin and supplier approval open. Check overhang and cutter access under PNL-15.
- **Conflict.** If a width needed for impedance is below the process minimum, show both values, units, sources and applicable layer and construction. Explain that widening the line may change impedance. Keep both requirements visible and the choice unresolved. Check a revised stackup or confirmed alternative process against both, including tolerances, before selecting a width ([IMP-14, impractical widths](impedance-control.md#when-the-calculated-width-is-impractical), IMP-06 and SET-06). Never silently take the larger value or overwrite a requirement.

## Project roadmap

Lead with the decision that matters now. Give the current stage, a manageable action and what it resolves. Keep prerequisites and later checks short. For work already routed, flag missing inputs that could force rework and continue from the current stage. Never restart at project definition by default.

Use [SET-01 and SET-02, layout order and inputs](layout-setup-and-routing-strategy.md#order-of-the-layout-work) and [RVW-01, review timing](design-reviews-and-checklists.md#which-reviews-to-hold-and-when). Consult specialist rules for specific decisions as they arise. Suggested overview topics are starting points only.

**Before agreeing the outline or placing parts**, account for any required [isolation barrier under PLC-07](placement-and-floorplanning.md#isolation-barrier-on-the-floorplan). For hazardous voltage or safety isolation, the floorplan must show the barrier with space for both required distances. Check both faces, pads, hardware and permitted crossings (CLR-04, CLR-07 and CLR-08). For safety testing, verify written agency spacing and insulation requirements before placement (CLR-05). Where layers face significantly different voltages, check minimum pressed insulation thickness against the safety requirement (CLR-10). While these inputs are missing, keep affected decisions open. Rough functional grouping can continue.

| Stage | Work to account for | Result |
| --- | --- | --- |
| Define the project | Identify purpose, connections, operating conditions, isolation, physical limits and missing specifications | Short brief with open risks |
| Before placement | Check schematic readiness and electrical checks. Reserve required isolation barriers first. Map current paths and return planes before settling the stackup. Identify fixed connectors, outline, keepouts, fabrication rules and initial net classes. | Proposed layer arrangement, placement constraints and initial rules with gaps marked |
| Placement | Reserve functional areas and plan around fixed parts. Account for power, decoupling, heat paths and test access. | Placement ready for electrical, mechanical and assembly review |
| Before routing | Review placement, then settle connection order and limits that depend on part locations | Placement findings and routing constraints |
| Routing and layout review | Plan critical connections with their returns. Check power, signals, thermal paths, fabrication, assembly and test access. Include DRC and peer review. | Layout evidence, corrections and outstanding checks |
| Release preparation | Resolve open issues before ordering. Plan exports after the final change and independent checks of each recipient's actual outputs. | Matching fabrication, assembly and test data for human review |

**When the user just wants a starting point**, make a rough requirement useful and stop. For “USB has to line up with the opening on the left,” record that constraint in the plan.

> Reserve the left opening for the USB port first. The case fixes where the plug has to go, so plan the other parts around it. The exact position can stay open until we check the connector against the case dimensions and keepouts (PLC-01, [placement order](placement-and-floorplanning.md#placement-order)).

**Motor example.** For “48 V, 15 A, CAN FD” with isolation skipped, start with CLR-01 and CLR-04. Flag unknown isolation and maximum voltage during regeneration. Hold dependent outline, stackup, placement, grounding, spacing and routing decisions. Map the supply and motor paths and their possible returns from the schematic, leaving uncertain connections open. Check available specifications for which path and operating conditions the rating covers.

If it would change the next step and hasn't been skipped, “Where did you see ‘15 A’?” may locate a useful label. If the user cannot recall, leave the rating unassigned and continue with separate input and motor checks. Never use [steady DC sizing](trace-sizing-and-current-capacity.md) for switched phases. Flag [coverage gaps](../SKILL.md#coverage-gaps) for motors, gate drives, MOSFET stages, converter hot loops and CAN FD. Identify the relevant driver and transceiver guides and governing interface specification for later decisions.

## What should I do next

Give **one action and why**. Mention alternatives only if they change the choice. Skip the stage table. For example, after placement and before routing, “Review placement now. Check connector fit against the case drawing and assembly access with the layout before drawing traces. Moving a connector afterward could mean rerouting those traces (RVW-01, placement review).”
