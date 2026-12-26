# Clearance, Creepage and Spacing

## When to Read This

- Your board carries mains, high voltage, or two circuits that must stay electrically isolated.
- You need the distance from copper to the board edge, a cut line, a hole, a screw, a heat sink or a chassis.
- You have a breakdown figure (V/mil, kV, flashover chart) or a hipot requirement and want to know what it means for the layout.
- You are checking what altitude, coating, solder residue or fabrication faults do to a spacing (CLR-11, CLR-12, CLR-23, CLR-27).

**This file gives no spacing for a given voltage.** The sources have no such table. CLR-04 says how to get the number and which standards to open.

Where to start:
- High-voltage or mains layout: CLR-04, CLR-05, CLR-01, CLR-02, CLR-09 to CLR-12, CLR-18, CLR-19, CLR-21, CLR-22, CLR-27. For mains also CLR-08, even if nothing is isolated: it forbids bonding the mains side to the chassis and names the two exceptions. Add the isolation rules below if any part of the circuit is isolated.
- Isolation barrier: CLR-07, CLR-08, CLR-04, CLR-10.
- Copper to edges, holes and screws, on any board: CLR-16 to CLR-21. Where the voltage matters, CLR-04 applies as well.
- Hipot test or a V/mil figure: CLR-13, CLR-24, CLR-25, CLR-26.

## Core Rules & Quantitative Guidelines

<!-- rule: CLR-01 -->
### Measuring Clearance and Creepage
- **Action**: Measure clearance and creepage separately and check each against its own limit. Clearance is the shortest path between two conductive parts through air. Creepage is the shortest path along the surface of the insulation, including through holes and connectors and around components.
- **Conditions**: Needed whenever the product must meet a safety standard, above all a medical one. Measure from conductor to conductor, and from each conductor to the outer surface of the enclosure (CLR-09).
- **Exceptions / Trade-offs**: Meeting one limit does not prove the other. Clearance guards against breakdown of the air. Creepage guards against leakage and arcs along a dirty or damp surface: high-voltage traces attract dust, and dust holds moisture.
- **How to Check**: For each pair of circuits whose voltage difference matters for safety (CLR-04), and from each hazardous conductor to the outside of the enclosure, find the closest points. Write down two numbers: the shortest path through air, which goes over a rib and not through it, and the shortest surface path. Compare each with its own standard limit. Report two results per target, both unverified if both paths lack evidence.

<!-- rule: CLR-02 -->
### Grooves, Slots and Ribs in the Path
- **Action**: Follow the surface contour when you measure creepage across a groove, slot or rib. Do not credit a groove or slot with extra clearance, because the air path still goes straight across it.
- **Limit / Target** (standard value, as drawn in the source; confirm against the current standard revision): In a V-shaped groove the creepage path follows the sides only down to where the groove is 1 mm (39 mil) wide, then crosses there.
- **Conditions**: Insulation between two live parts. See the table. The source gives no conditions for the 1 mm, and no minimum width for a groove with parallel sides. Take both from the applicable safety standard before you count a slot.
- **Exceptions / Trade-offs**: Creepage is the shortest surface path, so also check the way around the ends of a slot. A slot that is too short gains nothing.
- **How to Check**: Draw the shortest surface path on a cross-section and on the top view, around the slot ends. Use the shorter one. If you count a slot or groove for creepage, confirm that its width meets the minimum in the standard and the fab's routing limits, see [panelization-and-board-outline.md](./panelization-and-board-outline.md).

| Feature | Clearance path | Creepage path |
| :--- | :--- | :--- |
| Groove with parallel sides | Straight across | Down one side, along the bottom, up the other side |
| V-shaped groove | Straight across | Down the side to the 1 mm wide point, across, up the other side |
| Rib | Straight lines over the top of the rib | Up one side of the rib and down the other |

<!-- rule: CLR-03 -->
### Conductor Spacing Is Edge to Edge
- **Action**: State and check spacing from copper edge to copper edge at the closest point, not from centerline to centerline. Include external annular rings.
- **Conditions**: All isolated conductors on a layer. Too little spacing can cause leakage or change the circuit's capacitance.
- **Exceptions / Trade-offs**: Conductor cross-sections are usually not uniform in width, so the closest point can be nearer than the drawn nominal (CLR-27).
- **How to Check**: Confirm that every spacing on the drawing and in the design rules is defined between edges. Run the DRC with pads and annular rings included, not only traces.

<!-- rule: CLR-04 -->
### Spacing Required by Voltage
- **Action**: Take every voltage-driven clearance and creepage from the current standard that applies to the product, before layout. Open IPC-2221 and the safety standard that covers the product. Candidates are IEC 62368-1, IEC 60664-1, IEC 61010-1, IEC 60601-1, IEC 60335-1 and the UL standards. The sources name IPC, IEC and UL, but none of these IEC numbers, so confirm which apply. Enter the values as design rules within and between net classes. Do not take them from this file, from a fab's minimum spacing, or from breakdown data.
- **Conditions**: Every pair of nets with a voltage difference that matters for safety or arcing. Typical boards: power supplies, telecommunication circuits, relay-driven control units and power switching modules. Look up the value for your actual conditions, including expected voltage, environment, altitude (CLR-11) and coating (CLR-12). A spacing quoted for a voltage without its conditions is not a limit. The threshold at which a voltage counts as hazardous also comes from the safety standard. Which standard applies depends on the product, so settle that first, with the safety agency if there is one (CLR-05).
- **Exceptions / Trade-offs**: Spacing required by voltage comes on top of the other needs, and the largest one wins:
  - AC and high-voltage traces also need enough width for current and heat, see [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md).
  - A gap between plane areas chosen to limit coupling, see [power-integrity-and-pdn.md](./power-integrity-and-pdn.md), may be too small for high voltage.
  - Closely spaced conductors under a DC voltage also risk metal migration, see [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md).
  - A deliberate spark gap is only a supplement to real surge protection, see [emc-emi-and-esd.md](./emc-emi-and-esd.md).
- **How to Check**: List the maximum relevant voltage difference for each net pair, including pairs within a class. For each pair that matters for safety or arcing, record clearance and creepage limits, standard, revision and table. Verify DRC coverage for the pair and measure creepage separately (CLR-01).

<!-- rule: CLR-05 -->
### Safety Agency Requirements Before Layout
- **Action**: If the product will seek UL approval, talk to UL before you lay out the board. Get its trace and space requirements and its minimum dielectric thicknesses.
- **Conditions**: Any product to be safety tested. The values come from the agency.
- **Exceptions / Trade-offs**: UL approval itself is not a legal requirement, but many retailers will not carry a product that has not been safety tested. Do not read this as "spacing is optional": creepage and clearance requirements can be legally mandated whether or not you seek the mark.
- **How to Check**: Before placement starts, the project file holds the written spacing and dielectric thickness requirements, with the standard they come from. If it does not, a finished and working board may have to be redesigned.

<!-- rule: CLR-06 -->
### Minimum Electrical Clearance in the Release Documents
- **Action**: State the minimum electrical clearance for the board and the assembly in the procurement documents and drawings.
- **Limit / Target** (standard value): If no spacing is defined for the assembly, design standards such as IPC-2221 supply the default. Confirm against the current standard revision.
- **Conditions**: Fabs and assemblers judge plane-to-hole gaps, hardware, leads, solder residue and laminate faults against this number. A violation is cause for a defect in every IPC class.
- **Exceptions / Trade-offs**: If areas of the board need different values, such as an isolation barrier, mark each area with its own value. Drawing wording is in [fab-assembly-release-and-reviews.md](./fab-assembly-release-and-reviews.md).
- **How to Check**: Read the drawing as an inspector would. For any two conductors, can you tell from it which minimum clearance applies?

<!-- rule: CLR-07 -->
### Galvanic Isolation Barrier
- **Action**: Use galvanic isolation where a circuit connects to a high voltage, especially if people will be near it or touch any part of it. Allow no DC connection between the two sides. Pass signals or power only by light or by fields: an optoisolator, a transformer or an isolation IC. Split the ground plane at the barrier and run no traces over the gap. Keep all layers free of copper in the gap. Above and below the board allow only the three crossings specified below.
- **Conditions**:
  - The same holds for every other circuit that the safety standard wants isolated, for example one with sensors attached to a patient.
  - Take the gap width and the creepage across the isolating part from the applicable safety standard and the isolator's datasheet. No fab minimum, CAF distance, antipad or breakdown rating replaces them.
  - The table lists what stays out. No source has such a list. It follows from allowing no DC connection and no trace over the gap: each item can connect the two sides or shorten the distance between them. Metal in the gap shortens the distance even if it is connected to nothing.
- **Exceptions / Trade-offs**:
  - Only three kinds of part may have pins on both sides: an isolating part, a safety-certified Class Y capacitor from line to protective earth in the AC input filter (CLR-08), and the mains inlet or terminal that brings in protective earth. A capacitor straight from the mains side to the isolated side is not one of them.
  - A slot that lengthens the creepage path belongs in the gap (CLR-02). Do not plate its walls.
  - A barrier is the exception to the rule of not splitting the ground plane. Do not split ground, or add a local ground under an IC such as an ADC, just to "improve isolation" from noise, see [grounding-and-return-paths.md](./grounding-and-return-paths.md).
  - Galvanic isolation can also reduce EMI by breaking ground loops.
- **How to Check**:
  - Netlist: list every net that has pins on both sides. Only protective earth, with the chassis bonded to it, may be on the list, and at most one of the two circuits may have its own ground or supply connected to it. If both have, the barrier is bridged. Every part with pins on both sides must be one of the three kinds above.
  - Copper: view each copper layer alone, any metal core and the plated board edges and slots too, and look for copper in the gap, floating pieces included. Then lay all layers over each other: no copper of one side lies over or under copper of the other.
  - Parts: inspect every body and metal projection in 3D, even if all pins lie outside the gap. Only the three permitted kinds may enter or span it. Check each crossing's pin connections, insulation and both paths (CLR-01, CLR-04). For a filter capacitor confirm Class Y certification and trace its pads to line and protective earth (CLR-08). Check chassis bonds with CLR-08.

| Keep out of the gap | Note |
| :--- | :--- |
| Planes, pours, ground grids, copper that spreads heat | The gap is the same strip on every layer. No trace uses the ground of the other side as its reference or return |
| Traces, guard traces | Also not under the isolating part, on any layer |
| Vias, plated holes, via fences, pads, test points | No hole of one side passes through a plane of the other side: an antipad does not replace the gap. Keep every crossing's pads on their respective sides, without encroaching on the gap |
| Net ties, straps, jumpers, rework wires, resistors, beads, capacitors except the Class Y line-to-protective-earth AC input filter part above, ESD parts, spark gaps | Each connects the two sides, some only for AC or during a surge |
| Floating copper: thieving, fiducials, dummy lines, marks and text in copper | On the drawing, forbid the fab to add any, see [fab-assembly-release-and-reviews.md](./fab-assembly-release-and-reviews.md) |
| Metal cores, edge plating, copper rings | Split or interrupt them at the gap |
| Screws, heat sinks, heat pipes, thermal interface material, clamps, card guides, stiffeners, ribs, brackets, shields | Also if they touch neither side. Clearance to each side is in CLR-21 |
| A connector, cable or flex that carries both sides | Give each side its own, except for the mains inlet or terminal with protective earth |

<!-- rule: CLR-08 -->
### Chassis Bonds at an Isolation Barrier
- **Action**: Never let a ground-to-chassis bond bridge a mains or safety isolation barrier. Before you follow any advice to connect grounds together or to the chassis, mark the circuits that must stay isolated and exclude them. "All grounds" never includes a ground that is isolated for safety. At most one side of a barrier may be bonded to the chassis, and never the mains side.
- **Conditions**: Applies to a direct connection and to one through the chassis or any other metal part, such as a heat sink, shield or bracket: two circuits bonded to the same metal are connected to each other. The sources that recommend these bonds state no such exclusion. It follows from CLR-07, which allows no DC connection. See the table.
- **Exceptions / Trade-offs**: Two connections from the mains side to the chassis are allowed:
  - The safety earth connection, which this rule does not remove. A product with a hazardous voltage inside needs a permanent, continuous, low-impedance protective conductor to earth with enough fault capacity, and a metal enclosure is connected to it. Take the hazardous-voltage threshold and the details from the applicable safety standard. How to build chassis and earth bonds is in [grounding-and-return-paths.md](./grounding-and-return-paths.md).
  - Capacitors from line to ground (protective earth) in an AC input filter. They must be safety-certified Class Y types, which are designed to fail open. Never use Class X here: it belongs between line and neutral and is designed to fail short. See [emc-emi-and-esd.md](./emc-emi-and-esd.md). This does not cover a capacitor from the mains side straight to the isolated side.
- **How to Check**: List every point where board copper, a component, a heat sink or a shield meets the chassis, and trace each connection to its circuit, if any. For shields, include both ends, shells and enclosure bonds (EMC-31). Record enclosure-only contacts separately. An unknown connection leaves the bond check unverified. A heat path counts for the side of the part it cools, unless the safety standard accepts the insulation in it. List the protective earth conductor with its bond to the enclosure, and the safety-certified Class Y line-to-ground capacitors of an AC input filter, separately, and check those against the applicable safety standard. A bond from a circuit's own ground or supply is not the protective earth connection, so leave it in the rest of the list. The design fails if the rest holds any point of the mains side, or points from both sides of any barrier.

| Bond that is useful elsewhere | Why it must not bridge a barrier |
| :--- | :--- |
| Ground plane to chassis through screws and standoffs | Direct metal connection |
| Thermal screw, or thermal plane extended into an edge clamp or card guide | Direct metal connection if the plane belongs to an isolated circuit |
| Resistor and high-voltage capacitor in parallel, one point, for surges | The resistor is a DC connection, and the capacitor passes AC |
| Capacitors from each circuit's reference to chassis (hybrid grounding) | They pass AC between the two sides |
| Cable shield, connector shell, shielding can or bracket on the chassis | Count a circuit bond only if a path to that circuit exists |
| Heat sink, heat pipe or gap filler between a part and the chassis | The metal tab or top of the part may be live. A breakdown rating of the material does not make it safety insulation (CLR-24) |
| ESD part, TVS diode or spark gap to the chassis | It conducts during a surge |

<!-- rule: CLR-09 -->
### Distance to the Enclosure and to Fingers
- **Action**: Measure creepage and clearance from hazardous conductors to the outer surface of the enclosure, not only to other conductors. Treat that surface as if metal foil were pressed onto every accessible insulating surface. Keep high voltage out of accidental reach wherever a user or technician puts a finger.
- **Conditions**: Enclosure walls, openings, and all parts people operate or probe: potentiometers, connectors, jumpers, buttons and test points.
- **Exceptions / Trade-offs**: High-voltage and high-current connections need recessed contacts, not exposed pins, see [connectors-press-fit-and-hardware.md](./connectors-press-fit-and-hardware.md).
- **How to Check**: On the assembled 3D model, draw the shortest air path and surface path from each hazardous conductor to the outside of the enclosure, and compare them with the standard. List every part a person touches or probes. No hazardous conductor may be within accidental reach there. A high-voltage or high-current connection passes only with recessed contacts.

<!-- rule: CLR-10 -->
### Insulation Between Layers at Different Voltages
- **Action**: Where layers at very different voltages face each other, take the minimum dielectric thickness from the safety requirement, and specify it to the fab as a minimum. Prefer two or more plies of glass there over one thin ply. If the thickness must be held tightly, put the two layers on the same fully cured core.
- **Conditions**: Planes at different voltages, and a trace over a plane at a different voltage. The minimum thickness is measured between the copper peaks that reach furthest into the dielectric, not between average surfaces.
- **Exceptions / Trade-offs**: Do not calculate the thickness from a V/mil rating (CLR-24). Ply count, foil profile and thickness tolerance class are in [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md). A DC voltage across a thin dielectric in heat and humidity has punched through in aging tests, see [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md).
- **How to Check**: In the stackup, mark every pair of facing layers with its largest voltage difference. Compare the minimum pressed thickness, not the nominal one, with the requirement. Ask the fab how it measures the minimum.

<!-- rule: CLR-11 -->
### Altitude
- **Action**: Use greater conductor spacing for equipment that operates at higher altitude or low pressure.
- **Conditions**: Air insulates less well as altitude increases. The sources give no altitude threshold and no correction factor, so take both from the applicable standard.
- **Exceptions / Trade-offs**: Conformal coating helps especially at altitude, but does not replace the larger spacing (CLR-12).
- **How to Check**: The product specification states a maximum operating altitude, and the spacing table or correction used in CLR-04 covers it.

<!-- rule: CLR-12 -->
### Coating on High-Voltage Boards
- **Action**: Consider conformal coating to improve a high-voltage board's ability to withstand voltage, especially at altitude or low pressure. Choose a coating with high dielectric strength. On flex, cover-coat the conductors.
- **Conditions**: Compare the V/mil figures of candidate coatings only at equal thickness, because thin samples break down at a higher V/mil than thick ones. In measurements on flex, cover coat greatly raised the DC breakdown voltage between side-by-side conductors, and thicker cover coat and base raised it further.
- **Exceptions / Trade-offs**: Coating is an improvement, not a license to shrink spacing. Reduce a spacing for coating only if the applicable standard gives a value for that type of coating. Coated fine-pitch conductors have still failed within days under DC bias, heat and humidity, and shorts have been seen below the surface and through the coating. The same holds for solder mask: the sources give no spacing for conductors under it. Default: count them as bare unless the applicable standard has a value for solder mask. When to coat, coating resistivity and keepouts are in [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md). Coverlay types are in [flex-materials-and-coverlay.md](./flex-materials-and-coverlay.md).
- **How to Check**: If any spacing relies on coating or solder mask, the assembly or fabrication drawing must require it over those conductors, and the standard's table for conductors covered that way must be the one cited in CLR-04. Ask the coating supplier for dielectric strength at the thickness you will apply.

<!-- rule: CLR-13 -->
### Dielectric Withstanding Voltage Test
- **Action**: Verify insulation and spacing with a dielectric withstanding voltage (hipot) test on the board or on a coupon. Take the test voltage from the applicable standard.
- **Limit / Target** (standard value): Raise the voltage at a uniform rate to the specified value, hold for 30 s, then lower it at a uniform rate. No flashover or breakdown is allowed. Confirm against the current test method.
- **Conditions**: Apply the voltage between conductors that are insulated from each other, or between insulated conductors and the power and ground planes. The test shows that insulation and spacing are adequate at rated voltage and for short overvoltages from switching and surges.
- **Exceptions / Trade-offs**: The test can be destructive, depending on the overvoltage, so use coupons where you can. It is a short test. It does not replace the creepage and clearance limits (CLR-04) and does not show long-term life.
- **How to Check**: Check the plan for every CLR-07 barrier and CLR-10 layer pair. Require net pairs, voltage and source, hold time and sample (board or coupon). Assess withstand separately. A matching report must show the specified ramps, voltage and hold with no observed flashover or breakdown. Either event fails. A plan alone leaves withstand unverified.

<!-- rule: CLR-14 -->
### Surface Tracking: Arc Resistance of Laminates
- **Action**: Use arc resistance to compare how long laminate surfaces resist tracking, which is the forming of a conductive path under an arc. Do not derive a spacing from it.
- **Limit / Target** (physical limit, typical test values): See the table. Higher is better. Use the laminate datasheet for the actual material.
- **Conditions**: The test holds a low-current arc above the surface and records the time until a conductive path forms.
- **Exceptions / Trade-offs**: A higher Tg (glass transition temperature) does not mean better tracking resistance: the high-Tg FR-4 in this table is the worst. Td is the decomposition temperature. Other selection criteria are in [laminate-selection.md](./laminate-selection.md).
- **How to Check**: Read the arc resistance on the datasheet of each laminate you are comparing, and rank the materials.

| Laminate | Tg (°C) | Arc resistance (s) |
| :--- | :--- | :--- |
| Standard Tg FR-4 | 140 | 120 |
| Filled mid-Tg FR-4 | 150 | 120 |
| Halogen-free, filled mid-Tg FR-4 | 155 | 115 |
| High-Tg FR-4 | 170 | 90 |
| High-Tg, high-Td FR-4 | 175 | 125 |
| Filled high-Tg, high-Td FR-4 | 180 | 115 |
| Halogen-free high-Tg, high-Td FR-4 | 180 | 115 |
| Mid-loss epoxy | 200 | 120 |
| BT/epoxy blend, with or without low Dk glass | 200 | 123 |
| Low-loss epoxy blend, with or without low Dk glass | 180 | 137 |
| Very low loss, also halogen-free | 200 | 139 |
| Ultra low loss | 200 | 125 |
| Polyimide | 260 | 130 |

<!-- rule: CLR-15 -->
### Leakage: Volume and Surface Resistivity of Laminates
- **Action**: Where leakage matters, compare laminates on volume and surface resistivity under both the humid and the hot test condition. Do not derive a safety spacing from these values.
- **Limit / Target** (physical limit, typical test values): See the table. Volume resistivity is in MΩ-cm. The source gives no unit for surface resistivity, so use that column only to rank materials.
- **Conditions**: Insulation resistance between two conductors or plated holes is the applied voltage divided by the total current between them. It changes with temperature and humidity. "Humid" is 96 hours at 35°C and 90 percent relative humidity. "Hot" is 24 hours at 125°C.
- **Exceptions / Trade-offs**: Falling surface insulation resistance is particularly harmful in analog measurement circuits. In medical products with sensors attached to a patient it can cause an electric shock, see CLR-07. Contamination also lowers this resistance, see [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md).
- **How to Check**: Compare the datasheet values for both conditions, not just the better one.

| Laminate | Volume, humid | Volume, hot | Surface, humid | Surface, hot |
| :--- | :--- | :--- | :--- | :--- |
| FR-4 epoxy | 10⁸ | 10⁷ | 10⁷ | 10⁷ |
| Filled FR-4 epoxy | 10¹⁰ | 10¹¹ | 10⁸ | 10⁹ |
| High-Tg FR-4 epoxy | 10⁸ | 10⁷ | 10⁷ | 10⁷ |
| BT/epoxy blend | 10⁷ | 10⁷ | 10⁶ | 10⁷ |
| Low Dk epoxy blend | 10⁸ | 10⁷ | 10⁷ | 10⁷ |
| Cyanate ester | 10⁷ | 10⁷ | 10⁷ | 10⁷ |
| Polyimide | 10⁷ | 10⁷ | 10⁷ | 10⁷ |

<!-- rule: CLR-16 -->
### Copper to Board Edge and Cut Lines
- **Action**: Pull all copper back from the board edge and from every line that will be cut, scored or milled. Do this on every layer, planes and pours included.
- **Limit / Target** (rule of thumb for the default, standard value and fab capability as marked in the table): Default at least 1 mm (39 mil). Whatever you choose must be more than the fab's routing tolerance. Confirm with your fab and assembler.
- **Conditions**: The sources give 10 mil, 20 mil and 1 mm for ordinary edges. Default to the largest. Use a smaller row only under space pressure with fab agreement. Compare in the first unit shown before rounding.
- **Exceptions / Trade-offs**:
  - These are mechanical distances. If the edge is near a chassis, a hazardous voltage or a person, CLR-04 and CLR-09 apply as well.
  - Copper stripes that show the layer order cross the edge on purpose, see [stackup-and-materials.md](./stackup-and-materials.md). Keep them clear of all other copper.
  - Other copper that must reach the edge by design is excepted too: card-edge contacts, and castellated or plated edges. Take the contact layout, board thickness, bevel and tolerance from the connector maker, and agree the edge with the fab. Contact plating is in [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md).
  - Three more cases are excepted if the fab agrees: a test trace in scrap area that a score line must cut, see [dft-and-bringup.md](./dft-and-bringup.md); a connection for electrical depth sensing that ends in scrap area, see [panelization-and-board-outline.md](./panelization-and-board-outline.md); and a thermal or ground contact area under a card guide or edge clamp, see [thermal-management.md](./thermal-management.md). For that contact area CLR-08 applies.
  - All other copper, on inner layers too, keeps the pullback.
  - A clip-on probe hole drilled 60 mil (1.524 mm) with its center 60 mil from the edge leaves 30 mil (0.762 mm) to the drill wall. Subtract the radial pad extension. Allow this reduced setback only under space pressure with fab agreement and assembler confirmation, pad setback ≥20 mil (0.508 mm) and greater than routing tolerance, with all applicable cut, voltage and isolation constraints met.
  - A ground or ESD ring around the perimeter keeps the same pullback.
  - None of these exceptions applies across an isolation barrier. Interrupt rings, edge plating, stripes and contact areas there, so that they neither cross the gap nor shorten the distance between the two sides (CLR-07).
- **How to Check**: DRC of copper to board outline on every copper layer. The only violations you may accept are the cases excepted above, including probe holes meeting every condition above. For the final data, use the rout layer as a design layer and run feature spacing against each circuit layer and each plane.

| Case | Copper-free distance | Basis |
| :--- | :--- | :--- |
| Default for any routed, milled or cut edge | at least 1 mm (39 mil) | Rule of thumb, satisfies most fabs |
| Tight board, V-score or tab-routed | at least 20 mil (0.508 mm) | IPC recommendation as quoted in the source, and standard fab capability in 2003 |
| Tight board, routed edge, fab has agreed | at least 10 mil (0.254 mm) | Advanced fab capability in 2003, also one low-cost prototype practice |
| V-score line | at least 1 mm (39 mil), or on a tight board at least 20 mil (0.508 mm). In both cases also outside the groove at the surface. The 10 mil (0.254 mm) row does not apply | Groove widens with score angle, depth, blade wear and off-center web, see [panelization-and-board-outline.md](./panelization-and-board-outline.md) |
| Perforation holes of breakaway tabs | at least 100 mil (2.54 mm) from the holes | Rule of thumb. Ceramic capacitors need more, see [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md) |
| Boards separated with a hacksaw or band saw | copper-free channel at least 5 mm (0.2 in) wide along the saw path | Rule of thumb |

Without the pullback, cutting can expose copper at the edge or smear it down the edge and short one layer to another.

<!-- rule: CLR-17 -->
### Drawing the Edge Keepout
- **Action**: Export the finished edge as agreed with the fab. If using a centered keepout, draw the strip along the perimeter centered on that edge and export its layer. Keep metal on the board side outside the strip except as CLR-16 allows.
- **Limit / Target** (rule of thumb): The strip width is twice the pullback, since half falls outside the finished edge. A 20 mil (0.508 mm) strip leaves 10 mil (0.254 mm) of pullback. The 1 mm default of CLR-16 needs a 2 mm (79 mil) strip.
- **Conditions**: This is one convention, in which the finished edge runs along the middle of the keepout, usually on a mechanical layer named Keepout. Without that layer the fab will probably not build the board.
- **Exceptions / Trade-offs**: Only the copper that CLR-16 excepts may enter the strip. Fabs differ in which layer and which line they read as the edge, so ask. The panel drawing and outline tolerance are in [panelization-and-board-outline.md](./panelization-and-board-outline.md).
- **How to Check**: Verify that the exported data include the centered strip when that convention applies. An outline alone suffices only when the fab accepts it without the strip. Measure from the finished edge to the nearest copper and check CLR-16.

<!-- rule: CLR-18 -->
### Inner Copper to Plated Holes
- **Action**: Keep planes and traces away from plated holes they do not connect to by at least the insulation gap. Measure the gap from the edge of the hole shadow, not from the nominal hole.
- **Limit / Target** (physical limit for the geometry): Hole shadow diameter = drilled hole diameter + manufacturing tolerance. Insulation gap = the larger of (a) the spacing the voltage requires (CLR-04) and (b) the smallest gap your fab can make at that copper weight. The tolerance is a total on the diameter. It covers drilling error, layer registration, artwork error and laminate shrinkage. It is not small: on a board with many layers it can equal the diameter of a small via drill. Ask your fab, or see [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).
- **Conditions**: Inner plane layers and inner signal layers. The hole can wander, so its plating may lie anywhere within the hole shadow.
- **Exceptions / Trade-offs**:
  - Do not use a generic minimum gap without a voltage. A 5 mil (0.13 mm) gap between a +20 V plane and a −20 V pin has failed in the field by a conductive filament, helped by flux residue. See [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md).
  - Thicker copper needs larger clearances in the design rules, see [dfm-and-fabrication.md](./dfm-and-fabrication.md). Layout software may not warn you.
  - Copper can wick sideways from the hole into the glass weave and reduce the spacing to other holes and inner circuits. Maximum allowances are in IPC-A-600. Subtract them from the drawn gap before you compare it with the spacing the voltage requires.
  - Antipad sizes and the limits on oversized antipads are in [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).
- **How to Check**: Calculation for each hole type: drawn gap = (antipad diameter − hole shadow diameter) / 2. It must be at least (b), and at least (a) after you subtract the wicking allowance. For traces, use DRC of copper to drilled hole, set to the larger of (a) plus the wicking allowance and (b), plus half the manufacturing tolerance.

<!-- rule: CLR-19 -->
### Copper to Unplated Holes
- **Action**: Set a separate design rule for copper to unplated holes, on outer layers and planes. Ask the fab for its hole clearance and its via clearance as two values, because many fabs require more around a hole.
- **Limit / Target** (standard value: IPC-2226 figures for HDI boards, as split into categories A to C by a handbook; confirm against the current standard revision): Surface conductor to unplated hole: Category A 250 µm (10 mil), Category B 200 µm (8 mil), Category C 200 µm (8 mil).
- **Conditions**: The three values are manufacturing limits for HDI Type III structures and have no voltage attached. For other boards use the fab's minimum. A mounting hole usually takes metal hardware that may sit at chassis or earth potential, so set its plane and trace clearance from the voltage between hardware and copper (CLR-04, CLR-21). An unplated hole wanders like a plated one, so measure that clearance from the edge of the hole shadow (CLR-18), not from the nominal hole.
- **Exceptions / Trade-offs**: Too little copper-free space can prevent the fab from tenting the hole, which forces a second drilling step, or can cut a trace. If the gap is too small, the fab will usually edit your design when the change looks harmless. Find it first. Pad stacks for unplated holes are in [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md), and HDI categories in [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md).
- **How to Check**: Merge a copy of each copper layer with the unplated-hole layer and run minimum feature spacing. Where a hole takes metal hardware, use the spacing for the voltage to that hardware plus half the manufacturing tolerance (CLR-18), if that is larger. Inspect every plane at every unplated mounting hole.

<!-- rule: CLR-20 -->
### Keepout Around Mounting Holes
- **Action**: Keep all traces and components away from the edge of a mounting hole's annular ring, or from the hardware if the hole has no ring.
- **Limit / Target** (rule of thumb): At least 100 mil (2.54 mm) from the edge of the annular ring. The source gives no value for a hole without a ring (unplated, see [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md)). Default: measure the 100 mil from the edge of the largest screw head, washer or nut on that side.
- **Conditions**: Any hole that takes a screw. An overtightened screw can bite into the board and short or open traces.
- **Exceptions / Trade-offs**: Copper that is meant to connect to the hole may reach it, such as ground copper at a grounded hole or the thermal plane at a thermal screw. It may not where that would bridge an isolation barrier (CLR-08). If the screw head, washer or nut is larger than the annular ring, or the voltage is high, CLR-21 may need more than 100 mil.
- **How to Check**: Draw a keepout circle with a diameter of the annular ring, or of the hardware if there is no ring, plus 200 mil (5.1 mm). Apply it to traces on every copper layer and to components on both sides of the board, and run DRC. If hardware without a ring differs between the two sides, use the larger circle on inner layers. Accept only copper that is meant to connect to the hole and does not bridge a barrier.

<!-- rule: CLR-21 -->
### Clearance to Hardware, Heat Sinks and Chassis
- **Action**: Set the clearance from metal hardware (screws, washers, nuts, clips, heat sinks, bolster plates, chassis) to traces and components from the expected voltage and environment. Measure from the edge of the installed part, not from the hole.
- **Limit / Target** (standard value): If no value is defined for the assembly, design standards such as IPC-2221 supply the default. Confirm against the current standard revision.
- **Conditions**: Check both sides of the board, because the head and the nut can differ in size. For high voltage near a heat sink, check the minimum dielectric spacing between the traces and the sink, using CLR-04.
- **Exceptions / Trade-offs**:
  - Hardware passing through a hole can also short an inner plane to the frame, so check the planes (CLR-19).
  - Put an insulator between a metal bolster plate and the board, see [connectors-press-fit-and-hardware.md](./connectors-press-fit-and-hardware.md).
  - A board mounted on a heat sink without interface material may need a dielectric barrier, see [thermal-management.md](./thermal-management.md).
  - Pin-in-paste parts can have a bead of solder on the pin tip, which reduces the distance to the chassis, see [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md).
- **How to Check**: Put the real outlines of head, washer, nut and heat sink in the 3D model or on a mechanical layer. Measure from each outline to the nearest conductor and lead on that side that is not meant to connect to the hardware, and compare with the required clearance.

<!-- rule: CLR-22 -->
### Leads, Component Bodies and Clips
- **Action**: Count every bare lead, wire end and uninsulated metal body as a conductor. Insulate metal clips, holding devices and uninsulated metal components from the circuitry below them.
- **Limit / Target** (standard value): Keep at least the minimum electrical clearance (CLR-04, CLR-06) between any pad and an uninsulated component body, and from the end of a clinched lead to the nearest conductor on another net.
- **Conditions**: The insulation under a clip should extend beyond the clip on the board surface, with the copper pattern outside the insulation.
- **Exceptions / Trade-offs**:
  - A clinched lead must not point toward a conductor on another net if that breaks the clearance.
  - On high-voltage capacitors, such as those on a 48 V converter input, put no vias between the pads. Place them beside the pads, see [decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md).
  - Tilted radial parts are acceptable only while the clearance holds, see [dfa-and-assembly.md](./dfa-and-assembly.md).
  - Bare wire at terminals and wire-wrap ends count too, see [connectors-press-fit-and-hardware.md](./connectors-press-fit-and-hardware.md). Lead length limits are in [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md).
- **How to Check**: Look at the layer under every metal-bodied part and clip, and list the pads and traces there that are not meant to connect to it. Each must be insulated from the metal, and no pad may be closer to an uninsulated body than the minimum clearance. Confirm that no via sits between the pads of a high-voltage capacitor. For clinched leads, draw the bent lead at full length in the direction specified and measure to the nearest other net.

<!-- rule: CLR-23 -->
### Solder Residue Counts as Conductor
- **Action**: Include solder balls, splashes and projections (icicles) when you judge clearance on an assembled board.
- **Limit / Target** (standard value; confirm against the current standard revision): Residue must not reduce spacing below the minimum electrical design clearance. See the table.
- **Conditions**: Assembled boards, surface-mount and through-hole.
- **Exceptions / Trade-offs**: Projections that pass all three tests in the table are acceptable.
- **How to Check**: Visual inspection of the assembly against every condition in the table, with the minimum clearance stated on the drawing (CLR-06).

| Residue | Unacceptable if any of these is true |
| :--- | :--- |
| Solder ball or splash | It violates the minimum electrical clearance, or it is not encapsulated in a permanent coating, or it is not soldered to a metal surface |
| Projection (icicle) | It exceeds the maximum lead protrusion, or violates electrical clearance, or is a safety hazard |
| Bridge between different nets, solder webbing | Always |

## Common Pitfalls, Myths & Trade-offs

<!-- rule: CLR-24 -->
### V/mil Ratings Are Not Design Voltages
- **Action**: Do not use a laminate's or film's electric strength (V/mil) or dielectric breakdown (kV) as an allowed voltage, a spacing, a creepage distance or an insulation thickness. Use these ratings only to compare materials.
- **Conditions**: Both are measures of instantaneous failure in a short test. They do not imply long-term resistance to high voltage. For laminates the test runs at 50 to 60 Hz AC, under oil, on conditioned specimens. Moisture and conditioning change the result. The sources give no derating factor.
- **Exceptions / Trade-offs**:
  - Electric strength is measured through the thickness of the laminate. It says nothing about spacing on a surface or in air.
  - Do not scale V/mil to another thickness. The value may fall as the dielectric gets thicker.
  - Dielectric breakdown is measured in the plane of the laminate. It is normally above 50 kV for common laminates, but between two pins 1 in (25.4 mm) apart and under oil. Do not divide it by the distance.
  - In polyimide film, corona starts at a voltage far below breakdown.
  - Material values are in [laminate-selection.md](./laminate-selection.md) and [flex-materials-and-coverlay.md](./flex-materials-and-coverlay.md).
- **How to Check**: Search the design notes for "V/mil", "kV/mm" and "breakdown". Any spacing or thickness derived from them must be replaced with a value from the standard (CLR-04, CLR-10).

<!-- rule: CLR-25 -->
### Flashover Charts Are Failure Data
- **Action**: Do not set spacing from a chart or table of flashover or breakdown voltage against conductor spacing, even if it is offered as a design guide. Use the standard (CLR-04).
- **Conditions**: Such charts show the voltage at which the gap failed in a test. The published ones for flexible wiring state no safety margin and no altitude, and do not say whether AC values are RMS or peak.
- **Exceptions / Trade-offs**: The charts do show one useful trend: flashover voltage rises much more slowly than spacing. Doubling a gap does not double the voltage it can take, so never scale a known-good small gap up in proportion to voltage.
- **How to Check**: Ask for the source of every spacing value in the design rules. Reject any that comes from a flashover or breakdown curve, or that was scaled in proportion to voltage.

<!-- rule: CLR-26 -->
### Removing Planes to Pass Hipot
- **Action**: Do not cut whole planes away from under transmission lines just to pass a hipot test. Intact laminate withstands a short test of this kind in a small thickness.
- **Limit / Target** (rule of thumb): The hipot levels discussed in the source are 1750 V, usually applied to Internet products, and 2000 V. They are test levels, not working voltages.
- **Conditions**: Holds only for a short withstand test through the thickness of the laminate. It does not cover creepage, clearance, mains insulation or a continuous high voltage, for which CLR-04 and CLR-10 apply.
- **Exceptions / Trade-offs**: One source rates cyanate ester laminate, and a PTFE (Teflon) sample without woven glass, lower than the common epoxy types. Another rates cyanate ester higher than all of them. So check the datasheet of the actual laminate. A split at a galvanic isolation barrier is required and stays (CLR-07).
- **How to Check**: Confirm the actual dielectric with a withstand test on a coupon (CLR-13). Then check that the layer pair also meets the minimum thickness of CLR-10.

<!-- rule: CLR-27 -->
### Drawn Spacing Versus Finished Spacing
- **Action**: Draw more than the minimum wherever a spacing is critical for safety. The delivered board can have less than you drew and still be accepted.
- **Conditions**: These effects reduce spacing. Haloing is fracturing or delamination of the laminate around holes and machined edges. Limits for accepting them are in [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md).
  - Nonuniform conductor edges (CLR-03).
  - Width tolerance. Two neighboring traces at the wide end of it together take one full plus tolerance from the gap, see [dfm-and-fabrication.md](./dfm-and-fabrication.md). Pads grow too, see [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md).
  - Copper wicking from hole walls into the glass (CLR-18).
  - Haloing and edge delamination. An accepted board can have lost up to half of the edge spacing given on the drawing. One source also asks that the spacing left still meets the electrical requirement: put that on the drawing.
  - Exposed glass weave at the surface.
  - Faults inside the board: crazing, and on an assembly also blisters or delamination over part of the distance between plated holes or buried conductors.
- **Exceptions / Trade-offs**: Measles, small white spots at weave crossings, are accepted by IPC standards on bare boards except in high-voltage applications. On assemblies of Classes 2 and 3 they have a limit as well. Tell the fab and the assembler when the board is a high-voltage one.
- **How to Check**: For each safety-critical spacing, subtract the width tolerance and the faults that the acceptance standard permits and compare what is left with the requirement. If it falls short, widen the gap or tighten the acceptance limit on the drawing (CLR-06).

## Related Topics

- [grounding-and-return-paths.md](./grounding-and-return-paths.md): chassis and earth bonds, when not to split ground
- [emc-emi-and-esd.md](./emc-emi-and-esd.md): surge and ESD parts, spark gaps, AC filter capacitors
- [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md): filament growth between biased conductors, coating choice
- [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md): plies, cores and thickness tolerance between layers
- [laminate-selection.md](./laminate-selection.md): laminate properties, including electric strength as material data
- [flex-materials-and-coverlay.md](./flex-materials-and-coverlay.md): film dielectric strength, coverlay
- [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md): antipads, pad stacks, manufacturing tolerance for the hole shadow
- [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md): HDI categories
- [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md): plating of card-edge contacts
- [dfm-and-fabrication.md](./dfm-and-fabrication.md): minimum spacing a fab can etch, clearance and copper weight
- [panelization-and-board-outline.md](./panelization-and-board-outline.md): V-score, tabs, slots, outline, depth sensing
- [stackup-and-materials.md](./stackup-and-materials.md): stacking stripes at the board edge
- [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md): trace width for current
- [power-integrity-and-pdn.md](./power-integrity-and-pdn.md): gaps between plane areas on one layer
- [decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md): via placement at high-voltage capacitors
- [connectors-press-fit-and-hardware.md](./connectors-press-fit-and-hardware.md): recessed contacts, bolster plates, terminals
- [thermal-management.md](./thermal-management.md): heat sinks, card guides and chassis heat paths
- [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md): tolerance of small pads
- [dft-and-bringup.md](./dft-and-bringup.md): test trace that a score line must cut
- [dfa-and-assembly.md](./dfa-and-assembly.md): component standoff and tilt
- [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md): pin-in-paste
- [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md): ceramic capacitors near tabs and edges
- [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md): accept and reject limits
- [fab-assembly-release-and-reviews.md](./fab-assembly-release-and-reviews.md): drawing notes, no added copper at a barrier

## Not Covered Here

The sources do not give the following. Use the documents named, in their current revision.
- Any table or formula of spacing, clearance or creepage against voltage, layer, coating, solder mask, altitude, pollution degree or material group. Use IPC-2221 and the safety standard for the product (IEC 62368-1, IEC 60664-1, IEC 61010-1 or IEC 60601-1).
- Slots and cutouts to lengthen creepage: the minimum slot width that counts, and how far the slot must extend beyond the pads. Use the applicable product safety standard and the fab's routing rules.
- Isolation barriers: gap width, size of the keepout on each layer, creepage across the isolating part. Use the applicable product safety standard and the isolator datasheet.
- Mains voltage: spacing and insulation requirements. Use the applicable product safety standard (IEC 62368-1, IEC 60335-1) and UL standards.
- High voltage: design spacing, corner shapes and corona rules. Use IPC-2221 and IEC 60664-1.
- Surge and lightning parts (MOV, GDT): ratings and layout. Use the product's surge standard, usually IEC 61000-4-5 (not named in the sources: confirm), and the part datasheets. What gas discharge tubes and TVS diodes are for is in [emc-emi-and-esd.md](./emc-emi-and-esd.md).

## Quick Review Checklist

- [ ] Clearance and creepage have each been measured and compared with their own limit. (CLR-01)
- [ ] No slot or groove is credited with extra clearance. Each one counted for creepage meets the standard's minimum width, and the path around its ends has been checked. (CLR-02)
- [ ] All spacings are defined edge to edge and include annular rings. (CLR-03)
- [ ] Every voltage-driven spacing cites a current standard, revision and table, and has a DRC rule covering the pair, including within a class. (CLR-04)
- [ ] If the product will be safety tested, for example for UL approval, its spacing and dielectric requirements were obtained before layout. (CLR-05)
- [ ] The drawing states the minimum electrical clearance, and marks each area that needs a different value. (CLR-06)
- [ ] Apart from protective earth, no net has pins on both sides of an isolation barrier, and at most one of the two circuits is connected to protective earth. Only isolating parts, safety-certified Class Y AC input filter capacitors from line to protective earth, and the mains inlet or terminal that brings in protective earth have pins on both sides. (CLR-07)
- [ ] The gap of each isolation barrier has the width from the safety standard and is empty on every layer: no plane, trace, via, pad, floating copper or metal core. No copper of one side lies over or under copper of the other. No body or metal part intrudes except the three allowed crossings, whose pads stay outside. (CLR-07)
- [ ] Apart from the required safety earth and safety-certified Class Y AC input filter capacitors from line to protective earth, nothing connects the mains side to the chassis, and no screw, standoff, clamp, heat sink, shield, connector shell, ESD part, resistor or capacitor to chassis bridges an isolation barrier. The required safety earth connection is present. (CLR-08)
- [ ] Distances from hazardous conductors to the enclosure's outer surface have been checked, and no high voltage is within accidental reach where people touch or probe. High-voltage and high-current connections have recessed contacts. (CLR-09)
- [ ] Between layers at very different voltages, the minimum pressed dielectric thickness, not the nominal one, meets the safety requirement and is specified to the fab as a minimum. (CLR-10)
- [ ] The voltage-driven spacing values cover the product's maximum operating altitude. (CLR-11)
- [ ] No spacing was reduced for coating or solder mask unless the standard gives a value for that covering and the drawing requires it. (CLR-12)
- [ ] The plan covers all required barriers and layer pairs, naming net pairs, sample, voltage and its source, and hold (30 s unless the current method differs). A separate report confirms the specified test without flashover or breakdown. (CLR-13)
- [ ] Check ordinary copper on every layer in each row's first unit. Keep ≥1 mm from edges and cuts unless space pressure and fab agreement allow a smaller applicable row. Every setback must exceed routing tolerance. Confirm with fab and assembler. At V-scores also stay outside the surface groove. Probe pads meet all probe conditions. Only stated exceptions come closer, and none crosses an isolation barrier. (CLR-16)
- [ ] Copper is at least 100 mil (2.54 mm) from perforation holes, and saw paths have a copper-free channel at least 5 mm wide. (CLR-16)
- [ ] The output defines the finished edge as agreed with the fab and includes the strip layer if using a centered keepout. (CLR-17)
- [ ] The gap from inner copper to plated holes is measured from the hole shadow. It meets the fab's minimum, and still meets the voltage requirement after the wicking allowance. (CLR-18)
- [ ] Copper to unplated holes has its own rule. Where the hole takes metal hardware, the rule also covers the voltage to it, measured from the hole shadow. Planes are clear of every unplated mounting hole. (CLR-19)
- [ ] Traces on every layer, and components on both sides, are at least 100 mil (2.54 mm) from mounting hole annular rings, or from the hardware if there is no ring, except copper that is meant to connect to the hole and does not bridge an isolation barrier. (CLR-20)
- [ ] Clearance from screw heads, washers, nuts and heat sinks to every conductor not meant to connect to them has been measured on both sides of the board and meets the requirement. (CLR-21)
- [ ] No bare lead or uninsulated metal body comes closer to another net than the minimum clearance. Metal clips and bodies are insulated from the circuitry below them, except from pads they are meant to connect to. (CLR-22)
- [ ] On the assembled board, no solder ball, splash or projection reduces spacing below the minimum clearance or fails another condition of the table. There is no bridge between different nets and no solder webbing. (CLR-23)
- [ ] No spacing or insulation thickness was derived from a V/mil rating or a flashover chart. (CLR-24, CLR-25)
- [ ] No whole plane was removed under transmission lines only to pass a hipot test. (CLR-26)
- [ ] Safety-critical spacings still meet the requirement after the width tolerance and the faults that acceptance limits permit. (CLR-27)
