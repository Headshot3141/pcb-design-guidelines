# Trace Sizing and Current Capacity

## When to Read This

- Choosing trace width, copper weight, layer or via count for DC.
- Checking temperature rise, resistance or voltage drop in copper.
- A fault, overload or constant current could melt copper.
- Routing power traces, remote sense lines or a current-sense resistor.

Where to start:
- Width for a known current: TRC-01, TRC-02, then the width table in TRC-05.
- 6 mil and 20 mil default widths: TRC-06.
- Low-voltage rail, several amperes: TRC-19, TRC-20, TRC-22, TRC-23.
- 10 A and more: TRC-05, TRC-10 to TRC-14, TRC-16.

Terms: rise = steady trace temperature above ambient. Area = copper cross-section in square mil (sq mil); 100 sq mil = 0.065 mm². Baseline = test board of IPC-2152 (TRC-03). Plated outer layer = outer copper plated up with the holes. Foil-only outer layer = outer copper masked during hole plating.

## Core Rules & Quantitative Guidelines

<!-- rule: TRC-01 -->
### Order of Checks for a Trace Width
- **Action**: Start each trace at the narrowest width the fab makes at no extra cost, and widen it until it passes checks 1 to 3 and 5. The widest result is the width; check 4 sets an exact width instead.
- **Conditions**: Checks in order:
  1. Fab minimum at no extra cost, typically 6 mil (0.15 mm) at low-cost shops for up to 1 oz copper, more for heavier copper; see [dfm-and-fabrication.md](./dfm-and-fabrication.md).
  2. Rise at the maximum steady current within the limit of TRC-02.
  3. Resistance and voltage drop within budget (TRC-19 to TRC-21).
  4. Impedance, only for nets that are not electrically short. Target and stackup fix this width. If another check needs more, change the stackup: [impedance-control.md](./impedance-control.md).
  5. Where they apply: other loaded traces nearby (TRC-10), board mounting, and runaway and overload current (TRC-16, TRC-17).
- **Exceptions / Trade-offs**: On low-voltage rails check 3 usually decides, not heat. Power traces start at the wider TRC-06 default. Width adds capacitance: on nets sensitive to it, go no wider than the checks need.
- **How to Check**: For each net above 0.5 A (lowest limit in TRC-06), list maximum steady current, layer, finished copper thickness, allowed rise and drop, and the width each check gives.

<!-- rule: TRC-02 -->
### Allowed Temperature Rise
- **Action**: Record enclosure ambient and allowed rise before sizing.
- **Limit / Target** (rule of thumb): Design for 20°C by default (example for power nets above 3 A). Use TRC-05 below 40°C. Where space is short, 40°C is reasonable. 10°C is very conservative, 60°C extreme.
- **Conditions**: Rise is above ambient, at steady state. ΔT = I² × R × θ. ΔT is the rise (°C), I the current (A), R the trace resistance (Ω), θ the thermal resistance from trace to ambient (°C/W). Example: 1 A, 0.083 Ω, 200°C/W gives 17°C.
- **Exceptions / Trade-offs**: θ changes from board to board and from trace to trace, so use the formula to scale a known case and the charts (TRC-04) to size. Hot parts nearby add their own heat.
- **How to Check**: Ambient plus rise stays below the maximum operating temperature of the laminate, see [laminate-selection.md](./laminate-selection.md), and below what the parts next to the trace tolerate.

<!-- rule: TRC-03 -->
### IPC-2152 as the Sizing Basis
- **Action**: Take current capacity from IPC-2152 (confirm the current revision), either from its charts or from a calculator that states it uses IPC-2152. Do not size from the older IPC-2221 charts (TRC-29).
- **Limit / Target** (standard value): The baseline is a polyimide board 70 mil (1.78 mm) thick, with no copper planes, in still air, at steady state. The standard has charts for 3 oz and 2 oz outer traces and for 3, 2, 1 and 1/2 oz inner traces.
- **Conditions**: Every other board is a change from the baseline: compare thickness, planes, copper weight and environment (TRC-07 to TRC-09).
- **Exceptions / Trade-offs**:
  - One source still names IPC-2221 for power traces. IPC-2152 is newer and rests on controlled tests of outer and inner traces. The old charts mix 1955 data from different boards.
  - The sources call the baseline conservative for most applications, because most boards have planes. It is not conservative for a board thinner than 70 mil without planes, or in vacuum.
  - Results are estimates. A current slightly above the limit need not mean failure, but do not plan on it.
  - Above 700 sq mil (0.45 mm²) the charts end. Extrapolate from a baseline chart, never from an old chart, and confirm by test or thermal analysis.
- **How to Check**: The calculation record names the standard and its inputs: layer, copper before plating, plating, board thickness, planes, allowed rise.

<!-- rule: TRC-04 -->
### Current Against Cross-Section (IPC-2152 Baseline)
- **Action**: Find the row of the trace's finished cross-section and the column of the allowed rise. The entry is the maximum steady current. As a default use the outer 3 oz table for every layer and weight up to 3 oz: it gives the lowest current of the three.
- **Limit / Target** (standard value, read from the charts, about ±5 percent): See the tables, current in A. "-" means the curves are too close to read. The charts also hold 1 and 2°C curves.
- **Conditions**: Still air, 70 mil (1.78 mm) polyimide, no planes, one loaded trace. Correct thinner boards by TRC-07.
- **Exceptions / Trade-offs**: At equal area heavier copper runs slightly hotter, most visibly at high rise: at 500 sq mil inner 1 oz carries 7.8 A and 3 oz 7.2 A for 10°C, 27.1 A and 23.8 A for 100°C. A 1/2 oz or 1 oz trace therefore has a small margin in the 3 oz tables.
- **How to Check**: Point stated in the source text: a 1 oz inner trace 8.8 mil (0.22 mm) wide, 11.9 sq mil, rises 10°C at 1 A.

Outer trace, 3 oz copper (default table):

| Area (sq mil) | 5°C | 10°C | 20°C | 30°C | 45°C | 60°C | 75°C | 100°C |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 15 | 0.75 | 1.0 | 1.4 | 1.65 | - | - | - | - |
| 25 | 0.95 | 1.3 | 1.8 | 2.2 | 2.6 | 3.0 | 3.3 | 3.75 |
| 50 | 1.4 | 1.9 | 2.65 | 3.25 | 3.9 | 4.5 | 5.0 | 5.75 |
| 100 | 2.0 | 2.8 | 3.95 | 4.8 | 5.85 | 6.75 | 7.5 | 8.7 |
| 200 | 2.9 | 4.1 | 5.8 | 7.15 | 8.75 | 10.1 | 11.35 | 13.1 |
| 300 | 3.6 | 5.1 | 7.3 | 9.0 | 11.05 | 12.8 | 14.4 | 16.7 |
| 400 | 4.15 | 5.95 | 8.55 | 10.55 | 13.0 | 15.1 | 17.0 | 19.8 |
| 500 | 4.7 | 6.8 | 9.75 | 12.05 | 14.9 | 17.35 | 19.5 | 22.7 |
| 600 | 5.2 | 7.5 | 10.8 | 13.4 | 16.6 | 19.3 | 21.75 | 25.35 |
| 700 | 5.65 | 8.15 | 11.8 | 14.65 | 18.1 | 21.2 | 23.8 | 27.8 |

Inner trace, 1 oz copper:

| Area (sq mil) | 5°C | 10°C | 20°C | 30°C | 45°C | 60°C | 75°C | 100°C |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 15 | 0.8 | 1.15 | 1.6 | 1.95 | - | - | - | - |
| 25 | 1.1 | 1.5 | 2.1 | 2.6 | 3.15 | 3.6 | 4.0 | 4.7 |
| 50 | 1.55 | 2.2 | 3.1 | 3.8 | 4.7 | 5.4 | 6.1 | 7.0 |
| 100 | 2.25 | 3.2 | 4.6 | 5.7 | 7.0 | 8.1 | 9.1 | 10.6 |
| 200 | 3.25 | 4.7 | 6.75 | 8.35 | 10.3 | 12.0 | 13.5 | 15.8 |
| 300 | 4.0 | 5.85 | 8.5 | 10.5 | 13.1 | 15.3 | 17.2 | 20.1 |
| 400 | 4.7 | 6.8 | 9.9 | 12.3 | 15.4 | 18.0 | 20.2 | 23.7 |
| 500 | 5.3 | 7.8 | 11.3 | 14.1 | 17.5 | 20.5 | 23.2 | 27.1 |
| 600 | 5.9 | 8.6 | 12.5 | 15.6 | 19.5 | 22.8 | 25.7 | about 30 |
| 700 | 6.4 | 9.3 | 13.6 | 17.0 | 21.3 | 25.0 | 28.2 | off chart |

Inner trace, 3 oz copper:

| Area (sq mil) | 5°C | 10°C | 20°C | 30°C | 45°C | 60°C | 75°C | 100°C |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 15 | 0.8 | 1.1 | 1.5 | 1.8 | - | - | - | - |
| 25 | 1.0 | 1.4 | 1.95 | 2.4 | 2.9 | 3.3 | 3.7 | 4.25 |
| 50 | 1.45 | 2.05 | 2.9 | 3.5 | 4.3 | 4.95 | 5.5 | 6.35 |
| 100 | 2.1 | 3.0 | 4.2 | 5.2 | 6.3 | 7.3 | 8.15 | 9.4 |
| 200 | 3.0 | 4.35 | 6.2 | 7.6 | 9.35 | 10.8 | 12.1 | 14.0 |
| 300 | 3.8 | 5.45 | 7.7 | 9.55 | 11.8 | 13.6 | 15.3 | 17.7 |
| 400 | 4.4 | 6.3 | 9.05 | 11.2 | 13.8 | 16.0 | 17.9 | 20.8 |
| 500 | 5.0 | 7.2 | 10.3 | 12.7 | 15.7 | 18.2 | 20.5 | 23.8 |
| 600 | 5.5 | 7.9 | 11.4 | 14.1 | 17.4 | 20.2 | 22.7 | 26.4 |
| 700 | 6.0 | 8.6 | 12.4 | 15.3 | 19.0 | 22.1 | 24.9 | 28.9 |

<!-- rule: TRC-05 -->
### From Current to Width With Finished Copper
- **Action**: Read needed cross-section and divide by minimum finished copper thickness, not foil weight; use the table for usual cases.
- **Limit / Target** (standard value, confirm against the current standard): Minimum finished copper of a 1 oz layer is 0.98 mil (25 µm) inside and 1.81 mil (46 µm) outside after plating. The table head gives other weights; owner: [stackup-and-materials.md](./stackup-and-materials.md).
- **Conditions**: w = A / t (average width w in mil, area A in sq mil, finished thickness t in mil). Table uses the outer 3 oz chart for one trace on a 59 to 62 mil (1.5 to 1.6 mm) board without planes, including extra area for that thickness (TRC-07).
- **Exceptions / Trade-offs**:
  - Use the same-weight inner column unless the fab confirms plated-up outer traces.
  - Etch leaves a trapezoid. At 1:1 slope, 6 mil in 1.4 mil copper gives 6.44 instead of 8.4 sq mil. Default: add one copper thickness to either average width.
  - Add width tolerance separately per [dfm-and-fabrication.md](./dfm-and-fabrication.md).
  - Fab standards also allow local nicks of 20 to 30 percent of the specified minimum width, by class; see [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md). State the minimum width on the drawing for critical power traces. Do not let the fab change copper thickness for impedance.
  - Widen first, at no cost: 2 oz instead of 1 oz raised one prototype order from $5 to $49.
- **How to Check**: 5 A, 20°C, 1 oz plated outer. Round up in mil. Calculated average 182 / 1.81 ≈ 100.55 → 101, table average 105. Adding 2 for etch gives 103 and 107 respectively. For a possible shortfall d mil, specify 103 + d or 107 + d. Default to the table where applicable. At every constriction on each layer check the minimum after tolerance against the governing width including etch, here 107 mil (2.72 mm) by default.

Minimum average width in mil (mm), without etch allowance. Head: base copper, and minimum finished thickness.

| Rise | Current | Area (sq mil) | Inner 1/2 oz, 0.47 mil | Inner 1 oz, 0.98 mil | Inner 2 oz, 2.2 mil | Outer 1/2 oz plated, 1.3 mil | Outer 1 oz plated, 1.8 mil | Outer 2 oz plated, 3.0 mil |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 20°C | 1 A | 9 | 20 (0.51) | 10 (0.25) | 8 (0.20) | 8 (0.20) | 6 (0.15) | 10 (0.25) |
| 20°C | 2 A | 36 | 80 (2.0) | 37 (0.94) | 17 (0.43) | 28 (0.71) | 20 (0.51) | 12 (0.30) |
| 20°C | 3 A | 73 | 155 (3.9) | 75 (1.9) | 34 (0.86) | 60 (1.5) | 41 (1.0) | 25 (0.64) |
| 20°C | 5 A | 182 | 390 (9.9) | 185 (4.7) | 85 (2.2) | 140 (3.6) | 105 (2.7) | 65 (1.7) |
| 20°C | 7 A | 333 | 710 (18.0) | 340 (8.6) | 155 (3.9) | 260 (6.6) | 185 (4.7) | 115 (2.9) |
| 20°C | 10 A | 625 | over 1000 | 640 (16.3) | 285 (7.2) | 490 (12.4) | 350 (8.9) | 210 (5.3) |
| 40°C | 1 A | 6 | 13 (0.33) | 6 (0.15) | 8 (0.20) | 6 (0.15) | 6 (0.15) | 10 (0.25) |
| 40°C | 2 A | 20 | 42 (1.1) | 21 (0.53) | 9 (0.23) | 16 (0.41) | 11 (0.28) | 10 (0.25) |
| 40°C | 3 A | 40 | 90 (2.3) | 41 (1.0) | 19 (0.48) | 31 (0.79) | 23 (0.58) | 14 (0.36) |
| 40°C | 5 A | 99 | 210 (5.3) | 105 (2.7) | 45 (1.1) | 80 (2.0) | 55 (1.4) | 34 (0.86) |
| 40°C | 7 A | 177 | 380 (9.7) | 185 (4.7) | 85 (2.2) | 140 (3.6) | 100 (2.5) | 60 (1.5) |
| 40°C | 10 A | 332 | 710 (18.0) | 340 (8.6) | 155 (3.9) | 260 (6.6) | 185 (4.7) | 115 (2.9) |
| 40°C | 15 A | 668 | over 1000 | 680 (17.3) | 310 (7.9) | 520 (13.2) | 370 (9.4) | 225 (5.7) |

The 1 A rows are extrapolated below the readable chart. They are on the safe side: 5 mil, 1 oz inner (6.75 sq mil) rises about 18°C at 1 A on the baseline board; the chart used here gives about 25°C. No entry is below the usual fab minimum: 6 mil up to 1 oz, 8 mil at 2 oz. For plated outer 2 oz copper the default minimum is 10 mil (0.25 mm): [dfm-and-fabrication.md](./dfm-and-fabrication.md). "Over 1000": use parallel layers or a plane.

<!-- rule: TRC-06 -->
### Current Limits of the Default 6 mil and 20 mil Widths
- **Action**: Use table ceilings only for 40°C rise. For lower rises use TRC-05. Make power traces recognizable, at least 20 mil (0.51 mm) even at 100 mA, except TRC-11 necks.
- **Limit / Target** (rule of thumb): The usual figures are 1 A for 6 mil and 3 A for 20 mil, in 1 oz copper on an outer layer with 40°C rise and no plane. Table defaults use the outer 3 oz chart at 40°C rise, 62 mil (1.57 mm) board, no planes, minimum finished copper.
- **Conditions**: One loaded trace, steady DC, average finished width. Near a limit allow for etch and tolerance (TRC-05). The 6 mil row and 20 mil half-ounce cell extrapolate below 15 sq mil. The 150 and 160°C rises extrapolate past the highest curve and only warn of excessive heat. The default widths themselves: [layout-setup-and-routing-strategy.md](./layout-setup-and-routing-strategy.md).
- **Exceptions / Trade-offs**:
  - 3 A in 20 mil needs a plated 1 oz outer layer and acceptance of about 45°C rise without a plane. The same 3 A gives about 65°C on 1 oz inner, 65 to 100°C on foil-only outer (1.35 mil nominal to 0.98 mil minimum copper) and about 150°C on 1/2 oz inner layers.
  - Do not use one source's 10 A in 100 mil (2.5 mm), given without copper weight or rise; use TRC-05. Estimated rises in 1 oz copper are about 80°C on plated outer, 110°C on inner and 115 to 160°C on foil-only outer layers.
  - One test board ran cooler (1 oz top layer, 1 in (25 mm) traces, no plane, judged by touch). 6 mil: not warm at 1 A, warm at 2 A, hot at 3 A, fused at 4 A. 20 mil: not warm at 3 A, fused at 10 A. This is margin, not a design limit.
- **How to Check**: Check maximum steady current against the lowest applicable layer rating. Above it use TRC-05 or the 3 A exception. Check short pin necks by TRC-11.

| Width | Outer, 1 oz plated | Inner 1 oz, and foil-only outer 1 oz | Inner, 1/2 oz |
| :--- | :--- | :--- | :--- |
| 6 mil (0.15 mm) | 1 A | 1 A | 0.5 A |
| 20 mil (0.51 mm) | 2.8 A | 2 A | 1.3 A |
| 100 mil (2.5 mm) | 7 A | 5 A | 3.3 A |

<!-- rule: TRC-07 -->
### Corrections for Board Thickness, Material and Mounting
- **Action**: Compare the board with the baseline by the table. For a thinner board without planes, enlarge the chart cross-section as below.
- **Limit / Target** (measured example): A trace with 10°C rise on the 70 mil (1.78 mm) baseline rose 12.1°C on a 59 mil (1.5 mm) board and 13.3°C on a 38 mil (0.97 mm) board (8.8 mil wide, 1 oz, 1 A, air). By the charts, the same rise then needs about 1.2 times the area at 59 to 62 mil and 1.3 times at 38 mil.
- **Conditions**: For boards below 38 mil, thin cores, flex and different mounting the sources give no factor. In 1955 tests at 10°C rise a bare trace of about 250 sq mil carried about 5.4 A on a 1/32 in (0.8 mm) core and about 7.5 A on 1/16 in (1.6 mm) cores. Coated or dip-soldered traces on 1/16 in cores: only about 5 to 6 A.
- **Exceptions / Trade-offs**:
  - Changing between FR-4 and polyimide does not fix trace heating: conductivity differs little (0.49 and 0.54 W/m-K in-plane, 0.30 and 0.33 through the board), and thickness matters more.
  - The laminate helps cool the trace. In free air, core removed, traces carried the least: about 6.5 A against 13.7 A on the highest curve, at 676 sq mil and 10°C rise.
- **How to Check**: Every applicable "hotter" row needs more copper or a measurement.

| Difference from the baseline | Trace runs |
| :--- | :--- |
| Thinner board or core, flex | Hotter |
| Vacuum (TRC-08) | Hotter |
| Heavier copper at the same area | Slightly hotter |
| Other loaded traces nearby (TRC-10) | Hotter |
| Copper plane present, closer or larger (TRC-09) | Cooler |
| FR-4 instead of polyimide | Little change |
| Laminate with clearly lower thermal conductivity | Hotter |

<!-- rule: TRC-08 -->
### Traces in Vacuum
- **Action**: Size traces that work in vacuum from this table, not from the air tables.
- **Limit / Target** (standard value, read from the chart): See the table, current in A. "-" means not readable.
- **Conditions**: 3 oz copper, 70 mil (1.78 mm) polyimide, no planes. Inner and outer traces run at about the same temperature in vacuum, so one table covers both.
- **Exceptions / Trade-offs**: Compared with outer traces in air, the same current needs about 15 to 40 percent more area at 10 to 40°C rise, and up to about 45 percent more at 5°C.
- **How to Check**: Example: 5 A at 20°C needs about 193 sq mil in vacuum and 153 sq mil in air, before the correction for board thickness.

| Area (sq mil) | 5°C | 10°C | 20°C | 30°C | 45°C | 60°C | 75°C | 100°C |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 15 | 0.65 | 0.9 | 1.2 | 1.5 | - | - | - | - |
| 25 | 0.8 | 1.15 | 1.65 | 2.0 | 2.4 | 2.8 | 3.1 | 3.6 |
| 50 | 1.2 | 1.65 | 2.4 | 2.9 | 3.6 | 4.1 | 4.6 | 5.3 |
| 100 | 1.7 | 2.4 | 3.45 | 4.25 | 5.25 | 6.05 | 6.8 | 7.9 |
| 200 | 2.45 | 3.5 | 5.1 | 6.3 | 7.8 | 9.05 | 10.2 | 11.9 |
| 300 | 3.0 | 4.3 | 6.2 | 7.7 | 9.6 | 11.15 | 12.55 | 14.65 |
| 400 | 3.4 | 4.95 | 7.15 | 8.95 | 11.1 | 13.0 | 14.6 | 17.1 |
| 500 | 3.8 | 5.6 | 8.1 | 10.1 | 12.6 | 14.75 | 16.65 | 19.45 |
| 600 | 4.25 | 6.2 | 9.05 | 11.3 | 14.05 | 16.5 | 18.6 | 21.8 |
| 700 | 4.65 | 6.8 | 9.95 | 12.4 | 15.5 | 18.15 | 20.5 | 24.1 |

<!-- rule: TRC-09 -->
### Copper Planes Near a Trace
- **Action**: Run high-current traces over a nearby solid plane where possible, and count the cooling as margin. Do not shrink a trace because of a plane.
- **Limit / Target** (rule of thumb, one modeled example): Model of a 5 mil (0.13 mm) wide, 1 oz inner trace with a 5 × 5 in (127 × 127 mm) 1 oz plane 5 mil away: see the table, values read from a chart.
- **Conditions**: The effect depends on plane size and distance and fades as the dielectric gets thicker. The model plane has no holes or cutouts; a real one does. In 1955 tests at 10°C rise about 260 sq mil carried about 8.3 A on a double-clad 1/16 in core and 5.4 A on a single-clad 1/32 in core; the two samples differ in plane and in thickness.
- **Exceptions / Trade-offs**: IPC-2152 has plane charts. The source says to estimate margin with them, not to size traces. The voltage and isolation limits in TRC-25 come first.
- **How to Check**: The width passes TRC-05 without credit for the plane. Then note plane distance, size and cutouts under the trace.

| Current | Rise without plane | Rise with plane |
| :--- | :--- | :--- |
| 1 A | about 18°C | about 5°C |
| 2 A | about 82°C | about 24°C |
| 4 A | about 365°C | about 97°C |

<!-- rule: TRC-10 -->
### Loaded Traces Side by Side or Stacked
- **Action**: Treat closely spaced traces that carry current at the same time as one conductor. Add their cross-sections, add their currents, and read the rise for the sum. Include traces above and below.
- **Conditions**: Similar traces, loaded at the same time. The sources give no distance for "closely spaced"; IPC-2152 has heat-spreading plots to judge it. Default: if in doubt, add them.
- **How to Check**: Example, outer chart: four 20 mil plated 1 oz traces with 1.5 A each. One alone: 36 sq mil, about 9°C. Together: 145 sq mil and 6 A, about 31°C. Total trace loss belongs in the board's heat budget, see [thermal-management.md](./thermal-management.md).

<!-- rule: TRC-11 -->
### Neck-Downs, Small Pins and Perforated Planes
- **Action**: Find the narrowest copper cross-section in each high-current path and size that. Where an IC pin is narrower than the trace, widen the trace as soon as it leaves the pad. Connect power pins with traces as short and wide as soldering allows.
- **Conditions**: Typical places: traces squeezed between connector power pins, planes with many antipads, IC pins, connector pads.
- **Exceptions / Trade-offs**:
  - Charts do not cover these shapes. Use a thermal analysis tool for traces necked between connector pins and for heavily perforated planes.
  - Too much copper on a pin draws off soldering heat and can cause a cold joint. The trace width allowed at a pad is somewhat more than half of the pad, see [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md). Where a small pin needs a 50 mil (1.27 mm) conductor, split it over several layers. Relief is in [thermal-management.md](./thermal-management.md).
- **How to Check**: Highlight each power net on every layer and measure the smallest total copper width across the current, minus the holes. Above the limit of TRC-05 it needs more copper or a thermal analysis.

<!-- rule: TRC-12 -->
### Boards With 20 to 50 A
- **Action**: Plan the current path before the stackup is fixed. Give at least one layer, perhaps two, to the DC current and use wide paths. Then consider copper heavier than 1 oz.
- **Limit / Target** (rule of thumb): One source suggests about 4 oz copper for high-current designs; its price in lead time and line width is in [stackup-and-materials.md](./stackup-and-materials.md). Another sees thicker copper as justified for very low resistance, better heat spreading, or single loads above about 40 A DC.
- **Conditions**: Applies up to about 50 A. For the choice between plane, trace and pour, see [power-integrity-and-pdn.md](./power-integrity-and-pdn.md).
- **Exceptions / Trade-offs**: Heavy copper cannot hold fine traces. When traces must shrink, the copper on that layer usually gets thinner too, and capacity falls twice: check both with the fab. Large power is easier to move at a higher voltage and convert near the load, because current and trace loss fall. Choice of that voltage: [power-integrity-and-pdn.md](./power-integrity-and-pdn.md). It needs its own spacing and perhaps isolation: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **How to Check**: Extrapolated from the charts, 20 A at 40°C rise already needs about 900 sq mil on a 70 mil board: 0.5 in (13 mm) of plated 1 oz outer copper. Confirm by thermal analysis or test.

<!-- rule: TRC-13 -->
### Current per Via and Number of Vias
- **Action**: Size parallel vias at every power and return transition. Consider larger vias than for signals.
- **Limit / Target** (rule of thumb): For a starting count at 40°C rise allow ≤3 A per through via with 13 mil (0.3302 mm) drill and 1 mil (25.4 µm) wall plating. This leaves an 11 mil (0.2794 mm) finished hole and 37.70 sq mil of copper.
- **Conditions**: The source says both “less than 3 A” and “assume 3 A per via”. Use the latter only for counting. Assuming equal sharing, round current / 3 A up (10 A needs 4). The calculator example based on IPC-2152 for a 62 mil (1.57 mm) board gives 3.2 A at 40°C rise for 43.98 sq mil, consistent with a 13 mil finished hole at 1 mil plating. It cannot verify the smaller barrel.
- **Exceptions / Trade-offs**:
  - Check mutual heating (TRC-10) and connecting copper. A 20 mil inner 1/2 oz trace falls short of 3 A (TRC-06).
  - For smaller drills or thinner plating, reduce the starting figure proportionally to drill × plating by default. Example: 10 mil drill, 0.8 mil plating gives 3 × 8 / 13 ≈ 1.8 A. Do not scale up without a calculator.
  - The sources give no current for microvias and blind vias. Hole plating is in [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).
  - Rough 1 oz estimate: squares ≈ board thickness / (π × drill). 62 / (π × 13) ≈ 1.5 squares at 0.5 mΩ/square gives 0.75 mΩ. The larger calculator barrel gives 1.38 mΩ at 62°C (4.1 mV at 3 A). Budget drop using actual hot resistance.
- **How to Check**: Check count separately from capacity. Verify the most loaded via for actual drill, finished hole, minimum plating, board thickness and thermal environment. For unequal sharing, mutual heating or lower rise, calculate or measure individual currents and resulting rise. Leave unsupported capacity unverified.

<!-- rule: TRC-14 -->
### High-Current Pin Into a Plane
- **Action**: Surround each high-current through-hole pin with a large surface pad on both sides of the board. Connect the pads to the power plane with many small vias, so that the current enters the plane over a large circle.
- **Limit / Target** (physical limit for the formula): R = R_s / (2π) × ln(r2 / r1). R is the spreading resistance (Ω), R_s the sheet resistance of the plane (Ω/square, TRC-18), r1 and r2 the inner and outer radius.
- **Conditions**: The source's case is 20 A from one pin into a 1/2 oz plane; some low-voltage converters deliver up to 40 A from one pin. Spokes and solid vias at these pins are in [thermal-management.md](./thermal-management.md).
- **Exceptions / Trade-offs**:
  - Surface pads help twice: they are thicker (typically 2.0 mil, 51 µm, after plating) and two of them give almost 8 times lower spreading resistance than the inner plane.
  - At hazardous voltage or near an isolation barrier, spacing limits the size of pads and via field on every layer, and no pad reaches into the barrier: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **How to Check**: Calculate R, drop I × R and loss I² × R for each supply pin and compare the drop with TRC-20. The example is a 20 A pin and a 1/2 oz inner plane (1.26 mΩ/square), out to a 1.5 in (38 mm) circle.

| Connection | Spreading resistance | Drop | Loss |
| :--- | :--- | :--- | :--- |
| 75 mil (1.9 mm) hole alone | 0.60 mΩ | 12 mV | 0.24 W |
| 400 mil (10 mm) square pads on both sides, two rows of vias around the edge (44 drawn) | 0.27 mΩ | 5.4 mV | 0.11 W |

Current density in the inner plane falls 5.3 times (400 / 75). The source calls this the larger gain.

<!-- rule: TRC-15 -->
### Current and Resistance of Relief Spokes
- **Action**: Do not avoid thermal relief because of its resistance, but check that the spokes together have enough cross-section for the pin current.
- **Limit / Target** (physical limit): R = R_s × length / width for one spoke, divided by the number of spokes. A 10 × 10 mil (0.25 mm) spoke is one square, 0.5 mΩ in 1 oz copper. Four give 0.125 mΩ, two sets in series about 0.25 mΩ.
- **Conditions**: No source gives a current per spoke. Default: treat the spokes of one hole as one trace with their total cross-section.
- **Exceptions / Trade-offs**: No source allows more current because spokes are short or end in wide copper. Near the limit use thermal analysis or measure (TRC-28). Spoke count and size are in [thermal-management.md](./thermal-management.md).
- **How to Check**: Example at 40°C rise, 1 oz inner plane: four 10 mil spokes have 4 × 10 × 0.98 = 39 sq mil, about 3 A. In 1/2 oz they have 19 sq mil, about 2 A. For more, use the pad and vias of TRC-14 first. More connected planes also work, but each draws soldering heat from the joint.

<!-- rule: TRC-16 -->
### Thermal Runaway of Copper
- **Action**: Keep the largest current that can flow for more than a moment, faults included, well below the runaway threshold, whatever supply feeds the trace (TRC-31).
- **Limit / Target** (physical limit): I_run = √(1 / (θ × R0 × α)). Below it, ΔT = θ × I² × R0 / (1 − θ × I² × R0 × α). I_run is the threshold current (A), R0 the trace resistance at ambient (Ω), θ the thermal resistance to ambient (°C/W), α = 0.004 per °C for copper.
- **Conditions**: At constant current a hotter trace has more resistance and makes more heat, so above the threshold it heats until it melts open.
- **Exceptions / Trade-offs**: Small changes around the trace shift θ and the threshold strongly: an estimate, never a fuse design.
- **How to Check**:
  - Example: θ = 200°C/W, chosen to fit the measurement below and not a default, with R0 = 0.083 Ω gives I_run = 3.9 A, and 18°C rise at 1 A.
  - Measured, 6 mil (0.15 mm), 1 in (25 mm), 1 oz trace: hot but stable at 3 A and 3.5 A; at 3.9 A it heated for almost 3 minutes, then fused.
  - If only the rise at the design current is known, the formulas give the ratio in the table, for constant θ. A higher fault current needs a wider trace or lower protection limit.

| Rise at design current | Threshold / design current |
| :--- | :--- |
| 20°C | 3.7 |
| 40°C | 2.7 |
| 60°C | 2.3 |
| 100°C | 1.9 |

<!-- rule: TRC-17 -->
### Fuse Rating and the Trace Behind It
- **Action**: Rate a fast-blow fuse by the formula below. Check that every trace behind it carries the fuse rating, not only the operating current. Choose slow-blow fuses from datasheet plots.
- **Limit / Target** (rule of thumb): I_fuse = I_nom / (k × 0.75). I_nom is the nominal operating current (A), k the temperature derating factor from the fuse datasheet at the fuse's own temperature, 1 at room temperature.
- **Conditions**: The rating is at least 1.33 times the operating current, and a lasting current of that size need not open the fuse. A trace sized for 40°C rise at the operating current then rises about 70°C above ambient, one sized for 20°C rise about 35°C. Example: 3 A at k = 0.9 gives 4.4 A.
- **Exceptions / Trade-offs**: Prefer low DC resistance. Never exceed the breaking capacity (interrupt rating): beyond it a fuse can fail catastrophically. Repeated current pulses below the melting point (I²t) can still fatigue a fuse: check the datasheet's pulse withstanding data. Derating methods differ between makers. Room for replacement: [placement-and-floorplanning.md](./placement-and-floorplanning.md).
- **How to Check**: Compare the fuse rating with the current the narrowest trace carries at the accepted rise. Test the fuse under realistic conditions.

<!-- rule: TRC-18 -->
### Trace and Plane Resistance by Counting Squares
- **Action**: Estimate every power trace's resistance: count its squares along the current and multiply by the layer's sheet resistance. For odd shapes, add up uniform pieces or use a field solver.
- **Limit / Target** (physical limit): R0 = ρ × L / (w × t) = R_s × L / w, with R_s = ρ / t. ρ is resistivity, L length along the current, w width, t thickness, all in the same units. ρ of copper is 1.68 to 1.72 µΩ·cm (0.66 to 0.68 µΩ·in). Hot copper: R = R0 × (1 + 0.004 × ΔT). R0 is the resistance at normal ambient, ΔT the copper's temperature above that (°C), a warmer ambient included.
- **Conditions**: Uniform current, DC. Example: 10 mil × 1 in (0.25 × 25 mm) is 100 squares, 50 mΩ in 1 oz, 58 mΩ at 40°C rise.
- **Exceptions / Trade-offs**:
  - Count confirmed deposited copper in finished thickness. Its resistivity can reach twice foil's, making foil estimates optimistic.
  - Thin, hot, etched traces have more resistance: a calculator gave 152 mΩ, not 83 mΩ, for a 6 mil × 1 in, 1 oz trace at 62°C with sloped edges.
  - Exclude non-copper finishes and solder from copper thickness. Relative resistivity is 1.3 for gold, 4 for nickel, 7 for tin, 9 for tin-lead.
- **How to Check**: Multiply squares × R_s at finished thickness, and allow for temperature. Measure critical paths by TRC-26.

| Copper | Thickness | R_s (mΩ/square) | 6 mil trace (mΩ/in) | 20 mil trace (mΩ/in) |
| :--- | :--- | :--- | :--- | :--- |
| 1 oz, nominal | 1.35 mil (34 µm) | 0.5 | 83 | 25 |
| 1/2 oz, nominal | 0.68 mil (17 µm) | 1.0 | 170 | 50 |
| 1 oz plane as finished, one source | 1.15 mil (29 µm) | 0.59 | 98 | 30 |
| 1/2 oz plane as finished, one source | 0.55 mil (14 µm) | 1.26 | 210 | 63 |
| 1 oz inner, minimum | 0.98 mil (25 µm) | 0.68 | 113 | 34 |
| 1 oz outer plated, minimum | 1.81 mil (46 µm) | 0.37 | 62 | 19 |

<!-- rule: TRC-19 -->
### Voltage Drop Along Power Traces
- **Action**: At maximum current, subtract return and other series drops from the path budget before sizing each trace. Widen until it fits.
- **Limit / Target** (rule of thumb): Default: 1 percent of the rail voltage for the whole DC path if the load needs ±5 percent, see [power-integrity-and-pdn.md](./power-integrity-and-pdn.md). Keep worst-case drop below 3 percent.
- **Conditions**: ΔV = I × R_s × L / w, so w = R_s × L × I / ΔV. ΔV is the trace's remaining allowance (V), I the maximum current (A). L and w in the same unit.
- **Exceptions / Trade-offs**: One source specifies trace drop below 3 percent. Reserve this looser budget for tolerant loads. A width that passes the heat check can still fail: 5 in (127 mm) of 20 mil, 1 oz trace drops 0.375 V at 3 A, 7.5 percent of 5 V.
- **How to Check**: At 3 A, 2 in (51 mm) of nominal 1 oz, 20 mil wide gives 100 squares, 50 mΩ, 150 mV. That fails on both 5 V (exactly 3%) and 3.3 V (4.5%). Assigning the entire 1% of 3.3 V (33 mV) to this trace gives 0.5 mΩ × 2000 × 3 / 33 mV ≈ 91 mil (2.3 mm). Subtract return, via, connector and sense drops from 33 mV. Use the remainder in the denominator. With no positive remainder, revise the path or budget.

<!-- rule: TRC-20 -->
### Drop Across Power and Ground Planes
- **Action**: Sum section resistance × remaining current along supply and return planes. Include all supplies returning through ground.
- **Limit / Target** (measured example): 18 × 15 in (457 × 381 mm), six layers, 1 oz planes, uniformly distributed 25 A. Vcc fell and ground rose about 15 mV each. Average current along each plane was 12.5 A, giving 15 mV / 12.5 A = 1.2 mΩ per plane end to end.
- **Conditions**: A voltage usually has one plane, ground has several: divide the ground resistance by the number of planes that really share the return. Example: 20 × 5 in (508 × 127 mm) board, 1/2 oz planes, 20 A fed at one end into ten 2 A loads, two ground planes. Each 2 in section has 1.26 mΩ × 2/5 = 0.50 mΩ in the voltage plane and 0.25 mΩ in ground. The drop is 0.504 mΩ × (20 + 18 + ... + 2) A = 55 mV, plus 28 mV ground rise, against a target of 15 mV.
- **Exceptions / Trade-offs**: One source calls 1 oz plane resistance negligible for most boards, and 2 oz needed only at the highest power. That fits 400 mV noise margins. A 1 percent budget on a 1 V rail is only 10 mV, so calculate. Fixes: thicker or more planes, feeding near the middle of the loads ([placement-and-floorplanning.md](./placement-and-floorplanning.md)) and remote sense (TRC-23).
- **How to Check**: Sum of voltage and ground plane drop at the farthest load is within the DC budget. Perforated areas count with their remaining copper width.

<!-- rule: TRC-21 -->
### Trace Resistance in Signal Paths
- **Action**: Check DC resistance on signals that carry real current, on parallel-terminated nets, and in circuits sensitive to a series resistance below about 0.5 Ω. Ignore it elsewhere.
- **Limit / Target** (rule of thumb): Trace resistance below 20 percent of the source's output resistance is insignificant. If unknown, assume 25 Ω for a signal source and 1 Ω for a power rail.
- **Conditions**: On a parallel-terminated net trace and termination form a divider: loss = R / (R + R_t), with R the trace resistance and R_t the termination (Ω). Example: 10 in (254 mm) of 5 mil, 1/2 oz trace is 2.0 Ω and loses 6 percent into 30 Ω. GTL and BTL buses are below 30 Ω and lose more.
- **Exceptions / Trade-offs**: A 5 in (127 mm), 6 mil, 1 oz trace is about 0.4 Ω: 40 mV at 100 mA, 0.4 mV at 1 mA. On a power path the 20 percent test is not enough: 0.2 Ω would drop 0.6 V at 3 A, so TRC-19 decides. Measured output resistances: 25 Ω for one microcontroller pin, 2.2 Ω for a 5 V rail fed from USB, 7.2 Ω for a 12 V, 100 mA converter.
- **How to Check**: For parallel-terminated nets calculate the loss and charge it to the noise budget, see [critical-length-reflections-and-noise.md](./critical-length-reflections-and-noise.md).

<!-- rule: TRC-22 -->
### Connector Pins and 0 Ω Links in the Supply Path
- **Action**: Calculate the drop in power connector pins before the pinout is fixed, with the end-of-life contact resistance, and provide enough power and ground pins. Count each 0 Ω resistor in the path with its real resistance.
- **Limit / Target** (rule of thumb): A 0 Ω resistor can measure as much as 1 Ω. If the link must be close to zero, specify a low-value part such as 1 mΩ, 1 percent.
- **Conditions**: The offset between the two ends of a logic path, across planes and connectors, uses up noise margin. TTL with 400 mV margin tolerates 15 mV; 1.5 V CMOS tolerates less.
- **Exceptions / Trade-offs**: With new-contact values a system can work at first and fail later. At 1 A a 1 Ω link drops 1 V and burns 1 W: do not put an ordinary 0 Ω part in a high-current rail.
- **How to Check**: Pin current × end-of-life resistance for each supply pin, added to the drops of TRC-19 and TRC-20. The parts list shows a maximum resistance for each link in a supply path.

<!-- rule: TRC-23 -->
### Remote Sense of a Converter
- **Action**: Connect the sense terminals to the power and ground planes out among the loads, near the middle, not at the converter output. Route +Sense and −Sense together as a differential pair.
- **Limit / Target** (rule of thumb, one calculated example, board of TRC-20): Sense point after the fourth of ten sections. The voltage plane error is then +23 mV at the first load and −23 mV at the last, ground −11 mV and +11 mV. Without remote sense the last load has −55 mV and about +28 mV.
- **Conditions**: The specified voltage exists where the sense lines touch the planes. With the converter in one corner, take the sense point near the center of the board, between the loads. The drop from converter to sense point is corrected; the drop from there to each load is not.
- **Exceptions / Trade-offs**: The sense input has high impedance and is very sensitive to noise. Remote sense does not lower the heat in the copper, and loads near the converter see more than the nominal voltage.
- **How to Check**: The pair goes unbroken to one point in the load area, joins the planes only there and stays away from noisy nets. Calculate the error at the nearest and the farthest load.

<!-- rule: TRC-24 -->
### Current-Sense Resistor
- **Action**: Choose a low, precise, stable current-sense resistor rated for the loss. Prefer four terminals for accuracy. Route paired sense lines from opposite ends to the amplifier or test connector.
- **Limit / Target** (rule of thumb): R < 0.1 V / I for drop below 100 mV at maximum current I. Keep the drop easy to measure over the currents of interest. Values are often in the milliohm range. Loss = I² × R.
- **Conditions**: In a supply line neither resistor end is at ground, so measure differentially.
- **Exceptions / Trade-offs**: The drop counts against the budget of TRC-19. On a low-voltage rail 100 mV is too much: take a smaller value and check that the amplifier still resolves it. Do not connect a 10x probe across the resistor, see [prototype-bring-up-and-rework.md](./prototype-bring-up-and-rework.md).
- **How to Check**: Excluded boundaries at 100 mV are 20 mΩ (5 A, 0.5 W) and 1 Ω (100 mA, 10 mW). Typical 0.5 Ω gives 50 mV at 100 mA. Sense lines carry no load current.

<!-- rule: TRC-25 -->
### Path of Power Traces
- **Action**: Route power traces directly over the ground of their own circuit, on a two-layer board with ground underneath. Put a decoupling capacitor with its vias at each IC power pin first; the trace that only feeds it from the regulator may follow after the signals. Give parts that generate RF and sensitive analog circuits their own trace from the supply.
- **Conditions**: With enough capacitance at the IC, the inductance of the path from regulator to capacitor matters little; it may be long or run along the board edge. It must still pass TRC-05 and TRC-19 for the sum of all currents in each section. Routing order is in [layout-setup-and-routing-strategy.md](./layout-setup-and-routing-strategy.md).
- **Exceptions / Trade-offs**:
  - Do not route over ground from the other side of an isolation barrier. At hazardous voltage, route over any ground only with the insulation between layers that the safety standard asks for. Spacing and barriers come first: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
  - The sources disagree on a bus with branches. An older guide for two-layer boards ranks a daisy chain worst and separate traces to one point best, because shared traces couple noise. A newer one uses a bus along the board edge with branches, over a ground plane and with a capacitor at each IC. Default: separate traces for the parts named above, the bus for everything else.
  - Analog parts: ground plane directly beneath and one trace per chip, because a power plane under everything couples ripple into sensitive lines. A power plane remains convenient on other boards ([power-integrity-and-pdn.md](./power-integrity-and-pdn.md)).
- **How to Check**: Set a width rule so that power nets route at their width from the start. Follow each supply from the regulator: its own ground lies beneath (or the voltage exception applies), and the width fits the sum of the loads downstream.

| Topology, two-layer board | Power traces |
| :--- | :--- |
| Single point (separate traces from the source) | Best |
| Star (equal branches from the board center) | OK |
| Daisy chain | Worst |

Order of points in signal nets: [transmission-lines-and-terminations.md](./transmission-lines-and-terminations.md).

<!-- rule: TRC-26 -->
### Measuring Milliohm Paths With Four Wires
- **Action**: Measure any resistance below 1 Ω, such as a trace, with the 4-wire (Kelvin) method. Force a current through one pair of contacts and sense the voltage with a second pair that touches the conductor itself.
- **Limit / Target** (physical limit): R = V / I. At 1 A a resolution of 1 mV shows 1 mΩ, and 0.1 mV shows 100 µΩ.
- **Conditions**: Two-wire readings include leads and contacts: shorted meter leads read 0.21 Ω (short leads) to 1.5 Ω (clip leads).
- **Exceptions / Trade-offs**: Subtracting the meter's offset does not remove contact resistance, which changes with each contact. Keep the forced current within TRC-06, or the trace warms and reads high.
- **How to Check**: Compare with the squares estimate of TRC-18. Moving the current contacts must not change the reading.

<!-- rule: TRC-27 -->
### Length-to-Width Ratio of Supply Traces
- **Action**: On a two-layer board without a solid ground plane, keep power and ground traces between IC and voltage source short and wide. On any board apply the same ratio to the loop from decoupling capacitor to IC.
- **Limit / Target** (rule of thumb): Length / width at most 3:1. Example: a 60 mil (1.5 mm) connection is at least 20 mil (0.51 mm) wide.
- **Conditions**: An inductance rule against noise, not a current limit: inductance rises with length and falls more slowly with width. The source also applies it to the RF connection from I/O filter capacitor ground to chassis; for that bond see [emc-emi-and-esd.md](./emc-emi-and-esd.md).
- **Exceptions / Trade-offs**: A long supply trace cannot meet 3:1. Where a ground plane lies beneath and each IC has its capacitor, only resistance and heat limit the length from regulator to capacitor (TRC-25). Capacitor loops are in [decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md).
- **How to Check**: Measure length and width of each capacitor connection. On two-layer boards without a ground plane also measure from IC to source, or show that ground runs directly beneath and a capacitor sits at the pin.

## Common Pitfalls, Myths & Trade-offs

<!-- rule: TRC-28 -->
### Cases the Current Charts Do Not Cover
- **Action**: Do not read a safe current for the cases below from a trace chart. Take a wide margin, and measure the rise on a sample or use thermal analysis.
- **Conditions**: Flex circuits, traces near board edges, unusual mounting, vias (for through vias use TRC-13) and microvias, high-speed effects, neck-downs at connectors and the path through the connector, and high-current pulses.
- **Exceptions / Trade-offs**: Pulses are not automatically safer than steady current: in preliminary studies traces fused earlier than expected. Do not use a fusing formula as a design limit.
- **How to Check**: List every power net that falls under one of these cases, with the measurement or analysis that covers it.

<!-- rule: TRC-29 -->
### Old IPC-2221 Current Charts
- **Action**: Do not size with the IPC-2221 charts or with calculators that use them. Use the table below only to audit an old design, and recheck outer traces first.
- **Limit / Target** (superseded standard value, read from the chart): See the table, outer traces, current in A. The old inner chart is half of these currents.
- **Conditions**: From 50 sq mil (0.032 mm²) up, the old outer chart allows about 10 to 75 percent more current than the IPC-2152 outer table in TRC-04. That is not on the safe side: 300 sq mil and 11.6 A were sold as 20°C rise, and the new chart gives about 50°C without planes.
- **Exceptions / Trade-offs**: The old inner chart errs the other way and gives needlessly wide traces. For a 5 mil, 1 oz inner trace at 1 A it predicts 207°C, IPC-2152 about 18°C.
- **How to Check**: Ask which chart or calculator setting produced the widths. If it was IPC-2221, repeat TRC-05 for every outer power trace.

| Area (sq mil) | 10°C | 20°C | 30°C | 45°C | 60°C | 75°C | 100°C |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 10 | 0.75 | 0.9 | 1.15 | 1.3 | 1.55 | 1.8 | 2.2 |
| 50 | 2.2 | 3.05 | 3.8 | 4.25 | 5.1 | 5.7 | 6.6 |
| 100 | 3.65 | 5.0 | 6.5 | 7.3 | 8.7 | 9.4 | 10.6 |
| 300 | 8.0 | 11.6 | 13.9 | 16.5 | 18.6 | 20.2 | 22.2 |
| 500 | 12.0 | 16.5 | 20.7 | 24.1 | 27.2 | 29.5 | 31.6 |
| 700 | 14.2 | 20.6 | 25.7 | 30.2 | 33 | 35 | off chart |

<!-- rule: TRC-30 -->
### Halving the Current of Inner Traces
- **Action**: Do not halve the outer-layer current for inner traces, and do not double inner widths by habit. Size both from the same cross-section with their own finished copper thickness.
- **Limit / Target** (measured example, read from the charts): At 700 sq mil, 3 oz, 10°C rise, in air without planes, inner traces carry about 8.6 A and outer traces about 8.15 A.
- **Conditions**: Tests from 2001 to 2004 show inner traces at a similar, slightly lower temperature in still air. In vacuum both run at about the same temperature.
- **Exceptions / Trade-offs**: The halving rule comes from the old inner chart, which was the outer chart divided by two, not a test. Inner traces still often need more width because their copper is thinner: at minimum 0.98 mil against 1.81 mil for 1 oz, and many inner layers are only 1/2 oz (TRC-05).
- **How to Check**: The width calculation names the finished thickness of each layer and contains no separate factor for inner layers.

<!-- rule: TRC-31 -->
### Myth: A Constant-Voltage Supply Prevents Runaway
- **Action**: Do not count on a regulator, battery or other constant-voltage supply to protect a trace. Check supply traces by TRC-16 as if the current were constant.
- **Conditions**: With fixed voltage across the trace alone, rising resistance reduces power. Sufficient voltage still melts it. If series load resistance dominates, heating the trace may barely reduce current.
- **Exceptions / Trade-offs**: Example: 12 V feeds a 2.4 Ω load through a trace of 0.083 Ω (6 mil, 1 in, 1 oz): 4.8 A. If heating doubles the trace resistance, 4.7 A still flows, above the 3.9 A at which this trace melted. A bench supply maintains constant current only up to its voltage limit.
- **How to Check**: For each supply trace, write down the largest current that load, short circuit or current limit allows, and what ends it. Verify allowable current at design temperature rise, link ratings and margin below runaway (TRC-16). Otherwise verify protection opens before damage (TRC-17) or keep power off.

<!-- rule: TRC-32 -->
### PTC Resettable Fuses
- **Action**: If a PTC (positive temperature coefficient) resettable fuse replaces the input fuse, check its voltage drop and local temperature. If the drop is too large, use an overcurrent protection IC.
- **Conditions**: PTCs are extremely temperature sensitive and can have high resistance.
- **Exceptions / Trade-offs**: They cost little and need no replacement after events.
- **How to Check**: Multiply the PTC's datasheet resistance by the maximum current and add the result to the drop of TRC-19. Read its current rating at its real temperature on the board, not at room temperature.

<!-- rule: TRC-33 -->
### Copper Pours as Power Paths
- **Action**: Do not rely on a signal-layer pour to carry supply current. Route a trace of calculated width.
- **Conditions**: Resistance and heating of a pour are set by the places where it necks down or does not fit, which are hard to see. A pour also makes the board harder to trace and debug.
- **Exceptions / Trade-offs**: Local shapes are good practice, such as the small area between decoupling capacitor and IC pins or a widened connection in a small space. The choice between plane, trace and pour is settled in [power-integrity-and-pdn.md](./power-integrity-and-pdn.md).
- **How to Check**: Each supply still passes TRC-05 and TRC-19 along a defined path if the general signal-layer pours are removed.

## Related Topics

- [stackup-and-materials.md](./stackup-and-materials.md): copper weight, finished thickness, outer-layer plating.
- [layout-setup-and-routing-strategy.md](./layout-setup-and-routing-strategy.md): default widths, net classes, routing order.
- [power-integrity-and-pdn.md](./power-integrity-and-pdn.md): plane, trace or pour; DC and ripple budgets.
- [thermal-management.md](./thermal-management.md): trace losses in the heat budget, thermal relief, converter pins.
- [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md): drill, plating thickness, via choice.
- [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md): spacing of AC and high-voltage traces, which must also meet current and heat limits; insulation between layers, isolation barriers.
- [transmission-lines-and-terminations.md](./transmission-lines-and-terminations.md): order of points in signal nets.
- [dfm-and-fabrication.md](./dfm-and-fabrication.md): minimum trace width by copper weight, width tolerance.

## Not Covered Here

- Switching regulator hot loop and converter layout: use the regulator datasheet's layout section and the vendor's layout application notes.
- Pad connection of a shunt resistor for Kelvin sensing: use the current-sense amplifier and shunt resistor datasheets.
- Bus bars: use the bus bar and terminal maker's data.
- Filter parts on remote sense lines, and the position of fuses and PTCs in the supply path.
- Currents above 50 A; 20 to 50 A only in outline (TRC-12).
- AC, ripple and pulsed current: figures here are for steady DC (TRC-28).
- Current of microvias, blind vias and flex traces; distance at which parallel traces stop heating each other (TRC-10, TRC-28).

## Quick Review Checklist

- [ ] Each net above 0.5 A has recorded current, layer, finished copper, allowed rise and drop (TRC-01)
- [ ] Record enclosure ambient and allowed steady rise. Default to 20°C rise. Where space is short, 40°C is reasonable. Keep ambient plus rise below laminate and neighboring part limits (TRC-02)
- [ ] Widths come from IPC-2152, not IPC-2221 (TRC-03, TRC-29)
- [ ] Widths use the layer's minimum finished copper, the plated value only if the fab confirms plated-up outer traces, include the etch allowance and suffice at the narrow end of the width tolerance (TRC-05)
- [ ] Each layer meets its 40°C table ceiling or has a TRC-05 calculation (required below 40°C). Exception for 3 A in 20 mil requires plated 1 oz outer and about 45°C rise accepted (TRC-06)
- [ ] Boards thinner than 70 mil without planes have extra cross-section; vacuum hardware uses the vacuum table (TRC-07, TRC-08)
- [ ] Planes are counted as margin, not used to shrink a trace (TRC-09)
- [ ] Closely spaced traces loaded together, side by side or stacked, are checked as one conductor (TRC-10)
- [ ] Every high-current path is sized at its narrowest point, or covered by thermal analysis (TRC-11)
- [ ] At each supply and return transition start with ≤3 A per through via for 40°C rise, 13 mil drill, 1 mil plating and equal sharing. By default scale down with drill × plating, never up without a calculator. Verify the most loaded via separately for actual drill, finished hole, minimum plating, board thickness and cooling. For lower rise, unequal sharing or mutual heating, calculate or measure individual currents and rise (TRC-13)
- [ ] Each high-current through-hole pin into a plane (source's case: 20 A) has large pads on both sides, within voltage spacing, joined to the plane by many vias; its calculated drop fits the budget (TRC-14)
- [ ] Relief spokes together have the cross-section for the pin current (TRC-15)
- [ ] For every supply check worst current including faults against allowable rise, link ratings and runaway margin, or verify interruption before damage. Otherwise keep power off. (TRC-16, TRC-31)
- [ ] Traces behind a fuse carry the fuse rating at an accepted rise, and the breaking capacity is not exceeded (TRC-17)
- [ ] At maximum current the whole path including return and series elements fits its budget (default 1% for ±5% loads) and stays below 3% (TRC-19)
- [ ] Low-voltage, high-current rails: plane drop is calculated, ground included (TRC-20)
- [ ] Connector pins are calculated with end-of-life resistance; no ordinary 0 Ω part in a high-current rail (TRC-22)
- [ ] Remote sense lines run as a pair to one point among the loads (TRC-23)
- [ ] Sense resistor drop is easy to measure, below 100 mV, and fits the rail budget; sense lines share no load current path (TRC-24)
- [ ] Every power trace is at least 20 mil wide and fits its summed downstream loads, except short necks at small pins that pass TRC-11 (TRC-06, TRC-25)
- [ ] At hazardous voltage, spacing and insulation between layers are checked for traces over planes and enlarged pads (TRC-09, TRC-14, TRC-25)
- [ ] At any voltage, no power trace, pad or via lies in an isolation barrier, and no power trace runs over the other side's ground (TRC-14, TRC-25)
- [ ] Cases outside the charts (flex, microvias, pulses) have a measurement or analysis (TRC-28)
- [ ] PTC fuses are checked for local temperature and voltage drop (TRC-32)
- [ ] No supply current depends on a general signal-layer pour (TRC-33)
