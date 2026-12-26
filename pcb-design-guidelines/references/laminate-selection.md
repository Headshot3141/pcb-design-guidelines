# Laminate Selection

## When to Read This

- You are choosing a laminate grade for a rigid board, or checking a grade the fab proposes.
- The board goes through lead-free assembly, several reflow or rework cycles, or is thick with tight hole pitch.
- You are weighing polyimide, BT, cyanate ester, aramid, halogen-free or low-cost grades against FR-4.
- You must read Tg, Td, T260/T288, expansion, moisture or flammability data on a laminate data sheet.

Where to start:
- New lead-free board: LAM-01, LAM-05, LAM-06, then the table in LAM-09.
- Checking a proposed laminate from its data sheet: LAM-25 (test methods), LAM-09 to LAM-13, LAM-21 (moisture), LAM-23 (flammability), then LAM-27 to LAM-30.
- Extreme heat or an unusual resin: LAM-18, LAM-19.
- Ceramic or flip-chip parts that need a low-expansion board: LAM-15 to LAM-17.

Terms: Tg = glass transition temperature, where the resin softens. Td = decomposition temperature, by default at 5 percent weight loss. T260/T288 = time to delamination at 260°C or 288°C. CTE = coefficient of thermal expansion. Dicy = FR-4 cured with dicyandiamide. Phenolic = FR-4 cured with phenolic novolac, one kind of non-dicy cure.

## Core Rules & Quantitative Guidelines

<!-- rule: LAM-01 -->
### Inputs to Collect Before Choosing a Laminate
- **Action**: Write down the inputs below before naming a material. If nothing essential has changed from a board already in production, keep the laminate that worked. Otherwise choose one whose qualified performance window covers the change.
- **Limit / Target** (rule of thumb): Materials are commonly rated at 245°C and 260°C peak and tested for 3, 5, 6, 8 or up to 10 reflow exposures. The critical range is 240 to 260°C: many materials that are fine at 245°C are not suitable at 260°C, depending on hole pitch and copper weight.
- **Conditions**: Inputs are peak assembly and rework temperature, dwell and ramp rates; number of thermal cycles including allowed reworks; layer count and thickness; copper weights, above all inner copper of 2 oz (68.6 µm, 2.7 mil) or more; hole size, aspect ratio and hole-to-hole pitch; surface finish; operating temperature and environment (humidity, harsh service); electrical needs; service life; cost. Count every HASL step, reflow and wave, and as a default three cycles per replaced part (removal, site cleaning, new part), as in [reliability-and-dfr.md](./reliability-and-dfr.md) (REL-16) and [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md) (PTH-13). Example: two reflows, one wave and one allowed replacement are six cycles.
- **Exceptions / Trade-offs**: Lead-free HASL adds a hot process step, so include its temperature. Common alternatives to HASL usually involve no bake, which spares the laminate but removes a chance to drive out moisture (LAM-21). Profile limits are in [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md).
- **How to Check**: Ask the assembler for the measured peak board temperature and the worst-case number of cycles. "Lead-free compatible" is not an answer. On large or copper-heavy boards ask for a profile across the board. One source puts the board at 265 to 280°C with lead-free solder (usual range in LAM-10: up to 270°C) and 230 to 245°C with tin-lead.

<!-- rule: LAM-02 -->
### How Design Choices Raise Laminate Requirements
- **Action**: Go through the table for each design parameter that differs from a proven board, and raise only the laminate requirement it names.
- **Conditions**: Thick boards of 2.5 mm (98 mil) and more with hole pitch of 0.8 mm (31 mil) and below are the hardest area. Tight pitch matters more as thickness grows.
- **Exceptions / Trade-offs**: High layer counts usually mean thinner, resin-rich dielectrics, so expansion rises at reflow and in cycling. Life effects are in [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md).
- **How to Check**: Compare the new board with the last proven one, row by row. Each row that got harder needs test data or a fab rating.

| Design parameter | Effect on the laminate requirement |
| :--- | :--- |
| Smaller hole pitch | Higher thermal and CAF (conductive anodic filament) resistance |
| More layers | More thickness and resin: higher thermal and hole life requirement |
| Less thickness | Lower thermal and hole life requirement |
| Larger board, or parts with high thermal mass | Higher thermal requirement |
| Office use | Standard IPC requirements |
| Outdoor use (temperature range) | CAF resistance and hole life |
| High maximum use temperature | Thermal reliability and hole life |
| Higher data rate or frequency, smaller loss budget | Lower loss |
| Smaller skew budget | More uniform local dielectric constant |

<!-- rule: LAM-03 -->
### Shortlisting Order: Electrical, Thermal, CAF, Process
- **Action**: Sort candidates by electrical loss class first, then check thermal reliability, then CAF resistance if needed. Then confirm that the fab has a developed process for the material, and bring in the laminate supplier before committing to a lead-free material.
- **Conditions**: Judge laminate price together with the processing cost it causes. Loss classes and values are in [high-speed-materials-and-loss.md](./high-speed-materials-and-loss.md), CAF rankings in [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md).
- **Exceptions / Trade-offs**: Recently introduced low-loss or halogen-free materials have less service history and can be more sensitive to process and design variation. Rely on test data from the fab or groups such as HDPUG and iNEMI, not on general recommendations. Experience with standard FR-4 does not carry over to non-dicy or halogen-free laminates.
- **How to Check**: Ask the fab whether it runs this exact laminate in production, and at what layer count, thickness and hole pitch.

<!-- rule: LAM-04 -->
### Default Material: Woven-Glass FR-4
- **Action**: Start from woven-glass FR-4. Move to other resins or reinforcements only for a stated thermal, expansion or electrical need, or to a low-cost grade on a simple board (LAM-20).
- **Limit / Target** (rule of thumb): Relative prices of a 0.15 mm (6 mil) core are in the first table. The Tg values are inferred from the product names.
- **Conditions**: Multilayer logic boards need the X-Y stability of woven glass, at any data rate. Laminate is the largest material cost, set by material type, board size and layer count.
- **Exceptions / Trade-offs**: Laminates without woven glass suit microwave boards and selected low-loss layers. Woven Gore-Tex is stable with a slightly lower dielectric constant, but costs far more than it gains. Paper phenolic may miss the electrical and thermal needs (LAM-20).
- **How to Check**: The material note names a woven-glass epoxy, or the design file records why not.

| FR-4 type, relative price | Tg 140°C | Tg 150°C | Tg 170°C | Tg 180 to 185°C |
| :--- | :--- | :--- | :--- | :--- |
| Dicy | 1.00 to 1.03 | 1.01 | 1.02 | - |
| Non-dicy | - | 1.03 | 1.07 | 1.105 |
| Halogen-free | - | 1.11 | 1.32 | 1.40 |

Product names from 2002-2003 as a guide to class. Confirm availability, and take the reinforcement of a product from its data sheet, not from this list:

| Class | Products |
| :--- | :--- |
| High-Tg FR-4 | Isola FR 406 |
| Getek equivalent | Isola FR 408 |
| High performance | Nelco 4000-13 |
| Low loss | Nelco 4000-13SI, Isola IS620, Nelco 6000 (very difficult to process) |
| Plane capacitor core | ZBC |
| Microwave; listed then as without woven glass | Rogers RO 4350, Arlon CLTE, Teflon cores |
| Selected low-loss layers; listed then as without woven glass | Speed board |

<!-- rule: LAM-05 -->
### Choosing the FR-4 Tg Class
- **Action**: Use a 130 to 140°C Tg grade only for simple boards. As a default, go to 170°C Tg or more if any condition below applies. Choose the cure by LAM-06.
- **Limit / Target** (standard values): See the table.
- **Conditions** (rules of thumb): High Tg when the board is thicker than the standard 62 mil (1.57 mm, sold as 1.6 mm), when a multilayer has SMT and through-hole parts on both sides, or when layer count is high. Low Tg can suit 62 mil and thinner boards with few heat cycles, for example single-sided boards. Count 62 to 64 mil as the same standard board: [stackup-and-materials.md](./stackup-and-materials.md) (STK-18).
- **Exceptions / Trade-offs**: These thresholds say nothing about cure chemistry. A phenolic 150°C grade can replace high Tg on boards of intermediate complexity, because its expansion is about the same as a standard high-Tg grade. High-Tg resin is harder and more brittle: drilling and lamination cost more, see [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md).
- **How to Check**: Check thickness, layer count and assembled sides. If a condition applies, the material note asks for Tg ≥170°C or the intermediate phenolic exception above. The class has no single stated test method. Match the drawing or laminate specification method (LAM-25). Without one leave the comparison unverified. Ask how the fab separates similar grades to prevent via failures from low-Tg substitutions.

| Class | Usual Tg | Range of commercial epoxies |
| :--- | :--- | :--- |
| Difunctional epoxy alone | below 120°C | - |
| Standard FR-4 | 130 to 140°C | 125 to 145°C |
| Middle Tg | about 150°C | 150 to 165°C |
| High Tg | 170 to 180°C | above 170°C |
| Some epoxies and blends | above 190°C | - |

<!-- rule: LAM-06 -->
### FR-4 Class by Lead-Free Peak Temperature
- **Action**: Choose by complexity and peak. Default to phenolic or another non-dicy cure at ≥240°C, including the unlisted interval 245°C < peak < 250°C. Do not interpolate exceptions.
- **Limit / Target** (rule of thumb): Default dicy peak <240°C. Typical lead-free starting note for complex boards, subject to LAM-25 and LAM-29, is Tg ≥170°C and Td ≥330°C.
- **Conditions**: "Limited" in the table means limited thickness, complexity, reliability requirement and number of thermal cycles. Large copper-heavy boards with massive parts can be difficult to hold below 240°C, so measure the temperature across the board.
- **Exceptions / Trade-offs**:
  - One board type with Tg near 145°C delaminated at 260°C but survived three cycles between −100 and 245°C, so test middle-Tg material at the real peak.
  - Accept a dicy exception only with passing board tests at the actual peak and cycle count (LAM-29). At ≥240°C consider dicy 140°C Tg only in the two inclusive bands below, subject to the listed restrictions. In lead-free assembly consider high-Tg dicy only for a very simple board at ≤245°C.
  - At matched resin content and test method, the phenolic FR-4 examples showed higher dielectric loss than dicy FR-4 at 2 and 5 GHz. If loss matters, compare actual grades at the design frequency, including non-dicy, non-phenolic grades per [high-speed-materials-and-loss.md](./high-speed-materials-and-loss.md).
  - Phenolic laminates are also more brittle than dicy-cured FR-4. If a board with BGAs will be bent, dropped or shaken, check pad cratering: [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md) (SJT-29). This is no reason to go back to dicy at or above 240°C.
- **How to Check**: Verify exact grade, cure, profile and exception evidence. Evaluate other cures per LAM-10 and LAM-29.

| FR-4 class | 240-245°C peak | 250-260°C peak |
| :--- | :--- | :--- |
| Dicy, Tg 140°C | Consider for limited boards | Generally avoid. Consider only for limited, low-technology boards with few cycles |
| Dicy, high Tg | Generally not recommended. Storage in an uncontrolled environment can cause later failures even if first results are good | Not recommended |
| Phenolic, middle Tg | Broad range of applications | Broad range; consider higher Tg for thicker, more complex boards |
| Phenolic, high Tg | Broadest range; use when long-term reliability is critical | Same |

<!-- rule: LAM-07 -->
### Cure Chemistry Effect Over Repeated Reflow
- **Action**: Judge FR-4 by cure chemistry and Td before Tg when the board sees several 260°C cycles. Do not count on the data sheet Tg or stiffness of dicy-cured FR-4 after such cycles. The high-Tg dicy type loses stiffness even at 235°C.
- **Limit / Target** (measured examples, mostly read from charts): See the tables. At 235°C peaks all four products lost about 1 percent weight or less over 9 cycles, and no material changed Tg significantly over 10 cycles.
- **Conditions**: Survival was tested on a 10-layer, 93 mil (2.36 mm) board deliberately designed to fail, with 1.5 min dwell at peak. Expansion is from 50 to 260°C at 40 percent resin.
- **Exceptions / Trade-offs**: A non-dicy cure is not immune: the 140°C non-dicy grade lost about 10°C of Tg and 19 percent of modulus at 260°C.
- **How to Check**: Count the soldering cycles as in LAM-01, at their real peaks. Ask the supplier for Tg and weight loss after the same number of cycles.

| Property | Dicy 140 | Dicy high-Tg | Phenolic middle-Tg | Improved (phenolic) high-Tg |
| :--- | :--- | :--- | :--- | :--- |
| Tg / Td (°C) | 140 / 320 | 175 / 310 | 150 / 335 | 175 / 335 |
| Total z expansion (%) | 4.2 | 3.5 | 3.4 | 2.8 |
| Weight loss, 3 cycles at 260°C | under 1% | about 2.5% | about 0% | about 0% |
| Weight loss, 6 cycles at 260°C | about 2.5% | about 15% | under 1% | about 0% |
| Weight loss, 9 cycles at 260°C | about 15% | about 18% | under 1% | about 0% |
| Boards surviving 6 cycles at 220°C | 100% | 100% | 100% | 100% |
| Boards surviving 6 cycles at 240°C | 100% | about 50% | 100% | 100% |
| Boards surviving 6 cycles at 260°C | 0% | 0% | 100% | 100% |

Second set of materials, measured by DMA (dynamic mechanical analysis). A negative loss is a gain:

| Material (nominal Tg) | Tg after 1 / 10 cycles at 260°C (°C) | Modulus loss, 9 cycles at 235°C | 1 cycle at 260°C | 9 cycles at 260°C |
| :--- | :--- | :--- | :--- | :--- |
| Dicy 140°C | 155 / 123 | 21% | 15% | 91% |
| Dicy 175°C | 181 / 127 | 42% | 38% | 97% |
| Non-dicy 140°C | 149 / 139 | 6% | 3% | 19% |
| Non-dicy 175°C | 191 / 187 | −10% | −2% | −3% |
| Non-dicy filled 175°C | 188 / 197 | no data | no data | no data |
| Halogen-free 145°C; 160°C | 166 / 159; 169 / 165 | 2% | 4 to 5% | 19 to 22% |

<!-- rule: LAM-08 -->
### Lead-Free Failure Drivers and Their Side Effects
- **Action**: Check the laminate against each driver in the table, and check the side effect of the remedy before asking for it.
- **Conditions**: The defects to prevent are measling, blistering and delamination in assembly. Other things equal, lead-free assembly also shortens long-term life compared with tin-lead, unless the material is robust enough.
- **How to Check**: For each row, name the data item (Td onset, total expansion, moisture handling, loss, T260) that covers it. Also check resin content, glass style and the resin-to-copper bond in the holes.

| Driver at lead-free temperature | Remedy | Side effect to check |
| :--- | :--- | :--- |
| Resin starts to decompose | Resin with higher Td | Electrical properties, manufacturability; phenolic cure is more brittle (LAM-06) |
| Resin expands more: delamination, stress on plated holes | Lower-CTE formulation | Mechanical properties, manufacturability |
| Much higher vapor pressure of absorbed moisture | Check moisture uptake and release; dry the boards | Storage humidity matters much more |
| Phenolic resins can have higher dielectric loss (LAM-06) | Non-dicy, non-phenolic grades | Cost against performance |
| Stress on the resin-to-glass bond | Clean glass, moisture resistance, right coupling agent | Lost adhesion can lower CAF resistance; spread glass may help |
| Stress on the resin-to-copper bond | Better copper surface treatment, such as coupling agents | Rough copper raises loss at high frequency |

<!-- rule: LAM-09 -->
### Thermal Property Table of Common Laminates
- **Action**: Compare laminate families with this table. For the final choice use supplier data at the resin content you will build.
- **Limit / Target** (typical values): Td at 5 percent weight loss. Expansion is the total from 50 to 260°C at about 42 percent resin. T260 and T288 are presumably in minutes, and 60 may be the test cutoff.
- **Conditions**: Tg method, T260/T288 sample construction and time units are unstated. Use these columns for orientation only. Resin content affects values and delamination times vary widely by maker.
- **Exceptions / Trade-offs**: The high-Tg FR-4 row without "high Td" (Tg 170°C, Td 300°C, T260 10) shows the pattern of dicy-cured high-Tg material, the class to avoid for lead-free.
- **How to Check**: Compare Td at similar resin content and investigate low results. Leave Tg and time comparisons unverified until methods, units and samples match (LAM-25, LAM-11).

| Material | Tg (°C) | Td (°C) | Z expansion (%) | X/Y CTE (ppm/°C) | T260 | T288 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Standard Tg FR-4 | 140 | 320 | 4.2 | 15-17 | 30 | 5 |
| Filled middle-Tg FR-4 | 150 | 330 | 3.3 | 13-14 | 60 | 10 |
| Halogen-free, filled middle-Tg FR-4 | 155 | 390 | 3.1 | 13-14 | 60 | 10 |
| High-Tg FR-4 | 170 | 300 | 3.5 | 13-14 | 10 | 2 |
| High-Tg/Td FR-4 | 175 | 340 | 3.5 | 13-14 | 45 | 10 |
| Filled high-Tg/Td FR-4 | 180 | 340 | 2.8 | 13-14 | 60 | 30 |
| Halogen-free high-Tg/Td FR-4 | 180 | 395 | 2.9 | 13-14 | 60 | 60 |
| Mid-loss epoxy | 200 | 370 | 3.0 | 13-14 | 60 | 20 |
| BT/epoxy | 200 | 350 | 3.4 | 13-14; low Dk glass 11-13 | 30 | 10 |
| Low-loss epoxy blend | 180 | 360 | 2.8 | 15-17; low Dk glass 14-16 | 60 | 60 |
| Very low loss | 200 | 360 | 2.8 | 12-13 | 60 | 60 |
| Halogen-free very low loss | 200 | 390 | 2.9 | 15-17 | 60 | 60 |
| Ultra low loss | 200 | 390 | 2.8 | 12-13 | 60 | 60 |
| Polyimide | 260 | 416 | 1.8 | 12-14 | 60 | 60 |

<!-- rule: LAM-10 -->
### Decomposition Onset Against Peak Temperature
- **Action**: Compare the onset, 1 percent and 2 percent weight-loss temperatures with your hottest assembly or rework step. Do not rely on the 5 percent Td alone. Be stricter when the board sees several cycles.
- **Limit / Target** (physical limit): Onset of decomposition must stay above the peak assembly and rework temperature. The onset on a TGA (thermogravimetric analysis) report is extrapolated from the straight parts of the curve and can lie above the 1 and 2 percent points, far above in the last row of the first table, so check those points too. A loss of 1.5 to 3 percent can already harm reliability or cause delamination. Typical board temperature ranges are 210 to 245°C for tin-lead and 240 to 270°C for lead-free.
- **Conditions**: The second table gives typical 5 percent Td. In the tin-lead range none of these types decomposes significantly.
- **Exceptions / Trade-offs**: Onset above the peak is necessary, not sufficient. The dicy material in the first table has its onset at about 298°C and has lost 1 percent at 297°C, yet it serves only the simplest lead-free boards, so check the cure too (LAM-06). Once onset and the 1 and 2 percent points are safely above the process, more Td adds nothing (LAM-27).
- **How to Check**: Ask for the TGA curve and read the onset, 1 and 2 percent points. All must lie above the hottest assembly or rework step. Compare with the first table.

| High-Tg material | 1% loss | 2% loss | 5% loss | Onset | Lead-free experience |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Dicy FR-4 | 297°C | 301°C | 305°C | 298°C | Only the simplest applications |
| Phenolic FR-4 | 326°C | 328°C | 330°C | 329°C | Excellent over a broad range |
| Alternative high-Td, low-loss resin | 336°C | 367°C | 405°C | 391°C | Exceptional |

| FR-4 type | Typical 5% Td | In the lead-free range |
| :--- | :--- | :--- |
| Dicy, high Tg | 290 to 310°C | Small but significant decomposition |
| Dicy, Tg 140°C | about 320°C | Begins to lose 1.5 to 3 percent |
| Enhanced (high Td) | 330 to 350°C | No significant decomposition |

<!-- rule: LAM-11 -->
### Using T260 and T288 Times
- **Action**: Screen resin systems by delamination times and expansion. Match method, units and sample type (unclad, clad or finished board).
- **Limit / Target** (measured examples): A complex backplane in dicy high-Tg FR-4 delaminated in under 2 min at 260°C. A multilayer in an enhanced high-Tg FR-4 lasted 26.4 min at 260°C and 6.4 min at 288°C.
- **Conditions**: Unclad samples generally last longer than clad samples, which generally outlast multilayer boards. In multilayers the bond between resin and inner copper usually fails first. The result also depends on adhesion, cure, moisture and expansion mismatch.
- **Exceptions / Trade-offs**: A high-Tg material with a shorter T260 can still do better in thermal cycling, because it expands less. Beyond a certain level, longer times may not mean a more reliable board. Testing hotter than 288°C may not be necessary.
- **How to Check**: Read the sample type and test method on the data sheet. If a finished board has a short time, look first at inner copper treatment, lamination quality and the bonding prepreg. Fabrication can do little to improve a short time inherent to the laminate.

Times read from charts, presumably in minutes; the first chart stops at 30:

| Material | T260 clad / unclad | T288 clad / unclad |
| :--- | :--- | :--- |
| Dicy 140°C Tg | 11 / 17 | 1.5 / 1.5 |
| Dicy 170°C Tg | 6 / 7 | 0 / 0 |
| Phenolic 150°C Tg | 27 / 27 | 5 / 6 |
| Phenolic 170°C Tg | 30 / 30 | 10 / 11 |
| Low loss A | 30 / 30 | 10 / 16 |
| Low loss B | 30 / 30 | 30 / 30 |

| Two resins of each cure | 260°C | 280°C | 300°C |
| :--- | :--- | :--- | :--- |
| Dicy | 15 and 4 min | 4 and 1 min | about 0 |
| Hydroxyl (non-dicy) | 66 and 104 min | 17 and 27 min | 4 and 10 min |

<!-- rule: LAM-12 -->
### Total Z-Axis Expansion Instead of Tg
- **Action**: Compare laminates by total z-axis expansion from room temperature to the assembly peak. For field life, give more weight to a low CTE below Tg (alpha 1).
- **Limit / Target** (physical limit): For T_start ≤ Tg ≤ T_peak, expansion (ppm) = alpha 1 × (Tg − T_start) + alpha 2 × (T_peak − Tg). Use z-axis CTE in ppm/°C below Tg (alpha 1) and above Tg (alpha 2). For intervals entirely on one side use only that coefficient times the temperature rise. Divide ppm by 10,000 for percent. Alpha 2 is about 5 to 7 times alpha 1 in the table.
- **Conditions**: Glass and copper hold the board in X and Y, so the resin grows in Z and strains the plated holes. X and y CTE matter at part and layer interfaces (LAM-15). On one measured board, z expansion below Tg was about three times the x or y expansion; an example from another source, temperature not stated, gives 3.5 to 4 times. Operation normally stays below Tg.
- **Exceptions / Trade-offs**: A higher Tg only delays the fast expansion. With a much higher alpha 2, a higher-Tg material can expand more in total. Older advice to choose Tg at or above the solder melting point (185°C for tin-lead) can be met by polyimide, cyanate ester, some BT or blended resins and the grades with a Tg of 200°C in LAM-09, but not by the FR-4 grades there. For FR-4 with lead-free solder, use total expansion and Td instead.
- **How to Check**: Match intervals. At 50–260°C compare with supplier data and LAM-09 (standard FR-4 4.2%, good filled high-Tg 2.8%). At 50–250°C the rounded filled FR-4 values give 45 × 104 + 219 × 96 = 25,704 ppm = 2.5704%, near the measured 2.58%.

| Material | Tg (°C) | Alpha 1 (ppm/°C) | Alpha 2 (ppm/°C) |
| :--- | :--- | :--- | :--- |
| High-Tg filled FR-4 made for lead-free | 154 | 45 | 219 |
| Finished, thermal-cycled board, laminate unnamed | 147 | 43 | 298 |
| Resin values from an older source | - | 50 | 275 |
| Reinforced laminate, example, temperature not stated | - | 80 | - |
| Copper, for comparison | - | 16.5 to 18 | - |

<!-- rule: LAM-13 -->
### Reducing Z-Axis Expansion
- **Action**: Lower z expansion through resin system, higher Tg, lower resin content and inorganic filler, in whatever mix the electrical and drilling needs allow.
- **Limit / Target** (typical values): Filler cuts total expansion of high-Tg/Td FR-4 from 3.5 to 2.8 percent (50 to 260°C, about 42 percent resin).
- **Conditions**: Matters most for thick boards and close holes. Talc and silica are the usual fillers. More copper in the board also lowers z expansion.
- **Exceptions / Trade-offs**:
  - Fillers change dielectric constant and loss, usually upward. Hollow glass microspheres lower the dielectric constant.
  - Some fillers improve drilling, others wear drill bits. Particle size, shape and amount matter, so two materials with the same filler can differ.
  - Less resin means more drill damage at the glass, and too little leaves voids and lowers CAF resistance. In prepreg, filling the copper gaps comes first: [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md) (LPC-16, LPC-18). Glass and resin against CAF: [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md) (CAF-10).
- **How to Check**: Compare the 50 to 260°C expansion of the filled and unfilled version at your resin content. Ask the fab about drill wear, hole wall quality and resin fill.

<!-- rule: LAM-14 -->
### Soldering Temperature Impact Index (STII) for Ranking FR-4
- **Action**: Use the STII to rank FR-4 candidates for hole survival after lead-free soldering. A higher value is better.
- **Limit / Target** (rule of thumb): STII = (Tg + Td) / 2 − 10 × E. Tg and Td are in °C, E is the total expansion from 50 to 260°C in percent. In thermal cycling from −55 to 145°C in air, life rose from roughly 100 to 200 cycles near STII 190 to about 1000 cycles near 240 (read from a chart).
- **Conditions**: Tested on FR-4 with STII from 181 to 247 and hole diameters of about 0.2 to 0.36 mm (8 to 14 mil, unit assumed). Do not extend it to other resins or read the cycle counts as a life prediction.
- **Exceptions / Trade-offs**: It ranks hole life, not resistance to delamination. The phenolic middle-Tg and dicy high-Tg products in LAM-07 score about the same (209 and 208), yet only the first survived 260°C.
- **How to Check**: Calculation. Example: Tg 180°C, Td 340°C, 2.8 percent gives 260 − 28 = 232. Compare with the FR-4 rows of LAM-09:

| FR-4 row in LAM-09 | STII |
| :--- | :--- |
| Standard Tg | 188 |
| Filled middle-Tg | 207 |
| Halogen-free, filled middle-Tg | 242 |
| High-Tg | 200 |
| High-Tg/Td | 223 |
| Filled high-Tg/Td | 232 |
| Halogen-free high-Tg/Td | 259 (outside the tested range) |

<!-- rule: LAM-15 -->
### In-Plane CTE of Laminates
- **Action**: Check x and y CTE when chip-scale packages, bare chips or ceramic packages sit on the board, or when dielectrics with very different resin content or resin type are neighbors. Avoid large CTE steps between adjacent dielectrics or have them analyzed. Always analyze pairs that mix resin systems or very different resin contents.
- **Limit / Target** (typical values): See the tables.
- **Conditions**: The source gives the values for FR-4, polyfunctional FR-4, epoxy aramid and polyimide quartz for the y direction only. In a survey of FR-4 test boards x and y differed by up to almost 5 ppm/°C. Most values ran from 12 to 21 ppm/°C, and one board reached about 24 to 25 (read from a chart). The glass style table gives no unit or resin content; ppm/°C is assumed. The thin styles 106 and 1080 expand most. One source gives about 20 (x) and 23 (y) as an example of a reinforced laminate; a finished board measured 12.8 (x) and 14.6 (y). An older source gives 11 for glass without naming the type. Do not use it: the E-glass value comes from glass data sheets.
- **Exceptions / Trade-offs**: CTE steps are not usually the dominant concern; they matter more at lead-free temperatures and in mixed-material stackups. For solder joint life do not use these values, but measured values of the actual board: [reliability-and-dfr.md](./reliability-and-dfr.md).
- **How to Check**: List glass style, resin and x/y CTE of each dielectric in the stackup and look for steps between neighbors. Analyze every pair that mixes resin systems or very different resin contents.

| Material | In-plane CTE (ppm/°C) |
| :--- | :--- |
| FR-4 | 14 to 18 |
| Polyfunctional FR-4 | 14 to 16 |
| Epoxy aramid (finished boards: LAM-16) | 6 to 8 |
| Polyimide quartz | 6 to 12 |
| Copper | 16.5 to 18 |
| Aluminum | 22 |
| E-glass itself (other glasses: [high-speed-materials-and-loss.md](./high-speed-materials-and-loss.md)) | 5.5 |

| Glass style | X CTE | Y CTE |
| :--- | :--- | :--- |
| 106 | 22.2 | 22.2 |
| 1080 | 16.9 | 19.4 |
| 2113 | 14.3 | 14.9 |
| 2116 | 14.7 | 14.9 |
| 1652 | 14.1 | 14.1 |
| 7628 | 12.1 | 14.9 |

<!-- rule: LAM-16 -->
### Low-Expansion Reinforcement: Aramid, S-Glass, Quartz
- **Action**: Consider aramid when ceramic packages, flip chips or other low-CTE parts need a board closer to silicon, or when microvias must ablate easily. Set the board CTE through resin and copper content, and keep enough resin to fill the copper planes.
- **Limit / Target** (physical limit): The usable low-CTE region is about 44 to 50 percent resin by weight; below it the resin does not fill the planes. Board CTE in this region is uncertain, because the one source does not agree with itself: its text gives 10 to 16 ppm/°C for nonwoven aramid boards, its chart (table below) about 8 to 10. As a default, plan with 10 ppm/°C or more until the supplier confirms a lower value.
- **Conditions**: CTE falls and cost rises from E-glass to S-glass, D-glass and quartz. Quartz has about one tenth the CTE of E-glass. Aramid fiber has a negative axial CTE.
- **Exceptions / Trade-offs**:
  - Aramid comes in few styles and absorbs more moisture than glass, which works against insulation. Plan a bake before reflow.
  - The source does not agree with itself on Z expansion. One passage says aramid expands more in Z than glass, which works against plated holes. A table in the same chapter gives 66 ppm/°C for epoxy aramid against 180 for FR-4, without saying if this is below or above Tg, and another passage names aramid as a way to longer hole life. As a default, do not choose aramid for hole life without Z expansion measured on your construction: [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md) (PTH-06).
  - One table lists epoxy aramid with a Tg of only 125°C. IPC-4101 sheets for epoxy-based aramid give 135 to 200°C: [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md) (LPC-04). Check Tg and Td of the product as for FR-4 (LAM-05, LAM-10).
  - CTE rises steeply above 50 percent resin. Effect on joint life: [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md).
- **How to Check**: Ask the supplier for board-level x/y CTE at the planned resin and copper content. Confirm resin fill of the planes with the fab.

| Nonwoven aramid, in-plane CTE read from the chart (ppm/°C) | 40% resin (too low to fill planes) | 50% resin |
| :--- | :--- | :--- |
| Laminate without copper | about 6 | about 8 |
| Board with 8% copper | about 7 | about 8.8 |
| Board with 15% copper | about 8 | about 10 |

<!-- rule: LAM-17 -->
### Low-Expansion Metal Cores
- **Action**: Bond the board with a rigid adhesive to a copper-invar-copper core (the most used) or a copper-molybdenum-copper core when overall in-plane CTE must drop further. Keep the construction balanced around the core to limit warping.
- **Limit / Target** (physical limit, simple model): CTE_overall = Σ(E × α × t) / Σ(E × t), summed over all layers. E is elastic modulus, α is CTE, t is layer thickness.
- **Conditions**: Example: two 1.4 mm (55 mil) FR-4 multilayers on a 2.2 mm (85 mil) copper-invar-copper core gave about 7.5 to 11 ppm/°C from −55 to 125°C, against about 14 to 18 for plain FR-4 (read from a chart).
- **Exceptions / Trade-offs**:
  - Needs special processing. For weight estimates, FR-4 is 1.8 g/cm³ and aluminum 2.8 g/cm³.
  - Cores and coins used to carry heat are a different subject: [thermal-management.md](./thermal-management.md).
  - The core is a conductor. It must not cross or shorten an isolation barrier, and plated holes of other nets need clearance to it as in a plane: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md) (CLR-07).
- **How to Check**: Calculate the overall CTE with the formula, then ask the fab for measured CTE and warpage of the same construction. View the core as a copper layer: no metal lies in an isolation gap, and no plated hole of another net touches it.

<!-- rule: LAM-18 -->
### Alternatives to FR-4 for High Temperature
- **Action**: When standard FR-4 is not enough, try high-Tg multifunctional FR-4 first, with the cure chosen by LAM-06. Go to BT, cyanate ester or polyimide only when a stated need pays for it.
- **Limit / Target** (typical values): See the table. Confirm absorption basis before applying LAM-21.
- **Conditions**: High-Tg FR-4 is available from all major suppliers and has the best ratio of Tg gain to price. An older source says it processes like ordinary epoxy. A newer one says its harder resin can slow drilling and wear bits, so expect the extra cost named in LAM-05.
- **Exceptions / Trade-offs**:
  - BT is common in BGA substrates and chip scale packages and can suit dense multilayers. Among the substrates tested, BT resisted CAF best and polyimide performed about like FR-4. See [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md).
  - Avoid cyanate ester in commercial boards; resins with more desirable properties are available.
  - The drawback notes on GETEK come from an older source.
  - Many IPC-4101 sheets for BT, cyanate ester and polyimide are rated only UL 94 HB or V-1. If the product needs V-0 (LAM-23), choose the sheet by that first: [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md) (LPC-04).
- **How to Check**: Write down the property that FR-4 fails and its required value. Ask the fab for yield experience with the chosen resin.

| Material | Tg (°C) | Water absorption (%) | Relative z growth (%) | Drawbacks |
| :--- | :--- | :--- | :--- | :--- |
| Standard FR-4 | 125 to 140 | 0.14 | 5.1 | Soft when leaving the solder process, warps easily |
| Multifunctional or tetrafunctional FR-4 | 145 to 150 | 0.13 | 4.5 to 4.7 | - |
| High-Tg FR-4 (Nelco N4000-6) | 170 | 0.10 | 4.0 | Check the cure chemistry (LAM-06) |
| GETEK | 180 to 185 | 0.12 | 3.8 | Inconsistent, high yield losses |
| BT/epoxy | 170 to 220 | 0.20 | 3.8 to 4.0 (no number of its own on the chart) | Hard to drill, can be brittle, cost rises with BT content; plan drying and confirm absorption basis (LAM-21) |
| Cyanate ester | 240 to 250 | 0.70 | 2.3 | Very moisture sensitive, expensive, special processing |
| Polyimide | 220 to 285 | 0.43 | 2 to 3 | See LAM-19 |
| PTFE (Teflon) | N/A in this example | 0.01 | - | For microwave layers. This sample had no woven glass; PTFE with woven or nonwoven glass exists: [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md) |

Relative z growth comes from a chart whose temperature axis has no numbers: ranking only.

<!-- rule: LAM-19 -->
### When Polyimide Is Justified
- **Action**: Do not choose polyimide for ordinary new designs. Use it only for extreme heat or very hard thermal cycling of plated holes that high-Tg, high-Td FR-4 or a newer blend cannot meet.
- **Limit / Target** (typical values): Tg about 260°C for pure systems down to 220°C for toughened ones; an older table lists 285°C. Td about 416°C and z expansion 1.8 percent from 50 to 260°C, the lowest in LAM-09.
- **Conditions**: Justified uses are burn-in boards, aerospace and avionics, down-well drilling and military products. Most of the thermal cycle stays below Tg, so holes are strained much less.
- **Exceptions / Trade-offs**: Costly laminate, difficult processing (above all lamination), high water uptake. Without a dry bake before soldering and a moisture-resistant conformal coating ([caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md)) afterwards the assembly can fail leakage tests. Check the UL 94 class (LAM-18). One source puts measling of FR-4 at about 260°C without naming the cure (phenolic grades survived this peak in LAM-07), and expects it at lower temperatures in resins that absorb more moisture.
- **How to Check**: Confirm the requirement FR-4 fails, a bake step in the assembly notes, and a coating on the assembly drawing. Hole life data by resin are in [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md).

<!-- rule: LAM-20 -->
### Low-Cost Grades: FR-2, CEM-1, CEM-3
- **Action**: Consider paper and composite grades only for simple, cost-driven boards. If the board has plated holes, choose CEM-3 over CEM-1.
- **Exceptions / Trade-offs**: Punching saves money only in high volume. Contact the fab early if you want it.
- **How to Check**: If the board has plated holes, the callout names neither a paper grade (FR-2, FR-3) nor CEM-1. Check that lead-free peak temperature and dimensional stability are covered by the grade's data sheet.

| Grade | Build | Use |
| :--- | :--- | :--- |
| FR-2 | Paper, phenolic | Punches well; only where stability and performance do not matter |
| FR-3 | Paper, epoxy | Paper grade like FR-2 |
| CEM-1 | Paper core, woven glass faces, epoxy | Still punchable, better properties |
| CEM-3 | Nonwoven glass core, woven glass faces, epoxy | Costs more than CEM-1, suits plated holes better |

<!-- rule: LAM-21 -->
### Water Absorption Limit and Drying
- **Action**: Prefer low absorption. Above the volume criterion or when the drying screen triggers, bake before soldering and consider moisture-resistant coating after assembly ([caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md)). Always plan drying after humid or uncontrolled storage.
- **Limit / Target** (rule of thumb): Material criterion ≤0.2% by volume. Separate default drying screen triggers near or above 0.2% by weight (e.g. BT if confirmed by weight). No numerical margin defines “near”. If uncertain, plan drying by default.
- **Conditions**: With dry laminate density 1.8 g/cm³ and water about 1 g/cm³, 0.2% by volume ≈0.11% by weight. Thus 0.14% by weight corresponds to 0.252% by volume and misses the material target despite clearing the weight screen. Bake in this case. Verify basis and density before converting. Moisture is especially dangerous at lead-free peaks (table), lowers CAF resistance and shifts Dk and loss.
- **Exceptions / Trade-offs**: Meeting the limit does not prove that the board resists delamination (LAM-30). Finishes applied without a bake leave moisture in the board. Bake conditions: [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md).
- **How to Check**: Verify both decisions and drying notes. Without a comparable volume value or supported conversion leave the material check unverified. Weight test uses 24 h in water at 23°C after etching and drying 1 h at 105–110°C. Pressure results (60 min at 15 psi, 0.10 MPa) are incomparable.

| Temperature | Water vapor pressure |
| :--- | :--- |
| 200°C (chart) | about 240 psi (1.7 MPa) |
| 230°C | near 400 psi (2.8 MPa) |
| 250°C (chart) | about 590 psi (4.1 MPa) |
| 260°C | close to 700 psi (4.8 MPa) |
| 275°C (chart) | about 900 psi (6.2 MPa) |
| 300°C (chart) | about 1280 psi (8.8 MPa) |

<!-- rule: LAM-22 -->
### Halogen-Free Laminate Selection
- **Action**: When changing to a halogen-free laminate, compare moisture absorption, copper peel strength, Tg, Td, resin flow, mechanical and electrical performance and CAF resistance with the material it replaces. Ask which flame retardant it uses. Prefer reactive types to additives; combinations can work better than one alone.
- **Limit / Target** (standard value, confirm the current UL and IPC documents): Halogen-free FR-4 is UL type FR-4.1: bromine at most 900 ppm, chlorine at most 900 ppm, sum at most 1500 ppm. Brominated FR-4 is FR-4.0. Both have at least 50 percent epoxy in the resin, at most 45 percent inorganic filler and woven fiberglass.
- **Conditions**: "Halogen-free" means low halogen. If the product must be halogen-free, the solder mask needs its own limit: [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md).
- **Exceptions / Trade-offs**: Halogen-free grades can be better: some have lower loss, and the examples in LAM-09 have Td of 390°C or more. Others are worse, as the test in LAM-30 shows.
- **How to Check**: The material note names FR-4.1 or the ppm limits. Ask for the flame retardant type and find its row.

| Flame retardant | Advantages | Side effects |
| :--- | :--- | :--- |
| Organic phosphorus | Common; DOPO-based hardeners can give higher Tg and Td | Generally more costly, can lower Tg; DOPO-based resins often limit Tg |
| Red phosphorus | - | Difficult to process, toxic |
| Inorganic or hydrated fillers | Inexpensive | High loading, can degrade mechanical properties; antimony types raise a toxicity concern |
| Alumina trihydrate (ATH) | Inexpensive, easy to drill | Lowers Td, needs fairly high loading for UL94 V-0 |
| Melamine types | Available, inexpensive | May raise moisture absorption |
| Benzoxazine, melamine phenolic novolac (reactive) | Support high Tg | Less effective, hard to cure fully, often less thermally stable, brittle |

<!-- rule: LAM-23 -->
### UL 94 Flammability Class
- **Action**: State the UL 94 class the product needs. Call out V-0 when flaming drips and long burning are not allowed.
- **Limit / Target** (standard value, confirm against the current UL 94): See the table.
- **Conditions**: The rating holds for a construction. Check that the solder mask has a UL 94 rating on the chosen base material and thickness.
- **How to Check**: The drawing states the class, and the fab confirms a UL listing for laminate plus mask at the finished thickness.

| Class | Flame goes out after each application | Total burning, 10 applications | Flaming drips | Glowing after second application |
| :--- | :--- | :--- | :--- | :--- |
| 94V-0 | within 10 s | under 50 s | not allowed | at most 30 s |
| 94V-1 | within 30 s | under 250 s | not allowed | at most 60 s |
| 94V-2 | within 30 s | under 250 s | allowed, brief | at most 60 s |

<!-- rule: LAM-24 -->
### Operating Temperature Below Tg
- **Action**: Choose a laminate whose Tg is above the hottest board temperature in operation. As a default, also stay within the maximum operating temperature in the laminate datasheet and its UL listing. Keep accelerated thermal cycling tests below Tg too.
- **Limit / Target** (physical limit): Typical commercial FR-4 has a Tg of 110 to 150°C (high-Tg grades: LAM-05). Above Tg the modulus falls by orders of magnitude. Below Tg it falls only slightly with temperature.
- **Conditions**: Boards that run hot for long periods, or will be reworked, also age: copper adhesion and flexural strength decline, and discoloration is an early sign.
- **Exceptions / Trade-offs**: Cycling results taken above Tg are hard or impossible to interpret. Reflow simulation (LAM-29) is a different test and must reach the real peak. Short screens that run above Tg on purpose, for example for microvias, compare builds only and give no field life: [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md). Being just below Tg is no proof of a safe temperature: the sources give neither a margin nor a maximum operating temperature, hence the default above.
- **How to Check**: Check measured or simulated hot spots against all three limits. For long hot service compare peel retention relative to each material's baseline (LAM-31), time at 200°C to half flexural strength and time to blister in a 290°C solder float.

<!-- rule: LAM-25 -->
### Test Methods Behind Laminate Values
- **Action**: Name the test method with every Tg, Td, T260 or CTE value you specify or compare.
- **Limit / Target** (standard value, confirm the current IPC-TM-650 revision): See the table.
- **Conditions**: DSC (differential scanning calorimetry) and DMA typically give a higher Tg than TMA (thermomechanical analysis). The size of the offset is not given. For blended resins use DSC, because TMA may not show a clear bend.
- **How to Check**: Use only the supplier result matching the specified method. Without a match leave compliance unverified. Never select the highest result across methods.

| Property | IPC-TM-650 method |
| :--- | :--- |
| Tg and z-axis expansion by TMA | 2.4.24 (C) |
| Tg and cure factor by DSC | 2.4.25 (C) |
| Tg of organic films, DMA method | 2.4.24.2 |
| Tg of organic films, printed as "MA method", probably TMA | 2.4.24.3 |
| Tg and modulus of HDI and microvia materials, DMA | 2.4.24.4 |
| Tg and expansion of HDI and microvia materials, TMA | 2.4.24.5 |
| Time to delamination (T260, T288), TMA | 2.4.24.1 |
| Td by TGA | 2.4.24.6 |
| In-plane x/y CTE | 2.4.41 |
| CAF resistance, X-Y axis | 2.6.25 |

<!-- rule: LAM-26 -->
### Fab Rating Matrix by Temperature, Pitch and Thickness
- **Action**: Ask the fab how it rates each candidate by peak temperature, hole pitch and board thickness, and select from that matrix.
- **Limit / Target** (illustration only, not real materials): In each cell the letters stand for 2.5, 3.5 and 4.5 mm (98, 138 and 177 mil) board thickness. R = reliable, D = depends on factors such as resin content or thick inner copper, N = not reliable.
- **Conditions**: A material can pass at 245°C and fail at 260°C, or be reliable at 1.0 mm (39 mil) pitch and less so at 0.8 mm (31 mil).
- **How to Check**: Find your board's cell. For anything but R, change material, pitch or thickness, or get test data for your construction.

| Example material | 245°C, 1.0 mm pitch | 245°C, 0.8 mm pitch | 260°C, 1.0 mm pitch | 260°C, 0.8 mm pitch |
| :--- | :--- | :--- | :--- | :--- |
| 1 | RRR | RRR | RRR | RDD |
| 2 | RRR | RRR | NNN | NNN |
| 3 | RRR | DDD | RDN | NNN |

## Common Pitfalls, Myths & Trade-offs

<!-- rule: LAM-27 -->
### Myth: Higher Tg or Td Is Always Better
- **Action**: Specify what the design and assembly process need, as a balance of Tg, Td, total expansion, modulus, moisture and time to delamination. Do not raise every limit when unsure.
- **Limit / Target** (rule of thumb): A 5 percent Td of 340°C is a common requirement, but it is neither necessary nor sufficient for lead-free. Many materials below it perform very well and some well above it do not. A 325°C material can be as reliable as a 340°C one.
- **Conditions**: Dicy high-Tg FR-4 is the classic trap: Tg 175°C, Td only 290 to 310°C, and shorter T260 than ordinary 140°C material. A 150°C phenolic grade expands as little and survives better.
- **Exceptions / Trade-offs**: Resins changed to raise Td can be brittle or hard. That hurts drilling, scoring, routing and fracture toughness between close holes, and can need longer lamination.
- **How to Check**: For each property limit in the material note, name the temperature, cycle count or life requirement behind it. Delete limits without one.

<!-- rule: LAM-28 -->
### Myth: RoHS Compliant Means Lead-Free Ready or Halogen-Free
- **Action**: Treat RoHS compliance, lead-free process capability and halogen-free as three separate requirements. State each one the product needs.
- **Conditions**: RoHS as described in the sources restricts Pb, Cd, Hg, Cr(VI), PBB and PBDE. Common laminates contain none of these. The usual flame retardant TBBPA is not restricted, so ordinary brominated FR-4 can comply. The laminate problem with lead-free solder is process temperature.
- **Exceptions / Trade-offs**: WEEE may require separate handling of materials with brominated flame retardants, and countries may add rules. Check current legislation before the material is fixed.
- **How to Check**: The drawing has separate statements for RoHS, for peak temperature and number of cycles, and for halogen limits if needed.

<!-- rule: LAM-29 -->
### Myth: An IPC Slash Sheet or Data Sheet Proves the Laminate
- **Action**: Use IPC-4101 or IPC-4103 sheets and data sheets to shortlist, then validate the finished board by test. Require reflow simulation at the real peak and cycle count before release or delivery.
- **Conditions**: Sheet values describe the laminate, not the multilayer. The Tg measured on a board can differ from the 170°C minimum its laminate sheet requires. Advertised z-axis CTE below Tg did not correlate with values measured on real multilayers, and T260 on boards is generally much shorter than on laminate. A material can meet a lead-free sheet and fail, or miss it and work.
- **Exceptions / Trade-offs**: Lead-free is much harsher than leaded reflow. For a 170°C Tg laminate, a typical leaded profile (peak 215°C) spends about 1.5 min above Tg, a lead-free one (peak 245°C) about 3.7 min. After assembly it is almost impossible to tell whether fab or assembler caused the damage.
- **How to Check**: Ask for test results on boards of similar layer count, thickness, hole size and pitch, with cross-sections, because a clean surface does not rule out internal damage. Qualification plans are in [reliability-and-dfr.md](./reliability-and-dfr.md).

<!-- rule: LAM-30 -->
### Myth: Low Moisture Absorption Means Good Lead-Free Performance
- **Action**: Do not rank laminates for delamination by moisture absorption. Use both the volume criterion and the drying screen in LAM-21 to decide on baking and coating, and use reflow tests to judge survival.
- **Limit / Target** (measured example, read from a chart): The table shows water uptake after 60 min in 15 psi (0.10 MPa) steam, and the result of 20 s of solder shock at 288°C after it.
- **Conditions**: The amount absorbed is not the only factor. How fast moisture leaves, and properties such as modulus and strength, may also affect the result.
- **Exceptions / Trade-offs**: One solder shock does not replace repeated reflow. Dicy systems passed here, but dicy boards failed six cycles at 260°C (LAM-07), so LAM-06 still holds.
- **How to Check**: Ask for results after moisture conditioning, not only the absorption figure: solder shock to compare materials, and reflow at the real peak and cycle count to accept one.

| System | Water uptake (% by weight) | Solder shock |
| :--- | :--- | :--- |
| Dicy, three systems | about 0.33 to 0.41 | all passed |
| Non-dicy, four systems | about 0.18 to 0.22 | all passed |
| Non-dicy, a fifth system | about 0.25 | partly failed |
| Epoxy/PPO, one system | about 0.14 | passed |
| Halogen-free, one particular material | about 0.72 | failed worst |

<!-- rule: LAM-31 -->
### Myth: Higher Peel Strength Means a More Reliable Laminate
- **Action**: Use absolute peel against the same material's baseline for process or incoming checks. Higher peel alone cannot rank reliability.
- **Limit / Target** (typical values, N/mm with 1 oz (34.3 µm, 1.35 mil) copper; 1 N/mm = 5.7 lb/in): See the table. Thermal stress is 10 s on 288°C solder. Hot is commonly 125°C for FR-4.
- **Conditions**: The data come from data sheets that do not state copper profile or treatment, and both change the result strongly. The first column is low-profile foil and the others probably standard foil, so do not read the rise after thermal stress as an improvement.
- **Exceptions / Trade-offs**: Expect lower values with polyimide, many advanced resins, reverse-treated foil and low-profile foil. Polyimide reads low because it is hard.
- **How to Check**: Compare lot peel with the supplier's baseline. Match foil type, weight, profile, treatment and test method. For heat resistance compare retention at or after identical exposure against each unexposed baseline. Keep hot and post-exposure tests separate.

| Material | Low-profile copper | After thermal stress | Hot | After chemistry |
| :--- | :--- | :--- | :--- | :--- |
| Standard Tg FR-4 | 1.10 | 1.45 | 1.25 | 1.45 |
| Filled middle-Tg FR-4 | 1.00 | 1.45 | 1.25 | 1.45 |
| Halogen-free, filled middle-Tg FR-4 | 1.00 | 1.25 | 1.15 | 1.20 |
| High-Tg FR-4 | 1.10 | 1.60 | 1.19 | 1.60 |
| High-Tg/Td FR-4 | 1.20 | 1.58 | 1.23 | 1.58 |
| Filled high-Tg/Td FR-4 | 1.10 | 1.25 | 1.15 | 1.25 |
| Halogen-free high-Tg/Td FR-4 | 1.00 | 1.25 | 1.05 | 1.25 |
| Mid-loss epoxy | 1.14 | 1.23 | 1.14 | 1.20 |
| BT/epoxy, either glass | 1.1 | 1.31 | 1.39 | 1.31 |
| Low-loss epoxy blend, either glass | 0.96 | 1.00 | - | 0.96 |

<!-- rule: LAM-32 -->
### Breakdown Voltage Data Is Not a Design Voltage
- **Action**: Read V/mil breakdown figures only as material data for comparing laminates. Never derive a dielectric thickness, spacing or insulation from them. Take voltage limits from [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md) and the applicable safety standard.
- **Limit / Target** (material data): The table holds breakdown values, not allowed voltages.
- **Conditions**: These figures describe instantaneous failure, not long-term resistance to voltage. The V/mil value may fall as the dielectric gets thicker. The sources give no derating factor, and they differ by a factor of two on cyanate ester.
- **How to Check**: Search the design notes for any insulation justified by a V/mil figure. Replace it with a limit from the applicable standard.

| Material | Source 1, 55% resin: breakdown, not allowed voltage, V/mil (kV/mm) | Source 2, after water conditioning: breakdown, not allowed voltage, V/mil (kV/mm) |
| :--- | :--- | :--- |
| Standard FR-4 | 1100 (43) | 1250 (49) |
| Filled FR-4 | - | 1250 (49) |
| Multifunctional and tetrafunctional FR-4 | 1050 (41) | - |
| High-Tg FR-4 (source 1: Nelco N4000-6) | 1300 (51) | 1300 (51) |
| GETEK | 1100 (43) | - |
| BT/epoxy | 1350 (53) | 1200 (47) |
| Low-Dk epoxy blend | - | 1200 (47) |
| Cyanate ester | 800 (31) | 1650 (65) |
| Polyimide | 1200 (47) | 1350 (53) |
| PTFE (sample without woven glass) | 450 (18) | - |

## Related Topics

- [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md): material callout, cores, prepregs, glass and foil, effect on drilling and pressing.
- [high-speed-materials-and-loss.md](./high-speed-materials-and-loss.md): dielectric constant, loss and mixed-material stackups.
- [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md): hole life by laminate, pitch and plating.
- [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md): CAF-resistant materials and hole spacing.
- [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md): solder temperatures, profiles and board baking.
- [stackup-and-materials.md](./stackup-and-materials.md): layer count, board thickness, copper weight and warpage.
- [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md): spacing by voltage and isolation barriers.
- [reliability-and-dfr.md](./reliability-and-dfr.md): qualification of finished boards, counting of solder cycles, board CTE for joint life.

## Not Covered Here

- Metal-core boards: dielectric choice, spacing to the core, thermal figures and rules for single-layer boards. Use the metal-core laminate datasheet and the fab's design rules.
- Numeric pass limits for T260/T288, total z expansion or STII in lead-free assembly, and how far the decomposition onset must lie above the peak (LAM-10 only asks that it lies above). Use the current IPC-4101 sheet (many newer ones include Td, expansion, T260 and T288), the laminate datasheet and its UL listing. Then test finished boards, because a sheet proves nothing (LAM-29).
- How far Tg must lie above the operating temperature, and the rated maximum operating temperature of a laminate. Use the laminate datasheet and its UL listing.

## Quick Review Checklist

- [ ] Peak assembly and rework temperature and the number of thermal cycles, with three per allowed part replacement, are known as numbers (LAM-01)
- [ ] Every parameter that is harder than on the last proven board has evidence for the laminate property it affects (LAM-02)
- [ ] The fab has a developed process for this laminate (LAM-03)
- [ ] Any laminate other than woven-glass FR-4 has a stated reason (LAM-04)
- [ ] Boards thicker than the standard 1.6 mm (62 to 64 mil), with high layer count, or multilayer with SMT and through-hole parts on both sides, use Tg ≥170°C by the specified method, or phenolic 150°C if of intermediate complexity (LAM-05)
- [ ] At ≥240°C use non-dicy unless an exact LAM-06 exception has test evidence. No dicy exception for 245°C < peak < 250°C (LAM-06)
- [ ] No dicy-cured high-Tg FR-4 on a lead-free board. Exception: a very simple board with a peak of 245°C or less, proven by test (LAM-06, LAM-07, LAM-10)
- [ ] Onset of decomposition and the 1 and 2 percent weight-loss temperatures all lie above the hottest assembly or rework step (LAM-10)
- [ ] T260/T288 comparisons match units, method and sample construction (LAM-09, LAM-11)
- [ ] Compare total z expansion in percent over identical intervals to the assembly peak (LAM-12)
- [ ] Neighboring dielectrics have no large x/y CTE step, or it was analyzed; every pair that mixes resin systems or very different resin contents was analyzed (LAM-15)
- [ ] A metal core stays out of every isolation gap and clear of plated holes of other nets (LAM-17)
- [ ] Polyimide only for extreme heat or hard cycling, with bake and coating planned and the UL 94 class checked (LAM-19)
- [ ] A low-cost board with plated holes uses CEM-3 or FR-4, not a paper grade or CEM-1 (LAM-20)
- [ ] Check ≤0.2% by volume directly or by supported conversion. Without either, leave the material check unverified. Bake before soldering and consider coating if above this limit or near/above 0.2% by weight. Plan drying if uncertain and always after humid or uncontrolled storage (LAM-21)
- [ ] A halogen-free requirement names FR-4.1 or ppm limits for the laminate, and a separate limit for the solder mask (LAM-22)
- [ ] UL 94 class is stated and covers laminate plus mask (LAM-23)
- [ ] The hottest board temperature in operation is below the laminate's Tg and within the maximum operating temperature of its datasheet and UL listing (LAM-24)
- [ ] Every specified Tg, Td, T260 or CTE names its test method (LAM-25)
- [ ] The fab's rating covers this peak temperature, hole pitch and thickness together (LAM-26)
- [ ] RoHS, lead-free process capability and halogen-free are stated separately, each as far as the product needs it (LAM-28)
- [ ] Finished boards of similar construction passed reflow simulation at the real peak and cycle count, checked by cross-section (LAM-29)
- [ ] No insulation thickness or spacing is derived from a V/mil figure (LAM-32)
