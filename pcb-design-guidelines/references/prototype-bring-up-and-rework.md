# Prototype Bring-Up, Board Changes and Rework

## When to Read This

- You are laying out a first prototype and want to find faults quickly: probe points, jumpers, indicator LEDs, current measurement, optional parts.
- You are about to apply power to a new board, or to probe it.
- You must cut a trace, add a jumper wire, solder by hand or replace a part.
- You want to know whether a person, an iron or a hot-gas nozzle can reach a part.

Where to start:
- First prototype, schematic stage: BRG-01, BRG-02, BRG-04, BRG-06 to BRG-14.
- Placement and layout: BRG-03, BRG-05, BRG-23, BRG-24, BRG-26 to BRG-28.
- The boards have arrived: BRG-15 to BRG-18, BRG-36.
- A change or repair: BRG-19 to BRG-22, BRG-25, BRG-28 to BRG-35.

Terms: bring-up = making a new board work for the first time. Isolation jumper = a jumper that cuts one circuit section off from another. It does not protect people. Isolation barrier = always the galvanic one that does, see [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md) (CLR-07). DNP = do not populate. Shorting flag = the small cap that connects two header pins. Spring ground = the short spring that replaces the ground lead of an oscilloscope probe. Site dressing = evening out the old solder on the pads before a new part goes on. Classes 1 to 3 are the IPC product classes, see [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md).

## Core Rules & Quantitative Guidelines

<!-- rule: BRG-01 -->
### Bring-Up Features Planned From the Start
- **Action**: Assume that the first prototype will not work. Put the features of the table into parts list, schematic and layout from the beginning, and print a meaningful name at each one.
- **Conditions**: They cost parts and area, but shorten the search for a fault. The bring-up board need not be the production board.
- **Exceptions / Trade-offs**: Once the design and its parts are proven, remove features to save cost or area, or keep them if they do no harm. Consider two board versions from the start: one for bring-up with test points, isolation jumpers and green solder mask, one for production. Mask colors: [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md).
- **How to Check**: Go through the table with the schematic. Each row is present, or a note says why this board does not need it.

| Feature | Rule |
| :--- | :--- |
| Sections that can be cut off in power or signal | BRG-07, BRG-08 |
| LEDs on rails and critical signals | BRG-09 |
| Test points for power, signals and their ground | BRG-02 to BRG-06 |
| Current measurement in the supply path | BRG-10 |
| Options for uncertain pins and parts | BRG-11 to BRG-13 |

<!-- rule: BRG-02 -->
### Test Points for a Person With a Probe
- **Action**: Write the test plan before the schematic is complete. Give every power rail and every important signal a test point, place an exposed ground pad or ground hole right beside it, and label both with real names.
- **Conditions**: A close ground keeps the ground lead short. That lowers stray inductance and stops the probe from acting as a loop antenna, and nobody has to scrape off solder mask to find ground. On rails, look for noise in step with circuit activity.
- **Exceptions / Trade-offs**:
  - Test points, open vias and ground pads are bare copper that people touch. At hazardous voltage and near an isolation barrier, distance and access come from [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md) (CLR-07, CLR-09), not from this rule. Leave out a point that cannot meet them. The ground beside a point belongs to the same side of the barrier as its signal.
  - If no test point fits, probe the exposed end of a nearby passive part on the same net, or a 0 Ω resistor added in series. On fast nets see BRG-12.
  - Add no branch to a fast or RF net for a test point. Pads for a production fixture have other sizes and grids. Both are in [dft-and-bringup.md](./dft-and-bringup.md).
- **How to Check**: In the schematic, each test point carries the expected voltage, current, frequency or waveform, and the way it will be probed. In the layout, each oscilloscope point has its ground beside it, on the same side of any barrier. "TP2" alone fails as a label, "TP2_QuietHI" passes, and the ground point is labeled too.

<!-- rule: BRG-03 -->
### Footprints for Probes and Clips
- **Action**: Design each test point for the probe that will be used. For an oscilloscope, use the two-hole footprint that holds a 10x probe with its spring ground.
- **Limit / Target** (rule of thumb): See the table. Hole sizes are drilled diameters.
- **Conditions**: The tip end of the probe body takes a matching spring for 2.5 mm (0.1 in) or 5 mm (0.2 in) diameter. Prefer the sturdier 5 mm type. Both stand freely with little RF pickup and can exceed 200 MHz.
- **Exceptions / Trade-offs**:
  - The pitches fit probes and are no voltage spacing, see BRG-02.
  - Leave enough distance between test points if several probes stand on the board at once.
  - The edge hole leaves only 30 mil (0.76 mm) from hole wall to board edge, less the annular ring. This is below the default copper pullback, so check it against the edge rule in [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md) and with the fab.
- **How to Check**: Verify drill, ring, pitch and edge distance. For a spring-ground probe only the signal needle and spring wire enter the plated holes. Check their actual sizes against finished holes. Try all probes and clips together on a 1:1 print, clear of tall parts and each other.

| Probe | Footprint |
| :--- | :--- |
| 10x probe with needle tip and spring ground | Two plated holes, 40 mil (1.0 mm) drill with 6 mil (0.15 mm) annular ring, 300 mil (7.6 mm) center to center: one signal, one ground |
| Same probe or 100 mil tip spacing | One signal then three grounds on 100 mil (2.54 mm) centers in one row. Same area. Default to the same drill and ring for all four |
| Clip-on grabber or 10x probe clip | Plated hole, 60 mil (1.5 mm) drill, center about 60 mil from the board edge. Holes farther in cannot be clipped. Example pitch of a signal and ground pair: 120 mil (3.0 mm) |
| Ground clip lead | Large exposed pad near the board edge, or a plated hole for a test pin or a soldered wire |
| Needle tip on a small via | Via near the lead being measured, with a ground via beside it. Keep both clear of IC pads and out from under the IC, where open vias can cause hidden shorts (BRG-05) |

<!-- rule: BRG-04 -->
### Probe Connection by Bandwidth
- **Action**: Compare signal bandwidth against probe and connection before choosing a test point. For highest bandwidth and least RF pickup, use a coaxial connector.
- **Conditions**: Common types are SMA (at the edge or through-hole) and U.FL. A coaxial connection picks up little from the board and avoids the distortion that the loop inductance of a probe tip causes.
- **Exceptions / Trade-offs**: The probe is also a load. One picofarad, typical of an active probe, is only about 160 Ω at 1 GHz; at low frequencies it does not matter. How to bring out a line without a branch, and what suits RF, is in [dft-and-bringup.md](./dft-and-bringup.md). The capacitance table is in [impedance-control.md](./impedance-control.md).
- **How to Check**: For each measured net the test plan lists signal bandwidth (from the rise time, see [critical-length-reflections-and-noise.md](./critical-length-reflections-and-noise.md)), highest signal frequency, probe, connection and their bandwidths. None is below the rise-time bandwidth; for an oscilloscope use at least three times the highest signal frequency (up to the third harmonic) and not below the rise-time bandwidth.

<!-- rule: BRG-05 -->
### Vias, Leads and Pads as Probe Points
- **Action**: On a first prototype leave vias on signals of interest free of solder mask, so that a sharp 10x probe tip can reach nets without a test point.
- **Conditions**: Test points on every net are not practical. Package leads and part pads serve as well. Bring-up needs access at the output and at the inputs of each part.
- **Exceptions / Trade-offs**:
  - Tent these vias in production. Even on the prototype keep open ones away from IC pads and out from under ICs, where they can cause hidden shorts: [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md). Leave none open at hazardous voltage or near an isolation barrier (BRG-02).
  - A different pad shape can show which plane a via joins, for example an untented octagon for a power plane.
- **How to Check**: Pick ten nets without a test point, on parts of different kinds. Each has an exposed lead, pad or open via at source and load that a probe can reach with the parts fitted. No via left open for probing lies under an IC, or so close to an IC pad that solder can bridge the two; ask the assembler for the minimum distance.

<!-- rule: BRG-06 -->
### Bus Lines Brought to a Test Connector
- **Action**: Bring clock and data of every low-speed bus to a connector footprint, which may stay empty.
- **Conditions**: A connector is much easier to use than wires soldered to pins.
- **Exceptions / Trade-offs**: Do not simply branch a high-speed bus to a connector. The extra wiring can reflect and stop the bus from working. Follow the test guidelines in that bus's standard.
- **How to Check**: List all buses. Each slow one has a footprint with clock, data and ground. For each fast one the branch length is zero, or the bus standard allows the connection.

<!-- rule: BRG-07 -->
### Sections That Can Be Switched Off
- **Action**: Divide the circuit into sections. Fit jumpers, 0 Ω resistors or connectors between sections, in key signals for signal isolation or every feed for power removal. Keep supply links upstream of local decoupling capacitors. Open links first and reconnect individually as tests pass.
- **Conditions**: For fully assembled boards. If building yourself, assemble and test in stages instead. Powering sections individually can limit damage and lets you measure each section's current.
- **Exceptions / Trade-offs**:
  - Supply links marked 0 Ω can measure up to 1 Ω. Size per [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md).
  - No link may cross a galvanic isolation barrier: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **How to Check**: Identify links and tests on the schematic. Check placement between sections. Never put jumpers between an IC and its decoupling capacitors. Signal breaks must interrupt intended paths but cannot prove power removal. For power removal verify no supply path remains. Check closed links against full-current drop budgets.

<!-- rule: BRG-08 -->
### Jumper Headers
- **Action**: Use a 2- or 3-pin header on 100 mil (2.54 mm) centers with a shorting flag as a low-cost switch. Never put one between an IC and its decoupling capacitors.
- **Limit / Target** (rule of thumb): A header with its flag adds about 10 nH of series loop inductance.
- **Conditions**: Elsewhere check what 10 nH does, for example in a fast signal. Place switches near what they switch. To choose between two inputs or outputs, connect the device to the center pin of a 3-pin header.
- **Exceptions / Trade-offs**: Give the flag of an open jumper a parking place, or it gets lost: a third pin, or a row of unconnected pins. Turned by 90° onto one pin of a 2-pin header it shows the state at a glance, but falls off easily.
- **How to Check**: Trace each IC supply pin to its capacitor: no header lies between them. Each header has a parking position, and silkscreen shows which position is open and which is closed.

<!-- rule: BRG-09 -->
### Indicator LEDs
- **Action**: Put an LED with its own series resistor on every power rail and on important digital signals. Connect it in parallel, from the line to ground, never in series with the line. Add LED positions on spare microcontroller pins; they may stay empty.
- **Limit / Target** (rule of thumb): About 1 mA is enough to show on or off. Default resistor 1 kΩ up to 5 V, which keeps the parts list short; on higher rails size it for about 1 mA. I = (V − V_LED) / R, with V = rail voltage, V_LED = LED drop, about 2 V in the source.
- **Conditions**: Place each LED close to what it indicates and name it.
- **Exceptions / Trade-offs**:
  - At higher rails 1 kΩ can overheat, see the table. At hazardous voltage use no such LED, see BRG-02.
  - A rail at or below the LED drop cannot light it. Use the "power good" output of the supply if there is one.
  - An LED loads the signal. On a data bus check that the driver can supply its current and that the levels stay valid. A fast net gets no such branch, see BRG-02.
- **How to Check**: Calculate the current of each LED and the power I² × R of its resistor; both lie well below the ratings in the data sheets. No LED or resistor carries a net's signal or supply current. Each rail has an LED or a written reason.

| Rail | Current with 1 kΩ, 2 V drop | Resistor for 1 mA |
| :--- | :--- | :--- |
| 3.3 V | 1.3 mA | 1.3 kΩ |
| 5 V | 3 mA | 3 kΩ |
| 12 V | 10 mA, 0.1 W in the resistor | 10 kΩ |
| 24 V | 22 mA, 0.48 W: too much for a small chip resistor | 22 kΩ |

<!-- rule: BRG-10 -->
### Measuring Supply Current
- **Action**: Provide one of the methods in the table on each rail whose current you want to know, between the source and the rest of the rail. For a sense resistor, route a sense line from each end to a connector for a differential probe, or to an instrumentation amplifier on the board.
- **Limit / Target** (rule of thumb): Keep drop below 100 mV at maximum current, lower on low-voltage rails, yet easily measurable. With R = V / I, 1 Ω at 100 mA gives exactly 100 mV and misses the target. Typical 0.5 Ω gives 50 mV at that current, subject to the rail budget. 0.1 Ω gives 10 mV.
- **Conditions**: Do not connect a 10x probe across the resistor. One end is at the rail voltage and the other only slightly lower, for example VCC and VCC − 0.05 V, so the measurement must be differential.
- **Exceptions / Trade-offs**: Resistor type, power and drop budget are in [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md). Fit the final link after the tests, and do not use an ordinary 0 Ω part in a high-current rail (BRG-07).
- **How to Check**: Calculate drop and power at maximum current. The planned instrument can still read the drop at the currents of interest. The sense lines share no copper with the load current. For the other methods, the current has no second path around the meter or loop.

| Method | Provision on the board | Remarks |
| :--- | :--- | :--- |
| Sense resistor | Low-value resistor in series, two sense lines | Simplest and cheapest, shows changes over time; a voltmeter is enough for a steady current |
| Ammeter | 0 Ω position or jumper that can be left open | Close the link when done, for example in production |
| Clamp-on probe | Two plated holes in the path, joined during the test by a wire loop about 1 in (25 mm) in diameter | Clamps can reach 100 MHz or more; check the bandwidth of yours. Join the holes with a short loop after bring-up |
| Hall effect sensor IC | Sensor in the path | Low-resistance path, so it hardly disturbs the rail |

<!-- rule: BRG-11 -->
### Both Options for Uncertain Pins
- **Action**: If you are not sure which level a reset, enable or strap pin needs, provide footprints for a pull-up and a pull-down and fit exactly one. Or use a 3-pin header that ties the pin through a resistor to either level.
- **Conditions**: First read the datasheet, ask, and test on an evaluation board; the header is the last resort. Two footprints on a reset line are useful anyway, because one part can be held in reset while another is debugged. To try 3.3 V or 5 V operation, use a 3-pin header with a shorting flag as a voltage selector.
- **Exceptions / Trade-offs**: A pull resistor in the wrong direction can hold a part in reset or stop it from being programmed. For hand changes, 1206 0 Ω resistors are easy to move.
- **How to Check**: The parts list marks one of each pair as DNP. For every reset and enable pin, write down the active level from the datasheet and the level the fitted resistor gives: the part runs. At a voltage selector, all parts on the rail stand the higher voltage.

<!-- rule: BRG-12 -->
### Series Links to Repair Swapped Serial Lines
- **Action**: Check that every UART transmitter drives a receiver, and use net names that say so, such as TX_DO and RX_DI. If in doubt, put a 0 Ω resistor in series with each line, so that a swap can be cured by removing both resistors and soldering two crossed jumper wires.
- **Conditions**: Some datasheets name a pin by its own function, others by what it connects to.
- **Exceptions / Trade-offs**: On signals with rise times of about 1 ns or less, a 0 Ω resistor may no longer act as a short: [impedance-control.md](./impedance-control.md).
- **How to Check**: From the netlist, list both pins of each serial net with their direction from the datasheet: one output, one input. The links stand close enough together for short crossed wires.

<!-- rule: BRG-13 -->
### Footprints for Optional and Alternate Parts
- **Action**: Place footprints for parts you may need, and leave them empty if you do not. Prefer common parts with pin-compatible substitutes. For a late change, use these options first.
- **Conditions**: A circuit can then be tried, or a part swapped, without a new board. The later in production, the more a change costs. Changing only which parts are fitted is the cheapest way.
- **Exceptions / Trade-offs**:
  - Where DC must pass an empty position, such as a series capacitor that was removed, fit a 0 Ω resistor of the same size.
  - An empty IC footprint is harder to bypass: design the path in beforehand.
  - Similar parts with different pinouts can sometimes share a board with jumpers and 0 Ω resistors.
  - Product versions with fewer parts: [placement-and-floorplanning.md](./placement-and-floorplanning.md).
- **How to Check**: Remove all DNP parts from the schematic. Every signal and supply still has its path. For each critical part, the parts list names a substitute or says that none exists.

<!-- rule: BRG-14 -->
### Programming Footprint Without a Connector
- **Action**: Replace a programming connector that is used only once with a footprint for a pogo-pin cable, for example a Tag-Connect type. Put it where the cable can reach it on the finished assembly.
- **Conditions**: No part is fitted, so nothing is wasted in production, and the pins stay accessible for repair. The same footprint can be contacted by the production jig: [dft-and-bringup.md](./dft-and-bringup.md).
- **Exceptions / Trade-offs**: Do not leave the access out because the ICs come programmed from the factory. That works only if the firmware is completely finished. Any later version, or a failed automatic update, means connecting to each board one by one.
- **How to Check**: Each programmable part has a footprint or connector with all signals its programmer needs. In the 3D model the cable and its latches fit with all parts in place.

<!-- rule: BRG-15 -->
### First Power-Up in Order
- **Action**: Follow the table per section (BRG-07). Pass each step before continuing.
- **Limit / Target** (rule of thumb): Aim for a current limit a little above calculated consumption, subject to BRG-36. One or two seconds of power usually reveal a hot part.
- **Conditions**: Low-voltage bench supply with adjustable current limit. Voltage falls during overload, limiting damage but leaving some traces at risk. For mains or other hazardous voltages apply the safety standard first, see [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **Exceptions / Trade-offs**:
  - Charging the capacitors draws a short pulse above the normal current: [decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md). A supply that stays in current limit points to a fault.
  - Some RF parts look like a short between supply and ground. Compare with a development board that carries the same part.
- **How to Check**: Record expected and measured values per step and board.

| Step | Do | Go on if |
| :--- | :--- | :--- |
| 1 | Look at the board without power | No rotated or missing parts, no missing solder, no shorts |
| 2 | Measure from each supply plane to ground without power | No short |
| Before 3 | With output off, set the limit and check every rail (BRG-36) | Worst current stays within trace and neck limits at the allowed temperature rise, within link ratings and well below trace runaway, or protection interrupts before damage. Otherwise isolate the section's supply and lower the limit, or add protection. Keep power off until rechecked and verified |
| 3 | Switch on | Current is about as calculated. If higher, switch off promptly |
| 4 | Look for hot parts, best with a thermal camera | No part is unexpectedly hot |
| 5 | Measure each regulator output and supply plane | All voltages are correct |
| 6 | Program the ICs; try enclosure and mechanical parts for fit | Programming works, parts fit |
| 7 | Exercise memory, buses, inputs and outputs by software | All work |

<!-- rule: BRG-16 -->
### Signal Measured at the Load, Driver Impedance on the Bench
- **Action**: Probe a net at the input of the load and judge it there. Use the driver end only to find the driver's output impedance.
- **Limit / Target** (physical limit): V_bench = V × Z0 / (Z_out + Z0), so Z_out = Z0 × (V / V_bench − 1). V_bench is the level of the first step at the driver pin (V), V the open-circuit voltage, Z0 the line impedance and Z_out the driver's output impedance (Ω).
- **Conditions**: The two waveforms differ and lie one line delay apart. The driver end often looks bad on a net that works well. If Z_out is known, the same formula gives Z0. A step above V / 2 means that Z_out is below Z0.
- **Exceptions / Trade-offs**: What is called ringing on such a line is mostly a series of reflections; true ringing needs a resonant circuit. Limits for the waveform and the search for its cause: [critical-length-reflections-and-noise.md](./critical-length-reflections-and-noise.md).
- **How to Check**: Example: 3.3 V, 50 Ω line, first step 2.2 V gives Z_out = 50 × (1.5 − 1) = 25 Ω. Each recorded waveform names its pin, and the ones used to accept a net come from a load input.

<!-- rule: BRG-17 -->
### Quiet Line to Measure Noise
- **Action**: To see how much noise a layout makes, probe a signal trace close to the noisy nets while its driver holds it low.
- **Conditions**: On a line without a signal, everything you measure is noise. On an active line you see signal plus noise.
- **How to Check**: The test plan names the quiet line and its state, and the firmware can hold it low while the noisy nets switch. The line has a probe point with ground beside it (BRG-02).

<!-- rule: BRG-18 -->
### Waiting Time Before Testing Precision Circuits With Ceramic Capacitors
- **Action**: After reflow, wait before you measure a circuit that depends on ceramic capacitors being very close to their rated value.
- **Limit / Target** (rule of thumb): At least 48 hours after assembly.
- **Conditions**: Heating rearranges the barium titanate in the dielectric. Capacitance changes most in the first 24 to 48 hours afterwards and goes on changing for years. Typical circuits: precise filters, sensitive analog inputs.
- **Exceptions / Trade-offs**: Decoupling capacitors on supply pins do not need the wait.
- **How to Check**: The test record shows the time of the last soldering heat and of the measurement. For a circuit that drifted, repeat the measurement later.

<!-- rule: BRG-19 -->
### Trace Cuts and Lifted Pins
- **Action**: Cut a trace with a wide gap, remove all loose copper and seal the cut with an approved sealant. Cut a lifted pin so short that it cannot touch its old pad when pushed back down.
- **Limit / Target** (rule of thumb): Gap at least 30 mil (0.76 mm) wide.
- **Conditions**: The sealant keeps moisture out. Do not damage the laminate when you remove the copper. Fill the empty hole of a lifted pin with solder, unless a jumper wire goes into it. For boards that are delivered, approved documents define every cut.
- **Exceptions / Trade-offs**: The gap is a workmanship figure, not a voltage rating. At hazardous voltage take the distance from [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **How to Check**: Measure the gap under magnification and look for slivers. Without power, measure that the two ends are no longer connected, except through other parts of the circuit. Press the lifted pin down: it does not reach the pad.

<!-- rule: BRG-20 -->
### Jumper Wire Type and Connection
- **Action**: Treat each jumper wire as a component. Document wire type, route, connection points and staking for the part number, and wire every board of that number the same way.
- **Limit / Target** (standard value, confirm against the current IPC-A-610): See the table.
- **Conditions**: Use solid, insulated, plated copper wire, the smallest diameter that carries the current safely, with insulation that stands soldering heat.
- **Exceptions / Trade-offs**: No jumper wire may bridge a galvanic isolation barrier (BRG-07).
- **How to Check**: Compare each wire with the drawing and the table. For a Class 3 board, no plated hole holds both a component lead and a wire.

| Connection | Requirement |
| :--- | :--- |
| Allowed ends | Plated hole, via hole, terminal standoff, circuit land, component lead |
| Plated hole that already holds a component lead | Allowed for Classes 1 and 2, not for Class 3 |
| Leads on the secondary side; axial parts on the primary side | Loop of 180° to 360° around the lead |
| Other packages | Lap joint along the lead |

<!-- rule: BRG-21 -->
### Jumper Wire Routing and Staking
- **Action**: Run jumper wires by the shortest path in x and y directions. Fix them to the bare board with approved adhesive or tape, at every change of direction and at the documented interval between.
- **Limit / Target** (standard value, confirm against the current IPC-A-610): At most two wires on top of each other. The sources give no interval.
- **Conditions**: Primary side, Classes 2 and 3: no wire over or under a part. Secondary side: not through part footprints. Both sides: stay clear of test points and of vias used as such, of heat sinks and hot parts. The wire lies no higher than the parts beside it.
- **Exceptions / Trade-offs**:
  - On the primary side a wire may cross lands if it can be moved aside to replace the part.
  - An unavoidable secondary-side footprint crossing is a process indicator. The source leaves its edge-connector exception ambiguous. Default to routing clear of edge connectors. Leave a proposed crossing unverified pending explicit permission in the applicable acceptance criteria and approved routing document.
  - Keep adhesive off lands, pads and parts, and never stake to a socketed or moving part. Adhesive must be fully cured.
- **How to Check**: Compare with the route drawing. Look from the side: no wire stands above its neighbors. Every bend is fixed. All test points are free.

<!-- rule: BRG-22 -->
### Hand Soldering Time and Heavy Copper
- **Action**: Use the time to make a joint as a test of the design. If joints take longer than the table, reduce the copper that draws heat, or plan a stronger iron, a hotter tip or added hot air.
- **Limit / Target** (rule of thumb): See the table.
- **Conditions**: Enough iron power and a tip of suitable shape and temperature. Lead-free solder melts higher and wets more slowly. For ordinary through-hole designs the tip temperature used for tin-lead can stay. Large leads and thick boards are borderline.
- **Exceptions / Trade-offs**:
  - Very large parts, and parts tied solidly to a large ground plane, need hot air and a large chisel tip together. Heat-sink sensitive neighbors, because the extra heat can damage them and the board.
  - Thermal relief at soldered pins is the cure in the layout: [thermal-management.md](./thermal-management.md). Heat paths of hot parts have none on purpose.
  - Chip sizes and packages that can be soldered by hand: [dfa-and-assembly.md](./dfa-and-assembly.md). Longer pads for the iron: [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md).
- **How to Check**: Before layout release, list hand-soldered pins without thermal relief. For each, the assembly note names hot air and tip. On the first board, time one joint of each type.

| Joint | Time |
| :--- | :--- |
| Through-hole | about 3 to 7 s |
| Surface mount, tin-lead | typically 3 to 4 s |
| Surface mount, lead-free | typically 5 to 7 s |

<!-- rule: BRG-23 -->
### Room for the Iron at Hand-Soldered Joints
- **Action**: Plan to hand solder through-hole parts in plated holes from the bottom side. Keep room at each lead for the iron on one side and the solder wire on the opposite side. Keep heat-sensitive parts and small joints away from any joint that is soldered by hand after the main process.
- **Conditions**: Soldering from the bottom keeps the iron away from the parts. The tip touches the lead and, if possible, not the pad; on thick boards it may have to. By this step the board is valuable, and the iron can damage neighbors or melt their joints. Lead-free solder raises the risk, because it needs more time or a hotter tip.
- **Exceptions / Trade-offs**: The sources give no distance. Handling, electrostatic discharge and stray flux are further risks, so fewer such joints are better: [dfa-and-assembly.md](./dfa-and-assembly.md).
- **How to Check**: List the parts soldered by hand last. At true scale, draw the tip and the wire at each lead: both fit from opposite sides. The parts within reach of the tip can take the heat, or a shield is planned.

<!-- rule: BRG-24 -->
### Hole for Hand Soldering a Pad Under a Chip
- **Action**: If a chip with a ground or thermal pad underneath must be soldered without reflow, put one large plated through-hole in the middle of that pad. Solder the outer pins from the top, then turn the board over and solder through the hole.
- **Conditions**: Only for chips whose other pins can be reached from outside. The hole must be large enough for the tip; the source gives no diameter.
- **Exceptions / Trade-offs**: Only for hand-built boards. In reflow an open hole of this size draws the solder out of the joint. If the board later goes to an assembler, go back to the thermal vias of [thermal-management.md](./thermal-management.md) and the hole protection of [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md).
- **How to Check**: The planned tip fits into the finished hole on the 1:1 print. The bottom side is free of parts and mask around the hole. The footprint is marked "hand assembly only" and does not appear on a board for reflow.

<!-- rule: BRG-25 -->
### Flux in Repair
- **Action**: Repair with the flux family of the original assembly, or as the table allows. Use thin flux-core wire, or a little paste flux, never liquid flux from a dropper, and heat all of it. Do not wash a board that has been repaired with no-clean flux, unless tests have proved the wash.
- **Limit / Target** (rule of thumb): Heating to between 80 and 150°C usually activates the flux fully; the temperature depends on its composition. Flux-core wire exists below 1 mm (0.04 in) diameter; take the thinnest that is practical.
- **Conditions**: No-clean flux is harmless only after soldering heat has activated and used it up. A cold pool stays acidic and corrodes over time. Water on no-clean residue can leave a sticky white film that lowers insulation resistance and promotes dendrites and shorts.
- **Exceptions / Trade-offs**:
  - If flux has pooled, one source allows washing it off with a flux solvent or a short bake at about 120°C. Another warns that local cleaning spreads residue into connectors and under low parts. Default: bake, at a temperature and time that the flux maker confirms, after checking that every part on the board can stand it, above all those fitted by hand after reflow. Clean locally only if you must, for example on gold fingers, and dry before power-up, for example at 45°C for 15 min.
  - If the board is coated or underfilled after the repair, do not use a "No wash" row by default: residue can spoil adhesion and cure. Repair a water-washed board with water-wash flux and wash it again. A no-clean board needs a wash proved by tests, or a tested pair of flux and coating or underfill: [dfa-and-assembly.md](./dfa-and-assembly.md) (DFA-39).
  - Flux-core wire cannot repair area arrays; see BRG-32.
  - A saponified wash can remove no-clean residue only if tests show that it works, above all under connectors, area arrays and other low parts, and that it is compatible with the flux.
- **How to Check**: The repair instruction names wire, paste flux and the row of the table, and says whether the board is coated or underfilled later. Look at the site under magnification: no flux, liquid or hardened, lies beyond the area that was heated, unless the board was then baked as above.

| Original assembly | Repair with | Afterwards |
| :--- | :--- | :--- |
| No-clean | The original paste, its matching paste flux, or core wire of the same family | No wash |
| Water-washed | No-clean flux | No wash |
| Water-washed | Water-wash flux | Another wash is mandatory. First check that every part now on the board may be washed |

<!-- rule: BRG-26 -->
### Access for Tools and Fingers
- **Action**: Leave room around every part that a person, a tool or a test fixture must reach. Let an iron and tweezers reach every part that may be replaced, and a screwdriver reach each screw, for example on a TO-220, without hitting anything. Keep high voltage and hot parts out of accidental reach of fingers.
- **Conditions**: A placement machine packs parts far more tightly than a person can replace them. Typical places: potentiometers, connectors, jumpers, buttons, test points.
- **Exceptions / Trade-offs**: The sources give no distances. For hazardous voltage they come from the safety standard: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md). Room alone is not enough for hidden joints and very small parts: repair by hand is limited there and not always practical (BRG-37).
- **How to Check**: Go through one repair of each main part in the 3D model with iron, tweezers and screwdriver drawn at true size. Count the screws to remove and the wires to unsolder before you get there. Ask the technician what was annoying in the last revision. No conductor at hazardous voltage and no hot part is within reach of a finger at any control.

<!-- rule: BRG-27 -->
### Space for a Hot-Gas Nozzle and a Mini-Stencil
- **Action**: Around each surface-mount part that may be replaced, above all BGAs and large ICs, leave space for the walls of its hot-gas nozzle and for a small paste stencil. Get the nozzle outline from the rework shop before placement ends.
- **Conditions**: The nozzle stands around the body on all sides and reaches down to the board. The stencil is only slightly larger than the footprint and must lie flat. Dense boards need rework more often, and it is harder there.
- **Exceptions / Trade-offs**:
  - The sources give no distance. Standard nozzles exist, and custom ones can be made, even for some long connectors.
  - Paste can also go onto the part, or come from a syringe. It can separate under pressure, so use the widest needle, the slowest rate and the lowest pressure.
  - Choose large parts and connectors that semiautomatic tools can remove. Their share, and repairs that take over 10 min, count in the assembly score: [dfa-and-assembly.md](./dfa-and-assembly.md) (DFA-07).
- **How to Check**: Draw the nozzle outline around each such part as a keepout on its board side. No other part stands in it, or the rework shop has accepted the case. The stencil outline is free of parts.

<!-- rule: BRG-28 -->
### Rework Heat Reaches Neighbors and the Other Side
- **Action**: Expect hot gas to heat close neighbors and parts on the opposite side. Where you can, keep heat-sensitive and critical parts out of these places, and plan to inspect those that stay, above all BGAs mounted back to back.
- **Conditions**: Most machines blow a jet larger than the part, and its backwash can melt joints beside it. A heater below warms a large area of the board.
- **Exceptions / Trade-offs**:
  - Baffles, or a nozzle that vents to the side or upward, confine the gas. They need the space of BRG-27.
  - Laser rework heats a smaller area and helps on dense two-sided boards. It suits small BGAs and CSPs best, but has also been used on heavy ceramic arrays. It may still need preheat, and it can char parts or the board, so ask for the damage threshold.
- **How to Check**: Overlay both sides at each part that may be replaced and list what lies beside and opposite. Each critical part on the list gets a thermocouple on the profile board (BRG-29) and an inspection afterwards (BRG-35).

<!-- rule: BRG-29 -->
### Preheat, Profile and Dry Parts for Rework
- **Action**: Preheat a large area of the board from below before local reflow, and set up the profile on a dummy board with thermocouples. Bake moisture-sensitive parts first.
- **Limit / Target** (rule of thumb): For hot-gas rework preheat to about 50 to 70°C below the liquidus of the solder. That is about 150 to 170°C for SAC305 and 113 to 133°C for eutectic tin-lead. Laser systems made for rework preheat the board to about 100°C.
- **Conditions**: Thermocouples sit on the part to be replaced, on critical neighbors and inside the board; for a large IC in the center and along the edges. The profile follows the paste maker, the part maker's limits for peak, heating and cooling rate, and trials on a real board. It resembles the first reflow.
- **Exceptions / Trade-offs**: Rework heat is local and can be harsher than an oven, so moist parts may crack more easily. The sources give no bake times: use IPC/JEDEC J-STD-033 or the part maker's data, current revision. Liquidus values and part ratings: [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md). Soldering through-hole parts with a fountain has its own preheat (BRG-31).
- **How to Check**: The order for the first boards includes one or more for profiling. The rework record shows preheat, peak and time above liquidus at the part and at each critical neighbor, all within their ratings, and the bake where the part's moisture level asks for it.

<!-- rule: BRG-30 -->
### No Force Until All Solder Is Molten
- **Action**: Do not pull or lever a part until every one of its joints is molten.
- **Conditions**: At rework temperature the bond between copper and laminate is weak. Force lifts surface pads, mostly in work with a soldering iron. So does solder braid that freezes to a pad: lift the braid while the solder is molten. On through-hole parts force tears plated barrels out or damages annular rings, and the board is scrap.
- **How to Check**: The instruction names the tool that melts all joints of the part at once. The part moves freely before it is lifted. Afterwards inspect pads and holes: none is lifted, torn or loose.

<!-- rule: BRG-31 -->
### Solder Fountain for Through-Hole Parts
- **Action**: Use a manual solder fountain for repair and, if at all possible, not for first soldering. Shield everything but the repair area, choose a nozzle that matches it, preheat the board and keep contact short.
- **Limit / Target** (rule of thumb): Keep total fountain contact for removal and replacement under 25 s to limit copper loss. Preheat FR-4 to about 100°C. Minimize pot temperature.
- **Conditions**: Moving solder dissolves copper. Barrels, annular rings and leads get thinner or vanish. The heat shock also stretches the barrel along the board thickness. Pin grid arrays and large connectors suffer most.
- **Exceptions / Trade-offs**: The 100°C reduces the shock to the holes. It is not the preheat of hot-gas rework (BRG-29). Dense boards can be warmed in batches in an oven. Automated fountains are more repeatable and do less damage. Life of plated holes: [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md).
- **How to Check**: Record specified and actual preheat, pot temperature and contact times. Default timing per site and repair: sum every pass from molten solder touching the board until separation. Exclude preheat and gaps between passes. Confirm shield and nozzle access around each large through-hole part with the shop. Cross-section a hole on the first repaired board against minimum copper thickness.

<!-- rule: BRG-32 -->
### Replacing a BGA
- **Action**: Put fresh solder paste on the site instead of flux alone, about as much as in the first build, and use a new part.
- **Conditions**: With flux alone the joint has only the solder of the balls, less than the original joint. Paste also evens out differences between balls and remains of old solder. A part light enough to float on the solder, as most plastic BGAs are, then gets taller joints that bend more easily and last longer. The pads must be dressed flat enough for the stencil.
- **Exceptions / Trade-offs**:
  - Ceramic ball and column arrays need added solder without exception, because their balls or columns do not melt.
  - Do not reuse a removed IC, with or without new balls, unless the maker qualifies it for the extra heat. Removal, new balls and replacement all count against the number of reflow cycles in its specification.
- **How to Check**: The instruction names stencil and paste. For a reused part, add up the reflow cycles it has seen and compare with the datasheet.

<!-- rule: BRG-33 -->
### Limit on Rework Cycles
- **Action**: Set a rework limit per board position. Specify what counts as one cycle and scrap the board if that count exceeds the limit.
- **Limit / Target** (rule of thumb): Surface mount, two or three rework cycles per position. The source does not define the counting unit. Agree it before deciding. For through-hole also agree the limit with fab and assembler.
- **Conditions**: Reflow thickens the brittle solder-copper interface, reducing reliability. Cumulative hole damage depends on aspect ratio, plating type and thickness, and laminate.
- **Exceptions / Trade-offs**:
  - Record each site by board serial number and part position. Example for a first-side part: two original reflows, one replacement, three repair exposures (removal, site dressing, resoldering), five exposures overall. One source counts only removal and resoldering. Default to planning three exposures, then record actual heated steps.
  - OSP boards are harder to rework in lead-free assembly: [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md). Effects on joint life: [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md). Give the planned number to whoever chooses the laminate: [laminate-selection.md](./laminate-selection.md).
- **How to Check**: Compare the agreed rework counter with its limit. The example counts one if the unit is replacements, three if it is repair exposures. Original passes count only toward heat history. Leave disposition unverified without a definition.

<!-- rule: BRG-34 -->
### Gold Fingers During Rework
- **Action**: Cover gold edge fingers with a mechanical shield or polyimide tape with acrylic adhesive before any rework. Keep solder, flux and heat away, and never touch them, not even with gloves.
- **Conditions**: Gold dissolves quickly in molten solder, and solder is not a reliable contact. Scratches expose nickel, which oxidizes.
- **Exceptions / Trade-offs**: Solder on a finger cannot be removed without plating again. To remove flux, use a suitable solvent and a soft brush that is safe against electrostatic discharge, then filtered ionized air. Do not wipe a cloth over the board edge: it sheds lint.
- **How to Check**: The instruction for boards with fingers starts with the cover. After rework look at each finger under magnification: no solder, flux, scratch or lint.

<!-- rule: BRG-35 -->
### Inspection and Test After Rework
- **Action**: Inspect the part, its neighbors and the opposite side, then repeat the electrical test that the board passed when new.
- **Conditions**: Hot-gas repair is manual work, so inspection matters more than in the first build.
- **Exceptions / Trade-offs**: Default for area arrays: cross-sectional X-ray, see [dft-and-bringup.md](./dft-and-bringup.md) (DFT-33). The source of this rule asks for transmission X-ray, but that does not show the bottom of the joint, and it overlaps both sides of the board.
- **How to Check**: Go through the table and file the result with the rework record.

| Look at | For |
| :--- | :--- |
| Area array, by cross-sectional X-ray | All contacts soldered, no bridges |
| Board | Charring, delamination |
| Replaced part | Cracks, bulges |
| Neighbors | Cracked, scorched or unsoldered |
| Opposite side, above all a BGA back to back | Damage, sound joints |
| Whole board | The same in-circuit or functional test as the first build |

## Common Pitfalls, Myths & Trade-offs

<!-- rule: BRG-36 -->
### Myth: The Bench Supply Protects Every Trace
- **Action**: Check each rail before power-up. Neither current limiting nor regulated or battery voltage guarantees protection.
- **Conditions**: In current limit a bench supply maintains current until it reaches its voltage limit, then regulates voltage. Sustained current above runaway can melt copper. Even below runaway traces can overheat. With a battery or regulator, trace heating may barely reduce current if load resistance dominates.
- **Exceptions / Trade-offs**: At fixed voltage across the trace itself, rising resistance reduces power. Sufficient voltage can still melt it. Thresholds and margins: [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md).
- **How to Check**: Record each rail's limit, worst currents including faults, allowable currents, link ratings and trace runaway thresholds. Before switch-on verify every trace and neck stays within allowable current at design temperature rise and well below runaway, and each link within rating. Otherwise verify protection interrupts before damage or keep power off per BRG-15.

<!-- rule: BRG-37 -->
### Myth: Rework Will Fix a Dense Board
- **Action**: Design dense surface-mount boards so that they come out right the first time. Do not plan on repair for very small passives or for hidden joints under area arrays.
- **Conditions**: Such a board can have tens of thousands of joints made in one step, and hands cannot reach many of them.
- **Exceptions / Trade-offs**: Rework of single BGAs with the right equipment is possible (BRG-27 to BRG-32), but it is an exception, not a production step.
- **How to Check**: The assembly plan contains no regular rework step. Footprints, stencil and profile were reviewed with the assembler before the first build, and a defect that keeps returning leads to a change in layout or process.

## Related Topics

- [dft-and-bringup.md](./dft-and-bringup.md): production test points, RF measuring points, JTAG, X-ray types
- [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md): runaway of traces, sense resistors, 0 Ω links, milliohm measurement
- [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md): hazardous voltage, isolation barriers, copper to board edge
- [decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md): inrush current, capacitor connections
- [critical-length-reflections-and-noise.md](./critical-length-reflections-and-noise.md): waveforms, ringing, bandwidth from rise time
- [impedance-control.md](./impedance-control.md): 0 Ω parts in fast nets, probe capacitance
- [placement-and-floorplanning.md](./placement-and-floorplanning.md): product versions, room around connectors
- [thermal-management.md](./thermal-management.md): thermal relief, exposed pads
- [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md): open and tented vias, holes in pads
- [dfa-and-assembly.md](./dfa-and-assembly.md): packages for hand assembly, part spacing, flux and washing
- [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md): longer pads, labels
- [connectors-press-fit-and-hardware.md](./connectors-press-fit-and-hardware.md): replacing press-fit connectors, which are not soldered (CON-17, CON-21); LGA sockets, which let an IC be exchanged without soldering (CON-22)
- [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md): alloys, profiles, moisture-sensitive parts
- [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md): mask color, OSP, gold fingers
- [laminate-selection.md](./laminate-selection.md): heat cycles a laminate must survive
- [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md): joint life after repeated soldering
- [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md): life of plated holes
- [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md): product classes, acceptance limits

## Not Covered Here

- LEDs beyond a simple indicator (drop by color, brightness, power LEDs): use the LED datasheet and vendor thermal notes.
- Bring-up and probing of mains or other hazardous-voltage circuits, including how to connect a grounded oscilloscope to them: use the applicable safety standard and the manuals of oscilloscope and probe.
- Rework access (distances around parts for irons, tweezers, nozzles, shields, stencils, thermal exclusion zones): use the assembler or rework shop's clearance rules, hot-gas nozzle/mini-stencil outlines, IPC-7711/7721, and IPC-7352 courtyard guidelines.
- Current rating of pin headers and shorting flags: use their datasheets.
- Hole diameter for hand soldering a center pad, working temperatures of iron tips, staking interval of jumper wires, bake times for moisture-sensitive parts before rework, and rework limits for through-hole parts: no figures in the sources. IPC-7711/7721 is the standard for rework, repair and modification; confirm the current revision.

## Quick Review Checklist

- [ ] Each bring-up feature is in the schematic, or a note says why not (BRG-01)
- [ ] The test plan existed before the schematic was finished, and test points carry expected values (BRG-02)
- [ ] Every rail and important signal has a test point with ground beside it, both labeled with real names, except where the voltage forbids an exposed point, where none fits and another probe point on the net is named, or where a fast or RF net would need a branch (BRG-02)
- [ ] Test points at hazardous voltage or near a galvanic isolation barrier follow the spacing file, and their ground is on the same side of the barrier (BRG-02)
- [ ] Actual probes fit finished holes and table geometry, including 300 mil (7.6 mm) spacing for the 10x spring ground (BRG-03)
- [ ] Edge holes for clips pass the copper-to-edge rule and the fab accepts them (BRG-03)
- [ ] Probe and connection meet signal rise-time bandwidth; oscilloscope meets ≥3× highest signal frequency and ≥ rise-time bandwidth (BRG-04)
- [ ] Prototype nets without a test point can be probed at leads, pads or open vias, and no via left open for this lies under an IC, so close to an IC pad that solder can bridge the two, at hazardous voltage or near a galvanic isolation barrier (BRG-05)
- [ ] Slow buses reach a test footprint, and fast buses have no branch that their standard does not allow (BRG-06)
- [ ] Unless assembled and tested in stages, verify signal breaks interrupt intended paths and opening all feed links removes power where required. Supply links precede local decoupling (BRG-07)
- [ ] No jumper, 0 Ω link, connector or jumper wire bridges a galvanic isolation barrier (BRG-07, BRG-20)
- [ ] No header lies between an IC and its decoupling capacitors, and open flags have a parking place (BRG-08)
- [ ] Each rail has an LED or a written reason; LEDs are never in series with a line (BRG-09)
- [ ] Provide current measurement per rail of interest. Check shunts for separate sense lines and readable differential drop below 100 mV at maximum current, lower on low-voltage rails. Exclude bypass paths for other methods (BRG-10)
- [ ] Of each pull-up and pull-down pair one is DNP, and the fitted one lets the part run (BRG-11)
- [ ] Each UART output goes to an input (BRG-12)
- [ ] With all DNP parts removed, every needed connection still exists (BRG-13)
- [ ] Every programmable part can be reached by a programmer on the finished board (BRG-14)
- [ ] For low-voltage bench supplies with adjustable current limits, exclude shorts, follow the table and check the proposed limit just above expected draw before switch-on. Hazardous voltages require safety procedures first (BRG-15)
- [ ] Before switch-on, verify that worst-case current on every rail stays within trace and neck limits at the allowed temperature rise, within link ratings and well below trace runaway, or that protection opens before damage. Keep power off until verified (BRG-36)
- [ ] Waveforms were judged at the load (BRG-16)
- [ ] A quiet line with a probe point exists if layout noise is to be measured (BRG-17)
- [ ] Precision circuits with ceramic capacitors were measured at least 48 h after soldering (BRG-18)
- [ ] Trace cuts are at least 30 mil (0.76 mm) wide, clean and sealed; at hazardous voltage the spacing file decides (BRG-19)
- [ ] Jumper wires are documented; Class 3 has no wire in a hole with a component lead (BRG-20)
- [ ] Check jumper routes by side and class. Clear test points and hot parts. Avoid edge connectors unless acceptance criteria and approved route explicitly permit crossing. Stake at bends and documented intervals. Stack at most two wires (BRG-21)
- [ ] Hand-soldered pins on large copper have thermal relief, or hot air and a large tip are planned (BRG-22)
- [ ] Iron and solder wire fit at opposite sides of each hand-soldered lead, and neighbors can take the heat or are shielded (BRG-23)
- [ ] A large open hole in a center pad exists only on hand-soldered boards (BRG-24)
- [ ] The repair flux fits the original process, all of it is heated, and no board repaired with no-clean flux is washed without a test (BRG-25)
- [ ] No untested no-clean residue from a repair stays under coating or underfill (BRG-25)
- [ ] Tools reach each part that may be replaced, and fingers cannot reach high voltage or hot parts (BRG-26)
- [ ] Nozzle and stencil outlines are free around each surface-mount part that may be replaced, above all BGAs and large ICs, or the rework shop accepted the exception (BRG-27)
- [ ] Parts beside and opposite each replaceable part are listed, and each critical one gets a thermocouple on the profile board and an inspection after rework (BRG-28)
- [ ] A profile board exists, preheat is set, and moisture-sensitive parts are baked by J-STD-033 or the maker's data (BRG-29)
- [ ] No part is pulled before all its joints are molten (BRG-30)
- [ ] Shield, preheat and sum all fountain contact for removal and replacement, under 25 s (BRG-31)
- [ ] BGA replacement uses fresh paste and a new part, or a part whose maker qualifies the extra cycles (BRG-32)
- [ ] Record all site heat exposures including original passes separately. Compare reworks with the agreed limit. Leave disposition unverified without a defined counting unit (BRG-33)
- [ ] Gold fingers are covered before rework and clean afterwards (BRG-34)
- [ ] Reworked boards passed inspection, area arrays by cross-sectional X-ray by default, and the original electrical test (BRG-35)
- [ ] Dense boards do not depend on rework to reach their yield (BRG-37)
