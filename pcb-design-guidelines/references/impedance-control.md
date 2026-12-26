# Impedance Control

## When to Read This

- You need trace width, dielectric height or layer type for a target impedance, or check a width from the fab.
- You write the impedance table, tolerance, coupon and test notes of a fabrication drawing.
- You decide whether a fast or RF net may change layers, or how vias, loads and connectors disturb it.
- You lay out an antenna feed or a matching network, or choose an RF connector.

Where to start:
- New stackup with controlled nets: IMP-01 to IMP-04, IMP-10 for a first estimate, then IMP-06 to IMP-09.
- Release to the fab: IMP-15, then IMP-23 to IMP-27.
- Layer changes, loads and connectors on fast nets: IMP-16 to IMP-19.
- Antenna feed or RF line: IMP-03, IMP-06 to IMP-09, IMP-16, IMP-17, IMP-28 to IMP-30.

Terms: Z0 = characteristic impedance (Ω). H = dielectric height from trace to nearest reference plane. W, T = trace width and finished thickness. Dk (εr) = relative dielectric constant. Surface microstrip = outer trace over one plane. Buried microstrip = the same, covered by dielectric. Stripline = trace between two planes. CPW = coplanar waveguide. TDR = time domain reflectometer.

## Core Rules & Quantitative Guidelines

<!-- rule: IMP-01 -->
### Which Nets Need Controlled Impedance
- **Action**: Plan impedance and termination together before layout. Control electrically long nets, short nets with confirmed reflection ringing (TLN-01), RF lines regardless of length and any class requiring control by specification.
- **Conditions**: A mismatch along the line or at the load reflects the edge. See [CRL-04 and CRL-07](./critical-length-reflections-and-noise.md) for length. The RF length screen calls for matching from 15 mm (0.6 in) by default at 1 GHz in FR-4. Sources agree only above 30 mm (1.2 in). Keep even shorter RF lines on the control list.
- **Exceptions / Trade-offs**:
  - Ordinary short digital nets seldom need control. Most small microcontroller boards need none. For intermediate lengths follow TLN-32.
  - Match RF dimensions to source and load without a resistor. For long digital nets, simulation can justify omitting termination while retaining impedance control ([TLN-01 and TLN-32](./transmission-lines-and-terminations.md)).
- **How to Check**: Reconcile the impedance table with all listed categories. Record reason, length, fastest edge or RF frequency, target Z0 and termination decision. Verify RF matching. For digital nets verify the termination or documented exemption.

<!-- rule: IMP-02 -->
### Target Value: 50 Ω, the Same on Every Layer
- **Action**: Default to 50 Ω board-wide for single-ended nets. Use a different class target only where a part or interface specification calls for it. Hold each target across layers, adjusting width as needed. Never raise Z0 to unload drivers.
- **Limit / Target** (rule of thumb): 50 Ω, with signal-to-plane dielectrics under 6 mil (0.15 mm). Typical traces fall between 40 and 65 Ω.
- **Conditions**: With such dielectrics and traces no narrower than 5 mil (0.13 mm), stripline cannot go above about 55 Ω, and buried microstrip must then match it. All logic families meant for high speed can drive 50 Ω.
- **Exceptions / Trade-offs**:
  - One source recommends one value from 50 to 60 Ω even on uncontrolled layers to avoid mismatches. Higher impedance needs more height, raising crosstalk disproportionately. On uncontrolled nets use a standard width per layer without paying for control.
  - Example: a 34-layer backplane at 68 Ω, signals 13 mil (0.33 mm) from the plane, had twice the tolerable crosstalk. A redesign at 55 Ω halved it.
  - From 65 Ω crosstalk is excessive. About 28 to 38 Ω is hard to manufacture: agree it with the fab first.
  - Differential targets: [crosstalk-differential-and-routing.md](./crosstalk-differential-and-routing.md).
- **How to Check**: List each class target, the specification for any exception to 50 Ω (including above 60 Ω), and fab confirmation for shared layers (IMP-14, IMP-23).

<!-- rule: IMP-03 -->
### Choosing the Line Structure
- **Action**: Pick the structure from the table. Its planes are half of the line.
- **Conditions**: At equal impedance stripline is always narrower than microstrip, and at equal width and height its impedance is much lower. Recalculate the width when a net changes structure.
- **Exceptions / Trade-offs**: Do not choose stripline just to pass an EMC test. A surface line radiates more, but an unbroken return path decides the result in either structure: [grounding-and-return-paths.md](./grounding-and-return-paths.md).
- **How to Check**: The stackup drawing names structure and reference planes per layer for each controlled net class.

| Structure | Use it for | Watch |
| :--- | :--- | :--- |
| Surface microstrip | RF lines that stay on top without vias; probing, trace cuts and added parts; milled or home-etched RF prototypes | Only 2 such layers per board; width and plating vary more; mask and coating shift Z0 |
| Buried microstrip | Digital layers next to the outer layers; RF lines on a coated board | Prefer it to surface microstrip for digital nets |
| Asymmetric stripline (two signal layers between planes) | Default for dense digital boards; quality is more than enough for logic | Traces on the paired layers must not run directly above each other |
| Centered stripline (one signal layer between planes) | Highest crosstalk immunity | Costs one plane per signal layer |
| Stripline for RF | Dense routing, isolation from noise | Loss tends to be higher than in microstrip; Dk must be very uniform along the trace; cannot be probed or repaired; a bad via transition needs a new board |
| CPW (ground beside and under the trace) | RF on the top layer, like microstrip | Its precise gaps are hard to make by milling or home etching |

<!-- rule: IMP-04 -->
### Controlled Digital Traces on Inner Layers
- **Action**: Route digital nets with controlled impedance on inner layers. Use outer layers for parts, pin escape and traces without impedance control.
- **Conditions**: Plating and other extra steps vary width and thickness on outer layers. Their width tolerance is about twice the inner one: [dfm-and-fabrication.md](./dfm-and-fabrication.md).
- **Exceptions / Trade-offs**:
  - RF lines may stay on top for access and no vias. They are usually wide and high above the plane, so the same etch error matters less.
  - Digital nets may also use outer layers, for example without inner signal layers, if the width there is calculated with plated copper and mask (IMP-07) and the fab accepts the tolerance.
- **How to Check**: Report the length of each controlled net per layer. Outer-layer length beyond the pin escape is an RF line, or has an outer-layer row in the impedance table that the fab accepted.

<!-- rule: IMP-05 -->
### Using Buried Microstrip and Stripline Interchangeably
- **Action**: Let fast nets use buried microstrip and stripline layers alike once impedance, velocity and crosstalk match. Set the trace width per layer type for equal impedance and the spacing or height for equal crosstalk.
- **Limit / Target** (measured example): Delay on an eight-layer FR-4 board was 167 ps/in (66 ps/cm) in buried microstrip and 171 ps/in (67 ps/cm) in stripline, so velocity already matches.
- **Conditions**: With 5 mil (0.13 mm) or more of dielectric on the microstrip, nearly all its field lines stay inside.
- **Exceptions / Trade-offs**:
  - Buried microstrip showed no emission problem in tests. Restricting fast nets to stripline adds layers and cost.
  - Crosstalk does not match by itself. At 5 mil height in both, buried microstrip coupled about 16 percent against 11 percent for stripline at 5 mil separation, and 3.7 against 1.7 percent at 15 mil (read from charts). Set its spacing by [crosstalk-differential-and-routing.md](./crosstalk-differential-and-routing.md).
- **How to Check**: For each layer pair a net class may use, compare solver Z0, delay per length and crosstalk at the routed spacing. The Z0 target is the same, and delay and crosstalk of the worse layer fit the net's budget.

<!-- rule: IMP-06 -->
### Calculating Width With a Field Solver
- **Action**: Set final width and height with a 2D field solver. Route at fab-confirmed widths for actual materials within IMP-24. Closed formulas and calculators give estimates only.
- **Limit / Target** (typical values): Solver accuracy about 1 Ω for single-ended Z0. Chart inputs are 1 oz copper (T = 1.4 mil, 36 µm), H = 5 mil (0.127 mm), Dk 4.
- **Exceptions / Trade-offs**: Closed formulas follow the solver only for stripline. For surface microstrip they read several ohms low. One for buried microstrip gives 21 Ω where the solver gives 43 Ω (W = 10 mil), so none is offered here.
- **How to Check**: Confirm the fab used a solver. For a rough check use centered stripline with H from each copper face to its plane, or surface microstrip assuming air above. Allow for chart reading and model differences. Buried cover thickness and Dk are unspecified. Leave that comparison `unverified` without them. No row establishes a 1 Ω acceptance test.

| W (mil / mm) | Surface microstrip Z0 (Ω) | Buried microstrip Z0 (Ω) | Centered stripline Z0 (Ω) |
| :--- | :--- | :--- | :--- |
| 4 / 0.10 | 71 | 62 | 50 |
| 5 / 0.13 | 65 | 58 | 43 |
| 6 / 0.15 | 60 | 54 | 40 |
| 7 / 0.18 | 56 | 50 | 37 |
| 8 / 0.20 | 53 | 47 | 34 |
| 9 / 0.23 | 50 | 45 | 32 |
| 10 / 0.25 | 47 | 43 | 30 |

All values are read from a chart.

<!-- rule: IMP-07 -->
### Solver Inputs: Finished Dimensions and Real Dk
- **Action**: Enter dimensions and materials as they are after fabrication (see the table), not design or catalog values.
- **Conditions**: Finished copper thickness by layer is in [stackup-and-materials.md](./stackup-and-materials.md), Dk values are in [high-speed-materials-and-loss.md](./high-speed-materials-and-loss.md).
- **Exceptions / Trade-offs**: A rectangle with an estimated width is a common simplification of the trapezoidal etched trace.
- **How to Check**: Match H, W, T, Dk and frequency to fab data. Include each cover material and thickness where applicable.

| Input | Use | Typical value |
| :--- | :--- | :--- |
| H | Pressed thickness between trace and nearest plane | From the fab's stackup |
| W | Finished width; etched traces are trapezoidal | From the fab |
| T, inner layer | Foil less etch and cleaning loss | Slightly under the foil thickness |
| T, outer layer | Foil plus plating | Up to three times the foil thickness for 0.5 oz foil |
| Dk | Design Dk (not process Dk) of the actual glass and resin mix in that opening, at the frequency of IMP-08 | Not the generic 4.7 for FR-4, which holds at 1 MHz for resin-poor laminate |
| Cover | Mask, conformal coating, thermal blanket or air | Mask Dk about 3.3 to 3.4; air 1.0 |

<!-- rule: IMP-08 -->
### Frequency for Dk and Impedance
- **Action**: Calculate impedance with the Dk at the main frequency of the fastest edge on the line, not at 1 MHz.
- **Limit / Target** (rule of thumb): f = 0.35 / tr, with f in GHz and tr = 10-90% rise time in ns. A 0.35 ns edge gives 1 GHz. For ordinary logic calculate at 1 to 2 GHz, for the fastest data paths higher.
- **Conditions**: Most published values are measured at 1 MHz, and the Dk of all common board materials falls as frequency rises. For an RF line use its operating frequency.
- **How to Check**: The Dk in the solver input has its frequency beside it: at least 0.35 / tr, or the RF operating frequency.

<!-- rule: IMP-09 -->
### Solder Mask and Coating Over Outer Traces
- **Action**: Model a surface trace with its solder mask, or remove the mask above the line. Include any conformal coating in the model. Where an RF board must be coated, route the RF lines as buried microstrip or stripline.
- **Limit / Target** (typical values): A thick cover lowers Z0 by about 8 to 13 percent: solver values, buried against surface microstrip at equal W and H, H 5 to 20 mil. A source on flexible circuits states about 22 percent for embedded or covercoated microstrip, without cover thickness or Dk.
- **Conditions**: These figures only show the size of the effect. A mask thinner than 5 mil shifts Z0 less than full embedding. Coating does not affect buried microstrip and stripline.
- **Exceptions / Trade-offs**:
  - An opened line gets the board's finish. Nickel in ENIG or ENEPIG adds loss: keep the mask, use a finish without nickel, or budget the loss: [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md).
  - Do not leave an opened line as bare copper in humid use: flux residue corrodes biased bare copper. If a surface line must be coated, a low Dk changes it less. Fast surface microstrip is usually left uncoated: [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md).
- **How to Check**: Run the solver with and without mask and coating. The design value is that of the line as built, uncovered only if it is opened and not coated. The drawing shows the mask, or its opening and the finish on the line.

<!-- rule: IMP-10 -->
### First Estimate of Width and Height
- **Action**: For a first sketch make a 50 Ω surface microstrip in FR-4 twice as wide as its dielectric is thick. Otherwise start from the table. Then calculate (IMP-06).
- **Limit / Target** (rule of thumb): W = 2 × H for 50 Ω at Dk of about 4. Examples: H = 10 mil gives W = 20 mil (0.25 and 0.5 mm); H = 3.5 mil gives W = 7 mil (0.09 and 0.18 mm). The solver table in IMP-06 gives 47 to 50 Ω at 1.8 to 2 times H.
- **Conditions**: The table holds for a 5 mil (0.127 mm) trace. Copper and Dk are not stated; its first row equals IMP-06.
- **Exceptions / Trade-offs**: 50 Ω on surface microstrip with a 5 mil trace needs H below 5 mil, at the thin end of practical materials. A very wide conductor becomes a very low impedance line: 1 cm (0.4 in) wide, with planes 3 and 9 mil away, gives 1.07 Ω.
- **How to Check**: Run the estimate through the solver. If the result lies outside the neighboring table rows, look for a wrong unit, layer type or reference plane.

| H (mil / mm) | Surface microstrip Z0 (Ω) | Buried microstrip Z0 (Ω) | Centered stripline Z0 (Ω) |
| :--- | :--- | :--- | :--- |
| 5 / 0.13 | 65 | 58 | 43 |
| 6 / 0.15 | 72 | 63 | 48 |
| 8 / 0.20 | 81 | 72 | 55 |
| 10 / 0.25 | 89 | 78 | 61 |
| 15 / 0.38 | 103 | 92 | 72 |
| 20 / 0.51 | 113 | 101 | 81 |

Values read from a chart. How each dimension acts (the opposite change raises Z0):

| Change | Z0 |
| :--- | :--- |
| Wider or thicker trace | Falls |
| Smaller height to the plane | Falls |
| Higher Dk | Falls |

<!-- rule: IMP-11 -->
### Closed Formulas and Their Limits
- **Action**: Use these formulas only for rough values and to see which dimension matters. Correct the microstrip result upward. Before release use a solver.
- **Limit / Target** (rule of thumb): Both fits require 5 mil < W < 15 mil (0.127 mm < W < 0.381 mm). In the illustrated comparisons with IMP-06 and IMP-10, the microstrip formula reads about 7 to 8 Ω low (W up to 2 × H) and the centered stripline formula stays within about 3 Ω.
- **Conditions**: Use one length unit throughout. B = distance from the trace to its nearer plane, C = distance between the two signal layers of an asymmetric stripline (0 for one centered layer). The microstrip formula expects a Dk from velocity measurements with a TDR, not the 1 MHz catalog value (IMP-08).
- **Exceptions / Trade-offs**: Do not use the stripline formula on wide lines. Against IMP-12 (b = 2 × B + T, the distance between the planes) it stays within about 12 percent up to W = b / 2, reads 12 to 23 percent low at W = b, and fails beyond.
- **How to Check**: The 5 mil examples only illustrate the arithmetic outside the valid range. Compare an in-range design with the solver.

```text
Surface microstrip:  Z0 = 79 / √(Dk + 1.41) × ln[ 5.98 × H / (0.8 × W + T) ]
Stripline:           Z0 = (80 / √Dk) × [ 1 − B / (4 × (B + C + T)) ] × ln[ 1.9 × (2 × B + T) / (0.8 × W + T) ]
```

| Example (Dk 4, W = 5 mil, T = 1.4 mil) | Formula (Ω) | Solver (Ω) |
| :--- | :--- | :--- |
| Surface microstrip, H = 5 mil | 58 | 65 |
| Centered stripline, B = 5 mil, C = 0 | 45 | 43 |
| Asymmetric stripline, B = 5 mil, C = 5 mil | 49 | not available |

<!-- rule: IMP-12 -->
### Stripline Width From Design Curves
- **Action**: For a first size of a centered stripline without a solver, use these curves. Multiply the target Z0 by √Dk, find that value in the column for your t/b, and read w/b.
- **Limit / Target** (typical values, read from charts): b = distance between the two planes, w = trace width, t = trace thickness. The curves hold for any Dk and a wide range of copper thickness.
- **Conditions**: One dielectric. Example: 75 Ω at Dk 2.1 gives √2.1 × 75 = 109 Ω. For b = 50 mil (1.27 mm) and 2 oz copper the second table gives w of about 17 mil (0.43 mm).
- **Exceptions / Trade-offs**: At w/b of 6 and 8 the first chart has one line, for thin copper (t/b up to about 0.05): about 14 and 10.5 Ω. Thicker copper gives less: use a solver. For b above 50 mil use the first table.
- **How to Check**: For 2 oz copper compare normalized impedance only where both tables apply. Expect about 10 percent agreement. At b = 10 mil, t/b = 0.27 exceeds 0.25. Check that column with a solver. For other copper use IMP-11 only when 5 mil < w < 15 mil and w/b ≤ 0.5.

√Dk × Z0 in Ω:

| w/b | t/b = 0 | 0.05 | 0.10 | 0.15 | 0.20 | 0.25 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 0.1 | 194 | 160 | 143 | 130 | 119 | 111 |
| 0.2 | 153 | 131 | 119 | 108 | 100 | 94 |
| 0.3 | 130 | 113 | 104 | 95 | 88 | 82 |
| 0.5 | 100 | 89 | 82 | 77 | 72 | 67 |
| 1.0 | 67 | 61 | 57 | 53 | 49 | 46 |
| 2.0 | 40 | 37 | 34 | 32 | 30 | 28 |
| 3.0 | 28 | 26 | 25 | 23 | 22 | 20 |
| 4.0 | 22 | 20 | 19 | 18 | 17 | 15 |

Width w in mil for 2 oz copper (t = 2.7 mil, 69 µm), columns by b (mil / mm):

| √Dk × Z0 (Ω) | 10 / 0.25 | 20 / 0.51 | 40 / 1.02 | 50 / 1.27 |
| :--- | :--- | :--- | :--- | :--- |
| 20 | 31 | 73 | - | - |
| 30 | 20 | 49 | 98 | - |
| 40 | 12 | 31 | 72 | 88 |
| 60 | 6.7 | 18 | 41 | 50 |
| 80 | - | 10 | 25 | 31 |
| 100 | - | 6 | 15 | 20 |
| 120 | - | - | 10 | 13.5 |
| 140 | - | - | 6.3 | 8.5 |

Centered stripline in epoxy glass, Dk 4.5, t = 1.4 mil (36 µm), 8 mil (0.20 mm) dielectric above and below:

| W (mil / mm) | 1 / 0.025 | 3 / 0.08 | 5 / 0.13 | 10 / 0.25 | 20 / 0.51 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Z0 (Ω) | 78 | 61 | 50 | 36 | 22 |

<!-- rule: IMP-13 -->
### Measured Microstrip on Two-Layer and Thick Dielectrics
- **Action**: Estimate bare 2 oz microstrip over thick epoxy glass, for example on a two-layer board, from this table. Interpolate only between widths of the same dielectric.
- **Limit / Target** (measured example, read from a chart): 2 oz copper in air at 26°C, epoxy glass with Dk of about 6 at 1 kHz to 5 at 25 MHz.
- **Exceptions / Trade-offs**: With 1 oz copper or a Dk near 4, the real impedance is higher. With solder mask it is lower (IMP-09).
- **How to Check**: Enter the row nearest to your case in the solver, with 2 oz copper, Dk 5 and no mask. If the difference exceeds your impedance tolerance, look for a wrong input. Then solve the real stackup.

| H (mil / mm) | W in mil → Z0 in Ω |
| :--- | :--- |
| 60 / 1.52 | 3.5 → 151; 7.7 → 136; 12.6 → 118; 18.2 → 103; 23 → 95 |
| 44 / 1.12 | 2.6 → 136; 8 → 118; 11.7 → 107; 17.5 → 94; 22.5 → 86 |
| 31 / 0.79 | 2.3 → 125; 13.2 → 94; 18.6 → 85; 22.7 → 77 |
| 27 / 0.69 | 5.8 → 110; 11.7 → 93; 17.2 → 82 |
| 22 / 0.56 | 8.9 → 92; 10.7 → 85; 12.8 → 81; 19.8 → 68 |
| 14 / 0.36 | 5.2 → 90; 8.8 → 76; 10.4 → 72; 15.3 → 61 |
| 10 / 0.25 | 7.4 → 70; 8.8 → 64; 10.4 → 59; 16.8 → 45 |
| 8 / 0.20 | 7.7 → 62; 11 → 50; 14.8 → 42; 19.8 → 36 |

<!-- rule: IMP-14 -->
### When the Calculated Width Is Impractical
- **Action**: If too wide to route, use thinner dielectric or higher Dk. If too narrow to etch, reverse those changes. Confirm shared-layer targets with the fab.
- **Conditions**: Thinner lines at the same impedance need thinner dielectrics, whose tolerance weighs more. Match dielectric, copper and width to the nominal value and to both tolerance limits. Minimum trace width is in [dfm-and-fabrication.md](./dfm-and-fabrication.md).
- **Exceptions / Trade-offs**:
  - Higher Dk shrinks lines and antennas but raises insertion loss.
  - A net with a loss budget may need its wide trace: check the loss before narrowing it: [high-speed-materials-and-loss.md](./high-speed-materials-and-loss.md).
  - A thicker dielectric raises crosstalk and board thickness (IMP-02).
  - Multiple targets may be impractical on one layer. A format example shows 50 and 55 Ω single-ended and 100 and 120 Ω differential using distinct geometries. Apply IMP-02 before adopting them.
- **How to Check**: At nominal impedance every width is at or above the fab's minimum. Z0 at both limits of dielectric thickness and trace width stays inside the tolerance of IMP-15.

<!-- rule: IMP-15 -->
### Impedance Tolerance of ±10 Percent
- **Action**: Specify ±10 percent and design the circuit to work at both ends. Go tighter only if a noise budget needs it and the extra cost is accepted.
- **Limit / Target** (fab capability, confirm with your fab): ±10 percent of nominal, 45 to 55 Ω for 50 Ω. A 2003 capability chart lists ±10 percent as standard and ±5 percent as advanced. The cost chart behind the table gives ±5 Ω or 10 percent, whichever is greater, as standard working tolerance; its costs are for one 50 Ω single-ended value on inner layers.
- **Conditions**: Digital boards with 4 to 8 mil (0.10 to 0.20 mm) lines. All logic families meant for high speed work with ±10 percent.
- **Exceptions / Trade-offs**:
  - RF boards with wide traces (for example 25 mil, 0.64 mm) on thick dielectric (often 20 mil, 0.51 mm) can hold a much tighter value without extra cost: ask the fab.
  - Etched width and dielectric thickness set the limits. To steady the height, put trace and plane on the two sides of one core: [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md).
- **How to Check**: The drawing states a tolerance for every controlled value. Simulate the net at both ends of the tolerance, with the terminator at its own opposite limit.

| Tolerance (± of nominal) | Added board cost |
| :--- | :--- |
| 20% | 0% |
| 15% | 2% |
| 10% | 5% |
| 8% | 18% |
| 5% | 29% |

<!-- rule: IMP-16 -->
### Discontinuities Along the Path
- **Action**: Keep controlled cross sections uniform from driver to load. Check each table row even with termination.
- **Limit / Target** (rule of thumb): One reflection allowance covers layer steps and other discontinuities. Use the actual budget. Default to roughly 5 percent of swing from a 10 percent impedance change at full-swing incidence (50 to 55 Ω gives +4.76 percent).
- **Conditions**: Local reflected voltage = incident voltage × (Z2 − Z1) / (Z2 + Z1) from Z1 into Z2. A 55 to 45 Ω step reflects −10% of the incident wave. For a 1 V swing and a 1 V incident step, the local −100 mV exceeds 5% by magnitude. With 0.5 V incident, −50 mV just equals it. Electrically short features may disturb less.
- **Exceptions / Trade-offs**: Above about 1 GHz signal bandwidth (rise time about 0.35 ns or less) short features dominate the noise once the line itself is good: termination resistors, DC blocking capacitors, vias, connectors and test points. Noise budget: [critical-length-reflections-and-noise.md](./critical-length-reflections-and-noise.md).
- **How to Check**: List discontinuities pin to pin. Screen by summing worst-case unwanted voltage magnitudes. Simulate the path or use representative TDR evidence at the relevant edge to bound peak receiver error from the intended waveform, including timing and polarity. Intended open-end doubling is part of the target. Budget the combined error magnitude once (CRL-18). Redesign if over allowance. With insufficient evidence mark `unverified`.

| Source of change | What to do |
| :--- | :--- |
| Trace necking or width change on one layer, BGA breakout | Keep the narrow part short |
| Change of height or of copper thickness | Same layer type, or a new width per layer |
| Change of Dk along the line | One dielectric along the line |
| Stubs | Keep them short: [transmission-lines-and-terminations.md](./transmission-lines-and-terminations.md) |
| Loads | Spread them along the line (IMP-18) |
| Vias | IMP-17, IMP-18 |
| Connectors | Choose for impedance, also in the middle of the line |
| Copper cleared from the plane, antipad rows | Keep plane copper under the whole trace. A plane strip only as wide as the trace can raise Z0 by more than half: [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md). Never close an isolation barrier's gap for this, and run no trace over it: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md) |
| 90-degree corners | No concern on ordinary traces. On wide RF lines, very fast edges or many corners estimate the reflection; if too high, miter or use 45 degrees: [layout-setup-and-routing-strategy.md](./layout-setup-and-routing-strategy.md) |
| Poorly matched or missing termination | [transmission-lines-and-terminations.md](./transmission-lines-and-terminations.md) |

<!-- rule: IMP-17 -->
### Layer Changes on Fast Nets
- **Action**: Permit necessary layer changes on logic nets per table. Avoid vias on RF lines and gigabit links wherever possible.
- **Limit / Target** (rule of thumb): For drills of 13 mil (0.33 mm) or less in boards up to about 100 mil (2.5 mm) thick. The first row that fits applies:

| Net | Layer-change vias |
| :--- | :--- |
| RF transmission line | Avoid. If one is unavoidable, design it as part of the line and calculate its loss |
| Serial link of about 1 Gb/s or more, or edges faster than 0.2 ns | As few as possible. Model each one with its pads and antipads, and its stub above 5 Gb/s |
| Edges from 0.2 to 0.3 ns | Allowed. Include the vias in the simulation of the net |
| Edges of 0.3 ns or slower | Allowed, no fixed count. Watch the density (IMP-18) |

- **Conditions**: Match layer targets and provide a nearby [return path](./grounding-and-return-paths.md). At 50 Ω ±10 percent, check the possible 55 to 45 Ω step against IMP-16 even if both layers individually pass.
- **Exceptions / Trade-offs**:
  - The sources disagree. One avoids vias in RF and high-speed lines, another in general. A third found no significant effect of 13 mil vias (about 0.25 pF) even with 0.2 ns edges (its table caption says 0.3 ns), and much more reflection from one logic input. This rule follows it for logic, with 0.3 ns as default, and the first for RF and gigabit nets.
  - The finding does not cover large holes, such as press-fit pins in thick backplanes: from about 2.4 Gb/s their reflections add jitter.
  - Stub limits, backdrilling, antipad sizes: [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).
- **How to Check**: Report drill and via count per net. Simulate unavoidable RF vias. Model every via on gigabit links and edges below 0.2 ns. Include vias in simulations at 0.2 to 0.3 ns.

<!-- rule: IMP-18 -->
### Loads and Vias Spread Along a Line
- **Action**: Calculate effective impedance with distributed via and load capacitance. Spread features farther apart if needed.
- **Limit / Target** (rule of thumb, calculated): Added capacitance of about 23 percent of the line's own lowers Z0 by 10 percent. On a 50 Ω line this is about 0.8 pF per inch (0.3 pF/cm), or roughly 2 to 3 vias per inch with a 13 mil drill in a board about 100 mil (2.5 mm) thick. Default there: at most 2 per inch. For thicker boards calculate the number.
- **Conditions**: For features spread evenly and closely: Zeff = √(1000 × L0 / (C0 + n × Cx)), with Zeff in Ω, L0 = line inductance (nH/in), C0 = line capacitance (pF/in), n = features per inch, Cx = capacitance of one feature (pF). Example: on a 50 Ω line (L0 = 8.75, C0 = 3.5) one 5 pF input per inch gives 32 Ω, one 0.25 pF via per inch 48 Ω.
- **Exceptions / Trade-offs**: A denser line also gets electrically longer. Via capacitance follows the drilled size, not the finished hole, and the hole length: 2.5 times as much in a 250 mil (6.4 mm) board as in a 100 mil one.
- **How to Check**: Use the densest inch (25.4 mm) only for closely and evenly spaced features. Compare Zeff with ±10 percent or the tighter specified tolerance. Simulate the actual locations and loads if Zeff falls outside tolerance or the distribution assumption fails. A passing inch average cannot clear a cluster. Show combined reflections within IMP-16, valid receiver levels and delay within budget. Simulation does not relax bare-board tolerances.

Measured on a 100 mil thick test board: impedance (Ω) / capacitance per via calculated from it (pF):

| Vias per inch | Outer layer, 13 mil drill | Outer, 30 mil | Layer 4, 13 mil | Layer 4, 30 mil |
| :--- | :--- | :--- | :--- | :--- |
| 0 | 106 | 106 | 57 | 57 |
| 2.5 | 82 / 0.19 | 65 / 0.47 | 50 / 0.29 | 45 / 0.63 |
| 5 | 66 / 0.22 | 49 / 0.52 | 44 / 0.34 | 36 / 0.76 |
| 10 | 49 / 0.26 | 33 / 0.69 | 37 / 0.34 | 27 / 0.88 |

Typical parasitics. Reactance Xc = 1 / (2π × f × C), with f in Hz and C in F:

| Element | C (pF) | Xc (Ω) at 100 MHz | 1 GHz | 10 GHz |
| :--- | :--- | :--- | :--- | :--- |
| Via, 13 mil diameter, 100 mil tall | 0.3 | 5,300 | 530 | 53 |
| Active probe | 1.0 | 1,590 | 159 | 16 |
| 1 cm of 50 Ω line | 1.4 | 1,140 | 114 | 11 |
| 1 in of 50 Ω line | 3.5 | 455 | 45 | 4.5 |
| Memory input | 5.0 | 318 | 32 | 3.2 |
| Logic input, any family | 3 to 10 | 530 to 159 | 53 to 16 | 5.3 to 1.6 |

They count as signal content nears 1 GHz, and matter little at low frequencies.

<!-- rule: IMP-19 -->
### Zero-Ohm Resistors in Fast Nets
- **Action**: Before you add a 0 Ω resistor to a fast net for options or debugging, check that it still acts as a short at the signal's rise time. Use a physically small package.
- **Conditions**: Matters for rise times of 1 ns or faster, common on modern chips. Inductance depends on package size, termination style, trim and mounting. Often the part does no harm.
- **How to Check**: Simulate the net with the package inductance from the resistor data sheet, or compare the edge with and without the part on a prototype.

<!-- rule: IMP-20 -->
### Inductance and Capacitance per Length From Z0 and Delay
- **Action**: Take L0 and C0 of a line from its impedance and delay, not from plate estimates.
- **Limit / Target** (physical limit): Z0 = √(L0 / C0) and Tpd = √(L0 × C0), so C0 = Tpd / Z0 and L0 = Tpd × Z0. With Tpd in ps/in and Z0 in Ω, C0 is in pF/in, and L0 divided by 1000 in nH/in. For stripline Tpd = 85 × √Dk.
- **Conditions**: Trace resistance and dielectric leakage are neglected, which holds on most boards. Skin effect can make resistance count at very high frequencies on long traces; leakage starts to count above about 1 Gb/s. The full form is Z0 = √[(R0 + jωL0) / (G0 + jωC0)], with R0 and G0 = resistance and conductance per length, j = the imaginary unit and ω = 2πf.
- **Exceptions / Trade-offs**: For driver power, add up the whole net: pins, vias and 3.4 to 3.5 pF per inch (1.3 to 1.4 pF/cm) of 50 Ω trace. Example: 5.5 pF driver pin, two 6 pF loads, 6 vias at 1.3 pF and 7 in of trace make 49 pF, about half of it trace. The 1.3 pF is a budget value without hole size; for signal integrity use IMP-18.
- **How to Check**: Multiply back: 1000 × L0 / C0 equals Z0 squared.

| Line | Tpd (ps/in) | Z0 (Ω) | C0 (pF/in) | L0 (nH/in) |
| :--- | :--- | :--- | :--- | :--- |
| Stripline, Dk 4 | 170 | 50 | 3.4 | 8.5 |
| Calculator example, 6 mil trace 6 mil above a plane, effective Dk 3.09 | 149 | 65 | 2.28 | 9.70 |

<!-- rule: IMP-21 -->
### Capacitance of Wide Conductors and Conductor Pairs
- **Action**: Use the plate formula only where the overlap is at least about 10 times wider than the dielectric is thick. For ordinary traces use IMP-20. For flat pairs without a plane use the strip formula or the tables, and measure when the value matters.
- **Limit / Target** (physical limit for the formulas, typical values for the tables): The facing-strip formula reads about 4 percent low at w/s = 2 and 10 percent at w/s = 1. Against it, the plate formula misses about 14 percent at w/s = 10.
- **Conditions**: The tables are for 2 oz flexible wiring without ground planes nearby, read from charts. The side-by-side table also assumes no other conductors nearby, which is rare: a grounded conductor on each outer side lowers its values by about 20 percent, with one more between the two by about 85 percent. Side by side nearly all capacitance is fringing, with about half of that field in the air.
- **Exceptions / Trade-offs**: The plate formula misses the fringing field: a 5 mil trace 5 mil above its plane at Dk 4 gets 0.9 pF/in, but has about 2.9 pF/in as a buried line (58 Ω, 167 ps/in). Between two shields (values: IMP-12, IMP-20) capacitance rises with width and thinner insulation. Flex impedance: [flex-and-rigid-flex.md](./flex-and-rigid-flex.md).
- **How to Check**: Divide overlap width by dielectric thickness. Below about 10, replace the plate formula by the strip formula, a solver or IMP-20.

```text
Plates:         C = 0.225 × Dk × A / d
                C in pF, A = overlap area in in², d = dielectric thickness in in
                Example: 0.5 in² on 0.010 in at Dk 4 → 45 pF
Facing strips:  C = 2.7 × Dk × (w / s) × { 1 + [s / (π × w)] × [1 + ln(2π × w / s)] }
                C in pF/ft (× 3.28 = pF/m), w = width, s = separation, valid for w / s > 1,
                both strips fully enclosed in insulation
                Example: w = 0.10 in, s = 0.010 in, Dk 3 → 94 pF/ft
```

Two strips side by side in 5 mil (0.13 mm) polyester, calculated at 1 kHz, in pF/ft; width and gap in mil / mm:

| Width | Gap 90 / 2.3 | 60 / 1.5 | 30 / 0.76 | 15 / 0.38 |
| :--- | :--- | :--- | :--- | :--- |
| 20 / 0.5 | 4.5 | 5.0 | 6.0 | 7.4 |
| 30 / 0.8 | 4.8 | 5.4 | 6.5 | 7.8 |
| 50 / 1.3 | 5.4 | 6.0 | 7.2 | 8.5 |
| 100 / 2.5 | 6.6 | 7.1 | 8.5 | 9.3 |
| 200 / 5.1 | 7.5 | 7.9 | 9.0 | 9.7 |
| 300 / 7.6 | 8.0 | 8.3 | 9.3 | - |

Multiply by 0.90 for FEP, 0.93 for polyethylene, 1.21 for polyimide, 1.4 for PVC.

Two strips opposite each other on the faces of one film, in air, at 1 MHz: width in mil / mm for a given capacitance. The 15 mil curve is labeled Aclar; the others are assumed to be the same:

| Capacitance (pF/ft) | Film 15 mil (0.38 mm) | 10 mil (0.25 mm) | 7 mil (0.18 mm) |
| :--- | :--- | :--- | :--- |
| 40 | 80 / 2 | - | - |
| 80 | 160 / 4 | 100 / 2.5 | 70 / 1.8 |
| 120 | 250 / 6.4 | 160 / 4 | 110 / 2.8 |
| 160 | 330 / 8.4 | 220 / 5.6 | 150 / 3.8 |
| 200 | 420 / 10.7 | 280 / 7.1 | 190 / 4.8 |
| 240 | - | 340 / 8.6 | 230 / 5.8 |

<!-- rule: IMP-22 -->
### Signal and Return as Two Side-by-Side Traces
- **Action**: Where a signal has a return trace beside it and no plane below, estimate the pair with these formulas. Expect much higher impedance and loop inductance than over a close plane.
- **Limit / Target** (physical limit, approximate): L = 10.16 × arcosh(d / w) in nH/in for the loop, C = 0.707 × Dk / arcosh(d / w) in pF/in, Z0 = √(1000 × L / C) in Ω. DC resistance of both traces in series: R = 1.38 / (w × t) in Ω/in, with w and t in mil.
- **Conditions**: d = center-to-center distance, w and t = trace width and thickness, d and w in the same unit; copper. R holds as long as the skin depth is larger than t, in this example below 1 MHz.
- **Exceptions / Trade-offs**: Signal and return may be swapped. A distant plane helps less: 60 mil (1.5 mm) below a 6 mil trace gives 141 Ω and 20 nH/in, 6 mil below it 65 Ω and 9.7 nH/in (calculator examples).
- **How to Check**: Repeat the example: two 6 mil (0.15 mm) traces, 1.4 mil (36 µm) thick, on 50 mil (1.27 mm) centers, Dk 4 → arcosh(8.33) = 2.81, 28.5 nH/in for the loop (half of it per trace), 1.0 pF/in, 168 Ω, 0.16 Ω/in.

<!-- rule: IMP-23 -->
### Impedance Table for the Fab
- **Action**: Give the fab a table with one entry per net class and layer, and cite it in the fabrication notes. A width with a tight tolerance is not an impedance requirement.
- **Conditions**: Each entry states the items of the first table. Material and stackup must fit them: [stackup-and-materials.md](./stackup-and-materials.md).
- **Exceptions / Trade-offs**: If the stackup carries no impedance requirement, the fab reads it as total thickness and layer order only.
- **How to Check**: For every controlled net, all items of the first table can be read from the drawing without the layout file.

| Item | What to state |
| :--- | :--- |
| Nets | Net class and the list of its nets |
| Layer | Each layer the class uses, and layers where it is not allowed |
| Type and line model | Single-ended or differential; structure as calculated |
| Target and tolerance | In Ω, for example 60 Ω ±10% |
| Geometry | Trace width; for pairs also the spacing |
| Reference | Plane or planes on each layer |
| Frequency and test edge | IMP-08, IMP-27 |
| Measurement | How it is measured, on which coupon, and that a report is required |

Format examples only. Stackups are unknown. Do not reuse widths or assume multiple targets are authorized (IMP-02). As a note: "Layers 1 and 6: 60 Ω ±10% single-ended on 0.007 in (0.18 mm) lines. Layers 3 and 4: 60 Ω ±10% single-ended on 0.005 in (0.13 mm) lines, 100 Ω ±10% differential on 0.0045 in (0.114 mm) lines with 0.0095 in (0.241 mm) spacing." As a table, sizes in mil, trace/space, all ±10% and measured on a coupon:

| Layer | Data, single, 50 Ω | Bus, single, 55 Ω | Pair, 100 Ω differential (trace/space/trace/space to next pair on L4) |
| :--- | :--- | :--- | :--- |
| Top (L1), ref L2 | 9.5/10 | 7.75/10 | 5/6 |
| Signal 1 (L4), ref L3 and L6 | 4.5/4.5 | 3.725/4.25 | 4/10/4/10 |
| Signal 2 (L5), ref L3 and L6 | 4.5/4.5 | 3.725/4.25 | Not allowed |

<!-- rule: IMP-24 -->
### What the Fab May Adjust
- **Action**: State on the drawing which variables the fab may change to reach the impedance, and require a report of every change before the build. Do not let it adjust copper thickness.
- **Limit / Target** (rule of thumb): Finished widths may differ from yours by a couple of mil (about 0.05 mm). Leave room for that.
- **Conditions**: Ask about feasibility at the start of layout, not at release.
- **Exceptions / Trade-offs**:
  - Fix any dielectric that must keep its thickness, such as the one between a power and a ground plane, and give it a tolerance. Mark the other separations REF.
  - Never mark a dielectric REF that insulates between layers at very different voltages: state its minimum thickness. In high-voltage or isolation areas allow no change without your approval: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
  - On nets with a loss budget allow a new width only after a new loss calculation: [high-speed-materials-and-loss.md](./high-speed-materials-and-loss.md).
- **How to Check**: The notes name the free and the fixed variables and ask for approval of deviations. Every value the fab changed is entered in layout and solver.

| Variable | Fab may adjust |
| :--- | :--- |
| Dielectric thickness (prepreg choice) | Yes, where marked REF |
| Dk (material choice) | Yes on ordinary boards, after telling you. Not where you fixed the materials: [stackup-and-materials.md](./stackup-and-materials.md) |
| Trace width and spacing | Yes, for controlled traces, never below the spacing the voltage requires; with a loss budget only as in Exceptions |
| Finished copper thickness | No: it hardly moves Z0, and thinner copper cuts the current capacity of power traces on the layer |

<!-- rule: IMP-25 -->
### A Unique Width for Controlled Nets
- **Action**: Give the controlled nets of each layer a width no other net there uses, close to the calculated value.
- **Limit / Target** (rule of thumb): An offset of 0.1 mil (2.5 µm) is enough, for example 7.1 mil beside 7 mil, or 6.1 mil among 6 mil traces. It has no effect on impedance.
- **Conditions**: One width per impedance, layer and structure; one for the whole board does not work, because layers need different widths. The fab's software finds controlled nets by their exact width: once the fab has returned its widths, use exactly those, and agree any offset with it.
- **How to Check**: List the nets by width for each layer. The controlled width is the one agreed with the fab, and shows only controlled nets, and all of them.

<!-- rule: IMP-26 -->
### Coupons and Built-In Test Traces
- **Action**: Order a coupon and measurement report for every controlled board. Also provide one built-in test trace per controlled layer on high-speed boards.
- **Limit / Target** (rule of thumb): Built-in trace ≥ 6 in (152.4 mm), matching one identified controlled trace width on that layer. At each end provide holes to trace and nearest plane, 0.1 in (2.54 mm) apart, 30 mil (0.76 mm) finished (text says drilled).
- **Conditions**: Holes fit a 50 Ω probe. A single built-in trace checks its layer only at that width. Default coupon coverage per layer: each distinct controlled structure with its references, widths and pair gaps. For IMP-23 L4 use both single-ended widths and the differential pair. One conductor cannot verify differential impedance.
- **Exceptions / Trade-offs**:
  - Coupons may be lost, differ from the board or disappear before assembly and test. A built-in trace permits later stackup checks at no added cost.
  - Use the fab's standard coupon or customize for special features. A stepped panel-edge test stack allows sectioning.
  - One example specification measures coupons for every board; fewer samples need written approval.
- **How to Check**: Check panel drawing for coupon, part number, revision and date code, and high-speed layout for test traces. Before assembly verify in-tolerance results for every coupon structure. If a TDR lacks an ohms display, terminate a single trace to ground at the far end with a noninductive 0 to 200 Ω trimmer. Null the end reflection. Its measured resistance is Z0.

<!-- rule: IMP-27 -->
### TDR Edge for the Impedance Test
- **Action**: State the rise time of the TDR edge in the test specification and agree it with the fab.
- **Limit / Target** (rule of thumb): 125 to 175 ps. Most production testers had 175 ps at the time of the source: confirm with your fab.
- **Conditions**: Measured impedance depends on the edge. In the table one trace differs by up to 4.8 Ω, nearly the 5 Ω that ±10 percent of 50 Ω allows on one side.
- **How to Check**: The test note and the fab's report name the same edge. Compare your own TDR result with the fab's only at that edge.

| Trace on layer | 40 ps edge | 125 ps edge | 175 ps edge |
| :--- | :--- | :--- | :--- |
| L6 | 55.1 Ω | 53.9 Ω | 53.0 Ω |
| L8 | 57.4 Ω | 56.5 Ω | 52.6 Ω |
| L11 | 54.7 Ω | 53.2 Ω | 52.8 Ω |

<!-- rule: IMP-28 -->
### Antenna Feed and Matching Network
- **Action**: Place the footprint of a small pi network (shunt, series, shunt) at the point of the feed closest to the antenna. Put its parts as close together as possible, with ground vias as close to their pads as possible. Consider an RF connector footprint in line with the feed, marked do not populate.
- **Conditions**: To bypass the network, fit 0 Ω in the series position and leave the shunt positions empty. Component values come from measurement on the built board. Where the antenna goes is in [placement-and-floorplanning.md](./placement-and-floorplanning.md).
- **Exceptions / Trade-offs**:
  - An ESD part at the connector of an external antenna stays there: [emc-emi-and-esd.md](./emc-emi-and-esd.md). Default: take the lowest capacitance, run the line through its pad without a branch, and measure and match with it fitted.
  - Distant ground vias add inductance and make tuning harder. With the connector footprint you can cut the trace under it and measure the antenna or the radio with a vector network analyzer.
- **How to Check**: On the layout, no part lies between pi network and antenna except the connector of an external antenna and its ESD part, and each shunt part has a ground via at its pad. The test plan includes an analyzer measurement of the feed.

<!-- rule: IMP-29 -->
### Parts in RF Paths
- **Action**: In RF signal and matching paths use high-Q capacitors and inductors rated for the operating frequency, and name the exact part numbers in the parts list. Where a circuit asks for 50 Ω, specify 49.9 Ω.
- **Limit / Target** (standard value): 49.9 Ω is an E96 value. True 50 Ω resistors are rare and expensive, and the 0.1 Ω does not matter.
- **Conditions**: This includes the matching network or balun before the antenna of Bluetooth, Wi-Fi (2.4 GHz) and NFC chips. An example high-Q capacitor series has its self-resonance at 16 GHz.
- **Exceptions / Trade-offs**: High-Q capacitors are hard to find in packages larger than 0603. Air-core inductors usually have higher Q than ferrite-core ones. With ordinary parts filters miss their response, amplifiers oscillate, and a radio may not work at all.
- **How to Check**: For each part in the path, the data sheet shows Q at the operating frequency and a self-resonance above it. The parts list allows no substitute without approval.

<!-- rule: IMP-30 -->
### RF Connector Frequency Limits
- **Action**: Choose a coaxial connector whose rated frequency covers the signal. SMA is fine for most RF work. Above about 18 GHz a more expensive type is needed.
- **Limit / Target** (typical values, confirm in the connector data sheet): See the table, for reference only.
- **Exceptions / Trade-offs**: The source lists SSMA twice, at 12.4 and at 38 GHz; go by the data sheet. Mechanical choice is in [connectors-press-fit-and-hardware.md](./connectors-press-fit-and-hardware.md).
- **How to Check**: The data sheet of the exact part number gives a maximum frequency above the highest signal frequency.

| Maximum | Connector types |
| :--- | :--- |
| 200 to 500 MHz | Twinax (200), UHF and Triax (300), MHV (500) |
| 1 to 3 GHz | Mini-BNC, F (1); Mini-SMB (2); Mini-UHF (2.5); G, L (3) |
| 4 GHz | SMZ, SMB, HN, FAKRA; BNC (4 to 12) |
| 6 to 7.5 GHz | QMA, MMCX, MCX/OSX/PCX, HD-BNC, AMMC, AMC, AFI, OSMT, MHF-TI (6); 7/16 (7.5) |
| 9 to 10 GHz | MHF I, MHF I LK, MHF 4 (9); SSMC, 1.0/2.3 (10); SMC (7 to 10) |
| 11 to 15 GHz | TNC, SC, QN, N, C (11); MHF 4L, MHF 4L LK, MHF 5 (12); MHF 5L, MHF 7S (15) |
| 18 GHz | SMA, APC-7 (7 mm), Precision N, Precision TNC, U.FL/UMCC |
| 22 to 34 GHz | OSP (22); GMS (26.5); OSSP (28); 3.5 mm (34) |
| 40 to 50 GHz | SMP, GPO/OSMP, 2.92 mm, K, OS-50P (40); 2.4 mm, Precision APC (50) |
| 65 to 145 GHz | V, 1.85 mm, SMPS (65); 1.0 mm (110); 0.9 mm (120); 0.8 mm (145) |

<!-- rule: IMP-31 -->
### RF Amplifier Chains and Crossings
- **Action**: Isolate cascaded RF amplifier stages, for example with an attenuating pi network between each pair. Where an RF line must cross another trace on the same layer, you can use a surface-mount crossover part made for RF.
- **Conditions**: Attenuation keeps the output that leaks back to the input below the level that starts oscillation. Crossover parts are for right-angle crossings.
- **Exceptions / Trade-offs**: Separate types exist for RF over DC and RF over RF. Two examples are good up to 6 GHz.
- **How to Check**: Each stage boundary in the schematic has a pi network or other stated isolation. The crossover part is rated for the operating frequency and kind of crossing.

## Common Pitfalls, Myths & Trade-offs

<!-- rule: IMP-32 -->
### Myth: Impedance Changes With Line Length
- **Action**: Do not correct a trace width for line length. At constant cross section the impedance is the same for 1 cm and 1 km.
- **Conditions**: Z0 depends on L0 and C0 per unit length. Signal frequency changes it only through the Dk (IMP-08). The measured value also shifts with the test edge (IMP-27).
- **How to Check**: Nets of the same class and layer have the same width, whatever their length.

<!-- rule: IMP-33 -->
### Adjusting Dk Until a Formula Fits
- **Action**: Do not change the Dk to make a formula match one measured board. Use a field solver with the true Dk of the real glass and resin content.
- **Conditions**: A tuned Dk needs new trials for every material, and hides the true Dk you need for delay. A solver with a wrong Dk is wrong too.
- **How to Check**: The Dk used for impedance is the one used for delay and length matching, and it agrees with the laminate data for that construction and frequency.

<!-- rule: IMP-34 -->
### Unverified Formulas From Handbooks
- **Action**: Check each formula's range first, then compare with a solver. Avoid the plain plate microstrip and equivalent round-wire stripline formulas without such verification.
- **Conditions**: The 75 Ω chart example (IMP-12) has w/b = 17/50 = 0.34. The wire formula requires w/b much greater than 0.35, so this example cannot test it. The plate form (H / W × 377 with a Dk term) ignores fringing. Assuming ω means width and effective Dk is 5, a fringing correction gives about 290 Ω for a 12.6 mil trace over 60 mil dielectric. The 2 oz chart reads about 118 Ω but gives only material Dk.
- **How to Check**: Use IMP-06 only as a rough solver check. For W = H = 5 mil, T = 1.4 mil and Dk = 4 expect about 65 Ω for surface microstrip with air above or 43 Ω for centered stripline. Here b = 11.4 mil and w/b ≈ 0.44. Wire formula applicability remains unverified.

## Related Topics

- [stackup-and-materials.md](./stackup-and-materials.md): layer order, dielectric, copper.
- [high-speed-materials-and-loss.md](./high-speed-materials-and-loss.md): Dk, Df, loss, foil roughness.
- [crosstalk-differential-and-routing.md](./crosstalk-differential-and-routing.md): spacing, differential pairs, via fences.
- [fab-assembly-release-and-reviews.md](./fab-assembly-release-and-reviews.md): fabrication notes, drawings.

## Not Covered Here

- Chip antenna keepout: use the antenna or radio-module datasheet.
- Dimensions and formulas for coplanar waveguide with ground (CPWG): use a field solver or the fab's impedance calculator.
- NFC, RFID and wireless-charging coils: use the antenna design guide of the NFC or charger IC.
- Layout of RF amplifiers, LNAs, filters and couplers beyond IMP-29, IMP-31, high-power stage placement ([placement-and-floorplanning.md](./placement-and-floorplanning.md)) and test couplers ([dft-and-bringup.md](./dft-and-bringup.md)): use the RF part datasheet and its evaluation board layout.
- Millimeter-wave boards (24 and 77 GHz): use the hardware design guide of the radar or radio IC and the laminate maker's design data.
- Component values of a matching network: they need measurement (IMP-28).
- Layout of a coaxial launch (pad, ground vias, plane opening under the pad): use the footprint in the connector datasheet and a field solver with your stackup.

## Quick Review Checklist

- [ ] Table covers long nets, short nets ringing from reflections, all RF and specified nets with match, termination or documented exemption as applicable (IMP-01)
- [ ] Single-ended targets hold across layers per class. Departures from 50 Ω cite specifications and shared layers have fab confirmation (IMP-02)
- [ ] Each controlled class has a structure and reference planes named per layer (IMP-03)
- [ ] Controlled digital nets run on inner layers beyond the pin escape, or on outer layers calculated with plating and mask and accepted by the fab (IMP-04)
- [ ] Fast nets on both buried microstrip and stripline have one target impedance, and delay and crosstalk of the worse layer fit the net's budget (IMP-05)
- [ ] Final widths come from a field solver and are confirmed by the fab (IMP-06)
- [ ] Solver inputs are pressed height, finished width and copper, mask, and Dk of the real construction (IMP-07)
- [ ] Dk is taken at 0.35 / rise time or higher, or at the RF operating frequency (IMP-08)
- [ ] Outer lines are calculated with the mask and conformal coating they carry. Where the mask is open, copper for humid use has a finish, and any nickel in it is in the loss budget (IMP-09)
- [ ] No released width rests on the 2:1 rule, a chart or a closed formula alone (IMP-10, IMP-11, IMP-12, IMP-13)
- [ ] Z0 stays in tolerance at both limits of height and width (IMP-14)
- [ ] Tolerance is ±10 percent, or a tighter value has a reason and an accepted cost (IMP-15)
- [ ] Simulation or representative TDR evidence bounds peak unwanted receiver error including layer steps within one path allowance (IMP-16)
- [ ] Record drill and via count. Only for drills ≤13 mil (0.33 mm) on boards up to about 100 mil (2.5 mm), apply the first matching IMP-17 row. Avoid RF vias, calculate loss and simulate any unavoidable one. For links from about 1 Gb/s or edges below 0.2 ns, minimize vias and model each with pads and antipads, including stubs above 5 Gb/s. Simulate vias at 0.2 to 0.3 ns. For slower logic check density (IMP-17, IMP-18)
- [ ] Use the densest inch only for closely and evenly spaced features. Otherwise, or if effective impedance misses tolerance, simulate actual positions for combined reflections, receiver levels and timing. Keep bare-board tolerances (IMP-16, IMP-18)
- [ ] 0 Ω parts in nets with edges of 1 ns or faster are small packages and were checked (IMP-19)
- [ ] For every class the impedance table states nets, layers, line type, width (and spacing for pairs), target, tolerance, reference planes, frequency, test edge and how it is measured (IMP-23)
- [ ] The notes name what the fab may adjust, fix the copper thickness and any dielectric that insulates very different voltages, and protect the width of nets with a loss budget. They require a report of every change before the build, and approval for other deviations and for any change in high-voltage or isolation areas (IMP-24)
- [ ] Per layer and structure, controlled widths match fab agreement and identify only the intended nets (IMP-25)
- [ ] Coupon and report cover each controlled geometry per layer, including pairs. High-speed boards also carry one built-in test trace ≥6 in (152.4 mm) per controlled layer (IMP-26)
- [ ] The TDR edge is stated and agreed with the fab (IMP-27)
- [ ] The antenna feed has a pi network footprint closest to the antenna (at most an antenna connector and its ESD part between), with ground vias at the pads (IMP-28)
- [ ] RF path parts are high-Q types rated for the frequency, with exact part numbers (IMP-29)
- [ ] The RF connector's data sheet limit is above the highest signal frequency (IMP-30)
