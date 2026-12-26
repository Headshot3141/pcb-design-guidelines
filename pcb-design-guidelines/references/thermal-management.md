# Thermal Management

## When to Read This

- Placing or routing a part of about 1 W or more, or with exposed pad, thermal slug, or thermal balls.
- Sizing copper planes, thermal vias, or thermal reliefs.
- Estimating board power, or whether the board can shed it.
- Adding a heat sink, chassis contact, gap filler, or RF shield as a heat path.

Where to start:
- Exposed pad (QFN, power pad): THM-10 to THM-14, then THM-05, THM-07, THM-27.
- Regulator, MOSFET, or converter module: THM-32 to THM-34, then THM-05.
- Layout review: checklist, then THM-08, THM-13, THM-15, THM-17.
- Can this board shed its heat: THM-01, THM-03, THM-19, THM-31.

## Core Rules & Quantitative Guidelines

<!-- rule: THM-01 -->
### Board Power Budget for Thermal Analysis
- **Action**: Total the board power in a spreadsheet with one row per component and columns per rail for heavy, typical, and minimum use. Include power supply losses. Use typical use power, not maximum power, for system thermal analysis.
- **Limit / Target** (rule of thumb): Using maximum power for thermal design or supply sizing can overdesign the system by a factor of 3. Input power per supply = load power / supply efficiency.
- **Conditions**: Maximum power is a diagnostic case where every bit toggles on every clock. Heavy use is the most that normal operation sustains for short periods. Typical use applies the typical duty cycle. It is for the system total, not for the heat path of a single hot part.
- **Exceptions / Trade-offs**:
  - Other uses: peak current for SSN (ground bounce) of a package ([critical-length-reflections-and-noise.md](./critical-length-reflections-and-noise.md)), maximum power for very high frequency decoupling, heavy use for low frequency decoupling and supply design ([power-integrity-and-pdn.md](./power-integrity-and-pdn.md)).
  - Supply rating: by default at least 10 percent above the rail's heavy-use load, not its typical load. The sources disagree on the base: one budgets from the minimum and maximum of each component, the other from heavy use, because all buses cannot run at their maximum at once. Start from component maxima only where no heavy-use figure exists.
  - The 10 percent does not cover derating. The output current target of a regulator IC needs about a quarter more than the highest load, and MOSFETs have targets too: [reliability-and-dfr.md](./reliability-and-dfr.md). The larger rating wins.
  - Count heat from traces, planes, connectors, and sometimes neighboring assemblies.
- **How to Check**: Calculation. Total input power equals load plus supply loss, the duty cycle behind "typical" matches real use, and each supply delivers at least 1.1 times its heavy-use load, or more where derating targets ask for it.

Example, small computer motherboard with a graphics chip:

| Rail | Efficiency | Heavy load / loss (W) | Typical load / loss (W) | Minimum load / loss (W) |
| :--- | :--- | :--- | :--- | :--- |
| 2.5 V | 88% | 14.8 / 2.0 | 9.3 / 1.3 | 3.6 / 0.5 |
| 1.8 V | 86% | 8.0 / 1.3 | 6.6 / 1.1 | 5.1 / 0.8 |
| 1.3 V core | 75% | 6.0 / 2.0 | 4.0 / 1.3 | 2.0 / 0.7 |
| Total input power | | 34.1 | 23.6 | 12.7 |

<!-- rule: THM-02 -->
### I/O Driver Power From Load Capacitance and Activity
- **Action**: Estimate capacitive-load driver power per line, multiply by the number of lines, then derate by activity. Assign the result to the chip that dissipates it.
- **Limit / Target** (physical limit; activity factors rule of thumb): Clock line P = C × V² × F. Data line at maximum toggle rate, changing once per clock cycle (on the rising edge only): P = ½ × C × V² × F. P is power in W, C load capacitance in F, V the I/O supply in V, F clock frequency in Hz. Heavy or typical use = maximum × transition probability × maximum sustainable or typical duty cycle.
- **Conditions**: 2.5 V bus example. Transition probabilities are 100% clock, 25% address and 50% data. Heavy use assumes 100% duty for all three. A cached processor typically uses its external bus at most half the time. The typical column therefore uses 50% duty for address and data. Clock duty stays 100%.
- **Exceptions / Trade-offs**:
  - On a bidirectional bus the processor's data drivers dissipate nothing during reads.
  - LVDS link power divides between driver and terminating resistor, usually inside the receiver. The split does not matter if both chips have identical transmit and receive sides.
  - Lower-voltage series-terminated I/O cuts power even at a higher clock rate (table; the two buses also differ in load and line count).
- **How to Check**: Calculation. Reference case: 50 pF, 2.5 V, 133 MHz gives 41.6 mW for a clock line, 20.8 mW for a data line.

| Bus | Signal group (lines) | Maximum (mW) | Heavy (mW) | Typical (mW) |
| :--- | :--- | :--- | :--- | :--- |
| 2.5 V, 133 MHz, 50 pF per line | Clock (1) | 41.6 | 41.6 | 41.6 |
| | Address (40) | 831.3 | 207.8 | 103.9 |
| | Data (72) | 1496.3 | 748.1 | 374.1 |
| | Total | 2369 | 998 | 520 |
| 1.8 V HSTL, 200 MHz, 36 pF per line | Clock (1) | 23.3 | 23.3 | 23.3 |
| | Control (18) | 210.0 | 40.9 | 24.1 |
| | Data (68) | 793.2 | 309.3 | 186.4 |
| | Total | 1026 | 374 | 234 |

HSTL case: transition probability 50% for control and data, duty cycle 39% (control) and 78% (data) for heavy use, 23% and 47% for typical use. When the 2.5 V bus idles, only the 41.6 mW clock driver remains.

<!-- rule: THM-03 -->
### Board Area Feasibility in Natural Convection
- **Action**: Before layout, compare the power budget with the best case for the board area. If the budget is near or above the best case, plan airflow, a larger board, or conduction to the chassis.
- **Limit / Target** (physical limit, best case): See the table. No practical board reaches these figures. Rise is that of the board above ambient, not of the component.
- **Conditions**: Horizontal board, unobstructed natural convection, 25°C ambient, no significant hot surfaces nearby, perfectly even power, convection plus radiation.
- **Exceptions / Trade-offs**: Vertical orientation and lower altitude improve convection. Ducting tends to help in forced air. Smaller boards convect more efficiently per unit area, but total dissipation still rises with area. The table shows what a board can shed, not what its parts tolerate. Take the allowed rise from the hottest ambient and the most sensitive part, often a tantalum or film capacitor ([reliability-and-dfr.md](./reliability-and-dfr.md)).
- **How to Check**: Calculation, comparing the typical total board power (THM-01) with the table at the allowed rise. The 40°C and 80°C columns are approximate chart readings.

| Board size, cm (in) | Power (W) at 40°C rise | Power (W) at 80°C rise | Rise at 50 W |
| :--- | :--- | :--- | :--- |
| 10 × 10 (3.9 × 3.9) | 10.5 | 25 | not realistic |
| 15 × 15 (5.9 × 5.9) | 22 | 52 | 80°C |
| 20 × 20 (7.9 × 7.9) | 38 | 90 | 50°C |

<!-- rule: THM-04 -->
### Convection and Radiation Heat Loss
- **Action**: Include both convection and radiation when estimating heat loss. Where radiation matters, leave surfaces covered with solder mask, which radiates far better than bare copper.
- **Limit / Target** (physical limit; emissivities are typical values): Convection q = h × A × (T_surface − T_ambient). Radiation q = ε × σ × A × (T_surface⁴ − T_ambient⁴). Emissivity ε is 0.85 to 0.95 for solder mask and 0.1 to 0.3 for an exposed copper trace, depending on roughness and oxidation.
- **Conditions**: q is heat flow (W), h the convection coefficient (W/m²-K), A surface area (m²), T_surface and T_ambient the average surface and ambient air temperatures, σ = 5.67 × 10⁻⁸ W/m²-K⁴. Use kelvin in the radiation formula.
- **Exceptions / Trade-offs**: The radiation formula ignores heat absorbed from hot objects nearby, such as power supplies.
- **How to Check**: Calculation, or simulation (THM-22) when h is unknown.

<!-- rule: THM-05 -->
### Copper Spreading Area for Hot Parts
- **Action**: Treat the board as a heat sink soldered to the part. Put a wide copper area or solid plane under and in contact with the part, and extend it as far as voltage spacing allows. Keep the largest plane area close to the part, with no large thermal resistance between them. If one plane is not enough, stitch several together with thermal vias.
- **Limit / Target** (rule of thumb): Consider a dedicated spreading area for parts dissipating about 1 W or more (no basis stated; default: the part's own maximum, THM-32). Where a BGA has both power and ground thermal balls, spread heat into at least two planes. A well-designed board can carry up to 60 to 95 percent of the heat.
- **Conditions**: That range needs all of these: large spreading planes, a sparsely populated board, long traces between components, and enough space between boards in a rack for convection.
- **Exceptions / Trade-offs**:
  - Spreading copper has the potential of the pad it cools. Keep the voltage spacing to other nets, on the same layer and through the dielectric, and stay out of isolation gaps: CLR-04, CLR-07 and CLR-10 in [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
  - Trace length matters most when the plane is small. The best plane size and shape is part specific.
- **How to Check**: Visual inspection of each hot part: connected copper on every layer meant to spread its heat, with no neck between part and plane, and with the voltage spacing to other nets on that and the facing layers. Compare with the supplier's recommended thermal plane.

Example: 12 × 12 mm (0.47 × 0.47 in) chip scale BGA with 49 thermal balls over a continuous plane. Approximate chart readings.

| Plane side, mm (in) | θ_ja (°C/W), 15 mm (0.6 in) traces | θ_ja (°C/W), 25 mm (1 in) traces |
| :--- | :--- | :--- |
| 16 (0.6) | 65 | 47 |
| 25 (1) | 58.5 | 43 |
| 50 (2) | 38 | 34.5 |
| 75 (3) | 30.5 | 30 |
| 104 (4.1) | 28 | 27.5 |

θ_ja is the effective thermal resistance from junction to ambient air.

<!-- rule: THM-06 -->
### Conduction Paths and Material Conductivity
- **Action**: Evaluate how heat travels through the board, even in small tabletop or portable equipment. Carry heat in copper. Do not rely on laminate or solder mask to spread it.
- **Limit / Target** (physical limit; table typical values): One-dimensional conduction q = (k × A / l) × (T1 − T2). Effective in-plane conductivity k_effective = Σ(k_i × t_i) / Σ(t_i). A 1.57 mm (62 mil) FR-4 board with one solid 0.036 mm (1.4 mil) plane has about 8.9 W/m-°C, solid copper 386.
- **Conditions**: q is heat flow (W), k thermal conductivity, A cross-section area, l path length, T1 and T2 the end temperatures, k_i and t_i conductivity and thickness of layer i. The in-plane formula holds only for uncut planes. Table values apply near 25°C. Find other data for operation above 85°C or below −25°C.
- **Exceptions / Trade-offs**: Through a thin dielectric the path is short and the area large, so FR-4 still passes useful heat from a pad to the plane directly below (THM-11). Changing from FR-4 to polyimide gains little. IPC-4101 has sheets for filled, thermally conductive dielectrics, see [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md).
- **How to Check**: Calculate k_effective from the stackup table. The 8.9 case counts copper only: the FR-4 term raises it to about 9.3 to 9.7 W/m-°C.

| Material | k (W/m-°C) |
| :--- | :--- |
| Copper, pure | 386 (the examples in THM-12 and THM-28 use 389 and 380) |
| Copper alloy EFTEC-64T | 301 |
| Silicon | 110 to 149 |
| IC encapsulant | 0.6 to 1.0 |
| FR-4, in-plane | 0.6 to 0.85, about 0.49 measured |
| FR-4, through the thickness | 0.25 to 0.3, about 0.30 measured |
| Polyimide laminate, measured | about 0.54 in-plane, 0.33 through |
| Solder mask | 0.15 to 0.5 |
| Air | about 0.026 |

In-plane, the typical and measured FR-4 values disagree. Measured values are from one laminate each. Default to the lower one, and use vendor data when the result matters.

<!-- rule: THM-07 -->
### Thermal Plane Copper Thickness
- **Action**: Use the thickest copper you can for thermal planes. If a plane must be 0.5 oz, pair it with a second thermal plane to get an effective 1 oz.
- **Limit / Target** (rule of thumb): Expect little further gain once all heat-spreading planes together exceed 2.8 oz, about 96 µm (3.8 mil).
- **Exceptions / Trade-offs**: Thick copper limits fine-pitch etching. Copper weight choices: [stackup-and-materials.md](./stackup-and-materials.md).
- **How to Check**: Add up the copper weights of the connected planes in the stackup table. Confirm finished copper weights with your fab.

<!-- rule: THM-08 -->
### Thermal Plane Continuity
- **Action**: Keep any plane that cools a part continuous. Do not run a continuous isolation gap, such as a quiet-island moat, across it.
- **Limit / Target** (rule of thumb): A 1 mm (39 mil) FR-4 gap has about the same thermal resistance as 1000 mm (39 in) of copper plane. In one model a single 0.25 mm (10 mil) gap halfway down the plane caused a 29°C drop across the gap and raised the part by 33°C, from 98°C to 131°C.
- **Conditions**: The model used a 7 × 7 mm (0.28 × 0.28 in) part with a soldered exposed pad.
- **Exceptions / Trade-offs**:
  - Never bridge a galvanic isolation gap with copper to improve cooling: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
  - A deliberate cut is valid when power parts that tolerate heat, such as regulators rated for 150°C junction temperature, overheat nearby digital parts through the board. It cools the digital parts and heats the power parts. Check the current capacity of the copper left for the power parts, see [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md).
  - Such a cut is also a gap in a reference plane. No trace on a neighboring layer may cross it, except over a copper neck joining the two parts. This and plane splits for noise: [grounding-and-return-paths.md](./grounding-and-return-paths.md).
- **How to Check**: View each thermal plane alone, outward from the hot part. Each slot or moat across it is an isolation barrier, or a deliberate cut that is checked for current and that no trace on a neighboring layer crosses, except over a neck.

<!-- rule: THM-09 -->
### Traces as Heat Spreaders
- **Action**: Use wide, thick traces within electrical limits. Run directly to thermal vias, side rails or chassis screws where available. Otherwise use available length to spread heat.
- **Limit / Target** (rule of thumb): In the example, gains diminished beyond about 15 mm (0.6 in). This sets no minimum length.
- **Conditions**: The model was an 8-pin SOIC dissipating 1 W on a single-layer, 1.57 mm (62 mil) FR-4 board.
- **Exceptions / Trade-offs**: Electrical limits such as the delay budget come first: [critical-length-reflections-and-noise.md](./critical-length-reflections-and-noise.md). Fine-pitch etching limits trace thickness. A trace led to a chassis screw connects its net to the chassis (THM-19).
- **How to Check**: Inspect each hot pin for available copper and a direct heat path. Assess shorter connections by the resulting temperature (THM-22). Do not add detours to reach 15 mm.

| Trace length, mm (in) | Rise over ambient, °C (approximate chart reading) |
| :--- | :--- |
| 2.5 (0.1) | 236 |
| 6.3 (0.25) | 210 |
| 12.7 (0.5) | 180 |
| 25.4 (1) | 171 |

<!-- rule: THM-10 -->
### Exposed Pad Heat Path
- **Action**: Solder every exposed pad, slug, and thermal ball to a copper landing. Make the landing large and follow the component supplier's guidance. Connect it through thermal vias to a buried plane, usually ground or power, that is continuous over a large area. Clear the vias from planes on other nets by the spacing the voltage needs. Add a landing on the bottom side if an indirect heat sink might be attached there.
- **Conditions**: QFN and other exposed-pad packages, BGAs with thermal balls, and other large hot devices such as microprocessors and ASICs.
- **Exceptions / Trade-offs**: A top heat sink does not replace this path when the chip calls for thermal vias. Never remove the solder under the pad to cure a part that floats in reflow. Reduce the paste volume and divide it into small windows, see [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md).
- **How to Check**: Visual inspection of the landing (against the supplier's guidance), vias, and plane connection. On planes of other nets, the gap around each via meets the voltage spacing and the fab's minimum, measured as in CLR-18 of [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).

<!-- rule: THM-11 -->
### Thermal Via Count and Geometry
- **Action**: Use a large landing with a large ground plane directly below. Follow the package datasheet pattern first (THM-10), including any specified drill and pitch. Apply defaults only to unspecified details.
- **Limit / Target** (rule of thumb for geometry and count, fab capability for the cost limit): Exposed-pad fallback pitch 1.0 to 1.2 mm (39 to 47 mil) center to center. Use 1.2 mm where 1 oz planes of other nets need copper between antipads (VIA-23). Copper plating ≥0.025 mm (about 1 mil). At least one via per BGA thermal ball. Confirm drill, plating and surcharge with the fab.
- **Conditions**: Example: 3 × 3 vias under a 28-lead QFN. Library drills of 8 mil (0.2 mm) or smaller can cost extra. Retain a specified 8 mil drill. Resolve fab conflicts with the supplier.
- **Exceptions / Trade-offs**:
  - Where free to choose, enlarge small library drills to 13 mil (0.33 mm) for lower resistance (THM-12) and to avoid surcharges. Common 0.3 mm (12 mil) also works if cost is acceptable.
  - One source maximizes density within mechanical limits, though a small array suffices in its example. Another favors fewer vias than recommended for easier assembly since much heat crosses the dielectric. Without a pattern fill the landing at the stated pitch. Reduce count only where permitted and supported by calculation (THM-12) or simulation (THM-22).
  - RF parts: keep all vias, because they are the low inductance ground path.
  - Build-up (HDI) boards: use nested vias to reach the thermal plane or, if not allowed, the shortest possible path between vias. Drill sizes above: through-hole vias. HDI via structures: [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md), general drill and pad limits: [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).
- **How to Check**: Check count, pitch, drill and plating against the datasheet then applicable defaults. Verify a large plane below, one or more vias per thermal ball and justification for reductions. Keep all RF vias.

<!-- rule: THM-12 -->
### Thermal Via Resistance and Plating Thickness
- **Action**: Calculate the resistance of one via, then combine the array as parallel resistors. If that is not enough, prefer a larger drill and thicker plating. Have the plating thickness checked by polishing parallel to the board surface: a vertical section that misses the exact center of the via gives a wrong value.
- **Limit / Target** (physical limit): θ_via = l / (k × π × ((d/2)² − ((d − 2t)/2)²)). Array: 1/R_total = Σ(1/R_i), so n identical vias give θ_via / n. A 0.3 mm (12 mil) drill, 0.38 mm (15 mil) long, gives 45°C/W with 0.025 mm (about 1 mil) plating and 73°C/W with 0.015 mm (0.6 mil).
- **Conditions**: θ_via is in °C/W, l the via length from landing to spreading plane (mm), k the conductivity of copper (0.389 W/mm-°C), d the drill diameter (mm), t the plating thickness on the hole wall, one side (mm), R_i the resistance of via i. Conduction through the dielectric and the fill is ignored.
- **Exceptions / Trade-offs**: Gains shrink fast. A 4 × 4 array of the 45°C/W vias totals 2.8°C/W, and doubling to 32 saves only another 1.4°C/W.
- **How to Check**: Calculation, using the 45°C/W case as a reference. Question for the fab: guaranteed minimum barrel plating, and how it is measured.

<!-- rule: THM-13 -->
### Thermal Via Plane Connection
- **Action**: Connect thermal vias to the spreading plane with solid copper. Never use spokes on a thermal via. Put a copper ring on the exit side of the via to anchor it.
- **Conditions**: Thermal vias, and any other via where heat flow has no effect on soldering. A solid connection also gives the smallest via footprint.
- **Exceptions / Trade-offs**: Ordinary solder-pad vias follow THM-15. Thermal vias stay solid even where solder can reach them (fill per THM-14). Solid ties to large planes complicate hand soldering, see [prototype-bring-up-and-rework.md](./prototype-bring-up-and-rework.md).
- **How to Check**: Plane-connect rule set to direct for thermal vias. Visual inspection for a copper ring at the exit side of each through-hole one.

<!-- rule: THM-14 -->
### Thermal Via Filling
- **Action**: Fill through-hole thermal vias with solder, epoxy, or solder mask. If the fill itself must carry heat, choose a product highly loaded with a good conductor such as silver or copper.
- **Conditions**: Through-hole thermal vias, where solder from thermal joints or thermal balls can reach the hole. The ban on through-hole vias in solder pads with automated assembly excepts exposed-pad landings: its own source puts thermal vias under a QFN.
- **Exceptions / Trade-offs**: One source accepts large unplugged vias, but compares heat transfer only. Default: fill, because an unfilled via can wick solder and leave an open or a reliability hazard. Default under an exposed pad or thermal ball: nonconductive fill, plated over (VFP-13). Solder mask ink shrinks as a plug, and a one-sided plug can trap corrosive chemistry. These limits, the complete fill that immersion silver needs, vias in pads, and fill materials are in [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md). Before paying for solid copper fill see THM-26.
- **How to Check**: The fabrication or assembly notes name the fill for each thermal via that solder can reach. Ask the fab which fill it supports at the chosen drill size.

<!-- rule: THM-15 -->
### Where to Use Thermal Relief
- **Action**: Use relief for soldered pins and pads tied to planes, large pours or wide traces, subject to the heat-path exceptions below. Limit planes per soldered hole where feasible.
- **Conditions**: Most important for hand soldering. It also helps wave and reflow soldering and against tombstoning, see [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md).
- **Exceptions / Trade-offs**:
  - No relief on the heat path of a hot part: thermal vias (THM-13), its spreading copper (THM-05, THM-09), and the surface pads and vias around converter power pins (THM-34).
  - Surface mount power pads: one source rejects relief there. The others use it on every pad joined to large copper, because the copper draws off soldering heat and small parts can tombstone. Default: relief where the pad or its via joins the copper directly, a solid via where a trace as in the table separates it from the pad.
  - Pads in a small pour at an IC: one source always wants relief on the power pour to the decoupling capacitors, on the ground pour under the IC only if necessary. Default: relief on both.
  - Trace as relief: the same source credits a 6 mil (0.15 mm) and a 20 mil (0.5 mm) wide trace with the effect, both 20 mil long. Default: accept both. The narrow one isolates better (THM-16), the wide one suits ground connections.
  - Each connected plane draws heat from a soldered hole even through a relief, and thick boards with many copper layers fill worse with solder.
  - To avoid a cold solder joint, split a wide conductor at a pin, for example 50 mil (1.27 mm), into narrower ones on different layers.
  - Relief spokes add negligible electrical resistance, see [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md).
- **How to Check**: Inspect every layer against the table, and count the planes on each soldered hole. On the heat path of a hot part, only the pin hole of a converter power pin (THM-34) has spokes.

| Connection to a plane or large copper | Relief? |
| :--- | :--- |
| Through-hole pin soldered in the hole | Yes |
| Component pad joined directly to a pour, plane, or wide trace | Yes, unless this is the heat path of a hot part |
| Ordinary via inside a solder pad, e.g. decoupling capacitor ground | Yes, except heat-path vias below |
| Ordinary via very close to a solder pad | Yes, except heat-path vias below |
| Via joined to the pad by a trace at least 20 mil (0.5 mm) long, best 6 mil (0.15 mm) and at most 20 mil (0.5 mm) wide | No, the trace is the relief |
| Via from a signal trace to a plane, no solder pad nearby | No |
| Via between signal layers | No |
| Thermal via under an exposed pad or thermal ball | No |
| Vias in the surface pad around a converter power pin (THM-34) | No |

<!-- rule: THM-16 -->
### Thermal Relief Geometry
- **Action**: Draw the relief as a copper-free gap around the pad crossed by narrow spokes. For more thermal isolation, narrow the spokes and the pad's annular ring, and widen the gap.
- **Limit / Target** (rule of thumb for spoke size and count, fab capability for the minimum): Typical is four spokes, each 10 mil (0.25 mm) wide across a 10 mil (0.25 mm) gap. Use at least three, except as below. The floor is the fab's no-extra-charge minimum feature, typically 6 mil (0.15 mm) for spoke width, spoke length, and annular ring. Default: these values hold up to 1 oz copper. On thicker copper, spoke width and gap follow the minimum for that weight, see [dfm-and-fabrication.md](./dfm-and-fabrication.md). Confirm with your fab.
- **Conditions**: Together the spokes must carry the pin's current within the allowed temperature rise, see [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md).
- **Exceptions / Trade-offs**: One source always asks for at least three spokes. Another uses two at the plated hole of a leaded power pin, on opposite sides of the pad, each no wider than 10 mil (0.25 mm) at a 75 mil (1.9 mm) hole, because the pad then needs only drill diameter plus manufacturing tolerance. Size the outside of its gap like a normal antipad, see VIA-22 in [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md). Default: two only at such pins, after checking the current. Wider spokes let more heat through and make soldering harder.
- **How to Check**: DRC minimum line width set to the fab minimum for the copper weight, minimum spoke count three (two at listed leaded power pins). In dense pin fields, look for spokes cut off from the plane by nearby clearances, which DRC may miss.

<!-- rule: THM-17 -->
### Spacing Between Hot Parts
- **Action**: Spread dissipating parts so the power is as even as possible over the board. On a double-sided board, do not place two hot parts back to back, because they sink heat into each other. Place power resistors where their heat does not affect other circuits, with room for a possible heat sink.
- **Limit / Target** (rule of thumb): In the example, going from 50 to 8 mm adds 30 percent to the rise over ambient, most of it below 25 mm.
- **Conditions**: Four small devices on a 100 × 100 mm (3.9 × 3.9 in) board with two buried planes, 25°C ambient.
- **Exceptions / Trade-offs**: Once power is evenly spread, further moves stop helping (THM-19). PTC resettable fuses react to nearby heat, see [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md). Placement priorities: [placement-and-floorplanning.md](./placement-and-floorplanning.md).
- **How to Check**: Plot part power on the floorplan and look for clusters. Overlay both board sides to find hot parts back to back. Check what stands next to each power resistor.

| Spacing, mm (in) | Maximum part temperature |
| :--- | :--- |
| 50 (2.0) | 81.6°C |
| 25 (1.0) | 84.4°C |
| 12.5 (0.5) | 92.9°C |
| 8 (0.3) | 98.4°C |

<!-- rule: THM-18 -->
### Placement in the Airflow
- **Action**: In forced air put hot parts as far upstream as possible where fans or vents cool best. Air speeds up between tall obstructions. Keep tall parts and cables clear of cooling paths.
- **Limit / Target** (rule of thumb): Air can easily rise 10 to 30°C just past a high-power part such as a microprocessor, power amplifier, or regulator block.
- **Conditions**: For natural convection the source warns against “bottom center” without specifying board orientation or face. Mark gravity on the installed board drawing. On a vertical board the lower central region and on a horizontal board the underside center are possible readings only. Assess actual airflow and temperature (THM-22).
- **Exceptions / Trade-offs**: Avoid the leeward side of blockages and the area just downstream of other high-power parts. Check whether a part must stay accessible. Count heat leaving through plug-in cables only as margin. Vents in a metal enclosure are many small round holes, not slots, with the size limit in [emc-emi-and-esd.md](./emc-emi-and-esd.md).
- **How to Check**: Mark airflow and obstructions including cables, RF shields, daughter cards, brackets, air filters, capacitors, transformers, memory modules, regulators and hard drives. Check that users cannot cover the vents and allow for dust buildup. Leave ambiguous placement unverified without orientation and cooling evidence.

<!-- rule: THM-19 -->
### Thermal Saturation and Heat Conduction to the Chassis
- **Action**: Once power is evenly spread and further layout changes no longer cool the parts, the board is thermally saturated. Then change the airflow, board size, or orientation. If parts are still too hot at the highest airflow available, add a conduction path to the chassis: screws, gap filler (THM-20), connectors, or side rails.
- **Limit / Target** (physical limit; gain rule of thumb): A saturated board is limited by its total dissipation, see THM-03. In one example, a thermal screw from a hard drive board to its enclosure gave a 10 percent thermal improvement (quantity not stated).
- **Conditions**: Saturation depends on air velocity, ducting or shrouding, hot surfaces around the board, altitude, and orientation. Prefer a metal chassis. A plastic one is usually a poor spreader unless an aluminum plate is molded in.
- **Exceptions / Trade-offs**:
  - The gain depends strongly on the enclosure and the distance from screw to hot part.
  - A plated screw site also connects its plane's net to a metal chassis. Decide the electrical bond with [grounding-and-return-paths.md](./grounding-and-return-paths.md).
  - Never let a screw, stand-off, filler, or rail bridge an isolation barrier or enter its gap, see [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **How to Check**: The board is saturated if layout changes between simulation runs no longer lower temperatures. Inspect each chassis path:
  - Screw site: plated hole, connection to the thermal plane, contact area for screw and stand-off, as close to the hot part as the keepout around the screw allows ([clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md)). Ceramic capacitors near the hole: [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md).
  - Edge connector, backplane socket, or edge guide: thermal planes extended into as large a contact or clamping area as possible. Some military boards use a thick copper core clamped by a cooled card cage rail.
  - Net of each contact: meant to be bonded to the chassis, with no barrier bridged.

<!-- rule: THM-20 -->
### Thermal Interface Materials and Gap Fillers
- **Action**: Leave no air between heat source and thermal path. Choose thermal interface material (TIM) by gap thickness, thermal conductivity, and softness.
- **Conditions**: Use compliant gap filler between board and chassis where screws cannot be used or large, power-dense areas must be sunk.
- **Exceptions / Trade-offs**: Higher-conductivity gap fillers are normally less compliant. Where no sink fits, use a heat pipe to a larger one. Thermally conductive potting turns the enclosure into a heat sink, but voids or uneven density can overstress solder joints, and potting makes repair very difficult ([caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md)). No TIM, sink, or heat pipe may enter/cross an isolation gap (THM-19), and a TIM's V/mil dielectric breakdown rating is never safety insulation or design spacing: CLR-08, CLR-24 in [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **How to Check**: Compare worst-case gap against compressed thickness range; confirm nearby conductors tolerate conductive pads and safety insulation never relies on V/mil breakdown.

| Material | Notes |
| :--- | :--- |
| Thermal paste | Thin layer; easy rework removal |
| Thermal epoxy | Permanent; hard residue |
| Graphite pad | Cut to size; can be weakly electrically conductive; loose pieces corrupted thermistor readings |
| Gap pad | Soft sheet removing air gaps; compromise between paste and graphite |
| Filled silicone rubber | Most common board-to-chassis filler; conforms to protruding parts |
| Filled foam, fluid-filled sacks | Alternative board-to-chassis fillers |

<!-- rule: THM-21 -->
### Heat Sink Attachment and Board Loading
- **Action**: Plan attached heat sinks on high-power ICs. With many sinks, thicken the board for weight only after checking the temperature-cycling trade-off below. For spring-loaded, screw-clamped sinks, add an opposite-side rigid bolster plate with insulating mylar film between plate and board; keep components out unless relieved, and surface traces off pressed areas.
- **Limit / Target** (rule of thumb): Most ICs at ≥2.5 W need an attached sink (THM-05 default basis). Parts at 50–300 W need special board features, with 20–200 lb (~90–890 N) clamping forces.
- **Conditions**: Check 2.5 W against the board path (THM-10). At 2.5–50 W, sinks are often glued or clamped with few board constraints, but glued or substrate-anchored sinks must never hang weight or bending moments on solder joints (THM-35; SJT-34 in [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md)); heavy or shock/vibration-exposed sinks need board/chassis support (SJT-34, SJT-35).
- **Exceptions / Trade-offs**:
  - Metal heat sinks are conductors: keep voltage clearance to unintended nets, check whether the part's metal tab/top is live, and stay out of isolation gaps ([clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md)).
  - Thickening matters most for weight, clamping stiffness, and shock/vibration, but cuts solder joint fatigue life when temperature cycling dominates (SJT-01, SJT-03 in [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md)).
  - High clamping force gives best thermal contact but can bend, warp, or break unsupported boards and overload packages (THM-35). Keep tall parts clear of overhanging sinks (keepouts per sink drawing). Socketed LGA stacks: [connectors-press-fit-and-hardware.md](./connectors-press-fit-and-hardware.md).
- **How to Check**: Overlay bolster plate on bottom side: no unrelieved parts, no surface traces where pressed, insulating mylar on assembly drawing. Confirm no other part touches the sink, and check clearance (at touched-surface potential) to nets under and beside it. Verify no sink hangs weight or bending moment on solder joints alone; review clamping load and board thickness (shock/vibration vs. temperature cycling) with the mechanical engineer.

<!-- rule: THM-22 -->
### Thermal Simulation Before Release
- **Action**: Simulate the board before the layout is finished and tooled, in three phases: (1) optimize system airflow with boards, cables, fans, and blockages, (2) apply power areas to the board and move them, (3) model the detailed layout and components. Settle placement in phase 2. Use supplier compact models, or else the two-resistor model.
- **Limit / Target** (rule of thumb): See the table.
- **Conditions**: The tool reads the layout data, represents your specific heat paths, and is fast enough for several layout iterations.
- **Exceptions / Trade-offs**: CFD needs no convection coefficients but runs slowly. Finer meshes are more accurate but slower: check mesh sensitivity before critical runs.
- **How to Check**: Include all obstructions (THM-18) and heat sources (THM-01). Request compact models, rarely in datasheets. For two resistors verify the case surface below.

| Method or model | Expected accuracy |
| :--- | :--- |
| Computational fluid dynamics (CFD) | as good as ±5% (basis not stated) |
| Tool with user-supplied convection coefficients | no better than ±10% (basis not stated) without substantial test correlation |
| Two-resistor component model (θ_jc and θ_jb) | ±20% of temperature rise over ambient, even with CFD |
| Compact component model | ±5% of temperature rise over ambient |

Here θ_jc runs from junction to package top. Check the supplier's reference surface (THM-27). An exposed-pad value, also called θ_jp, cannot represent the top. If unclear, obtain the top value before using this model. Include top-to-ambient resistance with radiation and θ_jb from junction to board at the part edge.

<!-- rule: THM-23 -->
### RF Shield as a Heat Spreader
- **Action**: To cool parts under a shield can, bring it into thermal contact with the hot part so heat flows through the shield into the board. Apply thermal epoxy or grease after the shield has been soldered.
- **Conditions**: Most useful for the top device of a stacked package, which is hard to cool through the board. The shield is soldered to the board.
- **Exceptions / Trade-offs**: A closed shield blocks airflow over the parts inside. Perforations restore it, with the hole size limit in [emc-emi-and-esd.md](./emc-emi-and-esd.md). Applying the material after soldering avoids tolerance and interference problems. High-power parts just outside the shield can also conduct heat into it. The shield is a conductor, usually on ground: if the hot surface is live, do not join them without an insulating interface that suits the voltage, see [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **How to Check**: Check the gap between shield and part top across tolerances, whether the part top is live, and that the assembly notes put the thermal material after shield soldering.

<!-- rule: THM-24 -->
### Boards Mounted on a Heat Sink
- **Action**: Use a symmetric, balanced stackup. Plug/fill vias where thermal interface material (TIM) could enter. Without TIM, consider a dielectric barrier between board and metal heat sink. Never let sink or TIM enter/cross a galvanic isolation gap (CLR-07) or bond mains/isolated circuits to chassis (CLR-08). For high voltage, take trace-to-sink spacing and insulation from [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **Exceptions / Trade-offs**: Unbalanced stackups twist and warp, losing contact ([stackup-and-materials.md](./stackup-and-materials.md)); via plugging: [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md). Neither a TIM's V/mil breakdown rating (CLR-08, CLR-24) nor solder mask by default (CLR-12) counts as safety insulation; graphite pads (THM-20) can conduct.
- **How to Check**: Verify stackup symmetry, plug/fill on vias TIM can enter, and barrier consideration without TIM. Confirm sink and TIM stay out of isolation gaps and never bond mains/isolated circuits to chassis. List all conductors facing the sink—counting solder-masked copper as bare unless the safety standard credits mask or barrier—and check standard-based spacing, never V/mil breakdown.

<!-- rule: THM-25 -->
### Copper Coins and Metal-Core Boards
- **Action**: When thermal vias are not enough, consider copper coins (solid copper slugs set into the board). Use a metal-core board only if other thermal methods fail.
- **Conditions**: Metal-core boards are sometimes used for high-power LEDs.
- **Exceptions / Trade-offs**: Coins move heat between layers better than vias or dielectric, but make the stackup more expensive. Metal-core boards are expensive and may not be possible with high-speed or RF parts. A coin or metal core is a conductor: give it the spacing its net needs to other copper, and keep it out of isolation gaps, see [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **How to Check**: Question for the fab: coin or metal-core capability, cost, and design rules, before the stackup is fixed. Then measure the gap from the coin or core to every other net and isolation gap.

<!-- rule: THM-31 -->
### Trace Losses in the Thermal Budget
- **Action**: Before final layout, estimate the power lost in all conductors loaded at the same time, on all layers together. Add it and its density to a preliminary thermal analysis. Change the design if trace losses are a significant share of the board total.
- **Exceptions / Trade-offs**: Trace charts do not cover traces necked down around connector power pins, or planes with many cutouts and via keepouts. Check these with a thermal analysis tool. Trace width, resistance, and temperature rise: [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md).
- **How to Check**: Calculation: sum current² × resistance over all loaded conductors and compare with the board total (THM-01). List neck-downs and perforated planes in high-current paths.

<!-- rule: THM-32 -->
### Component Dissipation Against Its Rating
- **Action**: List the minimum and maximum current and power of each component. Confirm that no part dissipates more than its power and thermal ratings allow. If one does, add a heat sink, choose a package rated for the power, or change the circuit.
- **Conditions**: Use each part's own maximum, not the typical figure of THM-01.
- **Exceptions / Trade-offs**:
  - Leave margin, see [reliability-and-dfr.md](./reliability-and-dfr.md).
  - Regulators: choose a low-dropout regulator with a low dropout voltage and feed it just above output plus dropout voltage, because input voltage above the output becomes heat. Use a switching supply for large voltage conversions. Regular thermal shutdown of a supply IC means poor reliability.
  - Packages: small surface mount packages are harder to cool, so for large dissipation one source often prefers a through-hole package with a heat sink. Through-hole ICs are disappearing: use one in a new design only with a secure supply for its production life, see [dfa-and-assembly.md](./dfa-and-assembly.md). An exposed-pad package can use the board path instead (THM-10).
  - Resistors: calculate the power of every resistor with high current or voltage. Avoid high-power resistors where the circuit allows. For short pulses only, a "pulse withstanding" resistor is an option.
- **How to Check**: Calculation, one row per part: maximum power in steady state and transients, derated rating, planned heat path. For a pulse withstanding resistor, compare short pulses with its pulse limits.

<!-- rule: THM-33 -->
### MOSFET Conduction Loss and Thermal Runaway
- **Action**: Calculate the conduction loss of each power MOSFET over the product's entire temperature range, and provide enough heat sinking for the worst case. Choose a low on-resistance first.
- **Limit / Target** (physical limit; resistance rule of thumb): P = I_ds² × R_ds. P is the dissipated power in W, I_ds the drain-to-source current in A, R_ds the drain-to-source on-resistance in Ω. R_ds under 1 Ω is only a starting point: at 5 A, 1 Ω would dissipate 25 W.
- **Conditions**: R_ds rises with temperature, so use its value at the hottest operating temperature. The formula covers conduction loss only.
- **Exceptions / Trade-offs**: In a hot environment or with too little heat sinking, heating raises R_ds and so the loss, until the MOSFET is destroyed (thermal runaway).
- **How to Check**: Calculation at maximum current and ambient temperature. Take the device temperature from a board model (THM-22), not from a datasheet θ_ja alone (THM-27), and repeat with R_ds at that temperature until it settles. If the MOSFET switches, add switching loss by its datasheet or the maker's notes (the sources give no method). If the temperature keeps rising, or settles above the derated rating (THM-32), the heat path or part is not adequate.

<!-- rule: THM-34 -->
### Converter Module Power Pins as a Heat Path
- **Action**: Treat the power pins of a DC/DC converter module as a heat path into the planes. Surround each pin with a large surface pad on both sides of the board, and connect the pads to the power plane with multiple small, solidly connected vias. Connect the pin hole to the inner planes through a thermal relief, so the module can be soldered and removed. Keep the surface pads, which carry current and heat, solid around the hole.
- **Limit / Target** (rule of thumb, one example): 400 mil (10 mm) square pads around a 75 mil (1.9 mm) pin hole, with two spokes at the hole, each no wider than 10 mil (0.25 mm).
- **Conditions**: Through-hole power pins. The small pin hole alone has a high thermal resistance to the plane.
- **Exceptions / Trade-offs**:
  - The spacing for the voltage between neighboring pins limits the pad size, and no pad, via, or plane may reach into the isolation gap of the module: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
  - The sources give no fill for these vias. Default: fill by THM-14 if the pad gets paste or solder from the pin can reach the holes, otherwise agree with the assembler.
- **How to Check**: Visual inspection of each converter power pin. On both outer layers the pad is solid around the hole. On plane layers only the pin hole has spokes. DRC with the voltage spacing passes between the pads of neighboring pins, on all layers.

<!-- rule: THM-35 -->
### Heat Sink Load on the Package
- **Action**: Choose an attachment that absorbs variation in package height, warpage, and stand-off height without overloading the package. Get the allowed load from the package maker.
- **Conditions**: Clamped or bolted heat sinks. In bolt-down designs much of the load comes from the bolts and their tolerances, not the weight.
- **Exceptions / Trade-offs**: Too much compression can crack the package or silicon, or deform solder joints until they bridge. Do not let solder joints hold the weight or pull of a heat sink. The compression a clamp leaves on the balls stays within that limit, and a long hot dwell under load must show no flattening or bridging: REL-22 in [reliability-and-dfr.md](./reliability-and-dfr.md). Small heat sinks anchored to the package substrate add bending moments that can reduce reliability.
- **How to Check**: Compare the clamping load at both tolerance extremes with the package limit. Reserve holes and keepouts for screws through the board.

| Attachment | Advantage | Disadvantage |
| :--- | :--- | :--- |
| Spring-loaded screws | Absorb large tolerance variation | Relatively expensive, bulky |
| O-ring | Less expensive, less bulky | Marginal pressure control when tolerances add up |
| Integrated cantilever spring | Covers a range of loads | Custom heat sink, can be harder to install |

## Common Pitfalls, Myths & Trade-offs

<!-- rule: THM-26 -->
### Copper-Filled Vias Versus Larger Vias
- **Action**: Prefer larger thermal vias with heavier plating over small vias filled with solid copper.
- **Limit / Target** (rule of thumb): A 10 mil (0.25 mm) via with 2 mil (0.05 mm) plating is quoted as about 12.5 percent lower in thermal resistance than an 8 mil (0.2 mm) via filled with solid copper. Doubling the copper thickness roughly doubles the thermal conductance.
- **Conditions**: The source does not say whether the diameters are drilled or finished sizes, so treat 12.5 percent as indicative. If both are drill diameters, THM-12 gives equal resistance.
- **Exceptions / Trade-offs**: Copper fill can still help heat transfer and assembly. The comparison covers heat only: where solder can reach the via, use one of the other fills of THM-14.
- **How to Check**: Calculate both options with THM-12, for a solid copper fill with plating of half the drill diameter.

<!-- rule: THM-27 -->
### Predicting Junction Temperature From Datasheet Theta-ja
- **Action**: Do not multiply a datasheet θ_ja by power to predict junction temperature on your board. Model the board (THM-22).
- **Limit / Target** (rule of thumb): θ_ja can vary by a factor of two or more with board layout.
- **Conditions**: The formula T_junction = T_ambient + (θ_ja × P) is valid only when the effective θ_ja for that part in that specific system is already known. T_ambient is the air temperature at a specified location and P is the part's power in W.
- **Exceptions / Trade-offs**:
  - The JEDEC θ_ja standard itself calls this formula not applicable to modern systems.
  - JEDEC test boards differ by package type and by low or high conductivity, so compare two θ_ja values only if the board type is the same, see [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md).
  - Check what θ_jc means in each datasheet: the path through the exposed pad (also θ_jp) or to the top of the package. The wrong one breaks a two-resistor model.
- **How to Check**: For each datasheet θ_ja in the thermal calculation, ask what board it was measured on and list the features that will change it: connected traces, planes, vias, neighboring heat sources, plane cuts, airflow, and orientation.

<!-- rule: THM-28 -->
### Percent Copper Coverage in Thermal Models
- **Action**: Do not model a trace or plane layer as one uniform sheet with a coverage-weighted conductivity. If the tool cannot represent the full layout, use patches of conductivity in the layers connected to critical parts.
- **Limit / Target** (physical limit): Along the conductors, k_parallel = Σ(k_i × Area_i) / Σ(Area_i). Across the gaps, k_series = Σ(Length_i) / Σ(Length_i / k_i).
- **Conditions**: k_i is the conductivity of material i, Area_i its cross-section (thickness × width), Length_i its length along the heat path. Choose the formula by the direction of heat flow in each patch.
- **Exceptions / Trade-offs**: Many tools use the wrong average by default. Example of the error: 100 percent coverage counts as 380 W/m-°C, 95 percent as 360, 0 percent as 0.8. The average hides isolation gaps through a spreading plane.
- **How to Check**: Compare the modeled plane with the real one at every isolation cut near a critical part.

<!-- rule: THM-29 -->
### Local Heat Damage Around Vias
- **Action**: Keep concentrated heat away from the board around vias. Work with the mechanical engineer so hot parts can conduct or convect heat away from the board. In operation, keep the board below the maximum operating temperature of its laminate, and always below its glass transition temperature Tg, see [laminate-selection.md](./laminate-selection.md).
- **Conditions**: Board materials expand at different rates. The board can expand dramatically through its thickness, where nothing constrains it.
- **Exceptions / Trade-offs**: An overdriven LED in contact with a multilayer board can expand the material enough to break a nearby via. Via reliability: [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md).
- **How to Check**: Parts with high power in a small area next to vias have a spreading path (THM-05). Compare the hottest simulated board temperature (THM-22) with the laminate's maximum operating temperature and Tg.

<!-- rule: THM-30 -->
### Vacuum Operation
- **Action**: For boards that run in vacuum, do not use air-based junction-to-board data. Re-evaluate the case-to-board path and the conduction through the leads for each part.
- **Conditions**: JEDEC junction-to-board data is measured in air. In vacuum, case-to-board resistance is worse, and junction-to-case resistance stays more or less valid.
- **Exceptions / Trade-offs**: Lead conduction can be a large thermal resistance. Radiation between part and board is usually assumed negligible.
- **How to Check**: Calculation or simulation, with case-to-board and lead paths for each part.

<!-- rule: THM-36 -->
### Ten-Degree Rule for Component Life
- **Action**: Keep parts as cool as possible, but use the 10°C rule only as an indication, not as a life prediction.
- **Limit / Target** (rule of thumb): The claim: each 10°C rise halves component life, each 10°C reduction doubles it. Whether it is exactly true is open.
- **How to Check**: Life figures derived from this rule count as an indication only. Life methods: [reliability-and-dfr.md](./reliability-and-dfr.md).

## Related Topics

- [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md): trace heating, spokes
- [stackup-and-materials.md](./stackup-and-materials.md): copper weight, balance
- [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md): isolation, voltage spacing, clearance around screws (CLR-20, CLR-21)
- [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md): via fill

## Not Covered Here

- LDO layout (thermal copper by package): LDO datasheet layout section.
- Metal-core boards (dielectric choice, spacing to the core): laminate datasheet, fab's design rules.
- Heat sinks (sizing, keepout size, load limit per package, bolster plate dimensions): heat sink and package maker's mechanical data, IC's thermal design guide.
- Power LED layout (pad, string, spacing): LED datasheet, vendor thermal notes.
- Convection coefficients and fan selection: fan maker's data, thermal design guide. Full hand analysis: TI Application Note AN-2020.
- Copper area for a given power, landing size, paste coverage under an exposed pad: part datasheet.
- Chassis heat-path resistance: board-level simulation and interface material datasheet for conductivity (THM-19, THM-20).
- MOSFET switching loss: device datasheet or vendor notes (THM-33).
- Copper per soldered pin, planes per soldered hole: your assembler. Current per relief spoke: default in [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md).

## Quick Review Checklist

- [ ] System thermal analysis uses typical power and includes supply losses. (THM-01)
- [ ] Each supply is rated at least 10 percent above heavy-use load, or more where derating targets ask. (THM-01)
- [ ] Bus power is assigned to the chip that dissipates it. (THM-02)
- [ ] Total power is well below the natural-convection best case for the board area at the allowed rise, or airflow, a larger board, or chassis conduction is planned. (THM-03)
- [ ] Every part of about 1 W or more was considered for connected spreading copper that keeps voltage spacing and stays out of isolation gaps. (THM-05)
- [ ] Any 0.5 oz thermal plane is paired with a second plane. (THM-07)
- [ ] No gap cuts a plane that cools a part, except an isolation barrier, or a deliberate cut around parts rated for high temperature, checked for current and crossed by no trace except over a copper neck. (THM-08)
- [ ] Every exposed pad and thermal ball is soldered to a landing with thermal vias to a plane. The vias keep voltage spacing to planes on other nets. (THM-10)
- [ ] Thermal vias follow supplier geometry, otherwise THM-11 defaults. At least one per thermal ball. Reductions only where permitted and analyzed, never for RF. (THM-11)
- [ ] For through-hole thermal vias keep specified drills. Otherwise prefer 13 mil or accept 0.3 mm (≈12 mil) if affordable. Always confirm drill, plating and surcharge with the fab. (THM-11)
- [ ] Via array resistance is calculated, and the fab has confirmed minimum via plating and its measurement. (THM-12)
- [ ] Thermal vias connect without spokes to spreading planes. Through-hole thermal vias have exit-side copper rings. (THM-13)
- [ ] Through-hole thermal vias that solder can reach are filled. (THM-14)
- [ ] Outside the heat path of hot parts, every soldered pin or pad joined to a plane, large pour, or wide surface trace has thermal relief, as does every plane via in or very close to a solder pad, unless a trace at least 20 mil (0.5 mm) long and at most 20 mil wide separates them. (THM-15)
- [ ] Each relief has at least three connected spokes, or two opposite ones at a leaded power pin. Together they carry the pin's current. Each meets the fab minimum, typically 6 mil (0.15 mm) up to 1 oz, more on thicker copper. (THM-16)
- [ ] Hot parts are not clustered or back to back. (THM-17)
- [ ] In forced air place hot parts upstream in clear channels. Avoid wakes and positions immediately downstream of hot parts. Assess natural convection using installed orientation, gravity and cooling evidence. (THM-18)
- [ ] Chassis screws used as a heat path have plated holes connected to the thermal plane, as close to the hot part as the screw keepout allows. No heat path connects an unintended net to the chassis, bridges an isolation barrier, or enters its gap. (THM-19)
- [ ] No air gap between a heat source and the rest of its thermal path. (THM-20)
- [ ] Any bolster plate has an insulating film, no components under it without a relief, and no surface traces where it presses. (THM-21)
- [ ] Metal heat sinks, heat pipes, shield joints, coins, and metal cores keep voltage spacing (not V/mil breakdown; mask bare by default); sinks, pipes, coins, cores, and TIM stay out of isolation gaps. (THM-20, THM-21, THM-23, THM-24, THM-25)
- [ ] Simulation includes all airflow blockages before release. Two-resistor models use verified junction-to-top data. (THM-22)
- [ ] A board mounted on a heat sink has a balanced stackup and checked high-voltage spacing. (THM-24)
- [ ] The thermal analysis includes losses of all simultaneously loaded conductors. (THM-31)
- [ ] No part exceeds its derated rating at its own maximum dissipation, in steady state and transients. Pulse withstanding resistors are judged by their pulse limits. (THM-32)
- [ ] MOSFET loss uses the hot on-resistance, includes any switching loss, and settles within the derated rating. (THM-33, THM-32)
- [ ] Converter power pins have large pads on both sides with solid vias, and relief only between pin hole and inner planes. The pads keep the voltage spacing and stay out of the isolation gap. (THM-34)
- [ ] Heat sink clamping load, with tolerances, is within the package limit, and ball joints under it pass a hot static dwell. (THM-35)
- [ ] No junction temperature relies on a datasheet θ_ja alone. (THM-27)
- [ ] The thermal model has real plane cuts, or patches along the heat flow, not percent coverage. (THM-28)
