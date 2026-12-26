# Design for Assembly

## When to Read This

- Part sides and soldering order
- Packages for an assembly line or hand soldering
- Part spacing and rotation; heavy, odd, manual or glued parts
- Flux and washing
- Underfill, bare die, chip-on-board

Terms: **primary side** = the side with the through-hole parts, normally the top. **Secondary side** = the opposite side, which touches the wave, if any. **Odd-form part** = one the standard placement machine cannot handle. **Active** = a semiconductor part, **passive** = resistor, capacitor or inductor. **Fine pitch** = lead pitch below about 0.65 mm (25 mil). Chip size codes here are imperial.

Where to start:
- Before placement: DFA-01 to DFA-05, DFA-17, DFA-18.
- Choosing packages: DFA-09 to DFA-16.
- Flux and cleaning: DFA-25 to DFA-28, DFA-38, DFA-39.
- Soldering by hand: DFA-10, DFA-12, DFA-13, DFA-37.

## Core Rules & Quantitative Guidelines

<!-- rule: DFA-01 -->
### Assembly Sequence Before Placement
- **Action**: Pick the mix of surface-mount and through-hole parts and their sides from the table before you place parts. Write down the sequence, including any wash and what is fitted after it, and have the assembler confirm it.
- **Conditions**: Normally reflow SMT before through-hole insertion to keep printing and placement clear. Glued secondary-side SMT can share the wave with through-hole leads.
- **Exceptions / Trade-offs**:
  - Press-fit connectors go in after all soldering and are never soldered, see [connectors-press-fit-and-hardware.md](./connectors-press-fit-and-hardware.md).
  - In the last row the assembler may swap gluing the secondary side and soldering the primary side.
  - Some through-hole parts can be reflowed with the surface-mount parts (pin-in-paste). They must then be in the placement file. Limits: [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md).
- **How to Check**: The board matches one row. Every part has a side and a step in which it is soldered or fitted, and the assembler has agreed in writing.

| Parts | Steps |
| :--- | :--- |
| Surface-mount, one side | Print paste, place, reflow |
| Through-hole only | Insert, wave solder. Or press-fit |
| Surface-mount, both sides | First side: print, glue large parts if needed, place, reflow. Flip. Second side: print, place, reflow |
| Surface-mount one side, through-hole | Reflow all surface-mount parts, insert the through-hole parts, wave solder them. Hand soldering if there are few |
| Surface-mount both sides, through-hole, no wave on the small parts | Two reflow passes, then selective or hand soldering of the through-hole parts |
| Surface-mount both sides, through-hole, wave over the secondary side | Secondary side: glue, place, cure. Flip. Primary side: print, place, reflow, insert through-hole parts. Wave solders the through-hole parts and the glued parts together (DFA-05) |

<!-- rule: DFA-02 -->
### As Few Soldering Processes as Possible
- **Action**: Minimize soldering processes. Prefer surface mount and question every through-hole part. Insert wave-soldered through-hole parts from the primary side.
- **Conditions**: Wave soldering has more defects than reflow in most factories. Selective soldering is accurate but slow. A board with only through-hole parts also needs one process, but costs area.
- **Exceptions / Trade-offs**:
  - A few through-hole parts that fit DFA-14 are fine.
  - Avoid wave soldering from both sides. Such boards are hard to process, and lower-side parts may not clear the machine. Check first whether surface-mount or press-fit versions avoid the second wave.
- **How to Check**: Count the reflow, wave, selective and hand soldering steps. Each through-hole part has a reason from DFA-14. All wave-soldered leads come out on one side, or the file says why not and the assembler agreed.

<!-- rule: DFA-03 -->
### One Side or Two
- **Action**: Put all parts on one side unless they do not fit there or an electrical or mechanical need puts parts on the other. Ask the assembler before you move even the first part to the second side.
- **Conditions**: One part on an empty second side already brings a stencil, a paste print, a placement run, a second oven pass, documents and inspection. In one undated example a 3 cent resistor needed a 200 dollar stencil. Test fixtures are easier with one side too.
- **Exceptions / Trade-offs**:
  - The sources answer two questions. If the parts fit on one side of the size you want, use one side. Against a larger board the second side usually wins, because printing and reflow are automated and cheap to run, provided the parts for the back suit the assembly line.
  - Good reasons for the second side: connectors whose cables run right only from the back, and terminations or decoupling capacitors that find no usable spot on the side of their IC. With a close plane pair near that side, spots farther out on it count as usable for a capacitor: [decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md).
  - Which parts to move first, and one more case for capacitors on two-layer boards (PLC-11), are in [placement-and-floorplanning.md](./placement-and-floorplanning.md).
- **How to Check**: If the second side has parts, the file holds the reason, for a high-frequency capacitor one of those above. If it is board size, the file compares the price of the larger board with that of the second pass. The assembler has confirmed that it does both sides.

<!-- rule: DFA-04 -->
### Heavy Parts on the Side Reflowed Last
- **Action**: On boards with two reflow passes, put large and heavy parts on the side that is reflowed second. If one must be on the first side, secure it with adhesive or staking compound.
- **Limit / Target** (physical limit): A part falls when its weight exceeds the surface tension of the molten solder that holds it. Ask the assembler for the limit.
- **Conditions**: In the second pass the first side hangs upside down and its solder melts again. Small resistors and capacitors stay without glue. The adhesive can be dispensed with the paste and cured in the same oven pass. Cured, it does not melt.
- **Exceptions / Trade-offs**:
  - Do not count on a higher-melting solder for the first side of a lead-free board, see [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md).
  - If both sides need large parts, balance them, but not back to back: [placement-and-floorplanning.md](./placement-and-floorplanning.md) and [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md).
- **How to Check**: The drawing says which side is reflowed first. List everything on that side that is not a small passive. For each, the assembler has confirmed that it holds, or the drawing calls for adhesive.

<!-- rule: DFA-05 -->
### What May Go on the Wave-Soldered Side
- **Action**: On a side that passes the wave unprotected, allow only glued surface-mount parts with coarse pitch, passives first. Keep tall and fine-pitch parts and area arrays on the primary side.
- **Limit / Target** (rule of thumb from one company's assembly score card, early 1990s): Passives only. If actives cannot be avoided, at most 5. Ask the assembler for its own number.
- **Conditions**: Each part must stand the thermal shock of the solder and be rated for the wave temperature, which can be higher than in reflow. The adhesive must stand heat and flux and is cured, or partly cured, before the wave (DFA-29). Actives there have a high defect level.
- **Exceptions / Trade-offs**:
  - If many parts do not qualify, use a second reflow pass, which also gives fewer defects, and solder the through-hole parts selectively or by hand.
  - A pallet can shield parts already soldered on that side. Pallets, direction and spacing: [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md).
- **How to Check**: List the surface-mount parts on the wave side that no pallet covers. Each is glued, coarse-pitch and rated for the wave in its data sheet. At most 5, or the assembler's number, are actives.

<!-- rule: DFA-06 -->
### Parts Within the Assembler's Machine Range
- **Action**: Send the assembler the parts list with body sizes, pitches and heights before layout. Ask which parts its machines cannot place, and treat those as odd-form (DFA-19).
- **Limit / Target** (fab capability): See the table, a snapshot of machine types from an older source. Confirm with your assembler.
- **Conditions**: Ask also for the smallest chip size, whether it solders BGAs, and whether it can place flip chips.
- **Exceptions / Trade-offs**: One board with both bare flip chips and very large packages may need two machines or several cameras, which costs money or time. A camera that sees a 32 mm (1.26 in) QFP in one view generally cannot resolve a 0.1 mm (4 mil) bump.
- **How to Check**: The assembler's answer names every part outside the range of its line. The list is empty, or each part on it has a planned manual or special step.

| Machine | Part range | Parts per hour | Supply |
| :--- | :--- | :--- | :--- |
| Turret (chip shooter) | 0201 passives to 10 mm area arrays | 25,000 to 40,000 | Tape, bulk |
| Gantry | All surface-mount parts, direct chip attach, odd-form | 5,000 to 15,000 | Tape, tube, bulk, tray |
| High-speed gantry | Like gantry, plus passives, large boards | 15,000 to 21,000 | Tape, tube, bulk, tray |
| Massively parallel gantry | 0201 passives to 25 mm area arrays, large boards | 60,000 to 100,000 | Tape |

<!-- rule: DFA-07 -->
### Score the Design for Assembly
- **Action**: Ask for the assembler's complexity matrix and score the design. Without one, use the table and move entries left where possible.
- **Limit / Target** (rule of thumb): Ranking from best to worst. The solder process carries the most weight.
- **Conditions**: The ranking comes from a company report card of the early 1990s. A second example puts one reflow pass above two. Such scores fit assemblies, not bare board fabrication.
- **Exceptions / Trade-offs**: The tables disagree on points. The Worst stress duration is inconsistent in print, so treat Longer as an interpretation only. Ask the assembler for prices.
- **How to Check**: Record one column per covered row and justify Worst. For overlaps default to the leftmost match, except repairs under 90% and over 10 min go in Worst. Mark gaps unscored, including 4–5 high-defect parts, 5–6 fragile parts, exactly 90% coverage, diagnosis over 30 through 40 min and a 1 min bracket.

| Factor | Best | Good | Fair | Worst |
| :--- | :--- | :--- | :--- | :--- |
| Solder process | One or two reflow passes | Reflow and wave, only passives in the wave | Same, up to 5 actives in the wave | Same, more than 5 actives |
| Parts with a known high defect rate | None | Fewer than 2 | Fewer than 4 | More than 5 |
| Placed automatically | 100% | 95% or more | 90% or more | Under 90% |
| Mechanical attachment | All automatic | Simple bracket, under 1 min | Difficult bracket, over 1 min | Soldered by hand after the main process |
| Connectors | Automatic, keyed, with retention. Prepackaged SMT connectors suitable for automatic placement count as equivalent | Manual, keyed, with retention | Manual, with retention | Manual only |
| Fragile parts (DFA-22) | None | Fewer than 3 | Fewer than 5 | More than 6 |
| In-circuit test coverage, digital | Over 98% | Over 95% | Over 90% | Under 90% |
| Time to find a fault | Up to 10 min | Up to 20 min | Up to 30 min | Over 40 min |
| Production stress test | None needed | Up to 3 h in situ | Up to 6 h in situ and 3 h static | Longer |
| Repair with semiautomatic tools | 100% | 90% or more | Under 90% | Under 90% and over 10 min each |

<!-- rule: DFA-08 -->
### Few Different Parts, Few Suppliers per Part
- **Action**: Standardize values and packages so the parts list has few line items. Where you can, choose common parts that have substitutes, but approve as few suppliers as possible for each part type, ideally one.
- **Conditions**: Each line item needs a feeder, and manual assembly gets faster with fewer. Body and leads differ between suppliers of the same part, so inspection programs take longer to write. Fewer parts in total, easy to feed and orient, and no step that aligns several at once also raise yield.
- **Exceptions / Trade-offs**:
  - Do not merge a part that must have a tight tolerance into a standard one, or make every part of a value high-tolerance because one needs it.
  - Example: pull-ups of 10 kΩ and 15 kΩ on logic inputs can probably both be 10 kΩ.
  - For supply and price another source prefers common parts with many substitutes, ideally pin-compatible. Default: accept supply risk or price as a reason for more than one supplier. Availability over the product's life: [design-reviews-and-checklists.md](./design-reviews-and-checklists.md).
- **How to Check**: Sort the parts list by type and value. Values or packages used once or twice are merged or have a reason. Each part type lists its approved suppliers, and more than one has a reason. Parts without a substitute are marked.

<!-- rule: DFA-09 -->
### Package Choice Is an Assembly Decision
- **Action**: Compare the available packages of each part before layout starts. Take the larger package where space allows, and the small one only where density requires it. Avoid parts the assembler knows for a high defect rate.
- **Conditions**: Larger parts have fewer defects and are easier to inspect. The package also decides routing, test, rework, cost and supply.
- **Exceptions / Trade-offs**: A part that gives off much heat can be better off in a through-hole package, see [thermal-management.md](./thermal-management.md).
- **How to Check**: The assembler has marked the parts it knows for high defect rates. For each fine-pitch, bottom-terminated or tiny part, the parts list or review record says why no larger package was used.

| Footprint | For | Against |
| :--- | :--- | :--- |
| Surface-mount | Small, low impedance also at power and ground pins | Needs fanout |
| Through-hole | Every layer reachable at every pin, easy to probe from the bottom, easy to socket | Large, takes wiring space on all layers, higher impedance also at power and ground pins |
| BGA | Many pins, no fragile leads | Hidden joints, hard to rework |
| QFP | Many pins | Large for its pin count, fragile leads |
| Discrete parts | Go exactly where needed | More parts to place |
| Resistor pack | Less area, better tolerance | Longer traces to it (DFA-15) |
| Embedded | No surface area, good position | Complex design, see [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md) |

<!-- rule: DFA-10 -->
### Chip Size by Assembly Method
- **Action**: Choose chip resistor and capacitor size by assembly and repair method.
- **Limit / Target** (rule of thumb): See the table.
- **Conditions**: Price often varies by package for one value; compare.
- **Exceptions / Trade-offs**:
  - Sources differ: one takes 0603 as the usual cost, assembly and rework compromise; another says any assembler can place 0402 in volume, usually at the lowest price. Default: 0603 if boards may be hand-repaired or changed, 0402 if not.
  - Electrical reasons can require another size: [decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md).
  - Molten solder pulls passive chip parts larger than about 0603 into place; do not count on it for passive chip parts about 0603 and smaller: [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md) (SOL-12).
- **How to Check**: Smallest chip size in the parts list appears in the method's table row, or has assembler confirmation.

| Method | Size |
| :--- | :--- |
| By hand | 1206 with a little practice. 0805 and 0603 need skill |
| Assembler, hand repair wanted | 0603 |
| Assembler, no hand repair | 0402. Plan automatic inspection from 0402 down; visual checks miss missing or shifted parts |
| 0201, 01005 | Only with assembler confirmation. Take land pattern and spacing from data sheet and assembler |

<!-- rule: DFA-11 -->
### Chip Size Codes
- **Action**: Mark chip codes imperial or metric in parts lists and footprint names.
- **Limit / Target** (standard value): Four imperial digits nominally give terminal-to-terminal length then width in pairs of digits, each unit 10 mil. Width can exceed length (1825 means 0.18 × 0.25 in).
- **Conditions**: Metric codes look similar. Look up five-digit 01005. Nominal 0201 (20 × 10 mil) differs from typical bodies below. Other rows also use rounded sizes.
- **How to Check**: Compare the footprint with the supplier's body dimensions in mm and recommended land pattern. Do not reject it on a difference from these illustrative body sizes alone.

| Imperial code | Body, mm | Body, in |
| :--- | :--- | :--- |
| 01005 | Up to 0.40 × 0.20, varies by supplier | 0.016 × 0.008 |
| 0201 | 0.6 × 0.3 | 0.024 × 0.012 |
| 0402 | 1.0 × 0.5 | 0.04 × 0.02 |
| 0603 | 1.6 × 0.8 | 0.063 × 0.031 |
| 0805 | 2.0 × 1.25 | 0.08 × 0.05 |
| 1206 | 3.2 × 1.6 | 0.126 × 0.063 |
| 1210 | 3.2 × 2.6 | 0.12 × 0.10 |
| 2020 | 5.08 × 5.08 | 0.20 × 0.20 |
| 2512 | 6.35 × 3.0 | 0.25 × 0.12 |

<!-- rule: DFA-12 -->
### Lead Pitch of Leaded Packages
- **Action**: Choose the coarsest pitch offered that fits the space. For hand assembly prefer 1.27 mm (50 mil).
- **Limit / Target** (rule of thumb): See the first table.
- **Conditions**: Fine-pitch leads bend easily. A high lead stays open, because there is little solder. A low one pushes paste aside and causes a poor joint or a short. Fine pitch also needs accurate copper and solder mask, and fiducials: [panelization-and-board-outline.md](./panelization-and-board-outline.md).
- **Exceptions / Trade-offs**: The sources put the edge of fine pitch at 0.65 mm or at 0.635 mm. Many ICs come only at 25 mil pitch. J-leads bend under the body and need less pad area than gull-wing leads.
- **How to Check**: Sort the leaded ICs by pitch. Each one in the last two rows has no coarser version, or a reason, and the assembler has confirmed the pitch.

| Pitch | What to expect |
| :--- | :--- |
| 1.27 mm (50 mil) | Robust, easiest by hand, larger body |
| 0.635 to 0.65 mm (25 mil) | Still robust on a line, harder by hand |
| Below 0.635 mm: 0.5 and 0.4 mm (20 and 16 mil), QFP down to 0.3 mm (12 mil) | Fragile leads; the source of most defects on a well-run line; harder to test and rework |
| Below 0.5 mm (20 mil) | Yield falls noticeably (no figures given) |

Small-outline families (width = body width; * = up to 440 mil, 11.2 mm):

| Family | Pins | Body width | Leads and pitch |
| :--- | :--- | :--- | :--- |
| SO | 8 to 16 | 156 mil (3.96 mm) | Gull-wing, 50 mil |
| SOM | 8 to 16 | 220 mil (5.59 mm)* | Gull-wing, 50 mil |
| SOL, SOP | 16 to 32 | 300 mil (7.62 mm) | Gull-wing, 50 mil |
| SOJ, SOL-J | 16 to 40 | 300 mil (7.62 mm)* | J-lead, 50 mil |
| VSOP | 32 to 56 | 300 mil (7.62 mm) | Gull-wing, 25 mil |
| SSOP | 8 to 30 | 208 mil (5.28 mm) | Gull-wing, 25 mil |
| QSOP | 20 to 56 | 156 mil (3.96 mm) | Gull-wing, 25 mil |

<!-- rule: DFA-13 -->
### BGA, QFN and Other Hidden Joints
- **Action**: Use packages with terminals only under the body when reflowed by an assembler with X-ray and removal tools. Avoid them for hand builds. At high pin counts, prefer a BGA over fine-pitch leaded packages if these conditions hold.
- **Limit / Target** (typical values): BGA and CSP pitch 1.27 and 1.0 mm (50 and 39 mil), fine-pitch down to 0.4 and 0.3 mm (16 and 12 mil). Flip chip: balls down to 0.10 mm (4 mil), pitch down to 0.25 mm (10 mil; one passage: 0.1 mm). A CSP is <1.2× the die in each dimension.
- **Conditions**: Among area arrays, count on self-alignment only for plastic BGAs at 1.27 mm (50 mil) pitch with up to several hundred balls; by conservative default, do not count on self-alignment at 1.0 mm (39 mil) pitch or finer, on large arrays, ceramic ball or column arrays (CBGA, CCGA), or flip chips, all of which need closer placement: [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md) (SOL-12). Joints cannot be seen or touched up, so soldering must succeed nearly every time.
- **Exceptions / Trade-offs**:
  - BGAs save area, avoid lead damage, and reflow in the same pass, but can cost up to three times the fine-pitch equivalent and often need more wiring layers: [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md).
  - On thick boards, large bodies warp and are hard to solder: [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md). Joint life, body limits and pitch for harsh use: [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md).
  - Transmission X-ray fails on BGA joints and double-sided boards; ask for cross-sectional X-ray: [dft-and-bringup.md](./dft-and-bringup.md).
- **How to Check**: List all packages with hidden terminals; the assembler confirms smallest pitch, X-ray type, and removal tool for each. On hand-built boards, the list is empty or a placement machine and reflow oven or hot plate are at hand.

<!-- rule: DFA-14 -->
### Where Through-Hole Parts Are Right
- **Action**: Use through-hole parts only for the cases in the table, surface-mount parts for the rest.
- **Conditions**: Surface-mount parts are smaller and leave the inner layers and the other side free, so the board usually needs fewer wiring layers. BGAs are the exception.
- **Exceptions / Trade-offs**: Avoid through-hole ICs in new designs, because they are disappearing. Use one only with a secure supply for the production life of the product.
- **How to Check**: Every through-hole part fits a row. For a through-hole IC the file holds the proof of supply.

| Case | Why |
| :--- | :--- |
| Connectors and other parts under mechanical stress | Leads in holes hold better, see [connectors-press-fit-and-hardware.md](./connectors-press-fit-and-hardware.md) |
| Heavy or high-power parts: transformers, filters, power devices | Mechanical support, often easier cooling |
| Parts that are plugged in or replaced: processors in pin grid arrays, programmable parts | Sockets are easy to provide |
| Part sold in no other form | No choice |
| Low density, and hand or machine insertion is cheaper | Less capital equipment |

<!-- rule: DFA-15 -->
### Resistor and Capacitor Arrays
- **Action**: Use an array only where several parts of one value sit close together, and compare the total cost first.
- **Conditions**: One placement replaces several. Arrays cost more than single resistors.
- **Exceptions / Trade-offs**: An array can add a line item. Example: of five 10 kΩ resistors four fit an array, so both the array and the single part are needed. Using arrays everywhere, some with unused elements, avoids this. For decoupling, two single capacitors are the better choice: [decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md).
- **How to Check**: Count line items and price with and without the array. Traces to the array are not longer than the net allows.

<!-- rule: DFA-16 -->
### Stacked and Multi-Die Packages
- **Action**: Use stacked die or stacked packages, mostly memory, when area is short and height is not. Use a system-in-package module when the path between a processor and its memories must be short.
- **Conditions**: One module can hold more than eight memories for one ASIC.
- **Exceptions / Trade-offs**: Several dies give off heat in one place, there are extra joints inside, and rework is harder.
- **How to Check**: Before you commit, the package maker has supplied thermal data for the whole stack, reliability data for the inner joints and a rework procedure. The height fits the enclosure.

<!-- rule: DFA-17 -->
### Part Spacing
- **Action**: Give each footprint a courtyard and run overlap DRC. Add process space per assembler rules. Confirm applicability and revision before using IPC-7352 courtyard guidance.
- **Conditions**: Spread parts whose position is not critical, for routing, late test points, placement, oven profiling and inspection.
- **How to Check**: Require clean courtyard DRC. A 3D collision check supplements it. Separately check table clearances with the assembler for dense blocks, tall parts, replaceable parts and wave or hand soldering. Check voltage spacing independently.

| Reason | Leave space |
| :--- | :--- |
| Heat shadow in reflow | Between a large part and much smaller neighbors. Worst in infrared ovens without forced air, and in hand assembly |
| Optical inspection | Beside tall parts, so that the joints of low parts stay visible |
| Rework | For a hot-gas nozzle around the body, soldering iron, screwdriver: [prototype-bring-up-and-rework.md](./prototype-bring-up-and-rework.md) |
| Wave or selective soldering | Between surface-mount parts and through-hole leads, distance: [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md). Also between the parts soldered this way, against bridges; lead-free solder may need more |
| Hand soldering after reflow | Around the joint, so that heat does not damage neighbors or melt their joints |
| Glue dots and washing | Between parts on dense boards. Large packages and multi-row connectors are hard to rinse (DFA-26, DFA-29) |
| Heat in operation | Between hot parts: [thermal-management.md](./thermal-management.md) |
| Voltage | Between leads, pads and metal bodies at different potentials, and at an isolation barrier. Courtyards and assembler rules do not cover it: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md) |

<!-- rule: DFA-18 -->
### Part Rotation
- **Action**: Give like parts the same rotation where it costs nothing. Let routing and signal needs decide elsewhere.
- **Conditions**: Same rotation helps inspection and manufacturing.
- **Exceptions / Trade-offs**:
  - Placement machines handle any rotation, so do not force all parts into one direction for their sake.
  - On a side that is wave soldered, the travel direction does fix the rotation: [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md).
  - Parts near places that bend follow [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md).
- **How to Check**: List the rotations by part type. Those that differ have an electrical or routing reason. If there is a wave side, its parts were checked against the travel direction.

<!-- rule: DFA-19 -->
### Fewer Odd-Form Parts
- **Action**: Reduce parts the line cannot place or solder automatically. Look first for a surface-mount version that stands reflow, then for a solderless connector.
- **Limit / Target** (typical values): Connectors are about 75 to 80 percent of odd-form parts. Others are sockets, electrolytic capacitors, transformers, large inductors, LEDs, relays, switches, speakers and vibrators.
- **Conditions**: Placing them is nearly always the bottleneck of the line, and each shape can need its own tool. Parts that cannot take lead-free reflow because of heat or moisture count too: [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md).
- **Exceptions / Trade-offs**: Connectors under mechanical load may still need through-hole anchors: [connectors-press-fit-and-hardware.md](./connectors-press-fit-and-hardware.md).
- **How to Check**: For every odd-form part a note says why no standard surface-mount or solderless version was used. For the surface-mount ones it also answers: Do pads match the data sheet? Are stencil opening and paste volume set? Is a special pick-up tool needed? Is it too heavy to pull itself straight?

<!-- rule: DFA-20 -->
### Supply Packaging of Odd-Form Parts
- **Action**: Order odd-form parts in the packaging the assembler can feed. State the packaging in the parts list.
- **Conditions**: See the table. Tape standards are EIA-468-B for radial and EIA-296-E for axial parts. No standard exists for vacuum-formed trays.
- **How to Check**: The assembler has confirmed a feeder for the packaging of each odd-form part.

| Packaging | Strength | Weakness |
| :--- | :--- | :--- |
| Tape and reel | Fastest | Tall or heavy parts shift or break the cover tape |
| Extruded tube | Protects parts, cheap, feeds better than tape | Thin tubes bend and jam |
| Matrix tray | For parts too large or heavy for tape and tube | Few parts per tray, uses feeder space, holds small parts loosely |
| Continuous strip | High volume | Needs a special feeder |
| Bulk | No packaging cost | Hardest to automate, usually needs a bowl feeder, more damage |

<!-- rule: DFA-21 -->
### Manual Steps and Work After Soldering
- **Action**: Remove manual steps from the design, hand soldering first. Go through the rest with the assembly engineer during layout, and reserve access for each.
- **Conditions**: Typical steps: hand-soldered parts, glue, screws and their torque, brackets, wire harnesses, trace cuts and jumper wires, potting, coating, labels.
- **Exceptions / Trade-offs**:
  - On the drawing say that a part is "soldered" and leave the method open, so the assembler can choose.
  - On boards with a very wide mix of sizes, one lead-free oven profile may not melt the paste under the largest package without harming small parts. Be ready to solder that package separately, and ask the assembler what access this needs.
  - If a tall part can be knocked during cable work, for example a large capacitor, plan silicone (RTV) support of a type without corrosive vapor (DFA-30), and let it cure fully. If the board will be coated, agree on material and order with the coater, because silicone can spoil adhesion: [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md). Staking: [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md).
- **How to Check**: Every part and operation outside the main soldering steps is on a list with its reason, tool access and position in the sequence. Nothing on the list could be done by the machines already in use.

<!-- rule: DFA-22 -->
### Tall and Fragile Parts
- **Action**: Avoid parts that break in handling: single inline packages (SIP) and open pin headers higher than 0.5 in (12.7 mm), and memory sockets with plastic latches.
- **Conditions**: Each one adds exposure to handling damage (DFA-07). Shrouded headers are not on the list.
- **How to Check**: Filter the parts list for SIPs and unshrouded headers above 0.5 in and for sockets with plastic latches. Each hit has a reason.

<!-- rule: DFA-23 -->
### Snap-In Parts
- **Action**: Allow for the force when snap-in connectors and similar parts are pushed into the board. Plan a pressing tool, and keep space for it and for support under the board.
- **Conditions**: Pushing hard can damage the part, its neighbors or the board.
- **How to Check**: The part maker's insertion force is known. The assembler has named tool and support, and no part stands where they touch the board.

<!-- rule: DFA-24 -->
### Insertion Order of Through-Hole Parts
- **Action**: On boards with machine-inserted through-hole parts, check that each part can go in with the earlier ones already in place: DIP first, then axial, radial, and last odd-form.
- **Limit / Target** (typical values): DIP bodies are 7.6 or 15.2 mm (0.3 or 0.6 in) wide.
- **Conditions**: Axial tooling is smaller than radial tooling. Radial tooling is made to clear DIP and axial parts. Also agree tooling and registration holes, edge clearance, lead holes, board size and thickness, and leaded or lead-free solder.
- **Exceptions / Trade-offs**: The product drawing overrides IPC and JEDEC recommendations. Review what each deviation does to assembly.
- **How to Check**: Go through the placement in this order with the tool outlines of the assembler. No tool touches a part that is already in.

<!-- rule: DFA-25 -->
### Flux and Cleaning Decision
- **Action**: Decide flux and washing with the assembler; write both on the assembly drawing. Use no-clean without washing unless a table row says otherwise.
- **Conditions**: Omit the wash only if a qualification test shows that it is safe (DFA-28). No-clean is the most common choice; its residue is meant to stay. Rosin fluxes R, RMA and RA must be cleaned off. Water-soluble flux solders very well, but small rests can cause failures: wash it off completely.
- **Exceptions / Trade-offs**:
  - Rows can conflict, for example on a coated or RF board full of BGAs. Then prove on boards that washing and drying reach under the lowest parts, or qualify the exact no-clean flux with the coating or underfill (DFA-39).
  - If a board needs cleaning, choose a cleanable flux. Washing no-clean residue off needs its own trial.
  - No-clean flux fills plated holes less well in the wave: [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md). It needs clean bare boards: [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md).
  - Avoid routing no-clean boards apart after soldering: [panelization-and-board-outline.md](./panelization-and-board-outline.md).
- **How to Check**: The drawing names flux type and "clean" or "do not clean". Each row that applies agrees, or a trial on file replaces it. An unwashed board has the test report of DFA-28.

| Board | Choice | Reason |
| :--- | :--- | :--- |
| None of the rows below | No-clean, not washed | Common process |
| Many BGAs, CSPs, pin or column grid arrays, dense multi-row connectors, low gaps | No-clean | Water does not reach or leave the gaps. Water-soluble flux residue there corrodes, trapped water can short circuits in test |
| Conformal coating or underfill | Water-soluble, washed | No-clean residue hurts adhesion and cure, and can block underfill (DFA-39) |
| RF and microwave, residue on surface traces | Water-soluble, washed (one source: consider it) | Residue changes the dielectric, adds capacitance and leakage |
| High reliability or harsh environment | Settle with the customer whether residue must be removed. If so, use a cleanable flux and check by eye (white or UV light) and ionic test | Leakage, corrosion |
| Probing, inspection or rework matters | A cleanable flux, washed | Residue causes false opens at probes: [dft-and-bringup.md](./dft-and-bringup.md) |
| Parts that cannot be washed | No-clean, or fit them after the wash (DFA-27) | Water or solvent gets in |
| Tight spacing under bias, humid use | Check the risk first | Some water-soluble fluxes promote conductive filaments and acid residue corrodes bare copper: [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md) |

<!-- rule: DFA-26 -->
### Layout for a Washed Board
- **Action**: If the board will be washed, avoid parts with a small gap under a large body and closely packed blocks of such parts. If you cannot, go back to DFA-25.
- **Conditions**: Washing gets harder with part density, pin count, package size and smaller gaps. Parts block the jets and leave still water behind them. Large odd-form parts trap flux and water in corners.
- **Exceptions / Trade-offs**: If an odd-form part is added after the main soldering, prefer a no-clean or low-residue flux for that step. A second wash exposes the finished board to damage. Do not wash with water after a no-clean step, unless a test with that flux has proved the wash: the residue can turn white and gummy and cause corrosion and shorts. Check first that both fluxes agree (DFA-28). If the board will be coated or underfilled, qualify this flux with that product, or keep the product off the joint (DFA-39).
- **How to Check**: Mark all area arrays, multi-row connectors and bodies close to the board. If the board is washed, remove them from trial boards: no residue is left under them. No untested wash with water follows a no-clean step.

<!-- rule: DFA-27 -->
### Parts That Must Not Be Washed
- **Action**: Search every data sheet for "no-clean" or washing limits before choosing a washed process. Fit incompatible parts after the wash, or do not wash.
- **Conditions**: High-pressure water can pass seals and short the part, or corrode contacts later. Ultrasonic cleaning can damage crystal oscillators, bond wires and die attach.
- **Exceptions / Trade-offs**:
  - Doubtful: board-mounted and DIP switches, even if sold as sealed (DFA-38), and IC packages with unsealed fill or vent holes.
  - Water jets can blow off tall chip capacitors and miniature parts with weak joints, or crack their solder joints. Small boards need a basket or carrier, and loading or unloading it can knock parts off.
  - When cleaning by hand, for example with isopropyl alcohol, keep away from sensitive parts. On no-clean boards avoid local cleaning: [prototype-bring-up-and-rework.md](./prototype-bring-up-and-rework.md).
- **How to Check**: For a washed board, the parts list has a "washable" column filled from data sheets. Every "no" is fitted after the last wash in the sequence of DFA-01.

<!-- rule: DFA-28 -->
### Flux Code and Compatibility
- **Action**: Specify flux by its four-character IPC-J-STD-004 code (confirm the current revision). Have paste flux, wave flux and repair flux tested alone and together, on your surface finish and solder mask.
- **Limit / Target** (standard value): Two letters for composition, one for activity, one digit for halides. See the table. ROL0 = rosin, low activity, no halides.
- **Conditions**: The tests are surface insulation resistance (SIR) and electrochemical migration (ECM). They matter most for no-clean, because some no-clean fluxes react together and corrode. Pass limits are not in the sources: [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md).
- **Exceptions / Trade-offs**: For no-clean one source accepts ROL0 and ROL1. Another warns against halogens in no-clean flux, and halides must be cleaned off. Default: ROL0 where residue stays. "RO" alone does not mean the board must be washed: ROL0 is used as no-clean, unlike the older types R, RMA and RA.
- **How to Check**: The drawing or the assembler's process sheet gives a code for each flux. Where residue stays, the code ends in 0, or the test covers the halide flux. A test report covers the combination on this finish and mask. It may come from an earlier job of the assembler.

| Place | Codes |
| :--- | :--- |
| Characters 1 and 2, composition | RO rosin, RE resin, OR organic, IN inorganic |
| Character 3, activity of flux and residue | L low, M moderate, H high |
| Character 4, halides | 0 none, 1 contains halides |

<!-- rule: DFA-29 -->
### Glue Dots Under Surface-Mount Parts
- **Action**: Plan adhesive under surface-mount parts that go through the wave, and under heavy parts on the side reflowed first. Place it between the pads, and leave room so that it cannot reach a pad, lead or end cap, also of the neighbors.
- **Limit / Target** (standard value): Adhesive on a solderable surface that prevents an acceptable joint makes the board unacceptable. Confirm in the current IPC-A-610.
- **Conditions**: Too little adhesive, above all too low a dot, does not hold the part. Too much runs onto the pads. Liquid that separates from it does the same.
- **Exceptions / Trade-offs**: Some adhesives are dissolved after soldering, others stay. If the adhesive must also carry the part under shock or vibration, say so on the drawing.
- **How to Check**: The assembler has checked the gap between the pads and to the next part against its dot size. First boards show no adhesive on pads, leads or end caps.

<!-- rule: DFA-30 -->
### Choosing the Adhesive
- **Action**: Choose by what matters most: strength through soldering, low stress, or easy rework.
- **Limit / Target** (material data): See the table.
- **Conditions**: The adhesive stays in the product. Some epoxies take up moisture and later give off gas that contaminates sensors and other critical surfaces.
- **How to Check**: The adhesive stands the heat and flux of all solder steps after its cure, and all parts allow its cure temperature. If the part must be replaceable, removal was tried.

| Type | Strong points | Weak points |
| :--- | :--- | :--- |
| Thermosetting (epoxy) | Keeps strength in wave and reflow, resists solvents and aqueous cleaners, very little gas on curing | High stress where expansion differs. Removal by scraping can damage the board. Cure from below 100°C up to 125 to 150°C, 1 to 4 h |
| Thermoplastic | Low residual stress, for looser tolerances. Cures cooler and faster, some at room temperature. Easy to remove | Weaker, softens with heat, absorbs liquids, swells, gives off more gas |
| Elastomeric (silicone) | Tough, elastic | Limited use in soldering. Some give off corrosive vapor such as acetic acid |
| Toughened alloy (such as epoxy-nylon) | Strong, resists thermal and mechanical shock | Not stated |

<!-- rule: DFA-31 -->
### Underfill Under Flip Chips
- **Action**: Plan underfill for flip chips where thermal cycling matters. It must fill the whole gap between chip and board.
- **Conditions**: It is applied after soldering, on a clean board (DFA-25). A void next to a joint costs much of the fatigue life, and small changes in material or dispensing matter too.
- **Exceptions / Trade-offs**: Conformal coating is no substitute and must not run under a BGA: [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md).
- **How to Check**: Scanning acoustic microscopy of sample boards shows no voids near the joints.

<!-- rule: DFA-32 -->
### Light-Cured Adhesives and Potting
- **Action**: If assembly would wait for adhesive, potting or gasket material to cure, consider a light-cured one, and make sure ultraviolet light reaches all of it.
- **Conditions**: It cures quickly and can be inspected at once. Material not fully cured can fail early.
- **How to Check**: Draw the light path. No part or opaque wall shades the material, or the channel that holds it is transparent. The lamp meets the brightness in the material's data sheet at that distance.

<!-- rule: DFA-33 -->
### When to Mount Bare Die
- **Action**: Use packaged parts unless a row of the table applies to your product.
- **Conditions**: A bare die can cost less than the packaged part, but the process pays only at very high volume. It also takes more board area than the die itself (DFA-34).
- **How to Check**: For each bare die the file names the yearly volume, the source of tested die and the assembler. For flip chip the assembler confirms that its line, or a separate cell, places the bump size.

| Method | Makes sense for | Needs |
| :--- | :--- | :--- |
| Flip chip | Very high performance or very high volume | Tested good die with plated pillars or bumps, accurate placement. Most substrates are silicon or precision ceramic |
| Wire bond to the board (chip-on-board) | Very high volume with a single IC to connect | Die attach by adhesive or solder, bond pads on the board, cover (DFA-35) |

<!-- rule: DFA-34 -->
### Board Area Around Bare Die
- **Action**: Reserve the frame around each die by attachment method, and more for spreading the signals to vias.
- **Limit / Target** (rule of thumb): See the table. The outline includes only the bond pads on the board. Efficiency = silicon area divided by substrate area.
- **Conditions**: On an ordinary board without redistribution layers, bare chips reach only 20 to 30 percent efficiency, because larger plated holes stand farther out.
- **Exceptions / Trade-offs**: Unreinforced dielectric redistribution layers recover area. Single-sided bare-die boards achieve about half the efficiency of other substrates. Mounting on both sides can restore comparable efficiency. Both sides allow TAB outer-lead bonding or, with special fixtures, wire bonding.
- **How to Check**: Compare chip gaps with the table. Add the gap once per dimension. For centered ordinary TAB, 400 mil + 2 × 75 mil = 550 mil. The illustrated 550–650 mil uses 150–250 mil total. The full 400 mil allowance gives 800 mil (20.32 mm). Confirm spacing and trial-route one die before fixing the outline.

| Method | Chip gap (both margins combined) | Example outline for 400 mil (10.2 mm) die | Example added area | Best efficiency |
| :--- | :--- | :--- | :--- | :--- |
| Flip chip | 15 to 20 mil (0.38 to 0.51 mm) | 415 mil (10.5 mm) | 8% | About 90% |
| Wire bond | 70 to 80 mil (1.8 to 2.0 mm) | 472 mil (12.0 mm) | 39% | 70% |
| Flip TAB | 100 to 120 mil (2.5 to 3.0 mm) | 520 mil (13.2 mm) | 69% | About 50% |
| Ordinary TAB | 150 to 400 mil (3.8 to 10.2 mm) | 550 to 650 mil (14.0 to 16.5 mm) | 89 to 164% | About 50%, in some cases much less |
| For comparison: 196-lead QFP | - | 1,475 mil (37.5 mm) | About 1,260% | - |

TAB = tape automated bonding.

<!-- rule: DFA-35 -->
### Cover Over Wire-Bonded Die
- **Action**: Leave a ring of free board around the bond pads, so the epoxy cover (glob top) can cover die and wires completely and bond to the board beyond them.
- **Conditions**: It must run out only a little past the bond pads. The die adhesive is often thermally conductive to carry heat away. Finish and gold for the pads: [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md).
- **Exceptions / Trade-offs**: Ask the assembler for the width and the bond pad size; the sources give neither.
- **How to Check**: A keepout with the assembler's width surrounds the bond pads on the mounting side, and DRC finds no parts, test points or fiducials in it.

<!-- rule: DFA-36 -->
### Leads, Height and Tilt of Through-Hole Parts
- **Action**: Set hole spacing and drawing notes so that leads bend without strain on the body and the part sits at the right height. Do not let a body sit tight over its own holes: choose parts with molded stand-offs, or add a small heat-resistant spacer.
- **Limit / Target** (standard value, confirm in the current IPC-A-610): See the table. Damage to a lead: at most 10 percent of its diameter.
- **Conditions**: Bends relieve strain when board and part expand differently, above all on large parts. A body tight over a hole seals it; trapped gas keeps solder out or leaves voids.
- **Exceptions / Trade-offs**:
  - An axial body lies between its holes, so it may touch the board. Insulate a bare metal body from the circuitry below, and keep its clearance to any land: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
  - On a tilted axial body, measure the smallest and farthest distance to the board. The tilt allowed varies by class; the sources give no value. Default: the farthest stays within the table maximum; on a part raised for heat the smallest is at least 1.5 mm.
  - Axial parts raised for heat, Class 3: the 1.5 mm minimum contradicts the 0.7 mm maximum. Agree the height with the customer from the current standard.
  - Radial parts may tilt while every electrical clearance holds. LEDs and switches may have to stand straight to fit the enclosure.
  - Spacers: a silicone bumper or a dot of surface-mount adhesive, kept off solderable surfaces and cured before the part goes in, or rework gets difficult.
- **How to Check**: Axial parts: hole-center distance ≥ A + 2 × (L + R + d/2), where A = body length (with beads/welds), L = table straight length, R = tool inner bend radius, d = lead diameter (same units). For raised/spaced parts, lead length below body underside (axial: measured after bending, excluding L, bend, and lead above underside) minus height and board thickness meets required protrusion ([quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md)). Bare metal bodies are insulated from circuitry below and keep electrical clearance to every land, as do tilted radial parts.

| Part | Dimension | Limit |
| :--- | :--- | :--- |
| Axial | Straight lead L from body, solder bead or weld to the start of the bend | At least one lead diameter or thickness, and at least 0.8 mm (31 mil) |
| Axial, normal | Body to board | Target: whole body parallel and touching. At most 3.0 mm (118 mil) in Classes 1 and 2, 0.7 mm (28 mil) in Class 3 |
| Axial that would overheat the laminate | Body to board | At least 1.5 mm (59 mil), with bent or kinked leads. At most 3.0 mm in Classes 1 and 2 |
| Radial, upright | Base to board | 0.3 to 2.0 mm (12 to 79 mil), base parallel. More is only a process indicator, not a reject. The accepted gap varies by class; the sources give no values |

<!-- rule: DFA-37 -->
### Build the First Unit Yourself
- **Action**: Assemble the first engineering unit yourself, even if a company will build the rest. Write down the order of steps as you go.
- **Conditions**: Test subassemblies before they go into the final assembly.
- **Exceptions / Trade-offs**: Parts you cannot solder by hand (DFA-13) can be fitted by the assembler.
- **How to Check**: The build notes answer: Could every screw be reached and tightened with the real tool? Can any part be fitted rotated or in the wrong place? Was any step impossible or out of order? Each problem found has led to a design change.

## Common Pitfalls, Myths & Trade-offs

<!-- rule: DFA-38 -->
### Myths About No-Clean Flux and Sealed Parts
- **Action**: Do not read "no-clean" as "no residue", nor "sealed" as "washable".
- **Conditions**: Every flux leaves residue. No-clean flux is corrosive until soldering heat has activated it. Some switches sold as sealed or fit for water washing have leaked.
- **Exceptions / Trade-offs**: Flux in repair is in [prototype-bring-up-and-rework.md](./prototype-bring-up-and-rework.md).
- **How to Check**: The rework instruction demands that all applied no-clean flux is heated. After a trial wash, "sealed" switches are opened or tested for moisture before they are approved.

<!-- rule: DFA-39 -->
### Coating or Underfill Over No-Clean Residue
- **Action**: Do not put conformal coating or underfill over no-clean residue by default. Use a flux that is washed off.
- **Conditions**: Residue can stop adhesion or cure and make the layer peel. Under a package it can block underfill completely.
- **Exceptions / Trade-offs**:
  - The sources differ: one forbids it, one allows it for a tested pair, one says no-clean "may" need cleaning first. Default: wash. If no-clean cannot be avoided, qualify the exact flux with the exact coating or underfill, on boards that went through the whole assembly process.
  - A small change of either product voids that test.
- **How to Check**: A coated or underfilled board has a washed process in DFA-25 and no later no-clean joint under the coating or underfill. Otherwise a test report names both products as bought today.

<!-- rule: DFA-40 -->
### Joint Count and Board Yield
- **Action**: Estimate the share of good boards from the number of solder joints. If it is too low, cut joints or ask for a lower defect rate.
- **Limit / Target** (rule of thumb): Y = (1 − d)^N, with Y the share of boards without a solder defect, d the defects per joint (1 ppm = 0.000001) and N the joints per board.
- **Conditions**: The rate is an average over all joints. Fine-pitch and wave-soldered joints are worse, so do not use it for one package.
- **How to Check**: Count each soldered connection once. Eight pins on eight pads plus a two-terminal resistor give ten joints. Confirm the assembler's ppm uses one opportunity per joint before calculating or reading the table.

| Joints per board | 40 ppm | 100 ppm | 200 ppm | 400 ppm |
| :--- | :--- | :--- | :--- | :--- |
| 250 | 99% | 98% | 95% | 90% |
| 500 | 98% | 95% | 90% | 82% |
| 1,000 | 96% | 90% | 82% | 67% |
| 2,500 | 90% | 78% | 61% | 37% |
| 5,000 | 82% | 61% | 37% | 14% |
| 10,000 | 67% | 37% | 14% | 2% |
| 20,000 | 45% | 14% | 2% | Near 0% |

<!-- rule: DFA-41 -->
### Large Pads Opposite Each Other
- **Action**: Do not place a large solder pad on the top directly above a large solder pad on the bottom. Offset the footprints slightly. Do not let BGAs or other critical leadless parts overlap at all.
- **Conditions**: Boards with parts on both sides. The pair disturbs heat flow in reflow, and later the two chips can heat each other.
- **Exceptions / Trade-offs**:
  - A slight offset helps against the heat problems in reflow and in operation, but BGAs or leadless parts that still overlap lose joint life. If overlap is unavoidable, take the measures and the test from [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md).
  - Two hot parts do not go back to back. Thermal relief can help with soldering but blocks heat in operation. Both: [thermal-management.md](./thermal-management.md).
- **How to Check**: Overlay both solder mask layers and the package outlines. No large pad lies squarely over another, no hot part over another. The assembler has seen pairs that still overlap in part. Overlapping BGAs or critical leadless parts have a test report.

<!-- rule: DFA-42 -->
### Handling Boards Before Soldering
- **Action**: Hold bare boards and assemblies only at edges without edge connectors. Do not touch solderable surfaces with bare hands, and never stack assemblies. Treat every item as sensitive to static charge, marked or not.
- **Limit / Target** (rule of thumb): People do not feel discharges below about 3,500 V. Such discharges can still damage parts.
- **Conditions**: Skin oil and salt reduce solderability, start corrosion and dendrites, and weaken the bond of coatings. Wear gloves or finger cots for a firm grip.
- **How to Check**: The board has at least one edge, or a panel rail, without connector or parts to hold it by. The build instruction names gloves, grounding and racks.

## Related Topics

- [placement-and-floorplanning.md](./placement-and-floorplanning.md)
- [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md)
- [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md)
- [panelization-and-board-outline.md](./panelization-and-board-outline.md)
- [connectors-press-fit-and-hardware.md](./connectors-press-fit-and-hardware.md)
- [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md)
- [thermal-management.md](./thermal-management.md)
- [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md)
- [decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md)
- [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md)
- [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md)
- [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md)
- [dft-and-bringup.md](./dft-and-bringup.md)
- [prototype-bring-up-and-rework.md](./prototype-bring-up-and-rework.md)
- [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md)
- [design-reviews-and-checklists.md](./design-reviews-and-checklists.md)

## Not Covered Here

- For part spacing and tall-part clearances, consult assembler rules and confirm whether IPC-7352 courtyard guidance applies.
- 0201 and 01005 parts beyond their size: part data sheet and assembler's design rules.
- Wire bond and chip-on-board: bond pad size, cover width. Ask the assembler. Area around a die: DFA-34. Finish: [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md).
- Weight limit for parts upside down in the second reflow, glue dot size, smallest washable gap: ask the assembler.

## Quick Review Checklist

- [ ] The assembler confirmed the table sequence and exceptions in writing, including each part's side and step and any wash. Pin-in-paste parts appear in placement data (DFA-01)
- [ ] Wave-soldered leads exit one side unless the assembler agrees to a documented exception. Each through-hole part fits DFA-14 (DFA-02, DFA-14)
- [ ] Parts on the second side, also capacitors, have a reason the rule accepts; the assembler builds both sides (DFA-03)
- [ ] On the side reflowed first, all but small passives are glued, or the assembler confirmed that they hold (DFA-04)
- [ ] Surface-mount parts on the wave side that no pallet covers are glued, coarse-pitch and rated for the wave: passives, and at most 5 actives or the assembler's number (DFA-05)
- [ ] Use the assembler's scorecard or document example rankings, unscored gaps and reasons for Worst (DFA-07)
- [ ] Values and packages used once or twice, and part types with more than one approved supplier, have a reason; parts without a substitute are marked (DFA-08)
- [ ] Each fine-pitch, bottom-terminated or tiny part, each part with a known high defect rate, and each SIP or unshrouded header above 0.5 in (12.7 mm) or socket with plastic latches has a reason; the assembler confirmed pitches below 0.635 mm (DFA-09, DFA-12, DFA-22)
- [ ] The smallest chip size suits the assembly method or was confirmed; size codes are marked imperial or metric, and bodies match the data sheets (DFA-10, DFA-11)
- [ ] Packages with hidden joints go to an assembler with suitable X-ray and removal tools, or, if hand-built, a placement machine and an oven or hot plate are at hand (DFA-13)
- [ ] Courtyard DRC is clean; every reason for space was checked with the assembler, voltage spacing separately (DFA-17)
- [ ] Like parts share a rotation or have a reason; wave-side parts follow the travel direction (DFA-18)
- [ ] Each odd-form part has a reason and a feeder; surface-mount ones also have answers on pads, paste, tool and weight (DFA-19, DFA-20)
- [ ] The assembler named all parts outside its machine range, each with a planned manual or special step; every manual step has reason, access and place in sequence (DFA-06, DFA-21)
- [ ] The drawing names flux type and whether to clean; each table row that applies agrees or has a trial on file (DFA-25)
- [ ] If washed: parts that must not be washed are fitted after the last wash, trials show no residue under low parts, and no untested wash follows a no-clean step (DFA-26, DFA-27)
- [ ] Every flux has its IPC-J-STD-004 code, without halides where residue stays unless tested, and a test of the combination on this finish and mask (DFA-28)
- [ ] The assembler's glue dot fits between pads and neighbors; adhesive that must carry a part is on the drawing (DFA-29)
- [ ] Flip chips that see thermal cycling have underfill, free of voids near joints on samples (DFA-31)
- [ ] Bare die have volume, tested die, assembler, frame from the table and, if wire-bonded, a keepout for the cover (DFA-33, DFA-34, DFA-35)
- [ ] Hole spacing of axial parts leaves straight lead and bend; heights, also of tilted axial bodies, are within the table; raised Class 3 parts are agreed with the customer (DFA-36)
- [ ] No through-hole body seals its own holes; bare metal bodies are insulated from circuitry below, and they and tilted radial parts keep the electrical clearance (DFA-36)
- [ ] Wash before coating or underfill with no subsequent no-clean joint underneath, or qualify the exact flux and coating or underfill combination (DFA-26, DFA-39)
- [ ] Estimate yield counting each soldered connection once with the assembler's confirmed per-joint defect rate (DFA-40)
- [ ] No large pads or hot parts lie directly opposite each other, and no BGAs or critical leadless parts overlap without a test report (DFA-41)
