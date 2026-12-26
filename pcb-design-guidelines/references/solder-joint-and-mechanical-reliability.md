# Solder Joint and Mechanical Reliability

## When to Read This

- BGAs, chip-scale, ceramic or other leadless parts see many temperature or power cycles.
- The product is dropped, shaken, bent, or sits in a card cage or vehicle.
- Ceramic capacitors or other parts may crack or drift when the board bends.
- You want BGAs on both sides, heavy parts, or solder other than SAC305.
- You must judge board strain in test, assembly or handling.

Where to start:
- New board with BGAs: SJT-01, SJT-03, SJT-07, SJT-10, SJT-11.
- Vibration, shock or drop: SJT-01, SJT-20 to SJT-25, SJT-34, SJT-35.
- Ceramic capacitors near edges, tabs or holes: SJT-32, SJT-33.
- Strain limit for a fixture or assembly step: SJT-26 to SJT-29.

Terms: distance to neutral point = from package center to outermost joint. Stand-off = joint height. CTE = coefficient of thermal expansion, here in the board plane. Characteristic life = cycles until about 63 percent fail. µε = microstrain. IMC = intermetallic compound, thin layer between solder and pad. SAC = tin-silver-copper solder; SAC305 has 3% silver.

## Core Rules & Quantitative Guidelines

<!-- rule: SJT-01 -->
### Find the Dominant Load First
- **Action**: Before you fix thickness, BGA pads, solder and mounting, decide whether temperature cycling or mechanical load will wear out the joints first, and follow that column of the table. Do not add thickness or ribs "for strength" without naming the load they are meant for.
- **Conditions**: In temperature cycling, a board that can bend relieves the joints. Under mechanical load, the curvature of the board stretches them. The columns hold for tin-lead and lead-free solder.
- **Exceptions / Trade-offs**: The sources give no single best thickness. If both loads are strong, choose for the higher risk, use what does not hurt the other (smaller packages, part position), and test for both.
- **How to Check**: The requirements list temperature cycles as well as shock and vibration levels ([reliability-and-dfr.md](./reliability-and-dfr.md)). The design file names the dominant load. Each table row follows that column or has a reason; each stiffening measure names its load.

| Choice | Temperature or power cycling dominates | Drop, shock, vibration or bending dominates |
| :--- | :--- | :--- |
| Board | Thinner, more compliant laminate (SJT-03) | Thicker board or stiffer laminate, less mass per area (SJT-20) |
| Mounting | Leave the board some freedom to bend with temperature | Clamp edges, add supports or ribs (SJT-22) |
| Position of large parts | On one side, not back to back (SJT-10) | Away from the center and from clamped edges (SJT-21) |
| BGA pads on the board | NSMD (SJT-11) | Consider SMD (SJT-11) |
| Silver in SAC solder | More (SJT-13) | Less (SJT-13) |
| Vias in BGA pads | No open microvias without a cycling test of that package; copper-filled preferred | Drop, 0.4 mm (16 mil) pitch: not in both package and board unless a drop test passes |

Measured effect of vias in pads: [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md) (VFP-04, VFP-30, VFP-31).

<!-- rule: SJT-02 -->
### Four Ways to Lower Joint Strain
- **Action**: Reduce outer joint strain in thermal cycling. Choose the smallest package and die, match board and package CTE, keep joints tall and maintain cooling throughout life to reduce temperature swing.
- **Limit / Target** (physical limit, first approximation): Strain rises in proportion to distance to neutral point, CTE mismatch and temperature swing, and falls with stand-off. Cycles to failure ∝ 1 / strain^m, with m about 1 to 2.
- **Conditions**: Low-cycle fatigue typically takes a few hundred to a few thousand cycles. The four measures apply to any solder. Life varies roughly inversely with CTE mismatch squared. The chip-scale package below lost a factor of four.
- **Exceptions / Trade-offs**: The data are median or characteristic lives on double-sided boards, temperature cycle not stated. Use only the ratios.
- **How to Check**: For every large, ceramic or leadless part compare corner strains using board CTE (SJT-04) and REL-23 in [reliability-and-dfr.md](./reliability-and-dfr.md). Investigate about 1% or more.

| Part | CTE mismatch to the board, ppm/°C | Cycles to failure, approximate, read from a chart |
| :--- | :--- | :--- |
| Chip-scale package, 8.6 ppm/°C | 4.8 (board 13.4) | 2000 |
| | 7 | 900 |
| | 8.7 (board 17.3) | 500 |
| Leadless ceramic carrier, 5.4 ppm/°C | 3.8 | 370 |
| | 8 | 100 |
| | 12 | 40 |
| | 15 | 30 |

<!-- rule: SJT-03 -->
### Board Thickness and Joint Life
- **Action**: Where temperature cycling dominates, use the thinnest board and the fewest copper layers that meet the other needs. Judge a thicker board together with the stiffness and CTE it brings.
- **Limit / Target** (measured examples): See the table.
- **Conditions**: Thickness and copper layers stiffen the board, so the joints take more strain. Ceramic packages lose more than organic ones. At 130 mil the ceramic BGA loses life mostly through the higher CTE, less through the modulus.
- **Exceptions / Trade-offs**: Mechanical load asks for the opposite (SJT-01). Other reasons for a thickness: [stackup-and-materials.md](./stackup-and-materials.md).
- **How to Check**: Compare the candidate boards with the formula, each with its own modulus and CTE. The maker's life data come from boards of similar thickness and layer count, with the same vias in pads (none, open or filled).

| Part | Board | Life in cycles, approximate |
| :--- | :--- | :--- |
| Chip-scale package, measured | 0.4 mm (16 mil) → 1.575 mm (62 mil) | halved |
| Stacked chip-scale package, lead-free, predicted (from a chart) | 1.0 / 1.2 / 1.6 mm (39 / 47 / 63 mil) | 1190 / 1080 / 940 |
| Ceramic BGA (high-CTE type), measured (from a chart) | 62 mil (1.57 mm), 26 GPa, 15.9 ppm/°C | 825 |
| | 93 mil (2.36 mm), 23 GPa, 15.85 ppm/°C | 770 |
| | 130 mil (3.30 mm), 30 GPa, 18.75 ppm/°C | 215 |

Comparison formula for leadless parts on one side of the board:

```
N  = C1 × [ (1 − νC)/(EC·hC) + (1 − νB²)/(2·EB·hB) + H²/(DC + DB) ] / (αB − αC)²
H  = hB/2 + h + hC/2
DC = EfC·hC³ / [12·(1 − νC)]      DB = EfB·hB³ / [6·(1 − νB²)]
```

N = cycles to failure. Index B = board, C = component. E = Young's modulus in tension, Ef = in flexure, ν = Poisson's ratio, h with an index = thickness, h alone = joint height, α = in-plane CTE (board: along the package diagonal). C1 does not depend on the board and cancels when comparing boards for one part and temperature cycle. For absolute cycles, fit it to life data on several thicknesses.

<!-- rule: SJT-04 -->
### Choose the Board Expansion for the Critical Package
- **Action**: Treat CTE and stiffness of the board as design values. With ceramic or chip-scale packages or directly mounted chips, set a CTE target from the package before you choose laminate and stackup.
- **Limit / Target** (measured range): FR-4 type boards run from 12 to 22 ppm/°C, in one survey up to about 25, and from 10 to 30 GPa, so no handbook value will do: [reliability-and-dfr.md](./reliability-and-dfr.md).
- **Conditions**: Under a large BGA with many pads and vias the board can expand 1 to 2 ppm/°C more than in an empty area.
- **Exceptions / Trade-offs**:
  - A nonwoven aramid layer at the surface can match area-array parts. In mobile phones it gave chip-scale packages up to three times the joint life of FR-4 with resin-coated foil. It showed no cracks after more than 1000 cycles from −40 to +125°C; unreinforced build-up layers commonly crack.
  - Side effects of aramid, and low-expansion metal cores: [laminate-selection.md](./laminate-selection.md).
- **How to Check**: The stackup file holds a measured or calculated x and y CTE for this construction, best from a coupon that copies the area under the critical package. SJT-02 uses this value.

<!-- rule: SJT-05 -->
### Direction of Rectangular Parts
- **Action**: For long life in temperature cycling, lay the long axis of chip resistors, chip capacitors and resistor networks along the board direction (x or y) with the lower CTE.
- **Limit / Target** (measured range): x and y often differ by a couple of ppm/°C, at most by almost 5 (about 16 against 21 ppm/°C).
- **Exceptions / Trade-offs**: If routing, the direction of the solder wave ([reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md)) or bending at a tab asks for another direction, decide which risk is greater.
- **How to Check**: The fab or a coupon gives CTE in x and y. List rectangular parts whose long axis follows the higher value, with the reason for each.

<!-- rule: SJT-06 -->
### Ceramic Packages
- **Action**: Do not put a ceramic BGA with a body larger than the limit on an organic board. For larger ones take a column grid array, socket, connector, or a BGA with a laminate substrate. Use leadless ceramic chip carriers only on a board whose CTE matches the ceramic.
- **Limit / Target** (rule of thumb): Ceramic BGA body up to about 32 × 32 mm (1.26 × 1.26 in).
- **Conditions**: Ceramic matches the chip, not the board. Leadless carriers fail quickly on ordinary boards even in mild temperature cycling (SJT-02). Columns take up the mismatch better than balls.
- **Exceptions / Trade-offs**: Columns are high-lead solder (90 to 95% lead), sometimes with a copper spiral, and do not melt in reflow. Protect them in handling.
- **How to Check**: No ceramic package with balls exceeds the limit. The calculated mismatch of each leadless carrier to this board gives the required life.

<!-- rule: SJT-07 -->
### Grid-Array Packages: Compare Before Choosing
- **Action**: Compare grid-array candidates using the table, starting with system-critical parts.
- **Limit / Target** (rule of thumb): By default, limit qualification transfer to the documented example. Candidate distance to neutral point is 10–20% smaller (inclusive) than the qualified package's, with identical materials, construction and other design values. Other reductions (e.g. 5% or 25%) need separate evidence. Assess larger distances fully.
- **Conditions**: BGA, chip-scale and column packages pose higher risk than flexible leads that absorb mismatch.
- **Exceptions / Trade-offs**: Finer pitches are common in portable and telecom products. With lead-free solder, distance to neutral point can change acceleration from test to field.
- **How to Check**: Compare every row. Obtain body and die sizes, ball map, test board, pad vias (none, open or filled) and cycle from the maker.

| Feature | Effect on joint life | Prefer |
| :--- | :--- | :--- |
| Distance from package center to outermost ball (distance to neutral point) | Larger distance, more strain | Smaller body |
| Ball size and stand-off | Smaller balls and pads shorten joints and life. Simulated characteristic life (63.2% failed) was 6231 cycles with 35 mil (0.89 mm) balls, 4806 with 30 mil (0.76 mm) | Larger ball, coarser pitch |
| Pitch | High-reliability products use 0.8 to 1.27 mm (31 to 50 mil) | That range where temperature and mechanical cycling are severe |
| Die in a plastic BGA | A die large for its package strains the balls more | Smaller die for the same body |
| Balls under the die | The chip restrains the substrate; strain is worst at its edge | None under the die edge; under the die core only extra power, ground or thermal balls, whose loss does no harm |
| Corner balls | Can also fail early in large organic packages | Ball map without them, see [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md) |

<!-- rule: SJT-08 -->
### Flip-Chip BGAs: Lid and Underfill
- **Action**: Choose the lid of a flip-chip BGA for warpage and joint life as well as heat. Ask the maker for data of the mounted package, not only the free one. Compare the Tg of its underfill with the hottest temperature of the product.
- **Conditions**: Underfill spreads the strain between chip and substrate. Its Tg is typically about 70 to 100°C, and above it the stiffness falls by orders of magnitude. The bumps inside the package can then fail early.
- **Exceptions / Trade-offs**:
  - Too stiff an underfill strains the chip and can peel its layers. Too soft a one endangers the bumps, but can reduce warpage and help the balls.
  - Underfill between bare chip and board: [dfa-and-assembly.md](./dfa-and-assembly.md).
- **How to Check**: The maker states lid type, underfill Tg and warpage over temperature. If product or test goes above that Tg, the life analysis covers bumps and balls, with temperature-dependent material data.

| Lid | Strength | Weakness |
| :--- | :--- | :--- |
| Heat spreader plus stiffener | Spreads heat, reduces warpage, robust in handling | More assembly steps |
| One-piece lid | Simple to make | Usually thinner; package stiffness must be measured |
| Stiffener only, bare die | No resistance between chip and spreader, for very high power | Bare chip |

Copper lids conduct best but expand much. AlSiC expands less, is slightly stiffer and conducts about as well as aluminum (180 to 200 W/m-K).

<!-- rule: SJT-09 -->
### Alloy 42 Leads
- **Action**: If a part with Alloy 42 leads will see many temperature cycles, prefer another lead material. If you must use it, include the mismatch between lead and solder in the life assessment, and in harsh environments demand leads without offset or rotation on their pads.
- **Limit / Target** (material data): CTE of Alloy 42 about 4 ppm/°C, copper about 17, solder about 24.
- **Conditions**: The stress between lead and solder adds to that between part and board. SOT and SOD parts failed in harsh automotive use, TSOPs in desktop computers, with tin-lead and lead-free solder. Placement to IPC Class 3 may not be enough.
- **How to Check**: Look up the lead material of every SOT, SOD and TSOP. Each one of Alloy 42 has a life assessment, and in harsh use a placement note on the assembly drawing.

<!-- rule: SJT-10 -->
### No BGAs Back to Back, and Parts Behind Large Packages
- **Action**: Avoid even partial overlap when both opposing packages are BGAs or other critical leadless parts. If unavoidable, offset them, share no through vias and prove life by temperature cycling.
- **Limit / Target** (rule of thumb): Reported fatigue life losses reach 50% or a factor of two to three. Assume one third of single-sided life pending test.
- **Conditions**: Single-sided boards bend like bimetal strips, relieving joints. Opposing packages suppress bending according to their stiffness relative to the board. Lead-free solder offers no relief.
- **Exceptions / Trade-offs**:
  - For small noncritical parts such as capacitors behind large packages, include them in cycling qualification. The offset and separate-via conditions above do not apply to these pairs. On cooling, a low-expansion package restrains its side. Extra shrinkage opposite can cause cracks. Second reflow can leave residual stress.
  - Shared through vias stiffen the pair further.
- **How to Check**: Overlay both sides. For each overlapping critical pair verify justification, offset, separate through vias and life report. Check cycling coverage of small parts separately.

| Lead-free chip-scale package, measured | One side | Mirrored | Loss |
| :--- | :--- | :--- | :--- |
| Single die | 1348 cycles | 610 cycles | 55% |
| Stacked dies | 976 cycles | 544 cycles | 44% |

<!-- rule: SJT-11 -->
### SMD or NSMD Pads: Joint Life and Shock
- **Action**: Keep NSMD board pads as the default, except on flex (FPT-14). Consider SMD board pads where drop, shock or vibration dominates, above all with lead-free solder, and then prove life in temperature cycling too. How to draw them is in [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md).
- **Limit / Target** (measured example): In a tin-lead BGA test, SMD boards lasted 15 percent longer in temperature cycling. Their joints were 22.2 mil (0.56 mm) high, against 20.8 mil (0.53 mm) with NSMD.
- **Conditions**: On SMD (solder mask defined) pads the mask covers the pad edge, on NSMD pads solder wets it. Stiff lead-free joints can pull a pad and the resin under it out of the board, at the corners first. The mask over an SMD pad holds it down.
- **Exceptions / Trade-offs**: The sources disagree on temperature cycling. One says SMD pads tend to shorten life; the test above shows the opposite, explained by the taller joint. NSMD is preferred for quality, because shifted mask gives joints of uncontrolled shape. So neither choose SMD for longer cycling life nor expect it from NSMD alone. Other points on SMD, such as shared copper or immersion silver, are in the footprint file above.
- **How to Check**: For each BGA the file names pad type and dominant load. Each SMD choice made for shock has a shock and a cycling result on boards with those pads.

<!-- rule: SJT-12 -->
### Joint Height and Attach Area
- **Action**: Before you change the pad diameter of a BGA or chip-scale part, calculate the joint height. If the corner joints are highly strained, also check that the soldered area suffices.
- **Limit / Target** (physical limit): Formula below. A taller joint lowers the strain. A larger area lowers the stress and lengthens the crack path.
- **Conditions**: Valid for parts light enough to leave barrel-shaped joints, such as plastic BGAs and chip-scale packages.
- **Exceptions / Trade-offs**: The two aims conflict: a larger board pad gives more area but a flatter joint. Stay within the ratio of board pad to package pad in [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md). Attachment with flux only gives a lower joint.
- **How to Check**: Solve the formula for the drawn pad and for the pad at its fabrication tolerance limits. Neither height is below the one behind the life data.

```
V = (π·h/6) × [h² + 0.75·(b² + c²)]
```

h = joint height, b = wetted diameter of the board pad, c = wetted diameter of the package pad, V = ball volume plus solder volume of the paste. Solve for h with a goal-seek function. Example without paste, 0.60 mm ball, 0.50 mm package pad: h is 0.40 mm with a 0.50 mm board pad and 0.42 mm with a 0.45 mm board pad.

<!-- rule: SJT-13 -->
### Silver Content of SAC Solder
- **Action**: Choose the silver content by the dominant load: low silver such as SAC105 (1% silver) for dropped products, 3 to 4 percent for temperature cycling. Project test data to the real use first.
- **Limit / Target** (measured examples): SAC105 stands 1.2 to 1.7 times the drops of SAC305 by the text of one source, at most about 1.4 by its chart. Temperature cycling: see the table.
- **Conditions**: Life in cycling rises linearly from 1 to 4 percent silver. The slope differs tenfold between parts and tests, and falls with larger CTE mismatch and harsher tests. A longer dwell also cost life.
- **Exceptions / Trade-offs**: Over open microvias in pads, solder voids grew below 3.5 percent silver in a simulation. With low-silver solder, fill such vias with copper or check voids on a test build: [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md) (VFP-27). SAC305 as usual choice, melting ranges: [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md).
- **How to Check**: The assembly note names the alloy of paste and balls. The silver content follows the dominant load or has a reason. A change from SAC305 rests on test data of a similar part. Low-silver joints over open microvias have been X-rayed.

| Part and test (cycles read from charts) | Cycles at low silver | Cycles at high silver |
| :--- | :--- | :--- |
| 680-ball plastic BGA, 0/100°C, 30 min dwell | 4200 (1%) | 6450 (4%) |
| 2512 resistor, 0/100°C, 10 min dwell | 2300 (1%) | 3750 (4%) |
| 2512 resistor, 0/100°C, 60 min dwell | 1900 (1%) | 2900 (4%) |
| Flip chip, −40/125°C | 350 (1%) | 650 (4%) |
| 84-ball chip-scale BGA, 0/100°C | 6900 (1.5%) | 11500 (3.5%) |
| 84-ball chip-scale BGA, −40/125°C | 1600 (1.5%) | 2450 (3.5%) |
| 192-ball chip-scale BGA, 0/100°C | 4900 (1.2%) | 6200 (3.7%) |
| 192-ball chip-scale BGA, −40/125°C | 950 (1.2%) | 1300 (3.7%) |

<!-- rule: SJT-14 -->
### Mixed Tin-Lead and Lead-Free Joints
- **Action**: Match lead-free balls and terminals to SAC paste and tin-lead ones to tin-lead paste. Conservative production rule: exclude lead-free balls with tin-lead paste even after study.
- **Limit / Target** (physical limit): Tin-lead alloy components limit the peak to about 220°C, so lead-free balls may not melt fully.
- **Conditions**: Complex boards may require mixed alloys. For lead-free components assembled with tin-lead paste, the source reports no validated conversion from temperature cycling to field life. Bend and shock data for mixed joints are scarce.
- **Exceptions / Trade-offs**: When studying mixed joints:
  - Full ball melting and dissolution improved reliability in some tests. Consistency depends on peak, time above liquidus and ball-to-paste volume ratio.
  - Finer pitch increases sensitivity. Assess average joint composition from ball, paste and pad sizes.
- **How to Check**: Check terminal finishes, ball alloys, paste and moisture levels in build records. For other unavoidable mixes require part-specific process, cycling and mechanical strength data.

<!-- rule: SJT-15 -->
### Bismuth Solder
- **Action**: With tin-bismuth solder keep lead out of the joint: no tin-lead HASL, no tin-lead on leads, no lead-bearing balls or columns. Do not use it for products that run hot, such as most automotive electronics.
- **Limit / Target** (physical limit): Eutectic tin-bismuth melts at 138°C. With lead it can form an alloy that melts at 96°C.
- **Conditions**: The risk grows as joints get smaller. Bismuth solders are also brittle. Other limits: [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md).
- **How to Check**: Board finish, terminals and balls of every joint made with it are declared lead-free. The hottest joint temperature stays well below 138°C.

<!-- rule: SJT-16 -->
### Gold in the Joint
- **Action**: Keep the gold share of every finished joint below the limit. Count the gold on the board pad and on the part. If leads have a thick gold finish, have it removed by hot solder dipping before assembly.
- **Limit / Target** (rule of thumb): Default below 2 percent by weight, which most experts hold to be safe. Another passage puts the start of embrittlement at 3 to 5 percent for eutectic tin-lead solder.
- **Conditions**: Gold dissolves completely in reflow and stays in the joint as brittle compounds. At fine pitch, pad and solder shrink but gold thickness hardly does, so its share rises.
- **Exceptions / Trade-offs**:
  - Gold leads occur on ceramic DIPs, metal cans, relays and optical parts. Dipping can damage them, costs money and adds lead diameter, so check the hole size.
  - In wave soldering the gold washes into the bath, which must be monitored.
  - Gold thickness on the board: [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md).
- **How to Check**: For the joint with the least solder, the assembler calculates the gold share at the greatest specified gold thicknesses. The parts list marks gold-plated leads with "pre-tin".

<!-- rule: SJT-17 -->
### Number of Soldering Heats
- **Action**: Plan the assembly so that each pad sees as few soldering heats as possible, with a short time above the melting point. Have the assembler report every change of reflow profile or site.
- **Limit / Target** (measured example): 1206 resistors on FR-4 with tin-lead solder lost more than half their life when the first IMC layer grew from 1 to 2.5 µm: about 1700 cycles at 0.95 µm, 920 at 1.4 µm and 660 at 2.5 µm, read from a chart.
- **Conditions**: Every joint needs an IMC layer, also a laser-soldered one. But it is brittle, grows with each heat, and cannot be removed.
- **Exceptions / Trade-offs**:
  - Thinnest is not always best. In vibration, BGA joints had an optimum near 1.2 µm (181 h) and failed after 23 h at 0.8 µm and 30 h at 2.05 µm. Do not carry these trends over to other parts.
  - Replacing a part on the bottom of a double-sided board gives its pads five heats: two reflows, removal, cleaning the site, soldering. A repaired joint is less reliable than a good first one. How often a part may be replaced is in [prototype-bring-up-and-rework.md](./prototype-bring-up-and-rework.md).
- **How to Check**: Count the heats per board side in the assembly plan, with one repair included. The profile record gives the time above melting, and the contract asks for notice of changes.

<!-- rule: SJT-18 -->
### Voids From Heat Aging on Copper Finishes
- **Action**: If a board with OSP, or a package with solder pre-applied on copper, runs hot for years and can also be shocked, plan shock tests on heat-aged samples, or choose a finish with a nickel barrier that has itself passed a shock test. Do not use electroplated nickel/gold: [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md).
- **Limit / Target** (rule of thumb, not validated): A = 145590 × √t × exp(−45413 / (8.314 × T)), with A = voided share of the joint interface, t = days, T = temperature in kelvin. Half the interface is voided after about 16 years at 50°C, two months at 100°C, or ten days at 125°C.
- **Conditions**: Without nickel, copper moves fast into the solder and leaves voids at the interface. Data are too few to confirm the formula, and its curves cover 100 to 150°C, so 50°C is extrapolated. Use it only to compare temperatures.
- **Exceptions / Trade-offs**:
  - Package joints with pre-applied solder are up to twice as strong as ENIG when new, but can lose this with heat. One group saw aged lead-free joints fail early in shock. Another saw no brittle failure in aged tin-lead joints at lower shock, but with fewer voids: this does not clear lead-free joints. Tests reach about 1500 G for handheld products, 500 G for servers.
  - Pre-applied solder must not stand higher than the solder mask, or the part may not align.
- **How to Check**: Compare the joint temperatures of the candidates with the formula. A = 0.5 is an example, not a safe limit. For years of heat and a shock requirement, the test plan has aged samples with this finish on board and package, or a nickel finish other than electroplated nickel/gold has passed a shock test.

<!-- rule: SJT-19 -->
### Voids and Microvias at BGA Joints
- **Action**: Treat voids as a risk when large, many, close together, or touching the bond to a pad. Judge place before size. Reduce the expected life of a wafer-level package that has microvias beside its pads until test data say otherwise.
- **Conditions**: Voids are trapped flux gas. One in the fatigue crack path does more harm than a larger one elsewhere. In a simulation of a wafer-level package, a microvia of 0.1 to 0.15 mm (4 to 6 mil) beside the joint raised the strain in the solder, slightly more with tin-silver than with tin-lead. The via itself stayed below the strength of its copper. The loss of life was not given.
- **Exceptions / Trade-offs**: Vias in pads, and copper fill as the cure, are in [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md). The accept limit for BGA voids is in [dft-and-bringup.md](./dft-and-bringup.md).
- **How to Check**: The X-ray or section report gives size, number and position of voids. None near a pad surface was passed on its percentage alone. For wafer-level packages the life data come from a board with the same microvias.

<!-- rule: SJT-20 -->
### Raise the Resonance of the Board
- **Action**: Estimate the lowest resonance of the mounted board and bring it well above the shock and vibration it will see. Restrain more edges, clamp rather than support them, add support points or ribs, stiffen or thicken the board, or remove mass.
- **Limit / Target** (calculated example): See the table. The board is not described: use only the ratios.
- **Conditions**: Most vibration damage arises at the lowest resonance, where the board moves most: cracked joints, broken leads, wires, traces and connector contacts. Weak but lasting vibration, as from a motor, is enough.
  - Resonance ∝ √(D / ρ), with ρ = mass of the assembled board per area and D = E·t³ / [12·(1 − ν²)] = bending stiffness; E = modulus, t = thickness, ν = Poisson's ratio of the board.
  - Movement at the center ∝ G / f², with G = acceleration of the board and f = resonance. G is the input acceleration times the amplification, which grows roughly as √f.
- **Exceptions / Trade-offs**: A thicker, stiffer board shortens joint life in temperature cycling (SJT-01). If the mounting cannot change, use a spring-loaded or clamping guide instead of a loose one, or snubbers across the board surface.
- **How to Check**: Class each edge as free, supported (cannot move out of plane but can turn) or clamped (can do neither). A modal analysis or a sweep on a shaker gives the lowest resonance, and it lies above the range in the vibration requirement or the joints pass the vibration test.

| Same rectangular board | Lowest resonance |
| :--- | :--- |
| Three edges clamped, one free | 128 Hz |
| Two opposite edges clamped, two free | 67 Hz |
| Three edges supported, one free | 53 Hz |
| Two opposite edges supported, two free | 30 Hz |

<!-- rule: SJT-21 -->
### Where to Place Large Parts Under Vibration
- **Action**: Keep large and critical parts away from the board center and from clamped edges. On a board held at two opposite clamped edges, put them a quarter of the way in from either clamped edge.
- **Limit / Target** (physical limit): With X = distance from one clamped edge and B = distance between the clamps, bending is zero at X = B/4 and 3B/4. It is greatest at the clamps and at B/2. It stays below half its peak from B/6 to B/3 and from 2B/3 to 5B/6.
- **Conditions**: The limit holds for two opposite edges clamped, two free, at the lowest resonance. The curvature of the board stretches the joints and follows cos(2πX/B). Tests confirmed that first failures are as likely near the clamps as at the center. The outer rows of a package are stretched most.
- **Exceptions / Trade-offs**: With other mountings, take the center as the most strained place unless an analysis shows another one.
- **How to Check**: Between two clamped edges, draw the bands on the placement: large BGAs, ceramic packages and heavy parts lie inside them. With other mountings, none stands at the center. Strain analysis or a vibration test covers each exception.

<!-- rule: SJT-22 -->
### Clamps and Ribs
- **Action**: Hold a board that sees vibration with clamps or screws to the chassis, or fix rigid ribs to it. If two opposite edges are clamped, run each rib from one clamped edge to the other, never parallel to them.
- **Conditions**: The rib must be bonded, bolted or riveted to the board. Under vibration the joints fail by high-cycle fatigue, after tens of thousands to millions of cycles.
- **Exceptions / Trade-offs**:
  - Metal clamps, screws and ribs are conductors. They must not cross or shorten an isolation barrier, and need clearance to copper and parts: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md) (CLR-07, CLR-08, CLR-21).
  - A rib parallel to the clamps does not resist the bending. Its mass only lowers the resonance and increases the movement.
  - Attachment of stiffeners, and supports: [placement-and-floorplanning.md](./placement-and-floorplanning.md).
- **How to Check**: Between two clamped edges, every rib reaches from one to the other. In the analysis the lowest resonance rises with the ribs. In the 3D model, metal mounting parts keep their clearance and stay out of isolation gaps.

<!-- rule: SJT-23 -->
### Estimating the Allowed Deflection
- **Action**: For a leaded or ceramic part near the board center, calculate the deflection it can stand and compare it with the expected movement of the board. This is a first approximation.
- **Limit / Target** (rule of thumb): δ = 0.00022 × B / (c × t × √L), all in inches. δ = deflection at the center that the part stands for about 10 million reversals in sinusoidal vibration or 20 million in random vibration. B = length of the board edge parallel to the part, L = length of the part, t = board thickness.
- **Conditions**: c = 1.0 for a DIP or a pin grid array with four rows, 1.26 for a DIP with side-brazed leads, 2.25 for a leadless ceramic chip carrier. A larger c means a part that stands less.
- **Exceptions / Trade-offs**:
  - Work in inches and convert the result. The published factor for millimeters gives a wrong result.
  - Compliant leads stand about twice the deflection of comparable stiff ones, so prefer them where movement is large.
  - No c is given for plastic BGAs. Test them.
- **How to Check**: Example with 8 in edge, 2 in part, 0.062 in board: a DIP stands 0.020 in (0.51 mm), a leadless ceramic carrier 0.009 in (0.23 mm). The movement from vibration analysis or an accelerometer is below δ.

<!-- rule: SJT-24 -->
### Board and Chassis Together
- **Action**: Design the chassis, tray or enclosure together with the board. Keep their resonances apart, and add chassis frames, struts or stiffeners where the board is strained most.
- **Conditions**: If both resonate at one frequency, joints can be overstrained and break in a brittle way.
- **How to Check**: The analysis or a shaker test lists the resonances of both, and none coincide. On a prototype in its real chassis, measure movement with accelerometers and strain at the critical packages with gauges (SJT-27, SJT-28).

<!-- rule: SJT-25 -->
### Warped Boards in a Card Cage
- **Action**: Limit bow and twist of boards that slide into a card cage. If a warped board must be fitted, clamp it down gradually.
- **Conditions**: Flattening a warped board loads its joints quickly, which can crack them. A strongly warped board may not fit.
- **Exceptions / Trade-offs**: Causes of warpage are in [stackup-and-materials.md](./stackup-and-materials.md), limits for bow and twist in [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md).
- **How to Check**: The drawing has a bow and twist limit that suits the guides. Strain at the largest BGA, measured while such a board is clamped in, meets SJT-27.

<!-- rule: SJT-26 -->
### Find Every Step That Bends the Board
- **Action**: List the steps in assembly, test, installation and shipping that bend or jolt the board. Measure strain and strain rate at the critical packages in each, and compare them with bend data of that package or SJT-27.
- **Limit / Target** (typical values, read from a schematic chart): See the table. The faster the strain, the less of it the joints stand. Above about 5000 µε/s the solder hardly yields and passes the load to the brittle interface, which can break.
- **Conditions**: Packages and joints are weaker than the board, so an undamaged board proves nothing. BGAs with many balls, fine pitch or a flex substrate are most fragile.
- **Exceptions / Trade-offs**: For shock, the text of the source gives about 100,000 µε/s, its chart up to ten times more. Fixtures: [dft-and-bringup.md](./dft-and-bringup.md). Connector pressing: [connectors-press-fit-and-hardware.md](./connectors-press-fit-and-hardware.md). Heat sink load: [thermal-management.md](./thermal-management.md).
- **How to Check**: Every step of the table that applies, and separation from the panel, has a strain record (IPC/JEDEC-9704, confirm the current revision) or a written reason why nothing bends.

| Step | Strain rate, µε/s | Test that represents it |
| :--- | :--- | :--- |
| Fitting connectors, daughter cards and heat sinks; slow handling | 10 to 1000 | Bend test |
| In-circuit test, automatic fitting machines | 15,000 to 30,000 | Between bend and shock |
| Shipping, drops, jolts in handling | 100,000 to 1,000,000 | Shock or drop test |
| Card-cage installation, repeated key presses | Not stated | Measure; cyclic bend for keys (SJT-30) |

<!-- rule: SJT-27 -->
### Board Strain Limit Near a BGA
- **Action**: For production use package bend tests and line data. Pending those, screen corner strains against the sample limit below.
- **Limit / Target** (rule of thumb, one company's sample guideline): ε = √(2.35 / t) × [550 + 2,200,000 / (SR + 4000)], with ε = largest allowed absolute principal strain in µε, t = board thickness in mm, SR = strain rate in µε/s.
- **Conditions**: Use anti-alias and digital filtering to suppress noise. For consecutive signed maximum principal strains s in µε, SR = abs(s₂ − s₁) / elapsed seconds. The source provides no peak window.
- **Exceptions / Trade-offs**: The formula and curves allow more strain on thinner boards despite a contrary caption. Thin boards bend further under equal force. BGA joints only (ceramics, SJT-32).
- **How to Check**: Conservative screen: for each peak of abs(s), use the highest SR from the recorded loading event's onset through that peak. Require peak < ε. Without sample timing or defined loading intervals leave pairing unverified. For production obtain the test's pairing method. Confirm current IPC/JEDEC-9704 sample limits.

Largest strain in µε, calculated from the formula:

| Board thickness | 1000 µε/s | 5000 µε/s | 10,000 µε/s | 50,000 µε/s | 500,000 µε/s |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 0.8 mm (31 mil) | 1700 | 1360 | 1210 | 1010 | 950 |
| 1.0 mm (39 mil) | 1520 | 1220 | 1080 | 910 | 850 |
| 1.55 mm (61 mil) | 1220 | 980 | 870 | 730 | 680 |
| 2.35 mm (93 mil) | 990 | 790 | 710 | 590 | 550 |
| 3.15 mm (124 mil) | 860 | 690 | 610 | 510 | 480 |
| 4.0 mm (157 mil) | 760 | 610 | 540 | 450 | 425 |

<!-- rule: SJT-28 -->
### Where to Put the Strain Gauge
- **Action**: Put the gauge on the board right beside the corner of the package, or on the other side directly below the outermost corner joint. Do not judge the joints by a gauge below the package center.
- **Limit / Target** (simulated example, read from a chart): On a 2.35 mm (93 mil) board the gauge below the center showed only about 40 percent of the strain below the corner joint. The gauge beside the package, 11.25 mm (0.44 in) from the joint, showed about 90 to 95 percent.
- **Conditions**: The center reading follows the bending of the whole assembly, not the critical corner joint.
- **Exceptions / Trade-offs**: For four-point bend tests IPC/JEDEC-9702 asks for three gauges: below the corner joint, below the center, and beside the package. Confirm the current revision.
- **How to Check**: The strain report shows the gauge positions, and the placement leaves a free spot beside one corner of each critical BGA, or below it on the other side.

<!-- rule: SJT-29 -->
### Pad Cratering and Strain Soon After Reflow
- **Action**: On lead-free boards, avoid steps that bend the board soon after reflow. If one is needed, measure its strain on freshly soldered boards and look for pads torn out of the laminate.
- **Conditions**: Cratering means that the joint tears the pad and the resin below it out of the board. Lead-free joints are stiffer and keep more stress from the hotter reflow, and the usual phenolic-cured laminates are more brittle than dicy-cured FR-4. The stress may fade with time.
- **Exceptions / Trade-offs**: Tin-lead joints are also weakest in the first days, above all on ENIG (SJT-37). The sources give neither a strain limit for cratering nor a waiting time. Counter it with SMD pads (SJT-11) and lower strain. The test standard is IPC-9708, confirm the current revision.
- **How to Check**: The process plan shows time and strain between reflow and the first bending step. After a bend or shock test, sections of the corner pads show no cracks below the pads.

<!-- rule: SJT-30 -->
### Repeated Small Bending
- **Action**: Where the board is pressed or flexed repeatedly, for example under a keypad, support it against bending, or prove the BGAs in that area with a cyclic bend test.
- **Conditions**: Each small deflection adds damage until joints crack. Thin boards in handheld products suffer most. Many runs on an in-circuit tester can do the same to large server and network boards.
- **How to Check**: Mark keys and other points of repeated load on the placement. No BGA lies there without support or a result to JESD22-B113 (confirm the current revision) for the expected number of presses.

<!-- rule: SJT-31 -->
### Mechanical Test and Pass Limit
- **Action**: Choose the board-level test by the load, and write your own pass limit into the plan.
- **Limit / Target** (standard values, confirm against the current revisions): See the table.
- **Conditions**: The bend standards give no pass limit, because each package and board is considered unique. Bend tests do not replace shock tests: in shock, joints fail at lower strain and can fail elsewhere.
- **Exceptions / Trade-offs**: Shock levels by end use: [reliability-and-dfr.md](./reliability-and-dfr.md). Full list of standards: [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md).
- **How to Check**: Each load of SJT-01 and SJT-26 that applies has a test and a numerical limit in the plan, and the limit has a source, such as a measured strain with margin.

| Load | Standard |
| :--- | :--- |
| One-time bending, four-point | IPC/JEDEC-9702 |
| Bending at one point, better for area arrays | IPC/JEDEC-9707 |
| Repeated bending | JESD22-B113 |
| Strain measurement in production | IPC/JEDEC-9704 |
| Pad cratering | IPC-9708 |
| Drop of handheld products | JESD22-B111: 1500 G, 0.5 ms, half-sine pulse |
| Shock of a subassembly | JESD22-B110; guidelines in IPC/JEDEC-9703 |
| Vibration and shock, military | MIL-STD-810, methods 514 and 516 |

<!-- rule: SJT-32 -->
### Ceramic Capacitors and Other Bend-Sensitive Parts Near Edges, Tabs and Holes
- **Action**: Keep multilayer ceramic capacitors (MLCC) away from every place where the board bends: breakaway tabs, scored and other separated edges, slots, mounting holes. Do the same for high-tolerance resistors, voltage references and small chip-scale packages.
- **Limit / Target** (rule of thumb): MLCC at least 200 mil (5.1 mm) from the perforation holes of a tab. This is about twice the distance for other parts, which is in [panelization-and-board-outline.md](./panelization-and-board-outline.md).
- **Conditions**: Measure from the edge of the holes, not from the board outline. Snapping off a tab can crack the brittle ceramic; the part fails at once, or much later when moisture has entered. Bending shifts the value of a precise resistor.
- **Exceptions / Trade-offs**:
  - The 200 mil apply to tab perforations. For scored edges and slots the sources give no figure. At mounting holes the general keepout for all parts is the least, but no crack limit: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md) (CLR-20). Ask the capacitor maker and the assembler for the distance that prevents cracks.
  - If there is no room, move the tab, use a part of SJT-33, or separate the boards with a method that bends less ([panelization-and-board-outline.md](./panelization-and-board-outline.md)).
  - Chip resistors of ordinary tolerance are robust. MLCC also crack in fast heating or cooling: [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md).
- **How to Check**: Draw a 200 mil keepout for MLCC around each group of perforation holes, on both sides, and run DRC for part bodies. An MLCC inside it is a type of SJT-33 and still keeps the distance of other parts. For each scored edge, slot and mounting hole, the nearest sensitive part keeps the distance the assembler or part maker confirmed, at a mounting hole never less than the general keepout.

<!-- rule: SJT-33 -->
### Capacitors That Stand Bending
- **Action**: Where the board can bend and an MLCC must stay there, do not use a standard one. Use an open-mode (floating-electrode) type, or one with flexible terminations for more margin.
- **Limit / Target** (rule of thumb, take the real value from the data sheet): Bending of the board stood by the part: up to about 2 mm (80 mil) for open-mode, about 5 mm (0.2 in) for flexible terminations.
- **Conditions**: In a cracked standard part, neighboring electrodes can touch and short the two nets. Open-mode parts are built so that a crack is less likely to short both ends. Flexible terminations keep the stress out of the ceramic.
- **Exceptions / Trade-offs**: They lower the risk of a short but do not remove it: keep the distance of SJT-32 where possible.
- **How to Check**: List every MLCC in an area that bends or closer than SJT-32 allows. Its part number is an open-mode or flexible-termination type, and the bending limit in its data sheet is above the expected bending.

<!-- rule: SJT-34 -->
### No Lasting Load on Solder Joints
- **Action**: Never let solder joints carry a constant force. Hold weight, cable pull and spring force with screws, brackets, clips or the housing. Do not use the board as the frame for transformers, large inductors, power supplies or big modules.
- **Conditions**: Solder creeps under constant load until it breaks. Through-hole joints have failed this way too, some within workmanship rules but with too little fill. Usually only its joints hold a surface-mount part, while a through-hole pin carries part of the load. Weak surface-mount joints pass electrical test and fail later.
- **Exceptions / Trade-offs**: Metal holders need clearance and insulation (SJT-22, SJT-35). Heat sink clamping: [thermal-management.md](./thermal-management.md). Board support: [placement-and-floorplanning.md](./placement-and-floorplanning.md). Potting with voids or uneven density can damage surface-mount joints, above all at large parts such as BGAs: [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md).
- **How to Check**: For each heavy part, connector, spring contact and heat sink, the path of its force to the chassis does not run through solder alone.

<!-- rule: SJT-35 -->
### Staking and Clips
- **Action**: Reserve space for adhesive, clips or brackets. For shock or vibration bond large surface-mount parts.
- **Limit / Target**: On coated boards under shock or vibration add support above ¼ oz (about 7 g) per lead (rule of thumb). Confirm table against current IPC-A-610.
- **Conditions**: Adhesive must visibly bond part and board, avoid pads, leads and end caps before soldering and remain harmless through processing and service. Clips contact both ends at the sides and enclose the center of gravity. Ends may protrude.
- **Exceptions / Trade-offs**:
  - Coating supports only mild shock and vibration. Thin para-xylylene (type XY) always requires staking or bonding.
  - Insulate exposed metal component bodies, clips and brackets from underlying circuitry. Maintain the minimum electrical clearance between each pad and any uninsulated component body. Keep metal hardware out of isolation gaps. See [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md) (CLR-07, CLR-22).
  - On uncoated boards no weight cutoff is given. For shock or vibration default to supporting heavy parts regardless of weight per lead unless tested successfully under specified loads. This alternative applies only to uncoated parts without a separate bonding requirement. Other through-hole parts generally need adhesive only in very severe environments.
- **How to Check**: Check coating, loads, weight divided by lead count, drawing space and support notes or applicable test reports. Verify insulation, pad-to-body clearance and isolation gaps. If heavy parts are undefined, request the project's mechanical assessment.

| Axial part | Adhesive |
| :--- | :--- |
| Lying on the board | At least 50% of its length and 25% of its diameter, on one side; not higher than 50% of the diameter |
| Standing | At least 50% of its length and 25% of its circumference |

## Common Pitfalls, Myths & Trade-offs

<!-- rule: SJT-36 -->
### Myth: Copper Leads Are Always Safe
- **Action**: Do not skip the fatigue check because a part has copper leads. For low-profile leaded packages, find the lead stiffness and compare the CTE of part and board.
- **Limit / Target** (measured example): Tin-lead joints of a low-profile SOIC with copper leads failed within one year in a computer.
- **Conditions**: The short leads of flat packages may be too stiff to take up the mismatch.
- **How to Check**: List leaded parts whose body sits low over the board. With many temperature or power cycles, each has cycling data on boards like yours, or a calculation from lead stiffness and CTE.

<!-- rule: SJT-37 -->
### Comparing Strength Data of Packages
- **Action**: Compare bend, pull or shear results only for the same solder, ball size, package finish, pad size and construction, test speed and time since reflow. Do not carry a bend result to another pad size, unless the strain it stood is far above your need.
- **Limit / Target** (measured examples, one data set): The table gives average force to failure in bending. Use only the ranking.
- **Conditions**:
  - A smaller package pad strains the joint more at the same board strain, in a simulation with 0.40 instead of 0.53 mm (16 and 21 mil).
  - Ball shear tests check only the bond between ball and package. Slow tests (0.0001 to 0.0006 m/s) and fast ones (0.01 to 1 m/s) break joints in different ways, and strength usually rises with speed.
- **Exceptions / Trade-offs**: The table clearly favors SAC over tin-lead only on ENIG. On solder on copper they start almost equal, and tin-lead is stronger after 3 weeks. In fast pull and shear tests SAC was moderately stronger but broke more often at the brittle interface. So lead-free is not proven safer in shock.
- **How to Check**: The comparison sheet has a column for each condition in the action. The failure report says where the joint broke: pad torn out, pad to IMC or IMC to solder, each on package or board side, or in the solder itself.

| Package finish | Solder | Within 1 day of reflow, kgf | After more than 3 weeks, kgf | Where it broke on day 1 |
| :--- | :--- | :--- | :--- | :--- |
| ENIG | Tin-lead | 19.0 | 30.7 | In the joint, package side |
| ENIG | Tin-lead with 0.25% copper | 50.9 | Not given | In the joint at the package, or board pad torn out |
| ENIG | SAC305 | 55.4 | 56.1 | Mostly board pad torn out |
| Solder on copper | Tin-lead | 63.8 | 72.5 | Pad torn out on either side |
| Solder on copper | SAC305 | 65.4 | 67.8 | Pad torn out, more on the package side |

## Related Topics

- [reliability-and-dfr.md](./reliability-and-dfr.md): strain formula, life models
- [placement-and-floorplanning.md](./placement-and-floorplanning.md): board support
- [panelization-and-board-outline.md](./panelization-and-board-outline.md): separation, distance of other parts
- [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md): BGA pads
- [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md): finish for shock, gold thickness
- [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md): solder alloys, corner balls
- [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md): isolation, clearance of metal hardware

## Not Covered Here

Little or nothing in the sources; use what is named.
- Distance of ceramic capacitors from V-scores, routed edges, slots and mounting holes: capacitor maker's mounting guide, assembler's rules.
- Natural frequency in Hz from the board's dimensions: modal analysis or shaker test.
- Size and spacing of ribs, smallest offset between overlapping BGAs: analysis or test.
- Strain limit for pad cratering and for ceramic capacitors, waiting time after reflow: part maker's data, your own bend tests.

## Quick Review Checklist

- [ ] The dominant load is named; each choice follows its column or has a reason (SJT-01)
- [ ] Check every large, ceramic or leadless part and investigate corner strain around 1% or higher (SJT-02)
- [ ] Each candidate thickness was judged with its own modulus and CTE (SJT-03)
- [ ] With critical low-expansion packages, x and y CTE are known for this stackup (SJT-04)
- [ ] For long cycling life, rectangular chip parts lie along the lower CTE or have a reason (SJT-05)
- [ ] No ceramic BGA is larger than about 32 mm (1.26 in); leadless ceramic carriers sit on matched boards (SJT-06)
- [ ] By default, transfer qualification by size only for a distance to neutral point 10–20% smaller than the qualified package’s, all else equal. Require separate evidence for other reductions and fully assess larger distances (SJT-07)
- [ ] Underfill Tg of each flip-chip BGA was compared with the hottest temperature; if that is above Tg, the life analysis covers bumps and balls (SJT-08)
- [ ] Parts with Alloy 42 leads are identified and assessed (SJT-09)
- [ ] Avoid overlap of opposing BGAs or other critical leadless pairs. Justify unavoidable overlap, offset the pair, use separate through vias and prove life by temperature cycling. Include small noncritical parts behind large packages in cycling (SJT-10)
- [ ] BGA pads on rigid boards are NSMD, or SMD with a reason; SMD for shock has shock and cycling results (SJT-11)
- [ ] For changed BGA pads, joint height, also at the pad tolerance limits, is not below that behind the life data (SJT-12)
- [ ] Silver content fits the dominant load or has a reason (SJT-13)
- [ ] No lead-free balls with tin-lead paste in production. Other mixes have part-specific data (SJT-14)
- [ ] No lead and no high service temperature with tin-bismuth solder (SJT-15)
- [ ] Gold is below 2 percent by weight in the smallest joints, and thick gold on leads is removed (SJT-16)
- [ ] Soldering heats per side are counted, with one repair (SJT-17)
- [ ] OSP boards, and packages with solder pre-applied on copper, that run hot for years and must stand shock have shock tests on aged samples, or a nickel finish, not electroplated nickel/gold, that passed a shock test (SJT-18)
- [ ] Voids are judged by position too; wafer-level packages beside microvias have matching life data (SJT-19)
- [ ] The lowest resonance lies above the vibration range, or the board passed the test (SJT-20)
- [ ] Under vibration, large parts lie in the quarter-point bands between two clamped edges, away from the center with other mountings, or have an analysis or test (SJT-21)
- [ ] Between two clamped edges, ribs run from clamp to clamp (SJT-22)
- [ ] Metal holders and ribs maintain clearance and cross no isolation barrier. Insulate clips, brackets and exposed metal bodies from circuitry below. Verify minimum electrical clearance from pads to uninsulated bodies (SJT-22, SJT-35)
- [ ] At leaded and ceramic parts near the center, the board moves less than the allowed deflection, calculated in inches; plastic BGAs are tested (SJT-23)
- [ ] Resonances of board and chassis do not coincide (SJT-24)
- [ ] Bow and twist are limited for card-cage boards (SJT-25)
- [ ] Every step that can bend the board has a strain record or a reason (SJT-26)
- [ ] For BGA production use package bend tests, the test’s pairing method and line data. Pending these, check that each absolute corner strain peak falls below the sample limit at the highest rate from documented loading onset through that peak (SJT-27)
- [ ] Strain gauges sit at package corners, not only below the center (SJT-28)
- [ ] No unmeasured bending step follows right after lead-free reflow (SJT-29)
- [ ] No unsupported BGA lies under keys or other points of repeated load, or it passed a cyclic bend test (SJT-30)
- [ ] Each mechanical test has a numerical pass limit (SJT-31)
- [ ] Ceramic capacitors are at least 200 mil (5.1 mm) from tab perforations, or are bend-tolerant types at the distance of other parts; at scored edges, slots and mounting holes the distance of every bend-sensitive part is confirmed (SJT-32, SJT-33)
- [ ] No solder joint carries weight, cable pull or spring force alone (SJT-34)
- [ ] For shock or vibration verify extra support on coated boards above ¼ oz per lead and bonding of large surface-mount parts. Check support or successful load tests for heavy uncoated parts without a separate bonding requirement. Always verify type XY bonding or staking (SJT-35)
- [ ] Under many temperature cycles, low-profile leaded parts have data or a calculation (SJT-36)
- [ ] Strength data were compared only under equal conditions (SJT-37)
