# Flex Materials and Coverlay

## When to Read This

- You write a flex or rigid-flex material callout, or need polyimide film data.
- You choose a coverlay process or opening size.
- The fab reports adhesive on pads, air beside traces or lifted coverlay.

Terms: **coverlay** = insulating cover of a flex circuit, usually film with adhesive. **Cover coat** = printed or coated cover. **PI** = polyimide, **PET** = polyester, **PEN** = polyethylene naphthalate, **LCP** = liquid crystal polymer. **RA** = rolled annealed foil, **ED** = electrodeposited foil, **HD-ED** = high-ductility ED foil. **MD / TD** = machine / transverse direction of film or foil. **Dynamic flexing** = repeated bending in use. **MIT** = folding test; the number with R is its bend radius. ppm = parts per million (expansion: per °C).

Product names are examples, some old: confirm every value in the current datasheet.

No strength or breakdown value in this file is a design voltage or spacing (FLM-11). For film or coverlay in an isolation barrier the product safety standard decides: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).

Where to start:
- Material callout: FLM-01, FLM-02, FLM-15, FLM-16, FLM-18.
- Coverlay type and openings: FLM-22 to FLM-27.
- Lead-free soldering or hot service: FLM-07, FLM-09, FLM-18.
- Fast signals on flex: FLM-10, FLM-13, FLM-28.
- Polyimide film data: FLM-05, FLM-07 to FLM-11.
- Coverlay faults: FLM-30.

## Core Rules & Quantitative Guidelines

<!-- rule: FLM-01 -->
### Name a Material for Every Layer
- **Action**: Call out base film, conductor, laminate type, coverlay, adhesive sheets and stiffener one by one, each with material and thickness. Start from the high-density column when the circuit has fine traces, microvias or small coverlay openings.
- **Exceptions / Trade-offs**: Most ordinary flex uses the traditional column. Stiffeners: [flex-and-rigid-flex.md](./flex-and-rigid-flex.md).
- **How to Check**: Each layer of the stack drawing has material, thickness and, for foil, type. Cite IPC-4202 (base films), IPC-4203 (cover and bonding material), IPC-4204 (metal-clad laminates) and IPC-4562 (foil) in the current revision.

| Element | Traditional flex | High-density flex |
| :--- | :--- | :--- |
| Base | PI or PET film, thin glass epoxy, FEP, resin-coated paper | Improved PI film (FLM-05), liquid PI, PEN, LCP |
| Conductor | ED or RA copper; stainless steel, aluminum | Ultrathin copper foil, sputtered copper, copper alloy, stainless steel |
| Copper-clad laminate | With epoxy, acrylic or phenolic adhesive | Adhesiveless: cast, sputtered/plated or laminated |
| Coverlay | PI or PET film, flexible solder mask | Photoimageable, dry film or liquid ink |
| Adhesive layer | Acrylic, epoxy, phenolic, pressure-sensitive | Hot-melt PI film |

<!-- rule: FLM-02 -->
### Choosing the Base Film
- **Action**: Use PI for base and coverlay when soldered, wire-bonded, flip-chip mounted, run hot, or flexed in service; pick another substrate only for a table reason.
- **Limit / Target** (material data): Tables below; second merges two sources (two values where they differ). Dk/Df lack thickness, temperature and (one source) frequency; the other (CTFE, epoxy Dacron, polypropylene, polyethylene) prints "–10⁸ Hz" (~100 MHz, hard to read) — do not use at your frequency. Expansion holds only in each shown range (Kapton: 31 ppm/°C at 100–200°C, 48.5 at 200–300°C). Volume resistivity (service-range films) is >10¹⁵ Ω·cm (>10¹² for polypropylene), temperature unstated; PI drops far lower when hot (FLM-11).
- **Conditions**: Check cold flexibility (brittle films break), Dk/Df for fast signals, moisture uptake (electrical stability, soldering), damp-heat resistivity; high voltage or altitude: FLM-11.
- **Exceptions / Trade-offs**:
  - PI costs more than common plastics like polyester and absorbs much moisture (FLM-09).
  - Ordinary polyester, polyethylene and epoxy Dacron are flammable; polypropylene slow-burning. Complete-flex UL 94 class decides (FLM-15).
  - PEN, LCP and PEEK (polyether ether ketone) target high-density flex; where soldering is "possible", run a trial.
  - Polypropylene and polyethylene bond poorly to adhesive and resist sunlight badly. Fluoropolymers and epoxy Dacron need treatment before bonding. Fluoropolymers and PI resist chemicals and sunlight very well, except strong inorganic acids and bases attack PI.
- **How to Check**: Process and service temperatures stay below datasheet limits; non-PI films have a written reason.

| Property | PI | Polyester | Thin glass epoxy | LCP | PEEK |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Maximum operating temperature | >200°C | <70°C | about 105°C | about 90°C | >200°C |
| Standard thickness (µm) | 12.5, 25, 50, 75, 125 | 25, 50, 75, 100, 125, 188 | 100, 150, 200 | 50 | 50 |
| Soldering | Applicable | Difficult | Applicable | Possible | Possible |
| Wire bonding | Possible | No | Difficult | Difficult | Possible |
| Moisture absorption | High | Low | Low | Low | Low |
| Dimensional stability | Acceptable | High | High | Good | High |
| Flexibility | High | High | Low | High | High |
| Cost | High | Low | Medium | Low | High |

| Film | Dk | Df | Water (%) | Tensile, kpsi (MPa) | Elong. (%) | Service (°C) | Expansion (ppm/°C), range |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| PI (Kapton) | 3.5 | 0.003 to 0.014 | 1.3 to 3.0 | 25 (172) | about 60 | −200 to 300 | 20 (−14 to 38°C) |
| Polyester | 2.8 to 3.7 | 0.002 to 0.016 | See FLM-03 | 20 to 25 (138 to 172) | about 120 | See FLM-03 | 27 (21 to 50°C) |
| PEN | 2.9 | 0.004 | 1.0 | 30 to 35 (207 to 241) | about 75 | - | - |
| LCP | 2.9 | 0.003 | 0.02 to 0.1 | 15 to 25 (103 to 172) | about 15 | - | - |
| FEP | 2.0; 2.1 | 0.0002 | <0.01 | 2 to 3 (14 to 21) | about 300 | −200 to 200 | 90 (−30 to 30°C) |
| PTFE | 2.5 | 0.0002 | <0.01 | 15 to 25 (103 to 172) | - | - | - |
| CTFE | 2.5 | 0.015 | 0 | 4.5 (31) | - | −70 to 125 | 82 (−195 to 90°C) |
| Aramid paper | 2.0 | 0.007 | 3.0 | 11 (76) | about 10 | - | - |
| Epoxy Dacron | - | 0.070 | 1.5 | - | - | −20 to 100 | 20 (−30 to 30°C) |
| PVC | 4.7; 3.6 to 4.0 | 0.093; 0.14 | <0.5; 0.10 | 5; 3 (34; 21) | 120 to 500 | −30 to 85 | - |
| Polypropylene | 2.0 | 0.0002 to 0.0003 | 0.01 | 5.7 (39) | - | −55 to 100 | 110 (−30 to 30°C) |
| Polyethylene | 2.2 | 0.0006 | 0.01 | 2 (14) | - | −20 to 60 | 180 (−30 to 30°C) |

<!-- rule: FLM-03 -->
### Polyester Flex: Cool and Unsoldered
- **Action**: Use PET flex only for circuits below 70°C that are not soldered by standard methods. State the film type and grade.
- **Limit / Target** (material data): Above 70°C (158°F) PET loses its good properties. Nonflammable grade: see the table.
- **Conditions**: It fits large, low-cost circuits such as car instrument panels and long printer cables. PET is strong and stable at room temperature and does not embrittle with age. Of the eight Mylar types, type A (general purpose, up to 0.014 in, 0.36 mm) is usual for flexible wiring. The others have other uses; type HS shrinks by 30 percent at 100°C.
- **Exceptions / Trade-offs**:
  - 105°C as service maximum and −60 to 150°C as the range of PET film are also printed. Use 70°C, given for flex circuits.
  - Water absorption is <0.08 percent in one table, 0.7 and 0.8 in two others. Assume 0.8.
  - Special soldering methods need the assembler's written agreement.
  - For dynamic flexing take PI film (FLM-02): it generally lasts longer.
- **How to Check**: The hottest spot at the flex stays below 70°C. No solder joint lies on PET, or the agreement names the method. The callout gives film type and grade.

| Nonflammable PET film | Tensile strength | Elongation | Edge tear resistance | Folding endurance | Heat shrinkage, condition not stated |
| :--- | :--- | :--- | :--- | :--- | :--- |
| MD | 16 kgf/mm² (157 MPa) | 110% | 51 kgf/mm (500 N/mm) | 37,000 folds | 1.4% |
| TD | 16 kgf/mm² (157 MPa) | 100% | 58 kgf/mm (570 N/mm) | 39,000 folds | −0.2% |

Same film: expansion 30 ppm, humidity expansion 10 ppm, Dk 3.0 and loss 0.03 at 1 MHz, volume resistivity 4 × 10¹⁵ Ω·cm, light transmission 46 percent, rated UL 94 VTM-0, stable in weak acid, alkaline solution and organic solvent.

<!-- rule: FLM-04 -->
### Film Thickness
- **Action**: Start with 25 µm (1 mil) PI film. Use 50 µm (2 mil) for industrial, avionics and other high-reliability work, 12.5 µm (0.5 mil) for minimum thickness and maximum flexibility.
- **Limit / Target** (fab capability): See the table.
- **Conditions**: Count adhesive on both sides of double-sided adhesive laminate. Low-cost 25 µm PI predominates in consumer products.
- **Exceptions / Trade-offs**: Thicker film improves handling and static reliability. Thin film aids fine traces, microvias and dynamic life, but damage and dimensional instability reduce high-density yield. Use ≥50 µm inner PI base film in rigid-flex unless the fab agrees to thinner dynamic flex and tests confirm hole alignment and flex life ([flex-and-rigid-flex.md](./flex-and-rigid-flex.md), FLX-12, FLX-31).
- **How to Check**: Verify thickness against the table and fab stock list. Justify base film below 25 µm by fine traces, microvias, thickness limit or dynamic bending. Sum films, copper and every adhesive layer.

| Laminate | Base film (µm) | Adhesive per layer (µm) |
| :--- | :--- | :--- |
| Polyester with adhesive | 25, 38, 50, 75, 100, 125, 188 | 25 to 50 |
| PI with adhesive | 12.5, 25, 38, 50, 75, 125 | 25 to 50 |
| PI, adhesiveless | 12.5, 25, 30, 35, 40, 50; more by type in FLM-20 | None |
| Glass epoxy | 100, 200 | About 0 |

<!-- rule: FLM-05 -->
### Polyimide Film Grade
- **Action**: Specify the grade, not just "polyimide". For high-density flex in volume take an improved, dimensionally stable grade with low moisture absorption instead of Kapton H or Apical AV.
- **Limit / Target** (material data): See the table, MD / TD. Thermal expansion is for 100 to 200°C. Humidity expansion is for 35 to 75 percent RH at 50°C, probably per percent RH. Shrinkage is after 2 h at 200°C, water after 24 h at 23°C (the source omits the unit; percent is assumed).
- **Conditions**: High-density volume production needs thermal expansion ≤30 ppm/°C to limit yield loss. Moisture complicates every hot step.
- **Exceptions / Trade-offs**: Kapton H and Apical AV have balanced properties and stay the normal choice for traditional flex. Kapton H, VN and FN and Apical AV do very well in dynamic flexing. Kapton E and EN and Apical FP are also named as improved grades, without data.
- **How to Check**: Specify grade or limits for expansion, shrinkage and water absorption. Verify ≤30 ppm/°C in both directions for high-density volume work.

| Property | Kapton H(HN) | Apical AV | Kapton FN | Apical NP | Apical HP | Upilex S |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Thickness (µm) | 12.5 to 125 | 12.5 to 125 | 12.5 to 75 | 12.5 to 75 | 12.5 to 75 | 12.5 to 125 |
| Tensile strength (MPa) | 247 / 219 | 245 / 265 | 278 / 249 | 294 / 314 | 280 / 284 | 386 / 394 |
| Elongation (%) | 85 / 83 | 119 / 114 | 16 / 32 | 82 / 73 | 40 / 38 | 22 / 21 |
| Tensile modulus (GPa) | 3.3 / 3.2 | 3.0 / 3.1 | 7.7 / 6.1 | 4.0 / 4.2 | 6.4 / 6.5 | 8.8 / 8.9 |
| Thermal expansion (ppm/°C) | 27 / 31 | 35 / 31 | 3 / 12 | 17 / 13 | 12 / 11 | 14 / 15 |
| Humidity expansion (ppm) | 15 / 16 | 16 / 15 | 5 / 8 | 13 / 12 | 8 / 6 | 9 / 10 |
| Heat shrinkage (%) | 0.18 / 0.20 | 0.08 / 0.03 | 0.03 / 0.02 | 0.06 / 0.02 | 0.06 / 0.02 | 0.07 / 0.10 |
| Water absorption (%) | 2.8 | 2.9 | 2.2 | 2.5 | 1.1 | 1.9 |

100 MPa = 14.5 kpsi; 1 GPa = 145 kpsi.

<!-- rule: FLM-06 -->
### Openings Etched in the Dielectric
- **Action**: If holes or windows will be etched chemically in the base film, choose film and laminate that can be etched, and name the process in the notes.
- **Limit / Target** (fab capability): See the table.
- **Conditions**: Upilex S is very stable in size and heat and suits tape-bonding substrates, but its chemical stability hinders etching and adhesion. Kapton H resists chemicals very well, except strong inorganic acids and bases.
- **Exceptions / Trade-offs**: Laser, plasma, punching and drilling avoid the limit: [flex-fabrication-and-terminations.md](./flex-fabrication-and-terminations.md).
- **How to Check**: Film grade and laminate type both allow the planned etch, or the notes call for plasma, laser or strong chemistry and the fab has confirmed it.

| Material | Chemical etching |
| :--- | :--- |
| Kapton H(HN), VN, E, EN, FN; Apical AV, NP, FP, HP | Possible; for VN, E, EN, NP and FP with mild alkaline chemistry |
| Upilex S | Difficult; needs strong chemicals such as hydrazine |
| Sputtered/plated laminate | Fair |
| Cast or laminated adhesiveless laminate | Difficult in standard alkaline solution; use strong chemistry or plasma |

<!-- rule: FLM-07 -->
### Polyimide Film in Heat, Hot Water and Pressure
- **Action**: Set the service temperature of PI flex from the needed life in air, not from "no melting point". Check adhesive and coverlay separately: they usually fail first (FLM-18).
- **Limit / Target** (material data, Kapton H, partly read from charts): See the table for aging. The film does not melt or heat-seal, extinguishes itself, chars at about 816°C (1500°F). It is used from −269 to 400°C; most data cover −195 to 200°C.
- **Conditions**:
  - Oxygen ages the film. After 1000 h at 300°C in air, 1 mil (25 µm) film falls from 25 to 18 kpsi (172 to 124 MPa) in strength and from 70 to 20 percent in elongation; in helium almost nothing changes.
  - Strength of 1 mil film falls with heat: 31 kpsi (214 MPa) at 25°C, 25 (172) at 100°C, 22.5 (155) at 200°C, 13.5 (93) at 300°C, 5 (34) at 450°C. Elongation at break rises from 67 to about 110 percent at 200°C.
  - Boiling water: strength drops from 26 to about 18.3 kpsi (179 to 126 MPa) and elongation from 71 to 25 percent in 600 h, then levels off (18 kpsi, 124 MPa, and 20 percent at 3000 h). Heat and pressure speed up the loss; cooler or less water slows it.
- **Exceptions / Trade-offs**: PI resists local pressure well. Time to cut-through is about 100,000 h at 200°C, 1500 h at 300°C (both extrapolated), 180 h at 350°C and 22 h at 400°C. Film of 2 mil (50 µm) or more resists better: with slow heating it is cut at about 515°C, 1 mil at 430°C.
- **How to Check**: Compare the hottest flex spot and the service life with the table, for air. The adhesive, coverlay and laminate datasheets allow the same temperature.

| Time until elongation of 1 mil (25 µm) film falls from 70 to 1 percent | 250°C | 275°C | 300°C | 350°C | 375°C | 400°C | 425°C | 450°C |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| In air | 8 years | 1 year | 3 months | 6 days | 2 days | 12 h | 5 h | 2 h |
| In helium | - | - | - | 1 year | 2 months | 2 weeks | 3.5 days | 22 h |

Thermal conductivity: 0.16 W/m-K at 25 and 75°C, 0.18 at 200°C, 0.19 at 300°C. Specific heat: 1.09 J/g-K.

<!-- rule: FLM-08 -->
### Size Change of Polyimide Film
- **Action**: Budget for three separate changes: shrinkage from the first heating and from etching, normal thermal expansion, and growth with humidity. Ask the fab whether the laminate is heat-treated before etching.
- **Limit / Target** (material data, Kapton H): See the tables. Humidity: about 0.06 percent growth from 10 to 50 percent RH, or 15 ppm per percent RH (2 mil film, read from a chart).
- **Conditions**: Stress from film making relaxes at the first heating, at 150°C mostly within 5 min. Expansion values from 23°C up hold only for film heated before.
- **Exceptions / Trade-offs**: This is bare film; laminates: FLM-19, FLM-20. At 400°C the first shrinkage grows to about 3.5 percent for 1 mil, 2.2 for 2 mil and 1.5 for 5 mil film. Movement of the etched circuit: [flex-fabrication-and-terminations.md](./flex-fabrication-and-terminations.md).
- **How to Check**: Add the table values of all steps still to come (first heating, then etching) and multiply by the longest distance between features that must align. Add expansion and humidity growth without offsetting them against shrinkage, and compare with the registration allowance.

| Step | Mean shrinkage of this step alone (%), 1 mil film, MD / cross | 2 mil film, MD / cross |
| :--- | :--- | :--- |
| First heating, 150°C, 30 min | 0.101 / 0.118 | 0.114 / 0.129 |
| Second heating, 150°C, 30 min | 0.010 / 0.009 | 0.010 / 0.008 |
| Etchant only (ferric chloride) | 0.047 / 0.056 | 0.048 / 0.051 |
| Etchant after 150°C, 30 min | 0.014 / 0.012 | 0.018 / 0.016 |
| First heating, 250°C, 30 min | 0.217 / 0.230 | 0.226 / 0.226 |
| Second heating, 250°C, 30 min | −0.004 / −0.003 | 0.000 / 0.002 |
| Etchant after 250°C, 30 min | 0.006 / 0.001 | 0.007 / 0.008 |

Rows add up: 1 mil film heated to 150°C, then etched, shrinks 0.101 + 0.014 = 0.115 percent in MD, or 0.115 mm (4.5 mil) over 100 mm (3.9 in). Negative values are growth (opposite sign in FLM-12, FLM-19, FLM-20). Sign and "this step alone" are inferred from the text and curves of the source. Spread (2 sigma) is 0.01 to 0.05 percent, and up to 0.10 percent after the first 250°C heating.

| Temperature range (°C) | −14 to 38 | 23 to 100 | 100 to 200 | 200 to 300 | 300 to 400 | 23 to 400 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Expansion (ppm) | 20 | 18 | 31 | 48.5 | 77.5 | 45.5 |

<!-- rule: FLM-09 -->
### Moisture and Drying
- **Action**: Require drying of PI flex before lamination and before every later hot step, soldering included. Dry thicker film longer. Weigh moisture absorption when you choose film and coverlay, above all for lead-free soldering.
- **Limit / Target** (material data, Kapton H): Half of the moisture leaves bare film in dry air (0 percent RH, 23°C) in 3 min at 1 mil, 10 min at 2 mil, 21 min at 3 mil and 54 min at 5 mil.
- **Conditions**: Moisture that stays in causes blisters and lifts film from copper and coverlay from the circuit. Vapor pressure doubles between tin-lead and lead-free soldering temperatures. Water content at equilibrium: 0.4 percent at 20 percent RH, 1.0 at 40, 1.3 at 50, 1.7 at 60, 2.35 at 80 and 2.9 at 100.
- **Exceptions / Trade-offs**: The times are for uncoated film. They are no bake recipe: get temperature and time for the real stack from the laminate supplier. Too severe a hot lamination can embrittle PI. Dry packing is in [flex-fabrication-and-terminations.md](./flex-fabrication-and-terminations.md).
- **How to Check**: The assembly notes state bake temperature, time and the longest wait before soldering, confirmed by the supplier.

<!-- rule: FLM-10 -->
### Dk and Df of Polyimide Film
- **Action**: Take Dk and Df at the frequency, temperature, humidity and thickness of use. Never calculate fast signals with the 1 kHz datasheet values.
- **Limit / Target** (material data, Kapton, mostly read from charts): See the tables. Dk is 3.5 at 1 mil, 3.6 at 2 mil and 3.7 at 3 and 5 mil; Df is 0.0025, at 5 mil 0.0027 (1 kHz, 25°C, 50 percent RH). At 23°C Dk falls only from 3.54 at 20 Hz to 3.45 at 10 MHz, while Df rises more than threefold from 1 kHz to 10 MHz.
- **Conditions**: Dk falls when the film gets warmer: at 100 kHz from 3.5 at 25°C to about 3.1 at 100°C, 2.95 at 200°C and 2.9 at 300°C.
- **Exceptions / Trade-offs**:
  - The claim that Df of PI is constant over temperature and frequency is wrong.
  - Two charts disagree between 25 and 100°C: at 50°C they give 3.10 and about 3.45. Assume the full spread there.
  - The charts end at 10 MHz. One table gives Dk 3.5 and Df 0.003 to 0.014 at about 100 MHz (exponent hard to read), none gives values at GHz: ask the film maker.
  - Adhesive and coverlay have their own values (FLM-28). Rigid laminates and loss calculation: [high-speed-materials-and-loss.md](./high-speed-materials-and-loss.md).
- **How to Check**: Record source and frequency for each solver Dk and Df. Optional sensitivity example only: Dk 3.0 dry and 3.9 wet for 1 mil Kapton at 25°C (frequency unspecified).

| Relative humidity at 25°C | 0% | 30% | 50% | 80% | 100% |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Dk, 1 mil film | 3.0 | 3.3 | 3.5 | 3.7 | 3.9 |
| Df, 1 mil film | 0.0018 | 0.0021 | 0.0025 | 0.0037 | 0.0047 |

| Df, 1 mil film | 100 Hz | 1 kHz | 10 kHz | 100 kHz | 1 MHz | 10 MHz |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| −70°C | 0.0088 | 0.0080 | 0.0067 | 0.0052 | - | - |
| −40°C | 0.0060 | 0.0085 | 0.0084 | 0.0075 | - | - |
| 0°C | 0.0022 | 0.0040 | 0.0065 | 0.0084 | - | - |
| 23°C | 0.0026 | 0.0031 | 0.0049 | 0.0079 | 0.0098 | 0.011 |
| 100°C | 0.0014 | 0.0018 | 0.0021 | 0.0023 | - | - |
| 200°C | 0.0019 | 0.0013 | 0.0013 | 0.0017 | - | - |

Above about 250°C Df climbs steeply, to 0.04 to 0.1 at 300°C.

<!-- rule: FLM-11 -->
### Dielectric Strength Is Material Data Only
- **Action**: Use dielectric strength, breakdown voltage and corona threshold only to compare films tested at the same thickness. Never derive a working voltage, a spacing or an insulation thickness from them. Take insulation from the product safety standard, as in [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md) (CLR-04, CLR-10, CLR-24).
- **Limit / Target** (material data, short tests, no margin): See the tables. 1 kV/mm = 25.4 V/mil.
- **Conditions**: Strength marks immediate failure in a short test and says nothing about years under voltage. It falls with thickness, heat and moisture: 1 mil PI gives 7800 V/mil dry and 6200 at 100 percent RH; about 7100 at 20°C, 5400 at 200°C and 2700 at 300°C. For 5 mil film it is about 3350, 3050 and 1400.
- **Exceptions / Trade-offs**:
  - Corona starts in PI film far below breakdown. The source gives no design rule, so the threshold is no permitted voltage either.
  - For high voltage or high altitude ask the film maker for long-term data as well.
  - The sources differ by a factor of ten for polyester film, so no value is given: see the datasheet. For 2 mil PI film another table prints 7000 V/mil; use the lower value below, whose test conditions are known.
- **How to Check**: Search the design notes for "V/mil", "kV/mm", "breakdown" and "corona". No spacing or thickness rests on them. Each insulating film has the clause of the standard beside it.

| Kapton film, 25°C, 50% RH | 1 mil (25 µm) | 2 mil (51 µm) | 3 mil (76 µm) | 5 mil (127 µm) |
| :--- | :--- | :--- | :--- | :--- |
| Dielectric strength at 60 Hz (V/mil) | 7000 | 5400 | 4600 | 3600 |
| Corona threshold at 60 Hz (V) | 465 | 550 | 630 | 800 |
| Volume resistivity at 125 V (Ω·cm) | 1 × 10¹⁸ | 8 × 10¹⁷ | 5 × 10¹⁷ | 1 × 10¹⁷ |

Resistivity of 1 mil film falls with heat: about 10¹⁷ Ω·cm at 100°C, 7 × 10¹³ at 200°C, 10¹¹ at 300°C. A 5 mil film with 0.5 mil varnish has a corona threshold of 1600 V.

| Other material | Dielectric strength | Sample |
| :--- | :--- | :--- |
| PEN; LCP; PTFE | 7500; 6000; 5000 V/mil | Thickness not stated |
| FEP | 5000; 2800 V/mil | Not stated; 5 mil |
| CTFE; polypropylene; polyethylene | 1100; 600; 585 V/mil | 19 mil; 125 mil; 125 mil |
| Epoxy Dacron; PVC; aramid paper | 900; 500 to 800; 380 V/mil | Not stated |
| Thin glass epoxy | 3.6 kV per 0.1 mm | 120 µm sheet |
| Epoxy liquid photoimageable coverlay | 28 to 91 kV/mm by product; another broke down at 2.1 kV through 0.16 mm | Not stated |
| Acrylic dry-film coverlay | >80 kV/mm | Not stated |
| PI liquid-ink coverlay | 240; >300 kV/mm | Not stated |

<!-- rule: FLM-12 -->
### Thin Glass Epoxy as Flex
- **Action**: Consider glass-epoxy sheet thinner than 200 µm (8 mil) as a low-cost substrate for a circuit only bent at installation. Never use it for dynamic flexing.
- **Limit / Target** (material data, two products): Sheets of 50, 70, 100, 120, 130, 150, 180 and 200 µm (2 to 8 mil). Elongation only 3.2 percent MD and 1.6 TD. Tensile strength 24.5 / 17.0 kg/mm² (240 / 167 MPa).
- **Conditions**: It is processed, assembled and soldered like a rigid board: solder resistance 260°C for 120 s, UL 94 V-0, Dk 4.7 (no frequency given), Df 0.015 at 1 MHz, water absorption 0.18 to 1.0 percent, copper bond 1.39 kg/cm (7.8 lb/in). Size change is −0.05 percent by heat and 0.03 percent by humidity. Surface resistance is 10¹² to 5 × 10¹⁴ Ω, volume resistivity 10¹² to 10¹³ Ω·cm.
- **Exceptions / Trade-offs**: Unlike flex film, this sheet contains glass, so conductive filaments can grow in it, even under a cover coat. Check holes, facing copper layers and neighboring traces with a DC voltage between them as on a rigid board: [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md) (CAF-02 to CAF-06).
- **How to Check**: Every bend is marked static. Bend samples of real thickness to the real radius and inspect for cracks. The checks of CAF-02 to CAF-06 are done for biased copper.

<!-- rule: FLM-13 -->
### Low-Loss Flex Films
- **Action**: For fast flex look at LCP and PEEK film first. Use fluoropolymer film (FEP, PTFE) only if poor dimensional stability, poor adhesion and high cost are acceptable.
- **Limit / Target** (material data): Values of LCP, FEP and PTFE are in the second table of FLM-02. The source gives none for PEEK: use the film maker's datasheet at your frequency.
- **Exceptions / Trade-offs**: LCP is limited to about 90°C in operation. The best film brings little if the adhesive or coverlay is lossy (FLM-28). Decide with a loss budget: [high-speed-materials-and-loss.md](./high-speed-materials-and-loss.md).
- **How to Check**: Calculate the loss of the full stack, coverlay and adhesive included, with PI and with the low-loss film. The change is justified if only the second meets the budget.

<!-- rule: FLM-14 -->
### Liquid and Cast Polyimide
- **Action**: Consider liquid PI, cast on the copper foil or used as a photoimageable layer, when film cannot give the needed thinness, density or microvia size. Get all properties from the maker.
- **Limit / Target** (fab capability): Pitches down to 5 µm (0.2 mil) and via holes of 10 µm (0.4 mil) are claimed. The source does not say which feature has the 5 µm pitch.
- **Conditions**: Used in volume as dielectric and coverlay of disk drive suspensions. In one variant photosensitive PI is coated on a stainless carrier and plated with thin copper; the carrier is removed, or etched into a built-in stiffener. This suits semi-additive multilayers.
- **Exceptions / Trade-offs**: It costs more than film. The PI needs a surface treatment for copper adhesion.
- **How to Check**: A fab has built this construction, shows peel strength and dimensional data of its own, and quotes your volume.

<!-- rule: FLM-15 -->
### Flame Rating and Bromine
- **Action**: Specify the UL 94 class for the complete flex, coverlay and adhesive included. If the product must be bromine-free, choose adhesiveless laminate and settle the coverlay early.
- **Limit / Target** (standard value; confirm against the current UL file of the product): V-0 is the class commonly asked of printed circuits. Many flex materials are rated VTM-0, which is another class.
- **Conditions**: The adhesive decides the rating of the laminate, and a number of current ones meet V-0. PI film alone reaches V-0 or VTM-0 easily. Few PET films satisfy UL 94; a special grade is VTM-0. The acrylic laminate and the acrylic coverlay in FLM-19 and FLM-24 have no flame rating.
- **Exceptions / Trade-offs**:
  - Bromine-free film coverlay is hard to find, because its adhesive needs a flame retardant. Few bromine-free photoimageable coverlays are flexible enough for dynamic flexing; PI types are, at a much higher price.
  - Bromine-free is often taken for a part of RoHS. The source says it is not: ask who requires it.
- **How to Check**: The UL file covers the combination of base, adhesive, coverlay and thickness, in the class the product standard names. A bromine-free claim is certified for laminate, coverlay and bonding sheets each.

<!-- rule: FLM-16 -->
### Copper Foil Type and Properties
- **Action**: Specify foil type and thickness. Default to RA (rolled annealed, IPC-4562 grade 7) for moving flex. HD-ED improves flexibility over standard ED at lower cost than RA.
- **Limit / Target** (standard values, confirm against the current IPC-4562 revision; second table material data, measured on 35 µm foil): See the tables.
- **Conditions**: RA has a random grain without the columns of ED foil. Both sides are smooth, so roughness comes only from the bond treatment. RA costs more than ED, most of all below 18 µm.
- **Exceptions / Trade-offs**: Do not choose by elongation alone. The RA product in the table stretches about as much as ED and less than HD-ED, yet RA is the foil for long flexing life. Life data and the exception for a passed life test: [flex-and-rigid-flex.md](./flex-and-rigid-flex.md) (FLX-08, FLX-11). Letters for the laminate callout: [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md) (LPC-09).
- **How to Check**: For moving flex verify grade 7 RA or a passed life test with the specified alternative. Compare the certificate with its grade and weight. For alternatives or unlisted weights obtain the applicable specification instead of extrapolating the grade 7 table. Without it leave certification unverified.

| Grade 7 foil | 1/2 oz (17 µm) | 1 oz (34 µm) | 2 oz (69 µm) |
| :--- | :--- | :--- | :--- |
| Tensile strength at 23°C, kpsi (MPa) | 15 (103) | 20 (138) | 25 (172) |
| Fatigue ductility at 23°C (%) | 20 | 35 | 65 |
| Elongation at 23°C (%) | 5 | 10 | 20 |
| Tensile strength at 180°C, kpsi (MPa) | 10 (69) | 13 (90) | 18 (124) |
| Elongation at 180°C (%) | 3 | 5 | 10 |

| Example product | ED | HD-ED | RA |
| :--- | :--- | :--- | :--- |
| Thickness offered (µm) | 9, 12, 18, 35, 70 | 18, 35 | 12, 18, 35, 70 |
| Tensile strength, kg/mm² (MPa) | TD 34 (333) | TD 32 (314) | MD 21.5 (211), TD 18.9 (185) |
| Elongation (%) | TD 9 | TD 23 | MD 12.8, TD 9.5 |
| Surface roughness (µm) | 8 | 10 | <3.5 |
| Cost | Low | Middle | High |

<!-- rule: FLM-17 -->
### Copper Foil Thickness
- **Action**: Use 18 or 35 µm (0.7 or 1.4 mil) foil as standard. Go thinner only when the trace pitch or a moving bend asks for it.
- **Limit / Target** (fab capability): See the table.
- **Conditions**: Fine lines also need a low profile. RA and low-profile ED foil are both sold at 12 µm.
- **Exceptions / Trade-offs**: Thin copper carries less current: [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md). Pitch by copper thickness: [flex-fabrication-and-terminations.md](./flex-fabrication-and-terminations.md).
- **How to Check**: The table offers the thickness for the chosen foil type and laminate (FLM-20), and the fab confirms the trace pitch on it.

| Copper thickness | How it is made | Use |
| :--- | :--- | :--- |
| 35 and 18 µm (1.4 and 0.7 mil) | ED, HD-ED or RA foil | Standard |
| 12 and 9 µm (0.5 and 0.35 mil) | Foil; 9 µm as ED | Finer traces; 12 µm is the standard thin foil |
| Below 10 µm (0.4 mil), RA | RA foil | Costly and hard to process; not for large volume |
| 3 to 5 µm (0.12 to 0.2 mil) | 12 µm RA foil etched down | Fine lines |
| 1 to 5 µm (0.04 to 0.2 mil) | ED foil on a copper carrier, which is peeled off after lamination | Semi-additive traces of 10 µm (0.4 mil) or less, which need foil below 5 µm |
| Below 10 µm (0.4 mil); 0.1 to 1 µm technically possible | Sputtered/plated laminate | Finest traces (FLM-20) |

<!-- rule: FLM-18 -->
### Adhesive or Adhesiveless Laminate
- **Action**: Use adhesiveless laminate for high-density flex, for lead-free soldering, wire bonding and other hot steps, and where plated-hole quality matters. Use laminate with adhesive for ordinary flex, with an adhesive rated for the process. Never judge an adhesive-based laminate by the heat rating of its PI film.
- **Conditions**: Most adhesives stand less heat than PI and limit the whole laminate. Without adhesive a drilled hole has clean, sharp walls and needs no desmear.
- **Exceptions / Trade-offs**:
  - With a heat-resistant adhesive, proven for your profile, adhesive-based laminate can also be soldered lead-free.
  - Epoxy and acrylic are the common adhesives. Phenolic and silicone types never became standard.
  - Where a bonding layer itself must stand high heat, consider hot-melt PI on a stable PI film (for example Kapton KJ, Upicel, Pixeo, TPI). No temperature limits are given.
  - Rigid-flex has more reasons to avoid adhesive near plated holes: [flex-and-rigid-flex.md](./flex-and-rigid-flex.md) (FLX-30).
- **How to Check**: Compare the solder resistance (temperature and time) of the exact laminate and coverlay with the peak and time of your soldering profile. For high-density designs the callout says "adhesiveless".

<!-- rule: FLM-19 -->
### Data of Adhesive-Based Laminates
- **Action**: Select by the datasheet of the exact laminate. Same film and same foil do not make the same laminate from two makers, because each has its own resin and additives.
- **Limit / Target** (material data, PI film): See the table.
- **How to Check**: The purchase note names product or limits for peel strength, size change, solder resistance and UL class. A substitute must meet all of them.

| Property | Pyralux LF, acrylic | Nikaflex, epoxy | Shin-Etsu RAR, epoxy |
| :--- | :--- | :--- | :--- |
| Peel strength, kgf/cm (lb/in) | 1.4 (7.8) | 1.3 (7.3) | 1.8 (10) |
| Size change MD / TD (%) | −0.08 / −0.07 | −0.09 / +0.03 | −0.09 / −0.04 |
| MIT folds at 2.0R, MD / TD | - | 3200 / 2950 | 2650 / 2850 |
| Insulation resistance (Ω) | 1 × 10¹¹ | 2.5 × 10¹³ | 1 × 10¹³ |
| Surface resistivity (Ω) | 1 × 10¹³ | 2.7 × 10¹⁴ | 1 × 10¹⁴ |
| Volume resistivity (Ω·cm) | 1 × 10¹⁴ | 2 × 10¹⁶ | 1 × 10¹⁶ |
| Solder resistance | 288°C, 5 min | 280°C, 10 s | 280°C, 10 s |
| UL 94 | None | VTM-0 | VTM-0 |

<!-- rule: FLM-20 -->
### Type of Adhesiveless Laminate
- **Action**: Consider the cast type first. Take the sputtered/plated type for conductors below about 10 µm (0.4 mil) or a special base film, and the laminated type for small volumes, special foils and multilayer rigid-flex. Check that copper and dielectric thickness exist in the same type.
- **Limit / Target** (fab capability and material data, one product per type): See the table. Ranges marked "chart" are approximate; where they differ from the table, ask the supplier.
- **Conditions**: No type meets every need including cost.
- **Exceptions / Trade-offs**:
  - Cast: best balance of cost, bond and availability. 70 and 105 µm (2 and 3 oz) copper are no difficulty, although the product table ends at 70 µm. Double-sided needs a special process, so check its data separately.
  - Sputtered/plated: micron-size pinholes in the copper are its biggest problem. Ask how they are controlled. Bond is usually lower, thick copper is uneconomic, and seed layers of nickel or chromium sometimes cannot be etched.
  - Laminated: reliable only when pressed above 330°C; types bonded below 200°C are inferior. The source contradicts itself on supply in rolls: ask.
- **How to Check**: Copper and dielectric thickness both lie in the column of the chosen type. For sputtered/plated the supplier has stated its pinhole control and peel strength.

| Property | Sputtered/plated | Cast | Laminated |
| :--- | :--- | :--- | :--- |
| Example product | GouldFlex | Espanex | Pyralux AP |
| Dielectric (µm) | 12.5 to 125; chart 11 to 60 | 12.5 to 50; text from 12 | 12.5 to 150; chart 11 to 125 |
| Copper (µm) | Up to about 35; chart 2 to 20 | 12 to 70, text up to 105; chart 5 to 70 | 12 to 70; chart 5 to 70 |
| Choice of film; of conductor | Wide; small | Small; wide | Small; wide |
| Bond strength (no unit, compare only) | 1.2 | 1.5 | 1.4 |
| Size change after etching, MD / TD (%) | −0.05 / +0.03 | −0.02 / −0.02 | −0.05 / −0.05 |
| MIT folds at 0.8R | - | 180 | - |
| Insulation resistance (Ω) | >10¹⁰ | >10¹³ | >10¹⁴ |
| Volume resistivity (Ω·cm) | >10¹⁴ | >10¹⁵ | >10¹⁷ |
| UL 94 | VTM-0 | VTM-0 | VTM-0 |
| Double-sided | Yes | Yes | Yes |

Chart ranges of other types: with adhesive 13 to 70 µm copper on 20 to 160 µm base; additive 1 to 20 µm copper on 6 to 55 µm base.

<!-- rule: FLM-21 -->
### Conductors Other Than Copper
- **Action**: Use another metal only where its special property is needed, at a fab that has the etching process for it. Do not use aluminum as a cheap general replacement for copper.
- **Conditions**: Each metal needs its own etchant and surface preparation. Sources disagree on soldering aluminum: one calls it difficult, another reports good results. Default: count it as hard to solder until the assembler has proven the process.
- **How to Check**: The metal's row in the table matches the need. The fab confirms etching, the assembler how it is joined.

| Metal | Used for |
| :--- | :--- |
| Aluminum | Calculator keyboards, antennas, microwave stripline, resistance to radiation |
| Stainless steel, copper alloy | Disk drive suspensions; steel also for resistive elements and high tensile strength |
| Nickel and its alloys | Weldability; nickel-chromium for flexible heaters |
| Tungsten | Thermal printer heads |
| Silver | Cameras, LED products |

<!-- rule: FLM-22 -->
### Choosing the Coverlay Type
- **Action**: Choose the coverlay from two needs: flexing life and the smallest opening. For dynamic flexing take film coverlay. For small openings take photoimageable coverlay, or laser-drilled film if the same area must also flex for long.
- **Limit / Target** (fab capability, confirm with your fab): See the table.
- **Conditions**: Coverlay is solder mask and mechanical protection in one, and must survive the bends. Balance its film and adhesive with the base. In a dynamic area the conductor belongs in the middle of the stack: [flex-and-rigid-flex.md](./flex-and-rigid-flex.md) (FLX-09).
- **Exceptions / Trade-offs**: PI ink: the tables rate its flexing life as short, while two texts credit PI ink on adhesiveless laminate with long life and the smallest thickness. Default: film coverlay, unless a life test of the real stack passes with PI ink.
- **How to Check**: Mark the dynamic areas and the smallest opening on the coverlay layer. The chosen row covers both, in each area.

| Coverlay | Material | Thickness | Dimensional accuracy | Smallest opening | Flexing life | Cost |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Film, drilled or punched | PI, PET | 30 to 100 µm (1.2 to 4 mil) | ±0.3 mm (12 mil) | 800 µm (31 mil) | Long | High |
| Film, laser-drilled | PI, PET | 30 to 100 µm (1.2 to 4 mil) | ±50 µm (2 mil) | 50 µm (2 mil) | Long | High |
| Screen-printed ink | Epoxy, PI | 10 to 20 µm (0.4 to 0.8 mil) | ±0.3 mm (12 mil) | 600 µm (24 mil) | Short | Low |
| Photoimageable dry film | Epoxy, acrylic, PI | 25 to 50 µm (1 to 2 mil) | ±50 µm (2 mil) | 80 µm (3.1 mil) | Short | Medium |
| Photoimageable liquid ink | Epoxy, PI | 10 to 20 µm (0.4 to 0.8 mil), epoxy to 25 µm (1 mil) | ±50 µm (2 mil) | 80 µm (3.1 mil) | Short | Low |

<!-- rule: FLM-23 -->
### Opening Size and Registration
- **Action**: Draw no coverlay opening smaller than the limit of its process, and size pads for its accuracy. For openings below 600 µm (24 mil) change the process, not the drawing.
- **Limit / Target** (fab capability, confirm with your fab): Smallest openings and accuracy are in the table of FLM-22. The accuracy is not split into size and position: use it as registration allowance until your fab names its own.
- **Conditions**: Openings below 200 µm (8 mil) that must sit better than ±100 µm (4 mil), as for fine-pitch BGA, chip scale packages and chip parts, need photoimageable coverlay or laser-drilled film. Film coverlay is aligned and tacked by hand, and the film moves once its holes are cut.
- **Exceptions / Trade-offs**:
  - One table gives 70 µm (2.8 mil) for photoimageable coverlay and 50 µm (2 mil) for PI ink, two others 80 µm. Default: 80 µm. Go lower only with the fab's written limit.
  - Excimer lasers also reach below 50 µm.
  - Shape of pad and opening, so that the coverlay holds the pad down, is in [flex-and-rigid-flex.md](./flex-and-rigid-flex.md) (FLX-20).
- **How to Check**: Check minimum openings. For all-around coverage, opening plus twice the registration tolerance leaves zero overlap at one edge at maximum shift. Examples are 1.4 mm (55 mil) pads for 0.8 mm film openings and 180 µm (7 mil) pads for 80 µm photoimageable openings. Add twice the fab-agreed residual overlap and verify worst-case dimensions.

<!-- rule: FLM-24 -->
### Film Coverlay
- **Action**: Normally specify the same film for the coverlay as for the base, and the adhesive with it. Use PI film if the flex is soldered. Keep drilled or punched film away from fine-pitch areas (FLM-23, FLM-25).
- **Limit / Target** (material data, PI film): See the table.
- **Conditions**: The film carries a partly cured acrylic or epoxy adhesive. It is drilled or punched, aligned and pressed onto the circuit. It has the best balance of properties and the highest reliability, but needs hand work.
- **Exceptions / Trade-offs**: The adhesive usually lasts only weeks, even refrigerated. Epoxy types must be refrigerated; the acrylic product is listed for room temperature. Ask the fab about the age of its stock.
- **How to Check**: The callout names film, film thickness, adhesive and adhesive thickness. The solder resistance covers your soldering profile, and the UL class fits FLM-15.

| Property | Pyralux LF, acrylic | Nikkan CISV, epoxy |
| :--- | :--- | :--- |
| Lamination temperature | 180°C | 160°C |
| Storage | Room temperature | Refrigerator |
| Bond strength, kg/cm (lb/in) | 1.3 (7.3) | 1.0 (5.6) |
| Surface resistivity (Ω) | 1 × 10¹³ | 3 × 10¹⁴ |
| Volume resistivity (Ω·cm) | 1 × 10¹⁴ | 1.2 × 10¹⁶ |
| Solder resistance | 288°C, 5 min | 280°C, 10 s |
| UL 94 | None | V-0 |

<!-- rule: FLM-25 -->
### Coverlay Over Dense Surface-Mount Areas
- **Action**: Do not use drilled or punched film, or screen-printed ink, over dense surface-mount pads. Put film coverlay on the flexing areas and a flexible photoimageable mask on the dense areas. Laser-drilled film is the alternative for small quantities.
- **Conditions**: The mask must be a material made for flex (FLM-31).
- **Exceptions / Trade-offs**:
  - Two covers mean extra steps, lower yield and possibly higher cost. If nothing flexes in service, one photoimageable coverlay over everything is simpler.
  - Laser openings cost much more: right for prototypes and small volume, difficult for consumer products. Excimer lasers leave clean copper but are slower. CO2 and YAG lasers remove material about ten times faster, but often leave char.
- **How to Check**: Overlay coverlay areas, dynamic areas and pads. Every opening below the film limit lies in a photoimageable or laser-drilled area. No photoimageable mask covers a dynamic area, unless its life test passed. For laser openings the fab names laser and cleaning step.

<!-- rule: FLM-26 -->
### Screen-Printed Coverlay
- **Action**: Use flexible screen-printed ink as the low-cost coverlay where openings are at least 600 µm (24 mil) and the circuit does not flex in service.
- **Limit / Target** (material data, two epoxy inks): Solder resistance 260°C for 20 s; hardness H and 5H; insulation resistance above 10¹² and 10¹³ Ω; UL 94 V-0. The H ink passes a bend around 0.5 mm (20 mil) diameter.
- **Conditions**: Epoxy inks lack the mechanical properties for dynamic flexing.
- **Exceptions / Trade-offs**: PI ink may do for dynamic flexing after a life test (FLM-22).
- **How to Check**: The smallest opening is 600 µm or more. No epoxy ink lies in a dynamic area. The note names an ink made for flex.

<!-- rule: FLM-27 -->
### Which Photoimageable Coverlay
- **Action**: Choose dry film for small volume, quick delivery and good filling around fine conductors, epoxy liquid ink for low cost in volume, and PI types for heat and, after a life test, for long flexing life (FLM-22). Where the table says "varies", get the maker's data.
- **Limit / Target** (typical values): See the table. Smallest openings are in FLM-23.
- **Conditions**: Most flexible photoimageable materials resolve pitches finer than 200 µm (8 mil).
- **Exceptions / Trade-offs**:
  - Acrylic or epoxy dry film: check electrical values and chemical resistance first; both may fall short.
  - Epoxy liquid ink stands only several bends. Do not use it where the circuit flexes for long, as in disk drives and printers.
  - PI dry film on adhesiveless PI laminate has the best heat resistance and stability, but needs a bake above 250°C and special chemistry.
  - PI liquid ink works at a thickness of only 10 µm (0.4 mil). It costs 5 to 10 times as much as epoxy, cures above 300°C, keeps only a short time, and some types are stored below 0°C. The table calls its process cost low, which does not fit that cure: ask for a quote.
- **How to Check**: The chosen column meets heat, bends and volume. For PI types the whole laminate stands the cure temperature, which excludes adhesive-based laminate unless its maker confirms it.

| Property | Dry film, acrylic or epoxy | Dry film, PI | Liquid ink, epoxy | Liquid ink, PI |
| :--- | :--- | :--- | :--- | :--- |
| Applied by | Vacuum laminator | Roll laminator | Screen, spray, curtain | Screen, spray, roll |
| Thickness (µm) | 25 to 50 | 25 to 50 | 10 to 25 | 10 to 20 |
| Flexibility | Varies | Good | Varies | Good |
| Heat resistance | Acceptable | Excellent | Acceptable | Good |
| Electrical; chemical | Varies; acceptable | Good; good | Varies; good | Varies; excellent |
| Handling; technical hurdle | Easy; low | Difficult; high | Fair; high | Difficult; very high |
| Storage | Refrigerator | Room temperature | Refrigerator | Freezer |
| Quick turn | Easy | Easy | Slow | Slow |
| Material cost; process cost | Medium; medium | High; high | Low; low | High; low |

<!-- rule: FLM-28 -->
### Data of Photoimageable Coverlays
- **Action**: Use the values of the exact product for impedance, expansion and flexing: resins and makers differ widely.
- **Limit / Target** (material data): See the tables. No frequency is given for Dk and loss. 100/100 is a crosshatch adhesion test.
- **Conditions**: Test methods differ between makers: compare only values from the same method. All eight products pass nickel/gold plating.
- **How to Check**: The solver uses the coverlay's Dk and Df from its datasheet, at your frequency. The solder resistance covers your profile. If the area bends, the datasheet has a folding test at your radius or tighter, or you ran one.

| Resin type | Acrylic dry film (Pyralux PC) | PI dry film (Espanex SFP) | PI ink (JR-3000) | PI ink (Photoneece) |
| :--- | :--- | :--- | :--- | :--- |
| Dk | 3.5 to 3.6 | 3.5 | 3.3 | 3.2 |
| Loss tangent | 0.03 | 0.007 | Datasheet | 0.002 |
| Expansion (ppm/K) | 130 | 23 | 35 | 16 |
| Tensile strength, MPa (kpsi) | - | 226 (33) | 120 (17) | 148 (21) |
| Elongation (%) | >55 | - | 11 | 36 |
| MIT folds at 0.38R | 100 | 1200 | - | - |
| Bond to copper | 100/100 | 0.8 kg/cm (4.5 lb/in) | 100/100 | 100/100 |
| Surface resistance (Ω) | >10¹² | >10¹³ | - | >10¹⁶ |
| Volume resistivity (Ω·cm) | 3.4 × 10¹⁶ | 1 × 10¹⁶ | 5 × 10¹⁵ | >10¹⁶ |
| Solder resistance | 260°C, 10 s | 350°C | >300°C | >300°C |
| UL 94 | Class not stated | VTM-0 | Not stated | Not stated |

| Epoxy liquid ink | NPR-80 | Image Flex | Focus Coat | Elpemer |
| :--- | :--- | :--- | :--- | :--- |
| Pencil hardness | 5H | H, HB | 4H | 6H |
| Bend test passed | MIT 0.5 mm R, >500 folds | 1 mm mandrel | 180° bend | 3 mm mandrel |
| Insulation resistance (Ω), method | 2 × 10¹², IPC | 5 × 10¹¹, IPC | 6 × 10¹³, JIS | 2 × 10¹⁴, VDE |
| Volume resistivity (Ω·cm) | - | - | 5 × 10¹⁴ | 1 × 10¹⁵ |
| Solder resistance | 260°C, 10 s | 260°C, 10 s | 260°C, 1 min | 288°C, 20 s |
| UL 94 | V-0 | VTM-0 | - | V-0 |

<!-- rule: FLM-29 -->
### Cover Coat and Insulation Resistance
- **Action**: Cover flex conductors that must keep a high insulation resistance in humidity. Size high-impedance circuits for the value after humidity, not for the dry value.
- **Limit / Target** (measured example): 30 Ω PI microstrip flex under 1 mil (25 µm) PI film with adhesive: 5 × 10¹¹ Ω dry. After humidity 3.6 to 7.1 × 10⁹ Ω from line to line and 3.2 to 11.6 × 10⁹ Ω from line to shield, measured 0 to 2 h after removal.
- **Conditions**: Here, resistance fell by a factor of roughly 43–156. Bare wiring keeps a high value only if it is free of flux and fingerprints.
- **Exceptions / Trade-offs**: A cover coat also raises the breakdown voltage between conductors. That is no reason to reduce spacing: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md) (CLR-12). Cleanliness and coating: [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md).
- **How to Check**: Measure insulation resistance on samples before and after the humidity and temperature cycle of the product, with voltage applied during the cycle. The source applied 100 V AC. If the product has DC bias, apply DC, because an AC test can miss metal migration ([caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md), CAF-06); test conditions are in [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md) (QLT-35). The wet value meets the leakage limit of the circuit. Where bare copper stays, the notes give a cleanliness requirement.

<!-- rule: FLM-30 -->
### Coverlay Faults: Agree the Limits Before Ordering
- **Action**: Specify each fault limit in fabrication notes or agree it with the fab. Identify stricter areas including solder pads, board edges, bends and close traces.
- **Limit / Target** (standard value, confirm current revision): Reject any edge separation. Reject conductor spacing loss ≥25 percent of the agreed original spacing. Independently reject remaining spacing below the procurement minimum. Allow at most three otherwise acceptable small separations per agreed inspection area. The source specifies neither area nor reference spacing. Agree area, size and baseline (nominal or actual before loss) or leave affected checks unverified. Another passage nearly always rejects coverlay separation from conductors. Default to none at pads, in bends, between close traces or where moisture or high voltage matters.
- **Conditions**:
  - High resin flow fills around the traces but runs onto the pads; low flow leaves voids and a weak bond. So never demand "no squeeze-out" without a limit for voids. Standard allowances for adhesive on pads exist, without values in the source: look in the current IPC-6013 (flex performance) first and negotiate where they do not fit.
  - Thick or closely spaced copper traps air: call for a vacuum press or vacuum autoclave for film, vacuum lamination for dry film.
  - Faults that reduce spacing on high-voltage nets are judged against the required clearance and creepage, never by the 25 percent alone.
- **Exceptions / Trade-offs**: Photoimageable coverlay generally has no squeeze-out problem. Printed or coated covers are judged like solder mask. General acceptance limits: [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md).
- **How to Check**: Verify a documented or agreed limit for every row. After maximum squeeze-out each pad must retain its minimum solderable area.

| Fault | Cause | Limit to set |
| :--- | :--- | :--- |
| Adhesive squeezed onto pads | High resin flow, press pads that do not conform | Solderable area never below its stated minimum |
| Voids, air along traces ("soda-strawing") | Low flow, no vacuum, thick or dense copper | Strict where a void could reach the circuit edge or a pad, because moisture wicks in |
| Separation of the coverlay | Poor lamination, moisture | No edge separation (traps contaminants). Apply spacing and count limits independently |
| Solder wicking under the coverlay along a trace | Poor lamination, or too much time in molten solder | Length from the opening |
| Foreign material under the coverlay | Dirt in material or lamination | No bridge between conductors, spacing stays above its minimum, none in a critical bend |

## Common Pitfalls, Myths & Trade-offs

<!-- rule: FLM-31 -->
### Myth: Rigid-Board Solder Mask Will Do if the Flex Does Not Move
- **Action**: Call out a mask or coverlay made for flexible circuits on every flexible area, even if it is never flexed in use.
- **Conditions**: Mask made for rigid boards, screen-printed or photoimageable, is brittle. It cracks and lifts when the circuit is bent.
- **Exceptions / Trade-offs**: The rigid parts of a rigid-flex can have normal mask: [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md).
- **How to Check**: The mask note for each flexible area names a flexible product or "flexible coverlay". Bend a sample to the installation radius and inspect it for cracks.

## Related Topics

- [flex-and-rigid-flex.md](./flex-and-rigid-flex.md): bends, pads, coverlay shape, stiffeners, rigid-flex stackup
- [flex-fabrication-and-terminations.md](./flex-fabrication-and-terminations.md): holes, line pitch, size change, packing, terminations
- [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md): voltage spacing, isolation
- [high-speed-materials-and-loss.md](./high-speed-materials-and-loss.md): laminate loss, Dk and Df
- [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md): foil letters and grades
- [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md): mask of rigid areas
- [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md): filaments, metal migration, cleanliness, coating
- [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md): current in thin copper
- [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md): acceptance, humidity and bias tests

## Not Covered Here

- Share of the pad the coverlay must hold on single-sided flex: no usable figure; ask the fab.
- Limits for adhesive squeeze-out and solder wicking: look in IPC-6013 for squeeze-out, then agree both with the fab (FLM-30).
- Copper thickness and gap from which vacuum lamination is needed, and the narrowest coverlay strip between openings: ask the fab.
- Bake temperature and time for flex: laminate supplier (FLM-09).
- Dk and Df of flex films and coverlays at GHz frequencies, any Dk and Df of PEEK film, and dielectric strength of polyester film: material datasheet.

## Quick Review Checklist

- [ ] Base, foil, laminate, coverlay, adhesive and stiffener each have material and thickness (FLM-01)
- [ ] The film is PI, or a written reason and its temperature limit support another; low-loss film has a loss calculation of the full stack (FLM-02, FLM-13)
- [ ] PET flex always stays below 70°C; it is unsoldered, or a written agreement with the assembler names the method; film type and grade are stated (FLM-03)
- [ ] Count every adhesive layer, including both sides of double-sided adhesive laminate. Justify base film below 25 µm. Rigid-flex inner PI base film below 50 µm requires dynamic use, fab agreement and passing hole alignment and flex life tests (FLM-04)
- [ ] Specify PI grade or expansion, shrinkage and water limits. High-density volume work meets ≤30 ppm/°C both ways (FLM-05)
- [ ] Film and laminate suit the way openings are made (FLM-06)
- [ ] Service temperature and life fit the aging data in air; adhesive and coverlay stand them too (FLM-07)
- [ ] Shrinkage from all coming heating and etching steps, expansion and humidity growth, summed over the longest distance, fit the registration allowance (FLM-08)
- [ ] PI flex is dried before lamination and every later hot step; the notes give bake temperature, time and longest wait before soldering, confirmed by the supplier (FLM-09)
- [ ] Dk and Df in the solver have their frequency, for film, adhesive and coverlay (FLM-10, FLM-28)
- [ ] No voltage, spacing or thickness was derived from V/mil, kV/mm, breakdown or corona data (FLM-11)
- [ ] Glass-epoxy flex has static bends only, and its biased holes, layers and traces are checked for conductive filaments (FLM-12)
- [ ] For liquid or cast PI the fab has shown its own data (FLM-14)
- [ ] The UL 94 class covers base, adhesive and coverlay together; bromine-free is certified for each (FLM-15)
- [ ] Certificate meets specified grade and weight. Moving flex uses grade 7 RA or a life-tested alternative that passed (FLM-16)
- [ ] Copper and dielectric thickness are both offered for this foil and laminate type; sputtered/plated laminate has stated pinhole control and peel strength (FLM-17, FLM-20)
- [ ] High-density flex is adhesiveless; every laminate and coverlay stands the soldering profile and is named by product or limits (FLM-18, FLM-19)
- [ ] Any metal other than copper has a stated reason; the fab can etch it and the assembler can join it (FLM-21)
- [ ] Dynamic areas have film coverlay, or a passed life test with another one (FLM-22)
- [ ] Minimum openings meet process limits (800 µm film, 600 µm screen print, 80 µm photoimageable, 50 µm laser, or written fab limits). All-around pads retain agreed overlap after worst shift (FLM-23)
- [ ] The coverlay film matches the base or has a reason; it is PI if the flex is soldered (FLM-24)
- [ ] Dense surface-mount areas have flexible photoimageable mask or laser-drilled film (FLM-25)
- [ ] No epoxy ink, printed or photoimaged, lies where the circuit flexes for long, and the laminate stands the cure temperature of a PI coverlay (FLM-26, FLM-27)
- [ ] High-impedance circuits work with the insulation resistance after humidity, tested under DC if the product has DC bias (FLM-29)
- [ ] Agree squeeze-out, void, separation, wicking and foreign material limits. Check edge, spacing and count separately. Over thick or dense copper specify a vacuum press or vacuum autoclave for film coverlay and vacuum lamination for photoimageable dry film (FLM-30)
- [ ] No mask made for rigid boards covers a flexible area (FLM-31)
