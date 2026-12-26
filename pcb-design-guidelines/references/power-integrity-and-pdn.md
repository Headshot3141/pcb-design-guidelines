# Power Integrity and PDN

## When to Read This

- You need target impedance, ripple budget or plane capacitance for a rail.
- You must choose plane, trace or pour for power, or build a plane pair.
- You are laying out a regulator, analog supply pin, ferrite bead filter or termination supply.

**An isolation barrier overrides every rule in this file.** If a supply is isolated, no plane, fill, trace, bead or capacitor recommended here may cross or bridge the barrier: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).

Where to start:
- New board: PDN-08, then PDN-04, PDN-12, PDN-34.
- Single-ended bus or processor rail: PDN-01 to PDN-07, then PDN-09, PDN-11 to PDN-13, PDN-33. Processor core: also PDN-17, PDN-18.
- Termination supply (Vtt): PDN-19.
- Regulator and filter: PDN-20 to PDN-24.
- Sensitive or noisy supply pin: PDN-32, PDN-25 to PDN-29, PDN-35.

## Core Rules & Quantitative Guidelines

<!-- rule: PDN-01 -->
### Design Sequence for Each Rail
- **Action**: Work through every rail in the order of the list.
- **Limit / Target** (rule of thumb): Let plane capacitance cover the range above 150 MHz and discrete capacitors the range below it.
- **Conditions**: Rails that feed switching logic. Take the frequency content from the current waveforms (Fourier transform), not from the clock alone.
- **How to Check**: The rail's calculation has a number for each step, with measured impedance and ripple beside the targets.

1. Load power and current on the rail (PDN-04).
2. Largest change of load current (PDN-04), and the peak current of the lines that can switch together (PDN-06).
3. Final ripple allowance including any tighter signal noise budget (PDN-02, PDN-16, PDN-19).
4. Target impedance (PDN-03).
5. Plane capacitance needed and available (PDN-11, PDN-12).
6. Capacitors, and a model with the planes to find impedance peaks: [decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md).
7. Impedance sweep and worst-case ripple on the built board (PDN-31).

<!-- rule: PDN-02 -->
### Split of the Supply Tolerance
- **Action**: Divide the supply tolerance in the load's data sheet into separate budgets for the regulator, the DC drop and the AC ripple. Do not give the whole tolerance to ripple.
- **Limit / Target** (rule of thumb): For a total of ±5%: regulator including drift with age ±2%, DC drop ±1%, AC ripple ±2%, applied as 2% of the rail voltage peak to peak.
- **Conditions**: Most ASICs and microprocessors need ±5% including line voltage, load, temperature and manufacturing tolerance. If the data sheet gives another total, split that.
- **Exceptions / Trade-offs**:
  - The source writes ±2% peak to peak for ripple but calculates with 2% in total. Default: the smaller reading, 50 mV peak to peak on 2.5 V.
  - Another source suggests 5% ripple or less without defining the voltage convention or allocating drift and DC drop. Default to 2% peak to peak, subject to PDN-16.
  - A DDR1 termination rail uses a different split (PDN-19).
  - The split trades copper weight against regulator quality and the amount of decoupling.
- **How to Check**: Calculation. The three shares add up to no more than the data-sheet tolerance.

<!-- rule: PDN-03 -->
### Target Impedance
- **Action**: Calculate DC resistance and AC impedance targets per rail. Hold the AC target from low frequency through several clock harmonics.
- **Limit / Target** (physical limit for the formula): Z = ΔV / ΔI. ΔV is the allowed voltage change (V), ΔI the current change (A). For DC drop, ΔI is the maximum load current. For ripple, ΔI is heavy-use current minus minimum current, and ΔV is peak to peak.
- **Conditions**: Use the rail's final peak-to-peak ripple allowance (PDN-02 or PDN-19), reduced to the PDN-16 limit if tighter. Activity varies up to the clock rate, so checking the clock alone misses other frequencies.
- **Exceptions / Trade-offs**:
  - The currents are averages, summed over all loads on the rail. With several devices the target belongs to the whole rail, not to each device; with a single load, such as a core, it holds at that load.
  - Check short switching pulses separately (PDN-12). The 150 MHz crossover (PDN-07) does not shorten the impedance check. Include local plane, die and package capacitance for processor, FPGA and ASIC cores (PDN-18). Leave unsupported bands unverified (PDN-31).
  - If the power plane is the reference of fast signals, the pair should also stay below about 20 mΩ over their frequencies: [grounding-and-return-paths.md](./grounding-and-return-paths.md).
  - Count the DC drop in the voltage and the ground planes: [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md).
- **How to Check**: Calculation, then a plot of modeled or measured impedance against the target (PDN-31).

Examples (ripple peak to peak; the 2.5, 1.8 and 1.3 V rows take heavy-use current as maximum):

| Rail | DC drop budget | Current | DC resistance target | Ripple budget | Current change | AC impedance target |
|:---|:---|:---|:---|:---|:---|:---|
| 2.5 V | 25 mV | 5.9 A | 4.2 mΩ | 50 mV | 4.5 A | 11.1 mΩ |
| 1.8 V | 18 mV | 4.4 A | 4.1 mΩ | 36 mV | 1.6 A | 22.5 mΩ |
| 1.5 V core | 15 mV | 20 A | 0.75 mΩ | 30 mV | 15 A | 2.0 mΩ |
| 1.3 V core | 13 mV | 4.3 A | 3.0 mΩ | 26 mV | 2.9 A | 9.0 mΩ |

<!-- rule: PDN-04 -->
### Rail Current From Vendor Power Data
- **Action**: Turn the vendor's whole-chip power figures into maximum current and current change per rail.
- **Limit / Target** (rule of thumb for the clock share): Idc-max = P_core / Vdd, where P_core is maximum chip power minus I/O power (W) and Vdd is the core voltage (V). The clock tree of a large, fast IC takes 1/4 to 1/3 of core power, so Idc-min = 25% of Idc-max.
- **Conditions**: The clock tree always runs; the rest depends on activity. Example: 7 W total, 1.0 W I/O, 1.3 V core gives 6 W / 1.3 V = 4.62 A maximum and 1.15 A minimum.
- **Exceptions / Trade-offs**:
  - Current can fall to zero in the test or reset state, and an ASIC's I/O supply current to near zero when idle.
  - Use the right load figure: peak current for SSN (ground bounce) of the package ([critical-length-reflections-and-noise.md](./critical-length-reflections-and-noise.md)), maximum power for very high frequency decoupling, heavy-use power for low frequency decoupling and supply design.
  - Supply margin and power figures for heat: [thermal-management.md](./thermal-management.md).
- **How to Check**: The rail table lists maximum, heavy-use and minimum current, each with its operating state.

<!-- rule: PDN-05 -->
### Supply Current of One Switching Line
- **Action**: Take the current a driver draws from the line impedance and its voltage step, not from the drive rating in the data sheet. The PDN must supply the frequencies in this pulse.
- **Limit / Target** (physical limit): I = ΔV / Z0. ΔV is the voltage step launched into the line (V) and Z0 the line impedance (Ω). For a matched series-terminated line ΔV is half the supply, so I = V / (2 × Z0). The pulse lasts for the round-trip delay of the line.
- **Conditions**: On a series-terminated line supply current flows only on 0-to-1 transitions; on 1-to-0 an equal ground current flows for the same time. Example: 1.8 V HSTL into 50 Ω gives an 18 mA pulse; with a 1.0 ns line and 5 pF loads it lasts a little over 2.0 ns.
- **Exceptions / Trade-offs**: A driver rated "15 mA" at a TTL low level of 0.4 V can launch 1.6 V into 50 Ω and draw 32 mA, about twice its rating. More line capacitance (about 3.5 pF/in or 1.4 pF/cm for a 50 Ω line) means more charge and power per transition.
- **How to Check**: Calculation from Z0 and the launched step: half the supply for a matched series-terminated line, otherwise from the driver's transistor curve.

<!-- rule: PDN-06 -->
### Peak Current of a Data Bus
- **Action**: Size the PDN of an I/O rail for all bits of the widest bus switching from 0 to 1 together, however rare.
- **Limit / Target** (physical limit): Peak current = number of lines × current per line (PDN-05). See the table for matched series-terminated 50 Ω lines.
- **Conditions**: Count data, address, control and clock lines that can switch at once. Power system capacitance supplies this current (PDN-12).
- **Exceptions / Trade-offs**:
  - The peak is not a supply rating or heat figure. A 2.5 V, 133 MHz bus of 113 lines at 32 mA each peaks at 3.62 A but draws only 0.40 A DC in heavy use.
  - Lower I/O voltage and series termination cut the current per line: a 1.8 V, 200 MHz HSTL bus of 87 lines at 18 mA each peaks at 1.57 A.
  - Terminated differential signaling (LVDS) draws nearly constant current and needs very little decoupling: [critical-length-reflections-and-noise.md](./critical-length-reflections-and-noise.md).
- **How to Check**: Calculation per rail, with the line count from the netlist.

Peak current in A:

| Logic supply | 16 bits | 32 bits | 64 bits | 128 bits | 256 bits |
|:---|:---|:---|:---|:---|:---|
| 1.8 V | 0.29 | 0.58 | 1.15 | 2.30 | 4.61 |
| 2.5 V | 0.40 | 0.80 | 1.60 | 3.20 | 6.40 |
| 3.3 V | 0.53 | 1.05 | 2.10 | 4.21 | 8.42 |
| 5.0 V | 0.80 | 1.60 | 3.20 | 6.40 | 12.80 |

<!-- rule: PDN-07 -->
### Frequency Range of Each PDN Element
- **Action**: Provide every stage of charge storage from converter to small ceramic capacitors, and the plane stage where PDN-12 shows a need.
- **Limit / Target** (rule of thumb): See the table. Design as if discrete capacitors, 0402 parts included, stop helping at 150 MHz, the lowest of the sources' figures (150, 200 and 250 MHz).
- **Exceptions / Trade-offs**:
  - The sources disagree on the plane stage. One requires it above 150 to 200 MHz; another names the plane pair or on-die capacitance there. A third calls power planes rarely needed on boards of up to 4, often 6 layers, because the die holds far more capacitance. Use PDN-12 for single-ended buses and check the full impedance band in all cases.
  - On-die capacitance absorbs most of a core's clock spike (several hundred amps for a few hundred picoseconds in a large IC), but the board must still decouple the ripple left at the clock frequency.
- **How to Check**: Mark each element's range on the rail impedance plot. Check for gaps across the entire PDN-03 band, including above 150 MHz where applicable.

| Element | Useful range | Recharged from |
|:---|:---|:---|
| DC/DC converter | Below 1 mΩ from DC to about 2 kHz for a typical 1.8 V, 40 A converter; another already rises from about 100 Hz (read from chart) | Input supply |
| Bulk capacitors, 1 to 1000 µF | Up to about 10 MHz, for all parts within an area | Converter |
| Small ceramic decoupling capacitors | Up to 150 to 200 MHz, 250 MHz at most | Bulk capacitors |
| Power and ground plane pair | From about 150 MHz into the GHz range | Bulk and decoupling capacitors |
| On-die capacitance, typically 20 to 25 nF for the core of a large IC | The highest frequencies, behind the package lead inductance | Board PDN |

<!-- rule: PDN-08 -->
### Power by Plane, Trace or Pour
- **Action**: Choose by total current, layer count and need for plane capacitance, using the table. Keep the ground plane whole first. Do not use a general signal-layer pour to distribute power.
- **Limit / Target** (rule of thumb): Consider a power plane, or wide power paths on signal layers, when more than about 20 A DC must reach several devices. The figure is a board total, given without copper weight or temperature rise, not a rating of one trace, via or part.
- **Conditions**: A power plane carries current and supplies capacitance above about 150 MHz. Check both needs, the second by PDN-12.
- **Exceptions / Trade-offs**:
  - The sources disagree. Two prefer power planes; one of them warns that power traces all over the board couple and radiate high-frequency noise. Another uses wide traces below about 20 A, because two ground planes allow a return via at each layer change (PDN-34). Default: the table, with power traces short and wide over the ground plane and decoupling capacitors at each IC.
  - Local copper shapes are good practice: between capacitors and IC pins, to widen a short connection, or as a local plane under a processor or memory array (PDN-18, PDN-19).
  - Very high power may need separate bus bars.
- **How to Check**: By total current and PDN-12, the design follows its table row or states why not. No rail depends on a large signal-layer pour alone, except a local plane by PDN-18 or PDN-19.

| Board | Default |
|:---|:---|
| 2 layers | Ground on the bottom. Power as wide traces on top, with short wide shapes between capacitors and IC pins |
| 4 layers, up to about 20 A, no need by PDN-12 | Both inner layers ground. Power as wide traces on the outer layers |
| 4 layers, above about 20 A to several devices | Wide power paths on signal layers, or one inner power plane with the return path measures of PDN-34 |
| 2 or 4 layers, need by PDN-12 | Plan more layers, with a close power and ground pair (PDN-09) |
| 6 layers | No need by PDN-12: a ground plane next to each signal layer and power as wide traces, above about 20 A as for 4 layers. Otherwise a close power and ground pair, or on very small boards signal-layer fill (PDN-13) |
| More than 6 layers | Power planes, each next to a ground plane with a thin dielectric (PDN-09). Without high-current rails or a need by PDN-12, traces as for 4 layers also work |
| Sensitive analog circuits on any board | Ground plane directly under the parts and a separate power trace to each chip. No power plane under everything |

<!-- rule: PDN-09 -->
### Power and Ground Plane Pair
- **Action**: Put each power plane on the layer next to a ground plane, with a thin dielectric (more capacitance, less loop inductance) and no signal layer between them. Make the pair that feeds the largest data buses the first below the components. Place power and ground vias close to each device's supply pins. Give larger SMT parts that draw more power several vias to the plane. Via count, and pads at high-current through-hole pins: [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md).
- **Limit / Target** (rule of thumb; the lower end is a fab capability): Dielectric 3 to 10 mil (0.076 to 0.25 mm). One source ends conventional processing at 3 mil, another standard FR-4 at 2 mil (PDN-14); confirm with your fab. Plane copper is normally 0.5 or 1 oz; when to use more: [stackup-and-materials.md](./stackup-and-materials.md).
- **Conditions**: Boards with more than four layers: a four-layer board cannot have a close pair in the center.
- **Exceptions / Trade-offs**:
  - Other advice puts the pair in the center of the stackup. For the widest bus stay near the components: shorter vias.
  - If layers are reordered for crosstalk and the planes move apart, restore the lost capacitance otherwise, on very small boards with fill (PDN-13).
  - Glass plies in a thin opening: [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md).
- **How to Check**: In the stackup drawing every power plane has a neighboring ground plane at a stated dielectric thickness, or an exception applies (PDN-13, PDN-34). Larger SMT parts that draw more power have several vias to the plane.

<!-- rule: PDN-10 -->
### Several Voltages on One Plane Layer
- **Action**: Group parts by voltage, then divide one power layer into one solid area per voltage. Do not overlap two supply planes of different voltages on neighboring layers: they couple noise into each other. A ground plane next to a power plane is wanted (PDN-09).
- **Limit / Target** (rule of thumb): 100 mil (2.5 mm) between the edges of power areas, to limit coupling between them. This is no safety distance. High voltage may need more: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **Conditions**: Boards with more voltages than power layers.
- **Exceptions / Trade-offs**: If the division gets complicated, add a power or ground layer. Signals on the next layer must not cross the gaps between areas: [grounding-and-return-paths.md](./grounding-and-return-paths.md).
- **How to Check**: Overlay the pins of each voltage and the neighboring layers on the power layer. Every pin lies in its area, the gaps meet the limit, no trace crosses a gap, and no supply plane of another voltage overlaps.

<!-- rule: PDN-11 -->
### Plane Capacitance From Area and Dielectric
- **Action**: Calculate the capacitance of each power plane to ground. Reduce it for the antipads, and add the ground plane on the far side if there is one.
- **Limit / Target** (physical limit): C = 225 × εr × A / t, with C in pF, A in in², t in mil. Metric: C = 0.0885 × εr × A / d, with A in cm² and d in cm. εr is the dielectric constant. Effective area (rule of thumb): 70% under a BGA. As board average the source gives 85% in one place and 70%, typical of SMT boards, in another. Default: 70% on SMT boards until the antipads are counted.
- **Conditions**: A counts only where both planes have copper. εr changes with frequency: use the value of the actual laminate, or 4 for FR-4 without data, see [high-speed-materials-and-loss.md](./high-speed-materials-and-loss.md).
- **Exceptions / Trade-offs**: Example of a second plane, solid copper, εr = 4: 3 mil on one side gives 300 pF/in², 9 mil through two signal layers on the other adds 100 pF/in².
- **How to Check**: Calculation from the stackup. Compare with each plane measured to ground on the bare board with an ordinary capacitance meter. Example: 12 in × 18 in (305 × 457 mm) at 400 pF/in² and 85% gives 73 nF, which is about 22 mΩ at 100 MHz from 1 / (2π × f × C).

Calculated for εr = 4, one ground plane:

| Dielectric | Solid planes (pF/in²) | Solid planes (pF/cm²) | 85% effective (pF/in²) | 70% effective (pF/in²) |
|:---|:---|:---|:---|:---|
| 2 mil (0.051 mm) | 450 | 70 | 380 | 315 |
| 3 mil (0.076 mm) | 300 | 47 | 255 | 210 |
| 4 mil (0.10 mm) | 225 | 35 | 190 | 160 |
| 5 mil (0.13 mm) | 180 | 28 | 155 | 125 |
| 10 mil (0.25 mm) | 90 | 14 | 77 | 63 |
| 15 mil (0.38 mm) | 60 | 9 | 51 | 42 |
| 20 mil (0.51 mm) | 45 | 7 | 38 | 32 |

<!-- rule: PDN-12 -->
### Plane Capacitance Needed by a Single-Ended Bus
- **Action**: For each I/O rail, compare the capacitance of all lines that can switch from 0 to 1 together with the plane capacitance.
- **Limit / Target** (rule of thumb, on the conservative side): C_plane ≈ C_lines × V / ΔV. C_lines sums switching lines and loads, V is supply voltage. ΔV is the lowest expected pre-switch voltage minus the floor of the final PDN-03 ripple window including PDN-16. Without a known positive allowance this calculation cannot establish compliance. At 2% available downward, C_plane ≈ 50 × C_lines.
- **Conditions**: Skip this bus calculation only on rails without single-ended buses. The first two buses below switch in about 2 ns and 1.2 ns. Above 2.5 ns (10–90% rise time), estimated signal bandwidth (0.35 / rise time) falls below 140 MHz. This does not bound supply current spectra. Use the fastest rise time the part can produce into a transmission line, not a slower value measured into a large test capacitor: the part of the 1.2 ns bus can switch in less than 0.5 ns. The supply pulse of one 100 MHz driver with a rise time of about 300 ps still has content near 2.9 GHz (read from chart). Use about 3.5 pF/in (1.4 pF/cm) for a 50 Ω line, or a field solver.
- **Exceptions / Trade-offs**: The formula is approximate. A 3D plane model driven by the current pulse is most precise. If plane capacitance falls short, demonstrate compliance with impedance and ripple limits or use more plane area, a thinner dielectric, more pairs, fill (PDN-13) or differential signaling.
- **How to Check**: Repeat with the built stackup. Before relying on discrete capacitors alone, verify the switching spectrum, rail impedance and worst-case simultaneous switching ripple (PDN-01, PDN-31). A board stable at low but unreliable at high data rates can have too little plane capacitance, or SSN (ground bounce) in the IC package.

Worked example: 32 bits, 6 in (152 mm) long, one 2 pF load each. Per line 6 × 3.5 + 2 = 23 pF, for all lines 736 pF. On 2.5 V, starting at the top of a 50 mV peak-to-peak window allows 50 mV downward. That requires 36.8 nF or about 175 in² (1130 cm²) of one 3 mil pair at 70% effective area. A centered start allows 25 mV, requiring 73.6 nF or about 350 in² (2260 cm²).

| Case | Plane capacitance | Ripple on Vcc |
|:---|:---|:---|
| 64-bit, 2.5 V bus, measured | 24 nF | about 150 mV, called near the limit for 2.5 V logic; three times the budget of PDN-02 |
| 80-bit, 2.5 V DDR bus, measured | 140 nF | too small to see easily |
| 256-bit bus, 3 in (76 mm) long, stackup error | 100 pF/in² (16 pF/cm²) built, 1000 pF/in² (155 pF/cm²) needed | 232 mV; failures at high data rate until corrected |

<!-- rule: PDN-13 -->
### Signal-Layer Fill as Plane Capacitance
- **Action**: Fill signal layers with power or ground for capacitance only when PDN-12 shows too little and closer or additional pairs are not possible. Put ground fill next to a power plane and power fill next to a ground plane. Connect every fill area to its plane with vias.
- **Limit / Target** (example values): On a very small six-layer card, fill raised the capacitance from 500 pF to 4100 pF.
- **Conditions**: Mainly very small boards whose few planes lie far apart. Typical case: signal, Vcc, signal, signal, ground, signal. Fill unrouted areas of layers 1 and 3 with ground, 4 and 6 with Vcc.
- **Exceptions / Trade-offs**:
  - The sources disagree. One uses fill to gain capacitance, which brought the small six-layer card below the emission limit. Another recommends pours in open areas of any layer for copper balance; tied to power or ground they also add capacitance. Others reject habitual flooding: it does not solve crosstalk, and flooding every layer at random is usually bad practice for copper balance. Default: fill for capacitance only if PDN-12 needs it. Separate cases: local planes (PDN-18, PDN-19), and ground fill on the sparse side of a core against warping: [stackup-and-materials.md](./stackup-and-materials.md).
  - A floating pour, and at several GHz even a well-stitched one, can be worse than none: [grounding-and-return-paths.md](./grounding-and-return-paths.md).
  - A 3 mil pair in addition to fill more than doubles what fill alone gives. In two example stackups: 210 pF/in² (33 pF/cm²) with fill only, 485 (75) with one pair plus fill, 910 to 920 (about 140) with two.
- **How to Check**: A DRC finds no copper without a net or vias. By calculation, fill added for capacitance meets PDN-12, and without it the rail does not.

<!-- rule: PDN-14 -->
### Thin and High-Dk Plane Dielectrics
- **Action**: If a standard FR-4 pair cannot reach the capacitance from PDN-12, consider an ultra-thin core, preferably one with a high-Dk ceramic filler such as barium titanate.
- **Limit / Target** (fab capability; confirm with your fab and the material supplier): See the table.
- **Exceptions / Trade-offs**: Expected gains, given without figures: lower PDN impedance, damped resonance, lower emissions and fewer discrete capacitors. Thin and filled materials cost more, and many force sequential lamination. Material data and processes: [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md).
- **How to Check**: Ask the fab for its stocked thin cores, their need for sequential lamination and guaranteed capacitance per area.

| Dielectric between planes (Dk at 1 MHz) | Capacitance per area, solid planes |
|:---|:---|
| Standard laminate, 3 mil (0.076 mm), Dk 4.1 | about 49 pF/cm² (0.31 nF/in²) |
| Standard FR-4 at its limit, 2 mil (0.051 mm), Dk 3.8 | about 68 pF/cm² (0.43 nF/in²) |
| Unfilled thin core, about 1 mil (25 µm), Dk 3.5 to 4 | about 125 to 145 pF/cm² (0.8 to 0.9 nF/in²) |
| Thin core, 0.31 to 0.48 mil (8 to 12 µm), Dk 3.5 to 4.4 | about 0.26 to 0.51 nF/cm² (1.6 to 3.2 nF/in²) |
| Filled core, 0.31 to 0.55 mil (8 to 14 µm), Dk about 10 to 21 | about 0.7 to 1.6 nF/cm² (4.6 to 10 nF/in²) |
| Filled core, 0.24 mil (6 µm), Dk 21 | about 3.2 nF/cm² (20 nF/in²) |

<!-- rule: PDN-15 -->
### Plane Pair Resonance
- **Action**: Model power/ground or ground/ground pairs as open-ended lines. For design use the longest cavity dimension. Keep the clock and in-band harmonics away from power pair half-wave impedance peaks.
- **Limit / Target** (physical limit): In FR-4 the first half-wave resonance is f = 3 / Len, with f in GHz and Len in inches (76 / Len with Len in mm). The first quarter-wave point, where the impedance is low, is at half that frequency. High impedance repeats at multiples of the half-wave frequency.
- **Conditions**: Based on a signal speed of about 6 in/ns (152 mm/ns). Signals excite the cavity when they change reference planes without a nearby return via. A signal bandwidth (about 0.35 / rise time) far below the first resonance excites little cavity noise.
- **Exceptions / Trade-offs**: More decoupling capacitors move the first peaks but do not remove the resonances (PDN-33). The peak between capacitors and plane capacitance is a separate effect: [decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md).
- **How to Check**: Calculation for each plane pair, compared with the clock and with its harmonics up to about 0.35 / rise time. Example: a 3 in (76 mm) cavity resonates at 1 GHz; a 1 ns edge reaches only about 350 MHz.

Bare 10.3 × 4.0 in (262 × 102 mm) board without capacitors. Full length gives about 291 MHz. To reproduce the test calculation below use 9.70 in (246 mm) from coax to far end, giving 309.3 MHz.

| Resonance | Calculated (MHz) | Measured (MHz) | Measured impedance (Ω) |
|:---|:---|:---|:---|
| 1/4 wave | 154.6 | 154 | 0.008 |
| 1/2 wave | 309.3 | 303 | 1.290 |
| 3/4 wave | 463.9 | 460 | 0.016 |
| 1 wave | 618.6 | 606 | 0.840 |

<!-- rule: PDN-16 -->
### Rail Ripple as Signal Noise
- **Action**: Set the ripple limit of an I/O rail from the share of the noise budget left for ripple, and count the full ripple as noise on every line at logic 1. Use the smaller of this limit and the ripple share from PDN-02.
- **Limit / Target** (physical limit): A CMOS output at logic 1 connects the line to the rail, so ripple reaches the line without attenuation.
- **Conditions**: CMOS and any logic whose output connects to the rail. Ripple on a power plane also couples into signals routed over it.
- **Exceptions / Trade-offs**: Any wire that leaves the product and is tied to the rail, directly or through a driver at logic 1, radiates the ripple. This is a common cause of high emissions: [emc-emi-and-esd.md](./emc-emi-and-esd.md). Noise budget: [critical-length-reflections-and-noise.md](./critical-length-reflections-and-noise.md).
- **How to Check**: The noise budget contains rail ripple at its full value. Outputs that leave the board are listed with their rail.

<!-- rule: PDN-17 -->
### Intermediate Voltage and On-Board Conversion
- **Action**: For high-current, low-voltage loads, bring a higher voltage onto the board and convert it next to the loads. Do not bring the low voltage from a chassis supply.
- **Limit / Target** (standard values): 48 V, 24 V or 12 V as the intermediate voltage. High-end equipment uses 48 V DC.
- **Conditions**: The copper for the low voltage would be impractical. Typical: a board of several hundred watts with processors or FPGAs, whose low-voltage supplies deliver up to 50 A per board.
- **Exceptions / Trade-offs**: Lower current cuts the loss in connectors, cables and traces. Spacing for the higher voltage and isolation of the converter: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **How to Check**: Compare connector current and DC drop at both voltages with the budget in PDN-02.

<!-- rule: PDN-18 -->
### Local Core Supply and Local Plane
- **Action**: Give each microprocessor its own local core supply. Form the core plane as fill on signal layers under the chip if no full plane is free.
- **Limit / Target** (example values): An area of 4 in × 4 in (102 × 102 mm) is reasonable to obtain and gives about 3.5 nF at 222 pF/in² (34 pF/cm²), with ground 6 mil (0.15 mm) above and 7 mil (0.18 mm) below.
- **Conditions**: The chip's signals must fit on only two layers directly under it.
- **Exceptions / Trade-offs**: A local supply is easy to adjust when a later processor changes the core voltage. The core also relies on die and package capacitance (PDN-07).
- **How to Check**: Calculate the local capacitance (PDN-11) and compare the modeled impedance with the target from PDN-03.

<!-- rule: PDN-19 -->
### Termination Supply (Vtt)
- **Action**: Use the logic family's Vtt per [transmission-lines-and-terminations.md](./transmission-lines-and-terminations.md). Connect Vtt terminators directly to a low-inductance plane or fill adjacent to ground. Its capacitance supplies fast currents and limits coupling through Vtt. For 2.5 V DDR1, size the regulator to source and sink full termination current. Connect half the Vtt capacitors to ground and half to the I/O supply plane.
- **Limit / Target** (rule of thumb): For 2.5 V DDR1, track half the I/O supply. At 1.25 V allow 1% (12.5 mV) DC drop and 4% (50 mV peak to peak per PDN-02) ripple. Tracking matters more than absolute voltage. No regulation share.
- **Conditions**: Buses with parallel termination to a supply. The figures come from first-generation DDR (2.5 V), now obsolete: do not use them for later memory types. For ECL, PECL, LVPECL, GTL and BTL the sources give no tolerance split or division of the capacitors: follow the driver's data sheet, also for the current direction of the ECL types. GTL and BTL drivers are open drain or open collector, so there Vtt only feeds the pull-up resistors.
- **Exceptions / Trade-offs**: On a DDR1 rail with all capacitors to ground, transients between I/O supply and Vtt return through two capacitor sets in series. For only a few lines, a resistor pair per line avoids the Vtt rail at more power (same file).
- **How to Check**: Verify family voltage and source/sink ratings against actual loads. Count capacitors to each plane for DDR1. Check each Vtt termination for a direct connection to Vtt copper adjacent to ground.

DDR1 at 25 mA per signal. Vtt carries 600 mA (24 control/address) + 2000 mA (80 data) = 2.6 A. I/O includes 100 mA for clocks, totaling 2.7 A. Use Vtt's own maximum for DC (12.5 mV / 2.6 A ≈ 4.8 mΩ) and its swing for AC (50 mV / 2.6 A ≈ 19.2 mΩ). The published 4.6 mΩ uses 2.7 A without explaining the extra Vtt load.

If no plane is free for Vtt, route the memory array on two signal layers and fill others under it so that Vtt has ground on both sides. Example: 5 in × 7 in (127 × 178 mm), 6 mil and 7 mil (0.15 and 0.18 mm) from ground, gives 7.8 nF at 222 pF/in² (34 pF/cm²). The planes in the memory modules about double this.

<!-- rule: PDN-20 -->
### Switching Regulator Layout and Parts
- **Action**: Lay out a switching regulator as its data sheet or application note shows, with as many of the suggested parts as possible. Copy position, number, type and value of the capacitors. Place the feedback resistors as close to the IC as possible.
- **Limit / Target** (from the data sheet): Check that the data-sheet ripple is still acceptable after a small derating.
- **Conditions**: Depart from the note only with a defensible reason. For non-standard use, ask the manufacturer or simulate with its model and real, non-ideal parts.
- **Exceptions / Trade-offs**: Long feedback traces add inductance and pick up noise. Use soft start if available: it lowers startup noise and stress on the input source. A snubber near the switching transistor reduces emissions but costs efficiency: weigh the loss first.
- **How to Check**: Compare capacitors, inductor and feedback parts with the application note. List each difference with its reason.

<!-- rule: PDN-21 -->
### Separation Around Switching Supplies
- **Action**: Route nothing under a switching supply except its own traces, and nothing under other sensitive circuits, unless a solid ground plane lies between. Keep the supply away from sensitive analog parts, antennas, RF signals, high-speed digital parts and other switching supplies. Use a shielded inductor.
- **Conditions**: Fast edges at the switching node couple into traces below it.
- **Exceptions / Trade-offs**:
  - Under an isolated supply the ground plane and all traces, the supply's own included, stop at the barrier: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
  - A processor needs its supply nearby (PDN-17). Place the supply as a closed group of its own beside the processor group, never mixed into it: [placement-and-floorplanning.md](./placement-and-floorplanning.md).
  - A shielded inductor saturates earlier than the same part without a shield, so check its maximum current.
  - Put nearby inductors at right angles to each other.
  - A higher switching frequency allows a smaller inductor at slightly lower efficiency.
- **How to Check**: Display all layers under each supply and sensitive circuit. Any foreign trace there has a full ground plane between, and no copper crosses an isolation barrier. Compare the inductor's saturation current with the peak current.

<!-- rule: PDN-22 -->
### Regulator Input and Output Capacitors
- **Action**: Place separate input and output filter capacitors beside each regulator, apart from IC decoupling.
- **Limit / Target** (rule of thumb, if the data sheet gives nothing else): Input ≥22 µF. Output default is one 22 µF ceramic, including for LDOs. Typical LDO values span 1 to 50 µF, with 10 to 22 µF convenient. Use 10 µF alone only with part guidance. No extra 22 µF is then implied.
- **Conditions**:
  - Follow the data sheet first. If ceramic ESR falls below the LDO minimum, substitute a compliant type to avoid oscillation.
  - Rate each capacitor for at least twice the voltage on its own side of the regulator, see [decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md). In a step-down regulator the input side carries the higher voltage.
- **Exceptions / Trade-offs**: Too small an output capacitor may allow oscillation, with noise that can exceed 1 V. Too large a one can draw so much inrush current that the regulator shuts off. Limits on rail capacitance and inrush: same file.
- **How to Check**: Check placement, ratings, capacitance and ESR. Without part limits leave stability unverified.

<!-- rule: PDN-23 -->
### Output Filter of a Switching Supply
- **Action**: Size the output inductor and capacitor so the filter pole lies well below the switching frequency.
- **Limit / Target** (physical limit for formula, rule of thumb for ratio): Pole at most 1/10 of switching frequency. f = 1 / (2π × √(L × C)), or 159 kHz / √(L × C) (L in µH, C in µF). At 10 times the pole frequency, 1% (-40 dB) remains.
- **Conditions**:
  - Typical inductor about 10 µH, switching about 5 to 500 kHz. Converter IC data sheet comes first (PDN-20).
  - Electrolytic and tantalum capacitors are polarized and can explode if reversed; mark polarity on the board: [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md).
  - Check voltage rating (PDN-22). Run every tantalum capacitor at no more than half its rating, transients included (for polymer types a default), and at 70°C ambient or less: tantalum oxide types can fail as a short and catch fire, see [reliability-and-dfr.md](./reliability-and-dfr.md).
- **Exceptions / Trade-offs**: Too large a capacitor can trip turn-on over-current protection (supply shuts off and retries); soft start reduces this.
- **How to Check**: Calculate, or check converter IC application-note L and C values. Example: 50 kHz switching needs a 5 kHz pole, so 10 µH needs at least 100 µF (usually electrolytic or tantalum). Check polarity mark and rating (PDN-22); for tantalum, verify voltage with transients and 70°C ambient limit.

<!-- rule: PDN-24 -->
### Linear Regulator as Last Stage
- **Action**: For a quiet rail, let a switching supply do the large voltage step and put a low-dropout regulator (LDO) right before the ICs it feeds.
- **Limit / Target** (rule of thumb): Power supply rejection ratio (PSRR) of at least 40 dB, which leaves 1% of the input noise or less. LDOs with 40 to 50 dB or more are common.
- **Conditions**: The input must stay above the output by at least the dropout voltage. A linear regulator's own noise is typically below 5% of that of a switching supply.
- **Exceptions / Trade-offs**: Less efficiency, more heat. Keep the LDO input voltage only as high as needed; heat: [thermal-management.md](./thermal-management.md).
- **How to Check**: Read the PSRR for the dropout voltage used and multiply the input ripple by it (40 dB = 1/100). The LDO sits beside the ICs it feeds.

<!-- rule: PDN-25 -->
### When to Use a Supply Ferrite Bead
- **Action**: Add a bead only for a purpose named in the table, not on every power pin.
- **Limit / Target** (rule of thumb): For a sensitive pin, use a bead only up to about 100 mA of pin current.
- **Conditions**: A bead keeps noise from passing from one side to the other. Noise an IC makes on its own rail needs decoupling capacitors instead.
- **Exceptions / Trade-offs**:
  - The bead's DC resistance lowers the pin voltage: 0.5 Ω at 1 A drops 0.5 V.
  - The sources disagree: one recommends a bead on microcontroller supplies, on two- and four-layer boards, to lower emissions; another only at low-current sensitive pins. Each holds for its purpose. Default: no purpose, no bead.
- **How to Check**: Each bead in the schematic has a note with its purpose and peak current. Compare measurements with and without it.

| Purpose | Where |
|:---|:---|
| Keep board noise out of a sensitive, low-current pin (AVCC, Vref) | In series with the pin, with the capacitor on the IC side |
| Keep the RF current of a microcontroller off the supply wiring | In +V close to the microcontroller |
| Keep switching noise inside a switching supply | On the supply output, generally with one capacitor on each side. Follow the regulator data sheet |

<!-- rule: PDN-26 -->
### Arrangement of a Bead Filter
- **Action**: Let the current pass the bead first, then the decoupling capacitors. Connect the capacitor from the IC pin to ground with a short, low-inductance path. Never put a bead, jumper or other series part between an IC pin and its decoupling capacitor.
- **Limit / Target** (rule of thumb): To filter a sensitive pin, use as large a capacitor as is practical with low mounting inductance, generally about 22 µF ceramic. To contain the noise of a microcontroller, use 0.1 µF or 0.01 µF on its side of the bead and 1000 pF on the supply side.
- **Conditions**: To contain an IC's noise, place the bead as close as possible to it, so that the noisy conductor is short. Mount a leaded bead with its body toward the noisy IC and its exposed lead toward the supply.
- **Exceptions / Trade-offs**:
  - Ground the 1000 pF capacitor to the microcontroller ground. If that ground is very noisy, the capacitor can couple the noise back onto the supply.
  - On four-layer boards include it at first, and remove it only if emission tests show it is not needed.
  - The damping resistor of PDN-27 is allowed: it sits in the path of the larger capacitor to ground, and a small capacitor stays directly at the rail.
  - To split one supply into several nets, use a 0 Ω jumper upstream of the capacitors.
- **How to Check**: On the layout the supply path runs rail, bead, capacitor, pin; a further capacitor before the bead is allowed.

<!-- rule: PDN-27 -->
### Pole and Damping of a Bead Filter
- **Action**: Calculate pole and damping. For ringing add resistance in the larger capacitor branch only.
- **Limit / Target** (physical limit for the formulas, rule of thumb for the values): L = Z / (2π × f), pole = 1 / (2π × √(L × C)), Q = √(L / C) / R. Aim for Q ≈ 1. Treat bead impedance Z at f as inductive. For one ideal capacitor C, R is the bead's series resistance.
- **Conditions**: This simple model falls 40 dB per decade above the pole. At 2 kΩ, 30 MHz take L ≈ 10 µH. With 22 µF the pole is near 10 kHz. Q = 1 needs 0.67 Ω versus 0.5 Ω typical bead DC resistance. This estimate neglects capacitor ESR.
- **Exceptions / Trade-offs**: Damping network on the load side of the bead: 1 to 3 Ω in series with a capacitor in the µF range, and beside it a capacitor in the nF range directly from rail to ground. The resistor carries no DC, so it causes no DC drop. A power inductor has low loss and does not damp the filter as a bead does.
- **How to Check**: Compare pole with noise frequency. With significant ESR, multiple branches or much nearby capacitance, simulate actual parts and check prototype ringing. The separate damping resistor cannot simply be added to R.

<!-- rule: PDN-28 -->
### Current Rating of Beads and Inductors in Supplies
- **Action**: Choose a bead rated for power, not one meant for signals. Calculate its voltage drop at the highest current the load can draw, not the nominal current. Take the impedance from the curve for the DC current actually flowing.
- **Limit / Target** (rule of thumb): Derate the bead's maximum current by a factor of 5. A load that surges to 200 mA then needs a bead rated for 1 A.
- **Conditions**: Check the current against temperature curve at the highest temperature of the design.
- **Exceptions / Trade-offs**:
  - DC current lowers the peak impedance and moves it to a higher frequency; in some cases small current changes alter the performance almost tenfold. Many data-sheet curves assume zero DC current.
  - In a supply filter, use an inductor with low series resistance (ESR), and only below its self-resonant frequency; above it the part acts as a capacitor. One 47 µH inductor reaches it near 17 MHz (read from chart).
  - Choosing a bead by its frequency curve: [emc-emi-and-esd.md](./emc-emi-and-esd.md).
- **How to Check**: Calculation: peak current × DC resistance against the voltage margin, and 5 × peak current against the rating.

<!-- rule: PDN-29 -->
### Analog Supply Pins of an On-Chip Converter
- **Action**: For an A/D converter inside a microcontroller, you may tie the analog supply pin to the digital one if the power distribution is well made. Otherwise filter it (PDN-26). In both cases connect the analog and digital ground pins to the one ground plane: [grounding-and-return-paths.md](./grounding-and-return-paths.md).
- **Conditions**: Well made means short, wide power traces, power routed over ground, a ground plane (or on a two-layer board a solid ground area) under the microcontroller, and signal returns under the signals. Trace proportions: [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md).
- **Exceptions / Trade-offs**:
  - The sources disagree. One ties the supply pins together, because noise and emissions then change little. Another filters AVCC and Vref against board noise. Default: tie them only if the data sheet allows it and all four conditions hold.
  - The reference pin needs no treatment for emissions, because its clocked current is very small. For board noise see PDN-25.
- **How to Check**: Read the data sheet's rules on the analog supply, and check the four layout conditions on the plot. Analog and digital ground pins share one net.

<!-- rule: PDN-30 -->
### Output Resistance of a Supply
- **Action**: Measure the output resistance of an unknown supply or output pin with a load resistor. Do not short the output, and do not infer the resistance from the current rating.
- **Limit / Target** (physical limit for the formula): R_th = R_load × (V_th − V_load) / V_load. V_th is the open-circuit voltage, V_load the voltage with the resistor R_load connected. Simple AC-DC converters, batteries and signal sources typically have 0.2 to 10 Ω.
- **Conditions**: Only for low-voltage outputs isolated from mains. Hazardous voltages need the rules of the applicable safety standard first: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md). Start with 50 to 100 Ω. The drop should be easy to measure but at most half of V_th. Use a resistor rated for V_th² / R_load: 12 V across 50 Ω is 2.9 W.
- **Exceptions / Trade-offs**: The model is first-order. Current limiting makes it wrong near short-circuit current. If the 50 Ω input of an oscilloscope is the load, keep the source at or below 5 V rms (0.5 W).
- **How to Check**: Example: 5.15 V open and 4.93 V into 50 Ω give 2.2 Ω. Multiply by the load current and compare the sag with the budget in PDN-02.

<!-- rule: PDN-31 -->
### PDN Verification on the Built Board
- **Action**: Order two extra boards for impedance sweeps. Verify rail impedance and worst-case assembled ripple separately.
- **Limit / Target** (project targets): Impedance at or below the AC target of PDN-03 over the range given there, peak-to-peak ripple within the share of PDN-02 (Vtt: PDN-19) and, on I/O rails, the limit of PDN-16.
- **Conditions**: Use two separate coax connections to the plane pair, one to drive and one to sense, each with 50 Ω termination: shared leads would hide the milliohms. Z = 25 Ω × 10^(dB / 20), with dB = 20 × log(measured voltage / source voltage). Valid when Z is much smaller than 25 Ω. A reading of −40 dB is 0.25 Ω.
- **Exceptions / Trade-offs**: An ordinary capacitance meter works at low frequency: only for bare plane capacitance.
- **How to Check**: Compare the modeled or measured rail at the load against PDN-03. Use the same configuration and observation point as the target. Where the converter, package or die matters, include its model or matching measurements before judging those frequencies. Leave unsupported bands unverified.

1. Bare board diagnostic. Measure each plane pair's capacitance and sweep impedance.
2. Repeat with only decoupling capacitors. Compare with the board model and target where those elements alone must meet it. Neither sweep establishes complete rail performance.
3. Assembled board: run code that switches the data buses from 0 to 1, and measure the ripple on each rail.
4. Assembled board: take processors from standby to active and back, and measure again.

## Common Pitfalls, Myths & Trade-offs

<!-- rule: PDN-32 -->
### Adding Parts Before the Noise Source Is Known
- **Action**: Find the noise source before you add a part: the remedies differ.
- **How to Check**: For each added filter part, name the row of the table it belongs to.

| Noise | Remedy |
|:---|:---|
| Regulator noise on its own output | Filter capacitor at the regulator (PDN-22), with a bead if needed (PDN-25) |
| IC switching noise on its own supply pins | Low-inductance decoupling capacitors close to the pins |
| IC switching noise on the board supply | Bead near that IC, capacitor on the IC side (PDN-25, PDN-26) |
| Board rail noise that reaches a sensitive pin | Filter between the rail and the pin (PDN-26) |

<!-- rule: PDN-33 -->
### More Capacitors Against Fast Ripple or Plane Resonance
- **Action**: Do not try to cure fast bus ripple or plane resonance with more discrete capacitors. Against ripple, add plane capacitance (PDN-12) and check the stackup that was actually built. Against plane resonance, keep the clock and its harmonics away from the resonances (PDN-15).
- **Limit / Target** (measured example): On a test board extra capacitors had very little effect above 300 MHz. For design keep the 150 MHz limit of PDN-07.
- **Conditions**: Even a 10 nF 0603 capacitor resonates near 50 MHz and is of no use at a few hundred MHz.
- **Exceptions / Trade-offs**: More capacitors do move the first impedance peak above 100 MHz. On the test board of PDN-15, doubling the capacitor set in [decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md) moved it from 147 to 205 MHz and lowered it from 380 to 330 mΩ.
- **How to Check**: If the ripple frequency is above 150 MHz, calculate the plane capacitance (PDN-12) and the plane resonances (PDN-15) before adding parts.

<!-- rule: PDN-34 -->
### Power Plane Inside a 4-Layer Board
- **Action**: Do not make an inner layer of a 4-layer board a power plane just for high-frequency capacitance or by habit. Use ground on both inner layers and wide power traces.
- **Conditions**: Signals change between layers 1 and 4, and the total distributed current is below about 20 A. With two ground planes a return via beside each signal via closes the path; to a power plane it would be a short circuit.
- **Exceptions / Trade-offs**:
  - Other sources prefer power planes in general, see PDN-08.
  - A close pair in the middle is good on boards with more layers. Planes far apart add little: 45 pF/in² (7 pF/cm²) at 20 mil (0.51 mm).
  - One source holds that on-die capacitance far exceeds what planes can add; measured bus ripple contradicts this for wide fast buses, so run PDN-12 first.
  - If you do need the power plane, add capacitors between the planes at the layer changes. They are a poor substitute for return vias (several times the loop inductance). Figures and placement: [grounding-and-return-paths.md](./grounding-and-return-paths.md).
- **How to Check**: If layer 2 or 3 is power, the design notes show more than about 20 A or another reason, not capacitance or habit, and each group of signal vias between layers 1 and 4 has a capacitor between the planes nearby.

<!-- rule: PDN-35 -->
### Ferrite in a Ground Connection
- **Action**: Never put a ferrite bead in series with a ground pin or ground connection of an IC, even if a reference design shows it.
- **Exceptions / Trade-offs**: No exception. The bead greatly increases SSN (ground bounce) on every signal whose return shares that pin.
- **How to Check**: Search the schematic for beads with an end on a ground net. None may lie in the return path of an IC.

## Related Topics

- [decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md): capacitors, inrush
- [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md): trace width, vias, DC drop
- [stackup-and-materials.md](./stackup-and-materials.md): layer order, copper
- [grounding-and-return-paths.md](./grounding-and-return-paths.md): splits, layer changes, pours
- [high-speed-materials-and-loss.md](./high-speed-materials-and-loss.md): laminate Dk
- [critical-length-reflections-and-noise.md](./critical-length-reflections-and-noise.md): noise budget, SSN
- [transmission-lines-and-terminations.md](./transmission-lines-and-terminations.md): Vtt value
- [emc-emi-and-esd.md](./emc-emi-and-esd.md): emissions, beads
- [thermal-management.md](./thermal-management.md): regulator heat
- [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md): voltage spacing, isolation
- [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md): glass plies
- [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md): embedded capacitance
- [placement-and-floorplanning.md](./placement-and-floorplanning.md): supply zones
- [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md): polarity marks
- [reliability-and-dfr.md](./reliability-and-dfr.md): tantalum derating

## Not Covered Here

The sources give little or nothing on:
- Switching regulator hot loop, converter layout, placement and keepouts beyond PDN-20 to PDN-23: regulator datasheet layout section and vendor notes.
- Gate drive and power stage layout: gate driver and MOSFET datasheet layout sections, vendor notes.
- LDO layout (input capacitor distance, thermal copper, noise pin routing): LDO datasheet layout section.
- Battery and charger layout: charger and fuel-gauge IC datasheets, cell maker's rules, IEC 62133.
- ADC layout beyond PDN-26 and PDN-29: ADC datasheet layout section and vendor notes.
- Embedded resistors, capacitors and inductors: [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md).
- Inrush, soft start and hot plug circuits: hot-swap controller datasheet.
- Supply filtering of PLLs and clock generators: their datasheet layout section.

## Quick Review Checklist

- [ ] Every rail has budgets for regulator, DC drop and peak-to-peak ripple within the data-sheet tolerance; DDR1 Vtt has its own split. (PDN-02, PDN-19)
- [ ] Every logic rail lists maximum, heavy-use and minimum current. DC uses the maximum. AC uses heavy-use minus minimum and the final ripple budget, including any tighter I/O noise limit, from low frequency through several clock harmonics. (PDN-03, PDN-04, PDN-07, PDN-16)
- [ ] The peak current of the widest single-ended bus is calculated from line impedance and voltage step, not driver rating. (PDN-05, PDN-06)
- [ ] Each rail follows the PDN-08 table or has a stated reason. None relies on a large signal-layer pour alone, except a local plane by PDN-18 or PDN-19. (PDN-08)
- [ ] Above four layers, every power plane is next to a ground plane with a thin dielectric, or the lost capacitance is restored (by fill only where no closer or additional pair is possible). On 4 layers, a power plane has a stated reason other than capacitance or habit, with capacitors between the planes at signal layer changes. (PDN-09, PDN-13, PDN-34)
- [ ] Power areas on one layer are at least 100 mil (2.5 mm) apart, more where the voltage requires it, and no supply planes of different voltages overlap on neighboring layers. (PDN-10)
- [ ] For every single-ended bus compare plane capacitance after antipads with the need from simultaneous switching and available downward excursion. If capacitance falls short, correct the design or show the rail meets both impedance and ripple limits by modeling or measurement. (PDN-11, PDN-12)
- [ ] Signal-layer fill for capacitance is justified by calculation, opposite in polarity to the nearest plane, and nowhere unconnected. (PDN-13)
- [ ] No clock or clock harmonic within the signal bandwidth falls on a half-wave resonance of a power plane pair. (PDN-15)
- [ ] Vtt matches the family and regulator ratings cover actual loads. Vtt terminators connect directly to a low-inductance Vtt plane or fill adjacent to ground. For 2.5 V DDR1 the regulator sources and sinks full current and Vtt capacitors split equally between ground and I/O supply. (PDN-19)
- [ ] Switching regulator layout matches the application note, or each difference has a reason. (PDN-20)
- [ ] No unrelated trace runs under a switching supply or sensitive circuit without a full ground plane between. Under an isolated supply, plane and traces stop at the barrier. (PDN-21)
- [ ] Each regulator has nearby input and output capacitors rated for twice their respective voltages or more. Values follow part guidance or PDN-22 defaults. Output ESR meets part limits. (PDN-22)
- [ ] Electrolytic and tantalum capacitors have polarity marks; tantalum runs at no more than half its voltage rating, transients included, and at 70°C ambient or less. (PDN-23)
- [ ] Keep a direct pin-to-capacitor path, after the bead if fitted. For bead damping put the resistor only in the larger capacitor branch with a small capacitor directly across the rail. (PDN-26, PDN-27)
- [ ] Each supply bead has a stated purpose, a rating of at least 5 times the peak current and an acceptable drop at that current. At a sensitive pin it carries no more than about 100 mA. (PDN-25, PDN-28)
- [ ] No ferrite is in series with an IC ground pin or ground connection. (PDN-35)
- [ ] Order two extra boards and plan bare and capacitor-only sweeps. Record both when built. Verify complete rail impedance at the load against PDN-03 and measure assembled worst-case ripple against its final limit separately. Leave unsupported bands unverified. (PDN-31)
