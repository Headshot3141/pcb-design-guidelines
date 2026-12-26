# Layout Setup and Routing Strategy

## When to Read This

- Starting a layout: inputs, schematic data, CAD template, grids, design rules, net classes.
- Default trace widths and via drill.
- Judging whether the parts can be wired in the planned area and layers.
- What to route first, on which layers, by hand or autorouter.
- Whether 90-degree trace corners are allowed.

Where to start:
- New board, first setup: SET-01 to SET-08, SET-10, SET-13 (BGA: SET-14); with fast signals also SET-09, SET-11.
- Will it fit, and on how many layers: SET-17, SET-21, SET-22, then SET-18 to SET-20.
- Ready to route: SET-24 to SET-29, and SET-33 before using an autorouter.
- Simple two-layer board: SET-07, SET-08, SET-15, SET-31.

## Core Rules & Quantitative Guidelines

<!-- rule: SET-01 -->
### Order of the Layout Work
- **Action**: Work in this order: create the board file; draw outline and keepout; set the design rules; create the stackup; place parts; route; complete a DRC; prepare documentation; send the files out.
- **Conditions**: In every step serve connectivity, manufacture, reliability, assembly, bring-up, test, user experience and performance (DC resistance, current, signal, return and power routing, EMC).
- **Exceptions / Trade-offs**: Net class limits that depend on the placement, such as the topology of complex nets, are completed between placement and routing (SET-09).
- **How to Check**: Before the first part is placed, the board file holds outline, keepouts, design rules and stackup. At the end the fab gets Gerber and NC drill files, the assembler the assembly information and parts list: [fab-assembly-release-and-reviews.md](./fab-assembly-release-and-reviews.md).

<!-- rule: SET-02 -->
### Inputs to Collect Before Placement
- **Action**: Collect all listed inputs before netlist import and placement. Optimize placement, widths and layers for cost.
- **Conditions**: Timing, controlled impedance and maximum current or voltage together decide which combinations of trace width, length and dielectric thickness are allowed.
- **Exceptions / Trade-offs**: Data sheet layout advice does not always apply, but always read it.
- **How to Check**: Verify each row against supplied data. Assign missing inputs to owners but keep those rows open until verified.

| Input | What it must contain |
| :--- | :--- |
| Partitioning | Board size and number of boards; card cage or form factor with its maximum length and width |
| Outline | Shape, clearances, tolerances and keepouts that fit the enclosure; mounting, air flow, test access |
| Netlist | Clean, all parts and library paths correct |
| Data sheets of all major parts | Pin functions, rise times, timing that leads to matched lengths, critical signals and buses, size, footprint, cleaning, soldering and lead-free data |
| High-I/O parts | Local routing needs (SET-14, SET-25) |
| Signal list | High-current, important, noisy, differential and high-speed signals, and the impedances needed |
| CAD setup | Grids, precision, via sizes, default trace width and spacing, signals with critical length or spacing |

<!-- rule: SET-03 -->
### Layout Data in the Schematic
- **Action**: Put into the schematic everything the layout needs beyond connectivity. Agree beforehand how current, impedance and special notes are shown.
- **Conditions**: Schematic wires alone say nothing about signal integrity, power integrity or EMI.
- **Exceptions / Trade-offs**: Draw parts in their intended placement only where the schematic stays readable. If it does not fit one sheet, give each functional block its own.
- **How to Check**: Read the schematic as the layout designer would. The needs of each critical net and placement-sensitive part are visible. No page collects all decoupling capacitors, LEDs or test points.

| Item | How to show it |
| :--- | :--- |
| Layout, shielding and grounding needs | Written notes |
| Critical nets | Color, line width or name, and a net class (SET-10) |
| Decoupling capacitors, test points, LEDs, switches | Next to the IC or net they belong to |
| Part data | Package, footprint with 3D model, manufacturer part number, distributor number and availability, simulation model |
| Pin and part attributes | What the part does, special layout needs, source or load, signal rise time |
| Two-pin symbols | Always horizontal with pin 1 left, or vertical with pin 1 on top; origin at pin 1; built on a nominal grid |

<!-- rule: SET-04 -->
### Net Names
- **Action**: Name every net that is critical, will be probed, or needs its own constraint. Use one naming convention in the whole project.
- **Limit / Target** (rule of thumb): See the table.
- **Conditions**: A named net keeps its constraints when the design is edited. Two spellings are two nets: "5.0V" and "+5V" are not joined.
- **Exceptions / Trade-offs**: The sources differ on details, such as all capitals or not. Consistency matters more. The name helps people and filters, but the rules belong to the net class (SET-11).
- **How to Check**: In the net list, look for automatic names on critical nets, two spellings of one rail, spaces and decimal points.

| Net | Convention |
| :--- | :--- |
| Supply | v in place of the decimal point: +3v3 or VDD_3V3 |
| Rails in one series path | Same start plus a description: +5v_in, +5v_afterFilter |
| Differential pair | _P and _N at the end |
| Active low | _L at the end |
| Clock | CLK_ at the start |
| Switching node of a DC/DC converter | LX_ at the start |
| Serial lines | Source IC as prefix: FTDI_TX, never only TX or RX |
| Ground | One net for analog and digital circuits on a shared plane. Separate names, by function, only for grounds that are really separate, such as ESD or chassis, thermal, protective earth, isolated: [grounding-and-return-paths.md](./grounding-and-return-paths.md) |

<!-- rule: SET-05 -->
### CAD Template, Units and Precision
- **Action**: Start each board from a saved template, then change its values to suit this design. Choose one unit system for placement and routing and keep it.
- **Limit / Target** (standard value): 1 in = 25.4 mm, 1 mil = 0.001 in = 0.0254 mm, 1 mm = 39.4 mil. Usual precision (rule of thumb): 4 decimal places for metric boards, 2 for boards in mil.
- **Conditions**: Template contents: units, DRC settings, trace widths, via sizes, stackup, layer and net colors, drawing formats, title blocks. Keep one per layer count (2, 4, 6 and more) and one per special type, such as flex or a standard card-edge board.
- **Exceptions / Trade-offs**: Use the system of most parts. With mixed major parts, use one grid for all routing between them, often that of the most complex part (BGA). Use only one system for fanout patterns.
- **How to Check**: Compare units and precision in the board file with the plan. On every footprint drawing, confirm mil, mm or inch. Search notes for "mil" used to mean millimeter.

<!-- rule: SET-06 -->
### CAD Design Rules Matched to the Fab
- **Action**: Before placement, replace every default of the layout tool with values that fit the design and its fab. Turn on real-time checking so that the tool refuses a violation.
- **Limit / Target** (fab capability, confirm with your fab): Set the checked minimum to what the fab builds at no extra cost, not to the edge of its capability. Use larger values wherever the board has room.
- **Conditions**: Set these first: plane gap, part outline clearance, drill clearance and silkscreen clearance (they protect manufacturability), then trace length and clearance (performance). For fast designs add a second rule set for signal integrity (SET-09).
- **Exceptions / Trade-offs**:
  - A rule file supplied by the fab may be incomplete. Compare it with the rules on the fab's website.
  - A value the tool accepts can still be impossible to make. One board left at default settings was put on hold repeatedly for nearly every aspect.
  - Limits of ordinary boards are in [dfm-and-fabrication.md](./dfm-and-fabrication.md).
- **How to Check**: Compare the settings with the fab's current rule list, line by line. Each value equals the fab's no-cost limit or is safer, or the exception has a reason and the fab's agreement.

<!-- rule: SET-07 -->
### Default Trace Widths, Spacing and Via Drill
- **Action**: Assign widths by net class. Start with the table unless impedance or other constraints govern.
- **Limit / Target** (rule of thumb): See the table. 6 mil trace and space and the 13 mil drill are typical no-cost values; confirm with your fab.
- **Conditions**: Up to 1 oz foil. Raise trace and space minima for panel plating or heavier foil per [dfm-and-fabrication.md](./dfm-and-fabrication.md) (DFM-03). Signal traces run over a continuous return plane. On 1 oz copper, at about 40°C rise, these widths suit nets of at most about 1 A (signal) and 2 to 3 A (power). Inner 1/2 oz copper carries only about half as much.
- **Exceptions / Trade-offs**:
  - Estimate DC capacity by layer and copper weight with [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md). Check finished copper, board conditions and allowable rise. Widen for excess current or voltage drop.
  - The narrowest signal trace is set by the first limit reached: the fab's no-cost width, the current and temperature rise, or the acceptable series resistance.
  - Fine-pitch escapes and HDI need other sizes: [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md). Controlled impedance: [impedance-control.md](./impedance-control.md).
  - The spacing is a manufacturing value, not a voltage limit. For safety or arcing, see the standards in [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
  - Nor is it a crosstalk limit. Space parallel traces by their height above the plane, usually more than 10 mil apart: [crosstalk-differential-and-routing.md](./crosstalk-differential-and-routing.md).
  - For a 13 mil drill at 6:1, maximum thickness is 78 mil (exactly 1.9812 mm). Thicker boards, and the pad: [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).
- **How to Check**: Run DRC with minima raised as DFM-03 or the fab requires. List power traces below 20 mil and any trace below 6 mil: each belongs to a class with a stated reason. Compare each default net’s maximum DC current with its estimated capacity (first exception).

| Item | Default | Use |
| :--- | :--- | :--- |
| Signal trace width | 6 mil (0.15 mm) | Within the current limit for its layer |
| Power trace width | 20 mil (0.51 mm) | Within the current limit for its layer. Keep 20 mil even for 100 mA |
| Signal via, drilled diameter | 13 mil (0.33 mm) | All default nets |
| Trace spacing, preferred | 10 mil (0.25 mm) | Wherever routing allows; more between parallel traces |
| Trace spacing, minimum | 6 mil (0.15 mm) | Only where space is tight |
| Maximum width in the default rules | 20 mil (0.51 mm) | Raise it for high-current classes |

<!-- rule: SET-08 -->
### Default Features Against Noise on Every Board
- **Action**: Build the features listed below into every design, fast or not.
- **Conditions**: Traces without controlled impedance. Rise times so short that interconnects decide performance need more: [critical-length-reflections-and-noise.md](./critical-length-reflections-and-noise.md).
- **Exceptions / Trade-offs**:
  - At a galvanic isolation barrier the plane is split, and no trace, strap, pour or ground grid crosses the gap on any layer: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md). This holds for every rule here.
  - Small local copper shapes at ICs and decoupling capacitors are allowed. Other exceptions for pours: [grounding-and-return-paths.md](./grounding-and-return-paths.md).
- **How to Check**: Check the layout against each line of the list. View each layer alone: the gap of every isolation barrier is empty.

1. A low-inductance decoupling capacitor close to each IC: [decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md).
2. The default widths and via drill of SET-07.
3. Short traces from pads to ground vias, and no ground via shared by several pads.
4. Avoid copper fill on layers used for signal routing except as allowed above. Keep the ground plane of SET-15 even if CAD calls its layer “signal”.
5. A continuous return plane, on a two-layer board on the bottom. Few cross-unders (traces that dip into the plane layer to pass below others), each one short.
6. A ground strap across any cross-under that cannot be kept short. Length limit: [grounding-and-return-paths.md](./grounding-and-return-paths.md).

<!-- rule: SET-09 -->
### Electrical Rules Before Routing
- **Action**: Finish timing analysis, power design and transmission line rules before the first trace, ideally before the schematic. Turn them into geometric rules: trace width, layer use, spacing, pin order in the net, and length. Route strictly to them.
- **Conditions**: Any board with signals that need more than SET-08. Timing covers all variations in component delay and edge speed. Power design meets the voltage stability and ripple limits of each logic family. Transmission line rules give every load a good enough signal under all conditions.
- **Exceptions / Trade-offs**:
  - After placement, model the planned routing of complex nets, choose the best topology, set the pin order and lock it. See [transmission-lines-and-terminations.md](./transmission-lines-and-terminations.md).
  - If a noise budget calculated before routing balances, a geometry check after routing is enough, without board-level simulation. Otherwise refine the next route by post-route analysis.
  - Analysis cannot wait until after routing: models for every part are very hard to get, and a dense routed board has little room for repairs.
- **How to Check**: The rule table (SET-11) is dated before routing starts. After routing, compare width, spacing, layer, pin order and length of each constrained class with it.

<!-- rule: SET-10 -->
### Net Classes by Noise Problem
- **Action**: In the schematic, class every net by rise time, likely length, current, voltage or isolation, and sensitivity. Enter class rules by post-placement at latest, no more than needed.
- **Limit / Target** (rule of thumb): Table values separate classes, not design limits.
- **Conditions**: Confirm with data sheets and circuit designer which signals are critical, why, and how to control them (clocks, strobes, fast/noisy signals, major buses).
- **Exceptions / Trade-offs**:
  - One source ranks clean waveforms (clocks, strobes), timing (address, data), and other <5 ns edges, ignoring slower nets; another warns fast edges can fail any net (even reset). Default: edge time and length set rules; ranking sets order.
  - Give impedance-controlled nets a layer-unique width: [impedance-control.md](./impedance-control.md).
  - Class clocks and power-switching lines with wider spacing: [crosstalk-differential-and-routing.md](./crosstalk-differential-and-routing.md).
- **How to Check**: Unassigned-net report empty; <5 ns edges classed by rise time and length; high-voltage, mains, and isolated nets in dedicated classes.

| Net class | Applies to | Class rules |
| :--- | :--- | :--- |
| Default signal | Transmission-line effects negligible | SET-07 values, continuous return path |
| Default power | Within default power current limit | SET-07 values, close decoupling capacitors |
| High-current power | Above default current limit | Wider traces for accepted rise (e.g., 20°C) |
| High-voltage, mains, or isolated | Safety/arcing voltages or isolation-barrier sides | Air clearance, separate surface creepage, barrier keepouts per IPC-2221 / product safety standard: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md) |
| Controlled impedance | Short rise time and length risking reflections | Target impedance, on- or off-board termination |
| Topology sensitive | Above, plus branches causing reflections | Co-designed topology, impedance, termination |
| Crosstalk sensitive | Above, plus victim coupling | Spacing and routing between nets |
| Differential pair | All single-ended concerns | Plus pair length matching |
| High-speed serial | Usually pairs, >1 Gbps and longer than about 10 in (250 mm), or shorter with very fast edges: [high-speed-materials-and-loss.md](./high-speed-materials-and-loss.md) | Plus conductor and dielectric loss |
| Discontinuity sensitive | Short different-impedance regions (termination resistors, DC blocking capacitors, vias, connectors, test points) | Controlled impedance elsewhere; dominates above about 1 GHz bandwidth |

<!-- rule: SET-11 -->
### Technology Table for Net Class Rules
- **Action**: Start one technology table with the engineering drawing. Load its shared CAD rules by class attribute. Never hide classes in net names. Record net-specific timing and lock forced pin orders.
- **Conditions**: Most boards need few classes. Attributes work with any net name and let you display or route a class together.
- **Exceptions / Trade-offs**: Repeating shared rules per net invites errors (SET-09). For 48 V, mains, chassis ground, isolated circuits, or any safety/arcing voltage pair, same-layer edge-to-edge DRC spacing alone is insufficient for voltage isolation: take air clearance and surface creepage from IPC-2221 and the applicable product safety standard, enter class rules and verify each relevant pair, including pairs within a class ([clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md)).
- **How to Check**: Compare exported CAD constraints with the table. Check one row per class, a class for every net, individual constraints and both insulation paths for every applicable pair.

| Column | Meaning |
| :--- | :--- |
| Class label, logic technology | Short name, signal type |
| Sequencing type | Net pin order |
| Impedance; trace width | Width by layer if differing |
| Termination type, value | Series, parallel, Thevenin, AC, dual-parallel, diode, internal, or none; resistor value in ohms |
| Termination stub | D = driver, T = terminator, L = last load. For series D–T–L, specify maximum D–T distance. Parallel normally ends D–L–T. If the last two swap to D–T–L, specify maximum T–L distance |
| Stub length | Maximum branch length from its junction with the main line, separate from the termination stub |
| Detour limit | Max length beyond Manhattan (X + Y) distance; from delay, not percent |
| Pair match; class match | Allowed mismatch in pair; across bus |
| Spacing in class; to other classes | Edge to edge, same layer (not enough for voltage isolation; see Exceptions) |
| Allowed layers; route order; comments | Route order 1 to n (SET-26) |

Fast digital board starting classes:
- Signals: high-/medium-speed serial links and clocks, other differential clocks, LVDS, LVTTL 2.5/3.3, HSTL, SSTL_2, PECL, LVPECL, CML, GTL, TTL, PCI, I2C, JTAG (separate clock class per family).
- Supplies and safety: each power rail, reference voltages, analog/VCO supplies, 48 V, chassis ground; add high-voltage, mains, and isolated domains where present.
- Others: static (pull-up, pull-down), no-connect, not assigned.

<!-- rule: SET-12 -->
### Example Entries of a Technology Table
- **Action**: Use the table as a pattern. Derive your values from timing, noise budget and stackup.
- **Limit / Target** (example values, not limits): Signal classes are 50 Ω. Traces in design A: signals 5 mil (0.13 mm), wide class 15 mil (0.38 mm). Lengths: 0.5 in = 12.7 mm, 1 in = 25.4 mm.
- **Conditions**: In design A, "other" means the MOS classes (RAM, clock, unlabeled) for LVDS, GTL and ECL. The MOS rows print "see above", the wide row names no class. Layers in design A: signals 2, 5, 6 and 9, unlabeled also 1 and 10, wide 2 and 9; in design B 2 to 21.
- **Exceptions / Trade-offs**: These spacings are for crosstalk. The wide class carries ±12 V; its 12 mil is no voltage rule (SET-07).
- **How to Check**: Each value in your table has a calculation or data sheet. One copied from here fails.

| Class | Termination (Ω), series at the source | Max branch length | Spacing in class / other | Route order | Length |
| :--- | :--- | :--- | :--- | :--- | :--- |
| A: wide power | none | - | - / 12 mil | 1 | - |
| A: LVDS | Parallel 100, across the pair | 0 | 6 / 12 mil | 2 | "LENGTH TUNE" 500 mil; not stated if in a pair or between pairs |
| A: GTL | Parallel 50 to +1.2 V | 0.5 in | 6 / 12 mil | 3 | - |
| A: RAM data | Series 20 | 0 | 8 / 12 mil | 4 | - |
| A: system clock | Series 30 | 0 | 8 / 12 mil | 5 | "MATCH 3", not explained |
| A: RAM address | Series 10 | 1 in | 8 / 12 mil | 6 | - |
| A: ECL (PECL) | Thevenin 50 | 1 in | 6 / 12 mil | 7 | - |
| A: unlabeled | Series 30 | 1 in | 8 / 12 mil | 8 | - |
| B: high-speed serial (LVDS) | Internal 50 | 0 | above 12.5 / above 25 mil | 1 | Match: pair 0.06 in, bundle 2.4 in |
| B: JTAG (CMOS) | Series | 0.5 in | 10 / 20 mil | 2 | Detour limit 1 in |
| B: "LSSL" (CMOS, name not explained) | Series, within 0.3 in of the driver | 0.5 in | 10 / 20 mil | - | Detour limit 2 in |

<!-- rule: SET-13 -->
### Placement and Routing Grid
- **Action**: Place parts on the largest grid that works. Route traces and vias on a grid too, not by spacing rules alone. After a connection that needs a finer grid, return to the normal grid at once.
- **Limit / Target** (rule of thumb): 5 mil (0.127 mm) routing grid for ordinary boards in mil units; a finer one is rarely needed.
- **Conditions**: A large placement grid lines parts up in rows and columns, which opens channels for many signals. Spacing rules do not center a trace between pins or vias. A grid does, and spare room becomes extra spacing.
- **Exceptions / Trade-offs**:
  - Some designers route without a grid (wiring use: SET-19). Then center fast nets between pads by hand.
  - A grid rounds the trace pitch up. With 6 mil traces, 6 mil spacing gives a pitch of 15 mil instead of 12 on a 5 mil grid, and 10 mil spacing 20 mil instead of 16.
  - On a metric board use a metric grid (SET-05). For BGAs see SET-14.
- **How to Check**: Report of off-grid parts and vias: each has a reason. In channels between pins or vias, traces are centered.

<!-- rule: SET-14 -->
### Grids for BGA Placement and Routing
- **Action**: Place a BGA on a grid of half its ball pitch. Route its signals on half of that again.
- **Limit / Target** (rule of thumb): Example: 0.8 mm (31 mil) pitch, 0.4 mm (16 mil) placement grid, 0.2 mm (8 mil) routing grid.
- **Conditions**: Each fanout via then sits at the same distance from all neighboring pads and vias, and traces run evenly between them.
- **Exceptions / Trade-offs**: The routing grid comes from the one example, so check trace width and spacing against your pitch. A fitting grid does not prove the escape: [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md).
- **How to Check**: Read the placement grid of the BGA. Measure one fanout via to the pads around it: the distances are equal.

<!-- rule: SET-15 -->
### Ground Plane Drawn as a Positive Layer
- **Action**: In the CAD tool, define the ground plane as a positive layer (CAD type “signal”, electrical role ground) and add a copper polygon assigned to the ground net. Repour it after routing changes on that layer.
- **Conditions**: Every ground plane, inner or on the bottom. Cover the layer except at isolation barriers (SET-08) and antenna keepouts. Retain planes required by the antenna (PLC-13 in [placement-and-floorplanning.md](./placement-and-floorplanning.md)). The "plane" layer type of most tools is negative: it shows only the openings, so gaps are easy to miss.
- **Exceptions / Trade-offs**: One source warns of unspecified fab problems with positive planes. Another cites easier reading. Draw positive and confirm output polarity with the fab.
- **How to Check**: Repour and inspect the layer alone in CAD and output. Confirm every gap is intended, see [grounding-and-return-paths.md](./grounding-and-return-paths.md).

<!-- rule: SET-16 -->
### Density Metrics of a Design
- **Action**: Calculate the figures below from the parts list and board area before choosing layer count, via type and trace pitch. Look first at the IC terminals, which dictate the density: peripheral leads or grid array, and pitch.
- **Limit / Target** (rule of thumb): Parts per square inch range from 1 to over 100.
- **Conditions**: The metrics are linked. Count connections on both sides of the board, edge contacts included. IPC-SM-782 is named as a catalog of package footprints; confirm the current standard.
- **Exceptions / Trade-offs**: Surface-mount boards usually need fewer wiring layers than through-hole boards. BGAs are the exception, often needing more than fine-pitch leaded parts.
- **How to Check**: Calculation. State the divisor with every EIC figure: 14, 16 and 20 are in use, and only equal divisors can be compared.

| Metric | Formula |
| :--- | :--- |
| Average leads per part | All connections / number of parts |
| Assembly density, leads/in² | Average leads per part × parts per in² |
| Wiring density, in/in² | Total trace length on all signal layers / board area. 1 in/in² = 0.394 cm/cm² |
| EIC density (equivalent ICs), EIC/in² | Total leads / 16 / top surface area |

Ranking of packaging types, read from an older chart:

| Packaging | Silicon area / board area | Line width |
| :--- | :--- | :--- |
| DIP | 2 to 10% | 145 to 300 µm (5.7 to 12 mil) |
| SMT | 8 to 25% | 120 to 275 µm (4.7 to 11 mil) |
| Bare chip on a board | 20 to 35% | 55 to 175 µm (2.2 to 7 mil) |

<!-- rule: SET-17 -->
### Early Fit and Routability Test
- **Action**: As soon as outline and parts list exist, move the functional groups onto the outline in the CAD tool. Check that they fit, then whether connections between groups can run on the outer layers or need more.
- **Conditions**: Parts must fit and still meet manufacturing, assembly and test rules. Fan out the densest part early: few channels leave a BGA on each layer, so it helps to decide the layer count.
- **Exceptions / Trade-offs**:
  - If groups do not fit, rotate or stretch them or nudge parts before using the second side.
  - Do not let one dense part push the whole board to a higher complexity unless absolutely necessary.
  - Move parts until the rat's nest is evenly spread: [placement-and-floorplanning.md](./placement-and-floorplanning.md).
- **How to Check**: A trial fanout of the densest part completes on the planned layers. For each major footprint: Do the two parts of a bus match in lead pitch and row length? Is pin numbering clear for test, the part easy to place? Can programmable pins be changed for the routing?

<!-- rule: SET-18 -->
### Wiring Capacity of a Stackup
- **Action**: Calculate the greatest wiring length per area that design rules and signal layers offer, and compare constructions by it.
- **Limit / Target** (physical limit): W_c = T × L / G. W_c is the wiring capacity (in/in² or cm/cm²), T the number of traces per channel, L the number of signal layers, G the channel width in inches (cm), from via pad center to via pad center.
- **Conditions**: T follows from the via pitch. Pitch needed for n traces between two via pads: P = D + n × W + (n + 1) × S, with pad diameter D, trace width W and spacing S (trace to trace and trace to pad), all in one unit.
- **Exceptions / Trade-offs**: This is a theoretical maximum (SET-19). If layers have different rules, calculate each with L = 1 and add them. The mix of via types (through, blind, buried, stacked) also changes the capacity.
- **How to Check**: Calculation. Two traces per 0.1 in (2.54 mm) channel on two signal layers give 2 × 2 / 0.1 = 40 in/in² (15.7 cm/cm²). With 25 mil pads and 6 mil traces and spaces, the pitch must be 43, 55 and 67 mil (1.09, 1.40 and 1.70 mm) for 1, 2 and 3 traces.

<!-- rule: SET-19 -->
### Share of Wiring Capacity a Layout Can Use
- **Action**: Reduce the theoretical capacity of SET-18 by a layout efficiency from the table before you compare constructions. Do not assume 50 percent.
- **Limit / Target** (typical values from analyzed designs): Usable wiring = efficiency × W_c. The efficiency is the wiring density in the finished CAD design divided by W_c.
- **Exceptions / Trade-offs**: The source calls 50 percent the usual assumption, yet its own table ends at 35 percent. Do not combine these figures with the demand of SET-20 to get a layer count (SET-22).
- **How to Check**: For two or three of your finished boards, divide total trace length by board area and by W_c. Use your own figure where it differs.

| Board | Conditions | Efficiency |
| :--- | :--- | :--- |
| Through-hole, rigid | Gridded CAD | 6 to 12% |
| Surface mount or mixed | Active parts on the back, gridded CAD | 8 to 14% |
| Surface mount or mixed | With or without passives on the back, gridless CAD | 9 to 16% |
| Surface mount only | With or without passives on the back, gridless CAD | up to 18% |
| Surface mount or mixed | Blind vias from one side, gridless CAD | up to 20% |
| Surface mount or mixed | Blind vias from two sides, gridless CAD | up to 28% |
| Built-up (HDI) | Microvias from two sides, gridless CAD | up to 35% |

<!-- rule: SET-20 -->
### Wiring Demand of the Parts
- **Action**: Estimate the wiring the parts need for three cases and design to the largest: escape from the densest part, two or more tightly linked parts (such as processor and cache), and all parts together.
- **Limit / Target** (rule of thumb): W_D = β × √N × l. W_D is the wiring demand (in/in² or cm/cm²), N the parts per in² (per cm²), l the average leads per part, β a wiring coefficient: typically 3.5, from 2.5 to 4.0.
- **Conditions**: A quick estimate for boards, chip-on-board and laminate modules. β is roughly the number of nodes per net.
- **Exceptions / Trade-offs**: For surface-mount boards the statistical model below is more careful. Both rank designs but give no layer count (SET-22).
- **How to Check**: Calculation. 5 parts/in² with 10 leads each: 3.5 × √5 × 10 = 78 in/in² (31 cm/cm²). With β from 2.5 to 4.0 the range is 56 to 89 in/in².

Statistical model:
- d = D × N_i / A, with d the wiring demand (in/in²), D the average connection length (inches), N_i the number of connections, A the routing area (in²).
- N_i = 2 × N_t / 3, with N_t read as the total number of terminals (not defined in the source).
- D = E × G, with G the pad placement grid (inches).
- E = (1/a) × [(S − T)(S × a − 2) × e^(aS) + S × (2 − (S − T) × a) × e^(a(S − T)) − 2T] / [(S − T) × e^(aS) − S × e^(a(S − T)) + T]
- S = M + K and T = √(M² + K²), with M = board width / G + 1 and K = board length / G + 1.
- a = ln 0.94, an empirical constant.
- Test value: an 8 × 6 in board on a 0.1 in grid gives E = 27.1 and D = 2.7 in (69 mm).

<!-- rule: SET-21 -->
### Layer and Track Choice From the Design Density Index
- **Action**: Estimate signal layers and traces per channel from the design density index (DDI). Recalibrate the table against finished boards.
- **Limit / Target** (rule of thumb, read from a typical calibration chart): DDI = 13.6 × (EIC per in²)^1.53, with EIC density from SET-16. This table assumes 16 leads per EIC.
- **Conditions**: The chart shows past boards, without board type or via size. The source's example is a through-hole board.
- **Exceptions / Trade-offs**: At fixed lead density, the source example’s divisor 14 gives about 23% higher DDI than 16. Near boundaries or overlaps, choose the denser row. Ignore the only bar above DDI 110 (100 to 130), whose label is doubtful.
- **How to Check**: Calculate, then try fanout and routing in the densest area. At 50 leads/in² (3.1 EIC/in², DDI 78), plan 2 traces on 6 layers. Three traces on 2 layers leave less margin.

| Traces per channel | Signal layers | DDI | Leads per in² (per cm²) |
| :--- | :--- | :--- | :--- |
| 1 | 2 | 10 to 25 | 13 to 24 (2.0 to 3.7) |
| 1 | 4 | 20 to 35 | 21 to 30 (3.2 to 4.6) |
| 2 | 2 | 25 to 40 | 24 to 32 (3.7 to 5.0) |
| 1 | 6 | 35 to 55 | 30 to 40 (4.6 to 6.2) |
| 2 | 4 | 40 to 75 | 32 to 49 (5.0 to 7.6) |
| 3 | 2 | 60 to 85 | 42 to 53 (6.5 to 8.2) |
| 2 | 6 | 75 to 100 | 49 to 59 (7.6 to 9.1) |
| 3 | 4 | 85 to 110 | 53 to 63 (8.2 to 9.7) |

<!-- rule: SET-22 -->
### Balance of Wiring Demand and Capability
- **Action**: Choose rules and layers so that the board can carry somewhat more wiring than the parts need. If it can carry far more, use wider traces and spaces, fewer traces per channel or fewer signal layers.
- **Limit / Target** (rule of thumb): Too much capability raises manufacturing cost 15 to 50 percent above what is necessary.
- **Conditions**: Electrical and thermal needs come first and limit the choice.
- **Exceptions / Trade-offs**:
  - Do not mix the estimates. Demand from SET-20 against capacity reduced by SET-19 asks for several times more layers than SET-21 shows for real boards. Default: first layer count from SET-21, confirmed by trial routing. Use SET-18 to SET-20 only to rank alternatives calculated the same way.
  - Wider traces save money only up to the fab's no-cost class. From that width on (SET-07), use spare room for spacing first.
- **How to Check**: Name the case in the table. For "far above", try one signal layer pair less or the next coarser rule set in SET-21. If that row covers the DDI without lying at its upper edge, and electrical and thermal needs allow it, the board is over-specified.

| Demand against capability | Result |
| :--- | :--- |
| Demand higher | Cannot be finished. Enlarge the board or remove parts |
| Equal | Best in theory, but takes far too long to complete |
| Capability somewhat higher | The goal |
| Capability far above | Usual when layers or finer traces are added to save layout time. Costs more |

<!-- rule: SET-23 -->
### Wiring Density per Signal Layer
- **Action**: Raise wiring density per layer using smaller via pads, tighter trace pitch, and where justified a more stable laminate. First shrink oversized pads to the fab's no-extra-cost pad and annular ring; beyond that, weigh finer trace pitch, sub-baseline rings, stable laminates, a larger board, or extra layers by cost: [fabrication-cost-and-yield.md](./fabrication-cost-and-yield.md).
- **Limit / Target** (fab capability, older source; confirm with fab): 40–60 in/in² (16–24 cm/cm²) per layer with 4–5 mil (0.10–0.13 mm) traces and breakout-safe pads; padless vias within trace width: 100–140 in/in² (39–55 cm/cm²); 2 mil (0.05 mm) traces: 200–250 in/in² (79–98 cm/cm²).
- **Conditions**: Table: pads on 0.1 in (2.54 mm) centers; 500 and 200 ppm are process laminate movement. Listed pads are for 500 ppm; 200 ppm uses smaller unlisted pads (annular ring 10 to 4 mil; 0.25 to 0.10 mm). Layers = total wiring length / (board area × layer density), rounded up (example: 10,000 in on 50 in²).
- **Exceptions / Trade-offs**: Shrinking rings below the no-cost tier or switching from FR-4 to a more stable laminate adds major cost/yield penalties; quote against finer pitch, larger board, or extra layers ([fabrication-cost-and-yield.md](./fabrication-cost-and-yield.md)). Padless vias require sequential processing. Layout efficiency is omitted, so compare options rather than fixing layer count. Pad sizes: [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).
- **How to Check**: Get the fab's smallest no-cost pad/ring for your drill and compare layer counts; quote any sub-baseline ring or special laminate against finer pitch, larger board, or extra layers.

| Pad dia (500 ppm) / pitch | 500 ppm, in/in² | 200 ppm, smaller pads, in/in² | Padless, in/in² | Example layers |
| :--- | :--- | :--- | :--- | :--- |
| 55 mil / unreliable in source | 20 | 37 | 55 | 10 / 6 / 4 |
| 36 mil / 18 mil | 30 | 48 | 55 | 7 / 5 / 4 |
| 25 mil / 9 mil | 40 | 96 | 100 | 5 / 3 / 2 |
| 25 mil / 7 mil | 60 | 130 | 143 | 4 / 2 / 2 |

<!-- rule: SET-24 -->
### Routing Map and Signal Flow
- **Action**: Plan the routing while placing. Draw a map: the placed board with the intended routes, one color per layer; one line may stand for a bus. Then route to the map.
- **Conditions**: Leave room for vias, turns and changes of direction. Where many signals pass between two parts, draw placeholder traces at the right spacing before fixing the placement.
- **Exceptions / Trade-offs**:
  - Keep signals out of areas they have nothing to do with, above all a BGA or the area under a switching supply (exception for a full ground plane between: [power-integrity-and-pdn.md](./power-integrity-and-pdn.md)). They may cause or pick up interference.
  - Copy repeated circuits with their routing where possible.
- **How to Check**: Compare the finished layout with the map. Highlight all nets that enter a BGA or supply area without a pin there: none, or each has a reason.

<!-- rule: SET-25 -->
### Via Fanout Before Routing
- **Action**: On multilayer boards, give each connected surface-mount pad its fanout via before general routing. Fan out power and ground pins first and lock them, then BGAs and other complex parts, then critical signals, then the rest.
- **Conditions**: Early vias secure their place before routing fills the area. Removing unused ones later is easier than adding some.
- **Exceptions / Trade-offs**:
  - Vias can also be placed while routing. On a fairly dense board, rows and columns are probably best: routing and return current can pass between them.
  - Shape the via grid so that channels stay open, in both directions or in one main direction. At leaded ICs, alternate the vias between both sides of the pad row. At four-sided parts, put double rows inside and outside the pad row.
  - If automatic fanout blocks routing, change its settings and repeat. Remove vias of signals that stay on their layer (SET-28).
- **How to Check**: Audit before routing: via size, position, possible test point, power and ground vias locked. View one layer alone: straight open channels remain between via rows.

<!-- rule: SET-26 -->
### Routing Order
- **Action**: Route in the order below. Lock critical nets as soon as they are right, against push-and-shove.
- **Limit / Target** (rule of thumb): The last 10 percent of routing takes 90 percent of the time.
- **Conditions**: If easy nets use up the space, critical nets left over force a complete restart. Adapt the order to the board and write it down.
- **Exceptions / Trade-offs**:
  - Most sources route power first, one after the signals. Default: planes, decoupling capacitors, power and ground vias first. Traces that only feed those capacitors from the regulator may follow the signals, if a capacitor sits near each IC power pad.
  - Two sources begin with the densest area. Where critical nets leave it, treat steps 4 and 5 as one.
  - One source gives the straight connections of step 7 first priority overall. Default: route them first within each class or group of steps 3 to 6, the rest in step 7.
  - On a board without planes, finish by joining the ground traces into a grid, never across an isolation barrier (SET-08): [grounding-and-return-paths.md](./grounding-and-return-paths.md).
- **How to Check**: Before steps 7 and 8, steps 1 to 6 are complete, or the written order gives the reason; critical nets are checked against their class and locked.

1. Define planes and the ground polygon.
2. Connect decoupling capacitors to the IC pins, place ground vias, fan out power and ground (SET-25).
3. Route I/O connections.
4. Route critical net classes, hardest constraints first.
5. Escape and route the densest area, such as a BGA. If it fails, change the placement now.
6. Route analog signals, kept apart from digital, and other nets tied to a location.
7. Route the remaining straight connections (purely or nearly horizontal or vertical). They have the fewest solutions: a purely straight one has none with one or two vias within the Manhattan length (SET-11).
8. Route the rest.

<!-- rule: SET-27 -->
### Routing of Critical Nets
- **Action**: Route critical signals on the shortest path with the fewest vias, next to a solid return plane.
- **Conditions**: Take the parameters from the component data sheet before placement: matched lengths and routing order, hub routing with branches of matched length (a star: allowed only under the conditions in [transmission-lines-and-terminations.md](./transmission-lines-and-terminations.md)), distance to other signals, single-ended or differential impedance, unbroken reference plane.
- **Exceptions / Trade-offs**: Short path with a via or longer one on one layer: SET-28. Length added for matching is no detour.
- **How to Check**: Net length report: compare the routed length of each critical net with its Manhattan length and the detour limit of its class (SET-11). Look at nets that double back or run over a plane gap.

<!-- rule: SET-28 -->
### Layer Choice and Layer Changes
- **Action**: On boards with inner signal layers, route important signals there, next to a plane, and slower ones on the outer layers. Change layers only when necessary, but then do it.
- **Conditions**: Fewer vias keep the other layers clear for routing.
- **Exceptions / Trade-offs**:
  - Without inner signal layers, use outer layers over a solid plane. One source notes that inner traces radiate less, another that EMC tests can be passed without them over a continuous return path. Do not add layers only to bury signals. Surface RF traces are easier to probe and adjust.
  - The sources disagree on whether fast nets may use vias. [impedance-control.md](./impedance-control.md) settles it. The advice here is about routing room.
  - The return current needs a path at each layer change: [grounding-and-return-paths.md](./grounding-and-return-paths.md).
- **How to Check**: List critical nets with their layers and vias. Each via is needed for a crossing, an escape or a pin on another layer.

<!-- rule: SET-29 -->
### Maze Routing or X-Y Routing
- **Action**: With two routing layers use maze routing, where traces may run in any direction. With more than two routing layers and many high-pin-count parts or constrained nets use X-Y routing: one direction per layer, neighboring signal layers at right angles.
- **Conditions**: Maze routing suits outer layers broken up by pads, and buses whose pins line up. It works badly for a bus that must be reversed or that connects to more than one IC, and with high-pin-count BGAs and PGAs. X-Y routing suits autorouters, length matching and control of coupling between layers.
- **Exceptions / Trade-offs**:
  - On only two layers X-Y routing finds too few solutions, because pads interrupt the surface. Still keep traces on one layer roughly parallel where you can.
  - In maze routing, a "wrong way" trace blocks later ones and forces long detours. Most autorouters now and then break a set direction rule.
  - Choose the direction from the rat's nest in the dense area, or else from the board shape.
  - If no plane lies between two routing layers, no trace may run along above another one, also in maze routing: [crosstalk-differential-and-routing.md](./crosstalk-differential-and-routing.md).
- **How to Check**: On X-Y boards run a check for segments against the layer direction. Each one is short or needed for an escape. On any board without a plane between two routing layers, overlay both: traces only cross.

<!-- rule: SET-30 -->
### Free Via Sites for X-Y Routing
- **Action**: Before X-Y routing, make sure of enough free via sites where wires will turn or change layers.
- **Limit / Target** (rule of thumb): At least one free routing via site per component pin, spread over those areas.
- **Conditions**: Boards with high-pin-count ICs. A diagonal connection has two solutions with one via on two routing layers and eight on four, plus many with two vias. A route with more than three segments is uncommon.
- **Exceptions / Trade-offs**: Surface-mount parts, above all on both sides, remove via sites. If sites run short and the outline is free, price a larger board first: it is usually cheaper than blind or buried vias, which add process steps or sequential lamination. With a fixed outline or many layers, get an HDI quote too: [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md). Via types: [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).
- **How to Check**: Overlay all layers and count the via grid positions free of pads, traces and keepouts. Compare with the number of component pins, area by area.

<!-- rule: SET-31 -->
### Dense Routing on Two-Layer Boards
- **Action**: Keep traces on the top layer and the bottom layer as ground plane. Route the most crowded areas right after ground and decoupling. Lead traces around parts, so that they stay visible.
- **Conditions**: Two-layer boards from low-cost fabs. Design for high density (SET-07 values), even with room to spare.
- **Exceptions / Trade-offs**:
  - If a trace cannot go around, running it under a surface-mount part is better than a cross-under, though harder to debug. Never do this under a part that bridges an isolation barrier (optoisolator, transformer, isolation IC; SET-08), nor under a sensitive circuit. Under a switching supply run only that supply's own traces.
  - A 0 Ω resistor or a surface-mount jumper takes a trace over others on the top layer, almost a free extra layer. For RF use one made for RF. On a net with a rise time of about 1 ns or less, check first whether the part still acts as a short; a small package is better. Do not use an ordinary 0 Ω resistor in a high-current rail, because its real resistance counts: [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md).
- **How to Check**: View the bottom layer alone: few and short cuts, within the limits of [grounding-and-return-paths.md](./grounding-and-return-paths.md), and none that the top layer could have avoided.

<!-- rule: SET-32 -->
### Pin and Gate Swaps
- **Action**: Look for pin and gate swaps before routing, to remove crossings.
- **Conditions**: Swap only pins within a gate, or gates within a device, that have the same function. In a 74LS00, exchange the two inputs of a gate, or one whole gate with another.
- **Exceptions / Trade-offs**: Programmable pins can be moved too, if the part is programmed with the new pin order. Agree this with the programmer.
- **How to Check**: Every swap appears in the schematic and in the code of the programmable part. A netlist comparison of schematic and layout shows no difference.

<!-- rule: SET-33 -->
### Autorouter With Rules and a Strategy
- **Action**: Use an autorouter only after design rules, planes, fanout and net classes are set and critical nets are routed by hand and locked. Noise-sensitive nets count as critical, even slow ones: oscillator, reset, interrupt and program-branching inputs. Give it the net order and layer directions. Never start it with default settings.
- **Limit / Target** (rule of thumb): Without net class rules in the router, leave only signals with switching rates below 50 kHz to it, never power or ground. This older limit assumes a router that ignores noise.
- **Conditions**: Strong at fanout, fast connection, and showing how many layers are needed or whether a placement works. Weak on dense boards with few layers, because it changes layers when blocked. Rule setup and cleanup take considerable time.
- **Exceptions / Trade-offs**:
  - One source rejects autorouters for not knowing the designer's requirements. Others report accurate results, faster than by hand, if the router type fits the problem (SET-29) and has a strategy. A good designer often gets shorter traces, fewer vias and layers. Default: critical nets by hand, the rest by router under rules.
  - Failure example: a router joined 256 ground pins with 3 mil (0.076 mm) traces on a board that needed solid planes.
- **How to Check**: Before starting, critical nets are locked, and power and ground go to planes or by hand. Afterwards run DRC, check layer direction, length and via count per class, EMI of every signal, and the crystal, its capacitors and nearby routing.

<!-- rule: SET-34 -->
### CAD Tool Setup for HDI
- **Action**: Settle the build-up method with the fab before fixing design rules. Then check that the CAD tool supports the listed functions.
- **Limit / Target** (rule of thumb): If the process forms all microvias at once, set the autorouter's via cost close to zero, so that it uses microvias freely.
- **Exceptions / Trade-offs**: Do not use the near-zero cost for through vias or vias made one by one. There, fewer vias keep the other layers clear (SET-28). Via processes: [hdi-build-up-materials-and-via-formation.md](./hdi-build-up-materials-and-via-formation.md).
- **How to Check**: Ask the fab how the microvias are formed. Try each function on a small test board file.

Functions to look for (a partial list): mixed via types in the router, via cost settings, blind and buried vias by layer, padstack control including landless vias, staggered vias, pad within pad, push and shove for blind vias, any-angle routing, manufacturing rules at all design phases, buried components.

<!-- rule: SET-35 -->
### Completion Check After Routing
- **Action**: Check that every connection is routed and every class rule is met. Only then tidy the appearance, and check again.
- **Conditions**: The rat's nest shows open connections, but only those the schematic contains.
- **Exceptions / Trade-offs**: If an expected line is missing, correct the schematic, not the layout. Never trade performance for neatness. DRC runs and reviews: [design-reviews-and-checklists.md](./design-reviews-and-checklists.md).
- **How to Check**: The report of unrouted connections shows zero. The DRC runs clean after the last cosmetic change.

## Common Pitfalls, Myths & Trade-offs

<!-- rule: SET-36 -->
### Myth: 90-Degree Trace Corners Must Be Avoided
- **Action**: Do not forbid 90-degree corners. Use 45 degrees where there is room, for looks or easier routing. Where space is short, use 90 degrees on ordinary signal traces.
- **Limit / Target** (rule of thumb): Usually negligible above about 50 ps, subject to SET-37. Avoid 90-degree corners when the width of the 50 Ω line in mil is greater than 5 × the rise time in ps: for a 6 mil line faster than about 1.2 ps, for 20 mil 4 ps, for 120 mil (3 mm) 24 ps.
- **Conditions**: Three test traces with a few right-angle corners each showed no detectable impedance change with a 125 ps edge, nor did a corner in another test with 18 ps. Corners were no source of EMI, acute angles included. One source sees no problem up to 28 Gbps. Extra resistance at the corner is tiny.
- **Exceptions / Trade-offs**:
  - Wide RF lines: judge by frequency (SET-37). In a meandered line the corner capacitances add up.
  - Flex circuits: use rounded bends, see [flex-and-rigid-flex.md](./flex-and-rigid-flex.md).
  - High voltage: a sharp corner raises the electric field. One source dismisses this for copper traces, but names no voltage. On high-voltage nets follow the standards in [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
  - Etching: two sources reject acid traps as a reason. The inside of a corner etches slower; no size is given. See [dfm-and-fabrication.md](./dfm-and-fabrication.md).
- **How to Check**: Apply the width test only to 50 Ω lines. Resolve exceptions and check return loss under SET-37 for wide RF lines or very fast edges, even at one corner, before closing.

<!-- rule: SET-37 -->
### Capacitance of a 90-Degree Corner on Wide or Very Fast Lines
- **Action**: On wide RF lines and very fast edges, estimate corner capacitance and check the return loss budget. If reflections exceed budget, use mitered or 45-degree corners.
- **Limit / Target** (rule of thumb): C ≈ 1.7 × W, with C in fF for one corner and W the width of the 50 Ω line in mil (C ≈ 67 × W with W in mm). Table from single-corner simulation.
- **Conditions**: Dielectric constant of about 3.5 to 4 (FR-4, RO4350B). A lower constant gives less capacitance, a higher one more.
- **Exceptions / Trade-offs**: Another source quotes about 50 fF per corner, depending on width. By the formula that fits a line of about 30 mil (0.75 mm); a 6 mil line has about 10 fF. Use the formula.
- **How to Check**: Sum the corner capacitances in fF. Never add S11 values in dB. Check through the highest relevant signal frequency. Use the table only for one matching corner at a listed frequency. Otherwise request simulated or measured S11 for the full route across the signal band, including fast edges. Without it, leave return loss unverified.

| 50 Ω line width | Capacitance | S11 at 10 GHz | 20 GHz | 40 GHz | 70 GHz |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 5 mil (0.13 mm) | 8.5 fF | −37 dB | −31 dB | −25 dB | −21 dB |
| 20 mil (0.51 mm) | 34 fF | −25 dB | −19 dB | −13 dB | −9 dB |
| 120 mil (3.0 mm) | 200 fF | −10 dB | −5 dB | −2 dB | −1 dB |

## Related Topics

- [placement-and-floorplanning.md](./placement-and-floorplanning.md): placement order and zones.
- [stackup-and-materials.md](./stackup-and-materials.md): layer count and order.
- [fabrication-cost-and-yield.md](./fabrication-cost-and-yield.md): cost of finer rules and layers.
- [design-reviews-and-checklists.md](./design-reviews-and-checklists.md): DRC runs, judging layout advice.

## Not Covered Here

- BGA fanout: method and room between balls by pitch are in [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md), via pads and plane webs for 1.27 and 1 mm pitch in [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md). Not given: tested pad, via and trace sets below 1 mm, and at any pitch dog-bone trace sizes or layers by pin count. Use the fab's design rules and the BGA vendor's PCB design guide.
- General placement grid size, and a figure for spare wiring capability (SET-13, SET-22).

## Quick Review Checklist

- [ ] Outline, keepouts, design rules and stackup preceded placement (SET-01)
- [ ] All inputs were checked before import and placement, including layout needs in major parts’ data sheets (SET-02)
- [ ] Current, impedance and placement needs are visible in the schematic (SET-03)
- [ ] Critical and probed nets are named; no rail has two spellings (SET-04)
- [ ] Design rules were compared with the fab's current list (SET-06)
- [ ] Start at 6 mil signal, 20 mil power and 13 mil drill. Justify smaller classes. Check stricter panel-plated or heavy-foil minima (DFM-03) and VIA-18 above 78 mil (1.9812 mm) for 13 mil drills (SET-07)
- [ ] No default net carries more DC than its width allows on its layer and copper weight, and the default spacing serves as neither voltage nor crosstalk limit (SET-07)
- [ ] Each IC has a close decoupling capacitor, and any fill on a signal routing layer meets the exceptions above. Exclude the ground plane of SET-15 from this fill check (SET-08)
- [ ] No trace, strap, pour or ground grid crosses an isolation barrier on any layer, not even under the isolating part (SET-08, SET-31)
- [ ] Geometric rules for constrained nets preceded routing, and the result was compared with them (SET-09)
- [ ] Classify every net, including dedicated high-voltage, mains and isolated classes. CAD matches the table. For 48 V, mains, chassis ground, isolated circuits and other safety/arcing pairs, check air clearance and surface creepage separately against standards, including within classes (SET-10, SET-11)
- [ ] Ground planes were repoured after the last change; every gap is intended (SET-15)
- [ ] A trial fanout of the densest part preceded the final layer count (SET-17, SET-21)
- [ ] The layer count does not mix demand and layout efficiency figures from different models (SET-22)
- [ ] No net crosses a BGA or switching supply area without a pin there or a stated reason (SET-24)
- [ ] Power and ground vias, then critical nets, were placed, checked and locked before general routing (SET-25, SET-26)
- [ ] No critical net exceeds its detour limit, apart from length added for matching (SET-27)
- [ ] On X-Y boards each segment against the layer direction is short or needed for an escape; traces on routing layers without a plane between them only cross (SET-29)
- [ ] On two-layer boards, cross-unders are few, within the limits of the grounding file, and none could have run on the top layer (SET-31)
- [ ] Swaps are in the schematic and the code of programmable parts (SET-32)
- [ ] Before autorouting, critical nets, including noise-sensitive ones such as reset, were locked, and power and ground went to planes or were routed by hand. Without class rules the router got only signals switching below 50 kHz (SET-33)
- [ ] No connection is open; DRC is clean after the last change (SET-35)
- [ ] Avoid right angles if width (mil) > 5 × rise time (ps) on 50 Ω lines. Verify return loss for wide RF lines or very fast edges, using full-route data outside the single-corner table. Check flex and high voltage (SET-36, SET-37)
