# Flex and Rigid-Flex Circuits

## When to Read This

- You are choosing between rigid boards with cables, flex, stiffened flex and rigid-flex.
- A circuit bends once at installation, or repeatedly in a hinge, slide or print head.
- You are drawing traces, pads, coverlay openings, shields or stiffeners on flex, or sending fast or sensitive signals through it.
- You are setting up a rigid-flex stackup or its transitions.

Terms: **static bend** = made at installation or service only. **Dynamic flexing** = repeated bending in use. **Coverlay** = the insulating cover of a flex circuit, usually film with adhesive, also called coverlayer. **PI** = polyimide. **RA** = rolled annealed copper foil, **ED** = electrodeposited copper foil, **HTE** = high-temperature-elongation foil, an ED grade. **PSA** = pressure-sensitive adhesive. **Flex window** = the area of a rigid-flex without rigid material.

An isolation barrier overrides every rule here: no shield, guard conductor, widened copper or metal stiffener may reach into or across its gap, see [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).

Where to start:
- Choosing the construction: FLX-01 to FLX-04, FLX-34, FLX-35.
- A flex with static bends only: FLX-05 to FLX-07, FLX-15, FLX-16.
- A flex that moves in use: FLX-05 to FLX-14, FLX-16, FLX-26, FLX-32.
- Artwork of any flex: FLX-15 to FLX-23. With fast or sensitive signals also FLX-24 to FLX-28.
- Rigid-flex stackup: FLX-06, FLX-07, FLX-29 to FLX-33.

## Core Rules & Quantitative Guidelines

<!-- rule: FLX-01 -->
### When a Flex Circuit Is Justified
- **Action**: Choose flex only where it meets a wiring need that other methods cannot meet. Compare its cost with the whole rigid alternative, including connectors, wires and extra assembly, not with a bare rigid board.
- **Conditions**: Needs that justify it are in the table. Flex replaces a wire harness where weight and space must be saved.
- **Exceptions / Trade-offs**:
  - Flex costs more than a rigid board or flat cable of the same size and is usually larger, because it includes the three-dimensional wiring. It is still often cheaper than several rigid boards with their connectors. Be strict in low-cost consumer products.
  - Known drawbacks: fragile, dimensionally unstable, fatigue, hard to handle and rework, special assembly tools, lower assembly yield. Plan from the start how each one is avoided.
  - Flex is known both for long flexing life and for fatigue. Construction, material and bend diameter decide which you get (FLX-08 to FLX-14).
- **How to Check**: Name the row of the table that applies. Then compare two totals: flex with its assembly, and rigid boards with connectors, cables and their assembly.

| Need | Typical products |
| :--- | :--- |
| Dense wiring in a small space | Cameras, phones, flat-panel displays, ultrasound probes, chip-scale package interposers |
| Low weight | Calculators, avionics |
| Wiring in three dimensions | Car instrument panels, phones, cameras, notebook computers |
| Reliable wiring without harness connectors | Aerospace, industrial, military |
| Long flexing life | Printers, disk drives, hinges of phones and notebooks |
| Direct connection to a device | Disk drive heads, ultrasound elements, inkjet heads |
| Chips mounted directly on the flex, or a long dense tail | Display drivers, small camera displays |

<!-- rule: FLX-02 -->
### Which Kind of Flexible Construction
- **Action**: Start with the simplest construction in the table that does the job, and move down only for a stated reason. Decide it together with the termination.
- **Conditions**: Draw the full layer stack from the start. A normal single-sided flex is coverlay film, coverlay adhesive, conductor, base adhesive, base film. With adhesiveless laminate and liquid coverlay both adhesive layers are missing. The coverlay replaces a rigid board's solder mask. Even simple flex usually gets coverlay and stiffeners, because the bare circuit is fragile.
- **Exceptions / Trade-offs**: A multilayer flex with multilayer arms looks simple but takes much design and fabrication effort: each arm is laminated, drilled and plated before the final lamination. Terminations and finishes: [flex-fabrication-and-terminations.md](./flex-fabrication-and-terminations.md).
- **How to Check**: Write down why the next simpler row fails. The stack drawing shows every film, adhesive, copper and stiffener layer.

| Construction | Use it for |
| :--- | :--- |
| Single-sided flex | First choice, and the best one for dynamic flexing |
| Single layer with openings in coverlay and base film | Contact from both sides without plated holes, low cost. Where both openings coincide the conductor is an unsupported flying lead |
| Double-sided flex, with or without plated holes | More wiring; bends only if FLX-10 and FLX-15 are met |
| Flex with stiffeners | Parts or connectors on flex, usually much cheaper than rigid-flex (FLX-35) |
| Multilayer flex (PI film as outer layers) | Small total thickness where the multilayer part need not bend |
| One rigid multilayer board plus several simple flex circuits | Tightly packed products. One digital camera used more than 10 flex circuits this way. Adds connections, but can cost less than one complicated flex |
| Rigid-flex (rigid outer layers, plated holes through rigid and flex layers) | Weight and reliability are major concerns, and the harness between boards and connectors must go |

<!-- rule: FLX-03 -->
### Design Order and the Fab's Part in It
- **Action**: Choose the fab first and learn what it can and cannot do. For rigid-flex have an experienced manufacturing engineer of that fab guide the design. Then fix the housing before the flex, and the layer construction before the traces.
- **Conditions**: Order: product concept, logic, housing (display, switches, connectors), circuit, mounting and wiring, flex circuit, layer construction, trace pattern, CAD data. If the pattern misses the specification, go back to the flex circuit, the mounting, the circuit or the housing. Portable products sometimes need their housing designed independently.
- **Exceptions / Trade-offs**: Rigid-flex combines two processes, constructions vary widely, and there is no fixed manufacturing flow.
- **How to Check**: Before layout there is a layer drawing the fab has commented on, and a record of the allowed space, part sizes, operating temperature, assembly process and required reliability.

<!-- rule: FLX-04 -->
### Portable and Harsh Use
- **Action**: For a product that is carried around, specify the flex for its environment as well as for its density.
- **Conditions**: Continuous vibration, shock, temperature changes, humidity, lint and perspiration. Ask for high bond strength between layers, high heat resistance and a wide heat-cycle range. Against salty moisture ask for high insulation resistance.
- **How to Check**: The specification names a test or a datasheet property for each exposure in the list. Limits come from the product's own requirements; the sources give none.

<!-- rule: FLX-05 -->
### Every Bend Is Static or Dynamic
- **Action**: List every bend and mark it static or dynamic before you choose layers and materials. Put location, radius, angle, direction and number of cycles of each bend on the drawing.
- **Conditions**: FLX-08 through FLX-14 cover dynamic bends. No static radius is given here. Obtain both current IPC-2223 and fab minima for the layer count and thickness.
- **Exceptions / Trade-offs**: Rigid-flex is rarely flexed in use. If yours is not, put heat resistance and dimensional stability first and relax flexing life. A folding test can only be done if the bend is fully defined. Drawing notes: [fab-assembly-release-and-reviews.md](./fab-assembly-release-and-reviews.md). Standards such as IPC-6013: [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md).
- **How to Check**: Match every modeled bend to its five values. Record a life test for dynamic bends (FLX-08). For static bends cite both minima and meet the larger. If either is missing or their conditions conflict, leave the comparison unverified until clarified.

<!-- rule: FLX-06 -->
### Conductor Layers in a Bend
- **Action**: Give each flexible layer that bends one or two conductor layers, not more. Where more wiring must cross the bend, use several separate flex layers (FLX-07).
- **Limit / Target** (rule of thumb): At most two conductor layers per flexible layer in a static bend, and one in a dynamic area (FLX-10).
- **Conditions**: A plain multilayer flex is not flexible. With more than two bonded conductor layers flexibility becomes very low, and only the small thickness remains as a gain.
- **How to Check**: Cut a section through every bend and count the conductors in each bonded stack.

<!-- rule: FLX-07 -->
### Air Gaps and Bookbinder Lengths in Layered Bends
- **Action**: Where several flex layers run through one bend, leave them unbonded there, with air gaps between them. If the layers would strain or buckle in the bend, make each successive layer a little longer (bookbinder construction), and fix the bend direction first.
- **Limit / Target** (physical limit): Stiffness rises with the cube of thickness. Calculated example: two bonded layers of equal thickness are 8 times as stiff as one, and two loose layers only twice as stiff.
- **Conditions**: Without the extra length strain damages the outer conductors, or the layers buckle and bind.
- **Exceptions / Trade-offs**:
  - A bookbinder part is predisposed to bend one way. It needs tooling that holds the layers bowed during lamination, and often an opening in the lamination plates.
  - The sources give no usable figure for the extra length per layer. Get it from the fab for your radius and layer spacing.
  - A very tight space, such as a slide hinge, may leave no room for an air gap (FLX-13).
- **How to Check**: The stack drawing shows no bond ply between flex layers across the bend. For a bookbinder part the drawing states the bend direction and the length of each layer, both agreed with the fab.

<!-- rule: FLX-08 -->
### Bend Diameter and Flexing Life
- **Action**: Give a moving flex the largest bend the housing allows. Prove the life by a test of your own construction, not from the table.
- **Limit / Target** (measured example, read from a chart): See the table. Along the solid lines, 2.5 mm (0.1 in) more diameter gives about four times the cycles. RA foil lasts about three times as long as ED foil at equal diameter.
- **Conditions**: IPC-TM-650 test: the flex is folded into a U, with the conductors running around the bend. One leg is fixed, the other slides back and forth parallel to it (50 mm, 2 in stroke). D is the distance between the legs, the bend diameter (twice the radius).
- **Exceptions / Trade-offs**: These are cycles to failure without margin. Copper thickness and layer construction of the samples are unknown, so the table is no design limit. With a suitable construction and material flex is said to survive over a billion cycles at a small radius. Above about 12 mm the source draws the lines dashed.
- **How to Check**: Test samples of the real stack at the real diameter with the IPC-TM-650 motion, or in the product's own mechanism, to the cycles on the drawing. This takes minutes to hours on a fatigue tester, weeks to months in simulated use.

| Bend diameter D | Cycles to failure, RA foil | Cycles to failure, ED foil |
| :--- | :--- | :--- |
| About 5.5 mm (0.22 in) | 170,000 | 55,000 (at 5.7 mm) |
| 7.5 mm (0.30 in) | 500,000 | 160,000 |
| 10 mm (0.39 in) | 2 million | 650,000 |
| About 12.2 mm (0.48 in) | 7 million | 2.2 million |
| Dashed end of each line | 27 million at 14.5 mm (0.57 in) | 14 million at 15.4 mm (0.61 in) |

<!-- rule: FLX-09 -->
### Conductor at the Center of the Bend
- **Action**: In a dynamic area put the conductor layer in the middle of the stack, with the same films and adhesives on both sides.
- **Conditions**: In a bend the outer side is in tension and the inner side in compression. The conductor belongs on the center line between them. Symmetrical order: coverlay film, adhesive, conductor, adhesive, base film.
- **Exceptions / Trade-offs**: With the conductor outside this line, flexing life is remarkably shorter. Balance the stack through coverlay film and adhesive thickness: [flex-materials-and-coverlay.md](./flex-materials-and-coverlay.md).
- **How to Check**: Add up film and adhesive thickness on each side of the conductor in the dynamic area. The two sums and the materials are equal, or a life test of the actual stack covers the difference.

<!-- rule: FLX-10 -->
### No Second Layer, Holes or Plating in a Dynamic Area
- **Action**: In the dynamic area of a double-sided flex keep conductors on one side only, and remove the coverlay on the other side. Keep plated holes out of the area. Have the fab mask it, so that no plated copper is deposited on the traces.
- **Conditions**: Plated copper is much more brittle than RA foil. Ordinary plating covers the whole panel. Selective ("button" or "holes only") plating covers just the holes and their surroundings, for one more imaging step.
- **Exceptions / Trade-offs**: Without the coverlay opposite the conductor the stack can be symmetrical (FLX-09). In a hinge with air gaps the rule holds for each separate flex layer. No distance from a hole to the dynamic area is given: ask the fab.
- **How to Check**: Draw the dynamic area as a keepout for vias, pads and one conductor layer, and run DRC. For double-sided flex the fabrication notes call for the coverlay cutout on the empty side and, if there are plated holes, for selective plating or a plating mask over the area.

<!-- rule: FLX-11 -->
### Copper Foil for Moving Flex
- **Action**: Specify RA foil for dynamic flexing. Do not rely on the roll direction of the foil: test the exact material.
- **Limit / Target** (rule of thumb): High-ductility ED foil can survive one million cycles with a suitable layer construction and radius. Its life is shorter than that of RA foil.
- **Exceptions / Trade-offs**: RA costs more than ED, and the difference grows with thinner foil. High-ductility ED is the cheaper choice for medium demands. One hinge table lists HTE foil for slide hinges without a reason (FLX-13). Default: RA, unless a life test passes with the other foil. Foil properties are in [flex-materials-and-coverlay.md](./flex-materials-and-coverlay.md).
- **How to Check**: The foil type is written in the material callout, not only the weight. The required cycles stand beside it. If the foil is not RA, a test report covers them.

<!-- rule: FLX-12 -->
### Film and Adhesive Thickness for Moving Flex
- **Action**: Make every layer in a dynamic area as thin as the fab can process reliably. Use PI film for base and coverlay, not polyester.
- **Limit / Target** (rule of thumb): 18 µm (0.7 mil) copper outlasts 35 µm (1.4 mil). 12.5 µm (0.5 mil) PI film outlasts 25 µm (1 mil). The sources give no cycle counts for these.
- **Conditions**: Three builds, from short to long life: standard adhesive layers, thin adhesive layers, no adhesive. Where the longest life is needed, consider a thin adhesiveless PI laminate.
- **Exceptions / Trade-offs**:
  - Where a film or coverlay insulates parts at different voltages and safety depends on it, the safety standard sets its minimum thickness and overrides "as thin as possible": [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md) (CLR-10).
  - A thin liquid PI coverlay is also recommended with this laminate, but the coverlay tables rate its flexing life as short. Default: film coverlay, unless a life test of the real stack passes (FLX-08), see [flex-materials-and-coverlay.md](./flex-materials-and-coverlay.md) (FLM-22).
  - Adhesive can be too thin. It then bonds poorly and leaves gaps around the traces: use the fab's test data.
  - Rigid-flex asks for thicker film (FLX-31).
- **How to Check**: Compare film, adhesive and copper thickness in the dynamic area with the thinnest set the fab offers for volume production. Each thicker layer has a recorded reason. Each film that safety depends on has the clause of the standard beside it. A coverlay that is not film has a passed life test.

<!-- rule: FLX-13 -->
### Starting Builds for Hinges
- **Action**: Pick the starting build from the motion of the hinge. Take single-sided flex first and the next structure in the table only if it cannot carry the wiring.
- **Limit / Target** (typical values, mobile-phone hinges): See the table. 1/2 oz = 17.1 µm (0.68 mil), 1/3 oz = 11 µm (0.45 mil).
- **Exceptions / Trade-offs**: The HTE foil in the slide row contradicts FLX-11 (RA), without explanation. Coaxial cable is shown as the alternative for a revolving hinge, and coaxial cable with flex for a universal one. Film that serves as safety insulation follows FLX-12, not the table.
- **How to Check**: The chosen row and structure are recorded, and FLX-08 is met by a test with the motion of the real hinge.

| Hinge | Copper | PI film | Structures in order of preference | Shape of the flex |
| :--- | :--- | :--- | :--- | :--- |
| Shell (clamshell) | RA, 1/2 oz | 1 or 1/2 mil (25 or 13 µm) | Single-sided; double-sided with traces on one side only; multilayer with air gap | Strip across the axis, crank, or spring |
| Revolving | RA, 1/2 oz | 1 or 1/2 mil (25 or 13 µm) | Single-sided; double-sided with traces on one side only | Spring |
| Universal | RA, 1/2 oz | 1 or 1/2 mil (25 or 13 µm) | Single-sided; double-sided with traces on one side only | Spring |
| Slide | HTE, 1/3 oz | 0.8, 0.7 or 1/2 mil (20, 18 or 13 µm) | Single-sided; double-sided with traces on one side only; an air gap is not preferred, because space is very tight | U-shaped fold |

<!-- rule: FLX-14 -->
### Bend Shape of a Moving Flex
- **Action**: Guide a moving flex so that it makes only the planned bends, at the planned radius. Do not let it hang in a free loop with a second, reverse bend where it leaves the moving part.
- **Conditions**: The tight reverse bend sits next to the stiff edge. Ways to control the shape, none with dimensions in the source:
  - Guide board: a flat board on the moving part backs the flex, so it stays parallel to the base up to the single bend.
  - Loose guide: rounded guides above and below the flex, a short distance from the stiff edge, limit its swing but leave clearance.
  - Silicone rubber: a fillet in the corner between the stiff edge and the flex.
- **Exceptions / Trade-offs**: Fan-folded and coiled flex are also shown for flexing parts, without a rating. Treat each fold or turn as a planned bend of its own.
- **How to Check**: Move the mechanism, or its 3D model, through the full travel. At every position the flex has only its planned bends, none tighter than planned, and does not rub on an edge.

<!-- rule: FLX-15 -->
### Traces on Both Sides of a Bend
- **Action**: Where a double-sided flex bends, offset the traces of the two sides so that none lies over another. Do not put narrow traces opposite wide copper, and never bend such a circuit with the narrow traces on the outside.
- **Conditions**: Static bends. A dynamic area has conductors on one side only (FLX-10). Preferred: each trace sits over a gap on the other side with room to spare. Acceptable: each trace just fills the opposite gap.
- **Exceptions / Trade-offs**:
  - Stress concentrates on narrow traces on the outside of the bend and can break them.
  - Traces over a solid plane are this forbidden case. Use a mesh or open the plane (FLX-25, FLX-26).
  - Groups of traces may also cross on opposite sides at an angle, with the layer change at pads beyond the crossing. This is shown without a rating.
- **How to Check**: Overlay both copper layers in the bend. No trace overlaps another along its length, and no solid copper lies opposite narrow traces.

<!-- rule: FLX-16 -->
### Traces Run Straight Across the Bend
- **Action**: Run traces straight through a bend, at a right angle to the bend line. Put corners, width changes, pads and vias elsewhere.
- **Conditions**: This is a default, after the standard flexing test and FLX-21. The sources state no rule for the crossing angle or for the distance of pads and vias from a static bend. Take both from the current IPC-2223 and the fab.
- **How to Check**: Draw the bend line and the bend area on a mechanical layer. Inside the area every trace is one straight segment of constant width at 90° to the line, and there is no pad or via. Each exception has the fab's written consent, and none has a hole in a dynamic area.

<!-- rule: FLX-17 -->
### Curves and Tapers in Flex Traces
- **Action**: Turn flex traces in arcs, not in sharp corners. Where a group narrows to a finer pitch use smooth S-curves. Change trace width through a long, gradual taper, never in a step.
- **Conditions**: The whole flexible area. Copper bonds weakly to flex film, the film tears easily, and movement adds stress. Shape traces, pads, coverlay openings and stiffener edges to spread it.
- **Exceptions / Trade-offs**: A short straight taper is acceptable, a longer one is preferred. No radius or taper length is given. The reason is mechanical. On rigid boards ordinary 90-degree corners are harmless: [layout-setup-and-routing-strategy.md](./layout-setup-and-routing-strategy.md).
- **How to Check**: Search the flexible area for trace corners without an arc and for direct joins of two widths. There are none.

<!-- rule: FLX-18 -->
### Wide Traces in Flex
- **Action**: Widen flex traces to fill free space within spacing limits. Keep width changes outside bends (FLX-16).
- **Conditions**: Traces whose width is not fixed by impedance (FLX-24). Wide copper is more reliable and keeps the film stable.
- **Exceptions / Trade-offs**:
  - In a double-sided bend, wide copper must not lie opposite narrow traces (FLX-15).
  - Fast, noisy and sensitive nets keep the wider gaps of [crosstalk-differential-and-routing.md](./crosstalk-differential-and-routing.md) (XTK-03, XTK-11).
  - Take voltage spacing from the applicable standard: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md). Never use published flashover or breakdown curves of flexible wiring: they have no margin.
  - Stop short of the outline: copper to edge is in [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md) (CLR-16). Ask the flex fab for its value, and add the material shift in [flex-fabrication-and-terminations.md](./flex-fabrication-and-terminations.md) (FLP-14).
  - For equal trace cross-section and allowable temperature rise, thinner cores tend to reduce current capacity. A nearby copper plane can improve cooling. No general flex factor is given. See [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md) (TRC-09).
- **How to Check**: Outside bends, flag large empty strips beside narrow traces unless needed for impedance, crosstalk or FLX-15. After widening rerun voltage-class spacing and copper-to-outline DRC.

<!-- rule: FLX-19 -->
### Pads in Flex
- **Action**: Make flex pads as large as the space allows, with rounded corners. Join every trace to its pad with a teardrop. Prefer pads that are longer along the trace, with extra copper beyond the hole on the far side.
- **Conditions**: Nonplated component holes in single-sided flex need a much larger solderable pad than plated holes. Set a separate minimum annular ring for each kind.
- **Exceptions / Trade-offs**:
  - A round pad with a teardrop is acceptable. A round pad met directly by a narrow trace is not.
  - On rigid boards large pads need no teardrop, see [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md). On flex they do.
- **How to Check**: Filter the pads in the flexible area: each one with a trace has a teardrop. If plated and nonplated holes both occur, the design rules hold a ring minimum for each, confirmed by the fab.

<!-- rule: FLX-20 -->
### Coverlay Openings at Pads
- **Action**: Let the coverlay hold the pad down. Size pad and opening so that the edge of the opening crosses wide pad copper and never the narrow trace alone.
- **Conditions**: Two good forms. Acceptable: a teardrop pad larger than the opening, covered all around. Preferred: a pad elongated along the trace whose two ends run under the coverlay, while the opening is wider than the pad across the trace.
- **Exceptions / Trade-offs**:
  - Unacceptable: an opening larger than a round pad, so that the whole pad is bare.
  - A misplaced coverlay covers part of the solderable area and frees the pad elsewhere. In single-sided flex the coverlay is what keeps the pad from lifting. The sources give no reliable figure for the share of the edge it must hold: agree it with the fab.
- **How to Check**: Shift the coverlay layer by the fab's registration tolerance in each direction. Each time the solderable area still meets its minimum, and the coverlay still lies on the pad as in one of the two good forms. Opening sizes and tolerances by coverlay type are in [flex-materials-and-coverlay.md](./flex-materials-and-coverlay.md).

<!-- rule: FLX-21 -->
### Traces, Pads and Outline at a Stiffener Edge
- **Action**: Run traces straight across the edge of a stiffener. Set pads and holes well back from it, with teardrops. Begin any trace bend beyond it as a smooth curve, and round the inside corners of the flex outline near it.
- **Conditions**: The edge concentrates stress.
- **Exceptions / Trade-offs**: The measures are shown in a drawing without dimensions. Ask the fab for the distance of pads and holes from the edge, and for the overlap of stiffener and coverlay. Relief at the edge itself is in FLX-32.
- **How to Check**: Overlay the stiffener outline. No pad, hole or trace corner lies at the edge or inside the distance the fab named, and the outline has no sharp inside corner there. Tear stops are in [flex-fabrication-and-terminations.md](./flex-fabrication-and-terminations.md).

<!-- rule: FLX-22 -->
### Where a Stiffener Goes
- **Action**: Put a stiffener wherever flex carries the weight of a part or connector, or plugs into a connector. Choose side and material by the use in the table.
- **Conditions**: All part types: thin flex lacks the strength for assembly.
- **Exceptions / Trade-offs**: The first table row does not fit an end for an edge card connector, which needs a rigid stiffener that gives the thickness the connector requires, with a lead-in at the front edge: [flex-fabrication-and-terminations.md](./flex-fabrication-and-terminations.md) (FLP-26).
- **How to Check**: Every part and connector on flex has a stiffener on the side the table names, or the assembler has agreed to do without. For a plug-in end the stack-up sum equals the thickness in the connector datasheet.

| Use | Side of the stiffener | Material | Adhesive |
| :--- | :--- | :--- | :--- |
| Flex end that plugs into a connector | Under the exposed trace ends, on the side away from them. It sets the plug thickness | PI film if the flex is reflowed with it. Otherwise polyester (PET) film, the low-cost choice, within its service temperature (FLX-23) | PSA |
| Leaded parts | On the component side; the leads are soldered on the other side | Fairly thick, heat-resistant board such as glass epoxy | Heat resistant; thermosetting for high reliability |
| Surface-mount parts | Opposite the parts | Thin heat-resistant film such as PI | See FLX-23 |

<!-- rule: FLX-23 -->
### Stiffener Material and Adhesive
- **Action**: Use glass epoxy or paper phenol for thick stiffeners and PI or polyester film for thin ones. Bond with thermosetting adhesive where the joint carries stress or its position must hold, and with PSA where some creep is acceptable.
- **Limit / Target** (typical values): See the tables.
- **Conditions**: Do not solder at a polyester stiffener or reflow flex that carries one, and use polyester only below the service temperature limit in [flex-materials-and-coverlay.md](./flex-materials-and-coverlay.md) (FLM-03). Do not use thermosetting adhesive with paper phenol or polyester, because they do not stand its heat.
- **Exceptions / Trade-offs**:
  - PSA is widely used, cheapest and stands soldering, but it cannot hold an exact position under stress. Thermosetting adhesive needs a long heat-press cycle.
  - Aluminum or stainless steel can be bent to shape after bonding. A metal stiffener is a conductor: keep the clearances to hardware in [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
  - Refractory materials and extra flex layers also serve as stiffeners, and flex bond ply as adhesive, processed as the maker says.
- **How to Check**: The drawing names material, thickness and adhesive of each stiffener. Compare each pair with the "thermosetting" row, and each soldered or reflowed area with the "soldering" row. The hottest service temperature at a polyester stiffener lies below its limit.

| Stiffener | Paper phenol | Glass epoxy | PI | Polyester | Metal |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Thickness (µm) | 500 to 2500 | 100 to 2000 | 25 to 125 | 25 to 250 | Very wide range |
| Thickness (mil) | 20 to 98 | 4 to 79 | 1 to 5 | 1 to 10 | Very wide range |
| Soldering | Possible | Possible | Possible | No | Possible |
| Thermosetting adhesive | No | Possible | Possible | No | Possible |
| Cost | Low | High | Medium | Low | Medium |

| Adhesive | Thermosetting epoxy or acrylic | Hot-melt PI | PSA |
| :--- | :--- | :--- | :--- |
| Bond strength, reliability | High | High | Acceptable |
| Creep | Small | Small | Large |
| Soldering | OK | OK | OK |
| Process | Complicated, 160 to 180°C | Complicated, above 330°C | Simple, room temperature |
| Material cost; total cost | Low; high | High; very high | Low; low |

<!-- rule: FLX-24 -->
### Impedance of Flex Traces
- **Action**: Calculate impedance, loss and resistance of flex as on a rigid board, but with the thickness and Dk of the real film, adhesive and coverlay. Use microstrip (one plane) or stripline (trace between two planes).
- **Limit / Target** (chart example): Covered 75 Ω stripline, Teflon Dk 2.1, 2 oz copper, maximum 62 mil (1.57 mm) overall. Subtracting two shields and two cover coats leaves 50 mil (1.27 mm) between planes including carrier film. The source's chart gives about 17 mil (0.43 mm) width. This agrees with the single-dielectric estimate in IMP-12 but remains unverified for the actual stack.
- **Conditions**: Flex used as a cable has long parallel runs, so impedance matters more than on a short board trace. Decide by rise time and length, not by the old 50 MHz threshold for flex, which ignores the edge: [critical-length-reflections-and-noise.md](./critical-length-reflections-and-noise.md).
- **Exceptions / Trade-offs**:
  - In a bend a solid plane under narrow traces is ruled out (FLX-15): use FLX-25. A bonded stripline has three conductor layers, more than FLX-06 allows, so keep it out of bends.
  - Coverlay lowers the impedance of a microstrip: calculate with it in place.
  - The sources give film Dk up to 10 MHz, in one table for about 100 MHz (exponent hard to read), never for GHz: ask the film maker.
  - Flex width, electrical needs and process limits set the spacing between striplines.
  - Avoid the printed flex formulas. The chart example's width divided by plane spacing is 17/50 = 0.34. The stripline formula requires a ratio much greater than 0.35. The simple microstrip formula ignores fringing. For solvers, curves, tolerance and coupons see [impedance-control.md](./impedance-control.md).
- **How to Check**: Enter copper geometry and conductivity in the field solver, plus each dielectric's thickness and Dk at the operating frequency. Have the fab confirm the width. For controlled impedance, order a time domain reflectometer (TDR) test.

<!-- rule: FLX-25 -->
### Differential Pairs Through a Bend
- **Action**: Choose one of the three structures in the table for a fast pair through a flexing section. Keep the copper around the pair symmetrical, and calculate the impedance with that structure.
- **Limit / Target** (typical values, one example structure): See the second table, for 4 mil (0.10 mm) traces. Film thickness, Dk and copper thickness are not stated, so use only the trend: more offset gives a higher impedance.
- **Conditions**: Unequal spacing to the mesh makes the field lopsided. In the second table d is the sideways gap between the facing edges of the upper and lower trace.
- **Exceptions / Trade-offs**: All three are published for flexing sections, but the source allows only one conductor layer in a dynamic area. Default: mesh and offset pair for static bends. In a dynamic area use the coplanar form with all copper and coverlay of the other side removed (FLX-10). Put the exchange vias of an offset pair beside the bend (FLX-16). No life data are given.
- **How to Check**: Throughout the bend verify mesh symmetry about the pair or equal gaps from each outer trace edge to adjacent ground. Model the actual mesh or ground opening instead of a solid plane.

| Structure | Build | Remark |
| :--- | :--- | :--- |
| Edge-coupled microstrip over a mesh ground | Pair on one side, mesh on the other, centered under the pair | Very common |
| Coplanar pair without opposing ground | Ground flanks the pair on both sides. Where opposite ground remains beside the pair, its opening is wider than the signal-side opening. Measure each between the facing inner edges of the left and right grounds on that layer. | Popular, PCI Express example, simulated at 12.5 GHz |
| Offset broadside pair | The two traces on opposite sides of the film, sideways offset; planes pulled back from the bend; the traces change sides through a pair of vias, like a twisted pair | New design, no exchange interval given |

| Offset d (mil) | 0 | 0.5 | 1 | 1.5 | 2 | 2.5 | 3 | 3.5 | 4 | 4.5 | 5 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Differential impedance (Ω) | 72 | 78 | 83 | 88 | 93 | 98 | 103 | 108 | 112 | 117 | 121 |

<!-- rule: FLX-26 -->
### Shields on Flex
- **Action**: Shield fast flex cables. In static bends use copper mesh, printed paste or thin aluminum foil. For dynamic bends default to a separate outer shield flex, gapped through the bend and joined only at both ends.
- **Conditions**: Match cable flexibility. Keep solid copper shields off bending signal flex.
- **Exceptions / Trade-offs**:
  - On rigid boards planes are solid: [grounding-and-return-paths.md](./grounding-and-return-paths.md).
  - Printed and foil shields also serve frequently bent cables. In dynamic bends use mesh, printed paste or thin aluminum on a separate shield flex by default. An alternative arrangement must pass life testing (FLX-08) and still meet FLX-10. A conductive shield layer counts toward the one-layer limit on each flex.
  - Mesh pitch, line width and their effect on impedance are not given. Use the flex fab's rules and a field solver.
- **How to Check**: Inspect bend sections for the specified shield and layer count. Dynamic life tests must pass with the shield in place. Verify grounding without bridging isolated grounds.

| Shield | Shielding | Flexibility and cost |
| :--- | :--- | :--- |
| Screen-printed silver paste | High | High flexibility |
| Screen-printed carbon paste | Limited | Low cost |
| Thin aluminum foil with thin flexible adhesive | Reliable | Reliable |

<!-- rule: FLX-27 -->
### Ground Conductors Between Flex Traces
- **Action**: Where capacitive coupling matters in a flex or flat cable without a plane, put a grounded conductor between the noisy and the sensitive conductor, as well as one on each outer side. Never leave these conductors floating. If the sensitive line has its own return beside it, put the return on the side of the noisy pair.
- **Limit / Target** (measured example): With grounded conductors on the outer sides only, capacitance falls to 0.8 of its value. With one between the two as well it falls to 0.12 (figure) or by 85 percent (text). Floating ones raise it slightly. Crosstalk values are in the table.
- **Conditions**: Capacitive coupling only. In the table no shield or grounded conductor changed inductive crosstalk. It fell from 23 to 9 µV/A/ft only when the sensitive pair moved one conductor farther away. Smaller loops and more distance are the cure: [crosstalk-differential-and-routing.md](./crosstalk-differential-and-routing.md).
- **Exceptions / Trade-offs**: Over a plane use the room as spacing instead: a guard trace brings little and, even with both ends grounded, can resonate and raise the coupling. In the 0.12 case the middle conductor also moves the two signals apart.
- **How to Check**: Without a plane, each noisy conductor has a grounded one between it and the next sensitive line, or shield and spacing alone meet the noise budget. Follow each guard to its ground connection. No guard joins the two grounds of an isolation barrier, or reaches into its gap.

Capacitive crosstalk in µV/V/ft into 5000 Ω. Conductors 1 and 2 disturb. That they are numbered in order across the cable is assumed:

| Sensitive pair; grounded conductor | 3 and 4; none | 3 and 4; 3 | 3 and 4; 4 | 4 and 5; none | 4 and 5; 3 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| No shield | 6.9 | 3.4 | 16.8 | 3.0 | 0.4 |
| Grounded aluminum on one side | 2.3 | 0.5 | 5.2 | 0.2 | 0.1 |
| Grounded aluminum on both sides | 0.4 | 0.0 | 0.8 | - | - |

<!-- rule: FLX-28 -->
### Loss of Long Shielded Flex
- **Action**: Check attenuation before you replace a coaxial cable by a long flex. Expect about 2.4 to 3.3 times as many decibels.
- **Limit / Target** (typical values, one example, read from a chart): See the table. Flex: copper 25 × 2.7 mil (0.64 mm × 69 µm), 20 mil (0.51 mm) gaps, 3 mil (76 µm) polyester on each side, aluminum shield on one or both sides. Coaxial cable: RG-55.
- **Conditions**: The low impedance of such flex raises its conductor loss. Calculate other films, copper and impedances yourself: [high-speed-materials-and-loss.md](./high-speed-materials-and-loss.md).
- **How to Check**: Multiply loss per length by the length at the highest signal frequency, and compare with the loss budget of the link.

| Frequency (MHz) | Flex, dB per 100 ft (dB/m) | Coaxial cable, dB per 100 ft (dB/m) |
| :--- | :--- | :--- |
| 1 | 0.85 (0.03) | 0.35 (0.01) |
| 10 | 3.5 (0.11) | 1.4 (0.05) |
| 100 | 14 (0.46) | 4.7 (0.15) |
| 1000 | 55 (1.8) | 17 (0.56) |
| About 3000 | 100 (3.3) | 30 (1.0) |

<!-- rule: FLX-29 -->
### Layers of a Rigid-Flex
- **Action**: Put the flex layers in the center of the stack and let them run through all rigid parts. Cut back prepreg and rigid material over the flex window. Use higher circuit density to save layers.
- **Limit / Target** (fab capability): 2 to more than 30 layers have been built. The sources see no fixed limit for the number of flex layers.
- **Conditions**: Rigid parts have outer layers of glass epoxy or glass polyimide. Through holes and blind vias like those of rigid multilayers are available there, and so are nearly all part types and assembly methods, including dense surface mount.
- **Exceptions / Trade-offs**:
  - Wire-bonded and flip-chip dies may be an exception on rigid-flex. Ask before you plan them.
  - Rigid-flex costs much more than a rigid board of the same size. Parts with terminations in both rigid and flexible areas are perhaps the most complex kind.
  - General rules: [stackup-and-materials.md](./stackup-and-materials.md).
- **How to Check**: The fab has reviewed the layer count against its own capability before layout. In the stack drawing the flex layers lie in the center, and no rigid material or prepreg crosses the flex window.

Example with 8 conductor layers. Top half; the bottom half mirrors it:

| Layer | Conductor layers | At the flex window |
| :--- | :--- | :--- |
| Resin-coated copper | 1 | Removed |
| Rigid inner layer, copper on its inner face | 1 | Window |
| Prepreg, 2 sheets | - | Window |
| Double-sided flex | 2 | Continues |
| Prepreg, 2 sheets (center of the stack) | - | Window, which leaves an air gap |

<!-- rule: FLX-30 -->
### Materials at the Plated Holes of Rigid-Flex
- **Action**: Keep high-expansion material away from plated holes. In the rigid parts bond with glass-reinforced prepreg, not with unreinforced flex bond ply. End the coverlay a short way inside the rigid edge, before the first plated hole. Prefer adhesiveless laminate for the flex layers.
- **Conditions**: Unreinforced flex material expands strongly when heated, its adhesives even more than the film. This can crack plated holes in the barrel or at the corner. Acrylic has a low Tg and gave more barrel strain than epoxy polyimide adhesive in a −65 to 125°C study.
- **Exceptions / Trade-offs**:
  - Acrylic is still the usual coverlay adhesive and fits there, as long as the coverlay ends before the holes. Where acrylic must lie in the hole area, plan plasma etching to remove its drill smear. Permanganate is also used, but too long a dwell can swell some resins.
  - Do not assume that the highest strain sits at mid-barrel. The place depends on bonding material, plating, hole size and board thickness: [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md).
  - Glass-reinforced areas can grow conductive anodic filaments (CAF), pure flex material cannot: [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md).
  - If pads lift again and again after thermal stress tests, redesign with other materials.
- **How to Check**: Plated-hole sections show no coverlay or unreinforced flex bond ply unless the fab approves thermal cycling results and smear removal for that exception. Request a drill study for unusual materials or layer counts.

<!-- rule: FLX-31 -->
### Material Sets and Film Thickness for Rigid-Flex
- **Action**: Choose the standard or the high-performance column of the table for each element, together with the fab. Use PI film of at least 50 µm (2 mil) for the flex inner layers.
- **Limit / Target** (rule of thumb): 50 µm (2 mil) minimum. Thicker film is generally recommended.
- **Conditions**: Thicker film stays stable through several hot processes, so features stay aligned for drilling. All materials must also stand soldering, lead-free above all.
- **Exceptions / Trade-offs**:
  - Thicker film makes the bend stiffer (cube of thickness), and FLX-12 asks for thin film in moving flex. Default: 50 µm for static bends. For a dynamic rigid-flex agree thinner film with the fab and test both hole alignment and flexing life.
  - The table lists a bonding sheet with acrylic as standard. In the rigid parts, where plated holes cut it, prefer the prepreg of the same row (FLX-30).
  - Hot-melt PI adhesive gives very high reliability, less thickness and much less drill smear. It needs special equipment and is processed above 300°C, by the table in FLX-23 above 330°C. Default: plan for above 330°C until the adhesive maker states its value.
  - Consider an all-polyimide construction to keep smear low. PI adhesive stands heat better than acrylic or epoxy.
- **How to Check**: The stack names one entry per row, and the fab confirms that it has built this combination. If hot-melt PI is named, the fab has a press for above 330°C, or for the adhesive maker's temperature.

| Element | Standard | High performance |
| :--- | :--- | :--- |
| Flexible film | Traditional PI (Kapton H, Apical AV) | Improved PI (Kapton E, Apical HP, Upilex S) |
| Double-sided laminate | Rolled copper with acrylic or epoxy adhesive | Rolled copper on cast or laminated PI |
| Coverlay | Traditional PI with acrylic or epoxy adhesive; flexibilized epoxy suits many static designs | Newer PI with hot-melt PI adhesive |
| Bonding sheet | PI with acrylic on both sides; epoxy glass prepreg | Newer PI with hot-melt PI on both sides; polyimide glass prepreg |
| Rigid laminate | Glass epoxy | Glass BT, glass polyimide |
| Solder mask | Liquid or dry film, photoimageable | Same |
| Finish | OSP, nickel/gold, solder | Same |

<!-- rule: FLX-32 -->
### Strain Relief Where Flex Leaves a Stiff Part
- **Action**: Where the flex leaves a stiffener or rigid part, break (round off) the edge of the stiff part, or form a fillet in the corner between edge and flex. Put the chosen form on the drawing.
- **Conditions**: High-reliability products above all, and any moving flex (FLX-14).
- **Exceptions / Trade-offs**: No radius, fillet size or fillet material is given for the general case. Silicone rubber is shown for moving flex. Inspection only checks an edge treatment that is on the drawing.
- **How to Check**: Each line where flex leaves a stiff part has a callout for edge break or fillet, or a note why none is needed. First articles show it.

<!-- rule: FLX-33 -->
### Build Order, Flex Window and Transition
- **Action**: Give the fab the outline of each flex window. Agree before release on bond material, spacers, final routing and the removal of rigid material over the flex. Place vias and coverlay openings so that they fit the build order.
- **Conditions**: Typical order: vias inside the flex layers, flex pattern, coverlay, lamination of flex layers with windowed bonding sheets, lamination of the rigid outer layers with routed windows, drilling, plasma etching, hole plating, outer pattern, solder mask, finish, routing, inspection. It follows that:
  - Vias between the two sides of one flex layer must be made before its coverlay goes on.
  - The flex layers usually need no coverlay openings. They connect through holes plated after the rigid lamination. The source names no exception for exposed pads in the flexible area itself: ask the fab how and when they are opened.
  - The bonding material has a window at the flexible area. A removable spacer of the same size and thickness keeps the surface flat and comes out at final routing.
- **Exceptions / Trade-offs**: Final routing at the transition can need much hand work, and there is no standard method. Air trapped in the panel can delaminate it under vacuum, so it may need vent holes, sealed before wet processing, commonly with epoxy: ask the fab.
- **How to Check**: The data contain a closed outline of each flex window on its own layer. The fab's reply names bond material, spacer, vent holes and the way the window is opened. No via inside a flex layer needs an opening in the coverlay above it.

## Common Pitfalls, Myths & Trade-offs

<!-- rule: FLX-34 -->
### Myth: One Flex for All Wiring Is Cheapest
- **Action**: Do not assume that a single flex or rigid-flex that carries all the wiring is the best solution. Compare it with two or more simple circuits joined by connections.
- **Conditions**: Above all large-volume consumer products. One circuit saves connectors, cables and soldering, but its outline can become so large and complicated that it costs far more.
- **Exceptions / Trade-offs**: Each split adds a connection. Where weight and reliability come first, that can speak for one rigid-flex (FLX-02).
- **How to Check**: Compare both variants on the fab's panel: circuits per panel, process steps, connectors and assembly work.

<!-- rule: FLX-35 -->
### Taking a Stiffened Flex for a Rigid-Flex
- **Action**: Before you order rigid-flex, check whether a single-sided, double-sided or multilayer flex with a stiffener bonded on afterwards does the job.
- **Conditions**: The two can look alike. In rigid-flex, plated holes run through the rigid outer layers and the flex layers between them. A stiffener carries no circuit and only supports the weight of parts or connectors.
- **Exceptions / Trade-offs**: The stiffened flex is typically much cheaper. It cannot replace rigid-flex where the rigid part itself must carry wiring layers.
- **How to Check**: Remove all copper of the rigid outer layers in a trial. If the wiring still fits on the flex layers, quote the stiffened flex.

<!-- rule: FLX-36 -->
### Stiffeners Add Hand Work
- **Action**: In volume production panelize the stiffeners at the same positions as the flex circuits, join the two panels for assembly, and cut the tabs afterwards.
- **Conditions**: Bonding stiffeners is usually hand work. Panelized, they also carry the flex through soldering.
- **Exceptions / Trade-offs**: The assembler defines the assembly panel. Panel size and separation are in [panelization-and-board-outline.md](./panelization-and-board-outline.md). No tab size for stiffeners is given.
- **How to Check**: Overlay the stiffener panel on the flex panel: every stiffener lies on its circuit, and the tabs can be reached for cutting. Material and adhesive stand the soldering step (FLX-23).

<!-- rule: FLX-37 -->
### Solderless Aluminum-Core Rigid-Flex Is a Proposal
- **Action**: Do not plan a product on the "SAFE" (solderless assembly for electronics) aluminum-core rigid-flex as if it were a standard process. Treat it as development work with a fab that agrees to it.
- **Limit / Target** (project target): The claimed cost, 25 to 35 percent below usual methods without components, is an estimate, and the source itself says that savings may be less.
- **Conditions**: The source calls the process prospective, with test vehicles still in preparation. Tested, burned-in packaged parts sit in cavities of a metal sheet, flush with its surface, and laser-drilled build-up vias connect to them. Expected gains: heat spreading, shock protection, smaller pads.
- **Exceptions / Trade-offs**: If you explore it:
  - Match cavity depth to part height, and allow for anodizing or coating, which shrinks every cavity dimension.
  - Prefer packages with copper terminations and one pitch for all parts, for example 0.5 mm (20 mil).
  - Insulate through holes from the metal: drill, fill with polymer, drill again (an epoxy-coated core may not need this). Seal bare aluminum edges.
  - Between rigid areas thin the metal so that it bends and serves as common ground, or etch it away for more flexibility or isolated grounds. Whether the film stays there is unclear: ask.
- **How to Check**: The project plan lists it as development, with test vehicles and a conventional fallback design.

## Related Topics

- [flex-materials-and-coverlay.md](./flex-materials-and-coverlay.md): films, temperature limits, foil, adhesives, coverlay
- [flex-fabrication-and-terminations.md](./flex-fabrication-and-terminations.md): holes, material shift, outline, tear stops, terminations
- [impedance-control.md](./impedance-control.md): solver, curves, tolerance, coupons, flex capacitance
- [critical-length-reflections-and-noise.md](./critical-length-reflections-and-noise.md): critical length
- [crosstalk-differential-and-routing.md](./crosstalk-differential-and-routing.md): pair targets, spacing, guard traces over planes
- [high-speed-materials-and-loss.md](./high-speed-materials-and-loss.md): Dk, Df and trace loss
- [grounding-and-return-paths.md](./grounding-and-return-paths.md): solid planes
- [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md): voltage spacing, isolation, insulation thickness, copper to edge, hardware clearance
- [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md): current checks (TRC-28)
- [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md): annular ring, hole plating on flex
- [layout-setup-and-routing-strategy.md](./layout-setup-and-routing-strategy.md): trace corners
- [stackup-and-materials.md](./stackup-and-materials.md): general rules
- [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md): plated hole life
- [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md): CAF
- [panelization-and-board-outline.md](./panelization-and-board-outline.md): assembly panels
- [fab-assembly-release-and-reviews.md](./fab-assembly-release-and-reviews.md): drawing notes
- [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md): flex standards

## Not Covered Here

- Use IPC-2223 and the flex fab's design rules for: minimum static bend radius by layer count or thickness (FLX-05); angle of traces to a bend line, and distance of holes, vias and pads from it (FLX-16 is a default).
- Mesh pitch and line width of hatched planes and shields, and their effect on impedance: flex fab's rules and a field solver.
- Ask the flex fab for:
  - Extra length per layer of a bookbinder construction (FLX-07); offset between traces on the two sides of a bend (FLX-15).
  - Dimensions of pads, teardrops, tapers and curves, and the ring of nonplated holes (FLX-17, FLX-19).
  - Share of the pad edge the coverlay must hold in single-sided flex, limits for adhesive squeeze-out and solder wicking (FLX-20).
  - Overlap of stiffeners onto flex and coverlay, distance of pads from a stiffener edge (FLX-21).
  - Distance of plated holes from the rigid-to-flex transition, size of an edge break or fillet (FLX-30, FLX-32).
- Current factors for flex traces: measure or use thermal analysis.

## Quick Review Checklist

- [ ] The need for flex is named, and total costs were compared (FLX-01)
- [ ] The construction is the simplest that works, and every layer is drawn (FLX-02)
- [ ] The fab commented on the layer construction before layout began (FLX-03)
- [ ] For a portable product each exposure has a test or property in the specification (FLX-04)
- [ ] Each bend has type, location, radius, angle, direction and cycles. Static radii meet both IPC-2223 and fab minima (FLX-05)
- [ ] No bonded flex stack in a bend has more than two conductor layers (FLX-06)
- [ ] Flex layers that share a bend are unbonded there; a bookbinder part has agreed bend direction and layer lengths (FLX-07)
- [ ] A test of the real stack proves the life of each dynamic bend (FLX-08)
- [ ] In dynamic areas the conductor lies at the center of the stack, or a life test covers the difference (FLX-09)
- [ ] Dynamic areas have conductors on one side of each flex layer, no holes, no plated copper on traces and no coverlay on the empty side (FLX-10)
- [ ] Dynamic flex has RA foil, or a passed life test with another foil (FLX-11)
- [ ] Films in dynamic areas are PI; each layer is the thinnest practical or has a recorded reason; safety insulation has its standard's thickness; coverlay is film or life-tested (FLX-12)
- [ ] A hinge starts from the matching row of the hinge table and was tested with the real motion (FLX-13)
- [ ] The moving flex keeps its planned bends over the full travel, without a reverse bend at the stiff edge (FLX-14)
- [ ] In double-sided static bends traces are offset, and no narrow traces lie opposite solid copper (FLX-15)
- [ ] Traces cross each bend straight, at 90° and with constant width, without corners, pads or vias; exceptions have the fab's written consent, and none puts a hole in a dynamic area (FLX-16)
- [ ] Flex traces turn in arcs and change width through tapers (FLX-17)
- [ ] Outside bends, fill free width unless impedance, crosstalk or opposing copper prevents it. Check voltage spacing and outline distance everywhere (FLX-18)
- [ ] All flex pads with a trace have teardrops; plated and nonplated holes have separate ring minimums (FLX-19)
- [ ] With the coverlay shifted by its tolerance, the opening edge still crosses wide pad copper, never the narrow trace alone, and the solderable area is large enough (FLX-20)
- [ ] No pad, hole, trace corner or sharp outline corner lies at a stiffener edge or within the fab's distance (FLX-21)
- [ ] Every part and plug-in end on flex has a stiffener on the correct side, or the assembler agreed to do without; a plug-in end has the connector's thickness (FLX-22)
- [ ] No polyester stiffener at soldering or reflow or above its service temperature limit, and no thermosetting adhesive on paper phenol or polyester (FLX-23)
- [ ] Solve flex impedance with actual copper, film, adhesive and coverlay data. Confirm width with the fab, order TDR for controlled impedance and keep bonded stripline out of bends (FLX-24)
- [ ] In a bend a mesh is symmetrical about the pair, and a coplanar pair has equal trace-to-ground gaps and a wider opening in any opposite ground; in dynamic areas the pair's flex has no copper on the other side (FLX-25)
- [ ] Shield fast flex cables without bridging isolated grounds. In static bends use copper mesh, printed paste or thin aluminum foil. In dynamic bends default to separate shield flex, meet FLX-10 and pass life tests with the shield installed (FLX-26)
- [ ] Without a plane, grounded conductors separate noisy and sensitive lines, or the noise budget is met without them; none floats, joins isolated grounds or reaches into an isolation gap (FLX-27)
- [ ] The loss of a long flex fits the link budget at the highest frequency (FLX-28)
- [ ] The rigid-flex has its flex layers in the center and nothing rigid across the flex window (FLX-29)
- [ ] Plated holes avoid coverlay and unreinforced flex bond ply unless the fab approved thermal cycling results and smear removal (FLX-30)
- [ ] Rigid-flex inner films are at least 50 µm (2 mil), or a dynamic design has thinner film agreed and tested (FLX-31)
- [ ] Each exit of flex from a stiff part has an edge break or fillet on the drawing, or a note why not (FLX-32)
- [ ] The flex window outline is in the data, and the fab has confirmed bond material, spacers, vents and transition (FLX-33)
- [ ] One large flex was compared with several simple ones, and rigid-flex with a stiffened flex (FLX-34, FLX-35)
- [ ] In volume production the stiffener panel matches the flex panel (FLX-36)
- [ ] No product schedule depends on aluminum-core solderless rigid-flex (FLX-37)
