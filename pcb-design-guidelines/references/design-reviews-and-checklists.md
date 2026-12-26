# Design Reviews and Checklists

## When to Read This

- You plan the reviews of a board.
- You review a schematic, parts list, layout or output files.
- You must decide how to connect an unused pin.
- You run ERC, DRC or a fab's checking tool, or judge its report.
- Someone defends a layout feature with a data sheet, development board or "it worked last time".
- A design changes after the data have gone to the fab.

Terms: **ERC** = electrical rule check of the schematic. **DRC** = design rule check of the layout. **PDR** and **CDR** = preliminary and critical design review. **DFM** and **DFA** = design for manufacture of the bare board, and for assembly.

Where to start:
- Planning reviews: RVW-01, RVW-02, RVW-21.
- Schematic ready: RVW-07 to RVW-14.
- Layout finished: RVW-15 to RVW-20, RVW-22 and RVW-24, then RVW-25 to RVW-27.
- Changes after release: RVW-06, RVW-28, RVW-29.
- Assessing review comments: RVW-30, RVW-31, RVW-34.

## Core Rules & Quantitative Guidelines

<!-- rule: RVW-01 -->
### Which Reviews to Hold, and When
- **Action**: Close each review before starting the next, except for the combinations below. Hold at least PDR and CDR formally.
- **Conditions**: The earlier an error is found, the less it costs. A flaw in the schematic spreads into the layout. Spend more review effort on a design on which lives depend.
- **Exceptions / Trade-offs**: Default to separate schematic review before layout to catch errors early. Combining with PDR closes both together. Combining with CDR waives only pre-layout review closure. Keep schematic completion, ERC and RVW-08 checks before layout. Correct and recheck affected work before closing CDR. Other steps stay in order.
- **How to Check**: For each row the project file holds a date, the names, and the list of findings with their state (RVW-04). The CDR is dated before the orders for fab and expensive parts.

| Step | When | Who | Main questions |
| :--- | :--- | :--- | :--- |
| PDR | The plan of record is drafted and the direction can still change | Project team | Do the functions meet the goals, and are the goals right? Which parts and features are risky, and what is the plan for each? Can critical parts be bought (RVW-13)? Technology against cost: [fabrication-cost-and-yield.md](./fabrication-cost-and-yield.md) |
| Schematic review | All parts connected and ERC clean before layout. Review separately or with PDR or CDR | Author, then a second person | RVW-07 to RVW-13; for several boards RVW-14 |
| Placement review | Placement is final, routing has not begun | Electrical and mechanical engineer, then the assembler | Release checks in [placement-and-floorplanning.md](./placement-and-floorplanning.md); RVW-23 |
| Layout review | Routing is complete | DRC, then the author, then a peer | RVW-16 to RVW-19 |
| CDR | Layout is reviewed and corrected; fab and major parts are not ordered | Team and whoever pays for the board | Open findings, cost, risk |
| File check | Files are exported after the last change | Someone who did not draw the layout | RVW-25 to RVW-27 |

<!-- rule: RVW-02 -->
### How to Run a Review
- **Action**: Give the whole design to each reviewer. Let them work alone and keep their findings to themselves until the meeting. Freeze the design from the day it is handed out until the meeting is over.
- **Limit / Target** (rule of thumb): At least one or two days between handing out the design and the meeting.
- **Conditions**: Take reviewers from several fields: other electrical engineers, production, mechanical and test engineers, assemblers. Have them work through a printout in a quiet place, with the data sheet of every part. Use the CAD tool for what paper shows badly.
- **Exceptions / Trade-offs**:
  - Do not divide the design among the reviewers. Overlap is what finds errors.
  - A review is not a design committee. One design lead decides every finding and gives the reason.
  - Talk to fab and assembler before this review, not after it (RVW-21).
- **How to Check**: Each reviewer hands in a list before the meeting. The file dates show no change to the design during the freeze.

<!-- rule: RVW-03 -->
### Review Against All Goals, Not Only Function
- **Action**: Ask at each review whether the design also serves the goals in the table. Add a scored report card with the points that drive the price.
- **Limit / Target** (measured example): At one large company average assembly scores rose from about 50 to about 75 within two years after a report card was introduced (higher is easier to build).
- **Conditions**: Correct connections and good performance do not prevent a respin caused by fabrication, assembly or test.
- **Exceptions / Trade-offs**: Compare scores only within one scoring system. Scoring methods are in [dfa-and-assembly.md](./dfa-and-assembly.md) and [fabrication-cost-and-yield.md](./fabrication-cost-and-yield.md).
- **How to Check**: The review record has an answer for each row, with a name.

| Goal | Where the detail is |
| :--- | :--- |
| Connectivity | RVW-07, RVW-15 |
| Performance: signals, power, EMC | [critical-length-reflections-and-noise.md](./critical-length-reflections-and-noise.md), [power-integrity-and-pdn.md](./power-integrity-and-pdn.md), [emc-emi-and-esd.md](./emc-emi-and-esd.md) |
| Manufacture of the bare board | [dfm-and-fabrication.md](./dfm-and-fabrication.md) |
| Assembly | [dfa-and-assembly.md](./dfa-and-assembly.md) |
| Bring-up, debugging and repair | [prototype-bring-up-and-rework.md](./prototype-bring-up-and-rework.md) |
| Production test | [dft-and-bringup.md](./dft-and-bringup.md) |
| Reliability | [reliability-and-dfr.md](./reliability-and-dfr.md) |
| Quality | [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md) |
| The user | Can the product be used wrongly, connected backward or misread? |

<!-- rule: RVW-04 -->
### Hard and Soft Errors
- **Action**: Sort each finding. A hard error makes the product fail: fix it before release. A soft error adds noise, assembly time or risk, but the board still works: fix it too if there is time, or release it knowingly and correct it in the next version.
- **Limit / Target** (rule of thumb): A new board, back and assembled, can delay a product by 5 to 10 days.
- **Conditions**: Some hard errors can be repaired by a trace cut and a wire. A new part or layout needs a new board, which can bring new problems. Getting a prototype back sooner can be worth the risk of a soft error.
- **Exceptions / Trade-offs**: "Soft" depends on the board. A missing pin 1 mark is soft only while someone watches how the part is placed. A small gap is hard if it can short. A fault in a safety distance or an approval requirement is never soft, even if the board runs: see [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md) and [emc-emi-and-esd.md](./emc-emi-and-esd.md).
- **How to Check**: No hard error is open at release. Each soft error left has a reason, a name and an entry in the list for the next version.

| Hard | Soft |
| :--- | :--- |
| Wrong footprint | No pin 1 mark |
| Enable pin tied to the wrong level | No layout file name on the board |
| RX connected to RX | Vague names at test points |
| 22 kΩ fitted where a 22 Ω termination belongs (probably) | |
| 3 mil (0.076 mm) gap between trace and pad, if it ends in a short | |

<!-- rule: RVW-05 -->
### Input List, Output List and Your Own Error List
- **Action**: Keep three lists for every project: inputs before design starts (all mechanical, electrical, organizational and test criteria), outputs needed to finish, and errors you or others have made. Add each new error, hard or soft, to the third list.
- **Conditions**: Search for errors in three ways: look for what stands out, for errors made before, and for the items of a checklist.
- **Exceptions / Trade-offs**: The checklists in this file are a start and not complete. The inputs of a layout are in [layout-setup-and-routing-strategy.md](./layout-setup-and-routing-strategy.md).
- **How to Check**: The input list is filled in before placement, the output list before release. The error list has entries from the last project.

<!-- rule: RVW-06 -->
### Side Effects of a Late Change
- **Action**: Before you accept a change that a review asks for, look up what else it affects. Use the design and performance trade-off checklist in IPC-2221.
- **Limit / Target** (standard value): For each feature the IPC-2221 checklist names the affected parameter, and whether it rises or falls when the feature is increased. Confirm against the current revision.
- **Conditions**: Example: a change in the dielectric thickness to ground also changes crosstalk.
- **How to Check**: Each accepted change has a note naming the parameters it affects, and the checks that were repeated.

<!-- rule: RVW-07 -->
### ERC Before Anyone Reviews the Schematic
- **Action**: Run the ERC first. Correct each message, or mark the pin or net as intended. Know which grid is active while drawing, and use the ERC to confirm that wires are joined to pins and do not only look joined.
- **Limit / Target** (rule of thumb): Zero errors and zero warnings.
- **Conditions**: The ERC finds unconnected pins, unused I/O, two nets joined, nets with a single pin, and unterminated signals. A wire off the grid by an amount too small to see is an open circuit that goes into the netlist.
- **Exceptions / Trade-offs**: A message may stay if you can explain why it is acceptable and why you did not fix it. What the ERC cannot see is in RVW-33.
- **How to Check**: Run the ERC again after the last change. The report is empty, or each line has a written reason. Each marker at an unused pin agrees with RVW-09.

<!-- rule: RVW-08 -->
### Schematic and Parts List Checklist
- **Action**: Before layout, the author and a second reviewer check every table row against each part's data sheet; take questions on special notes or nonstandard items to their owner.
- **Conditions**: Use each manufacturer's latest data sheet; recheck before releasing output files.
- **Exceptions / Trade-offs**: Data sheet values win over the usual values in the linked files.
- **How to Check**: Two reviewers ticked each row (or marked N/A). For paired nets, read both data sheets for what each pin does, not only its name (some parts name pins by what they connect to), and trace on the netlist, not the drawing.

| Area | Questions | Detail |
| :--- | :--- | :--- |
| Supply voltage | Does each part run at its rail's voltage? | [power-integrity-and-pdn.md](./power-integrity-and-pdn.md) |
| Supply power | Is the worst-case total below the supply's limit, with margin, after drops in diodes and linear regulators? | Same |
| Battery | Does everything still work at the specified lowest battery voltage, regulator dropout included? | - |
| Logic levels | Does the driver reach each receiver's input threshold (3.3 V output into a 5 V part)? Does it stay below the receiver's highest allowed input voltage (5 V output into a 3.3 V part)? | RVW-11 |
| Paired nets | Each transmitter to a receiver (usually TX to RX), D+ to D+, D− to D−, SDA to SDA, SCL to SCL? | [prototype-bring-up-and-rework.md](./prototype-bring-up-and-rework.md) |
| Pull resistors | Required pulls on open-collector and open-drain signals? Pull-ups on both I2C lines? | Unused outputs per data sheet and RVW-09 |
| Default levels | Does each chip select, enable and reset pin rest at the level the data sheet asks for? | RVW-10 |
| Pins | Is every pin connected or marked? Can ESD set an open input to some value? | RVW-09, [emc-emi-and-esd.md](./emc-emi-and-esd.md) |
| Pin functions | Do ADC, timer, UART and interrupt signals sit on pins that support them? | - |
| Protection | Are inductive and piezoelectric loads clamped? Reverse polarity at the supply and at polarized capacitors? Overcurrent on the 5 V rail of a USB host? | Clamps: [emc-emi-and-esd.md](./emc-emi-and-esd.md). Reverse polarity: [connectors-press-fit-and-hardware.md](./connectors-press-fit-and-hardware.md), at capacitors [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md). Overcurrent: [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md) |
| Order in time | Is any arrival order of signals and any power-up order safe? "Power good" outputs can hold the next stage back | - |
| Contacts | Are switches, buttons and potentiometers debounced, in hardware or software? | - |
| Fast and RF lines | Is the termination decided for each? | [transmission-lines-and-terminations.md](./transmission-lines-and-terminations.md) |
| Radio | Is there a link budget with margin? | - |
| Analog outputs | Is the load within what the amplifier can drive? | RVW-12 |
| Decoupling | Are capacitors drawn beside their IC, covering each supply pin or following the specified set? Only for a many-supply-pin BGA with a power plane, is any alternative count justified by impedance checks per rail? | [decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md) (DCP-06, DCP-07) |
| Crystal | Do the load capacitors follow the data sheet? | [placement-and-floorplanning.md](./placement-and-floorplanning.md) |
| Bring-up | LEDs on the important rails, with the right polarity and resistor? Isolation jumpers? Test points for the probe you will use? | [prototype-bring-up-and-rework.md](./prototype-bring-up-and-rework.md) |
| Footprints | Does every part have one, compared with the data sheet pin by pin? | [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md) |
| Parts list | Is the listed part the one in the data sheet? Can rare values be merged? In stock? | RVW-13, [dfa-and-assembly.md](./dfa-and-assembly.md) |
| Readability | Can others follow it? Important nets named, related parts together, layout notes written, a designator on every part, few libraries, all saved with the project? | [layout-setup-and-routing-strategy.md](./layout-setup-and-routing-strategy.md) |

<!-- rule: RVW-09 -->
### Unused Pins by Pin Type
- **Action**: Follow the data sheet, then the most specific pin row. Add applicable test access wherever allowed. A test point cannot replace a required electrical connection.
- **Limit / Target** (rule of thumb): 100 Ω for preset and clear pins.
- **Conditions**: An open input picks up noise and can be set by ESD. A pin with high impedance also lets more noise out of the chip. A grounded pin can shorten the return path of its neighbors.
- **Exceptions / Trade-offs**:
  - The sources differ because they mean different pins. Grounding directly is advice for the I/O pins of a microcontroller. The resistor is advice for preset and clear pins, so that a tester can still drive them.
  - Conflict on one pin: an input wired straight to ground may not fit the ready-made test of that IC, and test coverage falls. Default: keep the direct connection for noise. Use a resistor and a test point only where the test engineer names the pin.
  - Never ground an output on your own judgment. If it drives high, it is shorted.
  - The resistor on preset and clear pins serves only the tester. Default: fit it on every board. A direct connection is acceptable if the board will never see in-circuit test and the data sheet allows it.
  - Ground is right only if it is a safe level for that input. A grounded active-low input is active.
- **How to Check**: Export all pins without a net and all pins tied straight to a rail. For each one write down the data sheet's statement, the row used and the level it gives. An open pin has a data sheet statement that it may stay open, and an ERC marker. On boards with in-circuit test the test engineer has seen the list, and each resistor fitted for the tester has a test point on its pin side.

| Unused pin | Connect it |
| :--- | :--- |
| Data sheet instruction, including no-connect | Follow it first. Check test access separately |
| I/O pin of a microcontroller | If the data sheet allows it: set as input, wire directly to the microcontroller's ground, enable the watchdog so that disturbed code cannot leave the pin driving high. Through a resistor only if the test engineer names the pin |
| Preset or clear pin of a logic part | Through 100 Ω to the rail that keeps it inactive. On boards with in-circuit test never directly, and with a test point on the pin side of the resistor: [dft-and-bringup.md](./dft-and-bringup.md) |
| Output enable | To the wanted level. On boards with in-circuit test through a resistor, with a test point in the same way |
| Other input | To ground if the data sheet allows it and the level is harmless. Otherwise to the level the data sheet names |
| Status output such as power good | Keep required connections. Add a test point where allowed, even if the data sheet permits leaving it open |
| Spare pin kept for an LED, header or option | Counts as used. Record its state when unpopulated. Floating requires data sheet permission |
| Other output | Open only if permitted. Ground only as instructed |

<!-- rule: RVW-10 -->
### Default Level of Chip Selects, Enables and Resets
- **Action**: On any bus, give each chip select its own external pull to the inactive level by default, unless the device specification requires otherwise. Check enable and reset levels against the data sheet.
- **Limit / Target** (typical values): Most SPI devices need a pull-up, because their chip select is active low.
- **Conditions**: Include dedicated single-device buses. Shared buses risk contention. External pulls work before firmware enables internal pulls.
- **Exceptions / Trade-offs**: If the right level of a reset or enable is not certain, provide both footprints and fit one: [prototype-bring-up-and-rework.md](./prototype-bring-up-and-rework.md).
- **How to Check**: Record active levels from the data sheet, resistors and levels during controller reset. Verify specified select defaults (normally inactive), correct enables and no unintended reset.

<!-- rule: RVW-11 -->
### Resistor Dividers as Level Shifters
- **Action**: Change logic levels with a resistor divider only on slow, one-way signals from the higher to the lower voltage. Use a level shifter for everything else, a bidirectional one where signals go both ways.
- **Conditions**: An enable line from 5 V to 3.3 V is a good case. A divider can only lower a voltage. The stray inductance and capacitance of its resistors damage fast edges.
- **How to Check**: List all nets between parts on different supply voltages. On each one the signal at the receiver reaches its thresholds and stays below its highest allowed input voltage, if need be through a level shifter. A net with a divider is also slow, one-way and stepping down.

<!-- rule: RVW-12 -->
### Capacitive Load on Amplifier Outputs
- **Action**: Add up all capacitance on each amplifier output and keep it below the largest load in the data sheet. Count long cables and the inputs of driven parts, not only capacitors.
- **Limit / Target** (physical limit): The amplifier oscillates at 100 percent small-signal overshoot. Oscillation gets likelier as the phase shift around the loop approaches 180°.
- **Conditions**: All amplifiers, not only RF parts.
- **How to Check**: Sum the load for each output. Read the overshoot at that load from the data sheet's curve of overshoot against load: it is low, and the load is below the stated maximum.

<!-- rule: RVW-13 -->
### Parts That Can Be Bought
- **Action**: Check stock for the whole parts list when the design starts, and again when the layout is complete. After the schematic review send the list to purchasing for a quote and to the assembler, who checks availability and whether the parts can be processed. Replace parts that are out of stock or at risk.
- **Conditions**: At the PDR ask for the delivery time of each critical part, and for another part or another source. An early list also brings long lead times and discontinued parts to light. A stock tool that reads a whole parts list shows several distributors at once.
- **Exceptions / Trade-offs**: A sudden extreme rise in price usually means that the last stock is being sold or the part is at the end of its life. Look for a replacement even if it can still be bought.
- **How to Check**: Two dated stock reports, one from each check. Every line has stock for the build, or a named replacement. Critical parts have an alternative or a recorded decision to do without.

<!-- rule: RVW-14 -->
### Netlist Check Across Several Boards
- **Action**: If a product has several boards that plug together, join their netlists into one and check it. Route no board, the backplane included, before this check is clean.
- **Conditions**: Wrong pins between boards cannot be repaired with wires at today's speeds. The boards have to be built again. In 2003 no layout tool did this check: plan a script, fed by netlists that show length and continuity.
- **Exceptions / Trade-offs**:
  - Several versions of a plug-in card: check the first in full, each later one against the wiring they share.
  - Cards that are finished after the backplane: make a partial design with every net that passes the backplane connectors, and check with that before you order the backplane.
- **How to Check**: After step 5 the error list is empty. After routing, each board's netlist equals its part of the master.

1. Check each board's own netlist, place its parts, and look at the rat's nest to see whether it can be routed.
2. Copy each netlist once for every time the board is used. Rename the nets to the backplane nets they mate with.
3. Join all lists. Look for nets with a single pin and pins in more than one net. Count the nets of each bus.
4. Follow each differential pair from end to end: + stays + through connectors and at the ICs. Check each power pin against its rail, and all ground pins.
5. Add the predicted X plus Y lengths and check nets with timing limits. Correct the single netlists and repeat until nothing is left.
6. Route. Compare netlist and lengths again.

<!-- rule: RVW-15 -->
### Schematic and Layout in Step
- **Action**: Make every change in the schematic, then update the layout and compare the two, both parts and connections. Do this after each change and once more before release.
- **Limit / Target** (rule of thumb): One designator, one part in the layout. No part in the layout that the schematic does not show.
- **Conditions**: Some tools let the two drift apart until you run an update.
- **Exceptions / Trade-offs**: Renumbering by position (FPT-31) and pin swaps (SET-32) may start in the layout. Annotate them back to the schematic at once, then compare.
- **How to Check**: The comparison report shows no difference in parts or nets, and it is newer than the last change of either file.

<!-- rule: RVW-16 -->
### DRC With the Fab's Rules
- **Action**: Run the full DRC on the finished layout before output, with the rules of the fab and site that will build the board. Load the fab's rule file, or build one from its published rules. Switch every rule on for the batch run and make sure that none is unassigned.
- **Limit / Target** (rule of thumb): Zero errors.
- **Conditions**: Rules set at the start do not prove the result: a tool fault or a manual override can leave violations. Look also at unconnected nets and pins, differential pairs, noisy nets beside others, spacing within one net, and anything special to this board.
- **Exceptions / Trade-offs**:
  - A violation may stay if its reason stands in the board file and, where it concerns the fab's or assembler's limits, they agree.
  - Some tools check only part of the rules, even in batch mode. A separate checking tool can find more.
  - The fab runs its own DRC with its own limits. It then asks you to correct the data or to allow the change. Its standard rules keep the cost down; from hundreds or thousands of boards on, special rules matter less.
  - How the rules are set, and why a supplied rule file may be incomplete, is in [layout-setup-and-routing-strategy.md](./layout-setup-and-routing-strategy.md).
- **How to Check**: The report is newer than the last change, polygons were refilled before it ran, it names the rule set, and the list of rules shows none switched off or unassigned. Every violation left has its reason.

<!-- rule: RVW-17 -->
### Layout Checklist by Eye
- **Action**: After the DRC, go through the table yourself, then have another person do it. Look at one routing layer at a time together with its reference plane only.
- **Conditions**: A layout that follows a wrong schematic exactly is still wrong, so compare pins with the data sheet or a proven reference design, not only with the netlist.
- **Exceptions / Trade-offs**: Common checklists contain no voltage spacing. Check safety distances, isolation barriers and chassis bonds separately, against the standards named in [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **How to Check**: Each row is ticked by two people. For the return path row, a marked plot exists for each signal layer.

| Area | Look for | Limits and exceptions |
| :--- | :--- | :--- |
| Connections | No open rat's nest line. Each trace really reaches its pad. Each IC pin agrees with the pin diagram | RVW-15 |
| Widths and vias | Default sizes, or a class with a reason | [layout-setup-and-routing-strategy.md](./layout-setup-and-routing-strategy.md) |
| Power traces | Wide enough for current and voltage drop | [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md) |
| Return path | Plane under every trace. No trace over a gap: the noise can trigger inputs falsely. Few, short cross-unders; straps over long gaps | [grounding-and-return-paths.md](./grounding-and-return-paths.md) |
| Ground | Two-layer board: a ground plane on the bottom. Short traces from pads to ground vias | Same |
| Copper pour | None on signal layers without an accepted purpose | Same |
| Decoupling | Close to the IC, low loop inductance | [decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md) |
| Thermal relief | At soldered pads and holes in large copper. None at vias away from pads, nor at pads and vias on the heat path of a hot part, such as thermal vias. No spokes cut off | [thermal-management.md](./thermal-management.md) |
| Bring-up parts | LEDs, switches, test points and isolation jumpers present, in a useful place, named by function or signal | [prototype-bring-up-and-rework.md](./prototype-bring-up-and-rework.md) |
| Silkscreen | Designators per FPT-30. Polarity visible beside fitted part. Pin 1 visible locally, otherwise on drawing and remote group, drawing alone with recorded reason if neither fits. Pad groups clear, text readable off pads, header pins named | [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md) (FPT-21) |
| Board identity | Board name, version or date code, your name or company | Same |
| Headers and connectors | Right footprint for the pin header or its socket. Direction and mate checked on a 1:1 print | Same |
| Fit | 3D check with the enclosure. Holes, heights, protruding leads | [placement-and-floorplanning.md](./placement-and-floorplanning.md) |

<!-- rule: RVW-18 -->
### Electrical Check After Routing
- **Action**: When routing is complete, compare each constrained net with the rules set before routing: width, layer, spacing, pin order, length. Repeat the timing check with the real lengths. Correct what fails.
- **Exceptions / Trade-offs**: The sources differ on simulation after routing. If the noise budget was closed before routing and the geometry meets the rules, a geometry check is enough. If not, simulate the nets concerned. Neither replaces the analysis before routing: [layout-setup-and-routing-strategy.md](./layout-setup-and-routing-strategy.md).
- **How to Check**: The constraint report shows no violation. For each net without a closed budget there is a simulation result with its limit.

<!-- rule: RVW-19 -->
### Automated Analysis for Board, Assembly and Test
- **Action**: If you, your fab or your assembler have an analysis tool, run the groups of the table on the output data before release. Get the limits for the first three rows from the fab, for the rest from the assembler and test house.
- **Conditions**: Values differ between factories. Without a tool, use the table as a list of questions. "Lead pad" is the pad area under a component lead.
- **How to Check**: The report names the limit set and its factory. Each violation is corrected, or accepted in writing by the factory.

| Group | What to check | Usual limits |
| :--- | :--- | :--- |
| Copper | Netlist against CAD, annular ring, plane gap, spoke count, unterminated lines, resist slivers, copper islands, teardrops, padstacks, keepouts | [dfm-and-fabrication.md](./dfm-and-fabrication.md), [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md) |
| Mask and silkscreen | Mask coverage, mask to via, openings and webs, solder shorts, silkscreen cut off at pads | [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md) |
| Drill | Drill optimization, registration features | [dfm-and-fabrication.md](./dfm-and-fabrication.md), drill sizes in [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md) |
| Fiducials | Present, global and local, uniform shape. Distance to copper, holes, similar pads, mask, paste, silkscreen, routed edge and conveyed edge. Not too close together or too far apart. Not covered by a part. Local ones for fine-pitch parts | [panelization-and-board-outline.md](./panelization-and-board-outline.md) |
| Part data | Height, pitch, rotation, length, board thickness when assembled | [dfa-and-assembly.md](./dfa-and-assembly.md) |
| Part spacing | To other parts and their pads, labels, routed edge, conveyed edge, carrier wall, gold fingers, tooling and mounting holes, open vias. Density and machine span | Same |
| Under a part | Holes, open vias, traces, another part | Same |
| Part areas | Inside keep-in, outside keepout, also on the other side. Above the greatest or below the least height | [placement-and-floorplanning.md](./placement-and-floorplanning.md) |
| Orientation | Mark missing, wrong or unusual. Wave direction. Square pad missing at pin 1 of a through-hole part | [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md) |
| Marks | Designator missing or misplaced, part on top of silkscreen | [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md) |
| Chip protection | Edge and corner protection present where required | Ask the assembler |
| Lead pads | To each other, planes, routed, scored and tab edges, conveyed edge, vias (open and masked), gold fingers. Vias to each other, center and edge. Open and capped vias to gold fingers. Uneven pad sizes, annular ring, mask clearance and shape of the opening, mask web missing or not needed, via or hole in the pad, shadowing in the wave, thieving pad missing | [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md), [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md) |
| Paste | Paste without a pad, pad without paste, paste outside the copper or on mask | [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md) |
| Pin on pad | Toe, heel and side distance. Ratio of pin to pad: area, width, diameter, pitch. Pins with no pad, pins with several pads | [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md) |
| Pin in hole | Missing or extra hole, pin against hole diameter, connection to planes without relief, or no clearance in a plane | Same |
| Test points | Shape and type. Distance to edges, holes, vias, pads, parts, copper, mask, silkscreen and each other; clusters with vias. Under a part, or outside the allowed area. Vias capped on the probed side, or left open without need | [dft-and-bringup.md](./dft-and-bringup.md) |
| Net coverage | Nets with no, one or several test points. Test points missing or not needed. Bare-board test access. Boundary scan | Same |

<!-- rule: RVW-20 -->
### Who Improves the Artwork for Manufacture, and When
- **Action**: Make improvements for manufacture in your own design data, not separately at each fab. Optimize trace-to-feature spacing only when routing is finished.
- **Conditions**: Typical improvements: copper balance, teardrops, removal of nonfunctional pads on inner layers, wider spacing or traces where there is room. Done in the design, they are the same at every manufacturer. Spread-out traces can block routing channels and stop an autorouter.
- **Exceptions / Trade-offs**: The fab makes some corrections, such as compensation for etching. Say in the notes which changes it may make: [fab-assembly-release-and-reviews.md](./fab-assembly-release-and-reviews.md). Teardrops and pad removal: [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md). Copper balance: [stackup-and-materials.md](./stackup-and-materials.md).
- **How to Check**: Run DRC and netlist comparison again after the improvements. Each one is in the design file, or in the notes as the fab's task.

<!-- rule: RVW-21 -->
### Early Contact With Fab and Assembler, and Time for Their Questions
- **Action**: Talk to the fab's front-end (CAM) team and to the assembler while the design is still open, and find out which standards apply. Have someone with manufacturing experience review the design. Plan time for questions between "design finished" and the start of fabrication.
- **Limit / Target** (rule of thumb): Not a couple of days. Questions from the fab can take weeks to settle. One hold on the order, even if solved within hours, can move delivery by a day or more.
- **Conditions**: Most of the cost is fixed before the data are sent. A fab stops the order if files are missing, cannot be opened, or show a possible problem. Use the free DFM check that many makers offer.
- **Exceptions / Trade-offs**:
  - It is a myth that a check at the end, or the fab's tooling, can make a poor design easy to build. Producibility has to be in the design from the start.
  - If nobody on the team has manufacturing experience, hire someone or work with the contract manufacturer, and take its change requests seriously. In a survey of 2018, 54 percent of developers called themselves very or extremely knowledgeable about manufacturing, but only 27 percent of manufacturers thought so of their clients.
  - What to settle with the fab before layout is in [fabrication-cost-and-yield.md](./fabrication-cost-and-yield.md) and [dfm-and-fabrication.md](./dfm-and-fabrication.md).
- **How to Check**: The project file holds dated answers from both, from before routing started. The schedule has its own line for questions after release.

<!-- rule: RVW-22 -->
### Design Data Against the Fab's Capability List
- **Action**: Before a quote or an order, extract the extreme values of the design from the output data and set each one beside the fab's current limit.
- **Conditions**: The result shows whether the fab can build the board, and hints at the yield.
- **Exceptions / Trade-offs**: Check the units of the report. One sample report prints a thickness in mil that can only be inches.
- **How to Check**: Every row has a design value, the fab's limit and the date of its list. A value beyond the standard limit has the fab's written agreement.

| Extract | Why it matters |
| :--- | :--- |
| Layer count; plane layers and their polarity | More layers need tighter process control |
| Board size, thickness, core, laminate, copper weight | Some equipment cannot take very thin or very thick boards |
| Smallest trace and gap, on inner and outer layers | Fine lines need better artwork, and are easier in thin copper |
| Smallest finished hole and drill, their count, number of drill sizes | Small holes need finer registration |
| Aspect ratio | Small holes in thick boards plate badly, with defects that electrical test can miss |
| Annular ring, also at thermal reliefs, and pad, on inner and outer layers; drill to copper | Registration |
| Blind and buried vias, tented or plugged vias | Extra process steps |
| Hole tolerance | Depends on plating, drill choice and how densely the board is plated |
| Outline and cutout tolerance | A tight one can need punching or other routing data |
| Feature-to-feature tolerance | Can need another material or process |
| Impedance | Stackup, copper and line width must fit the nominal value and its tolerance |
| Smallest lead pitch and pad count, both sides; gold fingers; mask and silkscreen sides | Finish and assembly |

<!-- rule: RVW-23 -->
### Separate Review by the Assembler
- **Action**: Let the assembler review the placement as soon as the electrical and mechanical engineers have accepted it, and before routing. Do not take a pass from the bare-board fab as proof that the board can be assembled.
- **Conditions**: The fab makes the bare board and does not see how it meets the parts. Ask first which data the assembler needs: usually ODB++ or IPC-2581, plus the assembly drawing even if it is unfinished. Give the netlist to fab and test, so that they can check against it.
- **Exceptions / Trade-offs**:
  - The guidelines of one assembler fit its own process. Use them only when you build there. For general placement rules use the IPC-2220 series: IPC-2221 for all boards, with IPC-2222 (rigid), IPC-2223 (flex), IPC-2225 (laminate multichip modules) and IPC-2226 (HDI). Confirm the current revisions.
  - Leaded parts with a pitch below 0.65 mm (25 mil) need more than one review: joint meetings of designer, fab, part maker, assembler and test, from the start of the project until pad shapes are settled and production is stable. Special tools for assembly, test and rework are almost always needed.
- **How to Check**: The assembler's comments are dated before routing. Each is accepted, or rejected with a reason. The placement rules in the CAD tool name the assembler they came from.

<!-- rule: RVW-24 -->
### Last Questions Before Release
- **Action**: Ask of the finished design the questions a fab asks, listed below. Look again at everything that changed late.
- **Conditions**: Where the real values differ from the first estimate, yield and price can differ too.
- **How to Check**: All questions have written answers. Every engineering change since the last review appears in schematic, layout and this record.

1. Does the board do what was intended? Can it be built?
2. Does it pass the rule set of the fab? Can it be made cheaper or better?
3. Does the netlist show shorted or broken nets? Did every connection to several planes happen?
4. Did a work-around fool the tool, or let an error slip through that was put in on purpose?
5. Were last-minute changes checked? Are country of origin and revision marks right?
6. Is anything left that affects signal quality or performance?

<!-- rule: RVW-25 -->
### Output Files in an Independent Viewer
- **Action**: Have someone independent of layout open all outputs together outside CAD. Compare each layer with the board file, then overlay related layers such as top copper and silkscreen.
- **Conditions**: After every export and cross-format CAD import. Imports can lose mask, keepouts, polygons and silkscreen. Missed polygon refills can leave shorts or old clearances. Prioritize inner layers, hardest to repair.
- **Exceptions / Trade-offs**:
  - Then run the fab's checker, or another fab's if unavailable. Each uses its own rules. Passing proves neither connectivity nor electrical function (RVW-33).
  - Agree formats with the fab per [fab-assembly-release-and-reviews.md](./fab-assembly-release-and-reviews.md) (RLS-12 to RLS-14).
- **How to Check**: Outputs postdate polygon refill. All layers, drills and outline align. Compare before release yourself where possible. Still require the fab’s written pre-build report comparing copper and drill connectivity extracted without labels against independent same-revision CAD nets (RLS-13). Reconcile documented ties by nets and location. Pending results stay `unverified`. Resolve all differences before build.

<!-- rule: RVW-26 -->
### Data Faults to Find Before the Fab Does
- **Action**: Check outputs for every listed fault. Correct faults in CAD before fabrication.
- **Conditions**: Most fabrication problems are found or caused in the fab's first data processing.
- **Exceptions / Trade-offs**: A padless trace end can be intentional. One source flags positive planes as faulty. Others prefer them. Follow the fab’s polarity request per [layout-setup-and-routing-strategy.md](./layout-setup-and-routing-strategy.md).
- **How to Check**: Overlay drills and copper. Check plated holes for pads (except intentional landless vias) and via and through-hole lead pads for holes. Check duplicate hits across all files by drilling operation and span. Raw marks show copper on positive planes, openings on negative planes. Check rendered copper against CAD.

| Fault | Result or remark |
| :--- | :--- |
| Duplicate or near-coincident hits within one operation and span | Waste drilling time, can break drills |
| Missing hole | Board may not work, or lacks a mounting or tooling hole |
| Extra hole | Cuts traces, or shorts layers if it is plated |
| Trace that ends without a pad | Open circuit if not intended. Data may have been lost |
| Planes of different nets not isolated from each other | Dead board. Compare the plane layers with each other |
| Mask openings without proper clearance; copper too close to holes; other clearances too small | Set beside the fab's limits |
| Layers that do not line up | Overlay all layers in the viewer |
| Drill file in the wrong format; Gerber with a separate aperture list (RS-274-D) | Formats to use: [fab-assembly-release-and-reviews.md](./fab-assembly-release-and-reviews.md) |
| No independent CAD nets, either approved standalone or verified in an accepted package | Missing comparison reference ([fab-assembly-release-and-reviews.md](./fab-assembly-release-and-reviews.md), RLS-12 to RLS-14) |
| Stackup, drill spans or part outlines not stated | Gerber files do not define them |
| Pads drawn on outer layers for unplated holes | Holes may be plated |
| Routing marks in the copper layers | Copper at the board edge |
| Opening isolates a plated hole meant to connect | Open circuit if no copper path remains. Intended solid contact has continuous copper to the hole. Check thermal spokes where specified |
| Silkscreen not cut back at mask openings | Ink on pads or in holes |
| Scaling and etch compensation not settled | Traces of the wrong size. The fab applies it, so say that drawn sizes are finished sizes: [dfm-and-fabrication.md](./dfm-and-fabrication.md) |
| Poor documentation, hardly any contact with the fab | Calls, wrong guesses, delay |

<!-- rule: RVW-27 -->
### Release Checklist
- **Action**: Confirm every applicable line before ordering.
- **How to Check**: Sign and date after the latest export.

1. A second person has reviewed schematic and layout.
2. No hard error is open (RVW-04).
3. ERC, DRC and the comparison of schematic and layout are clean or explained, after the last change.
4. The board carries your name or company, its own name and a version or date code. LEDs, switches and test points have meaningful labels.
5. Silkscreen strokes and heights meet [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md).
6. Every feature is within the fab's options without extra cost, or you accept the price.
7. Fab data include copper, mask, silkscreen, drills, outline, independent CAD nets (standalone or verified embedded) and fabrication drawing with stackup and notes. Viewer check complete. Confirm the fab’s written comparison and resolution or an agreed build hold. Pending results stay `unverified`. Require the report and resolve differences before build (RVW-25, [fab-assembly-release-and-reviews.md](./fab-assembly-release-and-reviews.md), RLS-12 to RLS-14).
8. If ordering assembly, meet RLS-01 including parts list and, unless declined per RLS-31, placement file. Otherwise mark N/A.
9. All parts are in stock, or replaced (RVW-13).
10. You have accepted the price.

<!-- rule: RVW-28 -->
### Changes After the Data Have Been Sent
- **Action**: Incorporate approved fab or assembler design corrections in CAD. For any post-release design change, revise and resend the entire set. Log process compensation such as etch allowance separately, keeping nominal geometry unchanged (RVW-20).
- **Conditions**: Small changes to data the fab already holds can lead to wrongly built boards. A fix that lives only at the fab is forgotten in the next version, which then brings scrap or faulty boards.
- **How to Check**: All files of a set carry one revision, and the fab confirms in writing which one it is building. Each change made by fab or assembler has an entry in the design's change list.

<!-- rule: RVW-29 -->
### Working Copies, Design Notes and One Master
- **Action**: Save a dated copy of the board file every day, and another at each milestone, such as before renumbering. At the end, move everything to its permanent place as one master, best read-only, and start every later change from it.
- **Limit / Target** (rule of thumb): Keep the copies of at least a few days.
- **Conditions**: At most one day of work is then lost.
- **Exceptions / Trade-offs**: Keep notes on an empty layer of the board file: where work stopped, what is still to be moved or routed, and why something was done in a certain way. Leave this layer out of the output files. Once the master is complete, other copies may be deleted, so that nobody asks which one is right.
- **How to Check**: Open the newest copy: it is at most one working day old. After the project, the master opens, holds schematic, layout, libraries and the files sent, and cannot be changed without a new revision.

<!-- rule: RVW-30 -->
### Layout Advice From Data Sheets and Development Boards
- **Action**: Start from the manufacturer's schematic and layout recommendations, and depart from them only if you know why. Do not copy a layout unchanged. Check a reference design like your own: compare it with the data sheets and drop choices that no longer apply.
- **Limit / Target** (rule of thumb, one author's estimate): 80 to 90 percent of application note designs will not meet EMI and EMC requirements. Development boards are almost never certified for emissions.
- **Conditions**: The maker knows best how to reach the advertised performance of the part. That is no evidence for noise, emissions or your stackup. A reference design may work in spite of a choice, not because of it.
- **Exceptions / Trade-offs**:
  - If application note and development board differ, prefer the board, but only once your own test shows that it performs. Use it to prove the schematic, and expect to change its layout.
  - Decoupling is the usual weak spot: three different values per pin and 0.1 µF as the standard value are often copied without a reason. What to do is in [decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md).
- **How to Check**: For each part with layout advice in its data sheet, the review record says followed, or changed because of a named reason. Each copied circuit was compared with the current data sheet, and its return paths were checked as in RVW-17.

<!-- rule: RVW-31 -->
### Root Cause and Number Behind Every Layout Rule
- **Action**: Before you spend effort on a noise effect or accept a review comment about one, ask two questions. Which root cause does the measure address? How large is the effect in this design? Act if it is significant.
- **Conditions**: In principle every kind of noise is present in every design. Only its size tells whether it matters. Estimate with a rule of thumb, a formula or a simulation.
- **Exceptions / Trade-offs**: A measure that costs nothing needs no such proof (RVW-32).
- **How to Check**: The record of a disputed feature that costs something names the cause, the estimate with and without the feature, and the allowed noise. Example of an effect to ignore: 1 mA rising in 1 s through 10 nH gives 10 nH × 1 mA / 1 s = 0.01 nV.

Steps for a new or uncertain noise problem:
1. Name the electrical principle and the root cause.
2. Choose the change to circuit or layout that acts on this cause.
3. Describe the interconnect as a circuit model and estimate the noise, first by rule of thumb, then by formula, then by simulation.
4. Build a test board, measure, and compare with the estimate.

<!-- rule: RVW-32 -->
### Noise Rules That Cost Nothing Apply to Every Board
- **Action**: Follow a layout practice that lowers noise and adds no cost on every board, even if this board would work without it. Depart from it only for a strong reason.
- **Limit / Target** (rule of thumb): Connections do not matter for function if rise times are longer than about 200 ns and wires shorter than about 10 in (250 mm). This assumes a current step of 50 mA and 50 mV of allowed noise.
- **Conditions**: A correct schematic proves only the connections. Its wires have no resistance and no delay. Real interconnects can only add noise, so the goal of layout is to keep it below an accepted level. Such practices are in [layout-setup-and-routing-strategy.md](./layout-setup-and-routing-strategy.md).
- **Exceptions / Trade-offs**:
  - If a circuit works on a solderless breadboard with careless wiring, a board with correct connections will very likely work too, without special signal quality measures. This holds for function, not emissions.
  - With short wires and good practice a breadboard can serve down to rise times of about 2 ns, so careful wiring proves nothing about a careless layout.
  - For other currents and lengths calculate the limit: [critical-length-reflections-and-noise.md](./critical-length-reflections-and-noise.md).
- **How to Check**: Each departure from the list of default features has a written reason. "It works without it" is not one.

## Common Pitfalls, Myths & Trade-offs

<!-- rule: RVW-33 -->
### Pitfall: A Clean Report Taken as a Correct Design
- **Action**: Treat ERC, DRC and the fab's DFM check as filters before a review by people, never as its replacement. Know what each cannot see.
- **Conditions**: No tool knows what the design is meant to do.
- **Exceptions / Trade-offs**: Separate rule checkers exist for electrical performance. In a review by eye, colored nets help errors stand out.
- **How to Check**: For each line of the right-hand column, name the person who checked it.

| Tool | Finds | Cannot find |
| :--- | :--- | :--- |
| ERC | Open pins, joined nets, single-pin nets | An enable pin tied to the wrong level. Do not rely on it for TX wired to TX |
| Comparison of layout and schematic | Differences between the two | An error in the schematic; the same wrong pin in symbol and footprint |
| DRC | Copper too narrow, mask webs too thin, silkscreen too close to a pad, as far as the rule was entered | Rules nobody entered; a layout that meets the rules and does not work |
| DFM check of the fab | Features below its manufacturing limits | Wrong connections, signal and power quality, current capacity, crosstalk, RF function, whether the board can be assembled |

<!-- rule: RVW-34 -->
### Myth: The Last Board Worked, So the Rule Is Right
- **Action**: Do not accept a layout feature because a working board had it. Do not drop a noise measure because a working board did not have it. Ask for cause and size in both cases (RVW-31).
- **Conditions**: A board can work in spite of a feature. Ground pour on signal layers and rounded trace corners became habits in this way. In the other direction, parts get faster and denser, so a design that got by without a measure can fail with new parts.
- **Exceptions / Trade-offs**: Measured noise on a working board is good evidence, because it shows how much margin is left. Which purposes justify a pour is in [grounding-and-return-paths.md](./grounding-and-return-paths.md); corners are in [layout-setup-and-routing-strategy.md](./layout-setup-and-routing-strategy.md).
- **How to Check**: Search the review record for "always done", "worked before" and the like. Each such entry has a cause and an estimate or a measurement beside it, or it is closed as unproven.

<!-- rule: RVW-35 -->
### Myth: A Working Prototype Proves the Design
- **Action**: Show by analysis, before the layout is released, that the design works over all tolerances. Do not take a prototype that passed its design verification test as proof.
- **Conditions**: A test shows that the units tested work. Nobody knows whether they were built from best-case or worst-case parts. Predict from models that were compared with earlier boards. This saves respins.
- **Exceptions / Trade-offs**: Prototypes are still needed to compare measurement with prediction (RVW-31). For tolerances of fabrication see [dfm-and-fabrication.md](./dfm-and-fabrication.md).
- **How to Check**: Each line below has an analysis or a measurement at the limits of the tolerance, dated before release where it can be calculated.

What a prototype alone does not show:
1. Correct logic and software in all cases.
2. Stable function with every variation of part delays.
3. No failure from switching noise.
4. Function over the full range of part tolerances.
5. Emission and immunity tests passed by every unit.

A flow that covers them: schematic, floorplan with thermal analysis, simulation of logic, timing, signals and power planes, routing, check of signals and timing, check of the output data, release. Go back whenever a step fails. When you divide functions among ICs, weigh IC size against total packaging cost and electrical performance.

## Related Topics

- [layout-setup-and-routing-strategy.md](./layout-setup-and-routing-strategy.md)
- [fab-assembly-release-and-reviews.md](./fab-assembly-release-and-reviews.md)
- [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md)
- [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md)
- [reliability-and-dfr.md](./reliability-and-dfr.md)
- [dft-and-bringup.md](./dft-and-bringup.md)
- [emc-emi-and-esd.md](./emc-emi-and-esd.md)

## Not Covered Here

- Limit values for many items in RVW-19: the source lists give none. The files linked there hold some from other sources. For the rest, and always before release, use those of the fab and the assembler that will build the board.
- Safety and approval reviews: the source checklists contain no voltage spacing or isolation items. Use the applicable safety standard, see [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).

## Quick Review Checklist

- [ ] Review order follows the table, with schematic review separate or combined with PDR or CDR. CDR precedes fab and expensive part orders (RVW-01)
- [ ] Each reviewer got the whole design at least one or two days before the meeting and worked alone; the design stayed frozen until after it (RVW-02)
- [ ] The review covered function, manufacture, assembly, bring-up, test, reliability, quality and use (RVW-03)
- [ ] No hard error is open; each soft error left is recorded for the next version (RVW-04)
- [ ] The errors of earlier projects are on the list (RVW-05)
- [ ] ERC is clean after the last change, or each message left has a written reason (RVW-07)
- [ ] Before layout, even with review at CDR, complete the schematic, clear ERC per RVW-07 and have two people check RVW-08 against current data sheets. Recheck before release (RVW-01, RVW-08)
- [ ] Follow data sheets first. Where allowed, set unused microcontroller I/O as inputs, enable the watchdog and tie directly to microcontroller ground. Use a resistor and test point where the test engineer specifies (RVW-09)
- [ ] Unused preset and clear pins go through 100 Ω to the rail that keeps them inactive, on boards with in-circuit test with a test point on the pin side; directly only if the board will never see in-circuit test and the data sheet allows it (RVW-09)
- [ ] Keep required connections. Add status test points where allowed. Ground outputs only as instructed (RVW-09)
- [ ] Shared and dedicated selects default inactive through external pulls unless specified otherwise. Enables and resets rest correctly (RVW-10)
- [ ] Between supply voltages, each signal reaches the receiver's thresholds and stays below its highest allowed input voltage; dividers shift only slow, one-way signals from high to low (RVW-11)
- [ ] The load on each amplifier output, cables included, is below its data sheet maximum (RVW-12)
- [ ] Stock was checked at the start and after layout, and critical parts have an alternative or a recorded decision (RVW-13)
- [ ] For several boards, the joined netlist was clean before any of them was routed (RVW-14)
- [ ] Schematic and layout show no difference in parts or nets (RVW-15)
- [ ] The full batch DRC ran with the rules of the fab that will build the board; no rule was off or unassigned; each violation left has a reason, agreed by the fab or assembler where it concerns their limits (RVW-16)
- [ ] Two people went through the layout list by eye, and return paths were followed layer by layer (RVW-17)
- [ ] Voltage spacing, isolation barriers and chassis bonds were checked separately against the applicable standards (RVW-17)
- [ ] After routing, constrained nets were compared with their rules, and nets without a noise budget closed before routing were simulated (RVW-18)
- [ ] The assembler reviewed the placement before routing; the fab's pass was not taken as proof for assembly (RVW-23)
- [ ] The extreme values of the design were set beside the fab's current list, and the fab agreed in writing to each value beyond its standard limit (RVW-22)
- [ ] The schedule has time for questions from fab and assembler (RVW-21)
- [ ] Independent reviewer opened all outputs together outside CAD. Before build, obtain the fab’s written independent net comparison and resolve differences. Pending results stay `unverified` (RVW-25, RVW-27)
- [ ] No duplicate, missing or extra hits per operation and span across files. Padless trace ends are intended (RVW-26)
- [ ] The release list is complete and newer than the output files (RVW-27)
- [ ] All design changes including supplier fixes are in CAD and the complete set reissued at a new revision. Process compensation is logged separately (RVW-28)
- [ ] Copied reference circuits were checked against the current data sheet, decoupling first (RVW-30)
- [ ] No layout feature that costs something rests only on "it worked before" (RVW-31, RVW-34)
- [ ] Function over tolerances was shown by analysis, not by one working prototype (RVW-35)
