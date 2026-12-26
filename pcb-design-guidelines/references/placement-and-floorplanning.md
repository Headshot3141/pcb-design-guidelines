# Placement and Floorplanning

## When to Read This

- You are about to place parts, or a placement routes badly and you must decide what to move.
- You are dividing a board into zones for digital, analog, power, RF and I/O circuits.
- You need the place of a crystal, antenna, regulator, connector, fuse, battery or other bulky part.
- You are setting the board outline, mounting points, card guides, stiffeners or edge keepouts.

Where to start:
- New board: PLC-18, PLC-07 if any circuit connects to a hazardous voltage or must be isolated for safety, PLC-19, then PLC-06, PLC-02 and PLC-01.
- Microcontroller or radio board: PLC-09 to PLC-14.
- Board that goes into an enclosure or card cage: PLC-15 to PLC-26.
- Placement finished, routing not yet started: PLC-05, PLC-20, PLC-27 to PLC-29, then the checklist.

## Core Rules & Quantitative Guidelines

<!-- rule: PLC-01 -->
### Placement Order
- **Action**: Before routing, set each part’s position, rotation and board side in this order.
- **Conditions**: Reserve an area for every group first (PLC-06). When goals conflict, rank them: signal integrity and load distribution with the functional groups kept together, parts of one logic family and voltage together, short traces, and last the fit and flow on the board.
- **Exceptions / Trade-offs**:
  - Sources differ on the best order. One source follows connectors with wireless, mechanically constrained and then sensitive parts. Another places analog parts late. By default, reserve sensitive areas early and place those parts in step 6 or 7.
  - After fixed parts, working inward from the edge is fine if groups and critical nets still decide.
- **How to Check**: Before step 3, lock fixed parts clear of keepouts. Before routing, verify every part is placed. Allow intentional overhangs (PLC-13) only after checking mechanical fit and keepouts. Each part of step 6 stands next to the pins it serves. Decoupling capacitors may stand farther away only as DCP-10 in [decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md) allows: on a close plane pair, or as bulk capacitors behind the nearest one.

1. Parts fixed by mechanics: mounting holes, rails, connectors, switches, panel LEDs, test points that need the board edge. Then fiducials, and tooling holes if the board itself needs them ([panelization-and-board-outline.md](./panelization-and-board-outline.md)). Check all against the keepouts and lock them.
2. ESD protection directly at the connectors. Antennas and radio parts at the board edge (PLC-13).
3. Converters and regulators (PLC-09), then the current sense resistor for the supply current of the whole board, close to where power feeds the board.
4. Test points and indicators that belong to a connector or regulator.
5. The main ICs and groups. Highly interconnected parts stand near each other, but leave room to route between ICs with many connections.
6. The parts that belong to each IC, together with it: decoupling capacitors with their ground vias ([decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md)), crystal, terminations, very fast or low-level circuits.
7. Sensitive analog parts, away from supplies and high-current digital ICs.
8. The rest, with the production test points of the test plan ([dft-and-bringup.md](./dft-and-bringup.md)). Then adjust for manufacture, assembly and test, and move parts apart where they are too close for assembly or repair.

<!-- rule: PLC-02 -->
### Functional Groups Outside the Outline
- **Action**: After the netlist import, sort the parts into functional groups beside the board outline. Build each group around its main part, for example an input connector with its filter parts. Then move whole groups onto the board.
- **Conditions**: Group by function first, by position in the schematic second. A cluster of symbols, or a decoupling capacitor drawn at a pin, normally shows what the circuit designer wants together. Ask for a schematic drawn that way. Cross-probing between schematic and layout speeds this up.
- **Exceptions / Trade-offs**: Groups also ease bring-up and rework, because each circuit sits in one area. If a group does not fit around a keepout, stretch it as little as possible. If the schematic is not grouped, you must know good signal integrity practice yourself.
- **How to Check**: Highlight each schematic block in the layout. Its parts form one area, without parts of another block inside it. Move one IC as a test: its decoupling and termination parts, joined to it as a group in the tool, move with it.

<!-- rule: PLC-03 -->
### Rat's Nest as a Placement Tool
- **Action**: Color each major bus and critical net as in the schematic. Give power and ground pins a color of their own and hide the rat's nest lines of those nets. Then move and rotate parts until the remaining lines are short, cross little and are spread evenly.
- **Conditions**: The rat's nest shows how much wire space the placement asks of the signal layers. Use it to plan the routing so that the wires fit in the fewest layers. Colors also help to orient large parts such as BGAs and to organize gate swaps.
- **Exceptions / Trade-offs**: Hidden power and ground lines still have to be connected. Turn them on again for the completion check, see [layout-setup-and-routing-strategy.md](./layout-setup-and-routing-strategy.md).
- **How to Check**: View the rat's nest without power and ground. No area is packed with lines while another is nearly empty, and no bus could be untwisted by turning a part.

<!-- rule: PLC-04 -->
### Position, Rotation and Channels Within a Group
- **Action**: Put parts with many shared connections close together, and give short signal and power connections priority. Rotate parts to remove crossings. Line up part edges in rows and columns, and the fanout vias too, so that whole buses can pass between them.
- **Conditions**: Where possible, make the board look like the schematic, for example an LED and its series resistor in one line. This makes debugging easier.
- **Exceptions / Trade-offs**:
  - The distance between two ground pins matters less, provided that each has its own short path to a robust ground, best a plane.
  - Do not pack so tightly that routing has no room. Where many signals pass between two parts or leave a small area or connector, draw placeholder traces at their real spacing and set the parts by them. Clocks and differential signals need extra spacing.
  - For a long life under temperature changes, the direction of rectangular parts matters too, see [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md).
- **How to Check**: Count the n signals that must pass each gap between pads or vias. The gap is at least n × trace width + (n + 1) × spacing. Every ground pin reaches the plane by its own short connection.

<!-- rule: PLC-05 -->
### Release of the Placement for Routing
- **Action**: Before routing, check and correct heat, manufacturability, test access, routability and timing in order. For timing, use each driver-to-load path in the planned topology (TLN-01, TLN-14 in [transmission-lines-and-terminations.md](./transmission-lines-and-terminations.md)).
- **Limit / Target** (rule of thumb): Manhattan length = X distance + Y distance between two points. Example: pins 3 in and 2 in (76 and 51 mm) apart need about 5 in (127 mm) of trace.
- **Conditions**: For X and Y routing, typical on dense boards, sum Manhattan lengths between successive points on each path. Include shared segments once per path. Neither total tree length nor just the longest path covers all loads. If the topology is unknown, leave path timing unverified. Delay per length is in [critical-length-reflections-and-noise.md](./critical-length-reflections-and-noise.md). After routing, repeat the timing check with the real lengths.
- **Exceptions / Trade-offs**: If routing reveals misplaced parts, move them and repeat affected checks.
- **How to Check**: All five are on file: a temperature estimate ([thermal-management.md](./thermal-management.md)), the assembler's spacing rules checked by DRC, the test points of the test plan placed on the chosen test side ([dft-and-bringup.md](./dft-and-bringup.md)), a trial fanout of the densest part ([layout-setup-and-routing-strategy.md](./layout-setup-and-routing-strategy.md)), and a timing result for every constrained driver-to-load path.

<!-- rule: PLC-06 -->
### Floorplan With Zones
- **Action**: Before placing parts, draw a block diagram of the board that gives each section a size, a shape and a place, and shows how the sections connect. Use the table. Arrange the sections along the signal flow between the connectors.
- **Conditions**: Keep groups that share a voltage together, so that one plane or plane section reaches all their power pins, see [power-integrity-and-pdn.md](./power-integrity-and-pdn.md). Place digital parts over their ground and power planes.
- **Exceptions / Trade-offs**:
  - No source gives a distance between zones. Use the space you have, and give the largest gaps to the pairs in the last column.
  - An older guide for microcontroller boards puts regulator, microcontroller and harness connector together at one end, joined by wide ground. Other sources keep fast circuits away from connectors. Default: a microcontroller may stand near the power entry, but its crystal and fast nets stay away from every connector that does not carry them.
  - Zones replace a split ground plane, see [grounding-and-return-paths.md](./grounding-and-return-paths.md).
  - If dividing one power layer among many voltages gets too complicated, move groups or add a layer. The layer costs more.
- **How to Check**: Lay the block diagram over the placement. Every part lies in the zone of its group, no digital part lies in the analog zone, and no forbidden pair of the table shares a border without a stated reason.

| Zone | Where | Keep away from |
| :--- | :--- | :--- |
| Connectors, filters, ESD parts | Strip along one board edge (PLC-15) | Fast circuits that do not use the connector |
| I/O circuits | Next to that strip | - |
| Power supplies | PLC-09 | Antennas, RF, sensitive analog. High-speed digital: next to it, never mixed (PLC-10) |
| High-speed digital, processor | Close to its supply | Analog, connectors that do not carry its signals |
| Slow digital | Between high-speed digital and analog | Crystal |
| Analog | Farthest from high-speed logic and supplies, next to its own connector | All digital parts and signals, supplies |
| Crystal and its parts | At the IC it clocks (PLC-11) | Analog, low-speed signals, connectors |
| Antenna, RF | Board edge (PLC-13, PLC-14) | Switching supplies |

<!-- rule: PLC-07 -->
### Isolation Barrier on the Floorplan
- **Action**: If any circuit connects to a hazardous voltage or must be isolated for safety, draw the isolation barrier on the floorplan before placing parts. Put every part wholly on one side of it, except isolating parts and the few others that the clearance file linked below permits across the gap.
- **Conditions**: Two isolated circuits have no DC connection. The width of the gap comes from the safety standard, and which parts and bonds may cross it from [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md). Do this before the outline is agreed, because the gap takes board area.
- **Exceptions / Trade-offs**: The barrier wins over every rule in this file that asks for parts to be close, connectors on one edge, common ground, metal guides or a shared stiffener.
- **How to Check**: List parts with pins on both sides. Independently check all body outlines and pads on both faces against the gap, even for parts with all pins on one side. Allow only the crossings in CLR-07 and CLR-08 (isolators, a safety-certified Class Y capacitor from line to protective earth in the AC input filter and the mains inlet or terminal bringing in protective earth). Never bridge mains to the isolated side directly with a capacitor. Verify pad clearance and creepage separately. Then look at screws, guides, stiffeners, heat sinks and cables: none reaches across the gap or shortens it.

<!-- rule: PLC-08 -->
### Analog Groups in Signal Order
- **Action**: Give analog circuits their own region. Place their parts very close together, starting at the input device and working toward the output device. Put the signal path in one line and hang all other parts off it, like clothes on a line.
- **Conditions**: Place no digital part in the region and route no digital signal through it. Set a performance goal for the analog placement before you start. Analog placement can be far more critical than digital.
- **Exceptions / Trade-offs**: A converter between analog and digital stands at the border of the two zones. Never fold the line back so that the output ends up beside the input.
- **How to Check**: Trace the signal path on the layout from input to output: it runs one way, and input and output are at opposite ends of the group. Highlight the digital nets: none enters the region, except at a converter on its border.

Example, op-amp filter: the two series resistors stand in a straight line into the + input, the capacitor to ground hangs off one side of the line, and the feedback capacitor off the other side, next to the − input.

<!-- rule: PLC-09 -->
### Regulator Position
- **Action**: Choose the place of each regulator from the table. Place a current sense resistor that measures the supply current of the whole board close to where power feeds the board.
- **Limit / Target** (rule of thumb): Board length below 2 × board width where one converter feeds the planes.
- **Conditions**: The DC drop decides which row applies. Calculate it with [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md), at the farthest load.
- **Exceptions / Trade-offs**:
  - The sources disagree. Two put the regulator where power enters the board. Another puts the converter in from the edge, because all current of an end-fed board flows through the plane section nearest the source: a long 20 × 5 in (508 × 127 mm) board missed its drop target even with remote sense. The first suits small currents, the second large ones.
  - A regulator that gets hot heats the microcontroller through the shared copper. Check its power loss first, then leave distance or cool it: [thermal-management.md](./thermal-management.md).
  - Under shock, vibration, twisting or bending, parts near the middle of the board see the greatest strain. Check a heavy converter or inductor there with [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md).
  - The older guide also ties the shield at the common ground area. Decide that bond with [grounding-and-return-paths.md](./grounding-and-return-paths.md), and never tie a circuit that is isolated for safety.
- **How to Check**: Name the row used. The calculated drop from regulator to farthest load, plane and ground together, is within the DC budget of the rail.

| Case | Place |
| :--- | :--- |
| Small board with one main regulator, drop within budget from there | Where power enters. Microcontroller next to the regulator, and a wide solid or gridded ground area joining power entry, regulator and microcontroller |
| High current at low voltage, spread through planes | In from the board edge, never at the end of a long board. The nearer to the middle of its loads, the smaller the drop to the farthest one (our conclusion, no source says it). With remote sense, put the sense point near the board center, between the loads: [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md) |
| Higher intermediate voltage converted on the board | Next to each load, see [power-integrity-and-pdn.md](./power-integrity-and-pdn.md) |

<!-- rule: PLC-10 -->
### Distance Around Switching Supplies and Inductors
- **Action**: Keep each switching supply far from antennas, RF signals, sensitive analog parts and high-speed digital parts, and separate from other switching supplies. Turn nearby inductors at right angles to each other.
- **Conditions**: The fast switching transistor makes the supply a strong noise source. The field of an inductor passes through the middle of its windings, so two inductors at right angles do not couple. Distance and shielded inductors also help.
- **Exceptions / Trade-offs**: A processor needs its supply nearby (PLC-06, PLC-09), and another source keeps the two apart. Default: place the supply as a closed group of its own beside the processor group, never mixed into it. What may run under a supply is in [power-integrity-and-pdn.md](./power-integrity-and-pdn.md).
- **How to Check**: Mark all switching supplies on the floorplan. No antenna, RF or sensitive analog zone borders on one, unless the board size forces it and the reason is recorded. No foreign part stands inside a supply group. For each pair of neighboring inductors the winding axes are at right angles, or both are shielded or far apart.

<!-- rule: PLC-11 -->
### Crystal Next to Its IC
- **Action**: Place the crystal and its load capacitors as close as possible to the oscillator pins of the IC, on short traces with a small loop. Keep every part that does not belong to the oscillator away from the crystal.
- **Limit / Target** (rule of thumb): At least 1 in (25.4 mm) from the crystal to any unrelated part.
- **Conditions**: Related parts are the clocked IC, the load capacitors and the other parts of the oscillator circuit. Most crosstalk problems related to electromagnetic interference center on the crystal, when the victim is too close. Keep above all other ICs, the series inductor of the main supply, analog circuits, slow signals and connectors away.
- **Exceptions / Trade-offs**:
  - The 1 in comes from one older guide for microcontroller boards. Other sources ask only for short connections. If the board is too small for it, give the space first to the parts named above.
  - The loop of oscillator pins, crystal, capacitors and their ground path also decides immunity, see [emc-emi-and-esd.md](./emc-emi-and-esd.md).
  - The older guide folds two loops on two-layer boards. Oscillator: load capacitors on the bottom, back over the traces between IC and crystal. Supply: ferrite bead and decoupling capacitor on the bottom, centrally under the IC, with the bead on the supply side of the capacitor (never between the IC pin and its capacitor) and the supply trace almost directly under the IC's ground lead; see DCP-11 and DCP-31 in [decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md). Use this only without a continuous ground plane on the bottom and if that side is assembled anyway. Otherwise keep the parts on the side of the IC. The local ground area for boards without a plane is in [grounding-and-return-paths.md](./grounding-and-return-paths.md).
- **How to Check**: The guide omits endpoints. Conservative default: measure between nearest body edges in plan view. Record a reason for each unrelated part closer than 1 in. For connectors, supply inductors or analog parts only insufficient board space qualifies.

<!-- rule: PLC-12 -->
### Crystal Load Capacitors
- **Action**: Where required, fit an NP0/C0G capacitor from each crystal terminal to ground. Use the oscillator data sheet recommendation for each external capacitor. The crystal’s specified load capacitance alone does not give either capacitor value.
- **Limit / Target** (rule of thumb): Allow about 2 pF deviation, including any optional 1 or 2 pF reduction for size-dependent pad capacitance to ground.
- **Conditions**: Crystals that need external capacitors. If no external values are given, document the calculation for each capacitor using the microcontroller maker's oscillator design guide.
- **Exceptions / Trade-offs**: One source uses 22 pF on each side as a fixed value, plus a 1 MΩ resistor that is optional if the inverter is guaranteed to oscillate. Treat both as an example, not as a replacement for the data sheet.
- **How to Check**: Check NP0/C0G and compare each listed value with its recommendation or documented calculation. Without either, leave the value unverified.

<!-- rule: PLC-13 -->
### Antenna at the Board Edge
- **Action**: Place each antenna near the board edge. Either let the antenna element stand out over the edge, or remove all planes and pours under the element, on every layer.
- **Conditions**: Antennas on the board, placed right after the connectors, before the area is used up.
- **Exceptions / Trade-offs**:
  - Some antennas need a plane under them, such as those for 77 GHz radar. The antenna data sheet decides.
  - The size of the free area is not in the sources (see Not Covered Here).
  - Do not V-score an edge that a part overhangs, see [panelization-and-board-outline.md](./panelization-and-board-outline.md).
  - The matching network belongs at the antenna, see [impedance-control.md](./impedance-control.md).
- **How to Check**: View each copper layer alone in the area of the antenna element. No plane, pour, ground ring or stitching via is there, unless the data sheet asks for it. The free area equals the drawing in the data sheet. No switching supply is next to it, except as PLC-10 allows.

<!-- rule: PLC-14 -->
### Several Radios and High-Power RF Stages
- **Action**: Place radios on one board far apart. Place the high-power or high-gain RF stage directly before the antenna, and keep any cable in the high-power path short.
- **Limit / Target** (calculated example): 1 dB of loss is about 21 percent of the power: 2 mW of 10 mW, but 2 W of 10 W.
- **Conditions**: Distance matters most when radios transmit at the same time with antennas on the same board. It also keeps the antennas from detuning each other.
- **Exceptions / Trade-offs**: Distance alone is often not enough for radios to work side by side. Plan a coexistence test.
- **How to Check**: Add the loss of cable and connectors between the last RF stage and the antenna, in dB, and convert it to watts at full power. For each pair of radios that can transmit together, the test plan has a coexistence test.

<!-- rule: PLC-15 -->
### Connectors on One Board Edge
- **Action**: Place all connectors along the same edge of the board, turned so that cables plug in from outside the board. Put parts for the outside world and for the user near the board edge.
- **Conditions**: Cables act as antennas. Connectors on opposite ends of a board can form a dipole and cause EMI problems.
- **Exceptions / Trade-offs**:
  - Product design, an industry standard or an isolation barrier (PLC-07) may force a second edge. Then plan the cable measures in [emc-emi-and-esd.md](./emc-emi-and-esd.md). That file also covers what stays away from connectors and how many ground pins they need.
  - Connectors to be wave soldered need a certain direction, see [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md), and a distance from the edge that the assembler names.
  - If the board will be dip coated, connectors that must stay uncoated belong together at the top edge, see [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md).
- **How to Check**: Mark every connector. All are on one edge, or each other one has a written reason and is on the list for the EMC review. Every edge connector opens outward.

<!-- rule: PLC-16 -->
### Room Around Connectors, Cables and Knobs
- **Action**: Leave room for everything that gets plugged in, turned or reached: the mating connector, the bend of its wires, latches, fingers and tools. Fix the positions of knobs first and derive the potentiometer positions from them.
- **Limit / Target** (rule of thumb): The first 1 cm (0.4 in) of cable behind a connector hardly bends. The plastic shell around a cable's connector can easily take up twice the space of the connector itself, in width and in height.
- **Conditions**: Use the outlines of the real cables, because shells differ even within one connector type. All neighboring cables must be plugged in at once.
- **Exceptions / Trade-offs**:
  - Hand-soldered connectors need room for the iron, or the plastic housing melts.
  - Ribbon and flat flex connectors need access to latch or tabs, if possible without a tool.
  - Two potentiometers may clear each other and still rub once their knobs are on.
  - Keep high voltage and hot parts out of reach of fingers. For high voltage see [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md). Access for rework: [prototype-bring-up-and-rework.md](./prototype-bring-up-and-rework.md).
- **How to Check**: Draw shells and knobs as outlines on an assembly or mechanical layer by default, also for connectors inside the board area; put them on silkscreen only where AOI and silkscreen rules allow (leave outlines off silkscreen on AOI boards, and keep ink off pads, mask openings, vias and non-plated holes; see FPT-27 and FPT-32 in [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md)). No outlines overlap. In the 3D model, plug every cable with its stiff first 1 cm. Go through the assembly order: each latch can still be reached at its step. No high voltage or hot part lies where a finger goes.

<!-- rule: PLC-17 -->
### Cable Routes Inside the Enclosure
- **Action**: Plan where every internal cable and harness runs while the requirements are still open, together with the mechanical engineer. Do not let a cable fold over the oscillator or microcontroller after final assembly.
- **Conditions**: Allow for thickness, number of wires, and stranded or solid wire. The cable must be long enough to connect with the device pulled apart, and its slack needs a place once the device is closed. The zones of PLC-06 also apply to the space inside the enclosure, above all the distance of the oscillator from analog circuits, slow signals and connectors.
- **Exceptions / Trade-offs**:
  - Cable channels in the enclosure are best for the assembler, because the route is clear and wires get pinched less. Otherwise bundle the cables.
  - With many internal cables, above all flat flex or thin ribbon cables, consider a rounded board outline. A sharp corner can cut a cable when the enclosure is screwed shut.
  - Keep cables out of the airflow to hot parts, see [thermal-management.md](./thermal-management.md).
- **How to Check**: In the 3D model or a mock-up, follow each cable with the enclosure open and closed. None crosses the crystal or microcontroller, a sharp board corner, a screw boss or an air path to a hot part, and each slack loop has a marked place.

<!-- rule: PLC-18 -->
### Mechanical Limits Before Placement
- **Action**: Collect every row of the table before placing parts. Import the outline, holes and fixed parts from the mechanical file (.dxf, .emn or similar) onto a nonfunctional layer and convert them. Set keepouts as areas that the DRC checks.
- **Conditions**: Import avoids typing errors. First check whether an industry standard (computer, telecom, medical, military) fixes size, shape, mounting or connector positions.
- **Exceptions / Trade-offs**: An enclosure as small as possible can force tightly integrated, expensive parts that cost more than the enclosure saves. Agree the board area before fixing the parts list, and check price, volume and lead time of each part first. When changing a part, compare the full processing cost.
- **How to Check**: Each row of the table has a value, a file or a written "none". Place a test part in each keepout: the DRC reports it.

| Item | What to settle |
| :--- | :--- |
| Outline | Size, curves, cutouts, slots, thickness, tolerances |
| Position in the product | Whether the board is complete in itself, a module, or part of something larger. How, when and in which direction the board goes in, which side is top, whether cables must be plugged in before |
| Mounting | Holes, fasteners, degree of support, horizontal or vertical (dust, moisture), existing hardware |
| Fixed parts | Connectors, switches, displays |
| Keep-in and keepout areas | With height limits by area, on both sides |
| Access | Removal, repair, maintenance |
| Test and production features | Test side, with room for test pads, tooling holes and the height limits of the fixture ([dft-and-bringup.md](./dft-and-bringup.md)). Fiducials ([panelization-and-board-outline.md](./panelization-and-board-outline.md)). A free spot for a strain gauge at each critical BGA ([solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md)) |
| Surroundings | Heat, EMC, shock and vibration, humidity, salt, dust, altitude, radiation |
| Assembler's machines | Greatest board width and part height in the reflow oven ([reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md)) and in inspection ([dft-and-bringup.md](./dft-and-bringup.md)) |

<!-- rule: PLC-19 -->
### Exchange With the Mechanical Engineer
- **Action**: Trade placement data with the mechanical engineer early and repeatedly. Begin with the grouped circuits, then the mounting holes, then the outline, and repeat the 3D check of the next assembly during placement.
- **Limit / Target** (rule of thumb): Expect three rounds during placement.
- **Conditions**: Send realistic part shapes at their exact positions, not blocks, above all for items such as RF housings.
- **Exceptions / Trade-offs**: A STEP file holds nominal sizes and no tolerances: send those separately. Rigid demands from either side can lock both into a design that cannot be finished.
- **How to Check**: Each round has a date, a 3D file and a list of tolerances. The outline and hole positions in the layout equal those of the last mechanical file.

<!-- rule: PLC-20 -->
### Fit Check in 3D and on Paper
- **Action**: Before fabrication, export the board with complete 3D models of all parts to the mechanical CAD and check the fit. Also print the layout at 1:1, or 3D print the board, and lay real parts on it.
- **Limit / Target** (calculated example): Use the worst-case size. For a part of 5 ± 0.5 mm (200 ± 20 mil) under an enclosure 6 mm (240 mil) above the board, model 5.5 mm. If the part must reach a height, model 4.5 mm.
- **Conditions**: Check part height, connector overhang, screw holes, and how far through-hole leads stick out below the board.
- **Exceptions / Trade-offs**: A nominal model that fits proves nothing about the tolerance limits. The part above keeps 0.5 mm (20 mil) at its largest, not 1 mm, before the tolerances of enclosure and mounting.
- **How to Check**: List every part that is close to a height limit or must reach one, and calculate each at worst case. On the print, holes match the housing, parts match their footprints, and connectors have the right direction and pin 1.

<!-- rule: PLC-21 -->
### Board Outline
- **Action**: Give the board an outline that fits the enclosure in only one position, also when turned over, for example a rectangle that is clearly not square, with one corner cut off. Shape the groove or pocket of the enclosure to match.
- **Conditions**: If the groove keeps its full corner, the cut corner prevents nothing. A square board with one corner cut evenly (same length off both edges) still fits when turned over: cut clearly unequal lengths off the two edges, or add a second feature.
- **Exceptions / Trade-offs**:
  - Where one converter feeds the planes, keep the length below 2 × the width (PLC-09).
  - Size and shape set how many boards fit on a production panel ([panelization-and-board-outline.md](./panelization-and-board-outline.md)), and low-cost fabs have a price step at a certain size ([fabrication-cost-and-yield.md](./fabrication-cost-and-yield.md)). Check both before fixing the outline.
- **How to Check**: Turn and flip the outline in the 3D model of the enclosure. It goes in only one way.

<!-- rule: PLC-22 -->
### Board Support Points
- **Action**: Support the board so that it never bends under the loads in use and no part of it hangs free like a diving board. Fix the places of standoffs and screw bosses with the mechanical engineer before placing parts.
- **Limit / Target** (rule of thumb for boards held by screws, clips or standoffs): Support within 25 mm (1.0 in) of the edge on at least three sides. Boards 0.7 to 1.6 mm (28 to 63 mil) thick: a support at least every 100 mm (3.9 in).
- **Conditions**: Consider the loads in use, such as a person standing on a scale. A thick board with light parts needs other fasteners than a simple board with heavy parts. In complex cases use finite element analysis.
- **Exceptions / Trade-offs**:
  - Where temperature cycling wears out the solder joints first, the board needs some freedom to bend. Do not add supports or stiffeners beyond what the mechanical load needs: [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md).
  - No usable value exists here for thicker boards or for the distance of a fastener from the board edge. Settle both with the mechanical engineer.
  - Do not carry transformers, supplies or large modules on the board alone. Heavy parts and vibration are in [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md).
  - Keep parts and traces clear of the holes, see [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md). Whether a screw also connects ground to the chassis is in [grounding-and-return-paths.md](./grounding-and-return-paths.md).
  - A small module potted in resin needs little support inside the module. Plug-in boards: PLC-24.
- **How to Check**: On the outline, mark a strip of 25 mm along each edge: at least three strips hold supports. Measure the largest distance between neighboring supports. Every screw head can be reached by PLC-23. If temperature cycling dominates, each support or stiffener beyond the limits above names its load.

<!-- rule: PLC-23 -->
### Access to Screws
- **Action**: Place mounting holes so that a screwdriver reaches every screw with nothing taken apart and nothing covering its head.
- **Exceptions / Trade-offs**: If this is impossible, work out the order of assembly and disassembly while choosing the screw positions, so that the product can still be put together.
- **How to Check**: In the 3D model, place a cylinder of the tool's diameter over each screw head, up to the outside. It touches nothing, or the written assembly order drives that screw before the covering part goes in.

<!-- rule: PLC-24 -->
### Plug-In Boards and Card Guides
- **Action**: Hold a plug-in board on all sides: the connector on one edge, guides on two sides, and on the free edge a handle or a restraining bar if the board can flex or bow. Fix the bar at its ends to the card cage.
- **Conditions**: Board dimensions must be accurate enough for guides and connector to line up. Ask the makers of guide and connector for the tolerance. Bow and twist limits can differ from those of a screwed board.
- **Exceptions / Trade-offs**:
  - Do not use loose guides where there is shock or vibration, because they let movement grow. A spring-loaded or clamping guide can be enough to cure a resonance.
  - Metal guides can also shield the board edge. They are then conductors at chassis potential, see [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
  - Forcing a warped board into the cage can crack joints, see [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md).
- **How to Check**: For each of the four edges, name what holds it, or show that the free edge cannot flex or bow. For a product with a shock or vibration requirement, the board has no play in its guides.

<!-- rule: PLC-25 -->
### Area for Retainers and Extractors
- **Action**: Choose the board retainer and extractor together with the board, and reserve their area, holes and notches before placing parts.
- **Conditions**: Retainers can take board area away from parts and traces and can add significantly to the cost. Some are fitted to the board, others are part of the card cage. Most extractors are molded plastic levers that turn on a pressed-in pin, and many need little space. They protect board and connector when the board is pulled.
- **Exceptions / Trade-offs**: Compare extractors by the points in the list below.
- **How to Check**: The keepout of retainer and extractor, through its full movement, is in the layout on both board sides, and no part or trace lies in it.

Points: fastening area; effect on the spacing between boards in the cage; mounting holes, clearance holes and notches; size, also when stored in the equipment; permanently riveted or not; flanges needed on the cage; fit with other board sizes and thicknesses; piece price and design cost; access to engage it.

<!-- rule: PLC-26 -->
### Stiffeners and Gaps for Flexing
- **Action**: Plan a stiffener for a physically large board, so that it stays flat before, during and after assembly. Leave a gap between neighboring boards, and between board and enclosure, that is larger than the bending of both.
- **Conditions**: Boards that touch when they flex can short to each other or to the enclosure. No source gives a board size or a gap.
- **Exceptions / Trade-offs**:
  - A loose stiffener is not acceptable. If it is held by solder, the solder must wet it well. Markings and coatings on it must be permanent.
  - Direction matters: a rib placed the wrong way makes bending worse, see [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md).
  - At any voltage that needs a clearance, that clearance must remain while the board is bent, see [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **How to Check**: Take the largest deflection from the mechanical analysis or a test under load. Gap minus the deflection of both parts, at worst-case part height (PLC-20), stays above zero and above any required clearance. Ask the assembler whether the bare board needs a stiffener in the oven.

<!-- rule: PLC-27 -->
### Large Packages Spread Over the Board
- **Action**: Spread large packages and other parts with much thermal mass evenly over the board area. If both sides carry large parts, balance the sides too. Do not cluster many BGAs in a small area on one side of a thin board.
- **Conditions**: Packages shrink less than the board when it cools from reflow and pull it into a curve. More thermal mass on one side makes this worse. Also balance the copper of the board, see [stackup-and-materials.md](./stackup-and-materials.md).
- **Exceptions / Trade-offs**:
  - Balancing the sides does not mean back to back. A BGA or other critical leadless part directly behind another can cut joint life to half or less, so avoid it. If an overlap cannot be avoided, offset the two, share no through vias and prove the life with a temperature cycling test, see [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md).
  - Hot parts do not go back to back either, and they need spacing: [thermal-management.md](./thermal-management.md).
  - Balance is no reason to fill a second side that is otherwise empty (PLC-28).
  - On boards that see vibration or shock, large critical parts avoid the center and clamped edges. The best positions are in the solder joint file linked above.
- **How to Check**: Overlay both sides. No BGA or other critical leadless part overlaps another, or the two are offset, share no through via and passed a temperature cycling test. Divide the board into quarters and compare number and size of large packages: no quarter holds most of them without a stated reason.

<!-- rule: PLC-28 -->
### Choosing Parts for the Second Side
- **Action**: Keep all parts on one side if they fit and work there. If not, move small similar parts such as resistors and capacitors first, but not high-frequency decoupling capacitors that have a usable spot on the side of their IC. Check each candidate for mechanical fit, electrical performance, heat and assembly.
- **Conditions**: Reserve room for vias and test points, because parts on opposite sides compete for the same area. Design and test become much more complex.
- **Exceptions / Trade-offs**:
  - Terminations and decoupling capacitors that find no usable spot on the side of the IC can be an electrical reason to use the second side. With a close plane pair near the IC side, spots farther out on that side count as usable for a capacitor: distance costs little there. On the far side it has longer vias and more inductance. For both, and for the two-layer bottom-side fold-back exception (also noted with oscillator load capacitors in PLC-11), see DCP-10 and DCP-11 in [decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md).
  - Small parts directly behind a large package are allowed, but they can crack or lose joint life. Include them in the temperature cycling test: [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md).
  - Whether the second side pays off against a larger board, and what may go on it, is in [dfa-and-assembly.md](./dfa-and-assembly.md). What tall parts do in the wave is in [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md); ask the assembler for the height limit.
  - If the body of a leaded part, such as a large round capacitor, keeps its pins far from their targets, placing it on the opposite side can bring the pins close. Weigh this against the added assembly cost.
  - For transmission X-ray, nothing may stand opposite dense parts such as transformers, see [dft-and-bringup.md](./dft-and-bringup.md).
- **How to Check**: For each part type on the second side, all four points have an answer, and the assembler has agreed. Each high-frequency capacitor there had no usable spot on the side of its IC, also not farther out if the board has a close plane pair near that side, or follows the two-layer exception in DCP-11 ([decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md); see also PLC-11). The qualification plan names the small parts behind large packages. A fanout trial shows space for every via and test point under the parts.

<!-- rule: PLC-29 -->
### Free Strips Along the Board Edges
- **Action**: Keep parts, including overhanging bodies, out of a strip along the two parallel edges by which machines carry the board or panel. Ask the assembler for the width each machine needs and use the largest.
- **Limit / Target** (rule of thumb, confirm with your assembler): Typically at least 3 mm (0.12 in) on the parallel edges for automated inspection lines. No source gives a width for soldering.
- **Conditions**: Boards assembled by machine. Add tolerance for movement of the board on the chain and for differences in pin-chain length between machines. Boards with parts on both sides need the strip most, because parts on the underside leave only the edges for the conveyor to hold.
- **Exceptions / Trade-offs**:
  - If parts must stand closer to the edge, put the strip on panel rails or a removable edge, see [panelization-and-board-outline.md](./panelization-and-board-outline.md).
  - A single-sided board can ride on a mesh belt in reflow. A double-sided one needs a carrier there.
  - Other edge limits apply as well. Copper: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md). Ceramic capacitors and other parts sensitive to bending, near edges, tabs and holes: [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md). Tall parts near V-grooves: panelization file above.
- **How to Check**: Draw the strip on both sides of the board or panel and run DRC for part bodies in it. The assembler has confirmed width and transport edges.

| Machine | What touches the edge | Width |
| :--- | :--- | :--- |
| Reflow oven, edge-hold conveyor | Pins on a chain at each side | Ask the assembler |
| Wave machine | Fingers that grip the edge. They must not reach SMT parts that are already soldered | Ask the assembler |
| Inspection line | Clamps or belts | Typically at least 3 mm |

<!-- rule: PLC-30 -->
### Free Strip for a Center Support in the Oven
- **Action**: Ask the assembler whether the reflow oven holds the board in the middle with a cable or third chain. If so, keep a strip on the bottom of the board or panel free of parts, along the direction of travel.
- **Conditions**: Large or thin boards that would sag. The support touches the bottom over the whole length of the oven.
- **Exceptions / Trade-offs**: The board stays cooler in the shadow of the support, so avoid parts that are hard to heat right above it.
- **How to Check**: The assembler's answer is on file. If there is a support, its width and position are drawn as a keepout on the bottom, and DRC finds no part in it.

<!-- rule: PLC-31 -->
### Space for Bulky Parts
- **Action**: Check area and height of capacitors, inductors, batteries and memory modules against the enclosure before fixing the floorplan. Reserve area for the whole circuit, not only for its main part.
- **Limit / Target** (typical values): See the table.
- **Conditions**: If a bulk capacitor is too tall, consider a low-profile polymer aluminum type. Heavy parts also need free area for adhesive, a clip or a bracket. The weight limit is in [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md).
- **Exceptions / Trade-offs**: If area or height is short, a switching regulator with a higher frequency needs less inductance, so its inductor is smaller. Ripple falls too, but efficiency gets slightly worse.
- **How to Check**: Place the real footprints with courtyard and height on the outline. For the battery add holder, tolerance and wiring from their data sheets. For each part above the weight limit, the area of its support is drawn.

| Part | Size or range |
| :--- | :--- |
| Ceramic capacitor | Small. Available up to about 100 V and about 50 µF |
| Aluminum electrolytic | About 0.1 µF to several farads, also at higher voltage, such as 1 µF at 400 V. Large, many are tall |
| Film capacitor | Larger still, few surface-mount types |
| Cylindrical lithium cell | The name gives the size. 18650 = 18 mm (0.71 in) diameter, 65 mm (2.56 in) long, bare cell. Flat and coin cells come in many sizes |
| Four 184-pin DDR memory modules (old type, example of the method) | Socket 6 × 0.6 in (152 × 15 mm) each. With the Vtt supply and the end of the controller 4 × 7 in (102 × 178 mm); the source also uses 5 × 7 in (127 × 178 mm), so reserve the larger |

<!-- rule: PLC-32 -->
### Fuse Holder and Fuse Access
- **Action**: Use a fuse holder instead of a soldered fuse if space, height, fuse size and budget allow, even if the user cannot reach it. Plan the clearance and the steps needed to change the fuse while the enclosure is being designed.
- **Conditions**: A soldered fuse must be desoldered to replace it. Holders exist for surface mount and through-hole.
- **Exceptions / Trade-offs**: A holder adds height and a part, and is not made for every fuse. Small surface-mount fuses save space but carry less current. Fuse rating: [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md). Distances around parts at hazardous voltage: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **How to Check**: Write down the steps to change the fuse and go through them in the 3D model, including the tool or fingers. For a soldered fuse, the reason against a holder is noted.

<!-- rule: PLC-33 -->
### One Layout for Several Product Versions
- **Action**: If product versions differ only in a few extra features, lay out the most complete version and mark the parts that a simpler version omits as DNP (do not populate) in its parts list.
- **Conditions**: Use families of parts that share footprint and pinout, such as memories of different size. Then a version change needs only one other feeder and other firmware.
- **Exceptions / Trade-offs**: A pull-down resistor on a spare processor pin, fitted or not, can tell one common firmware which version it runs on. Footprints for trial parts and links through empty footprints are in [prototype-bring-up-and-rework.md](./prototype-bring-up-and-rework.md).
- **How to Check**: For each version, compare the parts list with the layout: every footprint is either fitted or marked DNP. In the schematic of each version, no connection that is still needed runs through an empty footprint.

## Common Pitfalls, Myths & Trade-offs

<!-- rule: PLC-34 -->
### Placing Parts From the Netlist Alone
- **Action**: Do not place parts by shortest rat's nest lines alone. Let schematic groups, critical nets and fixed parts decide first (PLC-01, PLC-02).
- **Conditions**: The netlist treats all parts and nets as equally important.
- **Exceptions / Trade-offs**: Within a group, after critical nets are settled, short lines are a good guide (PLC-03). Careless placement moves the work into routing and causes problems with the supply, signal integrity, EMC and assembly.
- **How to Check**: List the critical nets and noisy parts. For each, someone can state why it stands where it does, other than "the lines were short".

<!-- rule: PLC-35 -->
### Myth: A Small Converter IC Makes a Small Supply
- **Action**: Compare switching regulators by the area of the complete circuit, inductor included, not by the size of the IC package.
- **Limit / Target** (rule of thumb): The inductor can be as large as the IC or larger.
- **Conditions**: Makers advertise the package size and leave out the inductor. Selection tools of some makers can sort their parts by total layout area.
- **Exceptions / Trade-offs**: A higher frequency shrinks the inductor (PLC-31). For the arrangement follow the maker's layout, see [power-integrity-and-pdn.md](./power-integrity-and-pdn.md).
- **How to Check**: Place IC, inductor and all capacitors of the maker's example circuit on a trial board, and compare that area between the candidates.

<!-- rule: PLC-36 -->
### Keepouts That Clear the Pin but Not the Pad
- **Action**: Check each mechanical keepout against the full pads and solder of the fixed parts, not only against their pins.
- **Conditions**: Mechanical drawings sometimes show pins alone, and the pads are larger.
- **Exceptions / Trade-offs**: Voltage can demand more than avoiding contact, see [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **How to Check**: Import keepouts and run DRC against pads and bodies on both sides. Check the maximum solder extent as well. If CAD omits it, overlay the assembler’s dimensioned solder envelope on the keepouts. Without dimensions or an equivalent check, leave solder fit unverified. Send the mechanical engineer the pad outlines of every fixed part.

## Related Topics

- [layout-setup-and-routing-strategy.md](./layout-setup-and-routing-strategy.md): steps before and after placement, grids, trial fanout, routing order
- [thermal-management.md](./thermal-management.md): spacing of hot parts, airflow
- [power-integrity-and-pdn.md](./power-integrity-and-pdn.md): regulator layout, what may run under a supply, voltage areas
- [grounding-and-return-paths.md](./grounding-and-return-paths.md): one ground plane for all zones, chassis bond
- [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md): isolation barrier, edge and hole keepouts, hardware
- [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md): heavy parts, vibration, mirrored BGAs, small parts behind large packages, parts sensitive to bending
- [dfa-and-assembly.md](./dfa-and-assembly.md): second side, part spacing and orientation
- [emc-emi-and-esd.md](./emc-emi-and-esd.md): connectors, filters, ESD parts
- [dft-and-bringup.md](./dft-and-bringup.md): test plan, test side, test points, room for the fixture

## Not Covered Here

The sources give little or nothing on these subjects. Use the document named.
- Switching regulators: order of input capacitor, switch, diode and inductor, size of the switching node, any distance. Use the regulator datasheet's layout section and the vendor's layout application notes.
- Battery and charger layout: only the power entry and the size of a cell are covered. Use the charger and fuel-gauge IC datasheets, the cell maker's rules and IEC 62133.
- Crystals: calculation of the load capacitors, guard, planes under the crystal, small surface-mount crystals. Use the microcontroller hardware design guide and the crystal datasheet.
- Op-amp layout beyond PLC-08: op-amp datasheet, layout section.
- Chip antennas: size of the free area and of the ground, distance to battery, display and enclosure. Use the antenna or radio-module datasheet.
- Capacitive touch and MEMS sensors: touch controller and sensor datasheets.
- RF amplifiers, low-noise amplifiers, filters and couplers beyond PLC-14: RF part datasheet and its evaluation board layout.
- Radio modules and castellated modules (Wi-Fi, BLE, GNSS): module datasheet and hardware integration guide.
- Distances between zones, the distance of a fastener from the board edge, and the support interval of boards thicker than 1.6 mm (63 mil).

## Quick Review Checklist

- [ ] Every mechanical item has a value, a file or a written "none", and keepouts are checked by DRC (PLC-18)
- [ ] Mechanically fixed parts were placed first, checked against keepouts and locked. All parts are placed and overhangs are intentional and fit (PLC-01)
- [ ] Each functional group forms one area, and decoupling and termination parts move with their IC (PLC-02)
- [ ] With power and ground hidden, the rat's nest is spread evenly (PLC-03)
- [ ] Every channel between parts is wide enough for the signals that must pass (PLC-04)
- [ ] Heat, manufacturability, test access, routability and Manhattan-length timing for each constrained path were checked before routing (PLC-05)
- [ ] A block diagram shows the zones, and no digital part lies in the analog zone (PLC-06)
- [ ] Mark barriers before placement. Check pins, full pads and bodies on both faces, even with all pins on one side. Allow only CLR-07/08 crossings. Check pad clearance and creepage separately. No screw, guide, stiffener, heat sink or cable shortens or bridges the gap (PLC-07)
- [ ] Analog circuits run one way from input to output (PLC-08)
- [ ] The regulator position follows from a calculated DC drop, and no high-current converter feeds a long board from one end (PLC-09)
- [ ] No antenna, RF or sensitive analog zone borders on a switching supply, unless the board size forces it and the reason is recorded; neighboring inductors are at right angles, shielded or far apart (PLC-10)
- [ ] The crystal is at its IC, and every unrelated part closer than 1 in (25.4 mm) body to body has a recorded reason (connectors, supply inductors and analog parts only for lack of space) (PLC-11)
- [ ] Each required external crystal capacitor is NP0/C0G and within about 2 pF of its recommended or, if absent, documented calculated value (PLC-12)
- [ ] Each antenna is at the edge, and overhangs it or has no plane, pour, ground ring or stitching via under its element on any layer, unless its datasheet asks for it (PLC-13)
- [ ] The high-power RF stage is directly before the antenna, and radios that transmit together have a coexistence test (PLC-14)
- [ ] All connectors are on one edge, or the others have a reason and are in the EMC review (PLC-15)
- [ ] All cables can be plugged in at once, latches and knobs can be used, and no high voltage or hot part lies where a finger goes (PLC-16)
- [ ] No internal cable crosses the oscillator or microcontroller, and slack has a place (PLC-17)
- [ ] The 3D check used worst-case part sizes, and tolerances were sent apart from the STEP file (PLC-19, PLC-20)
- [ ] The board fits the enclosure in only one position, also when turned over (PLC-21)
- [ ] A board held by screws, clips or standoffs has support within 25 mm (1.0 in) of the edge on at least three sides, and every 100 mm (3.9 in) or less if 0.7 to 1.6 mm thick; for thicker boards the interval is agreed with the mechanical engineer (PLC-22)
- [ ] Every screw can be reached, or the assembly order allows for it (PLC-23)
- [ ] On plug-in boards something holds each of the four edges, or the free edge cannot flex; no loose guides where there is shock or vibration (PLC-24)
- [ ] Gaps to other boards and the enclosure remain when the board bends, and stay above any clearance the voltage requires (PLC-26)
- [ ] Large packages are spread out, and no BGA or other critical leadless part overlaps another, unless the two are offset, share no through via and passed a temperature cycling test (PLC-27)
- [ ] Parts on the second side were agreed with the assembler, and vias and test points still have room; each high-frequency capacitor there had no usable spot on the side of its IC (with a close plane pair near that side, not even farther out) or follows the two-layer exception in DCP-11 ([decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md); see also PLC-11) (PLC-28)
- [ ] Transport edges have a free strip with the assembler's width, on the board or on rails (PLC-29)
- [ ] The assembler was asked about a center support in the oven (PLC-30)
- [ ] Bulky parts were checked with real footprints and heights, and supplies with their inductor (PLC-31, PLC-35)
- [ ] The steps to change a fuse were checked in the 3D model (PLC-32)
- [ ] Both faces’ keepouts clear bodies, full pads and maximum solder extent. Without dimensions or equivalent checks, leave solder fit unverified (PLC-36)
