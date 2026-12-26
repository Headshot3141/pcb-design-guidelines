# EMC, EMI and ESD

## When to Read This

- Passing or fixing an emissions or immunity test.
- Laying out connectors, cable interfaces or off-board lines.
- Choosing or placing EMI filters, ferrite beads, ESD or surge parts.
- Designing a shield can, metal enclosure, cable shield connection or board edge.

**A mains or safety isolation barrier overrides every rule in this file.** No bond, shield, filter part, capacitor, ESD part, spark gap, ring, bracket or via recommended here may connect the two sides of a barrier, directly or through the chassis. Only two connections from the mains side to the chassis are allowed (CLR-08): the protective earth, and safety-certified Class Y capacitors from line to protective earth in an AC input filter (EMC-23). For an isolated product, read CLR-07 and CLR-08 first: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).

Where to start:
- Low emissions and immunity: EMC-01 to EMC-09, EMC-34 to EMC-36.
- Connector, cable and filters: EMC-10 to EMC-23, EMC-31.
- ESD and surge: EMC-19, EMC-24 to EMC-28, EMC-35.
- Shield or enclosure: EMC-21, EMC-29 to EMC-33, EMC-37.

Terms: **DM** = differential mode (signal current out and back in its loop). **CM** = common mode (current same way on all wires, returning elsewhere). **Chassis ground** = metal enclosure or internal chassis. λ = wavelength, f = frequency. **Signal bandwidth** ≈ 0.35 / rise time (10-90%).

## Core Rules & Quantitative Guidelines

<!-- rule: EMC-01 -->
### Where to Spend EMC Effort First
- **Action**: Reduce each source of RF energy, or keep the energy away from anything that can act as an antenna. Work in this order: (1) I/O pins with their traces and cables, (2) regulator and decoupling capacitors, (3) the oscillator circuit.
- **Conditions**: The ranking is for microcontroller boards. Three things decide on any board: signal lines that meet their transmission line rules, a supply with little voltage fluctuation, and a proper plane reference.
- **Exceptions / Trade-offs**: Measures against SSN (simultaneous switching noise, or ground bounce) and rail collapse also reduce most EMI sources: [critical-length-reflections-and-noise.md](./critical-length-reflections-and-noise.md), [grounding-and-return-paths.md](./grounding-and-return-paths.md), [power-integrity-and-pdn.md](./power-integrity-and-pdn.md). Choose low-emission ICs where performance allows.
- **How to Check**: For I/O lines, supply loops and oscillator the review notes give a measure, or a reason for none.

<!-- rule: EMC-02 -->
### Slow Edges, Small Currents, Low Frequency
- **Action**: Use the slowest edges, the smallest current and the lowest switching frequency that the system allows. Read the slowest permitted edge from the IC's timing data and stay a little faster. Set a selectable slew rate first, then use series resistors or ferrite beads.
- **Conditions**: Clock and data lines above all.
- **Exceptions / Trade-offs**: Resistor values for matching a line are in [transmission-lines-and-terminations.md](./transmission-lines-and-terminations.md). The values in EMC-15 serve another purpose.
- **How to Check**: Compare each fast output's edge, set or measured, with the slowest the receiver accepts. A much faster edge needs a reason.

<!-- rule: EMC-03 -->
### Judge Nets by Edge Speed, Not Clock Frequency
- **Action**: Give every net with fast edges a small return loop, even if it switches rarely. Use the repetition rate only to rank which slow I/O lines get filter parts first.
- **Limit / Target** (rule of thumb): Within each EMC-16 priority group try filter parts last on lines switching at 50 kHz or less.
- **Conditions**: Emission scans show a broad band of frequencies, few of them related to the clock. Look at edges and line lengths first.
- **Exceptions / Trade-offs**: One source dismisses switching below 50 kHz. Another warns even 10 kHz with sharp edges and a large loop can fail. Keep EMC-16 prototype positions and production evidence rules at every rate.
- **How to Check**: Sort nets by driver edge time. Check every fast edge under EMC-04. Check positions and production fitting separately under EMC-16.

| Microcontroller pattern | Trial filter priority |
| :--- | :--- |
| 10 µs high in a 20 µs period (50 kHz) | Last |
| One 1 µs pulse every 20 µs | Last |
| Changes state less than once in 100 instructions, or gives a one-instruction pulse and then rests for 100 | Last |
| 5 µs high, 5 µs low (100 kHz) | Consider first |

<!-- rule: EMC-04 -->
### Keep Every Current Loop Small
- **Action**: Route each trace short and direct, with its return right under or beside it, so that the loop is small. First place the ICs for short connections.
- **Limit / Target** (physical limit): The field from a small loop is proportional to I × r² × f², where I is the current, r the loop radius and f the frequency. Half the radius gives a quarter.
- **Conditions**: Current returns to the IC that produced it, not to the battery. Fast nets get short routes first.
- **Exceptions / Trade-offs**:
  - Length matching may need a meander.
  - One source manages the field between trace and plane instead, and warns that current loops alone do not explain all EMI. A return right under or beside the trace serves both views.
  - An inner layer does not replace an unbroken return path. Planes, grids and gaps: [grounding-and-return-paths.md](./grounding-and-return-paths.md). Capacitor loops: [decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md).
- **How to Check**: Trace each loop in the table out and back. No part has a detour or a shorter route open.

| Loop | Path |
| :--- | :--- |
| Signal | IC output, trace, receiver, its ground pin, ground of the driving IC |
| Decoupling | Capacitor, supply pin, IC, ground pin, capacitor |
| Supply | Regulator to the decoupling capacitors and back |
| Crystal | IC, crystal, both load capacitors, their ground, IC ground |
| Ambient field | A wire near the crystal that picks up its field and carries it far |

<!-- rule: EMC-05 -->
### Conductor Length Against Wavelength
- **Action**: Compare the length of every fast trace and wire with the wavelength at the highest frequency of concern. Shorten long ones, or treat them as antennas: close return, termination against ringing, filter or shield.
- **Limit / Target** (rule of thumb): Length from which a trace matters: λ/10 for FCC limits; λ/20 to λ/30 for military limits; λ/50 for two-layer consumer and automotive boards, above all without a shield.
- **Conditions**: Radiation from a loop or wire grows with size up to λ/4 (physical limit). In air λ = 300 mm / f (GHz), in FR-4 about half. Use the air value for cables, enclosures and shields, the FR-4 value for traces. For digital signals take f at least up to 0.35 / rise time (GHz, ns): a 0.35 ns edge gives 1 GHz. Weaker odd harmonics lie above.
- **Exceptions / Trade-offs**: The source calls traces over 4 in (100 mm) a problem in the FM band. Its own λ/50 gives 2.2 in (56 mm) at 108 MHz in air and about half in FR-4: use the calculation. Signal quality limits: [critical-length-reflections-and-noise.md](./critical-length-reflections-and-noise.md).
- **How to Check**: Compare routed lengths with the limit for your target. Longer traces have a continuous return and no ringing in simulation or measurement.

| f (MHz) | λ, air (mm) | λ/4, air (mm) | λ/10, air (mm) | λ/10, FR-4 (mm) | λ/20, FR-4 (mm) | λ/50, FR-4 (mm) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 30 | 10,000 | 2,500 | 1,000 | 500 | 250 | 100 |
| 100 | 3,000 | 750 | 300 | 150 | 75 | 30 |
| 300 | 1,000 | 250 (10 in) | 100 | 50 | 25 | 10 |
| 1,000 | 300 | 75 | 30 (1.2 in) | 15 | 7.5 (0.30 in) | 3 (0.12 in) |
| 3,000 | 100 | 25 | 10 | 5 | 2.5 | 1 |

<!-- rule: EMC-06 -->
### Ringing and Return Impedance Turn Into Common Mode
- **Action**: Remove impedance steps and ringing from periodic signals, and keep the impedance of the signal and return path below that of free space at the highest frequency present.
- **Limit / Target** (physical limit): Free space is 377 Ω. Path impedance is about 2πfL above 100 kHz, where f is the frequency and L the inductance of the signal and return path. Example: 100 nH is 0.63 Ω at 1 MHz, 63 Ω at 100 MHz and 630 Ω at 1 GHz.
- **Conditions**: Above 377 Ω the return current goes through space and radiates, whatever path the DC current takes. Ringing on a periodic signal is a sure source of emissions.
- **Exceptions / Trade-offs**: The fields of an ideal DM signal cancel. Energy lost along the way becomes CM current. Matching and termination: [impedance-control.md](./impedance-control.md), [transmission-lines-and-terminations.md](./transmission-lines-and-terminations.md).
- **How to Check**: Calculation: L must be below 377 / (2πf), which is 600 nH at 100 MHz and 60 nH at 1 GHz. No clock rings on the scope or in simulation.

<!-- rule: EMC-07 -->
### Supply Noise Radiates Too
- **Action**: Hold plane noise and rail ripple down for EMI as well as for logic, with enough local charge storage. List every wire that leaves the product and connects to a rail, directly or through an output at logic 1.
- **Limit / Target** (physical limit): A CMOS output at logic 1 connects the external wire to the rail, so the wire carries the full ripple out.
- **Conditions**: Noise between planes leaves the board at the edges, at vias and through IC packages.
- **Exceptions / Trade-offs**: Ripple limits, plane capacitance, shielded inductors and snubbers of switching supplies are in [power-integrity-and-pdn.md](./power-integrity-and-pdn.md).
- **How to Check**: For each external wire the list names its rail and the ripple, measured or simulated, against the limit in the PDN design.

<!-- rule: EMC-08 -->
### Layout for Immunity
- **Action**: Treat the pins that control the program as the most sensitive ones: oscillator, reset, interrupts, and inputs that decide branches. Give them the smallest loops, and their driving circuits a low-impedance ground without noise from other circuits. Start with the loop of crystal, load capacitors and microcontroller ground.
- **Conditions**: Large loops receive as well as they radiate. RF at an input is rectified and shifts its DC level: the oscillator stops or reset stays active. Most immunity problems come from the oscillator loop.
- **Exceptions / Trade-offs**: One source says, without data, that components decide immunity, not the board. Default: follow this rule and choose robust parts too. Most analog parts are sensitive to strong fields. Crystal placement, and keeping cables from folding over it: [placement-and-floorplanning.md](./placement-and-floorplanning.md).
- **How to Check**: Highlight each of these nets with its return: no detour, and the ground of the driving circuit is not on the return path of a switching load.

<!-- rule: EMC-09 -->
### Unused and Open Inputs
- **Action**: Do not leave microcontroller inputs floating unless the data sheet permits it. For low noise, set unused I/O pins as inputs and connect them directly to the microcontroller ground, if the data sheet allows it. Put a pull-up or pull-down resistor on an input whose trace is open at times, such as a line to a switch.
- **Conditions**: A pin at higher impedance lets out more internal noise and picks up more external noise. Enable the watchdog, so that a disturbed program cannot leave a grounded pin set as a high output.
- **Exceptions / Trade-offs**: Unused preset and clear pins of logic parts go through a resistor to a supply rail. A hard connection to ground can reduce in-circuit test coverage. A pull resistor increases the current switched when the input is activated. The final decision per pin type is in [design-reviews-and-checklists.md](./design-reviews-and-checklists.md).
- **How to Check**: Export all pins without a net and all inputs that connect only to a switch or connector. Each has a connection, a resistor, or data sheet permission to float.

<!-- rule: EMC-10 -->
### Low-Impedance Return Between Boards
- **Action**: Give two interconnected boards a return path of very low RF impedance, not one ground wire for many signals. Where the mechanics allow, solder a solid metal bracket between the two ground areas, as brace and RF return.
- **Conditions**: Cables to other boards, displays and keypads are the main system radiators. What the ground wires cannot return is radiated.
- **Exceptions / Trade-offs**:
  - CM noise on a cable comes from the shared impedance where signals and returns meet on the board. Lower that first; a ferrite around the cable only reduces the result.
  - A bracket or cable ground must not join the two sides of an isolation barrier.
- **How to Check**: Count the ground pins of each connector (EMC-11). Each has its own short via or lies in ground copper. None share a thin trace.

<!-- rule: EMC-11 -->
### Number of Ground Returns in Cables and Connectors
- **Action**: Assign ground pins before fixing pinout. Aim for ground beside every signal and power wire. Apply the strictest applicable ratio below.
- **Limit / Target** (rule of thumb): Use 1:1 by default for external or fast connections. Otherwise use 1:4 for cables over 1 ft (304.8 mm) and 1:9 for the rest.
- **Conditions**: All cables and board-to-board connectors, even inside metal boxes. External means leaving the enclosure. Include harmonics when identifying fast signals.
- **Exceptions / Trade-offs**: One source seeks a ground beside every wire, another permits lower ratios. The 1:5 trend never overrides the default. Isolated interfaces use their own ground. Count supply current pins separately ([connectors-press-fit-and-hardware.md](./connectors-press-fit-and-hardware.md)).
- **How to Check**: Count returns against signal wires only per connector and isolated group. Round required returns up. Missing the controlling ratio fails that target even with a reason. Separately document every signal or power wire lacking adjacent ground. Check twisting under EMC-12.

| Case | Grounds : signals |
| :--- | :--- |
| Best practice, default for fast or external | 1 : 1, as twisted pairs |
| Cable over 1 ft (304.8 mm) | Minimum 1 : 4 |
| Trend for fast signals in short cables | 1 : 5 |
| Absolute minimum, any cable | 1 : 9 |

<!-- rule: EMC-12 -->
### Twisted Pairs in Cables
- **Action**: Twist the two wires of a differential pair together. Twist each single-ended fast signal with its own ground wire. For better performance, also twist each remaining signal or power wire with its adjacent ground wire. Use a different twist rate for each pair in one cable. On the connector, put each wire next to its partner.
- **Limit / Target** (rule of thumb): Needed when the wire is longer than one tenth of the electrical length of the edge (rise time divided by delay per length). Example: a 1 ns edge in PVC insulation is 6.8 in (173 mm) long, so the limit is 0.68 in (17 mm). Crosstalk is a problem in cables over 2 m (6.6 ft) and can be one from 6 in (150 mm).
- **Conditions**: Twisting cancels fields at a distance. It lowers DM radiation, pickup and crosstalk.
- **Exceptions / Trade-offs**: Pairs with equal twist rates still couple. Twisting does not cure CM noise (EMC-10).
- **How to Check**: The cable drawing shows the pairs and twist rates. The pinout puts each pair on neighboring pins.

<!-- rule: EMC-13 -->
### One Connector per External Device
- **Action**: Run all signals to one external device through the same connector and the same cable.
- **Conditions**: Signals split over two cables to the same device can create CM voltage and turn the cables into antennas.
- **Exceptions / Trade-offs**: All connectors on one board edge lower the risk further: [placement-and-floorplanning.md](./placement-and-floorplanning.md). If a second cable is unavoidable, CM filters, ferrites around the cable and shielded cables reduce the effect.
- **How to Check**: On the wiring diagram each external device has one cable, or a noted reason and measure.

<!-- rule: EMC-14 -->
### What Must Stay Away From Connectors and I/O Lines
- **Action**: Keep high-speed, RF and fast-edged signals and their driver ICs away from connectors that do not carry them. Do not route such signals under the parts or traces of lines that enter or leave the board. Keep quiet traces out of the connector area as well.
- **Conditions**: Harmonics couple into the connector or I/O line and reach the cable.
- **Exceptions / Trade-offs**: A fast signal that must leave the board goes there as a controlled-impedance stripline, microstrip or coplanar waveguide, its source away from the connector. If a crossing under an I/O line is unavoidable, put a ground plane between the two layers.
- **How to Check**: Highlight fast nets around each connector and under its I/O traces and filter parts, on all layers. Only nets of this connector appear, or one that crosses below a ground plane for a recorded reason. No clock source, oscillator or fast driver sits there.

<!-- rule: EMC-15 -->
### Series Resistor and Capacitor at Microcontroller Pins
- **Action**: For low emissions provide a series resistor position on each simple digital microcontroller I/O as close as possible to the pin over device ground. Allow a capacitor position to that ground for slow edges. Prefer the resistor if space is tight. Follow EMC-16 for omissions and fitting.
- **Limit / Target** (rule of thumb): See the table. The capacitor is allowed only if the signal needs no edge faster than 100 ns.
- **Conditions**: The values suit unshielded, mostly two-layer CMOS microcontroller boards with strict noise targets. They mute clock noise on every pin and do not match a line.
- **Exceptions / Trade-offs**:
  - Never on the crystal (oscillator) pins; the crystal's load capacitors stay: [placement-and-floorplanning.md](./placement-and-floorplanning.md). Reset and interrupt pins must still work.
  - A higher resistance that the design needs is fine; it helps outputs, usually not inputs.
  - On a line that is long for its edge the matching value comes first, also if lower. A parallel-terminated line gets no resistor at the driver: [transmission-lines-and-terminations.md](./transmission-lines-and-terminations.md).
  - Not for external memory buses, though the source wants fast parallel ports filtered before the remaining I/O pins, because of their edges. Default there: at most a series resistor, chosen by the file linked above.
- **How to Check**: Check positions against EMC-16 and fitted values and capacitor sides against the table. Record deviations.

| Pin | Resistor | Capacitor to microcontroller ground |
| :--- | :--- | :--- |
| Output, or both directions | 50 to 100 Ω | 1000 pF on the receiver side of the resistor. On the pin side it acts as a short when the pin switches |
| Input only | 35 to 50 Ω | 1000 pF on the microcontroller side of the resistor |

<!-- rule: EMC-16 -->
### Which Lines Get a Filter
- **Action**: On the first prototype provide filter positions for lines leaving the board or enclosure and all microcontroller board I/O, even slow pins, subject to exclusions below. Fit trial parts in EMC-03 order. Remove one at a time during emissions tests. Fit production filters only for demonstrated need and beads only for measured improvement.
- **Limit / Target** (rule of thumb): If space is tight, drop positions from the bottom of this list. (1) Lines leaving the enclosure, (2) lines to other boards inside, (3) on-board lines driving high-impedance loads such as CMOS inputs, (4) fast parallel port pins, (5) remaining I/O.
- **Conditions**: Allow one to two hours in the test chamber. Unused series positions get 0 Ω, capacitor positions stay empty.
- **Exceptions / Trade-offs**:
  - Prototype positions reconcile conflicting advice to filter every line or require evidence first. Misplaced beads can worsen emissions. Respect EMC-15 oscillator and bus exclusions.
  - Parts at a connector may also serve against ESD (EMC-18, EMC-24): an emission test alone does not justify removing them.
  - RF and antenna lines get no EMI filter parts besides their matching network. If a finger or an arc can reach the connector, they still need the ESD part of EMC-24, with the lowest capacitance. At edges of 1 ns or faster a 0 Ω part is not always a short: check it, in a small package. Both: [impedance-control.md](./impedance-control.md).
  - Nets of about 1 Gb/s or more, or with edges under 0.3 ns, get no capacitor position on a branch: [transmission-lines-and-terminations.md](./transmission-lines-and-terminations.md). Both halves of a pair get the same parts at the same place: [crosstalk-differential-and-routing.md](./crosstalk-differential-and-routing.md).
- **How to Check**: Check prototype omissions against priorities and exceptions. Justify each production filter by calculation, measurement, lab recommendation or documented ESD need. For every bead also confirm improvement by measuring with and without it (EMC-22, PDN-25).

<!-- rule: EMC-17 -->
### I/O Filters at the Board Edge
- **Action**: Place entry and exit filters as close as possible to the board edge where the line enters or leaves. Separate filtered and unfiltered sections and cables.
- **Conditions**: Filtering mid-board lets inputs couple noise into other nets and outputs pick up noise again.
- **Exceptions / Trade-offs**: Keep the EMC-15 network at the microcontroller. The free strip for machines and the distance of ceramic capacitors from edges still apply: [placement-and-floorplanning.md](./placement-and-floorplanning.md), [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md).
- **How to Check**: Keep the highlighted connector-to-filter segment in the connector area without unrelated nets beside, over or under it. Allow only unavoidable crossings underneath with an intervening ground plane and recorded reason (EMC-14).

<!-- rule: EMC-18 -->
### Chassis Ground Area for Connector Capacitors
- **Action**: Bond large ground areas around the connector on both board sides to the metal enclosure with screws. Mount capacitors justified under EMC-16 for cable noise or ESD directly there. Use surface-mount parts. Avoid narrow returns and edge strips. For signal-only filters follow EMC-19.
- **Limit / Target** (rule of thumb): Below 1000 pF, typically 470 pF, for low impedance at 50 to 500 MHz. Copper length/width ≤3 from relief to bond. At least two screws.
- **Conditions**: One source filters every wire. Default to EMC-16 for fitting and this rule for placement. The signal must tolerate the capacitance (EMC-20). Exclude RF and the fastest EMC-16 nets. Stitch both sides with a row of vias beside them. Keep screws inside. Use thermal relief with several short spokes ([thermal-management.md](./thermal-management.md)).
- **Exceptions / Trade-offs**:
  - Whether this area also joins the board ground plane follows from the chassis bond chosen in [grounding-and-return-paths.md](./grounding-and-return-paths.md).
  - Never fit such capacitors on mains lines; only EMC-23 applies there. On an isolated interface they connect the isolated circuit to the chassis for AC. That is forbidden if the other side of the barrier is bonded to the same chassis, see CLR-08 in [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
  - The area is at chassis potential. Spacing to hazardous voltages and the copper pullback at the board edge are in that file.
  - Ceramic capacitors crack where the board bends. Keep them away from screws, breakaway tabs and scored edges: distances and bend-tolerant types are in [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md), the part-free zone around a screw in [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **How to Check**: Check EMC-16 production evidence, copper length/width ≤3 from relief to screw, and screw, tab and score clearances. Exclude mains and circuits isolated from another circuit bonded to this chassis.

<!-- rule: EMC-19 -->
### Where Suppression Parts Connect: Chassis or Board Ground
- **Action**: Connect parts that divert ESD or cable noise to chassis ground at the connector. Connect the capacitors of a low-pass filter that passes a signal to the reference plane of the board.
- **Conditions**: The first group keeps the current out of the board. The second needs the lowest inductance to the signal's reference.
- **Exceptions / Trade-offs**:
  - The sources disagree: connector capacitors on chassis ground, or filter capacitors on the board plane. The table separates them by job. If one capacitor at a metal enclosure does both, use chassis ground.
  - A ground plane bonded to the chassis with screws at the connector meets both conditions. See [grounding-and-return-paths.md](./grounding-and-return-paths.md).
  - No part in this table may connect the two sides of an isolation barrier, also not through the chassis (CLR-08 in [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md)).
- **How to Check**: List each part with the net on its ground side and compare with the table. For an isolated circuit also list the circuits bonded to that chassis. The mains side, or both sides of a barrier, on one chassis is a failure.

| Part | With a metal chassis | Without one |
| :--- | :--- | :--- |
| ESD diode, TVS diode, other ESD part | Chassis ground at the connector | No source gives a rule. Follow the TVS datasheet and vendor layout notes |
| Capacitor from an external wire, against cable noise and ESD | Chassis ground area (EMC-18) | As above |
| Capacitor in a low-pass filter that passes a signal | Board reference plane | Board reference plane |
| Shield can on the board | Board ground plane (EMC-32) | Board ground plane |
| Cable shield | Chassis, where the cable enters. Coaxial signal line: board ground plane. See EMC-31 | Logic ground (EMC-31) |

<!-- rule: EMC-20 -->
### Topology and Passband of an EMI Filter
- **Action**: Choose the first element of a low-pass filter by the source impedance, and the passband by the signal frequency. Read insertion loss from the data sheet curve.
- **Limit / Target** (rule of thumb): Source below 100 Ω (low) starts with a series inductor. Above 100 Ω (high) start with a shunt capacitor. Keep loss low through at least 5 times signal frequency (25 MHz for 5 MHz).
- **Conditions**: Insertion loss should be high at the noise frequency. Signal frequency is the repetition rate of a clock or of the fastest data pattern. Five times that limits distortion but does not guarantee an edge. If the receiver needs a rise time, the passband also reaches 0.35 / that rise time: [critical-length-reflections-and-noise.md](./critical-length-reflections-and-noise.md).
- **Exceptions / Trade-offs**: If the noise lies within this passband, a filter also damages the signal. Reduce the noise at its source instead (EMC-02).
- **How to Check**: Record both impedances. No load threshold or source rule at exactly 100 Ω is given. Require documented high/low classification from the interface or filter design in these cases or leave topology unverified. Compare with the table. Mark passband and noise frequency separately on the loss curve.

| Filter | Order | Input | Output |
| :--- | :--- | :--- | :--- |
| Shunt-series | C, L | High impedance | Low impedance |
| Series-shunt | L, C | Low impedance | High impedance |
| Pi | C, L, C | High impedance | High impedance |
| T | L, C, L | Low impedance | Low impedance |

<!-- rule: EMC-21 -->
### Feedthrough Capacitors at a Shield Boundary
- **Action**: Where EMC-16 warrants filtering, place the filter exactly at the shield crossing. For critical fast signals leaving a shielded enclosure use wall feedthrough capacitors or connectors incorporating them. At PCB shield boundaries use surface-mount three-terminal capacitors. Respect EMC-16 exclusions.
- **Conditions**: These parts have very low inductance to ground.
- **Exceptions / Trade-offs**: The capacitance must fit the passband of EMC-20. A feedthrough part ties the line to the shield for AC, so the barrier condition of EMC-19 applies.
- **How to Check**: Overlay the shield outline on routing. Verify placement at the boundary and ground pads connected to shield ground. Check EMC-16 evidence for each production filter.

<!-- rule: EMC-22 -->
### Choosing Ferrite Beads and Inductors From the Curve
- **Action**: Choose a signal bead from its impedance curve, not from "120 Ω at 100 MHz". It should be mainly resistive from about the fifth harmonic of the signal upward and at the noise frequency. Prefer a bead made for your interface, such as USB.
- **Limit / Target** (rule of thumb): Resistive region starts at about 5 times the signal frequency: about 5 MHz for a 1 MHz signal.
- **Conditions**: The resistive range also starts no lower than the rise time limit of EMC-20. A bead rings with parallel capacitance in its inductive range, turns noise into heat in its resistive range, and is capacitive above. Example curve: resistive from about 180 to 500 MHz, peak about 2,500 Ω near 280 MHz (read from chart). By the limit above this bead suits signals of about 36 MHz. The source accepts up to 100 MHz, but the third harmonic of such a signal lies near the peak.
- **Exceptions / Trade-offs**: A bead that is resistive too low removes needed harmonics and distorts the signal. An inductor has high impedance only in a narrow range at its self-resonance; above it, parallel capacitance takes over. Beads in supplies, DC current, damping: [power-integrity-and-pdn.md](./power-integrity-and-pdn.md).
- **How to Check**: Mark the noise frequency and the end of the passband of EMC-20 on the curve. The resistive region starts at about the end of the passband, not clearly below it, and includes the noise frequency. Test the circuit with and without the bead.

<!-- rule: EMC-23 -->
### Class X and Class Y Capacitors in an AC Input Filter
- **Action**: Require safety certification by a recognized body for AC input filter capacitors. Require Class X between line and neutral and Class Y from any mains conductor to protective earth. Separately check CLR-07 and CLR-08. Their capacitor exception covers only line to protective earth.
- **Limit / Target** (standard value): Take subtype, voltage rating, permitted capacitance and spacing from the applicable product safety standard.
- **Conditions**: Class X is made to fail short, so that a fuse or breaker opens. Class Y is made to fail open, so that a failure causes no ground fault and no shock.
- **Exceptions / Trade-offs**: Never connect mains directly to the isolated side through a capacitor ([clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md)).
- **How to Check**: Trace every AC input filter capacitor. Verify each crossing and certificate on file. For Class X check the upstream fuse or breaker. Check Class Y even for neutral to protective earth. This crossing falls outside the exception.

<!-- rule: EMC-24 -->
### Which Lines Need ESD Protection, and Where
- **Action**: Provide ESD protection for every conductive part that a user can touch or that a discharge can reach by an arc, recessed connector pins included. Place the parts right at the connector.
- **Limit / Target** (typical values): A discharge can be 10,000 V for 5 ns and easily jumps to a recessed pin. Many ICs withstand no more than 5 kV. Some medical standards require 15 kV.
- **Conditions**: At the connector the part protects in both directions. Take level, current and timing from the product standard. If none applies, IEC 61000-4-2 helps to choose a level.
- **Exceptions / Trade-offs**: Do not rely only on the protection inside the ICs. Thin-film and thick-film SMT resistors can also be damaged below 5 kV: they go open or drift, sometimes later. A foil resistor is less sensitive. Trace lengths, via counts and routing order at the part come from the TVS datasheet and vendor layout notes. On fast lines let the trace run through the pad of the part, without a branch: [transmission-lines-and-terminations.md](./transmission-lines-and-terminations.md).
- **How to Check**: On the 3D model mark all contacts, connector pins, buttons and openings a finger or an arc can reach. Each net behind them has a part at its connector, or a written reason.

<!-- rule: EMC-25 -->
### Read ESD Levels Together With Their Model
- **Action**: State each ESD level with its test model, and compare only levels of one model. Plan for charged components and tools, not only people.
- **Limit / Target** (standard values, or as classified; confirm against the current standard revision): See the table.
- **Conditions**: Common levels of accelerated tests. For the finished product see EMC-24.
- **Exceptions / Trade-offs**: In a 2002 study, 99.9 percent of documented ESD damage came from charged devices and 0.1 percent from human contact. That is no reason to omit protection. Ground the work surface and the soldering iron.
- **How to Check**: Each ESD figure in the specification names model, voltage and standard. A human-body figure is never used to answer a charged-device requirement.

| Model | Standard | Standard and long life | Automotive |
| :--- | :--- | :--- | :--- |
| Human body: a charged person touches the part | ANSI/ESDA/JEDEC JS-001 | ±2,000 V | ±2,000 V |
| Charged device: the part itself discharges | JESD22-C101 | ±500 V | ±750 V corner pins, ±500 V others |
| Machine: a moving machine discharges | JESD22-A115 | ±200 V, optional | ±200 V |

<!-- rule: EMC-26 -->
### Choosing the Overvoltage Part
- **Action**: Choose by the event's length and energy and by the capacitance the line tolerates. Prefer surface-mount packages.
- **Limit / Target** (typical values): See the table.
- **Conditions**: Low package inductance gives fast response. Fast and sensitive analog lines need the lowest capacitance, against loading and coupled noise.
- **Exceptions / Trade-offs**: The sources give no lightning or mains surge ratings for these parts. Use datasheets and the product's surge standard, usually IEC 61000-4-5 (not named in the sources: confirm). Ground-to-chassis connection for large surges: [grounding-and-return-paths.md](./grounding-and-return-paths.md). No such part may bridge an isolation barrier.
- **How to Check**: Compare the longest event, its level and the line's capacitance budget with the data sheet.

| Part | Use | Limits |
| :--- | :--- | :--- |
| TVS diode | Clamps short spikes, response down to 50 ps | Normal types up to several hundred volts, ESD types up to 15 kV. Spikes longer than a few microseconds can destroy it |
| Polymer ESD part | Fast or sensitive lines, low capacitance | - |
| Steering diode array (ESD diodes with a TVS or Zener diode) | Diverts transients from sensitive parts, all in one IC | - |
| Gas discharge tube | Large energy, more consistent than a spark gap | - |
| Spark gap in the copper | Supplement only (EMC-27) | Leaves a few hundred volts |

<!-- rule: EMC-27 -->
### Spark Gap in the Copper
- **Action**: Use a spark gap only in addition to other protection, mainly to stop arcs across the other protective parts. Form it by opening the solder mask over a small area of ground copper directly opposite each pin to be protected. With a metal chassis use chassis ground (EMC-19). A gas discharge tube is more consistent.
- **Limit / Target** (typical value): It lowers the voltage only to a few hundred volts, which can still damage the board.
- **Conditions**: Low-voltage signal connectors. The sources give no gap size.
- **Exceptions / Trade-offs**: Behavior varies with the state of the board, with humidity and with wear from earlier sparks. A spark gap is a clearance made small on purpose. Never put one on a mains or other hazardous circuit, or between the two sides of an isolation barrier, see [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **How to Check**: Each line with a spark gap also has an ESD or surge part. No spark gap is on a hazardous net or between nets isolated from each other.

<!-- rule: EMC-28 -->
### Clamp Switched Inductive Loads
- **Action**: Provide a flyback diode wherever the current through a motor or another large inductive load is switched, also with an H-bridge. Switching a transformer causes the same spike. The sources give no circuit for it: follow its driver's datasheet. Protect drivers of strongly piezoelectric loads too.
- **Limit / Target** (physical limit): V = −L × di/dt, with inductor voltage V, inductance L and rate of current change di/dt. Example: 1 mH switched from 1 A to zero in 1 µs gives 1,000 V.
- **Conditions**: Wires are inductors too. A mechanical impact on a piezoelectric part creates a spike.
- **Exceptions / Trade-offs**: Diode position, rating and layout: motor driver datasheet.
- **How to Check**: Each switched load with a coil, a motor or a long cable has a clamp, a transformer the one in its driver's datasheet. Measure the turn-off voltage at the switch against its rating.

<!-- rule: EMC-29 -->
### Metal Enclosure as a Closed Cage
- **Action**: Reduce noise on the board first, then close the enclosure: bond all metal surfaces well to each other and let few wires through. Prefer metal to plastic where possible, above all if emission limits are strict.
- **Conditions**: The field through the metal itself never matters for emissions; cables, holes and slots leak. Keep the RF current path from each connector and seam to the ground reference unbroken. In a card cage the six sides are the cage walls, module face plates, backplane planes, and screens at top and bottom. Metal card guides can also shield board edges.
- **Exceptions / Trade-offs**:
  - A cage needs no earth wire to contain EMI, but the protective earth required for safety stays. Earth and the bond of board ground: [grounding-and-return-paths.md](./grounding-and-return-paths.md).
  - With plastic, strict limits, as for medical devices, are extremely difficult to pass. Next best is a metal chassis inside.
- **How to Check**: On the mechanical drawing, each joint between metal parts has a defined metal-to-metal contact, and each wire through the wall a filter, shield or noted reason.

<!-- rule: EMC-30 -->
### Holes, Slots and Seams in a Shield
- **Action**: Use many small round holes for ventilation, no cooling slots. Close seams with positive contact, for example dimples or interlocking fingers, front panel included. Judge each opening by its longest dimension.
- **Limit / Target** (rule of thumb): Longest dimension below λ/10 at the highest frequency to be blocked and at most 4 in (101.6 mm). In air λ/10 is 100 mm at 300 MHz, 30 mm (1.2 in) at 1 GHz, 10 mm (0.4 in) at 3 GHz and 5 mm (0.2 in) at 6 GHz.
- **Conditions**: Enclosures and shield cans alike. A long thin gap is a slot antenna, a very effective radiator.
- **Exceptions / Trade-offs**: One source permits equality at λ/10 for holes, another requires smaller openings. Default to the stricter rule and apply the 4 in slot cap too, for every opening. Perforations restore airflow ([thermal-management.md](./thermal-management.md)). Near hazardous voltage follow [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **How to Check**: Take the highest frequency to be blocked from the emission limit or the signal bandwidth. Compare the longest opening, and at seams the distance between contact points, with both limits.

<!-- rule: EMC-31 -->
### Cable Shield Connection
- **Action**: Connect the shield of a cable to the metal enclosure where the cable enters it, around the full circumference of the connector housing (360 degrees). Do not lead it to the ground plane of the board, except on a coaxial signal line (default, see below). Do the same at each metal enclosure the cable enters.
- **Conditions**: The shield continues the enclosure and must join it without a gap. Without a metal enclosure or chassis, connect the shield to logic ground.
- **Exceptions / Trade-offs**:
  - The shield of a coaxial line is also the return conductor of its signal. The sources do not say where its shell connects, and one says without exception that a cable shield never joins the board's ground plane. Default: join the shell to that plane right at the connector, by short, wide copper and vias; to the enclosure as well only where the bond chosen in [grounding-and-return-paths.md](./grounding-and-return-paths.md) allows a direct connection, otherwise keep it clear. The barrier condition below still applies.
  - A chassis that is bonded to the ground plane does no harm.
  - One source chooses one or both grounded ends by the field, electric or magnetic. No other supports it, and it does not fit a shield that continues the enclosure: ignore it. Default: both ends, where there is an enclosure; one only if the interface design guide or a safety requirement asks for it.
  - On an isolated interface the shield must not carry the ground of one side to a chassis bonded to the other side (CLR-08 in [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md)).
  - Many cables sold as shielded are poor, also HDMI and USB types. Prefer ready-made to hand-built ones.
- **How to Check**: On a sample, the shell touches the enclosure all around, not through a wire or board trace; an open end has a noted reason. A coaxial signal shell joins the board ground plane instead, the enclosure only if the ground diagram shows that bond. For each isolated port, list every ground the shield touches at both ends: grounds from both sides of a barrier are a failure.

<!-- rule: EMC-32 -->
### Shield Cans on the Board
- **Action**: Put a shield can over an area that radiates or that is very sensitive, and connect it to the ground plane of the board. Prefer a two-part can, with soldered clips and a removable lid, also in a finished design.
- **Limit / Target** (rule of thumb): The sources call clip spacing very important but give no number. Default: keep the open gap between clips within the limit of EMC-30.
- **Conditions**: On a budget, fit the circuit to a stock size. RF circuits with several compartments need a custom can.
- **Exceptions / Trade-offs**: Clips cost a little more, but a can soldered all around makes inspection, measurement and repair very difficult. If the can must also carry heat into the board, it needs a soldered connection, see [thermal-management.md](./thermal-management.md). The can is grounded metal: keep it on one side of an isolation barrier, and at the clearance to hardware given in [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **How to Check**: The can has a land pattern on the ground net around its perimeter. Compare the largest gap between clips with the limit above. Mark the lines that cross the outline (EMC-21).

<!-- rule: EMC-33 -->
### Blind Vias in a Shielded Region
- **Action**: If RF circuits must be shielded from other circuits on the same board, use blind vias inside the shielded region instead of through vias.
- **Conditions**: A through via lets RF fields escape from the region.
- **Exceptions / Trade-offs**: Keep signal vias out of RF lines. An unavoidable one, blind or through, is designed as part of the line: [impedance-control.md](./impedance-control.md). Blind vias add cost. Whether they pay off, and their aspect ratio, are in [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).
- **How to Check**: Inside the shield outline no RF net has a through via, or a reason is noted.

<!-- rule: EMC-34 -->
### High-Speed Traces Away From the Board Edge
- **Action**: Keep fast and RF traces (microstrip, stripline, coplanar) and other noisy traces away from the board edge.
- **Limit / Target** (rule of thumb): About 400 mil (10 mm) from the edge for any section that runs parallel to it.
- **Conditions**: Fields escape more easily along the edge. Traces that cross the area to a connector or antenna at the edge are not meant.
- **Exceptions / Trade-offs**: On a small board, give the edge to slow and quiet nets first, and keep the plane under every fast trace. A quiet supply trace may follow the edge, see [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md). The pullback of copper from the edge is a separate, mechanical limit in [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **How to Check**: Draw a 400 mil frame inside the outline. Fast nets with parallel sections in it have a recorded reason.

<!-- rule: EMC-35 -->
### Stitching and ESD Ring at the Board Edge
- **Action**: Join the ground planes with vias along the board edge too, as a cage around the inner layers. Where ESD can reach the edge, consider a ring of ground copper around the board that keeps the charge off critical circuits.
- **Limit / Target** (rule of thumb): No source gives a pitch for edge vias. Default, from the limit for a via fence between traces: at most λ/20, λ in the board material at the highest frequency of concern. In FR-4: 25 mm (1 in) at 300 MHz, 7.5 mm (0.30 in) at 1 GHz, 2.5 mm (0.1 in) at 3 GHz.
- **Conditions**: Edge vias: boards with two or more ground planes. A ground plane between a sensitive and a noisy trace also shields one from the other.
- **Exceptions / Trade-offs**:
  - The sources give no ring width and disagree on its connection: a picture in one joins the band at the edge to several ground layers by vias, another sends all ESD parts to chassis ground. Default: chassis ground if there is a metal chassis (EMC-19), otherwise the ground planes, through the edge vias.
  - On chassis ground, the ring meets ground planes or edge vias only where the bond chosen in [grounding-and-return-paths.md](./grounding-and-return-paths.md) allows it; otherwise it stays clear of them. Its spacing to hazardous voltages is CLR-04 in [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
  - Ring and vias stop at an isolation barrier: they must not run around the gap or join planes of both sides. CLR-07 and the copper pullback from the edge are in the same file. Both stay out of plane-free antenna areas: [placement-and-floorplanning.md](./placement-and-floorplanning.md).
  - Stitching inside the board: [grounding-and-return-paths.md](./grounding-and-return-paths.md).
- **How to Check**: Split the perimeter at barriers and plane-free antenna areas. Stop ring and vias there. Check stitching presence on each remaining run of overlapping grounds. Measure along each run between consecutive via centers, including last to first only for a closed run. No endpoint distance is given. Without a pair leave pitch unverified. Check ring bonds against the ground diagram.

<!-- rule: EMC-36 -->
### EMC Requirements and Early Tests
- **Action**: Design for emission limits even without a transmitter. Ask a lab at the outset which rules apply per country of sale. Prescan the first engineering samples.
- **Limit / Target** (standard value): US FCC Part 15 (Title 47 CFR) also limits unintentional emissions. Use current limits the lab confirms for the product and market. CISPR 32 is an unverified candidate.
- **Conditions**: Test with the real enclosure and cables, all electronics on, in the worst mode: transmitter at full output, highest current.
- **Exceptions / Trade-offs**: Some labs report about 50 percent first-time failures. Early fixes cost far less. Many countries require certified reports before sale. Some large retailers also require proof.
- **How to Check**: Check the lab's rules list. Plans cover scheduling only. By freeze require a dated pre-freeze report identifying sample, actual enclosure and cables, all electronics on in worst-case mode and results (review default). A missing report leaves completion unverified unless a missed deadline is proven.

<!-- rule: EMC-37 -->
### Front Panel Board as Part of the Shield
- **Action**: Where a two-layer display or keypad board closes a metal enclosure, interleave two separate grids with signals. Connect the noise return grid to the controller ground plane and the shield grid to the enclosure.
- **Limit / Target** (rule of thumb): Bond the shield grid at each corner and at intervals ≤2 in (50.8 mm) along edges, closer where EMC-30 requires.
- **Conditions**: Two-layer panel board, lines on one side at 90 degrees to the other. Put a via at every crossing within a grid. Connect the return grid to the controller board through something heavy, such as soldered metal brackets (EMC-10).
- **Exceptions / Trade-offs**: The two grids do not join on the panel. On ordinary boards do not split ground this way, see [grounding-and-return-paths.md](./grounding-and-return-paths.md).
- **How to Check**: The netlist shows two nets, not connected on the panel. Each crossing of one net has a via. Measure the distance between enclosure contacts.

## Common Pitfalls, Myths & Trade-offs

<!-- rule: EMC-38 -->
### A Static Pin Is Not Quiet
- **Action**: Do not exempt lines from EMC-14, EMC-16 and EMC-17 because they never switch. Every microcontroller pin is a possible noise source, static outputs, inputs and supply pins included.
- **Conditions**: Outputs share supply and ground pins with the clocked circuits in the IC, so clock noise appears on them as small glitches.
- **Exceptions / Trade-offs**: EMC-03 and EMC-16 still rank the lines for filter parts.
- **How to Check**: The filter list has a decision for each static line to a connector, such as enable and status.

<!-- rule: EMC-39 -->
### Edge Plating Against Trace Fields
- **Action**: Do not plate the edges of a board or backplane just to stop signal fields from leaking out of its sides.
- **Conditions**: The field of a trace over a plane stays very close to the trace.
- **Exceptions / Trade-offs**: EMC-34 and EMC-07 deal with other cases: a trace at the edge, cured by distance, and plane noise at the edge, cured by a quiet PDN.
- **How to Check**: If the fabrication drawing asks for edge plating, it names another purpose, or a test with and without it is on file.

<!-- rule: EMC-40 -->
### A Working Board Does Not Prove EMC
- **Action**: Do not take a passed functional test as proof of EMC. After a layout change for signal quality, check PDN and EMC again; after a PDN change, signals and EMC. Review the EMC effect of every enclosure change, material included.
- **Conditions**: A long, fast clock with poor termination can work and still ring, which shows in the test. A cheaper enclosure can lose its shielding.
- **Exceptions / Trade-offs**: EMC matters on prototypes too: a noisy board can block its own Wi-Fi, GPS or Bluetooth radio.
- **How to Check**: The change log has an EMC entry for each change to layout, PDN, cable or enclosure: "no effect" with a reason, or a new measurement. Compare radio reception with the other circuits active and idle.

## Related Topics

- [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md)
- [grounding-and-return-paths.md](./grounding-and-return-paths.md)
- [power-integrity-and-pdn.md](./power-integrity-and-pdn.md)
- [decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md)
- [transmission-lines-and-terminations.md](./transmission-lines-and-terminations.md)
- [critical-length-reflections-and-noise.md](./critical-length-reflections-and-noise.md)
- [impedance-control.md](./impedance-control.md)
- [crosstalk-differential-and-routing.md](./crosstalk-differential-and-routing.md)
- [placement-and-floorplanning.md](./placement-and-floorplanning.md)
- [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md)
- [thermal-management.md](./thermal-management.md)
- [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md)
- [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md)
- [connectors-press-fit-and-hardware.md](./connectors-press-fit-and-hardware.md)
- [design-reviews-and-checklists.md](./design-reviews-and-checklists.md)

## Not Covered Here

Not covered by the sources:
- Ethernet PHY, magnetics, RJ45 and PoE layout. Use the PHY vendor's guide, magnetics datasheet and IEEE 802.3.
- ESD/TVS layout: connector, part and IC order, ground vias, trace length, return without chassis. Use TVS datasheet and vendor notes.
- Surge and lightning parts (MOV, gas discharge tube): ratings, layout. Use IEC 61000-4-5 (confirm, EMC-26) and part datasheets.
- Common-mode chokes. Use the choke datasheet and interface design guide.
- Motors and inductive loads beyond the flyback diode. Use the motor driver datasheet's layout section.
- Emission limits. Confirm applicable standards with the lab, including whether FCC Part 15 or CISPR 32 applies.
- Immunity test standards and severity levels (IEC 61000-4-3, IEC 61000-4-4, IEC 61000-4-6; ISO 11452 for automotive), field/injection thresholds, and quantitative RF-rectification/EFT input filtering rules. Use product EMC immunity standards, IC/op-amp datasheets (EMI-hardened input specs), and vendor EMC immunity layout guides.
- Pitch of stitching vias, except EMC-35.
- Distances from connectors, reset lines and I/O traces to noisy nets.
- Class X and Y subtypes and ratings. Use the product safety standard.

## Quick Review Checklist

- [ ] Every net with fast edges has a small loop. (EMC-03, EMC-04)
- [ ] Traces above the wavelength limit have a continuous return and do not ring. (EMC-05, EMC-06)
- [ ] Each external wire tied to a rail has rail ripple within its limit. (EMC-07)
- [ ] Oscillator, reset, interrupt and branch inputs have small loops and a ground free of switching loads. (EMC-08)
- [ ] No input floats unless its data sheet allows it. Switch lines have a pull resistor. (EMC-09)
- [ ] Each connector and isolated group meets its strictest return ratio. Count signals only and round returns up. Record missing ground adjacency for signals and power separately. Each ground pin has its own short via or ground copper. (EMC-10, EMC-11)
- [ ] Above the length limit, differential pairs and fast signals with their grounds are twisted, on neighboring pins. (EMC-12)
- [ ] Keep unrelated fast nets clear of connectors, filters and I/O traces. Exclude all unrelated nets along connector-to-filter segments. Allow only unavoidable crossings underneath with an intervening ground plane and recorded reason. (EMC-14, EMC-17)
- [ ] Fitted EMC-15 series resistors sit by microcontroller pins. Verify values and capacitor side by pin type. Allow capacitors only when no edge faster than 100 ns is needed. Only oscillator parts on crystal pins. (EMC-15)
- [ ] Prototype positions cover off-board lines and all microcontroller board I/O subject to exclusions and space priorities. Fastest nets have no branch capacitor position. Production filters have evidence. Measurements with and without each bead confirm improvement. (EMC-16)
- [ ] Entry and exit filters sit near the board edge within mechanical limits. Keep the EMC-15 network at the microcontroller. (EMC-17)
- [ ] In metal enclosures, permitted connector capacitors diverting cable noise or ESD use a stitched two-sided chassis area, ≥2 screws and copper length/width ≤3 from relief to screw. Check screw, tab and score clearances. Exclude mains, RF, the fastest nets and forbidden isolation bonds. Use EMC-19 for signal-only filters. (EMC-18)
- [ ] The ground side of each ESD part and filter capacitor agrees with the table. (EMC-19)
- [ ] No capacitor, ESD part, spark gap, shield, ring or bracket connects two sides of an isolation barrier, not even through the chassis. Check the certified Class Y line-to-protective-earth exception separately (EMC-23). (EMC-10, EMC-18, EMC-19, EMC-21, EMC-26, EMC-27, EMC-31, EMC-32, EMC-35)
- [ ] Verify topology against both impedances. Document the load classification and, at exactly 100 Ω, the source classification. Missing classifications leave topology unverified. (EMC-20)
- [ ] Filters pass ≥5× signal frequency and 0.35 / receiver's slowest accepted rise time, if any. Beads turn resistive near that limit and stay resistive at the noise frequency. (EMC-20, EMC-22)
- [ ] Check AC input filter capacitors for certified Class X between line and neutral behind a fuse or breaker, or certified Class Y from any mains conductor to protective earth. Check crossings separately under CLR-07 and CLR-08. Only line to protective earth qualifies for the capacitor exception. (EMC-23)
- [ ] Every contact a finger or arc can reach has ESD protection at the connector, or a reason. (EMC-24)
- [ ] Each ESD figure names model and standard. Each overvoltage part fits the event's length and energy and the line's capacitance. (EMC-25, EMC-26)
- [ ] No spark gap is the only protection of a line or sits on a hazardous circuit. (EMC-27)
- [ ] Every switched inductive load has a clamp, a transformer as its driver's datasheet shows. (EMC-28)
- [ ] Enclosure parts are bonded together; each wire through the wall has a filter, shield or reason. (EMC-29)
- [ ] Each opening and seam interval is <λ/10 at the highest frequency blocked and ≤4 in (101.6 mm). (EMC-30)
- [ ] Each cable shield joins the enclosure 360° at the connector, or logic ground without a metal enclosure/chassis; one end is open only if the interface guide or safety (isolation barrier) requires it. Coaxial signal shells join the board ground plane, and the enclosure only if the chassis bond allows. (EMC-31)
- [ ] Shield cans connect to the board ground plane, with a removable lid unless they carry heat. List lines crossing their outline. Place selected filters at the shield boundary with ground pads on shield ground. Verify EMC-16 production evidence. (EMC-32, EMC-21)
- [ ] Fast traces parallel to the board edge keep about 400 mil (10 mm) away, or have a recorded reason. (EMC-34)
- [ ] On each eligible edge run stitch at ≤λ/20 (FR-4, 7.5 mm at 1 GHz). Stop vias, pitch checks and ring at barriers and plane-free antenna areas. Only planned ring bonds connect to board ground. (EMC-35)
- [ ] Two-layer display or keypad boards closing metal enclosures have separate return and shield grids. Bond the shield grid at every corner and at intervals ≤2 in (50.8 mm), closer where EMC-30 requires. (EMC-37)
- [ ] Lab rules are on file. Plans cover scheduling only. By freeze verify a dated pre-freeze report identifying sample, real enclosure and cables, all electronics on in worst-case mode and results. (EMC-36)
- [ ] Each change to layout, PDN, cable or enclosure was checked for EMC. (EMC-40)
