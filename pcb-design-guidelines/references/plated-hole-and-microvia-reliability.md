# Plated Hole and Microvia Reliability

## When to Read This

- Thick board, small drills, stacked microvias, many soldering steps.
- Many or wide temperature cycles, proof of hole life.
- Test plans, coupons, IST and HATS reports.
- Intermittent opens, perhaps a cracked via.

Where to start:
- Long life or harsh cycling: PTH-01 to PTH-06, then PTH-09.
- HDI board: PTH-23 to PTH-29.
- Life estimate: PTH-13 to PTH-18.
- Test plan: PTH-19 to PTH-22, for microvias PTH-28, PTH-29.

Terms: PTH = plated through hole. Barrel = copper wall of the hole. Knee or corner = where barrel and surface pad meet. ILS = inner-layer separation, barrel from inner copper. Tg = glass transition temperature, Td = decomposition temperature, CTE = thermal expansion coefficient, z = through the thickness. IST = interconnect stress test, a coupon heated by its own current. HATS = highly accelerated thermal shock, air to air. ΔT = temperature range of a cycle. Most data come from studies of different ages: use them for ranking, not to promise life.

## Core Rules & Quantitative Guidelines

<!-- rule: PTH-01 -->
### Where Plated Holes Crack
- **Action**: Treat plated holes and microvias as the board features most likely to fail in thermal cycling; review all three table sites.
- **Conditions**: Resin expands far more in z than copper, and glass or aramid hardly restrains it there. The barrel acts as a rivet and can crack in one cycle or by fatigue.
- **Exceptions / Trade-offs**:
  - Small holes tend to barrel cracks. Large ones tend to ILS, even on the same panel, so larger is not always safer. IST finds fine ILS better than sections after thermal stress.
  - In rigid-flex the highest strain need not be at mid-thickness: [flex-and-rigid-flex.md](./flex-and-rigid-flex.md).
- **How to Check**: The life review covers barrel, corner and inner-layer joint of the smallest and largest plated hole. In failure analysis, section the hole through its axis. A fractured barrel may show no electrical open, because intermittent contact can hide it.

| Site | What drives it | Which hole |
| :--- | :--- | :--- |
| Barrel, near mid-thickness | z expansion; also plating voids and weak copper at the wall. The crack runs around the whole hole | Small holes, high aspect ratio |
| Corner (knee) at the surface pad | Pad tilt (PTH-05), thin copper at the knee, soldering and repair heat | Small remaining ring, many solder cycles |
| Joint of barrel and inner layer | Resin pushes into the hole and bends a thin wall; smear; poor foil | Large holes. Disputed: thin or heavy plating, so check both |

<!-- rule: PTH-02 -->
### Reduce the Temperature Swing First
- **Action**: To lengthen hole life, first cut the range of the thermal cycle, above all any part of it above the laminate Tg. Cool hot parts before changing the hole.
- **Limit / Target** (measured example, read from a chart): See the table. FR-4, 2 mm (79 mil) board, 0.9 mm (35 mil) hole, 20 µm (0.8 mil) copper.
- **Conditions**: One source calls this the single most effective measure. In the calculated curve, 10,000 cycles need a peak below about 95°C.
- **Exceptions / Trade-offs**: Local heat counts too: a hot part pressed against the board can break a nearby via by expansion. Heat paths: [thermal-management.md](./thermal-management.md).
- **How to Check**: Note the lowest and highest board temperature at the hottest via field, in service and test. Compare the highest with Tg.

| Cycle | Barrel cracks after | Corner cracks after |
| :--- | :--- | :--- |
| −65 to 125°C, 30 min each | about 140 to 300 cycles | about 65 to 140 |
| −65 to 150°C, 30 min each | about 55 to 115 | about 25 to 55 |
| 25 to 260°C oil dip, 5 s each | about 10 to 19 | about 4 to 8 |

<!-- rule: PTH-03 -->
### Board Thickness and Hole Diameter for Hole Life
- **Action**: For longer life first thin the board, then enlarge the hole. Increase plating (PTH-09) and reduce laminate z expansion (PTH-06).
- **Limit / Target** (measured and modeled examples): A 96 mil (2.4 mm) board cycled 6000 times from 0 to 100°C had no failures above 18 mil (0.46 mm) or below 5.3:1. These are study observations. In a model, 20% greater board thickness raised copper stress by 8 to 30%.
- **Conditions**: Life depends on z expansion, plating thickness, aspect ratio and copper strength, ductility and quality. Study diameters are unspecified as drilled or finished. For life use finished holes by default. Fabrication ratios: [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).
- **Exceptions / Trade-offs**:
  - Reliability guidance discourages ratios above 5:1, though boards at 11.5:1 have been tested.
  - Before you enlarge a hole, check the wall distance to its neighbors (PTH-30).
  - A press-fit backplane that never sees soldering heat can be much thicker: the largest z expansion never occurs.
- **How to Check**: Divide thickness by smallest finished plated hole diameter. For life estimates above 5:1 (including 5.2:1) default to requiring matching coupon data (PTH-19), regardless of count.

| Hole in the 96 mil board | First failure (cycles) | 63 percent failed (cycles) |
| :--- | :--- | :--- |
| 10 mil (0.25 mm) | 2518 | 3932 |
| 12 mil (0.30 mm) | 1830 | 4439 |
| 16 mil (0.41 mm) | 3985 | 5037 |
| Above 18 mil (0.46 mm) | none in 6000 | - |

<!-- rule: PTH-04 -->
### Layer Count and Inner Pads
- **Action**: Use no more copper layers than routing and planes need. At the same board thickness more layers shorten hole life.
- **Limit / Target** (modeled example, read from a chart): 1.6 mm (63 mil) board, 0.25 mm (10 mil) hole, 32 µm (1.3 mil) plating: about 310 cycles with 2 layers, 263 with 4, 213 with 6 and 187 with 8. The cycle is not named, so use only the trend.
- **Conditions**: Choice of layer count: [stackup-and-materials.md](./stackup-and-materials.md).
- **Exceptions / Trade-offs**: In a second model, without manufacturing flaws, of the stress next to a layer, planes, signal layers and non-functional pads relieve the hole in FR-4 but add stress in Kevlar-polyimide. Keep or remove them: [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md) (default: remove).
- **How to Check**: Each layer has a purpose in the stackup table. For deep holes under severe cycling, the life test coupon has the layer count and pad stack of the product (PTH-19).

<!-- rule: PTH-05 -->
### Annular Ring Against Corner Cracks
- **Action**: For repeated soldering or repairs on FR-4 maximize outer rings within routing space. Allow for misregistration.
- **Limit / Target** (calculated example, read from a chart): On FR-4 corner strain exceeds barrel strain up to about 9 mil (0.23 mm) ring for (P) and 10 mil (0.25 mm) for (D). At 8 mil expect roughly 7 cycles for FR-4 (D), 30 for FR-4 (P) and over 90 for BT in this example, probably at 20% copper ductility.
- **Conditions**: Laminate expansion lifts the pad edge, bending the corner. Pad-tilt strain ≈ 3 × t × d × b / (2 × L²). Use one length unit for half board thickness t, pad thickness b and remaining ring L. Use fractional free z expansion d. Halving L quadruples tilt strain. Barrel strain is independent of L.
- **Exceptions / Trade-offs**:
  - Unknown swing, board thickness and meanings of (D) and (P) limit the chart to illustration.
  - Breakout, where the hole leaves its pad, makes barrel failure more likely on inner layers. On outer layers part of the solder fillet is missing.
  - Smallest rings and pad sizes: [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).
- **How to Check**: On each layer retaining a pad check (pad diameter − drill) / 2 − fab's worst hole-to-pattern error > 0. Skip intentionally omitted pads (PTH-04). For large parts subject to rework compare outer rings below. All strains are fractions (0.05 = 5%).

| Remaining ring | Pad tilt, FR-4 (D) | Pad tilt, FR-4 (P) | Pad tilt, BT | Barrel, FR-4 (D) |
| :--- | :--- | :--- | :--- | :--- |
| 4 mil (0.10 mm) | 0.50 | 0.30 | 0.15 | 0.05 |
| 6 mil (0.15 mm) | 0.21 | 0.13 | 0.07 | 0.05 |
| 8 mil (0.20 mm) | 0.11 | 0.07 | 0.04 | 0.05 |
| 9 mil (0.23 mm) | 0.09 | 0.06 | 0.03 | 0.05 |
| 10 mil (0.25 mm) | 0.07 | 0.05 | 0.03 | 0.05 |

<!-- rule: PTH-06 -->
### Laminate Property That Counts for Each Load
- **Action**: Decide which load limits the hole, then compare laminates by the property in the first table. Ask for expansion data from a finished multilayer.
- **Limit / Target** (measured examples, partly read from charts): See the second and third tables.
- **Conditions**: On boards with Tg 150°C the expansion at 215, 245 and 260°C was about 2.5, 3.5 and 4 times that at Tg. Property limits and grades: [laminate-selection.md](./laminate-selection.md).
- **Exceptions / Trade-offs**:
  - The sources rank the properties differently, because their test loads differed (first table). Low expansion counts more with thicker boards and closer holes. Beyond a certain Td, more brings nothing.
  - A and B in the second table, with nearly the same data sheet, differed more than threefold in life. Only a test decides.
  - Suppliers' CTE below Tg did not match multilayer measurements.
  - Aramid: one passage praises its low CTE below Tg, another faults its higher z expansion. For hole life, choose it only with z expansion measured on your construction.
- **How to Check**: The material choice names the limiting load and the matching property. Lead-free boards have hole life data after preconditioning at the real peak.

| Load that limits the hole | Compare first | Then |
| :--- | :--- | :--- |
| Lead-free assembly and rework | Td, at equal Tg | Total expansion from 50 to 260°C |
| Cycles that reach or cross Tg | Higher Tg: more of the cycle stays below it | CTE below Tg |
| Field cycles below Tg | Low z CTE below Tg | Lower resin content of the same material: lasted considerably longer |

IST, room temperature to 150°C, no solder simulation mentioned:

| Material | Tg (°C) | Resin CTE below / above Tg (ppm/°C) | Cycles to failure |
| :--- | :--- | :--- | :--- |
| A | 138 | 61 / 278 | 370 |
| B | 144 | 60 / 255 | 1300 |
| C | 170 | 42 / 200 | more than 2932 |

Average cycles to failure in IST (10 percent resistance change), read from a chart, as made and after solder simulation. Tg 175°C, 14 layers, 0.120 in (3.0 mm) thick, 12 mil (0.30 mm) holes, 0.8 mil (20 µm) average copper (1.0 mil ordered):

| Td, expansion 50 to 260°C | As made | 3 × 230°C | 6 × 230°C | 3 × 255°C | 6 × 255°C |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 310°C, 3.5% | 225 | 215 | 40 | 40 | 30 |
| 335°C, 3.4% | 650 | 635 | 525 | 480 | 480 |
| 335°C, 2.7% | 775 | 700 | 615 | 600 | 600 |

<!-- rule: PTH-07 -->
### Hole Life by Resin System and Peak Temperature
- **Action**: Screen resins for each peak separately. FR-4 grades differ.
- **Limit / Target** (measured example, read from a chart): Mean cycles to failure from 23°C to the peak, coupons 3.0 mm (0.120 in) thick with 0.25 mm (10 mil) vias.
- **Conditions**: Each curve bends near the Tg of its resin, except polyimide, whose Tg lies above the tested range.
- **Exceptions / Trade-offs**:
  - High-Tg resins also last longer in hard solder shocks. Between 25 and 260°C, half of the 29 mil (0.74 mm) holes in 0.125 in (3.2 mm) laminate failed after about 10 cycles in FR-4 (Tg 125°C), 20 in an FR-4/cyanate ester blend (Tg 200°C) and 50 in a third material, probably cyanate ester (Tg 240°C).
  - Hot oil at 240°C gave the same averages: 10 for FR-4, mostly corner cracks, and 50 for cyanate ester. This matters for replaceable high-pin-count through-hole parts.
  - Cost, moisture, processing: [laminate-selection.md](./laminate-selection.md).
- **How to Check**: For one matching cycle profile look for counts well below the mean. For mixed profiles compare damage fractions (PTH-14). Never sum raw counts across peaks. Plan coupon tests for missing data or uncertain margins.

| Peak (°C) | Polyimide | FR-4 resin A | Low-loss resin | FR-4 blend |
| :--- | :--- | :--- | :--- | :--- |
| 125 | - | - | 1300 | 330 |
| 150 | 3500 | 1200 | 320 | 60 |
| 175 | 1000 | 250 | 105 | 23 |
| 200 | 380 | 85 | 43 | 11 |
| 220 | 170 | 37 | 23 | 8 |
| 240 | 60 | 20 | 14 | 6.5 |
| 260 | 30 | 10.5 | 10 | - |

<!-- rule: PTH-08 -->
### Even Glass in Dielectrics Around Holes
- **Action**: For boards with deep holes and lead-free assembly, prefer dielectrics with evenly distributed glass.
- **Conditions**: Resin-rich and glass-rich zones expand by different amounts. Cracks in the hole copper often begin where they meet, and small delaminations can form there.
- **Exceptions / Trade-offs**: Choice of glass style and resin content: [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md).
- **How to Check**: The stackup lists the glass style of each dielectric. In a section after thermal stress, inspect the barrel at each change from resin to glass.

<!-- rule: PTH-09 -->
### Plating Thickness and Hole Life
- **Action**: Increase the minimum copper in the hole, at mid-depth and knee, when the cycle target is not met. Do not count on a higher average.
- **Limit / Target** (measured and modeled examples, partly read from charts): See the table. In a second model the worst barrel strain fell from about 0.105 at 1.0 mil (25 µm) minimum copper to 0.015 at 1.5 mil (38 µm) and 0.005 at 2.0 mil (51 µm). In a third, raising the copper from 12 to 38 µm (0.5 to 1.5 mil) cut its stress by 25 to 70 percent.
- **Conditions**: A thicker wall is strained less, and a crack has farther to go. In the chart behind the table the corner cracks before the barrel above about 130°C peak at 1.4 mil and 150°C at 0.8 mil. In other tests at 0.8 mil it cracked first already at 125°C (PTH-02): check the knee at every peak. Specified thickness by class, and copper lost later: [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).
- **Exceptions / Trade-offs**:
  - Above about 1.4 mil (36 µm) minimum copper, the inner-layer joint carries the highest strain in the second model, so more plating no longer helps the weakest point.
  - Plating is thinnest at mid-depth, where the barrel stress peaks, the more so at high aspect ratio.
  - Uneven copper density can starve single holes: [dfm-and-fabrication.md](./dfm-and-fabrication.md).
- **How to Check**: The cross-section report has readings at mid-depth and knee. The lowest meets the specified minimum.

Thermal cycles to a barrel or corner crack, by peak temperature, FR-4 with acid copper:

| Copper in the hole | 125°C | 150°C | 200°C | 260°C |
| :--- | :--- | :--- | :--- | :--- |
| 1.4 mil (36 µm), barrel | 800 | 350 | 140 | 100 |
| 0.8 mil (20 µm), barrel | 330 | 125 | 47 | 31 |
| 0.4 mil (10 µm), barrel | 135 | 50 | 17 | 8.5 |
| 1.4 mil, corner | as barrel | 290 | 75 | 31 |
| 0.8 mil, corner | as barrel | as barrel | 39 | 22 |

<!-- rule: PTH-10 -->
### Strength and Ductility of the Plated Copper
- **Action**: Ask the fab for tensile strength and elongation of its plated copper, and for sections free of voids, folds and cracks.
- **Limit / Target** (rule of thumb, acid copper): Tensile strength above 35,000 psi (240 MPa) and elongation above 15 percent.
- **Conditions**: Both follow from the grain structure. Fine equiaxed grains are best, coarse columnar ones crack. Pulse plating gives another structure: ask for its data separately.
- **Exceptions / Trade-offs**:
  - All sources want high ductility. On yield strength they disagree: one asks for high, because it lowers the strain per cycle, another for low, because its model then shows less damage. Strength and ductility often work against each other. Default: meet both figures above.
  - Free of voids is more than the standard asks: its accept limits allow one small void per section, see [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md) (QLT-22). If hole life is critical, write the stricter limit into the order.
  - The inner foil needs elongation too, or it cracks at the barrel: [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md).
- **How to Check**: The fab's bath control report shows both values, for the plating method used on your board. Corner cracks in a section after thermal shock point to poor grain structure or thin knee copper, both plating bath faults.

<!-- rule: PTH-11 -->
### Copper Loss at the Knee in Soldering
- **Action**: Limit the time that plated holes spend in molten solder, above all lead-free. Do not accept thin copper at the knee. If contact must be long, ask the assembler about a less aggressive alloy.
- **Limit / Target** (typical values): Sn-Ag-Ni and Sn-Ag-Ni-Ge are named as less aggressive lead-free alloys.
- **Conditions**: Tin-rich solder dissolves copper faster than tin-lead, worst when agitated: wave, selective soldering and solder fountain. HASL also takes copper from the knee, a point of high stress.
- **Exceptions / Trade-offs**: Nickel over the copper slows the loss, but only sound nickel helps (PTH-12). Contact times, preheat and number of repairs: [prototype-bring-up-and-rework.md](./prototype-bring-up-and-rework.md). Avoid the manual solder fountain for first soldering.
- **How to Check**: The process plan gives the longest total solder contact per hole, repairs included. Section a hole after that exposure and compare the copper at the knee with the agreed minimum.

<!-- rule: PTH-12 -->
### Nickel Over the Hole Copper
- **Action**: If hole life is critical, count nickel/gold as an advantage, but only with proof that the nickel is free of nicks, bubbles and breaks.
- **Limit / Target** (measured and modeled examples): Sound nickel can extend life three times or more, and such holes usually survive 1000 cycles. Coupons with defective nickel failed in about a third of the time of coupons without nickel. In a model, raising the nickel from 2.5 to 15 µm (0.1 to 0.6 mil) cut the copper stress by 30 to 70 percent, more than extra copper did.
- **Conditions**: Nickel is stiffer than copper, takes over load, stops cracks that reach it, and dissolves far more slowly in solder. Electroless nickel also covers deep holes more evenly than electroplated copper. It helps most at high aspect ratio, with wave soldering or pin-grid-array rework.
- **Exceptions / Trade-offs**: A break in the nickel drives a crack into the hole: rare, but serious. Finish choice: [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md).
- **How to Check**: The fab shows cycling results of holes with this finish, and sections with unbroken nickel at knee and barrel.

| Finish in the hole (IST, room temperature to 150°C) | Thickness | Cycles to failure |
| :--- | :--- | :--- |
| ENIG | 5.5 µm (0.22 mil) | 1500 |
| HASL | 7.6 µm (0.30 mil) | 1100 |
| Tin | 2.3 µm (0.09 mil) | 950 in the table, about 860 in the chart |

<!-- rule: PTH-13 -->
### Count Every Solder Shock
- **Action**: List every excursion to soldering temperature from the bare board to the last allowed repair, and keep the list short. Preheat the board before hot-air leveling, wave soldering and solder-pot work.
- **Limit / Target** (measured examples): One more lead-free reflow, three instead of two at 250°C, cut later life from 422 to about 292 cycles (about 30 percent) between −55 and 145°C. Holes of high aspect ratio may fail after 10 or fewer cycles from room temperature to 220 to 250°C.
- **Conditions**: Count HASL, each reflow and wave, and as a default three heats per replaced part (removal, site cleaning, new part), whether by iron, hot air or solder pot: [reliability-and-dfr.md](./reliability-and-dfr.md) (REL-16). Solder mask and glue cure add thermal stress too. A change faster than 20°C/min usually counts as thermal shock.
- **Exceptions / Trade-offs**:
  - The damage stays. In one cycle from 25 to 250°C, a barrel in FR-4 strained about 2.2 percent and kept about 1.35 percent after cooling (read from a chart).
  - One model gives wave soldering two effects: thermal stress uses 33 percent of the life, and compression on cooling improves it by 25 percent. No net result is given, so count the wave as damage.
- **How to Check**: The assembly plan has a table of heat steps with peak temperature and count, allowed repairs included. The coupons were preconditioned with at least this number at this peak.

<!-- rule: PTH-14 -->
### Damage Budget With Miner's Rule
- **Action**: Sum damage from assembly, repairs, burn-in and service per failure site, including barrel and knee.
- **Limit / Target** (rule of thumb): Require n1/N1 + n2/N2 + … < C. Divide each exposure count n by life N under that cycle. Tests give C = 0.7 to 2.2. Conservative default 0.7.
- **Conditions**: Use site-specific N from matching coupons or a model of this hole, laminate and plating. The resin averages in PTH-07 alone cannot establish site life.
- **Exceptions / Trade-offs**:
  - The site that suffers most in assembly need not fail first in service, see the example.
  - Heavy assembly can still leave enough for mild service. One worst-case estimate after 18 cycles at 245°C was 3500 cycles, over 9 years at one per day. It used the most favorable of several methods, so do not reuse it.
- **How to Check**: Tabulate each exposure. Example with C = 1, 13.5 mil (0.34 mm) drill, 1.0 to 1.5 mil (25 to 38 µm) copper, FR-4 and 15% copper ductility. For seven assembly cycles to 232°C and n power cycles to 93°C check 7/17 + n/19,400 < 1 at the barrel and 7/27 + n/8,780 < 1 at the knee. Use unrounded fractions. Remaining cycles below approximate the boundary.

| Site | N at 232°C (mean) | Used by 7 cycles | N at 93°C | Left for service |
| :--- | :--- | :--- | :--- | :--- |
| Barrel | 17 | 41% | 19,400 | about 11,400 cycles |
| Knee | 27 | 26% | 8,780 | about 6,500 cycles, fails first |
| Inner-layer joint | 66 | 11% | 30,000 | about 26,800 cycles |

One more assembly cycle costs about 1,140 service cycles at the barrel and 325 at the knee.

<!-- rule: PTH-15 -->
### Fatigue Model for the Barrel
- **Action**: Compare designs by calculating barrel stress and strain, correcting strain (PTH-16) and solving iteratively. For absolute life use tests or test-validated finite element analysis.
- **Limit / Target** (physical limit, semi-empirical): Nf^(−0.6) × Df^0.75 + 0.9 × (Su/E) × [exp(Df) / 0.36]^x = Δε_eff, with x = 0.1785 × log10(10^5 / Nf).
- **Conditions**: Nf = mean cycles to failure, Df = fatigue ductility, Su = tensile strength, E = elastic modulus of the copper, Δε_eff = corrected strain range per cycle. Usual copper values: Su = 40,000 psi (276 MPa), yield Sy = 25,000 psi (172 MPa), E = 12 × 10^6 psi (83 GPa), Df = 0.30. The model assumes infinitely stiff outer pads, no inner pads at the hole and copper properties constant over time and temperature.
- **Exceptions / Trade-offs**:
  - Nf describes mean barrel life per hole. First failures among many holes generally occur earlier.
  - The shorter Coffin-Manson form, Nf ∝ 0.5 × (εf / Δε)^m with m near 2 and εf ≈ 0.3 for plated copper, fits only low cycle counts and clearly underestimates service life.
  - No simple model covers dissolved copper, uneven plating, misregistration, lot-to-lot scatter or defects at the knee. Meaningful finite element analysis usually needs at least a two-dimensional nonlinear model.
- **How to Check**: Calculation. Strain comes first, with α = CTE (for the board in z), ΔT = cycle range, A = area, index Cu = copper, R = resin:

- Areas: A_Cu = π/4 × [d² − (d − 2t)²] and A_R = π/4 × (D² − d²), with d = drill, t = wall thickness, D = diameter of board around the hole that acts on it. No source defines D, so compare designs only with the same assumption.
- Below yield: g = E_Cu × A_Cu / (E_R × A_R); Δε = (α_R − α_Cu) × ΔT / (1 + g); σ = E_Cu × Δε.
- If σ is above Sy, use the plastic modulus of the copper, E' = (Su − Sy) / (Df − Sy/E_Cu), about 50,000 psi (350 MPa) with the values above: g' = E' × A_Cu / (E_R × A_R); Δε = [(α_R − α_Cu) × ΔT × E' − g' × Sy × (1 − E'/E_Cu)] / [(1 + g') × E'].

Fatigue equation solved with the copper values above:

| Δε_eff (%) | 3.2 | 1.9 | 1.1 | 0.76 | 0.54 | 0.34 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Mean cycles Nf | 100 | 300 | 1,000 | 3,000 | 10,000 | 100,000 |

<!-- rule: PTH-16 -->
### Quality Factor and Strain Peak in the Model
- **Action**: Correct strain for plating quality and concentration before solving for life. Assume marginal quality, at best good, pending evidence.
- **Limit / Target** (rule of thumb): Δε_eff = Kd × Δε × (10 / KQ). KQ = plating quality: extraordinary 10, superior 8.7, good 6.7, marginal 4.8, poor 3.5. Kd = strain concentration: 1.6 in one place, 2.5 in the published life table (PTH-17). Conservative default: 2.5.
- **Conditions**: Voids, cracks and folds concentrate strain. Halving KQ doubles effective strain. Reducing KQ from 10 to 5 cuts predicted life by factors of about 4.1 to 6.6 in the first three rows of PTH-17. At 0 to 100°C the factors are 6.3 for the weak hole and 16.6 for the strong hole.
- **Exceptions / Trade-offs**: The life table calls 10 "superior" and 5 "marginal". Go by the number.
- **How to Check**: Document KQ and Kd sources. To infer KQ from IST or HATS use mean cycles to barrel failure across equivalent holes. A multi-hole coupon's first failure is a minimum. Averaging such minima does not give mean hole life. The published examples below specify neither sampling unit nor conversion. Without a validated mapping leave calibration from first failures unverified.

| Hole diameter | Copper | Board | z CTE (ppm/°C) | Cycle | Reported mean cycles to first failure | KQ |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 0.25 mm (10 mil) | 20 µm (0.8 mil) | 2.28 mm (90 mil) | 70 | −35 to 125°C | 300 | 6 |
| 0.33 mm (13 mil) | 32 µm (1.3 mil) | 2.28 mm (90 mil) | 83 | −65 to 125°C | 371 | 8 |
| 0.35 mm (14 mil) | 25 µm (1.0 mil) | 1.5 mm (59 mil) | 63 | −55 to 125°C | 925 | 7.5 |
| 0.30 mm (12 mil) | 30 µm (1.2 mil) | 1.5 mm (59 mil) | 50 | −55 to 125°C | 2190 | 7.2 |
| 0.34 mm (13 mil) | 25 µm (1.0 mil) | 2.36 mm (93 mil) | - | −40 to 125°C | 750 | 9 |

<!-- rule: PTH-17 -->
### Predicted Life of a Weak and a Strong Hole
- **Action**: For a first idea of life, place your hole between the two designs in the table. Order an estimate or test if the needed cycles come near those of the weak hole.
- **Limit / Target** (calculated with the model of PTH-15, Kd = 2.5, mean life): Weak hole: 10 mil (0.25 mm) hole, 0.75 mil (19 µm) copper, 90 mil (2.3 mm) board. Strong hole: 20 mil (0.51 mm), 1.25 mil (32 µm), 30 mil (0.76 mm).
- **Conditions**: Predictions, not test results. The designs differ in three things, so the table does not show which matters most.
- **Exceptions / Trade-offs**: The largest numbers only say that barrel fatigue is no concern there.
- **How to Check**: For screening use the nearest ΔT row per exposure and KQ = 5 unless better quality is proven. Check combined damage per PTH-14.

| Cycle | Weak, KQ 5 | Weak, KQ 10 | Strong, KQ 5 | Strong, KQ 10 |
| :--- | :--- | :--- | :--- | :--- |
| 25 to 260°C shock | 74 | 307 | 144 | 667 |
| −65 to 125°C | 114 | 506 | 284 | 1,530 |
| −35 to 125°C | 161 | 763 | 533 | 3,510 |
| 0 to 100°C | 463 | 2,900 | 2,850 | 47,300 |
| −40 to 80°C | 302 | 1,660 | 1,690 | 19,600 |
| −40 to 40°C | 811 | 6,340 | 5,980 | 184,000 |
| 20 to 80°C | 1,830 | 22,200 | 19,100 | 1,660,000 |
| 20 to 40°C | 230,000 | 9.1 × 10^7 | 6.6 × 10^7 | 5.5 × 10^10 |

<!-- rule: PTH-18 -->
### Scaling Test Cycles to the Field
- **Action**: Scale hole life from test to field with the inverse power law. Use only tests whose peak stays below the laminate Tg, as the field does. Do not use Arrhenius or Eyring models for barrel fatigue.
- **Limit / Target** (physical limit; the exponent is a measured example): L = 1 / (K × V^n), a straight line on log-log axes. L = life, V = temperature range or stress, K and n = fitted constants. Acceleration factor = (ΔT_test / ΔT_field)^n. One set of barrel crack data gives n ≈ 4.8, see the table.
- **Conditions**: Above Tg the laminate behaves as another material. In one board its CTE rose from 28.9 to 128.7 ppm/°C, and its stiffness fell from 18,000 to 2,500 MPa. Cycles from room temperature gave about 80 to 18 at 215 to 275°C peak, against roughly 600 to 4,000 at 150°C and 4,000 to 12,000 at 120°C (read from a chart).
- **Exceptions / Trade-offs**: Where you place the bend between the two trends strongly changes the estimate for a cool field. At 275°C some inner joints of large holes failed too, another failure mode. Fit n for your own board, because it depends on laminate and copper. Do not transfer it to solder joints: [reliability-and-dfr.md](./reliability-and-dfr.md).
- **How to Check**: The report shows at least two test ranges, all peaks below the Tg measured on the board, and the same failure mode in each. Recalculate the factor from ΔT and n.

| Test cycle | 10 percent failed after | Factor to a field cycle of −40 to 40°C |
| :--- | :--- | :--- |
| −55 to 125°C (ΔT 180°C) | 606 cycles | 49 |
| −35 to 125°C (ΔT 160°C) | 1065 cycles | 28 |

<!-- rule: PTH-19 -->
### Coupons That Match the Design
- **Action**: Put hole reliability coupons on the production panel or a test board. Give them the smallest drill, the board thickness, the tightest hole pitch, the pad stack and the finish of the product. Test some as made, some after assembly simulation.
- **Limit / Target** (rule of thumb): Failure is usually a resistance rise of more than 10 percent. Published IST coupons compare 1.0 mm (39 mil) and 0.8 mm (31 mil) pitch.
- **Conditions**: Each test method needs its own coupon, see the table. An oven can also cycle real boards. These are coupons for life tests. The one for the acceptance microsection is separate: if non-functional pads are removed, its holes have pads on all layers, see [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md) (QLT-12).
- **How to Check**: Compare the coupon drawing with drill table and stackup. The test plan names the method, the preconditioning and the number of coupons for each state.

| Coupon | Content |
| :--- | :--- |
| Daisy chain for oven cycling | For example three sets of 1000 holes in series, with different annular rings |
| IST | Hundreds of holes and microvias; one circuit heats by current, a second one senses |
| HATS | Four daisy-chain nets; up to 36 coupons in the chamber |
| PCQR² panel | Compares processes and fabs, not your design |

<!-- rule: PTH-20 -->
### Which Test Answers Which Question
- **Action**: Choose the test from the table, and give method, temperatures, count and failure criterion in the order.
- **Limit / Target** (standard value; confirm against the current IPC-TM-650 and IPC-6012): See the table.
- **Conditions**: During cycling, monitor resistance continuously to detect intermittent opens. Many cracks open only at the hot end.
- **Exceptions / Trade-offs**:
  - Solder float and reflow find different faults. Repeated float at 288°C was mostly the harder test, but hole wall separation appeared more after reflow at 260°C. Use both to qualify a lead-free board: [reliability-and-dfr.md](./reliability-and-dfr.md).
  - IST and air-to-air cycling correlated closely when both peaks exceeded Tg measured by DMA storage modulus. Despite reported use for field estimates, default to design ranking only because the trend changes at Tg (PTH-18, PTH-21).
  - For a lead-free float 260°C or more is named, for tin-lead 288°C, without a reason. Conservative default: 288°C for both.
- **How to Check**: Every question in the test plan has a row of the table. The report names method number and resistance limit.

| Question | Test | Typical conditions |
| :--- | :--- | :--- |
| Does the hole survive one wave or solder-pot step? | Solder float, then cross-section (IPC-TM-650; earlier MIL-P-55110) | Bake at 120 to 150°C, flux, 10 s on solder at 288°C |
| Are there places of high stress in the design? | Thermal shock (IPC-TM-650 method 2.6.7.2) | −65 to 125°C, transfer under 2 min. Fails if stabilized hot-side resistance differs by more than 10 percent between cycles 1 and 100. High-reliability boards sometimes get thousands of cycles |
| How many cycles, with statistics? | IST (IPC-TM-650 method 2.6.26) | 23 to 150°C, 3 min heating, 2 min cooling, after 6 × 260°C reflow; 3000 cycles, robust materials 6000 |
| How do holes last in air-to-air cycling? | Oven or HATS | Oven example −40 to 135°C, 10 min dwell and ramp, same preconditioning |

<!-- rule: PTH-21 -->
### Compare Cycle Counts Only Within One Test
- **Action**: Specify both temperature endpoints. Compare raw counts only for matching method, range, preconditioning and failure limit.
- **Limit / Target** (measured example): First table gives fractions failed for dense unfilled holes of unspecified size.
- **Conditions**: Accelerated methods suggest similar improvements but different counts. HATS and oven agreed fairly well at −40 to 145°C. Long field life remains hard to verify.
- **Exceptions / Trade-offs**: For IST versus air-to-air only, method and range may differ when comparing design rankings under PTH-20. Compare the order obtained within each method. Do not pool counts or predict field life from the comparison. Small samples scatter. Ten preconditioning cycles once gave similar life to six.
- **How to Check**: Match preconditioning and failure limit throughout. Verify identical methods and endpoints or document both peaks above DMA Tg for the ranking exception. Oven ranges also include −40 to 145°C and HATS −55 to 150 or 160°C.

| Cycle | 100 cycles | 200 | 500 | 1000 |
| :--- | :--- | :--- | :--- | :--- |
| −55 to 125°C | 1% | 3% | 24% | 59% |
| −65 to 150°C | - | 10% | 82% | 100% |

| Test | Range | Time per cycle | Cycles per day |
| :--- | :--- | :--- | :--- |
| Oven | −50 to 125°C | 60 min | 24 |
| IST, holes | Room temperature to 150°C | 5 min | 288 |
| IST, microvias | Room temperature to 190°C | 5 min | 288 |
| HATS | −40 to 145°C | 9.6 min | 150 |

<!-- rule: PTH-22 -->
### Qualify Filled Vias on a Preproduction Build
- **Action**: Before volume production, qualify each filled-via structure on preproduction boards against the end product's environment. Consider thermal shock on bare boards as lot acceptance, above all for lead-free assembly.
- **Conditions**: Failures range from opens at first assembly to late failures in the field. Standard coupon analysis hardly finds weak spots, and stress screening after assembly may be too mild.
- **Exceptions / Trade-offs**: How the fab processes the panel counts more than the type of fill. Most reported failures relate to planarization. Fill, wrap and cap: [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md).
- **How to Check**: A qualification report exists for this fab, fill, drill, thickness and laminate, with cycles in the product's range after assembly simulation. The order says whether each lot gets thermal shock.

<!-- rule: PTH-23 -->
### Microvia Failure Sites and How to See Them
- **Action**: When an HDI board has intermittent opens, look first at the bottom of the microvia, where its plating meets the target pad. Build daisy chains of your microvias into the coupon.
- **Limit / Target** (rule of thumb, most frequent first): 1. Separation between microvia base and target pad. 2. Barrel crack, near the base. 3. Corner crack at the capture pad. Occasionally: pull-out, a crack around the base through the target pad.
- **Conditions**: The cause is the same expansion mismatch as in through holes, but weaker. A single microvia is usually the most robust connection in the board. Check both the vertical connection and the insulation between nets.
- **Exceptions / Trade-offs**: X-ray shows whether a microvia is filled, and little else. Optical microscopy judges its condition better; only electron microscopy of a section shows how it failed. Voids in filled microvias are judged by shape: [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md).
- **How to Check**: The coupon has a daisy chain for each microvia type, stacks included, read during the cycles. Failure reports show a section through the via base.

<!-- rule: PTH-24 -->
### Microvia Diameter and Wall Copper
- **Action**: Do not make microvias smaller than routing needs, and stay above 50 µm (2 mil) where the board sees severe cycling. Ask for thicker wall copper before you accept a smaller hole.
- **Limit / Target** (measured and modeled examples, partly read from a chart): Between −65 and 150°C, 50 µm (2 mil) microvias failed after 100 cycles, while larger ones up to 100 µm (4 mil) did not. In a model with 70 µm (2.8 mil) dielectric, the strain at 50 µm was about 1.5 to 1.9 times that at 100 µm. With 20 µm (0.8 mil) of wall copper almost no plastic strain is left.
- **Conditions**: Small microvias also have more manufacturing defects. Those that conduct before the test can survive 1000 cycles between −55 and 125°C. For 100 µm the predicted life was 2607 cycles, but the test stopped at 1000 and does not prove it.
- **Exceptions / Trade-offs**:
  - One chart shows more strain in the thicker wall. Its text and the through-hole data (PTH-09) say the opposite, so its labels are probably swapped.
  - A 3 mil (76 µm) microvia is also shown failed after the same 100 cycles: ask for test data at that size too.
  - The pitch of microvias had no clear effect on fatigue.
  - For fatigue, a microvia close to a plated hole is no added risk by itself. In thermal shock from −55 to 125°C most failures were 1 mm (40 mil) from the hole and few at 125 µm (5 mil), the first after 1100 cycles. This is no spacing rule. Distance against filaments: [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md); by voltage: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
  - Sizes by category: [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md). Hole copper by class: [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md). It has no separate value for microvias, so agree on one with the fab.
- **How to Check**: List microvias by diameter at the target pad. None is 50 µm or less on a product with severe cycling. The section report gives the thinnest wall copper.

<!-- rule: PTH-25 -->
### Stagger Microvias, or Keep Stacks Short
- **Action**: Stagger microvias where life matters. If you must stack, use as few as possible and set the stack beside a resin-filled buried hole, not on top of it.
- **Limit / Target** (measured and modeled examples): In one test stacks were about 100 times less robust than staggered microvias; conditions unknown. The table shows the modeled stress at the weakest point from −40 to 150°C.
- **Conditions**: The peak is always at the corner of the lowest microvia, where it joins the filled hole. The first added vias raise it most. In stacks of three or more the pads turn upward instead of downward, a different load.
- **Exceptions / Trade-offs**: Moving a stack beside the buried hole cut the stress in a model from 37 to 30 kgf/mm² (363 to 294 MPa). No offset distance is given. Stacks, above all copper-filled ones, tend to corner cracks and need a mature process. Default choice and exceptions: [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md).
- **How to Check**: Overlay all microvia and buried via layers. Where they overlap, note the stack height. Each height has cycling data from this fab after preconditioning (PTH-29), and no stack stands on a buried hole without such data for that structure.

| Microvias in the stack | Stress, kgf/mm² (MPa) | Strain (%) | Stress against a single one |
| :--- | :--- | :--- | :--- |
| 1 | 29.7 (292) | 0.33 | - |
| 2 | 33.3 (327) | 0.37 | +12% |
| 3 | 35.6 (349) | 0.40 | +20% |
| 4 | 36.9 (362) | 0.42 | +24% |
| 5 | 37.2 (365) | 0.42 | +25% |

<!-- rule: PTH-26 -->
### Effect of Fill on Microvia Life
- **Action**: For the life of the via alone, leave surface microvias open and let buried ones fill with prepreg resin. Order copper or a separate fill material only where a pad, a stack or heat needs it.
- **Limit / Target** (rule of thumb, best first): 1. Surface microvia without fill. 2. Buried microvia filled by lamination resin. 3. Microvias with a separate fill material, and copper-filled ones.
- **Conditions**: Copper-filled microvias tend to corner cracks. A cap on a single microvia neither helps nor harms if the process is sound.
- **Exceptions / Trade-offs**: The solder joint wants the opposite. Copper-filled microvias in pads leave almost no solder voids, open ones leave many. Small open microvias also reduce voids but live shorter (PTH-24). Which side decides: [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md). The study calls copper fill new; ask for current data.
- **How to Check**: Each filled microvia type has a written reason. Copper-filled types on products with severe cycling have test results under PTH-28 and PTH-29.

<!-- rule: PTH-27 -->
### Dielectric and Via Process for Severe Shock
- **Action**: For severe thermal shock prefer microvias made by UV/YAG laser in glass-reinforced dielectric. For glass-free dielectric ask for shock data, and for any laser via in glass ask how the glass ends are cleaned.
- **Limit / Target** (measured example): Liquid-to-liquid shock from −55 to 125°C, 10 s transfer, see the table. Cycle counts are given only for the first row.
- **Conditions**: One study. Comparison of processes and dielectrics: [hdi-build-up-materials-and-via-formation.md](./hdi-build-up-materials-and-via-formation.md).
- **How to Check**: The stackup names the build-up dielectric and the via process. For a glass-free film under severe shock, the fab has shown a result for it. Sections show no glass fibers inside the plating.

| Via made by | Dielectric | Result |
| :--- | :--- | :--- |
| YAG laser | Glass-reinforced | No failure in 2000 cycles |
| YAG laser | Without glass | Crack at the joint of via and pad |
| YAG and CO2 laser | Glass-reinforced | Glass fibers badly cleaned, crack through the via |
| Photo process | Without glass | Crack at the joint of via and pad |

<!-- rule: PTH-28 -->
### Test Microvias to 190°C in IST
- **Action**: After assembly simulation (PTH-29), cycle lead-free microvia coupons in IST from room temperature to 190°C. A 150°C screen is inadequate. Do not use cycling peaks of 210°C or higher.
- **Limit / Target** (rule of thumb from measured data): Marginal vias averaged under 500 cycles at 190°C. Phenolic FR-4 passed 1000 after 5 × 230°C. Agree a pass count above 500 with the fab.
- **Conditions**: 190°C exceeds tested resin Tg to expose weak joints by expansion.
- **Exceptions / Trade-offs**: Do not scale screening cycles to service (PTH-18). Cycle below Tg for life tests per [laminate-selection.md](./laminate-selection.md). Cycling at ≥210°C can induce artificial knee cracks, barrel cracks and delamination.
- **How to Check**: Report preconditioning and microvia circuit cycling peak separately. At a 10% resistance rise record failure cycle and section the site. For a pass report completed cycles, agreed target met and no threshold crossing. Mark the failure site inapplicable. Stopping early without failure leaves the target unverified.

| IST cycling peak | Mean cycles of marginal microvias after 5 × 230°C |
| :--- | :--- |
| 150°C | 1000 |
| 170°C | 789 |
| 190°C | 464 |
| 210°C | 76 |
| 220°C | 44 |

<!-- rule: PTH-29 -->
### Precondition Microvias at the Real Peak
- **Action**: Before IST simulate all assembly and repair heats at actual lead-free peaks (PTH-13). Preconditioning at 260°C is appropriate for 260°C soldering. The cycling limit applies only afterward.
- **Limit / Target** (measured example): Coupons that achieved 788 cycles at 150°C reached a mean of 443 cycles after 6 × 230°C preconditioning and only 4 cycles after 6 × 260°C preconditioning.
- **Conditions**: The source does not establish identical cycling conditions for all three results. Keep this comparison separate from the temperature sweep in PTH-28.
- **How to Check**: Verify preconditioning meets or exceeds planned peaks and counts, including repairs. A 230°C exposure cannot represent 260°C.

## Common Pitfalls, Myths & Trade-offs

<!-- rule: PTH-30 -->
### Myth: A Slightly Larger Via Always Lasts Longer
- **Action**: Do not enlarge vias within 8 to 14 mil (0.20 to 0.36 mm) and expect clearly longer life. If the hole is the limit, go to a finished hole of about 18 mil (0.46 mm) or more, or change thickness, laminate or plating.
- **Limit / Target** (measured examples, partly read from charts): See the tables.
- **Conditions**: Laminate, board and cycle differ between the studies. The higher the laminate Tg, the more a larger hole pays; at Tg 94°C it brought almost nothing (second table).
- **Exceptions / Trade-offs**:
  - Default without test data: treat holes under 14 mil in thick boards as weak, although two data sets show little effect.
  - One author finds holes down to 4.5 mil (114 µm) robust, but on a 0.5 mm (20 mil) grid the laminate between them tends to craze: [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md).
  - Larger holes are more prone to ILS (PTH-01).
  - A larger drill brings the hole walls closer. Between holes at different DC potentials check the distance: [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md) (CAF-02).
- **How to Check**: A via enlarged for life has a finished hole of about 18 mil or more, or test data for both sizes in the same board. The wall distance was checked again.

| Study | Result |
| :--- | :--- |
| 96 mil board, 0 to 100°C | 10 to 16 mil holes wore out, above 18 mil none failed in 6000 cycles (PTH-03) |
| IST, room temperature to 150°C | Drill under 350 µm (14 mil): 400 cycles. 350 to 650 µm (14 to 26 mil): 800. 650 to 1000 µm (26 to 39 mil): 870 |
| HATS, −55 to 145°C | 8, 10, 12, 14 mil: fitted 63 percent life 759, 781, 803, 827 cycles; no clear trend. About half or more of the samples still held near 1000 cycles, where the test seems to end |
| Model, 8 to 12 mil | No significant change: about 450 cycles at 160°C peak, 125 at 192°C, 48 at 209°C, 8 at 260°C |

Mean cycles in a 2.5 mm (0.10 in) board with 30 µm (1.2 mil) copper, 2 h cycle from −62°C to probably 125°C:

| Laminate Tg | 14 mil (0.36 mm) hole | 20 mil (0.51 mm) | 30 mil (0.76 mm) | 40 mil (1.02 mm) |
| :--- | :--- | :--- | :--- | :--- |
| 152°C | 330 | 620 | 1700 | 5000 |
| 116°C | 180 | 250 | 470 | 850 |
| 94°C | 135 | 140 | 145 | 155 |

<!-- rule: PTH-31 -->
### Trade-Off: Dense Holes Spare the Barrel and Hurt the Laminate
- **Action**: Do not tighten the hole pitch to gain barrel life. On lead-free boards, above all thick ones, keep via fields at 1 mm (39 mil) pitch or more where you can, and test the laminate at the real pitch if you cannot.
- **Limit / Target** (measured example): Through-hole vias at 0.8 mm (31 mil) pitch are considerably more prone to internal damage in lead-free reflow than at 1 mm or more. The worst case is severe delamination. One tested board had 20 layers, 2.92 mm (0.115 in) and 11.5:1.
- **Conditions**: Closer holes leave less material to spread the stress from the copper and from vapor. In a model the barrel does gain: about 492 cycles at a pitch of 2 hole diameters, 356 at 5, 321 at 8 and 307 at 10 (read from a chart). A second model shows the same trend. Neither covers laminate damage or filaments.
- **Exceptions / Trade-offs**: The finding weighs most on thick boards like the one tested. Pitch limits: [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md). Filaments between holes: [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md).
- **How to Check**: List the via fields below 1 mm pitch. On a thick lead-free board each has a coupon of the same pitch, sectioned after the planned reflow count, because the damage is invisible from outside.

<!-- rule: PTH-32 -->
### Disputed: Positive, Flush or Negative Etchback
- **Action**: Do not specify positive etchback from habit. Require a hole wall free of resin smear, and let the fab choose between flush and positive by its thermal shock data on your laminate.
- **Conditions**: Positive: laminate is removed, inner copper projects into the hole, and the plating grips it on three sides. Flush: copper is level with the wall. Negative: the plated copper projects into the laminate.
- **Exceptions / Trade-offs**:
  - For positive: the three-sided grip prevents cracks at the joint in thermal shock. One review calls flush "the most dangerous case", because the bond line lies at the point of highest stress, and says negative may also give good results.
  - Against: another author ranks flush first, negative close behind and positive last, because the inner foil tends to crack. Others also call flush the most reliable. The effect is not fully studied.
  - Negative etchback is not allowed where positive is required, and should otherwise be minimal or absent.
  - Whatever the choice, smear or a poor clean gives a weak joint. Limits for depth and smear: [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md).
- **How to Check**: Any etchback on the drawing has a reason or a customer standard behind it. The fab shows sections after thermal stress with no smear, no separation at the inner layers and at most minimal negative etchback.

<!-- rule: PTH-33 -->
### Disputed: Solder-Filled Holes
- **Action**: Do not take credit for solder in the hole when you estimate life. Where holes are filled with solder, let the solder form a dome over the copper ring.
- **Limit / Target** (measured examples, partly read from a chart): See the table.
- **Conditions**: Cracks begin in the solder at the rim and run into the hole corner. With a dome over the ring, neither solder nor copper cracked.
- **Exceptions / Trade-offs**: The favorable study is a test, the neutral one a model without manufacturing flaws, the third looked at resistance and corner cracks. Default: treat the hole as unfilled, or prove the filled hole by test.
- **How to Check**: The life estimate uses unfilled holes. Sections of wave-soldered holes show solder over the whole ring.

| Source | Result with solder in the hole |
| :--- | :--- |
| Test, −55 to 125°C and −65 to 150°C | No failure in 1000 cycles; unfilled holes failed (PTH-21). Its analysis expects 20 to 70 percent less barrel stress |
| Stress model | No significant effect on the barrel, with or without voids |
| Test, −65 to 125°C, FR-4 | Resistance rose by 1, 2.7 and 4 percent after 500, 750 and 1000 cycles; without solder only by 0.7 percent, at 1000 |
| Same study, 500 cycles | Corner cracks at −40 to 125°C, −65 to 125°C and, all the way through, at −65 to 150°C |

<!-- rule: PTH-34 -->
### Myth: The Right Hole Fill Protects the Barrel
- **Action**: Do not use a fill material to rescue a weak barrel. Lower the z expansion of the laminate, and change plating thickness or hole size. If it is filled anyway, prefer a fill with low CTE and low modulus.
- **Limit / Target** (modeled example, read from a chart): Wall stress nearly doubled as the CTE of the fill rose from 40 to 400 ppm/°C (about 109,000 to 213,000 psi, 750 to 1,470 MPa). Use only the ratio: the stress stayed above the yield stress of copper for every fill tried.
- **Conditions**: The best fill has a CTE near that of copper. A stiffer fill also raised the stress.
- **Exceptions / Trade-offs**: One source finds little data that low CTE, high Tg fills help at high operating temperature. Fill types and data: [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md).
- **How to Check**: The hole meets its cycle target without credit for the fill, or the credit rests on a test of this fill, hole and laminate (PTH-22).

## Related Topics

- [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md)
- [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md)
- [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md)
- [hdi-build-up-materials-and-via-formation.md](./hdi-build-up-materials-and-via-formation.md)
- [laminate-selection.md](./laminate-selection.md)
- [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md)
- [reliability-and-dfr.md](./reliability-and-dfr.md)
- [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md)
- [prototype-bring-up-and-rework.md](./prototype-bring-up-and-rework.md)

## Not Covered Here

- A minimum copper thickness at the knee of open holes: agree on it with the fab, and see the current IPC-6012. For filled, plated-over vias see wrap copper, [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md) (VFP-18).
- Required cycles per product class: see [reliability-and-dfr.md](./reliability-and-dfr.md).
- The diameter D of board that acts on a hole (PTH-15): fit it to coupon data.
- The offset between a microvia stack and a buried hole: fab's design rules and test data.

## Quick Review Checklist

- [ ] The review covers barrel, corner and inner-layer joint of the smallest and largest plated hole (PTH-01)
- [ ] The temperature range at the hottest via field is known, its peak compared with Tg (PTH-02)
- [ ] Consider a thinner board. For hole life above 5:1 on finished diameter check matching coupon data (PTH-03)
- [ ] Every copper layer has a purpose (PTH-04)
- [ ] Verify a positive ring after worst-case misregistration on every retained pad. For repeated soldering or repairs on FR-4 maximize outer rings within routing space (PTH-05)
- [ ] The laminate was chosen by the property that fits the limiting load; lead-free boards have life data after preconditioning at the real peak (PTH-06)
- [ ] Screen resin life per matching profile. For mixed exposures use site-specific lives from matching coupons or a model. Plan coupon tests for missing data or uncertain margins (PTH-07, PTH-14)
- [ ] The lowest hole copper reported, mid-depth and knee included, meets the specified minimum (PTH-09)
- [ ] Plated copper: tensile strength above 35,000 psi (240 MPa), elongation above 15 percent (PTH-10)
- [ ] The longest solder contact per hole, repairs included, is limited, and a section after it shows the agreed knee copper (PTH-11)
- [ ] If nickel counts as an advantage, sections and cycling results show it sound (PTH-12)
- [ ] All heat steps from HASL to the last allowed repair are listed with peak and count, by default three per replaced part (PTH-13)
- [ ] At each failure site, including barrel and knee, sum damage fractions for assembly, repairs, burn-in and service. Keep each sum below 0.7 or a test-supported C (PTH-14)
- [ ] Comparative life estimates identify KQ, Kd, strain area and calibration statistic (PTH-15, PTH-16)
- [ ] Field scaling uses only test data with peaks below Tg and one failure mode (PTH-18)
- [ ] Life test coupons match the product in drill, thickness, pitch, pad stack and finish (PTH-19)
- [ ] Order names method, temperatures, count, preconditioning and resistance limit. Check ranking exception separately (PTH-20, PTH-21)
- [ ] Each filled-via structure passed a preproduction qualification (PTH-22)
- [ ] Daisy chains cover every microvia type, stacks included (PTH-23)
- [ ] No microvia is 50 µm (2 mil) or smaller on a product with severe cycling (PTH-24)
- [ ] Microvias are staggered; every remaining stack has a reason and cycling data for its height, and for its place if on a buried hole (PTH-25)
- [ ] Microvias for severe thermal shock are UV/YAG-lasered in glass-reinforced dielectric, without glass fibers inside the plating, or have shock data for this process and dielectric (PTH-27)
- [ ] Simulate planned assembly and repair peaks and counts. Then screen lead-free microvias by IST from room temperature to 190°C, completing the agreed count above 500 cycles without a 10% resistance rise (PTH-28, PTH-29)
- [ ] Vias enlarged for life have a finished hole of about 18 mil (0.46 mm) or more, or test data for both sizes in the same board; the wall distance was rechecked (PTH-30)
- [ ] Via fields below 1 mm pitch on thick lead-free boards were tested and sectioned at that pitch (PTH-31)
- [ ] Positive etchback has a reason or a customer standard behind it; sections show no smear and at most minimal negative etchback (PTH-32)
- [ ] Neither solder nor another fill is credited with hole life without a test of this structure (PTH-33, PTH-34)
