# Laminate Callouts and Construction

## When to Read This

- Laminate, prepreg or copper foil callouts (IPC-4101, IPC-4103, IPC-4562).
- Choosing foil or core construction, prepreg plies, glass style or resin content, and checking resin fill.
- Judging laminate effects on fabrication and cost.

Where to start:
- Material note for an ordinary board: LPC-01, LPC-02, LPC-03, then LPC-31.
- Multilayer construction: LPC-12, LPC-14, LPC-15, LPC-16; with inner copper of 2 oz or more also LPC-17.
- Layers at different voltages: LPC-15, LPC-10, and first [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).

Terms: a core (laminate) is fully cured dielectric, usually with copper on both sides. Prepreg is partly cured, without copper: it melts in the press, fills copper gaps and bonds the layers. An opening is the space between two copper layers. Resin content is percent by weight. Tg = glass transition temperature, Td = decomposition temperature.

## Core Rules & Quantitative Guidelines

<!-- rule: LPC-01 -->
### What the Material Callout Must State
- **Action**: State the material in the drawing notes or specification, as in the table. CAD layer data cannot carry it.
- **Conditions**: How much to fix depends on the board type: [stackup-and-materials.md](./stackup-and-materials.md). Ask the fab first which thicknesses and tolerances it can press.
- **Exceptions / Trade-offs**:
  - Without a good reason (last table row), let the supplier use its preferred resin system and any glass weave to IPC-4101.
  - Do not copy sample notes. One for a high layer count board asks for at least two plies and 50 percent resin everywhere, and only glass styles 106, 1080, 2113 and 2116. That rules out common single-ply and several two-ply cores in LPC-19.
- **How to Check**: The notes and the stackup table alone name the material (sheet number, or IPC-4101 with minimum Tg and Td), the test method of each Tg and Td, the foil of each layer, and for each opening a thickness or, where allowed, "fab to determine". Wording: [fab-assembly-release-and-reviews.md](./fab-assembly-release-and-reviews.md).

| Item | State it |
| :--- | :--- |
| Material family with IPC sheet number, for example IPC-4101/24, or at least "per IPC-4101" with minimum Tg and Td | Always |
| Minimum Tg and Td, and any special need: high Tg, RoHS, halogen-free. Example: "FR-4 or equivalent per IPC-4101, Tg ≥ 170°C, Td ≥ 330°C" | When the design or assembly needs them. State high Tg even if a product is named, so that no substitute loses it. Test method of each value: [laminate-selection.md](./laminate-selection.md) |
| Foil weight of outer, inner signal and inner plane layers | Always, in the note or the stackup table |
| Base thickness between copper layers | Always, in the stackup table: fixed, reference or "fab to determine", as the board type asks. Between layers at very different voltages always a minimum: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md) |
| Impedance and other electrical limits | When the board has them |
| Pressed thickness tolerance of a prepreg opening, resin content, glass style, roughness of the bonded foil side | When electrical performance or CAF resistance depends on the construction: [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md) |

<!-- rule: LPC-02 -->
### IPC-4101 Sheet Plus Written Exceptions
- **Action**: Pick the IPC-4101 specification sheet (slash sheet) that meets most of your needs, and list each exception, addition or deletion.
- **Conditions**: IPC-4101 covers copper-clad laminate and prepreg for rigid and multilayer boards. A sheet limits properties such as Tg, copper peel strength, resistivity, moisture absorption, breakdown voltage, permittivity, loss tangent, flexural strength and arc resistance. Many newer sheets also limit Td, thermal expansion and time to delamination (T260, T288). Class specifications add size, bow and twist, thermal conductivity and others. AABUS means "as agreed between user and supplier": no industry value exists.
- **Exceptions / Trade-offs**: Very smooth foil for signal integrity may miss the peel strength of the sheet. Keep the sheet and make an exception, if thermal reliability with that foil has been validated.
- **How to Check**: Compared line by line, every miss of the laminate and foil data sheets is a written exception, and every AABUS entry you rely on has an agreed value. The sheet is of the latest revision.

<!-- rule: LPC-03 -->
### IPC-4101 Sheets for FR-4
- **Action**: Choose the sheet by minimum Tg, then by filler, then by whether bromine and chlorine are limited.
- **Limit / Target** (standard values, not a complete list; confirm against the current IPC-4101 revision): See the table. All are woven E-glass, mainly epoxy, UL 94 V-0 or better.
- **Conditions**: Inorganic filler is used to lower z-axis expansion; it makes drilling harder (LPC-27).
- **Exceptions / Trade-offs**:
  - The list gives neither Td nor cure chemistry, which decide lead-free suitability. Add them to the note, see [laminate-selection.md](./laminate-selection.md).
  - /122 has the flame retardants of the halogen-free sheets, but no Br and Cl limit is shown. For halogen-free use the last column.
  - Sheets /92 to /95 are also described as halogen-free FR-4 (/92 and /94 phosphorus, /93 and /95 aluminum hydroxide), but are missing from the list.
- **How to Check**: The row of the called-out sheet matches the Tg in the note, its column the halogen requirement.

| Minimum Tg | Inorganic filler | No Br and Cl limit shown | Limits on Br and Cl |
| :--- | :--- | :--- | :--- |
| 110°C | none noted | /21, /121, /122 | - |
| 110°C | yes | /97, /101 | /127 |
| 150°C | none noted | /24, /124 | /125 |
| 150°C | yes | /98, /99 | /128 |
| 170°C | none noted | /26, /129 | /131 |
| 170°C | yes | /126; /72 and /73 (epoxy with cyanate ester) | /130 |

<!-- rule: LPC-04 -->
### IPC-4101 Sheets for High-Performance Resins and Heat-Conducting Dielectrics
- **Action**: Use this table when the design needs a resin or reinforcement beyond epoxy on E-glass, or a dielectric that must itself conduct heat. Check the UL 94 column. For a heat-conducting dielectric add the required conductivity in W/m-K; the list gives none.
- **Limit / Target** (standard values, not a complete list; confirm against the current IPC-4101 revision): See the table. E-glass is woven unless noted.
- **Conditions**: Whether such a resin is justified: [laminate-selection.md](./laminate-selection.md). Compare a heat-conducting dielectric with thermal vias and planes: [thermal-management.md](./thermal-management.md).
- **Exceptions / Trade-offs**: Many rows are rated only HB or V-1. A product that needs V-0 can use /44, /58, /61 or /102. For /31 to /35 no UL 94 class is given: take it from the data sheet. The low Tg of some matters for soldering.
- **How to Check**: Tg, UL 94 class and halogen limit in the note agree with the row of the called-out sheet. A sheet from /31 to /35 has a conductivity number beside it.

| Sheet | Resin | Reinforcement | Tg (°C) | UL 94, notes |
| :--- | :--- | :--- | :--- | :--- |
| /25; /103 | Epoxy/PPO | E-glass | 150-200; 150 min | V-1; /103 filled |
| /27 | Epoxy | Cross-plied unidirectional E-glass | 110 min | V-1 |
| /29 | Epoxy/cyanate ester | E-glass | 170-220 | V-1 |
| /30 | BT/epoxy | E-glass | 170-220 | HB |
| /40; /41 | Polyimide | E-glass | 200 min; 250 min | HB, with or without filler |
| /42 | Polyimide/epoxy | E-glass | 200 min | HB, with or without filler |
| /43 | Polyimide | E-glass | 250 min | HB, filled |
| /44 | Polyimide, nitrogen or inorganic flame retardant | E-glass | 250 min | V-0, filled, limits on Br and Cl |
| /50; /55 | Epoxy | Woven; nonwoven aramid | 150-200 | V-1 |
| /53 | Polyimide | Nonwoven aramid | 220 min | HB |
| /58 | Epoxy/nonepoxy, phosphorus | Nonwoven aramid | 135-185 | V-0, limits on Br and Cl |
| /60 | Polyimide | Woven quartz | 250 min | HB |
| /61 | Cyanate ester | Woven quartz | 220 min | V-0 |
| /70; /71 | Cyanate ester | Woven S-2 glass; E-glass | 230 min | V-1 |
| /90; /91 | PPE; /90 with bromine/antimony | E-glass | 175 min | V-1 |
| /96 | PPE, phosphorus | E-glass | 175 min | V-1, limits on Br and Cl |
| /102 | Modified PPE | E-glass | 185 min | V-0, filled |
| /31; /33, /34 | Epoxy, heat conducting | None (film) | 90 min; 150 min | Filled |
| /32 | Epoxy, heat conducting | E-glass | 90 min | Filled |
| /35 (CEM-3) | Epoxy/phenolic with phosphorus, heat conducting | E-glass | 110 min | Filled |

PPO = polyphenylene oxide, PPE = polyphenylene ether, BT = bismaleimide triazine.

<!-- rule: LPC-05 -->
### Paper, Composite and Older Glass Grades
- **Action**: Before you accept a legacy grade name, check whether it is flame retardant: near-identical grades differ only in that. Then call it out by the IPC-4101 sheet.
- **Limit / Target** (standard values, not a complete list; confirm against the current IPC-4101 revision): See the table. "Limited" means limits on Br and Cl.
- **Conditions**: NEMA grades that are not flame retardant: XXXPC, G-10, CEM-2, CEM-4, CRM-6, CRM-8. Flame retardant: FR-2 to FR-6, CEM-1, CEM-3, CRM-5, CRM-7. G-10 is epoxy on woven glass like FR-4, but not flame retardant. Use of these grades: [laminate-selection.md](./laminate-selection.md).
- **How to Check**: The drawing gives a sheet number, and the UL 94 class of that sheet meets the product requirement.

| Sheet | Grade | Build | Tg | UL 94 |
| :--- | :--- | :--- | :--- | :--- |
| /00, /01 | XPC, XXXPC | Paper, phenolic | none | HB |
| /02; /03 | FR-1; FR-2 | Paper, phenolic | none | V-1 |
| /05 | FR-2 | Paper, phenolic with phosphorus, limited | none | V-1 |
| /04 | FR-3 | Paper, epoxy | none | V-1 |
| /10; /15; /80 | CEM-1 | Glass faces, paper core, epoxy/phenolic, /10 with or without filler; /15 with phosphorus, limited; /80 for additive plating | 100°C min | V-0 |
| /12; /14; /81 | CEM-3 | Glass faces, nonwoven glass core, epoxy, /12 with or without filler; /14 with phosphorus, limited; /81 for additive plating | none | V-0 |
| /16 | CEM-3 | Same build, epoxy/phenolic, filled | 100°C min | V-0 |
| /11 | CRM-5/11 | Glass faces, nonwoven glass core, polyester/vinyl ester, filled | none | V-1 |
| /13 | - | Woven glass, polyester/vinyl ester, filled | none | V-1 |
| /20 | G-10 | Woven glass, epoxy | none | HB |
| /22 | G-11 | Woven glass, epoxy with hot strength, not flame resistant | 135-175°C | HB |
| /23 | FR-5 | Woven glass, flame-resistant epoxy with hot strength | 135-185°C | V-1 |

<!-- rule: LPC-06 -->
### IPC-4103 for High-Speed and Microwave Laminates
- **Action**: Specify high-speed, RF and microwave laminates to IPC-4103. Choose the sheet by dielectric constant (Dk) range, state whether you need low or high performance in loss (Df), and call out the bonding layer with its own number.
- **Limit / Target** (standard values from revision A, confirm against the current IPC-4103): See the table. Laminates under IPC-4103 usually have a Df below 0.005.
- **Conditions**: The table names no test frequency. Designations and foil codes can differ from IPC-4101 (LPC-08, LPC-09).
- **Exceptions / Trade-offs**: A Dk range is too wide for an impedance calculation. Take the design value from the product: [high-speed-materials-and-loss.md](./high-speed-materials-and-loss.md).
- **How to Check**: Verify both sheet numbers and each product's Dk against its own sheet range. For Dk 2.20, 11.01, values between ranges or Df exactly at cutoff, leave classification unverified pending current sheet and precision rules. Never round into a class. Specify maximum Df, frequency, method and resin content or construction.

| Laminate | Bonding layer | Dk range | Df dividing low from high performance |
| :--- | :--- | :--- | :--- |
| /200 | /500 | below 2.20 | 0.0015 |
| /210 | /510 | 2.21 to 2.33 | 0.0020 |
| /220 | /520 | 2.34 to 2.65 | 0.0025 |
| /230 | /530 | 2.66 to 3.05 | 0.0025 |
| /240 | /540 | 3.06 to 3.58 | 0.0025 |
| /250 | /550 | 3.59 to 4.50 | 0.0025 |
| /260 | /560 | 4.51 to 5.99 | 0.0025 |
| /270 | /570 | 6.00 to 8.99 | 0.0025 |
| /280 | /580 | 9.00 to 11.00 | 0.0025 |
| /290 | /590 | above 11.01 | 0.0025 |

<!-- rule: LPC-07 -->
### Legacy IPC-4103 Sheet Numbers
- **Action**: Use this table only to read older drawings. For a new or revised drawing use LPC-06.
- **Limit / Target** (standard values, legacy revision): See the table. Glass is E-glass.
- **How to Check**: No new drawing carries an IPC-4103 sheet number from /01 to /17. The Dk of the replacement lies in both the old and the new range.

| Resin, filler | Glass | Sheet: Dk range |
| :--- | :--- | :--- |
| PTFE | Woven | /01: 2.45-2.65; /02: 2.40-2.60; /05: 2.15-2.35; /09: 2.70-3.60 |
| PTFE | Nonwoven | /03 and /04: 2.15-2.35 |
| PTFE, ceramic | With or without glass | /06: 3.00 max; /07: 5.0-7.0; /08: 7.5-11.0 |
| PTFE, ceramic | Woven or nonwoven | /16: 3.00-4.90 |
| Hydrocarbon, ceramic | Woven | /10: 3.25-3.45; /11: 3.40-3.60 |
| Hydrocarbon | Woven | /17: 2.50-3.60 |
| Polyester, kaolin (CRM-5) | Woven faces, nonwoven core | /12: 3.00-4.50; /13: 3.00-3.50 |
| Polyester | Woven | /14: 3.00-4.00 |
| Thermoplastic | None | /15: 1.98-2.35 |

<!-- rule: LPC-08 -->
### Reading Laminate and Prepreg Designations
- **Action**: Write or decode an IPC-4101 designation field by field with the tables. For laminate add whether the thickness is measured over the dielectric or over the copper. For prepreg agree values and tolerances for resin content and flow with the supplier, because the designation names only methods.
- **Conditions**: Examples: laminate "L 25 1500 C1/C1 A A", prepreg "P 25 E7628 TW RE VC". Confirm the format against the current IPC-4101 revision.
- **Exceptions / Trade-offs**: The four thickness digits have no unit sign. 1500 is 1.5 mm in the metric form; the same laminate is 0591 (59.1 mil) in the inch form.
- **How to Check**: Decode the string without its context. The thickness is plausible in the unit stated on the drawing, both foil letters are in LPC-09, and the tolerance class fits the measuring surface: A to D without copper, K to M with copper. Each prepreg method code other than 00 has a number with tolerance beside it.

| Laminate field | Meaning |
| :--- | :--- |
| L | Laminate |
| 25 | Specification sheet number |
| 1500 | Nominal thickness: millimeters, tenths, hundredths, thousandths; or ten-thousandths of an inch |
| C1/C1 | Foil type letter (LPC-09) and weight designator for each side; 1 = 1 oz. Weights: [stackup-and-materials.md](./stackup-and-materials.md) |
| A | Thickness tolerance class A, B, C, D, K, L or M (LPC-10) |
| A | Surface quality class A, B, C, D or X (LPC-11) |

| Prepreg field | Meaning (00 in a method field = none specified) |
| :--- | :--- |
| P, 25 | Prepreg, specification sheet number |
| E7628 | E-glass, style 7628 |
| TW | Resin content method: RC = percent resin content, TW = treated weight |
| RE | Flow method: MF = resin flow percent, SC = scaled flow thickness, NF = no flow, RE = rheological flow, DH = delta H, PC = percent cure |
| VC | Optional method: VC = volatile content, DY = dicy inspection, GT = gel time |

<!-- rule: LPC-09 -->
### Foil Type Letters and Foil Grades
- **Action**: Match letters to foil. Default to grade 3 on multilayer inner layers, H for standard HTE or S for reverse-treated HTE (LPC-24). Verify alternatives per LPC-23.
- **Limit / Target** (standard values, confirm against the current IPC-4101 and IPC-4562 revisions): See the table. ED = electrodeposited, HTE = high-temperature elongation.
- **Conditions**: Grades 1 and 3 are the most used. Thin foils are named by their thickness in µm.
- **Exceptions / Trade-offs**: The letter R is ambiguous. In the laminate callout it means reverse-treated grade 1, without the hot elongation requirement; in the foil standard R is the code of the reverse treatment itself. Write S and "grade 3" to get both. Grades 4 and 6 are missing from the foil grade list, so confirm them before use.
- **How to Check**: Check each letter below. Reject inner C, D or R unless a note specifies grade 3 or a verified more ductile foil (LPC-23).

| Letter | Foil | IPC-4562 grade |
| :--- | :--- | :--- |
| C; D | ED, standard; double treated | 1 |
| R | ED, reverse treated | 1 |
| G | ED, high ductility | 2 |
| H; P | ED, HTE; HTE double treated | 3 |
| S | ED, HTE, reverse treated | 3 |
| Z | ED, HTE, double treated, for buried capacitance | 3 |
| J | ED, annealed | 4 |
| A; B | Rolled; rolled and treated | 5; not given |
| K | Rolled, light cold rolled | 6 |
| L | Rolled, annealed | 7 |
| M | Rolled, low-temperature annealable | 8 |
| N; U; Y; O | Nickel; aluminum; copper-invar-copper; no cladding | not given |
| T; X | By purchase order; as agreed between user and supplier | - |

Further grades without a letter in the list: 9 nickel, 10 ED low-temperature annealable, 11 ED annealable.

<!-- rule: LPC-10 -->
### Thickness Tolerance Class
- **Action**: Choose the class from the tolerance that impedance or insulation needs. Where the smallest copper-to-copper distance matters, specify class D: only it measures the true minimum, between the foil teeth, on a microsection.
- **Limit / Target** (standard values for bare laminate, ± unless signed; confirm against the current IPC-4101 revision): See the table.
- **Conditions**: Classes A, B and C are micrometer readings without copper. They show about the maximum thickness, because the teeth of both foils reach into the dielectric. K, L and M have the same limits but are measured over the copper. C and M are the tightest. A 0.10 mm (4 mil) core varies by ±25 percent in class A, ±18 percent in B and ±13 percent in C.
- **Exceptions / Trade-offs**: Only delivered laminate is covered. Use nominal mm here, never rounded mil. Class D ends at 0.785 mm (≈30.9 mil). For gaps between rows check current IPC-4101 precision rules before assigning. Insulation minima come from the [safety standard](./clearance-creepage-and-spacing.md).
- **How to Check**: Check impedance at both tolerance extremes. For insulating cores in class D rows, specify D and check nominal minus lower allowance against the required minimum. Measure between planes through opposing highest copper peaks. Specify minimum directly for prepreg and thicker cores, including 31 mil (0.7874 mm).

| Nominal, mm (mil) | A/K, mm (mil) | B/L, mm (mil) | C/M, mm (mil) | D, mm (mil) |
| :--- | :--- | :--- | :--- | :--- |
| 0.025-0.119 (1.0-4.7) | 0.025 (0.98) | 0.018 (0.71) | 0.013 (0.51) | −0.013/+0.025 (−0.51/+0.98) |
| 0.120-0.164 (4.7-6.5) | 0.038 (1.50) | 0.025 (0.98) | 0.018 (0.71) | −0.018/+0.030 (−0.71/+1.18) |
| 0.165-0.299 (6.5-11.8) | 0.050 (1.97) | 0.038 (1.50) | 0.025 (0.98) | −0.025/+0.038 (−0.98/+1.50) |
| 0.300-0.499 (11.8-19.6) | 0.064 (2.52) | 0.050 (1.97) | 0.038 (1.50) | −0.038/+0.050 (−1.50/+1.97) |
| 0.500-0.785 (19.7-30.9) | 0.075 (2.95) | 0.064 (2.52) | 0.050 (1.97) | −0.050/+0.064 (−1.97/+2.52) |
| 0.786-1.039 (30.9-40.9) | 0.165 (6.50) | 0.10 (3.94) | 0.075 (2.95) | - |
| 1.040-1.674 (40.9-65.9) | 0.190 (7.48) | 0.13 (5.12) | 0.075 (2.95) | - |
| 1.675-2.564 (65.9-100.9) | 0.23 (9.06) | 0.18 (7.09) | 0.10 (3.94) | - |
| 2.565-3.579 (101.0-140.9) | 0.30 (11.8) | 0.23 (9.06) | 0.13 (5.12) | - |
| 3.580-6.35 (140.9-250) | 0.56 (22.0) | 0.30 (11.8) | 0.15 (5.91) | - |

<!-- rule: LPC-11 -->
### Surface Quality Class of the Foil
- **Action**: Choose the surface quality class by how many pits and dents the copper may have. Class D is the strictest.
- **Limit / Target** (standard values, confirm against the current IPC-4101 revision): Maximum total points in 300 × 300 mm (11.8 × 11.8 in), see the second table.
- **Conditions**: Score each indentation by longest dimension in mm here. Ignore overlapping mil ranges. For example, 9 mil = 0.2286 mm scores one point. For unlisted measurements, including between increments, leave scores unverified pending current IPC-4101 measurement and rounding rules.
- **How to Check**: Sum points. Check class size limits separately against the finest trace, gap or contact. A and B limit points only.

| Longest dimension, mm | 0.13-0.25 | 0.26-0.50 | 0.51-0.75 | 0.76-1.00 | over 1.00 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Approximate mil, reference only | 5-9 | 9-19 | 19-29 | 29-39 | over 39 |
| Points | 1 | 2 | 4 | 7 | 30 |

| Class | A | B | C | D | X |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Maximum points | 29 | 17 | 5 | 0, no resin spots | As agreed |
| Longest dimension | - | - | 380 µm (15 mil) or less | below 125 µm (4.9 mil) | As agreed |

<!-- rule: LPC-12 -->
### Foil Construction as the Default
- **Action**: Plan multilayer boards as foil construction: the outer layers start as copper foil on prepreg, and inside, etched cores alternate with prepreg.
- **Limit / Target** (rule of thumb): If cores and prepreg alternate, a board with n layers (n even) needs n/2 − 1 cores. With cores on the outside (core or clad construction, cap lamination) it needs n/2.
- **Conditions**: This is the cheapest and by far the most common method: one core less to buy, etch, image and handle, and a freer choice of glass and resin to reach the impedance.
- **Exceptions / Trade-offs**:
  - Boards with build-up layers added in steps, or with foil between prepreg sheets, can have fewer cores: [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md).
  - Traces can run on every layer: "only core layers can be routed" is a myth.
  - For a core with copper on one side (odd layer count), have one side of double-sided laminate etched off. The imprint of the copper teeth bonds well; laminate bought single-sided is slick and needs aggressive preparation.
  - For buried vias, cores can be printed, drilled and plated one by one before the final lamination: [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).
- **How to Check**: The first dielectric on each side is prepreg, and an even layer count n has n/2 − 1 cores. If not, the design file names the reason: LPC-13, build-up layers or foil between prepreg sheets. The fab has said how it makes any single-sided core.

| Layers | Foil construction | Core construction |
| :--- | :--- | :--- |
| 4 | L1, prepreg, L2 core L3, prepreg, L4 | L1 core L2, prepreg, L3 core L4 |
| 6 | Cores L2-L3, L4-L5 | Cores L1-L2, L3-L4, L5-L6 |
| 8 | Cores L2-L3, L4-L5, L6-L7 | Cores L1-L2, L3-L4, L5-L6, L7-L8 |

<!-- rule: LPC-13 -->
### When Core Construction on the Outside Is Worth It
- **Action**: Put cores on the outside only for a reason in the table, and agree thicknesses and lamination with the fab first.
- **Conditions**: One extra clad core raises cost. One fewer prepreg opening, no loose foil and patterning only one side of each outer core before lamination partly offset it.
- **Exceptions / Trade-offs**: Yield risk: the outer copper must stay under the image mask through all inner layer steps, and a scratch in it causes shorts or opens.
- **How to Check**: The design file names a row of the table, and the fab has confirmed the outer core thickness and quoted the extra core.

| Reason | Detail |
| :--- | :--- |
| Special laminate between L1 and L2 | For example an expensive microwave laminate outside and low-cost laminate inside |
| L1-L2 blind vias | Only if neither laser nor controlled-depth drilling is available |
| Very flat surface | In a foil build, heavy copper on the next layer can print the weave or the circuit pattern through ("telegraphing") |
| Tight thickness between L1 and L2 | Cured laminate holds thickness better than prepreg (LPC-14) |
| Very thin cores | The other pairing can avoid a core with signals on both sides; more copper stays, so it handles better |
| Thin plane pair cannot fit two prepreg plies | Swap cores and prepregs throughout the alternating build per [STK-08](./stackup-and-materials.md). Recheck ply requirements (LPC-15) and impedance |

<!-- rule: LPC-14 -->
### Thickness-Critical Dielectric Belongs in a Core
- **Action**: Put two layers whose distance must be tightly controlled on the two sides of one core. For controlled impedance, etch the signal layer and its reference plane back to back on the same core, and make that core thinner than the prepreg on the other side of the signal layer.
- **Conditions**: Controlled impedance layers, and layers with a high voltage between them (insulation: LPC-15). Cured laminate holds its thickness better than pressed prepreg, most of all with a single ply of glass. A plane on the same core also steadies the signal layer, which helps registration.
- **Exceptions / Trade-offs**:
  - In a foil build the outer layers always lie over prepreg. Calculate their impedance with the pressed thickness and its tolerance from the fab, or use LPC-13.
  - Signal pairs with buried vias must share one core, so their distance to the plane depends on prepreg: [stackup-and-materials.md](./stackup-and-materials.md).
- **How to Check**: In the stackup every inner controlled impedance layer shares a core with its reference plane, thinner than the prepreg on its other side, or an exception is written down and the calculation uses the fab's prepreg tolerance.

<!-- rule: LPC-15 -->
### One Ply of Glass or Two
- **Action**: Use one ply of glass where it reaches the thickness and has enough resin. Use two plies in the cases of the table.
- **Limit / Target** (rule of thumb): Cores up to 5 mil (0.127 mm): one ply is standard. 5 to 8 mil (0.20 mm): one or several, by use. Above: always several.
- **Conditions**: One ply costs less and gives better thickness control. One ply of 7628 instead of two of 1080 also has less resin and so less z-axis expansion. Single plies are common in HDI.
- **Exceptions / Trade-offs**:
  - Two plies everywhere is outdated advice: single plies once had more defects.
  - Sources disagree about power and ground pairs. One recommends two plies against breakdown, another for high voltage differences or high power. Default to two. If two cannot fit, allow a single-ply core even below 100 µm (4 mil) only for a low-voltage pair without high power. Never substitute single prepreg or override safety or project requirements. Two plies of 106 prepreg start near 3.5 mil (0.09 mm) before copper fill. Minimize pair thickness for [plane capacitance](./power-integrity-and-pdn.md).
  - Neither a ply count nor a laminate's breakdown figure (V/mil) is an allowed voltage. The minimum insulation thickness, and any required number of layers, come from the safety standard: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md). DC voltage across a thin dielectric in heat and humidity can also grow conductive filaments from layer to layer: [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md).
- **How to Check**: For each opening verify required plies, maximum voltage difference, high-power status and any minimum insulation thickness. High power always requires at least two plies, even at low voltage. If power classification is unknown, leave single-ply eligibility unverified.

| Use two plies | Reason |
| :--- | :--- |
| Core thinner than 100 µm (4 mil) between planes at different voltages | Common practice, costs more |
| Prepreg between planes at different voltages | One thin ply is a higher risk |
| Large voltage difference between any facing layers, or high power between planes | Extra separation against breakdown; beyond planes a cautious default |
| Prepreg next to copper of 2 oz (70 µm) or more, unless the exception in LPC-17 applies | One ply often has too little resin |
| Military and aerospace specifications | Often demanded |

<!-- rule: LPC-16 -->
### Resin Fill Check for Every Prepreg Opening
- **Action**: Choose prepreg by glass style and thickness. Check that its resin fills all gaps in the copper on both sides of the opening and leaves a little resin between copper and glass.
- **Limit / Target** (physical limit): Resin available = prepreg thickness − glass thickness, summed over the plies. A patterned layer needs about its copper thickness × the share of its area without copper. Copper thickness: 0.5 oz 0.68 mil (17 µm), 1 oz 1.35 mil (34 µm), 2 oz 2.70 mil (69 µm). Add the needs of both layers. An outer foil is still unetched in the press and needs none.
- **Conditions**: Too little resin causes "glass stop": the cloth is pressed onto the copper. It harms thermal reliability and resistance to CAF (conductive anodic filament). Lack of resin is a main cause of failures in assembly and use. Wrong glass or resin next to thick copper also traps volatiles, which form blisters. Voids gather near the panel edge, where pressure is low.
- **Exceptions / Trade-offs**:
  - The table shows one product at one flow value, before filling. Over patterned copper the pressed dielectric is thinner: use the fab's value for impedance.
  - The resin column is computed with the reference glass thickness of LPC-21. Pressed glass can be thinner, so it is a first estimate.
  - Repeat the check for another resin system. Resin content is by weight, so a denser resin has less volume at the same percentage.
  - Large empty areas on planes need so much resin that glass stop and voids follow. Fill them with copper if the design allows, see [dfm-and-fabrication.md](./dfm-and-fabrication.md), otherwise take prepreg with more resin.
  - More pressure reduces voids, but with high-flow prepreg it can starve the board of resin.
- **How to Check**: For each opening subtract the need of both layers from the resin available. The result is above zero, and the fab confirms the fill. A cross-section of the finished board shows some resin between inner copper and glass.

| Glass style | Resin (%) | Thickness per ply, mil | mm | Resin available per ply, mil | µm |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 106 | 66; 71; 75 | 1.75; 2.0; 2.25 | 0.044; 0.051; 0.057 | 0.45; 0.7; 0.95 | 11; 18; 24 |
| 1067 | 70; 74 | 2.4; 2.7 | 0.061; 0.069 | 1.0; 1.3 | 25; 33 |
| 1080 | 57; 64; 66 | 2.5; 3.0; 3.25 | 0.064; 0.076; 0.083 | 0.4; 0.9; 1.15 | 10; 23; 29 |
| 1086 | 64; 68 | 3.3; 3.6 | 0.084; 0.091 | 1.3; 1.6 | 33; 41 |
| 2113 | 50; 55 | 3.5; 4.0 | 0.089; 0.102 | 0.4; 0.9 | 10; 23 |
| 3313 | 55; 59 | 4.0; 4.5 | 0.102; 0.114 | 0.7; 1.2 | 18; 30 |
| 2116 | 50; 52; 55 | 4.5; 4.75; 5.25 | 0.114; 0.121; 0.133 | 0.8; 1.05; 1.55 | 20; 27; 39 |
| 7628 | 40; 42; 44; 45 | 7.0; 7.25; 7.5; 7.75 | 0.178; 0.184; 0.191; 0.197 | 0.2; 0.45; 0.7; 0.95 | 5; 11; 18; 24 |

<!-- rule: LPC-17 -->
### Filling Inner Copper of 2 oz and More
- **Action**: At ≥2 oz inner copper (68.6 µm, 2.70 mil), review resin volume, flow and melt viscosity with the fab. Default to at least two prepreg plies next to it. At any copper weight, when plies differ, prefer the higher resin percentage by weight against signals. Check fill separately. In LPC-16 the 75% style 106 faces the signal in preference to 55% style 2116, despite supplying less resin thickness (0.95 versus 1.55 mil, 24 versus 39 µm).
- **Limit / Target** (measured examples): See the table. Lower viscosity means easier filling.
- **Conditions**: Many high-speed resins stay more viscous in the press and fill thick copper less easily.
- **Exceptions / Trade-offs**:
  - Allow one ply beside a nearly full 2 oz plane only with calculated (LPC-16) and confirmed fill. Exclude high power, planes at different voltages and other large voltage differences (LPC-15). No listed single ply fills sparse 2 oz signal copper.
  - Where resin from farther plies must pass through cloth nearer the copper, avoid spread or expanded glass in the intervening plies (otherwise preferred, LPC-20).
- **How to Check**: Verify ply counts or allowed calculations. Check flow paths and fab confirmation of fill and minimum viscosity at its heating rate.

| Prepreg | Minimum viscosity (Pa·s) at slow heating | At faster heating |
| :--- | :--- | :--- |
| Phenolic FR-4, 106 | 732 at 1°C/min | 163 at 3.5°C/min |
| Material A, 2116 | 1719 at 2°C/min | 834 at 3°C/min |
| Material B, 2116 | 366 at 2°C/min | 220 at 3°C/min |

<!-- rule: LPC-18 -->
### Resin Content: Low for Stability, High for Filling and Low Dk
- **Action**: For a core, take the construction with the lower resin content at the needed thickness, unless you need a lower Dk, better hole walls or CAF resistance. For prepreg, fill comes first (LPC-16). Stay inside the supplier's range for each glass style.
- **Conditions**: See the table. Heavy copper and signal layers need more resin next to them than light copper and planes.
- **Exceptions / Trade-offs**: A very resin-rich layer next to a very resin-poor one puts stress on the interface, more so at lead-free temperatures: avoid it or have it checked. Prefer evenly distributed glass within a layer, because cracks in plated holes often start where resin-rich and glass-rich areas meet: [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md).
- **How to Check**: List the resin content of each dielectric in stackup order. The supplier offers each value for that glass style. Ask the fab about neighbors at opposite ends of the range.

| Resin content | Better | Worse |
| :--- | :--- | :--- |
| Lower | Z-axis expansion, dimensional stability, warpage, thickness control | Dk; damage at the glass in drilled holes; below the range the glass is not wetted: voids, poor CAF resistance |
| Higher | Lower Dk, filling, less drill damage | Expansion, stability, thickness control |

<!-- rule: LPC-19 -->
### Common Core Thicknesses
- **Action**: Build the stackup from core thicknesses that exist, and have the fab confirm glass style and stock before you calculate impedance. Combine only materials known to bond to each other, for example of one product family.
- **Limit / Target** (typical values, confirm with your fab): See the table. "1 × 2113, 46-47" is one ply of style 2113 with 46 to 47 percent resin.
- **Conditions**: Constructions of the same thickness differ in Dk, cost and stability. Other makers use other resin contents: one lists 4 mil as 1 × 2116 at 43 percent and 7 mil (0.178 mm) as 2 × 2113 at about 50 percent.
- **Exceptions / Trade-offs**: Not every supplier offers every construction, and high-performance resins can use others. Example, Rogers 4000 series: cores of 4 (on one board), 8, 12, 16, 20, 32 and 60 mil (0.10, 0.20, 0.30, 0.41, 0.51, 0.81 and 1.52 mm); prepreg of 3, 4 and 5 mil (0.076, 0.10, 0.13 mm). Keep the cross-section symmetrical when you combine thicknesses.
- **How to Check**: Each core is in the table or the fab's stock list, with its glass style. The impedance calculation uses its Dk.

| Core, mil (mm) | One ply | Several plies |
| :--- | :--- | :--- |
| 2.0 (0.051) | 1 × 106, 71-72 | - |
| 2.5 (0.064) | 1 × 1080, 53-54; 1 × 1067, 69-70 | - |
| 3.0 (0.076) | 1 × 2113, 46-47 | - |
| 3.5 (0.089) | 1 × 1086, 64-65; 1 × 2113, 52-53 | - |
| 4.0 (0.102) | 1 × 2113, 53-54; 1 × 3313, 54-55 | 106 + 1080, 59-60; 2 × 106, 68-69 |
| 4.5 (0.114) | 1 × 2116, 50-51 | 2 × 1080, 55-56 |
| 5.0 (0.127) | 1 × 2116, 52-53; 1 × 1652, 42-43 | 2 × 1080, 56-57; 2 × 1067, 69-70 |
| 6.0 (0.152) | - | 2 × 2113, 46-47 |
| 6.2 (0.157) | - | 1080 + 2313, 53-54 |
| 8.0 (0.203) | 1 × 7628, 44-45 | 2116 + 2313, 49-50; 2 × 2116, 45-46 |
| 9.0 (0.229) | - | 2 × 2116, 50-51 |
| 10.0 (0.254) | - | 2 × 1652, 42-43; 2 × 2116, 52-53 |
| 12.0 (0.305) | - | 2 × 1080 + 1 × 7628, 47-48 |
| 14.0 (0.356) | - | 2 × 7628, 40-41 |
| 21.0 (0.533) | - | 3 × 7628, 40-41 |

<!-- rule: LPC-20 -->
### Choosing the Glass Style
- **Action**: Pick the glass style by the table. If no row applies and the construction is not fixed (LPC-01), leave the style to the fab or start from the common styles of the product type.
- **Conditions**: Glass style and resin content set dielectric thickness, and so impedance and board thickness. Common when the sources were written: 1037, with 1027 and 1017 growing, in phones and tablets; 1080 and 106, with 1086 and 1067 growing and 1037, 1035 and 1027 starting, in servers, storage and telecommunications.
- **Exceptions / Trade-offs**: Coarse glass lowers the material cost but drills worse. S-glass is stronger than E-glass and harder to drill. Low-CTE glass is for chip package substrates. Low-Dk glass and weave skew: [high-speed-materials-and-loss.md](./high-speed-materials-and-loss.md).
- **How to Check**: Where a row applies, the stackup names a glass style of the type in the right column.

| Need | Glass |
| :--- | :--- |
| Hole position and smooth hole walls | Fine glass. Thick fibers deflect the drill and tear out in larger pieces |
| Precisely etched lines | Fine weave whose texture does not print through to the foil |
| Laser microvias | One or two plies of thin glass, best a uniform style such as 1086: [hdi-build-up-materials-and-via-formation.md](./hdi-build-up-materials-and-via-formation.md) |
| CAF resistance, thickness control, dimensional stability, signal integrity | Spread or expanded glass such as 1067 or 1086, even without microvias |
| Filling heavy copper through several plies | Avoid spread glass (LPC-17) |
| Multilayer boards with 50-mil through-hole connectors, or fields of close holes with DC bias | Not 7628, the widest common weave, if you can avoid it: [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md) |

<!-- rule: LPC-21 -->
### Glass Style Data
- **Action**: Use this table to compare styles and for the first fill estimate in LPC-16. Take the final glass and dielectric thickness from the supplier.
- **Limit / Target** (material data, fabric thickness for reference only): See the table. The count is warp × fill in yarns per inch, the weight in oz/yd² (g/m²).
- **Conditions**: IPC-4412 lists more styles. Equal counts in both directions mean a balanced (square) weave, as in 1067 and 1086; 1080 is unbalanced.
- **Exceptions / Trade-offs**: Pressed cloth can be thinner than the listed fabric: a common 3.0 mil core uses one ply of 2113, listed at 3.1 mil.
- **How to Check**: No released thickness or impedance rests on this table alone.

| Style | Thickness, mil (mm) | Count | Weight | Style | Thickness, mil (mm) | Count | Weight |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1017 | 0.53 (0.013) | 95 × 95 | 0.36 (12) | 3070 | 3.1 (0.079) | 70 × 70 | 2.76 (94) |
| 1027 | 0.75 (0.019) | 75 × 75 | 0.50 (17) | 2313 | 3.3 (0.084) | 60 × 64 | 2.40 (81) |
| 101 | 0.95 (0.024) | 75 × 75 | 0.48 (16) | 3313 | 3.3 (0.084) | 60 × 62 | 2.40 (81) |
| 104 | 1.1 (0.028) | 60 × 52 | 0.55 (19) | 2116 | 3.7 (0.094) | 60 × 58 | 3.06 (104) |
| 1035 | 1.1 (0.028) | 66 × 68 | 0.88 (30) | 2165 | 4.0 (0.102) | 60 × 52 | 3.55 (120) |
| 1037 | 1.1 (0.028) | 70 × 73 | 0.68 (23) | 1652 | 4.5 (0.114) | 52 × 52 | 4.09 (139) |
| 106 | 1.3 (0.033) | 56 × 56 | 0.72 (24) | 1504 | 4.9 (0.124) | 50 × 50 | 4.36 (148) |
| 1067 | 1.4 (0.036) | 70 × 70 | 0.91 (31) | 2157 | 5.1 (0.130) | 60 × 35 | 4.36 (148) |
| 1078 | 1.7 (0.043) | 54 × 54 | 1.41 (48) | 1501 | 5.5 (0.140) | 46 × 45 | 4.86 (165) |
| 1086 | 2.0 (0.051) | 60 × 60 | 1.60 (54) | 1500 | 5.9 (0.150) | 49 × 42 | 4.84 (164) |
| 1080 | 2.1 (0.053) | 60 × 47 | 1.38 (47) | 7628 | 6.8 (0.173) | 44 × 31 | 6.00 (203) |
| 2013 | 2.76 (0.070) | 47 × 45 | 2.39 (81) | 7629 | 7.1 (0.180) | 44 × 34 | 6.19 (210) |
| 2113 | 3.1 (0.079) | 60 × 56 | 2.30 (78) | 7635 | 7.9 (0.201) | 44 × 29 | 6.85 (232) |

<!-- rule: LPC-22 -->
### Very Thin Cores and Boards, and Thick Panels
- **Action**: Prefer cores that are symmetrical in themselves, and for very thin ones more glass and the thickest cloth that fits. Ask the fab before you use cores of 3 mil or less or panels over 125 mil. On very thin boards require base material that blocks ultraviolet light.
- **Limit / Target** (fab capability, confirm with your fab): Cores with 1.5 to 3 mil (0.038 to 0.076 mm) of dielectric sag between the rollers, jam, etch less evenly and often need guides. Panels over 125 mil (3.2 mm) are hard to rinse, because rollers and baffles must lift.
- **Conditions**: An 8 mil (0.20 mm) core of 2116 + 2313 is asymmetrical and curls more than 1 × 7628 or 2 × 2116. Some resins let UV through, so light from one side, for example in solder mask imaging, exposes the resist on the other. No thickness is given for "very thin boards".
- **Exceptions / Trade-offs**: Thickness control, stability, Dk, thermal behavior and CAF can outweigh curl. UV absorbers can be added to a resin. Flex sheets need conveyors made for them, or roll processing: [flex-fabrication-and-terminations.md](./flex-fabrication-and-terminations.md).
- **How to Check**: Read the plies of each core in both directions: an asymmetrical core needs a reason. The fab has confirmed cores of 3 mil (0.076 mm) or less, panels over 125 mil, and UV blocking on a very thin board. Laser-based inspection can also need a resin that fluoresces: ask.

<!-- rule: LPC-23 -->
### High-Temperature Elongation Foil in Multilayer Boards
- **Action**: Default to grade 3 (HTE) throughout multilayer boards. Verify greater ductility under required thermal conditions before substituting. Request actual elongation on thick, resin-rich or otherwise crack-prone boards.
- **Limit / Target** (rule of thumb): ≥8% elongation against cracking for 1 oz inner foil. Test temperature and targets for other weights unspecified.
- **Conditions**: Z-axis expansion in soldering pulls at the joint between inner foil and plated hole. Poor foil ductility can harm hole reliability more than thin plating or excessive etchback, and it lets traces fracture.
- **Exceptions / Trade-offs**: Grade 3 minima fall well below 8%. Potentially more ductile alternatives include grade 2 (HD), fine-grain, annealed or rolled foil. Flex foil follows [flex-materials-and-coverlay.md](./flex-materials-and-coverlay.md).
- **How to Check**: Verify grade 3 or a proven more ductile alternative (LPC-09). On at-risk boards compare elongation at 23°C and 180°C separately with applicable grade minima. For 1 oz inner foil also compare each with 8%. A mixed result leaves this screen unverified pending agreement on test temperature.

| Foil | Standard minimum at 23°C, 0.5 / 1 / 2 oz | Standard minimum at 180°C, 0.5 / 1 / 2 oz | Typical |
| :--- | :--- | :--- | :--- |
| Grade 1, standard ED | 2 / 3 / 3%; 207 / 276 / 276 MPa (30 / 40 / 40 kpsi) | No requirement | Fails at about 3% |
| Grade 3, HTE | 2 / 3 / 3%; 207 / 276 / 276 MPa (30 / 40 / 40 kpsi) | 2 / 2 / 3%; 103 / 138 / 138 MPa (15 / 20 / 20 kpsi) | 4 to 10% at 180°C; another source 5 to 8%, temperature not stated |
| Grade 2, HD | Unspecified | Unspecified | Reported minimum 10%, temperature unknown |

Percent is elongation, MPa is tensile strength. Confirm the minimums against the current IPC-4562 revision.

<!-- rule: LPC-24 -->
### Low-Profile and Reverse-Treated Foil
- **Action**: Use low-profile foil on the bonded side for fine lines, controlled impedance and very thin dielectrics. Reverse-treated foil (RTF) is one way to get it. Do not use standard-profile foil on very thin cores.
- **Conditions**: Standard foil bonds with its rough matte side. RTF bonds with its smooth, treated drum side, and the rough side faces out. A smooth interface gives better etched lines and keeps thin dielectrics even. Teeth from both sides can come close enough to cause an electrical failure through a thin core. The rough outer side of RTF holds photoresist well, so scrubbing, which distorts thin cores, can be left out.
- **Exceptions / Trade-offs**:
  - Peel strength is lower. State it as an exception (LPC-02).
  - BT, polyimide, cyanate ester and some high-Tg epoxies, above all highly filled ones, bond poorly. They may need rougher foil with a matched coupling agent. Ask the laminate supplier for a foil it has qualified on that resin.
  - Profile classes, roughness limits and their effect on loss are in [high-speed-materials-and-loss.md](./high-speed-materials-and-loss.md).
- **How to Check**: The callout for such layers names a low profile class or RTF, and the side that bonds (LPC-33). The supplier confirms peel strength for this foil and resin.

<!-- rule: LPC-25 -->
### Double-Treated Foil
- **Action**: Do not use double-treated foil on boards with blind or buried vias. On other boards use it only if the fab accepts its handling limits.
- **Conditions**: Both foil sides carry the bond treatment, so the fab can skip the oxide step. The foil does not suit the plating of blind and buried vias.
- **Exceptions / Trade-offs**: The coating tolerates no abrasion, contamination is hard to remove, rework is difficult, and residual resist causes many shorts. The cost often eats up the saving. Letter Z in LPC-09, for buried capacitance cores, is double treated too, so the same limit applies. Any departure needs the fab's written agreement.
- **How to Check**: Search the callout for letters D, P and Z. None appears on a board with blind or buried vias, unless the fab has agreed to it in writing.

<!-- rule: LPC-26 -->
### Resistivity and Purity of Foil
- **Action**: In resistance calculations below 0.5 oz allow for the higher resistivity of thin electrodeposited foil, up to 12 percent above 1 oz.
- **Limit / Target** (standard values, maximum; confirm against the current IPC-4562 revision): See the table. Rolled copper: 0.155 to 0.160 Ω·g/m², depending on weight. Purity: at least 99.8 percent for electrodeposited foil without treatment, 99.9 percent for rolled foil, silver counted as copper.
- **Conditions**: The standard gives resistance times mass per area; divided by the foil density, 8.89 g/cm³ (305 g/m² at 34.3 µm), it is the volume resistivity.
- **Exceptions / Trade-offs**: These are limits for foil only. Plated and finished copper: [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md).
- **How to Check**: Calculations with 5, 9 or 12 µm foil use the value from the table, or measured data.

| Foil | 5 µm | 9 µm | 12 µm | 0.5 oz | 0.75 oz | 1 oz and more |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Maximum, Ω·g/m² | 0.181 | 0.171 | 0.170 | 0.166 | 0.164 | 0.162 |
| As volume resistivity, µΩ·cm | 2.04 | 1.92 | 1.91 | 1.87 | 1.84 | 1.82 |

<!-- rule: LPC-27 -->
### What Better Laminates Do to Fabrication
- **Action**: Before you upgrade a laminate, ask the fab whether it can drill, desmear, plate, route and score it in your design, above all with close holes. Do not choose a laminate for one very high property.
- **Limit / Target** (typical values): Drill cutting speeds: second table (sfm = surface feet per minute). A 2.0 mm (79 mil) router lasts 40 to 60 m (130 to 200 ft) in a 4.5 mm (177 mil) stack of standard FR-4, and only 30 to 50 percent of that in filled laminate. Diamond scoring blades last up to 80,000 m (50 miles), but as little as 10,000 m (6 miles) in heavily filled laminate.
- **Conditions**: Materials with excellent data have failed because they were hard to fabricate.
- **Exceptions / Trade-offs**: One source lowers the speed for multifunctional FR-4 too; another gives the ordinary 500 sfm.
- **How to Check**: The fab has answered, in writing, each row of the first table that applies.

| Material change | Expect |
| :--- | :--- |
| Higher Tg | Harder, more brittle resin: slower drilling, shorter drill life, lower drill stacks, longer pressing; peel strength and time to delamination can fall; higher cost (LPC-30) |
| Higher Td or time to delamination (T260, T288) through a modified resin | Can be brittle: fractures in drilling, routing or scoring; resin recession; hole wall pull-away; cracks between close holes |
| Inorganic filler | Less expansion, but abrasive: tool wear, rougher hole walls |
| Lead-free or high-speed grades | Fewer holes per drill. Plasma desmear is needed for most high-speed materials |
| Polyimide | Alkaline resist strippers can attack it (on epoxy or other substrates too: measling, stains). Control of concentration, temperature and time usually prevents serious problems |
| Metal bonded with an adhesive | Some process solutions can soften or loosen the adhesive |

| Material | Two-layer FR-4, difunctional | Multilayer FR-4, tetra- or multifunctional | High-Tg, polyimide, cyanate ester, BT/epoxy | Teflon, Kapton | Plastics, acrylics, soft |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Cutting speed, sfm (m/min) | 600 (183) | 500 (152) | 400 (122) | 300 (91) | 200 (61) |

<!-- rule: LPC-28 -->
### Fab Experience With the Exact Laminate
- **Action**: For halogen-free, non-dicy or lead-free-compatible laminates choose a fab that already has a developed process for that material.
- **Limit / Target** (example values): Press cycles differ as in the table.
- **Conditions**: Inner layer bonding, lamination, drilling and hole wall preparation each need their own development; experience with standard FR-4 does not carry over. Halogen-free or lead-free grades that also need low loss are the hardest.
- **Exceptions / Trade-offs**: Early failures were delamination, voids and hole wall pull-away, and some appear only after reflow at lead-free temperature. Polyimide and some lead-free grades absorb moisture and must be baked before lamination.
- **How to Check**: Ask for the product name, the press cycle in use, and cross-sections after lead-free reflow simulation from a recent board. If the fab names its standard FR-4 cycle, ask why.

| Laminate (Tg by differential scanning calorimetry) | Cure time and temperature |
| :--- | :--- |
| Standard dicy FR-4 (175°C) | 60 min at 182°C |
| Non-dicy FR-4 (155°C) | 90 min at 193°C |
| Halogen-free (160°C) | 90 min at 200°C |
| Five lead-free-compatible grades (185 to 215°C) | 75 min at 185°C to 120 min at 200°C |
| Polyimide (250°C) | 200 min at 218°C |

<!-- rule: LPC-29 -->
### Laminate Choices for Tight Registration
- **Action**: Where layers must register tightly, combine several of these: a laminate with Tg above the lamination temperature, resin content well inside the range for its glass style, reverse-treated foil, a plane on the same core as each signal layer, or nonwoven or cross-plied reinforcement.
- **Limit / Target** (physical limit): Movement is small if the core stays below its Tg in the press and excessive above it.
- **Conditions**: Woven yarns store stress in treating and pressing and release it later in fabrication.
- **Exceptions / Trade-offs**: Many FR-4 grades are pressed above their Tg (compare the columns of LPC-28), so a "170°C" callout alone does not deliver this. Prepreg that cures below the Tg of the core would help, but is seldom used, because most users want one resin system.
- **How to Check**: Compare the fab's press temperature with the Tg of the core. If it is higher, ask for the fab's registration data on this material and use its real tolerance for annular rings: [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).

<!-- rule: LPC-30 -->
### Cost Penalty by Laminate Type
- **Action**: Check the penalty on the whole board before you specify anything but FR-4. It is larger in percent on two-layer boards than on multilayers.
- **Limit / Target** (rule of thumb): Extra cost of the finished board against low-Tg FR-4, see the table.
- **Conditions**: Processing cost and yield are not included, so materials that are hard to process (LPC-27) can cost more.
- **Exceptions / Trade-offs**: Mixed builds use the expensive laminate only where it is needed (LPC-13). Other cost drivers are in [fabrication-cost-and-yield.md](./fabrication-cost-and-yield.md).
- **How to Check**: The quote shows both prices, with the chosen laminate and with FR-4 of the needed Tg. The design file states what the difference buys.

| Board | CEM-3 | FR-4, high Tg | High frequency | BT | Polyimide | Cyanate ester | Aramid |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Two layers | −3% | +9% | +37% | +55% | +104% | +106% | - |
| Multilayer | - | +3% | +21% | +27% | +53% | +62% | +78% |

## Common Pitfalls, Myths & Trade-offs

<!-- rule: LPC-31 -->
### Myth: "FR-4" Names a Material
- **Action**: Never specify a laminate only as "FR-4". Add the IPC-4101 sheet number, or at least "per IPC-4101" with minimum Tg and Td and their test methods. For lead-free assembly add Td and the cure system in any case.
- **Conditions**: The name means flame retardant, class 4. FR-4 products share woven glass, mostly epoxy resin and flame resistance. They differ in resin, Tg (from 110°C to the 170 to 180°C class), flame retardant (halogen or not) and filler.
- **How to Check**: Each "FR-4" in the notes stands with an IPC-4101 sheet number, or with IPC-4101 and a minimum Tg and Td; each value has a test method. For lead-free assembly Td and the cure system are stated too.

<!-- rule: LPC-32 -->
### Myth: Laminate Data Sheet Values Hold for the Finished Board
- **Action**: Do not take data sheet values of laminate or prepreg for the finished board. Put limits that the board itself must meet, such as impedance or pressed thickness, on its drawing.
- **Conditions**: IPC-4101 sheets cover clad laminate and prepreg only. Construction, resin content and the fabrication process change the values; the sources do not say by how much. A sheet match does not prove lead-free survival either: [laminate-selection.md](./laminate-selection.md).
- **How to Check**: For each property the design depends on, the drawing says whether it applies to the laminate or to the finished board. Board values have a test on the board or a coupon.

<!-- rule: LPC-33 -->
### Myth: RTF Is the Opposite of HTE Foil
- **Action**: In a foil callout state two things separately: the grade (normally HTE, grade 3) and the side that bonds to the laminate (matte or drum side).
- **Conditions**: HTE describes ductility when hot. RTF describes which side is treated and bonded. Nearly all RTF in multilayer boards is also HTE foil, yet some people write "HTE" for foil with the drum side out and "RTF" for foil with the drum side against the laminate.
- **How to Check**: The callout does not use "HTE" or "RTF" as the only word for the foil. It shows which side bonds and which grade applies.

## Related Topics

- [stackup-and-materials.md](./stackup-and-materials.md): layer order, copper weights, how much to fix.
- [laminate-selection.md](./laminate-selection.md): Tg, Td, lead-free suitability.
- [high-speed-materials-and-loss.md](./high-speed-materials-and-loss.md): Dk, Df, foil roughness, weave skew.
- [impedance-control.md](./impedance-control.md): trace width, tolerance, notes.
- [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md): CAF materials and spacing.
- [fab-assembly-release-and-reviews.md](./fab-assembly-release-and-reviews.md): drawing notes.

## Not Covered Here

- Complete specification sheets (these lists are from older revisions). Use the current IPC-4101, IPC-4103, IPC-4562 and IPC-4412.
- A minimum resin buffer between copper and glass, and a required resin content by copper weight. Use fab pressed-thickness data.
- A limit for resin content difference between neighboring layers. Ask the fab or laminate supplier.

## Quick Review Checklist

- [ ] Name a current IPC-4101 or IPC-4103 sheet or specify IPC-4101 with minimum Tg and Td. For lead-free FR-4 always include Td and cure system. Specify required Tg and Td with their test methods. Note or stackup gives foil weights and each opening’s thickness or, where allowed, "fab to determine" (LPC-01, LPC-31)
- [ ] Every miss of laminate or foil against its sheet is a written exception (LPC-02)
- [ ] The sheet matches the required Tg, filler and halogen limit; /122 is not used for halogen-free (LPC-03)
- [ ] The UL 94 class of the sheet meets the product requirement; a heat-conducting dielectric has a conductivity in W/m-K (LPC-04, LPC-05)
- [ ] For high-speed, RF or microwave products verify laminate and bonding-layer IPC-4103 sheets against each Dk. Leave gaps, 2.20, 11.01 and Df cutoff equality unverified pending current sheet and precision rules. Specify maximum Df, frequency, method and resin content or construction (LPC-06)
- [ ] The laminate designation states thickness unit and measuring surface (LPC-08)
- [ ] Multilayer foil, inner and outer, is grade 3 or verified more ductile under required thermal conditions. Specify inner grades by letter or note. Name each bonded side (LPC-09, LPC-23, LPC-33)
- [ ] On at-risk boards check elongation against applicable grade minima separately at 23°C and 180°C. For 1 oz inner foil compare both with 8%. Mixed results leave the screen unverified pending agreed test temperature (LPC-23)
- [ ] Insulating cores in class D rows through 0.785 mm (≈30.9 mil) specify D and meet safety minimum at lower tolerance. State minimum for thicker cores and prepreg (LPC-10)
- [ ] Outer cores have a listed reason; otherwise the board is a foil construction (LPC-12, LPC-13)
- [ ] Each inner controlled impedance layer shares a core with its reference plane, thinner than the prepreg on its other side, or a written exception calculates with the fab's prepreg tolerance (LPC-14)
- [ ] Use ≥2 plies for large facing voltage differences or high power between planes. Default to two for power/ground pairs. If two cannot fit, allow a single-ply core only for a low-voltage pair confirmed not high power, subject to project and safety rules. Never use single prepreg for this exception (LPC-15)
- [ ] Each prepreg opening has more resin than both copper layers need, and the fab confirms it (LPC-16)
- [ ] Use ≥2 prepreg plies beside ≥2 oz inner copper. Allow one only beside a nearly full 2 oz plane with calculated and fab-confirmed fill. Exclude high power, different-voltage planes and large voltage differences. Avoid spread glass where resin must flow through it (LPC-17)
- [ ] Every core is in the common table or the fab's stock list, with a glass style (LPC-19)
- [ ] The fab has confirmed cores of 3 mil (0.076 mm) or less, panels over 125 mil (3.2 mm), and UV blocking on very thin boards (LPC-22)
- [ ] For very thin cores, fine lines and controlled impedance the callout names a low profile class or RTF and the bonded side, and the supplier confirms peel strength; on poorly bonding resins it has qualified the foil (LPC-24)
- [ ] No double-treated foil on boards with blind or buried vias without the fab's written agreement (LPC-25)
- [ ] For a halogen-free, non-dicy or lead-free-compatible laminate the fab has a developed process; for any upgraded laminate it has confirmed drilling, desmear, plating, routing and scoring (LPC-27, LPC-28)
