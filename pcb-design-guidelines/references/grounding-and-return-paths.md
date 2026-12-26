# Grounding and Return Paths

## When to Read This

- Laying out ground, with or without a full plane.
- Splitting a plane, or running a trace across a gap in one.
- Changing layers with fast nets.
- Deciding on copper pours on signal layers.
- Connecting board ground to a chassis or to safety earth.

**A mains or safety isolation barrier overrides every rule in this file.** No plane, pour, via, strap, resistor, capacitor or screw recommended here may connect the two sides of a barrier. Read GND-09 and [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md) first if any part of the product is isolated.

Where to start:
- Board with ground planes: GND-02 to GND-07, then GND-13 to GND-17.
- Two-layer board: GND-18 to GND-24, GND-33.
- Board without a full ground plane: GND-10, GND-11, GND-21 (two layers), GND-22.
- Mixed analog and digital: GND-07, GND-08, GND-12.
- Metal enclosure: GND-09, GND-26, GND-29 to GND-32.

Terms: **return path** = the copper that carries a signal's current back to its source. **Cross-under** = a short ground-layer trace that passes below other traces. **Gap length** = the length of the plane opening along the cross-under or slot. **Return strap** = a short top-layer ground trace over a gap, with a via at each end.

## Core Rules & Quantitative Guidelines

<!-- rule: GND-01 -->
### Where Return Current Flows
- **Action**: Assume that the return current of a signal flows in the adjacent plane directly under its trace and follows every turn. Only for DC and low-frequency currents, plan for a return that spreads out and takes the most direct, lowest-resistance route.
- **Limit / Target** (physical limit): Current takes the lowest impedance, Z = R + j2πfL, where R is the resistance and L the inductance of the signal-return loop and f the frequency. Two sources put the change at about 100 kHz, one at about 1 MHz. The change is gradual, see the table. Default: treat everything above 100 kHz as following the trace.
- **Conditions**: Solid plane next to the trace. A digital signal has both parts at once: its edges are AC, its steady levels are DC. With both a power and a ground plane, the DC part returns in the power plane for a transition to logic high and in the ground plane for one to logic low.
- **Exceptions / Trade-offs**: "Current takes the path of least resistance" is true only at DC and very low frequency. Ground is not a sink where current ends.
- **How to Check**: Sort the nets by frequency content, counting edges and not only the clock rate. Above 100 kHz, inspect the plane directly under the trace. Below it, draw a straight line between the ground points of load and source, and check what lies on it (GND-12).

| Frequency | Return path in simulations of a bent trace over a solid plane |
| :--- | :--- |
| 1 kHz | Straight line between the trace ends |
| 50 kHz | Most of it under the trace |
| 1 MHz and 100 MHz | All of it under the trace |

<!-- rule: GND-02 -->
### Plan the Return Path of Every Signal
- **Action**: Plan the return path together with the signal. Give each trace a plane, or on a board without one a ground conductor, directly beside or below it along its whole length, and keep the two as close as the stackup allows.
- **Conditions**: Traces, cables and power and ground plane pairs alike. The schematic shows only ground symbols, so the layout decides where the return runs. Unless you know better, take the nearest ground under the trace as its return path.
- **Exceptions / Trade-offs**: When you group parts, short signal and power connections matter more than short distances between ground pins, provided every ground pin reaches a robust ground, ideally a plane. Whether a power plane may be the return is in GND-17.
- **How to Check**: As a last layout step, show one signal layer with only its reference plane and follow each trace from source to load. Mark every gap, slot and change of reference plane. Remove each mark, or show that GND-06, GND-14, GND-15, GND-19 or GND-20 covers it.

<!-- rule: GND-03 -->
### Continuous Ground Plane Under All Signals
- **Action**: Give every signal an adjacent, continuous solid ground plane as the first routing priority. A fast signal may instead reference a power plane meeting GND-17.
- **Limit / Target** (measured example): One schematic in two layouts: noise on a quiet line was below 20 mV over a continuous plane and 600 mV with only a trace as the return, a factor of 30.
- **Conditions**: Every board. Two-layer boards: GND-18. Which layers become planes is in [stackup-and-materials.md](./stackup-and-materials.md).
- **Exceptions / Trade-offs**:
  - Slow or simple designs can work without a plane, but keep ground under critical ICs and nets.
  - Openings are right at an isolation barrier (GND-09) and under antennas that need them, see [placement-and-floorplanning.md](./placement-and-floorplanning.md).
  - Do not remove planes under traces to pass a hipot test, see [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
  - Do not cross-hatch planes on rigid boards. A flex circuit that must bend may need a mesh, see [flex-and-rigid-flex.md](./flex-and-rigid-flex.md).
- **How to Check**: Overlay signals on their reference layers. Check ground for solid, continuous copper except holes, the exceptions above and GND-04, GND-08 and GND-19. Check fast signals referencing power against all five GND-17 conditions. Allow crossings only under GND-06.

<!-- rule: GND-04 -->
### No Traces on Plane Layers
- **Action**: On boards with inner planes, route no trace on a ground plane layer or on a power plane layer. A trace there is a slot that return currents must go around.
- **Limit / Target** (rule of thumb): If there is no other way, choose in this order: a power plane that no signal uses as its reference, then the perimeter of the ground plane. Along the perimeter run only slow, quiet nets: [emc-emi-and-esd.md](./emc-emi-and-esd.md). Never cut across the middle of a ground plane.
- **Exceptions / Trade-offs**: The sources disagree. Two advise against traces in ground planes, one of them in power planes too. A third allows the order above. Default: none, and the order above only as a recorded exception. On a two-layer board short cross-unders are allowed (GND-19).
- **How to Check**: List all traces on plane layers. Each has a recorded reason, and lies in a power plane that no signal uses as reference or is a slow, quiet net along the edge of the ground plane.

<!-- rule: GND-05 -->
### Rows of Holes Must Not Merge Into a Slot
- **Action**: Where a row of pins or vias passes through a plane, keep plane copper between every pair of holes. Stagger tight via rows so that the plane can fill between them.
- **Conditions**: Connector and DIP rows at 100 mil (2.54 mm) pitch, and rows of signal or power vias. A single antipad does no harm. A long slot makes return currents detour and acts as a slot antenna that feeds noise into the connector.
- **Exceptions / Trade-offs**: Do not cut slots through the board itself either. Slots that lengthen creepage at an isolation barrier are the exception, see [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md). Antipad size, and how wide the copper between holes must be under a trace, are in [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md). The narrowest copper the fab can make is in [dfm-and-fabrication.md](./dfm-and-fabrication.md).
- **How to Check**: Display each plane with its real antipads and inspect every row. Copper is visible between all neighboring holes, and no two antipads of signal vias overlap in a ground plane.

<!-- rule: GND-06 -->
### No Trace Across a Gap in Its Reference Plane
- **Action**: Do not route a signal, or a power trace with its return, across a gap, slot or split in the adjacent plane. Work through the list below.
- **Conditions**: Microstrip and stripline alike. Avoid the layers directly above and below a divided plane for routing in general.
- **Exceptions / Trade-offs**:
  - One trace alone over a short gap may do no harm: only its loop inductance rises. Several traces over the same gap couple strongly, because their detoured return currents overlap. Default: accept a crossing only at the cross-unders of a two-layer board.
  - A circuit that works does not prove the crossing harmless. The larger loop still causes emissions, common-mode current, crosstalk and supply noise, and part of the return can jump the gap through free space (377 Ω).
  - At an isolation barrier no trace crosses, and nothing bridges the gap (GND-09).
- **How to Check**: Turn on the DRC for split crossings if the tool has one. In the final review, overlay trace layer and plane and check again by eye. No trace crosses, except over a copper neck of the plane or at a cross-under that meets GND-19 and GND-20.

1. Route around the gap over unbroken plane, even if the trace gets longer. Return path quality matters far more than length.
2. Move whatever causes the gap, and close it.
3. If both sides are the same net and the plane must stay divided, join them with a copper neck and route all crossing traces over that neck.
4. On a two-layer board, shorten the gap (GND-19) or add return straps (GND-20).

<!-- rule: GND-07 -->
### One Ground Plane for Analog and Digital
- **Action**: By default use one undivided analog and digital ground plane. Group each circuit tightly, separate groups widely and confine traces to their areas. Connect both converter grounds to that plane unless internally isolated.
- **Limit / Target** (rule of thumb): Ground noise in a shared plane matters only if both conditions hold: noise of 1 mV or less in a bandwidth below 100 kHz is important (24-bit converters, low-level measurement), and large low-frequency currents flow in the plane, usually from rails above 10 A. Then use a differential amplifier, not a split.
- **Conditions**: Above about 100 kHz digital return currents stay under their traces, so they do not reach an analog area that no digital trace enters.
- **Exceptions / Trade-offs**:
  - The sources disagree. One ties separate analog and digital grounds at a single bond point, to keep the current spikes of fast edges out of analog circuits. Another isolates digital ground because it carries RF energy. Some data sheets ask for a local ground plane under a converter. Four sources reject the split. It invites traces across the gap, and placement already gives the separation. Default: do not split.
  - Galvanic isolation requires separation (GND-09).
  - For a necessary, documented non-isolating split, GND-08 replaces only the unsplit-plane test. Where the neck or routing fails GND-08 the exception fails. For slow circuits without a plane see GND-26.
  - Supply pins of on-chip converters are in [power-integrity-and-pdn.md](./power-integrity-and-pdn.md).
- **How to Check**: Check for one plane without moats unless GND-08 or GND-09 applies. Overlay all routes. Digital traces stay outside the analog area and analog traces inside except at converter connections. Nonisolated converter grounds share a net.

<!-- rule: GND-08 -->
### If a Ground or Power Plane Has to Be Divided
- **Action**: For a necessary non-isolating ground split, join regions at one copper neck. Keep digital traces over digital ground, away from high-power ground. Route necessary crossings over the neck. On divided power layers keep traces within their regions.
- **Limit / Target** (rule of thumb): If noise still reaches the separate ground, one source returns it through a small RF capacitor of 470 to 1000 pF between the two grounds. Its position is found by trial and error in the EMC test room.
- **Conditions**: The high-power ground gives digital signals no return path, so it does not make their loops smaller.
- **Exceptions / Trade-offs**:
  - The default is GND-07. Over a whole plane, separate digital from high-power circuits by placement (GND-12).
  - Neither the neck nor the capacitor may be used on a ground that is isolated for safety (GND-09).
  - A split also blocks heat. Before you cut a plane that cools a part, see [thermal-management.md](./thermal-management.md).
  - Gaps between power areas are in [power-integrity-and-pdn.md](./power-integrity-and-pdn.md).
- **How to Check**: Check the reason for each split. Overlay routes on plane regions. Ground regions share one neck and crossings stay over it. No trace crosses a power split.

<!-- rule: GND-09 -->
### Galvanic Isolation Is the Exception to a Common Ground
- **Action**: Where galvanic isolation is required, split the ground and leave the gap empty on every layer. Run no trace over it. Only light (optoisolator) or fields (transformer, isolation IC) may cross. Never use a method from this file to connect the two sides.
- **Conditions**: Use isolation where a circuit connects to a high voltage, above all if people will be near it or can touch any part of it. What may cross or bridge a barrier, such as safety-certified Class Y line-to-earth capacitors in an AC input filter, is in [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md). Take the gap width from the applicable product safety standard and the isolator datasheet.
- **Exceptions / Trade-offs**:
  - "Connect all grounds together" never includes a ground that is isolated for safety.
  - Two circuits bonded to the same chassis are connected to each other. At most one side of a barrier may be bonded, and never the mains side.
  - The protective earth connection of the enclosure stays (GND-32).
  - A split made only against noise is not a barrier and falls under GND-07.
- **How to Check**: Mark the barrier on the plot. List every ground connection between different ground nets or copper areas: necks, straps, stitching vias, pours, resistors, capacitors, beads, screws. Both ends of each must lie on the same side, also when followed through the chassis. Then run the barrier checks of [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).

<!-- rule: GND-10 -->
### No Return Conductor Shared by Several Signals
- **Action**: Do not run the returns of several signals through one trace, wire or other narrow conductor. Use a continuous plane. With traces only, give each signal its own return trace, sensitive lines first. Keep loops small and far apart.
- **Limit / Target** (measured examples): With six lines switching, a return trace shared with the victim line gave about 10 times the noise of a separate return for the victim alone, and about 35 times that of a plane. These are the source's text values; its charts show only about 6 to 8 and 17 to 21 times.
- **Conditions**: Noise grows with the number of outputs that switch together. Impedance shared in supply paths acts the same way.
- **Exceptions / Trade-offs**:
  - A continuous plane is not a shared return: above about 100 kHz each return stays under its own trace if traces are a few widths apart (shown for a gap of three). Some inductive crosstalk remains: see [crosstalk-differential-and-routing.md](./crosstalk-differential-and-routing.md).
  - A ground grid (GND-21) offers many return paths: the accepted compromise on two layers without a full plane.
  - Slow or simple designs (GND-03) may share a return if the GND-11 estimate fits the noise budget.
- **How to Check**: Without plane or grid, list the signals on each return trace: one each, or a GND-11 estimate that fits the noise budget. With a plane or grid, look for narrow necks that carry returns of traces running elsewhere.

| Test | Shared return trace | Separate returns | Continuous plane |
| :--- | :--- | :--- | :--- |
| Six 4 V lines of about 29 mA switching together, about 3 ns rise time, victim noise, peak to peak: text (read from chart) | 3.5 V (about 3.1 V) | below 0.35 V (about 0.4 to 0.5 V), own return for the victim only | below 0.1 V (about 0.15 to 0.2 V) |
| 5 V lines, victim held low, peak (chart): 1 / 2 / 3 / 4 lines switching | about 190 / 330 / 440 / 530 mV | - | - |
| Wire loops, 100 mA peak to peak, 20 ns rise time, peak (chart) | about 1.4 V | about 0.2 V close together, about 0.01 V if small and far apart | - |

<!-- rule: GND-11 -->
### Estimating and Recognizing Shared-Return Noise
- **Action**: Where a return path is not a wide continuous plane, or has gaps under signals, estimate its inductive coupling and fix it before any other crosstalk problem.
- **Limit / Target** (rule of thumb): Noise V = M × dI/dt, where M is the mutual inductance and dI/dt the rate of change of the current. Shared return path: M is about 20 nH per inch (0.8 nH per mm) of shared length, up to half the inductance of either loop when half of the loop is shared. Separate returns: M is about 10 percent of the loop inductance when the gap between the loops about equals the distance between signal and return in each loop. It is more for closer loops, much less for distant ones.
- **Conditions**: M depends on geometry only, not on the current. A shared path also couples through its resistance.
- **Exceptions / Trade-offs**: No DC connection between aggressor and victim is needed, so the source is hard to trace. On electrically short lines the noise looks the same everywhere on the victim, on long lines it differs slightly between the ends. Suspect it first when a microcontroller shows random interrupt failures.
- **How to Check**: Calculation per shared section. Example: one signal at 30 mA/ns over 1 in (25 mm) of shared trace gives 20 nH × 30 mA/ns = 0.6 V. Multiply by the number of signals that switch together, then compare with the noise budget in [critical-length-reflections-and-noise.md](./critical-length-reflections-and-noise.md).

<!-- rule: GND-12 -->
### Ground Is Not at the Same Voltage Everywhere
- **Action**: Route sensitive signals, and place their ground connections, far from high-current and fast-switching paths that return through ground. Treat each signal as measured against its local ground.
- **Conditions**: Matters most in low-noise circuits. Current through the resistance and inductance of the ground copper makes voltage differences between ground points. Low-frequency currents spread in the plane (GND-01), so keep sensitive circuits off the direct line between a heavy load and its supply.
- **Exceptions / Trade-offs**: Circuits that drive reset and oscillator inputs also need a low-impedance ground that they do not share with noisy circuits.
- **How to Check**: Mark the current path of each high-current load from supply to load and back. No sensitive part, trace or ground via lies on it.

<!-- rule: GND-13 -->
### Change Layers Around the Same Plane
- **Action**: When a trace must change layer or direction, move it to the signal layer on the other side of the plane it already uses as its reference.
- **Conditions**: Layer order signal, plane, signal. The return current passes from one face of the plane to the other at the antipad of the signal via, and the energy stays in that area.
- **Exceptions / Trade-offs**: If the trace must go to a layer with another reference plane, use GND-14 or GND-15. Whether fast nets may use vias at all is in [impedance-control.md](./impedance-control.md).
- **How to Check**: For each fast net list the reference plane before and after every via. The same plane on both sides passes.

<!-- rule: GND-14 -->
### Return Via Beside a Signal Via Between Ground Planes
- **Action**: Beside every signal via that moves a trace from one ground plane to another, place a ground via that joins the two planes. Use one return via per signal via, directly next to it. Where the two inner layers of a four-layer board are ground, also add one wherever a power trace changes layers.
- **Limit / Target** (rule of thumb): Noise in the space between the planes is a practical problem at rise times of 1 ns or shorter. At 10 ns or longer little noise arises. The range between is not covered; default: treat it as fast.
- **Conditions**: Without the return via the return current flows through the impedance between the planes and couples into other vias. An ordinary plated through-hole via is enough.
- **Exceptions / Trade-offs**:
  - Only slow signals (rise time ≥10 ns) may omit return vias. Fitting them still reduces emissions.
  - Differential pairs: put ground vias near the pair, symmetrically. One example has four, two on each outer side.
  - Ground vias join planes on the same side of an isolation barrier only (GND-09).
- **How to Check**: Export all signal vias changing ground planes. For the four-layer stack above, also export every power via changing layers. Except for slow signals, each has its own adjacent ground via joining the planes, with no intervening signal via. Check pair symmetry.

| Reference plane before / after | Return connection |
| :--- | :--- |
| Same plane | None needed (GND-13) |
| Ground / another ground plane | Adjacent ground via per signal via unless slow, and per power transition on the four-layer stack above |
| Ground / power | Capacitor only (GND-15). A via would be a short circuit |

<!-- rule: GND-15 -->
### Layer Change Between a Ground and a Power Plane
- **Action**: Avoid moving fast signals between ground and power references. If unavoidable, place a DC blocking capacitor beside the signal vias with its own vias to both planes. Limit sharing by the noise budget. Never join the planes with a via.
- **Limit / Target** (rule of thumb): The capacitor path has 5 to 10 times the loop inductance of a direct via. Example with an assumed 5 nH (1206 capacitor): one signal at 30 mA/ns gives 150 mV of noise, five signals through the same capacitor up to 750 mV.
- **Conditions**: Typical case: four-layer board with ground on layer 2, power on layer 3 and traces changing between layers 1 and 4.
- **Exceptions / Trade-offs**: One source treats power and ground planes as interchangeable references if the impedance between them is low enough (GND-17). Another calls the capacitor a risky substitute for a via. Default: two ground planes with return vias. When a power plane is justified is in [power-integrity-and-pdn.md](./power-integrity-and-pdn.md).
- **How to Check**: List every fast transition between ground and power references. Check for an adjacent capacitor. Separately compare V = L × dI/dt with the project's allocated noise budget (GND-11). Without a budget mark noise unverified. Sum simultaneous current slopes through each capacitor. Include both plane vias in its mounted loop inductance L ([decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md)).

<!-- rule: GND-16 -->
### Stitching Ground Planes Together
- **Action**: If the board has more than one ground plane, connect them with vias at many places across the board. Add a row of shielding vias (via fence) around RF traces and between parts or signals that must not couple.
- **Conditions**: Stitching: every board with more than one ground plane. Shielding vias: boards with fast edges, high-speed or RF signals. The vias keep the planes at one potential and prevent a significant common-mode voltage between them.
- **Exceptions / Trade-offs**: Stitching does not replace the return via at each signal via (GND-14). Never stitch across an isolation barrier (GND-09). For the largest pitch of a via fence see [crosstalk-differential-and-routing.md](./crosstalk-differential-and-routing.md), for vias along the board edge [emc-emi-and-esd.md](./emc-emi-and-esd.md).
- **How to Check**: Show only ground vias. They are spread over all areas where ground planes overlap, without large empty regions, and each sensitive RF area has its fence, within that pitch. No ground via joins planes of two sides of a barrier.

<!-- rule: GND-17 -->
### Conditions for a Power Plane as Reference
- **Action**: Let a fast signal use a power plane as its reference only if all conditions below hold. Otherwise use a ground plane.
- **Limit / Target** (rule of thumb): Impedance between the power and ground planes typically below 20 mΩ over the whole frequency range of the signals.
- **Conditions**: (1) The plane is a large, solid copper area next to the trace. (2) The trace crosses no split in it. (3) The signal belongs to the same supply voltage as the plane area. (4) Decoupling capacitors and plane capacitance reach the impedance above. (5) The ripple on the plane is within its limit, because it couples into the signal.
- **Exceptions / Trade-offs**: The sources disagree on (3). Two passages say that the DC voltage of the plane does not matter for the RF return, another asks for the same voltage. Default: the stricter one. That fast signals may run only over ground layers is a myth, but ground planes are safer, because power layers are often split.
- **How to Check**: For each fast net over a power plane, tick the five conditions. Take the impedance and ripple from the calculation or measurement in [power-integrity-and-pdn.md](./power-integrity-and-pdn.md).

<!-- rule: GND-18 -->
### Two-Layer Board: Bottom Layer as Ground
- **Action**: On a two-layer board make the bottom layer one continuous ground plane. Put parts, signals and power on the top layer.
- **Conditions**: Do this before any other routing, and rotate or move parts to find top-layer paths.
- **Exceptions / Trade-offs**:
  - If the routing needs both layers, keep solid ground at least under critical ICs and nets, and build a ground grid from the rest (GND-21).
  - Do not flood the bottom with ground and then cut arbitrary traces through it. Limit bottom traces to cross-unders meeting GND-19. Unplanned routing on both layers risks crosstalk and supply noise.
  - CAD setup of the ground layer: [layout-setup-and-routing-strategy.md](./layout-setup-and-routing-strategy.md).
- **How to Check**: Apart from the openings GND-03 allows, the ground polygon covers the whole bottom layer and has been repoured after the last change. Its only traces are cross-unders that meet GND-19, or the design record names GND-21 as the chosen method.

<!-- rule: GND-19 -->
### Short Cross-Unders
- **Action**: Minimize ground-plane cross-unders and keep each short. To pass under many traces, use several short cross-unders separated by plane, not one long slot.
- **Limit / Target** (rule of thumb): Gap length <0.5 in (12.7 mm exact).
- **Conditions**: Two-layer boards with a bottom ground plane.
- **Exceptions / Trade-offs**:
  - One source advises against signals in ground planes even on two-layer boards. Another accepts short cross-unders. Default: aim for none. Allow cross-unders only where no top-layer path exists, subject to the length and strap checks below.
  - Try first: rotate parts, route under a surface-mount part (not one bridging an isolation barrier, not a sensitive circuit, and under a switching supply only its own traces), or hop over a trace with a 0 Ω resistor or an SMT jumper.
  - Accept an unavoidable gap at or above this length only with GND-20 straps.
- **How to Check**: Verify that each cross-under lacks a top-layer alternative. Combine adjacent cuts without intervening plane. Reject cuts splitting the plane. Measure each opening's longest side. At ≥0.5 in confirm the length is unavoidable and check GND-20.

<!-- rule: GND-20 -->
### Return Strap Over a Long Gap
- **Action**: For unavoidable long cross-under gaps join the same ground on both sides with short top-layer straps. Place them beside crossing traces, on both outer sides of each group. Center one strap if only one fits or no trace crosses.
- **Limit / Target** (rule of thumb): Default to straps at ≥0.5 in (12.7 mm). One passage says longer, another includes equality.
- **Conditions**: Two-layer boards, gaps in one ground net. Most important when several signals cross the same gap.
- **Exceptions / Trade-offs**: Shortening the gap works better than a strap. Never strap over an isolation gap (GND-09).
- **How to Check**: List crossings per qualifying opening, including none. Verify strap positions above and a ground via at each end.

<!-- rule: GND-21 -->
### Ground Grid When a Full Plane Is Not Possible
- **Action**: On a two-layer board without a full ground plane, build a ground grid right after floor planning, using the steps below, so that a ground conductor runs under or beside each signal. Route ground directly underneath power as well.
- **Conditions**: Boards with, for example, mostly vertical traces on top and horizontal ones on the bottom. That pattern keeps the return away from the signal, and the grid repairs it. Grid lines need not be at right angles or of equal width. Power can be gridded the same way: supply and ground traces in adjacent pairs, one direction per layer, with several vias at each crossing of the same net (four in the example).
- **Exceptions / Trade-offs**:
  - Do not create unneeded shared-impedance connections, and do not join grounds that are meant to stay apart, such as a high-power ground (GND-08). Never grid across an isolation barrier (GND-09).
  - One source claims 95 percent of the effectiveness of a four-layer board, without data or definition. Do not plan with it.
  - Trace proportions for supply and ground are in [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md).
- **How to Check**: Draw a stick diagram of ground traces and fills with their vias. Before pruning check every branch for connectivity and local return coverage (GND-02), and fills against GND-24. Repeatedly remove dead ends from the diagram only. Default per grid: require a connected loop network. Between any two remaining junctions, including via connections, find two paths sharing no trace segment or via between those points. An empty diagram fails. Repair sparse grids with short traces, vias, small shifts and ground around mounting holes outside [keepouts](./clearance-creepage-and-spacing.md). Ground only holes chosen as chassis bonds (GND-30).

1. Widen every ground trace into the free space around it.
2. Fill the remaining space with ground.
3. Place vias wherever top ground crosses bottom ground, for traces and then for fills, as many as fit.
4. Look for small layout changes that allow one more connection.

<!-- rule: GND-22 -->
### Ground Area Under the Microcontroller
- **Action**: On a one- or two-layer board without a continuous ground plane, put a solid ground area on the bottom layer under the microcontroller. Tie it to the ground pin, and connect to it the ground side of the decoupling capacitors and of all capacitors on the pins.
- **Limit / Target** (rule of thumb): Extend the area about 1/4 in (6 mm) beyond the outline of the device, and around the oscillator leads.
- **Conditions**: The area contains the noise of the device and gives the oscillator and its capacitors the smallest loop. It may be repeated on the top side under the package, joined by vias.
- **Exceptions / Trade-offs**: On a board with a continuous plane do not cut out such an island. A separate local ground under an IC causes more problems than it solves (GND-07).
- **How to Check**: View the bottom layer. The copper under the device is solid, passes the outline by about 1/4 in, and holds the ground vias of all decoupling and oscillator capacitors.

<!-- rule: GND-23 -->
### Ground Vias of ICs Inside the Footprint
- **Action**: Connect each IC ground pad to the plane with the shortest and widest practical trace and its own via, and keep solder from draining into the via. Place the via under the package where that is shorter. Reserve the space under the IC for ground vias and power distribution.
- **Conditions**: Two-layer board with a continuous bottom plane. Vias under the package also leave the space around it free for signals.
- **Exceptions / Trade-offs**: Never share a ground via between parts, capacitors or pins. Solder can drain into a via too close to a pad. One source therefore makes the trace at least 20 mil (0.5 mm) long, so that solder mask covers it, and 20 mil wide. The default distance (DCP-14), reasons, and ground copper areas under ICs are in [decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md).
- **How to Check**: Highlight the ground net at each IC. Every ground pad has its own via, behind solder mask or plugged or filled. No route to the inside would be clearly shorter than the one drawn.

<!-- rule: GND-24 -->
### Tie Every Pour, at Two or More Points
- **Action**: Connect every copper pour on a signal layer to ground or power, with vias where the plane is on another layer. Tie each ground fill at both ends, not at one point only. Delete islands that cannot be connected.
- **Conditions**: All pours, whatever their purpose. Whether to add one is in GND-33. A fill tied at one point is only a shield. Tied at two or more points it conducts and becomes part of the ground grid.
- **Exceptions / Trade-offs**:
  - Two kinds of copper are not pours and stay without a net: small isolated thieving pads added for plating, see [dfm-and-fabrication.md](./dfm-and-fabrication.md), and stacking stripes at the board edge, see [stackup-and-materials.md](./stackup-and-materials.md).
  - Cooling copper takes the net of the pad it cools. A chassis area takes the chassis net (GND-29).
  - A pour never spans an isolation barrier (GND-09).
- **How to Check**: Run a DRC for copper without a net and for islands; only thieving pads and stacking stripes may remain. For each ground fill count the connections to ground: two or more, at opposite ends.

<!-- rule: GND-25 -->
### Name Each Ground and Plan Where They Join
- **Action**: Do not write only "ground". Call the supply return 0 V or return, or add a qualifier: digital, analog, chassis or ESD, thermal, protective earth. Then draw where these grounds join.
- **Conditions**: All grounds of one electrical system end in one 0 V reference, however many symbols the schematic has. All circuits that exchange signals need the same reference, usually a plane. A difference between references reduces noise margin and causes common-mode current.
- **Exceptions / Trade-offs**: Circuits separated by galvanic isolation keep separate references and do not join (GND-09).
- **How to Check**: The project has a one-page diagram with every ground name, each joining point, and each isolation barrier. Every ground symbol and junction in the netlist is on it.

<!-- rule: GND-26 -->
### Single-Point or Multipoint Grounding by Frequency
- **Action**: Tie the circuits to their common reference at many points, through a plane or a direct bond. Use single-point grounding only if every circuit is slow.
- **Limit / Target** (rule of thumb): See the table. Judge by the switching speed of the fastest circuit.
- **Conditions**: Single-point grounding prevents common-impedance coupling and stops RF current between unlike circuits. The inductance of its long connections defeats it at higher frequency.
- **Exceptions / Trade-offs**:
  - On small microcontroller boards only, one source treats the wide solid or gridded ground area joining adjacent regulator, microcontroller and battery entry grounds with the chassis as one point even at speed. This means multiple short connections to that area, never a remote wire junction.
  - Two meanings of "multipoint" exist. Here it means many short connections to one reference. A daisy chain with several 0 V points is also called multipoint and is the worst choice.
  - Combine methods only if you know where the RF current returns. Treat that path separately from the safety ground.
  - All of this holds on one side of an isolation barrier only (GND-09).
- **How to Check**: Record the fastest edge or frequency. If the band is uncertain, default to multipoint. Without speed evidence leave single-point wiring eligibility unverified. Check any compact-area exception against the layout above.

| Fastest circuit | Method |
| :--- | :--- |
| Below several tens of kHz | Single point works |
| Several tens of kHz to 1 MHz | The source contradicts itself (limit at several tens of kHz, or at 100 kHz to 1 MHz). Default: multipoint |
| Above 1 MHz | Multipoint |

<!-- rule: GND-27 -->
### Wiring a Single-Point Ground
- **Action**: Where you use single-point grounding, run a separate connection from each circuit to the common point (parallel form). Do not chain the circuits.
- **Limit / Target** (physical limit): In a chain of three circuits with return currents I1, I2 and I3, the section nearest the common point carries I1 + I2 + I3, the next I2 + I3, the last I3. Each section adds its voltage drop to the reference of all circuits behind it. In the parallel form each connection carries only its own current.
- **Conditions**: The common point is usually at the power source.
- **Exceptions / Trade-offs**: The source says that either form does the same job, depending on the application, but only the parallel form avoids shared impedance. In both, parasitic capacitance from each circuit to the reference remains.
- **How to Check**: Trace each ground connection from the circuit to the common point. No other circuit's current uses it.

<!-- rule: GND-28 -->
### Hybrid Grounding for Mixed Frequencies
- **Action**: Where slow and fast circuits share an enclosure, connect the 0 V reference to the chassis at one point through a wire or ferrite bead, and add a capacitor from each circuit's reference to the chassis.
- **Conditions**: At low frequency the single connection dominates. At high frequency it becomes inductive, and the capacitors make a multipoint ground. Know all frequencies present and the wanted RF return path.
- **Exceptions / Trade-offs**:
  - If several bonds to the chassis are required for safety, use direct low-impedance bonds at those places instead of the capacitors. They can resonate with the parasitic capacitance and cause emissions.
  - Never use either form across an isolation barrier: the capacitors pass AC, and the bonds are direct connections (GND-09).
  - The bead belongs only between 0 V and chassis, never in the ground connection of an IC, see [power-integrity-and-pdn.md](./power-integrity-and-pdn.md).
- **How to Check**: Draw every connection from 0 V to chassis with its inductance or capacitance. Check that all are on one side of any barrier. Look for a resonance within the frequency range of the board, by simulation or on the prototype.

<!-- rule: GND-29 -->
### Choosing the Bond From Board Ground to Chassis
- **Action**: Decide the bond before placement. Go through the table from the top and take the first row that fits.
- **Conditions**: Products with a metal enclosure or an internal metal chassis.
- **Exceptions / Trade-offs**:
  - The sources disagree (many screws, one point, or a resistor with a capacitor) because they describe different products. The order of the table is a default.
  - With an earthed chassis, a bond also ties logic ground to safety earth. That is common but not necessary, and some products, such as those with an RS-232 interface, do not allow it.
  - For cable shields, ESD parts and I/O filter capacitors see [emc-emi-and-esd.md](./emc-emi-and-esd.md).
- **How to Check**: The ground diagram (GND-25) names the row used and the reason. The real connections in the netlist and the mechanical drawing, including screws, connector shells and heat sinks, match the row in number and type.

| Case | Bond |
| :--- | :--- |
| Mains side, or the second side of a barrier whose other side is already bonded | None (GND-09) |
| Interface or product rules forbid tying logic ground to earth, and the chassis is earthed | No direct bond. Ask which connection the product standard permits |
| Plastic enclosure without a metal chassis | None possible. Shielding and ESD: [emc-emi-and-esd.md](./emc-emi-and-esd.md) |
| Board ground kept off the chassis on purpose, large surges expected | Resistor and capacitor at one point (GND-31) |
| All circuits below the single-point limit of GND-26 | One point |
| Small microcontroller board without a continuous ground plane | One compact ground area at the supply entry (GND-26) |
| Slow and fast circuits, possibly on several boards with their own supplies, where the slow ones need a single low-frequency connection to the chassis | Hybrid (GND-28) |
| Fast board, above all if unshielded signal wires leave the enclosure | Several direct bonds with screws (GND-30). They keep the wires from varying in voltage against the enclosure |

<!-- rule: GND-30 -->
### Chassis Bond Through Screws and Mounting Holes
- **Action**: Make the bond with mounting screws and standoffs, not with wires. Plate the mounting holes that serve as bonds, connect them to the ground plane, and leave the copper of the annular ring free of solder mask where the screw head sits.
- **Limit / Target** (rule of thumb): A wire has several orders of magnitude more inductance than a board screwed to a standoff.
- **Conditions**: Only holes that are meant to bond (GND-29). On a product with an isolation barrier, every bonding screw is on the one side that may be bonded (GND-09).
- **Exceptions / Trade-offs**:
  - The joint must keep its mechanical support and its electrical contact for the whole life of the product.
  - OSP is a finish that does not conduct. On an OSP board give the ring another finish: [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md).
  - A ring of vias in the annular ring can stiffen the structure. Washers and torque are in [connectors-press-fit-and-hardware.md](./connectors-press-fit-and-hardware.md).
  - Copper that leads from I/O ground to a bond should be short and wide, see [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md).
  - Keepouts around holes are in [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md). Screws used for cooling make the same electrical bond, see [thermal-management.md](./thermal-management.md).
- **How to Check**: For each mounting hole, state "bond" or "no bond". Bonding holes are plated, on the ground net, and have a mask opening and a conductive finish under the screw head. Other holes have no ground copper that the hardware can touch. Ask the mechanical designer how the joint stays tight and conductive over the product life.

<!-- rule: GND-31 -->
### Resistor and Capacitor Between Board Ground and Chassis
- **Action**: If board ground is not bonded directly to the chassis and large surges such as indirect lightning are expected, connect the two at one point through a resistor and a high-voltage capacitor in parallel. Connect the chassis directly to earth. Never use this network across a mains or safety isolation barrier.
- **Limit / Target** (rule of thumb): 1 MΩ in parallel with 0.1 µF rated 2 kV.
- **Conditions**: The capacitor passes fast transients to the chassis. The resistor keeps charge from building up on the board.
- **Exceptions / Trade-offs**:
  - The source says "connect all grounds together" without an exclusion. A ground isolated for safety is excluded: the resistor is a DC connection, and the capacitor passes AC. See [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
  - A direct bond elsewhere, such as a grounded screw, bypasses the network. Use one or the other.
  - A direct lightning strike must be diverted by a lightning rod before it reaches the board.
- **How to Check**: The network connects board ground to chassis on one side of any barrier, exists once, and has no direct metal bond in parallel. The chassis has its own connection to earth. If the network touches the mains side, or a circuit isolated from another circuit that is already bonded to the chassis, the design fails.

<!-- rule: GND-32 -->
### Protective Earth Connection of the Enclosure
- **Action**: If the product contains a hazardous voltage, give it a protective earth connection to a true external earth, and connect the metal enclosure to it. Use a permanent, continuous, low-impedance conductor that can carry the fault current.
- **Limit / Target** (standard value): Take the voltage that counts as hazardous, and the requirements for the conductor, from the applicable product safety standard. Products on 115 or 230 VAC mains are hazardous.
- **Conditions**: The sources call this a legally mandated international requirement, and a UL requirement for many products. The connection keeps the voltage between an exposed metal surface and a person near zero after a fault.
- **Exceptions / Trade-offs**: The sources name only the enclosure. Default for a metal chassis inside a plastic case: connect it too, unless the safety standard says otherwise. The earth connection stays in place where the product has an isolation barrier. It does not permit a connection from the 0 V of the mains side to the chassis (GND-09). Whether logic ground may also be connected to earth is a separate decision (GND-29).
- **How to Check**: Follow the earth conductor from the inlet to the metal enclosure and any internal chassis requiring a bond under the rule above. It is permanent and has no break. Compare its size, resistance and fastening with the standard, and keep the standard's name in the project file.

## Common Pitfalls, Myths & Trade-offs

<!-- rule: GND-33 -->
### Copper Pour on Signal Layers Against Noise
- **Action**: Do not fill the free space of signal layers with copper to lower crosstalk or EMI, or to isolate traces. Add copper there only for a purpose the first table accepts, and tie it (GND-24).
- **Limit / Target** (modeled example from a simulation, read from chart): The second table gives far-end crosstalk between two 10 mil (0.25 mm) traces 150 mil (3.8 mm) apart. A floating pour resonates about every 0.9 GHz. A pour with many vias is at most a few dB better up to about 2.5 GHz, and worse above about 3 GHz.
- **Conditions**: Boards with a ground plane under the traces. A top-layer pour does not control the return path. It can leave orphaned islands and makes debugging harder.
- **Exceptions / Trade-offs**:
  - On one very small six-layer Ethernet card, fill raised plane capacitance from 500 to 4100 pF. It brought four upper-band readings from above the CISPR B limit to below it. Most lower-band readings rose somewhat but stayed below. Consider fill against emissions only on such boards, which lack plane capacitance.
  - For manufacture the sources disagree: two recommend filling open areas of signal layers, one rejects a pour for plating, one calls flooding every layer usually bad practice. Default: the last two rows of the first table.
- **How to Check**: For each pour on a signal layer, name its row in the first table. A pour without an accepted purpose is removed.

| Purpose | Verdict |
| :--- | :--- |
| Less crosstalk or EMI, isolation of traces by a general fill, "it worked before" | No |
| Ground grid on a two-layer board without a full plane | Yes (GND-21) |
| Ground area under a microcontroller on a board without a continuous plane | Yes (GND-22) |
| Short, wide local shapes at ICs and decoupling capacitors | Yes: [decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md) |
| Distributing power, or adding plane capacitance | Only as decided in [power-integrity-and-pdn.md](./power-integrity-and-pdn.md) |
| Spreading the heat of a hot part | Yes: [thermal-management.md](./thermal-management.md) |
| Coplanar ground of an RF or impedance line, via fence beside RF or sensitive lines | Yes: [crosstalk-differential-and-routing.md](./crosstalk-differential-and-routing.md) |
| Chassis ground area at a connector, ESD ring at the board edge | Yes: [emc-emi-and-esd.md](./emc-emi-and-esd.md). GND-29 decides whether it joins board ground |
| Evening out plating | No pour. Use thieving pads: [dfm-and-fabrication.md](./dfm-and-fabrication.md) |
| Balancing a sparse layer or core side against warpage or uneven etching; large empty inner areas that prepreg resin would have to fill | Only at clearly sparse places, see [stackup-and-materials.md](./stackup-and-materials.md) and [dfm-and-fabrication.md](./dfm-and-fabrication.md) |

| Frequency | No pour | Floating pour | Pour with many vias |
| :--- | :--- | :--- | :--- |
| 0.9 to 1 GHz | about −50 dB | about −23 dB (peak) | at most a few dB below no pour |
| 3 GHz | about −42 dB | about −16 to −20 dB (peaks) | about equal to no pour |
| 6 GHz | about −38 dB | about −16 to −20 dB (peaks) | about −30 dB |
| 8 to 9 GHz | about −34 to −40 dB | about −16 to −20 dB (peaks) | about −16 to −20 dB |

<!-- rule: GND-34 -->
### Stripline Does Not Replace a Continuous Return
- **Action**: Do not choose stripline over microstrip just to pass EMC tests. First make the return path continuous in the geometry you have.
- **Conditions**: Traces across gaps in the return path are the real cause of many failed tests, and inner layers have gaps as easily as outer ones.
- **Exceptions / Trade-offs**: The sources disagree on the benefit. Others say that stripline radiates less, or that important signals belong on inner layers. Both can be true: a buried trace radiates less itself, but does not repair a broken return. Choose the layer by the rules in [impedance-control.md](./impedance-control.md) and [layout-setup-and-routing-strategy.md](./layout-setup-and-routing-strategy.md).
- **How to Check**: Run the check of GND-02 on both reference planes of each stripline before you move traces to inner layers for EMC reasons.

<!-- rule: GND-35 -->
### The Safety Earth Wire Does Not Reduce EMI
- **Action**: Do not count on the earth wire of the mains cable, or on "chassis ground" as such, to contain emissions. Its only function is protection against shock (GND-32).
- **Limit / Target** (physical limit): The path through the building wiring has thousands of nanohenries of inductance. In the EMI range of 30 MHz to 1 GHz it is practically an open circuit.
- **Exceptions / Trade-offs**: What helps against EMI is a closed metal enclosure and the bond from logic ground to it (GND-29). A cell phone passes the CISPR B limit with a shield and no earth wire. Never remove the earth wire for this reason.
- **How to Check**: No measure in the EMC plan relies on the earth wire. Each one names a shield, a bond, a filter or a layout change instead. See [emc-emi-and-esd.md](./emc-emi-and-esd.md).

## Related Topics

- [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md): isolation barriers, keepouts around mounting holes, hipot
- [power-integrity-and-pdn.md](./power-integrity-and-pdn.md): power distribution, plane impedance and ripple
- [emc-emi-and-esd.md](./emc-emi-and-esd.md): shields, ESD parts, I/O filters, board edges
- [stackup-and-materials.md](./stackup-and-materials.md): plane layers, copper balance
- [decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md): ground vias and copper at ICs
- [crosstalk-differential-and-routing.md](./crosstalk-differential-and-routing.md): trace spacing, via fences

## Not Covered Here

The sources give little or nothing on:
- Hatched reference planes (mesh pitch, line width, impedance). Use the flex fab's design rules and a field solver.
- ADC layout beyond one ground and separate areas (input filter position, series resistors on the digital side, thermal pad ground): ADC datasheet layout section and vendor notes.
- Isolation barriers: gap width, keepout size on each layer, creepage across the part. Use the applicable product safety standard and the isolator datasheet.
- Audio circuits (codec, amplifier, microphone, speaker): codec and amplifier datasheet layout sections.
- Missing distances include signal-to-return via spacing, general stitching pitch and neck width across splits. For fences see [crosstalk-differential-and-routing.md](./crosstalk-differential-and-routing.md). For board edges see [emc-emi-and-esd.md](./emc-emi-and-esd.md) (EMC-35).

## Quick Review Checklist

- [ ] Every trace was followed over its reference plane. Each gap, slot or change of reference is removed or covered by a rule. (GND-02)
- [ ] Signals have adjacent solid ground with permitted exceptions, including qualified power references. (GND-03, GND-17)
- [ ] Multilayer board: each trace on a plane layer has a recorded reason, and lies in a power plane no signal references or is a slow, quiet net along the ground plane edge. (GND-04)
- [ ] Copper is visible between all neighboring holes of each pin or via row. (GND-05)
- [ ] No trace crosses a gap in its reference plane, except over a copper neck or at a cross-under that meets its rules. (GND-06, GND-19, GND-20)
- [ ] Analog and digital areas stay separate on one ground plane or use a justified non-isolating split with one neck carrying all crossings. Never bridge isolation. (GND-07, GND-08)
- [ ] The gap of each isolation barrier is empty on every layer, and no trace crosses it. No ground connection (neck, strap, via, pour, resistor, capacitor, bead, screw) joins the two sides, also not through the chassis. Protective earth and safety-certified Class Y line-to-earth capacitors are checked separately. (GND-09)
- [ ] Without ground plane or grid, each signal has its own return trace, or the estimated noise fits the budget. No narrow neck carries the return of traces that run elsewhere. (GND-10, GND-11)
- [ ] No sensitive part, trace or ground via lies in the current path of a high-current load. (GND-12)
- [ ] Every fast signal via changing ground planes and every power transition on four layers with two inner grounds has its own adjacent return via. Pairs are symmetric. (GND-14)
- [ ] Fast ground-to-power reference changes have adjacent capacitors. Calculated noise per capacitor meets its budget. (GND-15)
- [ ] Ground planes are stitched together over the whole board, never across a barrier. (GND-16)
- [ ] Each fast net over a power plane meets all five conditions. (GND-17)
- [ ] Two-layer board: apart from the openings GND-03 allows, the bottom is one repoured ground plane whose only traces are cross-unders that meet GND-19, or a ground grid is the recorded choice. (GND-18, GND-21)
- [ ] Use two-layer cross-unders only where no top path exists. Combine cuts without intervening plane and reject plane splits. Gaps ≥0.5 in (12.7 mm) must be unavoidable and strapped per GND-20 even if no trace crosses. Never bridge isolation. (GND-19, GND-20)
- [ ] Check branch connectivity, local returns and fills before pruning the diagram. Each grid retains a connected loop network. Any two remaining junctions have two paths sharing no intervening trace segment or via. (GND-21)
- [ ] One- or two-layer board without a continuous plane: solid ground lies under the microcontroller and about 1/4 in (6 mm) beyond it. (GND-22)
- [ ] On a two-layer board with a continuous bottom ground plane, every IC ground pad has its own short, wide connection and its own via, protected from draining solder. (GND-23)
- [ ] No unconnected copper remains except thieving pads and stacking stripes, and each ground fill is tied at two or more points. (GND-24)
- [ ] Each pour on a signal layer has an accepted purpose. (GND-33)
- [ ] A diagram names every ground, joining point and barrier, and agrees with the netlist. (GND-25)
- [ ] Single-point wiring is parallel and limited to circuits clearly below several tens of kHz. Only the small microcontroller layout qualifies for the compact-area exception. (GND-26, GND-27)
- [ ] The chassis bond follows the first matching row of the table, and screws, shells and heat sinks add no unplanned bond. (GND-29)
- [ ] Bonding screws sit on plated, grounded holes, with mask-free copper and a conductive finish under the head. No wire is used as a multipoint bond. (GND-30)
- [ ] If a 1 MΩ and 0.1 µF, 2 kV network joins board ground to chassis, it exists once, has no direct bond in parallel, and does not bridge a mains or safety barrier. The chassis has its own connection to earth. (GND-31)
- [ ] With hazardous voltage, permanent protective earth meets the applicable safety standard and includes the metal enclosure. In a plastic case include the internal metal chassis unless the standard says otherwise. (GND-32)
- [ ] No EMC measure relies on the safety earth wire. (GND-35)
