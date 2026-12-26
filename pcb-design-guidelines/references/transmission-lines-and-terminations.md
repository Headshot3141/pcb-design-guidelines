# Transmission Lines and Terminations

## When to Read This

- You must decide whether, how and where to terminate a net.
- You must set a pin order, a stub limit, or the path of one clock to several loads.
- You are routing a bus with several drivers, a connector, a backplane or plug-in modules.

Where to start:
- One driver, one load: TLN-01 to TLN-05, then TLN-30.
- Clock to several loads: TLN-06, TLN-21, TLN-22.
- Bus with many loads: TLN-02, TLN-14 to TLN-19, then TLN-24 and TLN-25 (series-terminated) or TLN-07, TLN-08 and TLN-27 (parallel-terminated). Connector, backplane or plug-in modules: also TLN-20, TLN-26 and TLN-28.
- Resistor of unclear purpose: TLN-31, TLN-35.

Terms: Z0 = characteristic line impedance (Ω). Zout = driver output impedance (Ω). V = open-circuit driver voltage. Vtt = termination voltage. Series (source) termination = matching by driver impedance plus any series resistor. Parallel termination = resistor at the far end. Round trip = delay from driver to line end and back. Clock-type input = any input that acts on an edge or on a short wrong level (clock, strobe).

## Core Rules & Quantitative Guidelines

<!-- rule: TLN-01 -->
### Technology, Topology and Termination Decided Together
- **Action**: For each electrically long net enter in the class table before routing a driver no faster than needed, a topology minimizing reflections within timing, and a termination decision.
- **Conditions**: The length limits, and how to find the cause of ringing, are in [critical-length-reflections-and-noise.md](./critical-length-reflections-and-noise.md). Treat a net that rings from reflections as long too; the period of the ringing alone does not decide this. Also terminate every digital signal on a cable leaving the shielded enclosure, whatever its length on the board.
- **Exceptions / Trade-offs**:
  - Default: terminate long lines. Except for the cable case, omit termination only with the simulation and budget evidence of TLN-32. Keep impedance control on long nets.
  - Measures against too much reflection noise: uniform impedance, a termination at one end, shorter branches, then point-to-point or a serial string.
  - A route that is no pure serial string, or has several drivers, may have no termination that works even in theory. Compare the options by simulation before you fix the placement.
- **How to Check**: Record digital termination type and value or the applicable TLN-32 evidence for every long net. Verify RF matching by dimensions and mandatory cable terminations.

<!-- rule: TLN-02 -->
### Choice of Termination Type
- **Action**: Use series termination for one driver and one load, or for loads grouped at the far end. Use parallel termination when clock-type inputs sit along the line or the bus cannot wait for the reflected wave. Data inputs along a series-terminated line are allowed only if they are sampled after that wave has passed (TLN-06, TLN-24). For a few parallel-terminated lines use a Thevenin pair (TLN-09).
- **Limit / Target** (rule of thumb): See the table.
- **Conditions**: Something must absorb the energy at one end. Without an absorber the signal travels back and forth and dies out only slowly.
- **Exceptions / Trade-offs**:
  - Series: lowest power, less emission and crosstalk, preferred on microcontroller boards. Levels along the line are not valid until the reflected wave has passed (TLN-06).
  - Parallel: valid levels everywhere at all times and higher speed, but steady current and a stronger driver (TLN-03, TLN-10).
  - Plug-in systems whose configuration varies may need terminations at several points (TLN-26, TLN-28).
- **How to Check**: Compare the type in the net class table with the position of the loads on the routed net and with the driver data. AC networks and diodes appear only with the justification asked for in TLN-33 and TLN-34.

| Type | Place | Parts | Power | Added delay | Value |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Series | Driver output | 0 or 1 | Low | Yes | Z0,min − Zout,max (TLN-04) |
| Parallel | After the last load, to Vtt | 1 | High | None to small | Z0 (TLN-07) |
| Thevenin | After the last load, to supply and ground | 2 | High | None to small | TLN-09 |
| AC (resistor and capacitor) | After the last load | 2 | Medium | None to small | R = Z0, C by simulation (TLN-33) |
| Diode pair | At the receiver | 2 | Low | Small | Not a termination (TLN-34) |
| Active | Not described in the sources | 1 | Medium | None | From its data sheet |

<!-- rule: TLN-03 -->
### Driver Output Impedance
- **Action**: Identify the driver model. For current sources check signal amplitude with the termination (TLN-11). The divider and low output impedance requirements below apply only to voltage sources. Find output impedance and calculate launch before choosing termination. Change weak drivers. Changing line impedance enough is difficult.
- **Limit / Target** (physical limit): Launched voltage = V × Z0 / (Zout + Rs + Z0), with Rs the series resistor (Ω), or 0. With a parallel termination to Vtt, measure V and the resulting level from Vtt, not from ground. Series termination needs Zout,max ≤ Z0,min. Parallel termination needs Zout much smaller than Z0, preferably about one tenth or less (rule of thumb).
- **Conditions**: With parallel termination nothing doubles the voltage, so the launched level is the logic 1. Example with a 50 Ω line and a 50 Ω terminator to ground (Vtt = 0 V): 5 V CMOS with Zout = 25 Ω reaches 3.3 V and misses the minimum logic 1 of 5 V CMOS inputs (3.5 V or 4.2 V, depending on the passage; one table gives 2.0 V, so use the receiver's data sheet); 3.3 V CMOS with 5 Ω reaches 3.0 V and works.
- **Exceptions / Trade-offs**:
  - One tenth is a preference. The test is the logic level: GTL drivers with about 16 Ω are made for parallel termination.
  - Many drivers rated only in milliamperes have too high an output impedance to drive lines at high speed.
  - Output impedance changes with the semiconductor process and can differ between high and low. Use the range from the data sheet or model, not one value.
- **How to Check**: Use highest Zout and lowest Z0. Series launch ≥ V/2 even for nominally matched drivers. Parallel receiver levels must retain noise margin.

<!-- rule: TLN-04 -->
### Series Resistor Value
- **Action**: Match driver plus resistor to the lowest permitted line impedance.
- **Limit / Target** (physical limit): Rs = Z0,min − Zout,max. For 50 Ω ±10%, Rs + Zout,max = 45 Ω. A 15 Ω driver takes 30 Ω versus 35 Ω nominal.
- **Conditions**: At exact match, half voltage launches, doubles at the open end and the returning wave is absorbed. Below V/2, first-pass amplitude falls short and costs noise margin. See [impedance-control.md](./impedance-control.md) for tolerances.
- **Exceptions / Trade-offs**:
  - Lowest Zout and highest Z0 maximize overshoot. First load peak = 2 × V × Z0 / (Zout + Rs + Z0). With 45 Ω total into 55 Ω it reaches 1.10 × V. Check input ratings.
  - Matched drivers (often 50 Ω) save resistor space on dense boards when Rs = 0. Negative Rs means no passive series solution. A 50 Ω driver into 45 Ω launches 45/95 ≈ 0.474 of V even without a resistor. It fails TLN-03. Change driver or termination and recheck.
  - A driver in the middle of a line needs another value (TLN-25), and so does a driver with two branches (TLN-21).
- **How to Check**: Calculate Rs. Simulate all combinations of the two impedance extremes for driver and line, including when Rs = 0.

<!-- rule: TLN-05 -->
### Series Resistor Position
- **Action**: Place each series termination resistor beside its driver output. Set the placement limit by simulation.
- **Conditions**: At the fastest driver edge, increase pin-to-resistor length in steps until a load input requirement fails. Record the last passing length before that failure as the tested limit. Log the first failure separately and refine the interval if needed. Without a failure, only the tested range is demonstrated. Without a pass, no usable length is established. Too far out, the resistor separates two lines and degrades launch.
- **Exceptions / Trade-offs**: One class allowed 0.3 in (7.6 mm) at its edge rate. No general maximum is given.
- **How to Check**: Compare each routed pin-to-resistor length with the last pass. Without simulation check placement alone (adjacent, no intervening part or via field). Leave electrical maximum `unverified`.

<!-- rule: TLN-06 -->
### Loads on a Series-Terminated Net
- **Action**: Put clock-type inputs only at the end of the line farthest from the driver. Route driver, resistor, then the loads in one string. Prefer one load per net.
- **Limit / Target** (physical limit): Between driver and far end the voltage waits near V/2, an invalid level, until the reflected wave has passed. For a point-to-point net the round trip must be shorter than the clock period.
- **Conditions**: Data inputs along the line are allowed only if they are sampled after the reflected wave has passed. On buses see TLN-24.
- **Exceptions / Trade-offs**: TLN-17 takes priority. Outside that class, closely grouped receivers may share the far end. If clock inputs cannot share it, use TLN-21, TLN-22 or parallel termination.
- **How to Check**: List the clock-type inputs on every series-terminated net. Each one is the last point or in the group at the end. In simulation, probe each receiver pin along the line, not only the last.

<!-- rule: TLN-07 -->
### Parallel Resistor Value and Position
- **Action**: Place the parallel resistor after the last load, close to it. Choose the value at the high end of the board's impedance tolerance.
- **Limit / Target** (rule of thumb): R = Z0,max. For 50 Ω ±10% use 55 Ω.
- **Conditions**: A mismatch then gives no reflection or a small overshoot, which adds to the signal. A resistor below Z0 gives a reflection that subtracts from the level.
- **Exceptions / Trade-offs**:
  - On current-source drivers the resistor also sets the signal level (TLN-11).
  - Trace resistance and terminator form a divider that lowers the level on long, narrow traces: [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md).
  - Under a dense package the resistor may come before the last load (TLN-13).
- **How to Check**: Follow the net from driver to end: the terminator is the last point, or TLN-13 applies. Its value is at the upper tolerance limit of Z0, except on current-source drivers.

<!-- rule: TLN-08 -->
### Termination Voltage
- **Action**: For single-resistor parallel termination to a rail, use the family's termination voltage. A ground symbol alone does not authorize ground or logic supply. For a Thevenin equivalent see TLN-09. For DDR1 clocks see TLN-29.
- **Limit / Target** (standard value, confirm in the data sheet): See the table.
- **Conditions**: Plan a separate supply and a plane or fill for Vtt: [power-integrity-and-pdn.md](./power-integrity-and-pdn.md).
- **Exceptions / Trade-offs**: One source simply shows about 50 Ω to ground at the last load. Another calls that ground symbolic. Default: Vtt. Use ground only if the data sheet of the driver gives ground as the return of its rated load.
- **How to Check**: The net at the common side of each terminator is the voltage named in the data sheet of the driver.

| Family | Supply | Vtt | Signal swing or levels |
| :--- | :--- | :--- | :--- |
| ECL | −5.2 V | −2.0 V | About 1 V |
| PECL | +5 V | +3.0 V | About 1.1 V |
| LVPECL | +3.3 V | +1.3 V | About 1.2 V |
| GTL | - | +1.2 V | +0.4 V to +1.2 V |
| BTL | - | +2.1 V | +1.1 V to +2.1 V |
| 2.2 V CMOS | +2.2 V | +1.1 V | - |
| DDR, first generation | +2.5 V | +1.25 V | - |

<!-- rule: TLN-09 -->
### Thevenin Pair
- **Action**: Where only a few lines need parallel termination, replace the Vtt supply by two resistors per line, one to the supply and one to ground. Calculate both from Vtt and Z0.
- **Limit / Target** (physical limit): Vtt = Vcc × Rdown / (Rup + Rdown) and Zt = Rup × Rdown / (Rup + Rdown). Solved: Rup = Zt × Vcc / Vtt and Rdown = Zt × Vcc / (Vcc − Vtt). Vcc = supply (V), Rup to Vcc and Rdown to ground (Ω), Zt = termination value from TLN-07 (Ω).
- **Conditions**: Example: 50 Ω to +3.0 V from a 5 V supply needs 83 Ω up and 125 Ω down.
- **Exceptions / Trade-offs**:
  - The pair draws Vcc / (Rup + Rdown) all the time, even when every driver is off. Many lines cost more power than a Vtt supply (TLN-29).
  - One source says the pair is used to reduce DC current. By the formulas above, that is true only of the driver's current, compared with one resistor of the same value to ground or to the supply. The standing current remains.
  - The same network works as a pull-up to a voltage other than the supply. Example: 220 Ω to 5 V and 330 Ω to ground on a VME backplane pull a TTL bus up to 3 V. This speeds up the slow rising edge and slows the falling edge only a little. It equals 132 Ω, so it does not match a 50 Ω line.
- **How to Check**: Put the chosen resistors back into the first two formulas. Add up the standing current of all pairs and enter it in the power budget.

<!-- rule: TLN-10 -->
### Power of Parallel Termination
- **Action**: Before you choose parallel termination for a bus, calculate its steady current and power. For wide full-swing CMOS buses use series termination, or change to a family with a small swing.
- **Limit / Target** (rule of thumb): A 3.3 V swing into 50 Ω takes nearly 0.2 W per line at logic 1, too much for many lines. Families made for parallel termination swing far less: ECL about 1 V, GTL 0.8 V, LVDS 0.4 V.
- **Conditions**: Current flows for as long as the line is at the driven level, about half the time on a clock, whatever its frequency. With series termination, power rises with the clock rate.
- **Exceptions / Trade-offs**:
  - A small swing leaves a small noise margin. Take extra care where such lines share a board with 3.3 V or 5 V CMOS.
  - Parallel termination is not always the larger consumer. In one comparison an LVDS bus at 800 MHz took a constant 151 mW, and the series-terminated bus it replaced, at 200 MHz with twice the pins, took 234 mW typical and 374 mW in heavy use.
- **How to Check**: Calculation: per line I = V / (Zout + R) to ground, or the level difference to Vtt divided by R. Multiply by the number of lines and compare with driver rating and power budget.

<!-- rule: TLN-11 -->
### Termination of LVDS and Other Pairs
- **Action**: Terminate an LVDS pair with one resistor across the two lines at the receiver. First check whether the receiver already contains it, and do not fit a second one.
- **Limit / Target** (standard value): 2 × Z0 of one line: 100 Ω for two 50 Ω lines. Two resistors of Z0 to a common reference do the same; that node carries no net current, so its connection is usually left out.
- **Conditions**: LVDS and CML drivers are current sources, so the resistor sets the signal. LVDS drives 4 mA: 100 Ω in total gives 400 mV of difference, and 90 Ω gives 360 mV. The real value is a little lower because the source is not ideal.
- **Exceptions / Trade-offs**:
  - ECL-type pairs: terminate each line in its own Z0 to Vtt.
  - A twisted-pair cable of about 100 Ω continues as two 50 Ω traces. Terminate each in half the cable impedance to the Vtt of the logic.
  - One source rejects the name differential termination: each line is still terminated in its own Z0. If the traces are close together, their impedance falls and the matching resistor and the signal shrink with it. Pair spacing and target impedance are in [crosstalk-differential-and-routing.md](./crosstalk-differential-and-routing.md).
- **How to Check**: Look in the receiver data sheet for an internal termination. Exactly one termination exists per pair, at the receiver end, and its value matches the pair as routed.

<!-- rule: TLN-12 -->
### Termination Resistor Parts and Packs
- **Action**: Use ±1% chip resistors or packs. If parallel terminators share a pack with one common pin, connect that pin to Vtt with very low inductance, give Vtt good plane capacitance there for the fast switching currents, and give the coupled noise a line in the noise budget.
- **Limit / Target** (rule of thumb): ±1% parts cost no special premium. One worked GTL budget allowed 10 mV for terminator noise.
- **Conditions**: When one line switches, its current drops a voltage across the inductance of the shared pin. This moves the far end of all other resistors in the pack. With a poor connection or too little plane capacitance the coupled noise can make signals fail.
- **Exceptions / Trade-offs**:
  - Series resistors have no common pin, so packs with separate resistors do not couple this way.
  - At gigabit rates the inductance of the resistor itself changes its impedance noticeably. Include it in the simulation, or use a termination inside the receiver.
  - Resistors buried in the Vtt plane suit only parallel termination, and only where the surface has no room: [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md). Their tolerance, given there, is many times wider than ±1%. Check the levels and reflections at both ends of it.
- **How to Check**: List packs with a common pin. Each common pin goes straight into the Vtt plane or fill, which is built as [power-integrity-and-pdn.md](./power-integrity-and-pdn.md) asks, and the noise budget has an entry for them. Gigabit models contain the parasitic values of the resistor. For buried resistors the calculation covers the lowest and the highest value.

<!-- rule: TLN-13 -->
### Terminator Before the Last Load Under a BGA
- **Action**: Where a parallel-terminated bus ends on a BGA or PGA and routing under it is short of space, you may route to the terminator first and then on to the pin. Set the longest terminator-to-pin length by simulation.
- **Limit / Target** (rule of thumb): One trace per signal under the part in place of two, up to half the wiring.
- **Conditions**: Behind the terminator the load sits at the end of an open stub, and the line sees half of Z0. If this piece is too long, the voltage at the pin doubles.
- **Exceptions / Trade-offs**: No general length is given. Lengthen the piece in the model until the waveform at the pin fails.
- **How to Check**: Compare the routed length from resistor pad to ball with the simulated maximum. Without a simulated maximum the terminator comes after the ball.

<!-- rule: TLN-14 -->
### Order of Points in a Net
- **Action**: Connect every long net as one serial string: driver at one end, loads directly on the line, no branches. Put a series resistor at the driver end or a parallel terminator at the other end.
- **Limit / Target** (rule of thumb): Orders in the table. D = driver, S = series resistor, L = load, T = parallel terminator, C = connector pin.
- **Conditions**: All nets above the length limit for their edge. Below it the order rarely matters (TLN-15).
- **Exceptions / Trade-offs**: An older guide for two-layer boards ranks the daisy chain worst for signals and the star best, because its case is a clock with equal arrival times. For buses the serial string is the default. For clocks apply TLN-17 first, then TLN-21 and TLN-22 where permitted.
- **How to Check**: Trace each constrained net on the layout and write down its order. It matches a row of the table, or a simulation covers the deviation.

| Net | Order |
| :--- | :--- |
| Series terminated | D-S-L-L-L |
| Parallel terminated | D-L-L-L-L-T |
| Large array, driver in the middle | T-L-L-L-L-D-L-L-L-L-T |
| Driven from both ends | T-D-L-L-L-L-D-T |
| Parallel terminated, driven from another board | C-L-L-L-T |
| Parallel terminated, driving another board | D-L-L-L-C |

<!-- rule: TLN-15 -->
### Setting and Locking the Pin Order
- **Action**: Set the pin order after placement, when the pin positions are known, and before routing. Do not let the tool connect a fast net by the shortest wire. Lock the order of complex nets.
- **Conditions**: Work first on long nets with three or more points. Nets with two pins need no order.
- **Exceptions / Trade-offs**:
  - Check the default rules of an automatic sequencing tool before you use it. It needs correct pin types in the library. In some tools it overwrites manual orders, so run it first and set manual orders afterwards.
  - One source skips nets shorter than the full length of the edge on the board. Default: skip only nets below the reflection limit in [critical-length-reflections-and-noise.md](./critical-length-reflections-and-noise.md), which is stricter.
  - For large memory arrays find the order with a signal integrity tool and hand it over as a fixed order.
- **How to Check**: Compare the pin order in the routed netlist with the constraint. If the tool cannot lock an order, repeat this check after each change of placement and at the end of routing.

<!-- rule: TLN-16 -->
### Stub Length
- **Action**: Route loads directly on the main line. Limit unavoidable stubs by class and fastest edge. Simulate every clock-type stub.
- **Limit / Target** (rule of thumb): Without simulation, at most 1 in/ns (25.4 mm/ns) in FR-4. This default borrows the short-line limit. A 1 in (25.4 mm) unterminated line with a 1 ns edge still rang about 1 V below ground in simulation (chart). Keep stubs shorter where possible. With simulation stay below 1/8 wavelength, about 2 in/ns (51 mm/ns) in FR-4. Use f (GHz) = 0.35 / tr for the fastest 10–90% edge in ns (CRL-02).
- **Conditions**: Main line = longest driver-to-load path. Count other branches including package leads as stubs except the separate lines below. Open stubs cancel signals at odd multiples of a quarter wavelength. In FR-4 a quarter wave is about 1500/f inches (38,000/f mm), f in MHz.
- **Exceptions / Trade-offs**:
  - The 1/8 wavelength estimate comes from the time before good simulators. It allows more than the limit for an unterminated line in [critical-length-reflections-and-noise.md](./critical-length-reflections-and-noise.md). Hence the shorter default.
  - TLN-17 forbids stubs in its entire class.
  - Count the halves of a center-driven net (TLN-19) and permitted equal clock branches (TLN-21, TLN-22) as separate lines. Isolated module branches remain stubs (TLN-28).
  - Stubs formed by via barrels: [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).
- **How to Check**: Set class stub limits in DRC and report each branch. Require length < λ/8 and filed simulations for clock-type stubs, stubs over 1 in/ns and all module stubs. Check both module populations (TLN-28).

| Fastest edge | f = 0.35 / tr | Quarter-wave stub, cancels the signal | Longest stub without simulation (excludes clock-type and module stubs) | Approximate 1/8 wave boundary, stay below even with simulation |
| :--- | :--- | :--- | :--- | :--- |
| 1.5 ns | About 230 MHz | About 6 in (152 mm) | 1.5 in (38 mm) | 3 in (76 mm) |
| 1.0 ns | 350 MHz | About 4 in (102 mm) | 1 in (25 mm) | 2 in (51 mm) |
| 0.5 ns | 700 MHz | About 2 in (51 mm) | 0.5 in (13 mm) | 1 in (25 mm) |

<!-- rule: TLN-17 -->
### Point to Point for the Fastest Nets
- **Action**: Use point-to-point paths for about 1 Gb/s or more, or edges under 0.3 ns. No intermediate loads or stubs. For multiple clock loads use a buffer with one output per load. This overrides grouping, splits and passive stars even if simulated.
- **Limit / Target** (rule of thumb): Two pins per net, no trace branches. For stubs of via barrels see TLN-16.
- **Conditions**: At these edges the leads inside an IC package are often long enough to act as a harmful stub, so any part in the middle of the net causes one.
- **Exceptions / Trade-offs**: An ESD part that [emc-emi-and-esd.md](./emc-emi-and-esd.md) asks for at a connector stays. Choose the lowest capacitance, let the trace run through its pad without a branch, and include the part in the simulation.
- **How to Check**: Verify two component pins per net, excluding inline series parts, termination parts and permitted connector ESD protection. No test points or branches.

<!-- rule: TLN-18 -->
### Spread of Loads Along a Line
- **Action**: Spread loads evenly along the main line. Do not bunch them in the middle of a net.
- **Conditions**: Stubs and groups of loads in the middle cause a step backward in the rising or falling edge, and a clock input can count it as a second clock. In one 55 Ω clock net, stubs of about 0.44 ns and 1.0 ns of delay did this. Removing the stubs cured most of it; the rest came from three loads bunched near the middle.
- **Exceptions / Trade-offs**: Another source uses a tee for grouped loads, splitting close to them. Outside TLN-17 only, permit it at the end with each branch inside TLN-16 limits. A group at the far end of a series-terminated net also follows TLN-06.
- **How to Check**: Simulate with the input capacitance of each load and look for edges that reverse between the logic thresholds at any receiver.

<!-- rule: TLN-19 -->
### Driver in the Middle and Several Drivers
- **Action**: On a parallel-terminated net that is driven from the middle, from both ends, or by drivers spread along it, put a terminator at each end. Choose a driver for the double load. For series-terminated buses see TLN-25.
- **Limit / Target** (physical limit): The driver sees two lines at once, Z0 / 2. For the level in TLN-03 use Z0 / 2 in place of Z0.
- **Conditions**: A driver in the middle shortens the delay across a large array, such as memory. It makes one net into two lines, and each needs its own termination.
- **Exceptions / Trade-offs**: The source treats drivers grouped together at one end as one driver with one terminator, but it also states that every net with several drivers needs one at each end. Default: both ends. Use one only if a simulation of the real placement shows good waveforms.
- **How to Check**: Count the terminators on each parallel-terminated net that has several drivers, bidirectional pins or its driver in the middle: two, or one with a simulation. The logic 1 calculated with Z0 / 2 is valid.

<!-- rule: TLN-20 -->
### Nets That Cross a Connector
- **Action**: Treat the parts of the net on both boards as one net, and count the terminations over all of it. On each board place them as the table shows.
- **Limit / Target** (rule of thumb): One series resistor at the driver, or a parallel terminator at the end away from the driver. Drivers at both ends need two (TLN-19).
- **Conditions**: A connector pin means that the net continues on another board.
- **How to Check**: Draw the net across both boards, with every option of the assembly. The number of terminations is right in each case, not only for one board.

| This board has | Series-terminated net | Parallel-terminated net |
| :--- | :--- | :--- |
| Connector and driver | Resistor at the driver, connector pin is the last load | No terminator here, connector pin takes its place at the end |
| Connector, no driver | Loads and connector pin in a string, no termination | Connector pin counts as the driver, terminator after the last load |

<!-- rule: TLN-21 -->
### One Driver for Two Clock Loads
- **Action**: Outside TLN-17, if two clock inputs cannot share the far end, split directly at the driver. Give equal electrical lengths and one series resistor per branch.
- **Limit / Target** (physical limit): At most two branches per series-terminated driver without further analysis. Each branch must receive at least V/2: Rs per branch ≤ Z0,min − 2 × Zout. Example: 50 Ω ±10% and Zout = 10 Ω gives 25 Ω per branch.
- **Conditions**: The driver feeds two lines, so its output impedance counts double. This needs Zout of no more than half the lowest Z0. With unequal branches the reflections return at different times and disturb each other.
- **Exceptions / Trade-offs**: One source warns against simply forking clocks, data lines or RF traces above 10 MHz. Without special measures the reflections degrade the signal and in the worst case destroy the driver, and many drivers can feed only one output. It uses a buffer for the split. The equal pair with two resistors is the exception. Split an RF signal with an RF splitter rated for its frequency.
- **How to Check**: Both resistors sit at the driver pin and no common trace runs beyond them. Compare the branch lengths and layers. Calculate Rs with the highest Zout; a negative result means a stronger driver or a buffer.

<!-- rule: TLN-22 -->
### More Than Two Clock Loads: Buffer Before Star
- **Action**: Outside TLN-17, for more than two simultaneous clock loads that cannot share the far end (TLN-06), use a fan-out buffer. Give each load a separate terminated output and equal delay.
- **Limit / Target** (physical limit): For N equal branches directly at a voltage-source driver, each with its own Rs, require Rs ≤ Z0,min − N × Zout,max. Initial total current = N × V / (N × Zout + Rs + Z0). Launching at least V/2 needs at least N × V / (2 × Z0). Three 50 Ω branches at 3.3 V need at least 99 mA at nominal impedance and 110 mA at 45 Ω. At that low limit Zout,max must be ≤15 Ω, strictly lower for positive Rs.
- **Conditions**: Two sources favor stars for equal arrival. Another rejects them because many parallel loads overload the driver. Default to a buffer to avoid that load.
- **Exceptions / Trade-offs**: A passive star outside TLN-17 requires all of these:
  - A simulation with the real driver model shows clean edges at every load. In one example a star needed a 24 mA driver where 8 mA would otherwise do.
  - All branches have nearly the same delay and the same impedance. If not, reflections pass from branch to branch, and no single resistor value works.
  - The branches meet at the driver or very near it. If a common trace feeds a junction and the branches are longer than about 0.75 in (19 mm), match the parallel branch input impedances to the common trace. Three direct 75 Ω lines without branch resistors present 25 Ω at the junction. A parallel resistor at the junction, or a change of trace impedance there, damps faster but lowers the signal.
- **How to Check**: Count simultaneous loads per output. Above two, verify buffering, permitted end grouping or simulated star. Compare delays. For stars verify worst-case launch and check simulated peak source and sink currents against driver data. Model any common trace and its junction separately, including branch resistors.

On a large board, bring a clock from an edge connector to a buffer near the center and run equal branches from there, so that arrival times differ little.

<!-- rule: TLN-23 -->
### Buffers for Heavily Loaded Slow Lines
- **Action**: Add a buffer when one clock source or data line feeds a long chain of devices, also on I2C and SPI.
- **Limit / Target** (from the data sheet): The fan-out or capacitive load rating of the output.
- **Conditions**: Each input adds capacitance. Too many of them slow the edge or pull the signal below the logic threshold.
- **Exceptions / Trade-offs**: This is a limit of load and applies to short nets too. On nets that are long for their edge TLN-22 applies as well.
- **How to Check**: Add up the input capacitance of all loads from their data sheets, plus the trace, and compare the sum with the rating of the output.

<!-- rule: TLN-24 -->
### Length of a Reflected-Wave Bus
- **Action**: On a series-terminated bus such as PCI, put no termination on the bus itself, and sample data only after the reflected wave is back at the driver. Limit the bus length so that enough of the clock period is left for logic.
- **Limit / Target** (standard value for PCI, confirm in the current specification): Usable time = clock period − 2 × round trip, one for each edge. See the table.
- **Conditions**: A faster clock does not shorten the dead time; only a shorter bus does. Design the clock distribution so that its edges fall in the time when data is good. PCI lines are nominally 55 Ω.
- **Exceptions / Trade-offs**: Useful systems of this kind are hard to build above 100 MHz. Beyond that use a parallel-terminated bus (TLN-27). In return, this is the lowest-power way of fast signaling.
- **How to Check**: Calculate the round trip of the longest path, cards included, and the usable time. On PCI at 66 and 100 MHz all parts must have input protection diodes: check the data sheets.

| PCI clock | Longest bus | Round trip | Clock period | Left for logic |
| :--- | :--- | :--- | :--- | :--- |
| 33 MHz | 30 in (762 mm) | 10 ns | 30 ns | 10 ns |
| 66 MHz | 9 in (229 mm) | 3 ns | 15 ns | 9 ns |
| 100 MHz | 5 in (127 mm) | About 2 ns | 10 ns | About 6 ns |

<!-- rule: TLN-25 -->
### Series Resistors of Drivers Along a Bus
- **Action**: On a series-terminated bus with several drivers, match each driver to what it sees: Z0 at the end of the bus, Z0 / 2 in the middle.
- **Limit / Target** (physical limit): End of the bus: Rs = Z0 − Zout. Middle: Rs = Z0 / 2 − Zout. Use the lowest Z0 (TLN-04). Example at 45 Ω with Zout = 15 Ω: 30 Ω at the end, 7.5 Ω in the middle.
- **Conditions**: A driver in the middle feeds two lines in parallel. Its Zout must be no more than Z0 / 2.
- **How to Check**: For each driver on the bus, note its position and compare its resistor with the matching formula. The same value on all drivers is wrong, unless simulation shows that it works.

<!-- rule: TLN-26 -->
### Backplane Terminations
- **Action**: On a parallel-terminated backplane bus, put one terminator at each end of the bus, on the backplane itself. With series termination put the resistors at the driver outputs on the cards and none on the backplane.
- **Conditions**: Any card can sit in any slot, so signals run both ways.
- **Exceptions / Trade-offs**:
  - Parallel terminators may move to the end cards if card positions are fixed and the two end slots are always filled. The backplane then needs no small parts.
  - A series-terminated backplane needs a clock scheme that gives each slot its edge after the data there has become good. Without it, half-level signals trigger inputs falsely.
- **How to Check**: Go through every permitted set of cards, including empty end slots. A parallel-terminated bus keeps exactly two terminators, at its ends. For series termination, compare the clock arrival at each slot with the time when data is good.

<!-- rule: TLN-27 -->
### Parallel-Terminated Buses
- **Action**: When a bus is too fast for reflected-wave switching, use a family made for parallel termination. Data is then good as the wave passes on its way out.
- **Limit / Target** (typical values of old families): Original GTL up to about 125 Mb/s per line, BTL up to about 225 Mb/s. Levels and Vtt are in TLN-08, the terminator value in TLN-07.
- **Conditions**: One driver at an end needs one terminator at the far end. Drivers elsewhere on the bus need two (TLN-19).
- **Exceptions / Trade-offs**: Loaded buses can need lines of about 30 Ω. Such lines are hard to make within tolerance ([impedance-control.md](./impedance-control.md)): ask the fab before you choose the bus. An 800 Mb/s memory chain of 28 Ω lines and 28 Ω terminators to 1.8 V also needed very tight timing and was hard to build.
- **How to Check**: Compare the bus rate with the data sheet of the driver. The fab confirms in writing any bus impedance near 30 Ω with its tolerance.

<!-- rule: TLN-28 -->
### Stubs of Plug-In Modules
- **Action**: On a shared bus permitting stubs, put a series isolation resistor on each module at its bus contact.
- **Limit / Target** (example): 22 Ω on each memory module, on a bus with 50 Ω segments, up to about 200 Mb/s per line.
- **Conditions**: The SSTL resistor isolates a potentially troublesome branch. No separate length limit is given. By default keep TLN-16 length and simulation checks. The resistor gives no exemption from TLN-17.
- **Exceptions / Trade-offs**: Well above that rate the signals at the module inputs become marginal. Change to a true parallel-terminated bus.
- **How to Check**: Verify the resistor is first after each signal contact. Simulate with all modules fitted and with the fewest allowed. Check each receiver's waveform and timing in both configurations.

<!-- rule: TLN-29 -->
### First-Generation DDR Bus
- **Action**: Route command, address and data sequentially past the modules to far-end termination. Use one differential clock pair per module.
- **Limit / Target** (example values): 2.5 V supply, 100 to 200 MHz clock, 200 to 400 Mb/s data, about 25 mA drive with Vtt.
- **Conditions**: Four registered modules buffering command and address. First-generation DDR only. For later types see Not Covered Here.
- **Exceptions / Trade-offs**:
  - The Thevenin alternative raises active signal current from 25 to 37.5 mA. Heavy-use power rises from 6.75 W to 10 W for 80 data, 24 control and 4 clock signals.
  - In standby the pairs still draw 2.5 V / 100 Ω = 25 mA each. That is about 6.8 W in all against 0.25 W with Vtt. Prefer Vtt for portable or mostly idle products. Use pairs only when eliminating Vtt justifies the added power and both active and standby budgets allow it.
- **How to Check**: Verify the last connection of each command, address and data line and check clocks separately.
  - Vtt option: about 25 Ω to 1.25 V beside the Vtt area and regulator. Check plane, capacitors and regulator per [power-integrity-and-pdn.md](./power-integrity-and-pdn.md).
  - Thevenin option: 50 Ω to 2.5 V and 50 Ω to ground, equivalent to 25 Ω at 1.25 V. No Vtt connection.
  - Either option: 120 Ω across each clock pair on its module.

<!-- rule: TLN-30 -->
### Slowest Edge That Works
- **Action**: Set selectable drivers, such as FPGA outputs, to the slowest slew rate that meets timing and logic levels. Prefer slower parts to very fast ones when speed is not needed.
- **Limit / Target** (from the data sheet): Slightly faster than the slowest edge the receiving IC accepts.
- **Conditions**: Reflections, emission and supply noise all grow with edge speed, whatever the clock rate. Simulated example, 5 in (127 mm) trace, 3.3 V falling edge, read from a chart: 10 ns and 5 ns edges are clean; at 2.5 ns the signal goes about 1.3 V below ground, at 1 ns about 2.1 V.
- **Exceptions / Trade-offs**: If the part also has a strength setting, choose no more than brings every receiver to a valid level (a default, no source value). A star or another low-impedance net can need a stronger driver (TLN-22). The setting also changes the output impedance: check TLN-03 and TLN-04 again after each change.
- **How to Check**: The pin table of each programmable part lists slew rate and strength for every output, with no output left at a fast default without a reason. The timing calculation uses the chosen setting.

<!-- rule: TLN-31 -->
### Purpose and Value of a Series Resistor
- **Action**: Note the purpose of each series resistor in the schematic and take the value from that purpose. Place a footprint in every net that may need slower edges, and fit 0 Ω if it turns out not to be needed.
- **Limit / Target** (rule of thumb): See the table.
- **Conditions**: The input of a CMOS part is a small capacitor of about 5 pF behind 5 to 40 nH of package inductance, with several megohms in parallel. Such a load rings, and resistance at the driver damps it. Do not size the resistor from the input resistance.
- **Exceptions / Trade-offs**:
  - On a line that is long for its edge the matching value comes first (TLN-04). A larger value launches less than half the voltage and delays the signal.
  - Above about 50 MHz a resistor added to slow the edge can break the timing. Treat such a net as high speed. This does not forbid matching resistors at higher clock rates.
  - Put no series resistor on the crystal (oscillator) pins of a microcontroller. The clock output of an oscillator module is a driver: treat it like any other (TLN-02, TLN-04). On reset and interrupt pins check that the function is not impaired.
- **How to Check**: Each series resistor has a purpose and a value from the matching row. For slowed edges, measure the rise time at the receiver with an oscilloscope and compare it with the slowest edge the receiver allows.

| Purpose | Value | Place |
| :--- | :--- | :--- |
| Match the line | Z0,min − Zout,max (TLN-04) | At the driver |
| Slow the edge, signals below about 50 MHz | Start at about 60 Ω and measure; longer traces need more | At the driver |
| Reduce emission from simple microcontroller I/O | See [emc-emi-and-esd.md](./emc-emi-and-esd.md) | At the microcontroller |
| Isolate the stub of a plug-in module | 22 Ω in the example of TLN-28 | At the bus contact |

<!-- rule: TLN-32 -->
### Nets That Cannot Be Terminated
- **Action**: Shorten the net or slow its edge to reach the short range. Otherwise prefer termination. If impossible, apply the checks below. Never omit mandatory cable termination (TLN-01).
- **Limit / Target** (rule of thumb): Edge length = fastest rise or fall time × signal velocity. At 6 in/ns in FR-4, 1/6 is 1 in/ns (25.4 mm/ns) and 1/4 is 1.5 in/ns (38.1 mm/ns). See [CRL-04, CRL-08 and CRL-14](./critical-length-reflections-and-noise.md).
- **Conditions**: Voltage doubles at the open end. Up to 80% can reflect again at the driver and falsely trigger nearby loads.
- **Exceptions / Trade-offs**:
  - Only ordinary short digital nets (≤ 1/6, no reflection ringing or separate control requirement) may routinely omit impedance control. Check strong drivers for overshoot even here.
  - Above 1/6 through 1/4 for non-ECL, require simulation to omit termination. One source screens lengths strictly below 1/4 based on 5 V CMOS and cautions against applying that screen to ECL. Unless control is independently required, it may be omitted here only if simulation covers the full expected uncontrolled impedance range and supports short-line treatment.
  - Above 1/4, ECL above 1/6, or confirmed reflection ringing at any length: always retain impedance control. On these unterminated lines group clock-type inputs at the open end or give them separate nets, subject to TLN-17.
- **How to Check**: Compare length with the fastest data sheet edge. For intermediate or long unterminated lines, file simulations with actual driver model and topology showing receiver peaks within ratings and reflections within allocation. Verify the complete noise budget including those reflections (CRL-18).

## Common Pitfalls, Myths & Trade-offs

<!-- rule: TLN-33 -->
### AC Termination as a General Cure
- **Action**: Do not plan AC termination, a resistor with a series capacitor at the end of the net, as the normal solution. Use series, parallel or Thevenin termination. If your rules seem to need an AC network, look for the error in the rules first.
- **Limit / Target** (rule of thumb): R = Z0. The capacitor can be found only by simulation.
- **Conditions**: The network slows the edges while it limits the overshoot. In one 5 V example with a 66 MHz clock the signal already began to look like a sine wave. Much above that rate the source expects it to lose the required swing as well. DRAM arrays show the same problem.
- **Exceptions / Trade-offs**: Another source prefers AC termination for daisy chains, because receivers along the line see no half-level step and the driver carries no steady load. Default: a parallel or Thevenin termination, if the driver can feed it. AC remains for a string of loads with a driver too weak for steady current, at a low clock rate, where the slower edge is acceptable. The examples in the sources use about 80 pF with 50 Ω and 510 pF with 43 Ω, so do not copy a value.
- **How to Check**: Each AC network has a simulation at the highest clock rate that shows full swing and an acceptable edge at every receiver, and a stated reason why no other type works.

<!-- rule: TLN-34 -->
### Clamp Diodes in Place of a Termination
- **Action**: Do not use a diode pair at the receiver, or the protection diodes inside the IC, to replace a termination. Fix the topology, the driver or the resistor.
- **Conditions**: Diodes clamp the overshoot but do not match the line, and the cost per line is high. Protection diodes that conduct can disturb neighboring inputs or damage the IC.
- **Exceptions / Trade-offs**: If they must be used, connect one from the line to each supply rail at the receiver. Use Schottky types; others turn on too slowly.
- **How to Check**: Search the schematic for diode pairs on signal nets. Each one has an ESD purpose, or is a documented exception with Schottky parts at the receiver. In simulation, replace the receiver models by their input capacitance, so that their diodes do not hide the overshoot.

<!-- rule: TLN-35 -->
### Series and Parallel Termination on the Same Net
- **Action**: With standard logic parts, use either series or parallel termination on a net, never both. Remove any "current limiting" resistor at the driver of a parallel-terminated net.
- **Limit / Target** (physical limit): With both, the load receives only V × Z0 / (Zout + Rs + Z0), and nothing doubles it. Measure V and the result from the termination voltage, not from ground. Read from a chart: an ECL net with 47 Ω in series, a 100 Ω line and 100 Ω to −2 V reached about −1.2 V at the load, where −0.8 V was needed. Check for a driver at −0.8 V, without Zout: 1.2 V × 100 / 147 = 0.8 V above −2 V.
- **Conditions**: To the line, any resistor at the driver output is a series termination, whatever its name.
- **Exceptions / Trade-offs**:
  - Video amplifiers with an emitter follower are designed for both ends: a small series resistor stops oscillation and the amplifier supplies a larger signal.
  - OC-48 drivers are designed for both ends: they are matched exactly to the line, absorb small reflections from connectors and so reduce jitter.
  - A resistor on a plug-in module (TLN-28) isolates the stub on the module from the bus. It does not count as series termination of the main line.
- **How to Check**: List all nets that have a resistor at the driver and another at the far end. Each one has a driver whose data sheet asks for both, or its resistor only isolates a module (TLN-28).

## Related Topics

- [critical-length-reflections-and-noise.md](./critical-length-reflections-and-noise.md): length limits, cause of ringing, input limits, noise budget
- [impedance-control.md](./impedance-control.md): target impedance, tolerance, trace width
- [crosstalk-differential-and-routing.md](./crosstalk-differential-and-routing.md): differential pairs, length matching
- [power-integrity-and-pdn.md](./power-integrity-and-pdn.md): Vtt supply and plane
- [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md): voltage loss in traces
- [emc-emi-and-esd.md](./emc-emi-and-esd.md): series resistors on I/O pins, emission, ESD parts
- [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md): via stubs and backdrilling
- [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md): buried resistors
- [layout-setup-and-routing-strategy.md](./layout-setup-and-routing-strategy.md): net class table

## Not Covered Here

- DDR3, DDR4, DDR5 and LPDDR: no rules on fly-by routing, byte lanes, reference voltage or calibration. TLN-29 is for the first generation only. Use the JEDEC specification and the layout guides of the controller and memory vendors.
- CAN and CAN FD: nothing on termination, transceiver position or stubs. Use ISO 11898-2 and the transceiver datasheet.
- RS-485, RS-422, RS-232: no termination position, bias or stub limits. Use TIA-485, TIA-422 and TIA-232 and the transceiver datasheet.
- I2C, SPI, UART: only buffering of long chains (TLN-23); nothing on bus capacitance, length limits, pull-up values or SPI clock termination. Use the I2C-bus specification (NXP UM10204) and the controller datasheet.
- SPI/QSPI flash, SD card, eMMC: nothing. Use the memory datasheet, the controller's hardware design guide, and the SD or JEDEC eMMC specification.
- Longest distance from driver to series resistor and from terminator to ball: only a simulation method (TLN-05, TLN-13).

## Quick Review Checklist

- [ ] Long digital nets and nets ringing from reflections have termination or TLN-32 evidence. Match RF lines by dimensions. Terminate every digital signal on a cable leaving the shielded enclosure. (TLN-01)
- [ ] The termination type fits the loads: series if all clock-type inputs are at the far end and data inputs along the line are sampled after the reflected wave, otherwise parallel or Thevenin. (TLN-02)
- [ ] For voltage sources at maximum Zout and minimum Z0, series launch ≥ V/2 even with matched drivers. Parallel levels retain noise margin. For current sources check amplitude with the termination. (TLN-03, TLN-11)
- [ ] For source matching use Rs = Z0,min − Zout,max, omit at zero and redesign if negative. For mid-bus or branch matching use TLN-25 or TLN-21 and TLN-22. Simulate all impedance corners including Rs = 0 where applicable. (TLN-04)
- [ ] Series termination resistors are adjacent to drivers and within last passing lengths. Without simulation only placement is checked. (TLN-05)
- [ ] On series-terminated nets all clock-type inputs are at the far end. (TLN-06)
- [ ] Parallel terminators come after the last load or, only where routing under a BGA or PGA is short of space, before it within a simulated length. They take the upper tolerance limit of Z0, except on current-source drivers. (TLN-07, TLN-13)
- [ ] Rail terminators use specified Vtt. Check Thevenin alternatives and DDR1 module clock resistors separately. (TLN-08, TLN-09, TLN-29)
- [ ] Thevenin pairs give the right voltage and impedance when recalculated, and their standing current is in the power budget. (TLN-09)
- [ ] Each LVDS pair has exactly one termination at the receiver, counting any inside the IC. (TLN-11)
- [ ] Terminator pack common pins go directly into a Vtt plane or fill with good plane capacitance. Budget coupling through shared termination connections even without packs. (TLN-12, TLN-29)
- [ ] The pin order of each long net matches the constraint, or a simulation covers the deviation. (TLN-14, TLN-15)
- [ ] Stubs < λ/8. Simulate clock-type stubs, those above 1 in/ns and module stubs at full and minimum populations. Only separate lines per TLN-19, TLN-21 and TLN-22 are excluded. (TLN-16, TLN-28)
- [ ] At about 1 Gb/s or more or edges under 0.3 ns, verify two points with permitted inline exceptions, no branches or test points, and one buffered output per clock load for fan-out. (TLN-17)
- [ ] Parallel-terminated nets driven from the middle, from both ends or from several places have a terminator at each end, or a simulation that allows one. (TLN-19)
- [ ] Terminations were counted over both boards of each net that crosses a connector, and over every permitted set of backplane cards. (TLN-20, TLN-26)
- [ ] Outside TLN-17, two clock branches have equal delay and separate resistors. More than two simultaneous loads use buffering, permitted end grouping or a simulated star with verified launch, peak source and sink currents and any common trace modeled. (TLN-21, TLN-22)
- [ ] The usable time of each reflected-wave bus was calculated with two round trips per clock period. (TLN-24)
- [ ] On series-terminated buses, driver impedance plus series resistor equals the lowest Z0 at the ends of the bus and half of it in the middle, unless a simulation supports another value. (TLN-25)
- [ ] The fab has confirmed every bus impedance near 30 Ω. (TLN-27)
- [ ] Slew rate and strength of every programmable output were chosen on purpose. (TLN-30)
- [ ] Each series resistor has a stated purpose, and no crystal (oscillator) pin of a microcontroller has one. (TLN-31)
- [ ] For unterminated intermediate, long or reflection-ringing digital nets, file actual-driver and topology simulations showing receiver peaks within ratings and reflections within allocation, plus a passing full noise budget. Retain impedance control unless all three conditions hold. The net is intermediate non-ECL with no reflection ringing, no independent requirement mandates control, and simulation over the full expected uncontrolled impedance range supports short-line treatment. On long or reflection-ringing lines keep clock-type inputs at open ends or on separate nets. (TLN-32, TLN-17)
- [ ] No AC network or clamp diode stands in for a termination without a stated reason, and AC networks have a simulation. (TLN-33, TLN-34)
- [ ] No net has both series and parallel termination, except where the driver is specified for it or the resistor only isolates a module. (TLN-35)
