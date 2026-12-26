# Reflow, Wave and Selective Soldering

## When to Read This

- You need the soldering temperatures and times that parts and board must survive.
- You draw paste openings, or a part floats, tilts, stands on end or bridges in reflow.
- You choose wave, selective or pin-in-paste soldering for through-hole parts on a surface-mount (SMT) board.
- A large BGA and its board must stay flat in reflow.

Where to start:
- New lead-free SMT board: SOL-01, SOL-02, SOL-07, SOL-09, SOL-11.
- Mixed board with through-hole parts: SOL-20 to SOL-27.
- Pin-in-paste: SOL-29 to SOL-31.
- Large BGA: SOL-04, SOL-17 to SOL-19, SOL-35.

Terms: alloys are fully liquid above the liquidus, fully solid below the solidus. SAC = tin-silver-copper solder (SOL-13). Primary side = top, where through-hole parts are inserted. Wave side = bottom. Pallet = fixture that carries the board over the wave and shields part of it.

## Core Rules & Quantitative Guidelines

<!-- rule: SOL-01 -->
### Soldering Temperatures Parts and Board Must Survive
- **Action**: Choose parts, connectors and laminate for process peaks. Alloy melting point alone is insufficient.
- **Limit / Target** (standard value as reported, other temperatures are rules of thumb): The cited 260°C limit concerns lead-free reflow exposure of parts. Ask for that rating and confirm peak, time and measurement point against current JEDEC J-STD-020 and part data. The separate wave bath values refer to molten solder and can exceed 260°C.
- **Conditions**: Soldering runs about 20 to 50°C above liquidus to heat heavy parts. Reflow heats whole bodies. Reported peaks lack consistent measurement locations, so profile both bodies and joints. The wave contacts leads, board underside and immersed parts. Primary-side bodies see mainly preheat.
- **Exceptions / Trade-offs**:
  - The sources differ on the usual peak, for SAC 230 to 250°C against 235 to 260°C. Default: rate parts for the top of the range, and let the assembler set the real peak.
  - One source expects parts to survive a little above 260°C. Do not design for that.
  - The laminate can get hotter than these peaks, and rework hotter still. Board temperatures and number of heat cycles: [laminate-selection.md](./laminate-selection.md).
  - Extra lead-free reflow can shorten plated-hole life: [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md).
- **How to Check**: List ratings by step, location and duration in the parts list. Check wave contact against immersion ratings and measured body and joint profiles against corresponding limits. Cover applicable table maxima unless the assembler verifies lower local exposure or solders separately (SOL-15). Leave unmatched ratings unverified.

| Item | Tin-lead (Sn63-Pb37) | Lead-free (SAC unless specified) |
| :--- | :--- | :--- |
| Melting | 183°C | 217 to about 221°C for SAC305 (SAC family about 215 to 223°C) |
| Usual reflow peak | 205 to 235°C | 230 to 260°C |
| Process window read from a chart | 204 to 230°C | 234 to 260°C (SAC305) |
| Wave bath | 245 to 260°C, sometimes up to 270°C | SAC usually needs only 260°C. Some use 260–270°C. The broader 245–270°C range spans alloys and assembly thermal masses. Sn-0.7Cu: 265 ± 10°C, up to 275°C |
| Contact with the wave | 2 to 10 s | 2 to 10 s, longer than for tin-lead |

<!-- rule: SOL-02 -->
### Reflow Profile Limits
- **Action**: Compare heating rate, time above liquidus and cooling rate of the planned profile with the limits of every part, above all ceramic and large plastic ones. Take the target profile from the paste maker and the assembler.
- **Limit / Target** (rule of thumb, lead-free SAC): Default part screening uses 3°C/s heating and 90 s above 217°C. For SAC305, 217°C is the solidus. Count time above liquidus only above 221°C (SOL-13).
- **Conditions**: The soak profile holds one temperature so that the flux works and all parts catch up. The continuous ramp is shorter, but can damage larger plastic and ceramic parts and vias by thermal shock. Thermal mass differs, so no single profile fits all boards.
- **Exceptions / Trade-offs**:
  - Other guidance gives heating and cooling at 1 to 4°C/s, initial heating at 2 to 4°C/s and typically 30 to 60 s or 30 to 90 s above the alloy's liquidus. Confirm the paste maker's threshold and duration.
  - The continuous-ramp drawing puts 30–90 s at peak. Confirm timing with the assembler before using it.
  - SAC also needs cooling at about 1 to 4°C/s: if slower, silver platelets or needles can form and weaken the joint. Cooling faster than a part allows can crack it, above all if ceramic.
  - Lead-free reflow can leave more residual stress, which depends on the cooling rate. Prefer forced convection and several cooling zones to infrared ovens.
  - Vias in pads: with tin-lead solder, a longer soak, lower peak and shorter reflow reduced voids to some extent: [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md).
- **How to Check**: Compare the assembler's measured maximum ramp rates, peak, peak dwell and time above each specified threshold with matching part and paste limits. SAC cooling from peak needs about 1°C/s minimum unless the paste maker accepts slower.

| Stage | Soak profile | Continuous ramp |
| :--- | :--- | :--- |
| Heating | 1 to 3°C/s to 150°C, hold 60 to 120 s, then 1 to 3°C/s to peak | 1 to 3°C/s to peak in 120 to 240 s |
| Peak and dwell | 230 to 260°C for 10 to 20 s | 230 to 260°C for 30 to 90 s as drawn |
| Time above 217°C | 30 to 90 s | Measure between crossings, duration unspecified |
| Cooling | Less than 6°C/s | Less than 6°C/s |

<!-- rule: SOL-03 -->
### Boards for Thermal Profiling
- **Action**: Order extra boards and parts for measuring the profile, one assembled board per soldering step. Do not accept a profile set from the weight of the board or from a generic, overly hot recipe.
- **Conditions**: Thick copper planes heat and cool slowly, so only the real board shows the temperature at the joints. Dummy, failed or reject parts will do. The same boards serve later for rework profiles.
- **Exceptions / Trade-offs**: A typical set for a mixed board is one with secondary-side parts only, one with SMT parts on both sides, and one with all parts for the wave.
- **How to Check**: The build quantity includes the profile boards. The thermocouple plan names the innermost and outermost joints of each large BGA, fine-pitch leads, some passives, and power and ground pins, which are the hardest to heat. The assembler reports any later change of profile, also when assembly moves to another site.

<!-- rule: SOL-04 -->
### Even Thermal Mass Over the Board
- **Action**: Spread heavy parts over the board area, and spread small parts as well instead of packing them into dense fields. Limit the mix of very large and very small packages.
- **Limit / Target** (rule of thumb): Differences up to 20°C can occur between the smallest passives and large BGAs.
- **Conditions**: Matters most on large lead-free boards. If the coldest joint is held at 234°C, the bottom of the SAC305 window, a part 20°C hotter reaches 254°C. Only 6°C remain to the 260°C limit. Board thickness and the number of inner layers set most of the board's own thermal mass.
- **Exceptions / Trade-offs**:
  - Placing large packages against warpage: [placement-and-floorplanning.md](./placement-and-floorplanning.md). Large parts shade much smaller neighbors from the heat, so leave space between them. The assembler gives the distance: [dfa-and-assembly.md](./dfa-and-assembly.md).
  - If the oven heats unevenly across its width, the heaviest edge should run on the hotter side.
  - If a wide mix cannot be avoided, the largest packages may need separate soldering.
- **How to Check**: Mark the heaviest parts on the placement drawing. They are not crowded into one part of the board, or the assembler has agreed. On the profile board, the hottest and coldest joints both lie inside the window of SOL-01.

<!-- rule: SOL-05 -->
### Support for Thin or Large Boards
- **Action**: Plan a permanent or temporary stiffener or a pallet for a thin, large board that the oven holds only by its edges. Allow for an extra support fixture when a large board is wave soldered.
- **Conditions**: Reflow is hotter than the glass transition of most laminates, so the unsupported middle softens and sags. It can even fall off the conveyor. Over the wave the conveyor cannot support the bottom. The sources give no size or thickness limit.
- **Exceptions / Trade-offs**:
  - Copper planes alone may not be stiff enough. Stiffeners and pallets add thermal mass and make reflow harder.
  - A permanent stiffener stays in the product. It must not cross or shorten an isolation gap: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md). How to fix it is in [placement-and-floorplanning.md](./placement-and-floorplanning.md).
  - If the oven has a center support, the board needs a free strip for it, see the same file.
- **How to Check**: The assembler states for this board size and thickness whether it needs support in each soldering step. If so, the stiffener or pallet is drawn, touches no part and does not cover joints that must be heated. A permanent stiffener does not reach across or into an isolation gap.

<!-- rule: SOL-06 -->
### Machine Size Limits
- **Action**: Compare the width of the board or panel and the height of the tallest part, heat sink included, with the assembler's machines before fixing outline and placement.
- **Conditions**: The sources give no sizes for the oven tunnel and the wave. The usual range of the conveyor rails is in [panelization-and-board-outline.md](./panelization-and-board-outline.md). Reflow: the tunnel limits width and height. Wave: the width must fit the machine, and every wave-soldered part must lie within reach of the wave.
- **Exceptions / Trade-offs**: A short oven may not reach the needed profile on a large, heavy assembly, even if the board fits.
- **How to Check**: The assembler's limits for reflow and wave machines are on file. The width across the direction of travel and the tallest part on each side lie below them.

<!-- rule: SOL-07 -->
### Paste Layer Data
- **Action**: Match designer paste openings to reflowed lands by default. Leave general reductions and special shapes to the assembler and stencil maker. Add pin-in-paste openings (SOL-30). Window exposed pads unless the datasheet specifies otherwise (SOL-09).
- **Limit / Target** (standard value): 1:1, one board image, usually in Gerber format.
- **Conditions**: Omit paste on wave-soldered lands (SOL-22). Flux-only omissions require SOL-33 approval and the finish checks below.
- **Exceptions / Trade-offs**:
  - Lead-free paste releases less readily at pitches ≤0.5 mm (20 mil). The assembler may enlarge openings slightly. Above this pitch it prints much like tin-lead.
  - Immersion silver requires full-pad paste ([surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md), FIN-17). The guide requires assembler confirmation of full solder coverage for windowed exposed pads and other documented solder steps. Confirmed flux-only omission fails where paste is required. Record silver-specific approval and coverage evidence separately.
  - Paste and reflow OSP and immersion silver fixture pads unless another documented step solders them. Keep RF probe windows free of paste and solder and outside fixture coverage ([dft-and-bringup.md](./dft-and-bringup.md), DFT-13, DFT-15).
  - Lead-free wets less well. Check pad size, solder volume and flux. See [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md).
- **How to Check**: Script an overlay of designer paste, copper and mask. Verify paste or documented exceptions on every reflowed land. Keep paste within exposed copper except pin-in-paste overprint. Verify fixture solder and bare RF windows. Compare final apertures separately with assembler-approved compensation. Verify overhang against approved stencil drawings and mask rules. Leave unexplained deviations unverified. List windowed pads in assembly notes to prevent double reduction.

<!-- rule: SOL-08 -->
### Smallest Stencil Openings and Paste Volume
- **Action**: Find the smallest paste opening on the board early, and have the assembler match paste and stencil to it. Avoid so many openings in one area that the stencil becomes flimsy there.
- **Limit / Target** (rule of thumb): Narrowest side of the opening ≥ 5 × particle size of the paste. Paste volume V = W × L × T × k, with opening width W, length L, stencil thickness T and transfer factor k. k is about 0.6 for very small openings and nearly 1 for large ones.
- **Conditions**: Example: a 0.2 mm (8 mil) wide opening needs particles of 0.04 mm (1.6 mil) or less.
- **Exceptions / Trade-offs**:
  - Too little paste gives open or weak joints. Too much gives shorts and fillets that are hard to inspect.
  - If one thickness cannot suit all pitches, the board needs a stepped stencil, thin at very fine pitch and thick at larger parts. It costs more.
- **How to Check**: List smallest opening, finest pitch and largest joint. The assembler confirms particle size and stencil thickness for them, and says whether a stepped stencil is needed. Calculate V for the smallest opening with k = 0.6. Ask about dense areas; the sources give no web limit.

<!-- rule: SOL-09 -->
### Windowed Paste Under Exposed Pads
- **Action**: Under a part with a large exposed pad, print the paste as a grid of small separate squares instead of one full opening. Put the vias in the gaps between the squares.
- **Limit / Target** (project target): Paste coverage from the part datasheet. The sources give no percentage. Example of a pattern: a 4 × 4 grid under a QFN.
- **Conditions**: The gaps let flux vapor escape. Too much solder floats the part: it tilts, and leads on the high side lift off their lands.
- **Exceptions / Trade-offs**: If the datasheet shows another paste pattern, follow it. Never cure floating by leaving the pad unsoldered. That made parts run hot and fail in the field. The heat path and its vias are in [thermal-management.md](./thermal-management.md).
- **How to Check**: On the paste layer, no exposed pad has a single opening of its full size, unless the datasheet asks for it. The sum of the squares matches the datasheet coverage, and no square lies over a via hole that is not filled and plated over. X-ray of the first build shows a soldered pad and level parts.

<!-- rule: SOL-10 -->
### Flat, Empty Board Side for Printing
- **Action**: Plan the assembly so that a side is flat and empty when paste or adhesive is stencil printed on it.
- **Conditions**: The stencil must lie sealed on the board. Parts or raised features on that side prevent this.
- **Exceptions / Trade-offs**: Adhesive for parts that come later can be applied by pin transfer, also with through-hole parts already in place, or by a dispenser.
- **How to Check**: In the assembly sequence, before each print, no part or raised feature is on that side. If one must be, the assembler has named another way to apply the material.

<!-- rule: SOL-11 -->
### Balanced Copper on Small Two-Pad Parts
- **Action**: Give both pads of every small chip part a similar connection to copper. Do not join one pad to a plane, pour or thick trace while the other has only a thin trace. Where one pad must reach a plane, use a thermal relief.
- **Conditions**: Reflowed resistors, capacitors and inductors. The light pad melts first and the solder's surface tension pulls the part up on one end (tombstoning, also drawbridging), which leaves an open joint. It can also just lift slightly. Risk is highest below about 0603 size (inch code, 1.6 × 0.8 mm, 63 × 31 mil) and with lead-free solder.
- **Exceptions / Trade-offs**:
  - Where a pad is the heat path of a hot part, do not choke it. Give both pads similar large copper instead.
  - A trace between pad and plane via can act as the relief. Which traces count, and spoke sizes, are in [thermal-management.md](./thermal-management.md).
  - Thick solder mask also makes small parts stand up: [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md).
  - Very low oxygen in a nitrogen oven makes it worse. About 1000 to 1500 ppm oxygen is a good level. Vapor phase reflow raises the risk (SOL-32).
- **How to Check**: Script: for each two-pad part, list the copper joined to each pad on all layers. Flag parts where only one pad joins a plane, pour or wide trace without relief. If one part fails again and again in production, look at its copper first.

<!-- rule: SOL-12 -->
### Which Parts Center Themselves
- **Action**: Count on molten solder to pull a part into place only if it is light enough to float on it, as in the left column of the table. For all others require placement accurate enough without this help.
- **Exceptions / Trade-offs**: One statement says all passives and plastic BGAs center themselves, another that BGAs and chip-scale packages at 1.27 and 1.0 mm (50 and 39 mil) pitch carry enough solder for it. The table follows the most detailed one, which names only 1.27 mm. Default: do not count on it at 1.0 mm.
- **How to Check**: Sort the parts list by the table. For each part in the right column, the assembler confirms the placement accuracy.

| Centers itself | Do not count on it |
| :--- | :--- |
| Passives larger than about 0603 | Passives of about 0603 and smaller: uneven pull can move or lift them (SOL-11) |
| Most parts with formed leads, smaller leadless ceramic chip carriers (LCCC) | Heavy odd-form parts |
| Plastic BGAs at 1.27 mm (50 mil) pitch with up to several hundred balls | Large area arrays, and those at 1.0 mm (39 mil) pitch or finer; ceramic ball and column arrays (CBGA, CCGA) |

<!-- rule: SOL-13 -->
### Solder Alloy Choice
- **Action**: Specify lead-free or lead-containing assembly on the drawings and check each part for compatibility. Design with lead-free parts. Choose the alloy from the first table.
- **Limit / Target** (physical limit, approximate values): The second table gives solidus then liquidus. For SAC305 use 221°C for time above liquidus and track time above 217°C separately (SOL-02).
- **Conditions**: Lead-free solder wets less well and has a smaller process window. Expect more opens, bridges, shifted or standing parts and voids, on complex boards above all, and plan more inspection.
- **Exceptions / Trade-offs**:
  - Tin-lead paste simplifies rework and reduces board damage on a few hand-assembled prototypes. Exclude parts with lead-free balls from this exception.
  - In production avoid lead-free parts with tin-lead paste. Tin-lead components limit peak reflow to about 220°C, so lead-free balls may melt incompletely. The conservative production rule excludes that ball and paste combination even after study (SJT-14).
  - Do not reject lead-free solder for fear of tin whiskers: [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md).
- **How to Check**: Verify the documented process, alloy and SOL-01 peak. Check the parts list for lead content, ball alloys and terminal finishes against the paste. Apart from the prototype case above, only other unavoidable mixes qualify for review with part-specific process, cycling and mechanical strength evidence per [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md) (SJT-14).

| Need | Alloy |
| :--- | :--- |
| Usual lead-free reflow | SAC305 |
| Wave soldering | Sn-0.7Cu or SAC. One source runs Sn-0.7Cu at 265 ± 10°C, another finds 260°C enough in most cases |
| No silver, which is expensive | SN100C (tin, some copper, traces of nickel and germanium). Reports that it beats SAC305 are not confirmed |
| Thermal cycling decides the life | SAC with more silver, see the solder joint file |
| Drop or shock decides the life | SAC with less silver, such as SAC105, see the same file |
| A part cannot stand lead-free, or even tin-lead, reflow | Bismuth alloy, melting near 138 to 140°C, within SOL-14 |
| Contacts of ceramic packages, ceramic substrates | High-lead alloy. Not for reflow on glass-epoxy or other organic laminates, which degrade at these temperatures |

| Alloy (weight percent) | Solidus / liquidus (°C) | Alloy (weight percent) | Solidus / liquidus (°C) |
| :--- | :--- | :--- | :--- |
| Sn63-Pb37 | 183 | Sn-58Bi | 138 |
| 10Sn-90Pb | 268 / 302 | Sn-1.0Ag-57Bi | 137 / 139 |
| 5Sn-95Pb | 301 / 314 | Sn-3.4Ag-4.8Bi | 200 / 216 |
| Sn-0.7Cu | 227 | Sn-3.5Ag-5.0Bi | 208 / 215 |
| Sn-3.5Ag | 221 | Sn-3.5Ag-1.0Bi | 219 / 220 |
| Sn-5.0Ag | 221 / 240 | Sn-2.0Ag-7.5Bi | 191 / 216 |
| Sn-3.0Ag-0.5Cu (SAC305) | 217 / 221 | Sn-2.5Ag-1.0Bi-0.5Cu | 214 / 221 |
| Sn-3.5Ag-0.7Cu | 217 / 220 | Sn-2.0Ag-3.0Bi-0.75Cu | 207 / 218 |
| Sn-3.5Ag-0.9Cu | 217 | Sn-8.0Zn-3.0Bi | 191 / 198 |
| Sn-3.8Ag-0.7Cu | 217 / 220 | Sn-9.0Zn | 199 |
| Sn-3.9Ag-0.6Cu | 217 / 223 | Sn-4.0Ag-0.5Cu | 217 / 225 |

<!-- rule: SOL-14 -->
### Two Solders on One Board (Step Soldering)
- **Action**: If joints of the first step must not melt again, use an alloy with a lower melting point in the second. The table shows when that works.
- **Conditions**: For two reflow sides no usual alloy melts high enough above SAC for the first side. For a wave after reflow, bismuth solder melts low enough. So do indium alloys, at about 25 times the cost of tin-lead.
- **Exceptions / Trade-offs**: Limits of bismuth solder:
  - Keep lead away: no tin-lead HASL pads, leads or balls. With lead it can form an alloy that melts at 96°C.
  - Do not use it where service temperature is high, such as most automotive uses.
  - It is brittle, a drawback under drop and shock. In a wave pot it oxidizes fast, and the dross makes the bath hard to maintain.
  - In plated holes the fillets can lift and may damage annular rings, most of all with Sn-Cu-Bi and Sn-Ag-Bi. Cooling at about 3°C/s or faster helps, but not always, and may exceed a part's limit.
  - In repair, remove the old solder first: a remainder forms an alloy with unknown properties.
- **How to Check**: The peak that the first joints see later lies below the solidus of their alloy (SOL-13), or the plan accepts remelting. For bismuth, check finish, terminations, service temperature, drop and shock, and the cooling rate the parts allow. The assembler confirms that they can run a planned bismuth wave.

| Sequence | Does step soldering work? |
| :--- | :--- |
| Reflow Sn-3.5Ag (221°C), then reflow tin-lead with a peak of 210 to 220°C | Yes, with tight control. Not for lead-free products |
| Reflow lead-free, then reflow SAC | No. The first side melts again. Put large, heavy parts on the side soldered last, or glue them: [dfa-and-assembly.md](./dfa-and-assembly.md) |
| Reflow SAC305 (217°C), then wave with 58Bi-42Sn (138°C) | Yes, within the bismuth limits above |
| Reflow SAC, then wave with SAC or Sn-0.7Cu | No difference in melting point to rely on. Keep the first joints cool (SOL-24) |

<!-- rule: SOL-15 -->
### Parts Sensitive to Heat or Moisture
- **Action**: Check the reflow rating and moisture sensitivity level (MSL) of every part for the lead-free profile. Plan a separate soldering step for parts that cannot take it.
- **Limit / Target** (rule of thumb): A lead-free profile typically raises a part by one or two MSL steps. Parts at MSL 5 or 6 for tin-lead may have to be soldered separately.
- **Conditions**: Plastic packages that have taken up moisture can crack when heated. Baking follows IPC/JEDEC J-STD-033 or the part maker.
- **Exceptions / Trade-offs**: For prototypes and small series with sensitive parts, consider vapor phase reflow (SOL-32) or a low-melting solder (SOL-13).
- **How to Check**: The parts list has a column for MSL, stated for the lead-free peak. For each part at level 5 or 6 the assembler has decided whether it needs its own soldering step. Each part rated below the peak it would see has one, with tool access. The assembler has a storage and bake plan for moisture-sensitive parts.

<!-- rule: SOL-16 -->
### Baking Bare Boards
- **Action**: Have bare boards stored dry, and plan a bake before soldering for lead-free assembly of boards that may have taken up moisture, and for laminates that absorb it readily, such as polyimide, aramid, cyanate ester or BT.
- **Limit / Target** (measured example, read from charts): 24 h at 125°C brought all tested materials back to about their dry weight, see the table. This is a test result: agree temperature and time with fab and laminate maker.
- **Conditions**: Moisture turns to vapor and builds pressure in soldering, more so at lead-free peaks. The laminate can delaminate and the solder mask lift. FR-4 with low decomposition temperature, such as the dicy-cured high-Tg type, can fail badly even with modest moisture. The water absorption that calls for the bake: [laminate-selection.md](./laminate-selection.md).
- **Exceptions / Trade-offs**:
  - A board that passed reflow tests when new can fail after storage in humid air.
  - The bake also ages the finish, above all OSP and immersion tin: [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md). The sources give no limit.
- **How to Check**: The assembly notes state how boards are stored, and the bake if needed. If the laminate is named above or is near or above the absorption limit, or storage was not controlled, the bake is a listed step before the first reflow, and the fab has confirmed that the finish stays solderable.

| Conditioning of FR-4, low-loss and halogen-free samples | Weight gain | After 24 h at 125°C |
| :--- | :--- | :--- |
| 5 days in water at room temperature | 0.4 to 1.0% | About zero |
| 7 days at 35°C, 85% humidity | 0.35 to 0.8% | About zero |

<!-- rule: SOL-17 -->
### Flatness of Board and Package at Large Parts
- **Action**: Treat a large organic package on a thick board with many layers as an assembly risk, and plan warpage measurements for it. Do not order tighter board flatness than the usual one unless it is worth the cost.
- **Limit / Target** (fab capability; confirm with your fab): Board flatness over the package site is typically ±4 mil (0.10 mm) on high-end boards. Tighter is very costly. The JEDEC guideline for the package is ±8 mil (0.20 mm) coplanarity. Confirm against the current revision.
- **Conditions**: A 20 mm package at 1 mm pitch on a fairly thin board is easy to assemble. A 50 mm organic package on a board of 125 mil (3.2 mm) or more with 20 layers or more is hard.
- **Exceptions / Trade-offs**:
  - All leads, balls or columns must also share one plane within the tolerance of the part maker. Paste height and the melted solder even out only small differences, so judge them together.
  - The source prints the JEDEC value as ±8 mil in one place and as 8 mil in another. Ask the part maker which one applies.
- **How to Check**: List organic packages about 40 mm and larger, plus those over 20 mm on boards ≥125 mil thick. Obtain maker coplanarity and warpage versus temperature and fab site flatness. Use SOL-18 only for matching geometry and process. Otherwise seek package-specific bridging analysis or validated assembly trials (SOL-35).

<!-- rule: SOL-18 -->
### Warpage That Bridges BGA Joints
- **Action**: At and above the solder melting point, add opposing board and package warpage. Keep the sum below the bridging limit.
- **Limit / Target** (rule of thumb from an analysis, 1 mm (39 mil) pitch): Joints bridge above about 9 mil (0.23 mm) of combined warpage over 7 mm (0.28 in) along the package, where a joint becomes 40 mil (1.0 mm) wide.
- **Conditions**: Tin-lead model with 0.60 mm package pads, 0.55 mm board pads, 0.113 mm³ balls (0.60 mm or 24 mil diameter) and 0.049 mm³ paste per joint. Lead-free gave a similar curve here assuming fixed wetting area. Do not transfer to other pitches, pad sizes, volumes or joint types such as gull-wing, J-lead or QFN.
- **Exceptions / Trade-offs**: Misregistration can cause bridging at less warpage. Keep a margin. Reassess changed ball or paste volumes for the actual joint (SOL-35).
- **How to Check**: Measure both shapes through reflow, preferably on production-like boards. Check worst combined warpage at and above melting. Over 7 mm, board 5 mil (0.13 mm) concave plus package 4 mil (0.10 mm) convex gives 9 mil and risks bridging. Use local differences, never whole-site or package values.

| Combined warpage over 7 mm, read from a chart | Largest joint diameter |
| :--- | :--- |
| 0.2 mil (0.005 mm) | 29 mil (0.74 mm) |
| 2 mil (0.05 mm) | 30.8 mil (0.78 mm) |
| 4 mil (0.10 mm) | 33 mil (0.84 mm) |
| 6 mil (0.15 mm) | 35.2 mil (0.89 mm) |
| 8 mil (0.20 mm) | 37.8 mil (0.96 mm) |
| 9.5 mil (0.24 mm) | 40 mil (1.02 mm), bridging |

<!-- rule: SOL-19 -->
### Package Features Against Warpage
- **Action**: For large organic BGAs, prefer versions without balls in the corners. For molded plastic BGAs above 40 mm, prefer a package with an integrated heat spreader.
- **Limit / Target** (rule of thumb): Leaving out the 6 outermost balls at each corner, a triangle of 3, 2 and 1, can absorb about 2 mil (0.05 mm) of combined warpage.
- **Conditions**: Most of the warpage of large organic packages occurs at the corners, and corner joints can also fail early in service. The heat spreader stiffens the package.
- **Exceptions / Trade-offs**: Many suppliers already leave out the four corner balls. A mold compound whose Tg lies far below the reflow peak can warp strongly.
- **How to Check**: Look at the ball map and the package drawing. The part maker confirms that the mold compound suits the lead-free peak of SOL-01 and gives warpage over the reflow range.

<!-- rule: SOL-20 -->
### Process for Through-Hole Parts
- **Action**: Choose the soldering method for the through-hole parts before placement, because each sets different layout limits.
- **Conditions**: The fewer soldering processes a board needs, the better.
- **Exceptions / Trade-offs**:
  - Wave soldering is cost-effective, but boards must be inspected for shorts and touched up by hand.
  - Agitated lead-free solder dissolves copper at the corner between pad and barrel. Keep wave and fountain contact short, and ask about a less aggressive alloy: [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md).
  - Heated-bar, laser and press-fit methods: [connectors-press-fit-and-hardware.md](./connectors-press-fit-and-hardware.md). Hand soldering, and the manual solder fountain, which if at all possible is only for repair: [prototype-bring-up-and-rework.md](./prototype-bring-up-and-rework.md).
- **How to Check**: Each through-hole part has a named method that the assembler offers, and the rules in the table have been checked for it.

| Method | Suits | Then check |
| :--- | :--- | :--- |
| Wave over the whole bottom | Many through-hole parts, bottom empty or with glued parts that stand the wave | SOL-21 to SOL-26, SOL-28 |
| Wave with pallet | Bottom with soldered SMT parts or areas that must stay clean | SOL-21 to SOL-28 |
| Selective soldering (miniwave, automated solder fountain) | A few connectors, transformers or switches; fine-pitch leads one at a time. The wave is about as wide as a pencil and only its area gets hot | SOL-23, SOL-26; nozzle access from the assembler |
| Pin-in-paste | Thin boards and parts rated for reflow; saves the wave step | SOL-29 to SOL-31 |

<!-- rule: SOL-21 -->
### Board Thickness and Copper for Hole Fill
- **Action**: Keep the board as thin as the design allows if through-hole parts are wave soldered. Avoid through-hole parts on thick boards with many copper planes, or plan preheat, shielding and hole fill trials for them.
- **Limit / Target** (rule of thumb): In the table.
- **Conditions**: Every copper layer draws heat from the hole, and solder may freeze before it fills the barrel. Heating the board more can melt SMT joints on the primary side. Preheat also spares plated holes a thermal shock. Lead-free mixed boards may need a lower thickness limit; the sources give no value.
- **Exceptions / Trade-offs**:
  - No-clean flux is weaker and fills holes less well than water-soluble flux. Small changes to machine and profile are usually enough. Flux choice is in [dfa-and-assembly.md](./dfa-and-assembly.md).
  - Thermal reliefs at soldered pins, and fewer planes per pin, also help: [thermal-management.md](./thermal-management.md). Other reasons for a certain thickness are in [stackup-and-materials.md](./stackup-and-materials.md).
- **How to Check**: Compare the finished thickness with the table. Above a threshold, the assembler has seen layer count and planes per pin and has agreed. Sections or X-ray of the first boards show hole fill at the ground and power pins. Accept limits are in [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md).

| Board | Wave soldering |
| :--- | :--- |
| Over about 2.36 mm (93 mil), with area-array and fine-pitch SMT parts | Can be difficult unless the layout takes care |
| Over about 2.54 mm (0.100 in), with SMT parts on the primary side | Notably difficult |
| Over 6.35 mm (0.25 in), as a rule without intricate SMT parts | Works, with strong preheat and slow transit |

<!-- rule: SOL-22 -->
### Surface-Mount Parts That Pass Through the Wave
- **Action**: Send bottom-side SMT parts through the wave only if they are coarse-pitch, preferably passives, rated for the temperature shock and the heat of the solder, and fixed first with an at least partly cured adhesive that withstands the wave and the flux. Shield all others there with a pallet, or solder the through-hole parts selectively or by hand. Keep tall parts on the primary side.
- **Conditions**: The wave supplies the solder. Its bath can be hotter than reflow (SOL-01). Adhesive and accepted number of active parts: [dfa-and-assembly.md](./dfa-and-assembly.md).
- **Exceptions / Trade-offs**:
  - Ceramic chip capacitors crack in fast heating or cooling. No source gives a limit for them alone. For reflow see SOL-02; for the wave, makers sometimes allow a preheat of only about 2°C/s. Take both limits from the data sheet. Distances against bending cracks: [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md).
  - A turbulent wave is best for leadless passives, a smooth one for holes and leaded or coarse-pitch parts. Turbulent, then smooth, is common and works well.
  - Tall bottom-side parts can disturb the wave and make a pallet impossible. No height limit is given.
- **How to Check**: Each bottom-side SMT part is either glued with such an adhesive, coarse-pitch and rated for bath temperature, temperature shock and 2 to 10 s in the wave, or shielded or outside the selective nozzle's area. The assembler has agreed to the tallest bottom-side part.

<!-- rule: SOL-23 -->
### Distance From Surface-Mount Parts to Through-Hole Leads
- **Action**: Separate SMT parts from wave-soldered leads on both sides. Keep fine-pitch parts, BGAs and other area arrays farthest away.
- **Limit / Target** (rule of thumb): Strictly greater than 250 mil (exactly 6.35 mm). Mils govern. Manual or selective soldering adds cost.
- **Conditions**: Double-sided mixed assemblies. Source endpoints unspecified. Default to the shortest gap from SMT pad or body edge to through-hole pad edge.
- **Exceptions / Trade-offs**:
  - Another source recommends maximum practical separation for the most complex SMT parts without specifying distances. For closer spacing with a pallet, obtain assembler approval of its opening. For glued parts (SOL-22) default to assembler spacing.
  - For selective soldering ask the assembler for the distance the nozzle needs.
  - Most wave spacing rules assume tin-lead. Allow extra space for lead-free bridging risk. No increment is given.
  - For decoupling close to a power pin, discuss opposite-side reflow or selective soldering with the assembler. Position: [decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md).
- **How to Check**: Run DRC on both faces. For gaps ≤250 mil verify assembler spacing for glued parts or written assembler agreement covering wave protection for the opposite-side capacitor, pallet opening, selective or hand soldering, as applicable.

<!-- rule: SOL-24 -->
### Finished Joints That Melt Again Over the Wave
- **Action**: Keep the top side of the board cool enough that finished SMT joints do not melt. If the via of an SMT pad goes through the whole board, place it as far from the component leads as practical and, if possible, shield its bottom pad from the wave.
- **Limit / Target** (rule of thumb): For most lead-free SMT solders, board preheat about 50 to 70°C below the liquidus. For SAC305, top side at 160 to 170°C before the wave.
- **Conditions**: Most common on thin, dense boards with parts on both sides and fine-pitch QFPs or BGAs on top. Heat travels through board, vias and traces. Solder then drains into vias or climbs up leads, and leaves opens, shorts or starved joints.
- **Exceptions / Trade-offs**:
  - Shield the via pad with a pallet, with tape, or with a peelable mask that dries near room temperature and leaves no appreciable residue.
  - Thick boards need more preheat to fill the holes (SOL-21), which works against this limit.
  - On the wave the board can still jump to about the liquidus, so the right preheat is no proof.
- **How to Check**: List through vias in or next to pads of fine-pitch parts and BGAs whose bottom pad the wave can reach. Each is shielded, or the profile board shows the joint well below the solidus of its solder (217°C for SAC305) during the whole wave pass. Agree on the margin with the assembler; the sources give none.

<!-- rule: SOL-25 -->
### Direction and Order of Parts on the Wave Side
- **Action**: Place long connectors, and chip parts that pass through the wave, with their long axis perpendicular to the direction of travel. Treat a field of chip parts the same way. Do not place a tall part where it meets the wave before a field of short ones, and leave as much space between parts as possible.
- **Conditions**: Only parts soldered by the wave. The machine carries the board by two parallel edges, so the direction of travel runs along these edges. Fix it before placement.
- **Exceptions / Trade-offs**:
  - A tall part shades the short ones behind it, so solder does not reach their joints.
  - Teardrop-shaped pads at the trailing end help against bridges there. They matter less if the machine has a hot-air knife behind the wave.
  - Staggered pin fields, as in some connectors and pin-grid arrays, are prone to opens, poor hole fill and bridges. Ask for a trial.
  - Outer traces of wave-soldered boards need solder mask over them: [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md).
  - Placement machines no longer need a common part direction. Other reasons to align like parts: [dfa-and-assembly.md](./dfa-and-assembly.md).
- **How to Check**: An arrow on the assembly drawing shows the direction of travel. On the wave side, all long connectors and wave-soldered chip parts lie across the arrow, and no tall part meets the wave before short ones. Exceptions are agreed with the assembler.

<!-- rule: SOL-26 -->
### Grouping and Edge Distance of Through-Hole Parts
- **Action**: Place wave-soldered parts in groups, with clearance between them. Keep SMT parts that are not wave soldered out of the groups, and do not leave a single through-hole part in the middle of an SMT field. Keep wave-soldered parts off the board edge, the hard-to-solder ones farthest in.
- **Conditions**: Groups allow few, large pallet openings. The wave behaves differently at its outer edges, and the board needs a free rim to sit in the pallet. The sources give no distances.
- **Exceptions / Trade-offs**: If a through-hole connector must sit at the finished edge, add a removable edge strip: [panelization-and-board-outline.md](./panelization-and-board-outline.md). Large openings in a panel must be filled for the wave, see there. Edge strips for conveyors are in [placement-and-floorplanning.md](./placement-and-floorplanning.md).
- **How to Check**: If a pallet is planned, draw its openings on the bottom view. Each holds a group and no unglued SMT part, and pins stay clear of its edge (SOL-27). A single part with its own opening needs the assembler's consent. The assembler confirms rim width and distance from the edge.

<!-- rule: SOL-27 -->
### Wave Pallet Design
- **Action**: Send the assembler a list of what the pallet must cover, then review its drawing against the points below.
- **Conditions**: A pallet can cover soldered bottom-side SMT parts, pad vias, gold fingers, press-fit holes, in-circuit test pads and plated mounting holes. It also keeps the board flat.
- **Exceptions / Trade-offs**:
  - Openings: as large as possible and chamfered on the underside, with their edges away from the pins. Otherwise trapped air or the cool pallet leaves pins unsoldered.
  - Thickness: thin enough for the board to touch the wave, thick enough to stay rigid.
  - Contact: flat enough to seal, with support areas under a thin, large board, and pockets for bottom-side parts.
  - Hold-down: board locks, and clamps over connectors, because molten solder lifts loose parts. Parts held by staking pins may need no clamp. Clamps add thermal mass.
  - No-clean flux can creep under a pallet onto test pads. Keep them away from the openings: [dft-and-bringup.md](./dft-and-bringup.md).
- **How to Check**: Overlay the pallet drawing on the bottom side. All areas on the list are covered, every wave-soldered pin is exposed and clear of the opening edge, and every unclinched part is held. If not all fits, move parts now.

<!-- rule: SOL-28 -->
### Gold Fingers on Wave-Soldered Boards
- **Action**: Keep wave-soldered parts away from gold edge fingers, and the fingers away from the edges of the pallet nest. Have exposed fingers covered with high-temperature acrylic tape before fluxing.
- **Conditions**: Solder on a finger spoils it. Flux, also as mist from spraying, disturbs the contact. The sources give no distance.
- **Exceptions / Trade-offs**: Tape is no effective mask if the wave touches it directly, so the pallet must cover the fingers as well.
- **How to Check**: In the pallet drawing the fingers are covered and do not lie at the edge of the nest. The assembly notes ask for tape, and for its removal before any cleaning of misprinted paste (SOL-34).

<!-- rule: SOL-29 -->
### When to Use Pin-in-Paste
- **Action**: Consider reflowing through-hole parts with printed paste (also paste-in-hole or intrusive reflow) to save the wave step. Use it only if enough paste can be printed and every such part is rated for the oven.
- **Limit / Target** (rule of thumb): Best on boards up to 1.6 mm (63 mil) thick.
- **Conditions**: In the oven the whole body of the part reaches soldering temperature, not only its leads. Plastic bodies may melt or warp, contacts lose force, and electrolytic capacitors may leak or even explode.
- **Exceptions / Trade-offs**:
  - Thicker boards need more solder than printing usually supplies. Options are in SOL-30.
  - In thick boards a shortened pin may end inside the barrel. Use pin length and solder volume as for 1.6 mm. Tests matched conventional joints of twice the wetted length. Agree this nonstandard geometry and inspection criteria with the accepting party (SOL-30).
- **How to Check**: The data sheet of each part allows reflow at the peak and time of SOL-01 and SOL-02. For plastic connectors, compare contact gaps before and after reflow with the maker's specification. The parts appear in the placement file, and their holes on the paste layer.

<!-- rule: SOL-30 -->
### Solder Volume for Pin-in-Paste
- **Action**: Have the assembler calculate printable paste against required joint volume before layout freezes. Reserve free laminate for overprint.
- **Conditions**: Conventional joints need more solder with increasing thickness and hole-to-lead volume ratio. Pin pitch, free space and stencil thickness (limited by finest pitch) constrain supply. No formula, overprint distance or special hole gap is given. General gap: [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md).
- **How to Check**: Give the assembler thickness, finished hole, lead size, pitch and free area. Normally budget a full hole plus paste-side fillet and verify fill without large voids by first-build X-ray or sections. For SOL-29 shortened pins use the 1.6 mm basis instead of full-depth fill. Verify wetting along the entire inserted pin and around its circumference, barrel wetting and agreed fill, fillet and void criteria. Without adequate first-build evidence leave acceptance unverified.

| Solder volume option | Drawback |
| :--- | :--- |
| Overprint onto the laminate | Too much leaves loose solder balls, a short-circuit risk |
| Smaller hole for the lead | Too small a gap causes voids |
| Larger hole on thick boards | Opposite aim: more paste enters the hole, but more is needed. Decide by trial |
| Printing twice, to force more paste into the hole | The lead pushes some of it out again, which can form a bead on the pin tip (SOL-31) |
| Thicker stencil | Limited by the finest pitch |
| Stepped stencil, thicker at the holes | Needs free space around the step |
| Solder foil preforms | Expensive and slow; their flux must match the paste, or corrosion can follow |
| Openings that keep paste out of the hole | Cut the solder volume strongly; avoid if volume is short |

<!-- rule: SOL-31 -->
### Solder Bead on Pin-in-Paste Pins
- **Action**: Allow for a bead of solder on the tips of pin-in-paste pins when you set the clearance to chassis and enclosure, and in test fixtures.
- **Conditions**: The inserted pin pushes paste out below. It sometimes melts into a ball on the tip. The bead is firm and harmless to the circuit, but it takes up space. The sources give no size.
- **How to Check**: Add the largest bead, stated by the assembler, to the pin length in the 3D model. The clearance below still meets [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md), and the board sits flat in its fixtures.

## Common Pitfalls, Myths & Trade-offs

<!-- rule: SOL-32 -->
### Vapor Phase and Hot-Plate Reflow Are Not Drop-In Replacements
- **Action**: Choose vapor phase reflow for prototypes and small series with heat-sensitive parts, and check its side effects in the table first. Do not plan heated-platen soldering for organic laminates in production.
- **Conditions**: In vapor phase, no part gets hotter than the boiling point of the fluid. Ask for it; the sources give no value. It must lie above the liquidus of the solder and within the part ratings.
- **How to Check**: The assembler names method and fluid. For vapor phase, small chip parts pass SOL-11 without open items. For heated platens in production, the board is ceramic.

| Method | Gain | Side effects |
| :--- | :--- | :--- |
| Vapor phase | Even heating, no overheating, few voids | More tombstoning, solder balls and shifted parts; solder climbs up the leads. Heavy, dense boards may condense vapor faster than it forms |
| Heated platen | Supports the whole board, so it hardly warps; works on ceramic substrates, best below 1.0 mm (39 mil) | Organic laminate is likely to degrade |
| Skillet or hot plate for prototypes | No oven needed | Can pass the glass transition temperature of FR-4 and overheat the underside of the board. Watch the temperature |

<!-- rule: SOL-33 -->
### Myth: More Solder Makes a Better Joint
- **Action**: Do not treat a higher fillet as a better joint; meet IPC-A-610 fillet minimums without wicking excess solder up gull-wing leads, and ensure solder touches both surfaces at liquidus.
- **Conditions**: Solder high up a gull-wing lead stiffens it (lowering reliability), can short finer-spaced leads near the body, and can signal overheating (brittle joints) or excess solder. Point contact with each surface suffices; wetting spreads it.
- **Exceptions / Trade-offs**:
  - [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md) (QLT-28, QLT-29) sets class fillet minimums and bars body contact on ceramic/metal gull-wing parts and all J-leads, but sets no numeric gull-wing cap and permits body contact on plastic SOIC/SOT (Classes 2–3). Add any tighter cap as a drawing exception (QLT-02).
  - Melting-ball BGAs, chip-scale packages and flip chips can use flux alone (reserve for flip chip or unprintable pads; lower joint may affect self-alignment and life). Non-melting CBGAs/CCGAs always need paste.
- **How to Check**: Confirm paste and reflow avoid excess gull-wing wicking, and any cap tighter than QLT-29 is a drawing exception (QLT-02). For flux alone confirm melting balls and part-maker approval, and document omissions. Apply SOL-07. Approval and coverage cannot replace required paste on immersion silver.

<!-- rule: SOL-34 -->
### Pitfall: Wiping Off Misprinted Paste
- **Action**: Require in the assembly notes that misprinted boards are washed, never wiped, if paste is printed near vias, component or press-fit holes, gold fingers or gaps in the solder mask.
- **Conditions**: Wiping presses paste into holes and gaps. After reflow it blocks pins, keeps parts from seating, spoils contacts or bridges pads.
- **Exceptions / Trade-offs**:
  - Remove tape from gold fingers before washing, because it traps solder balls and paste.
  - Washing can harm a side already soldered. If it is no-clean, use water only if the paste maker recommends it, and do not immerse the board. Never use ultrasonic cleaning. Mask or remove parts that do not stand the wash, such as some switches.
  - The solvent can remove an OSP finish: [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md).
- **How to Check**: The note is present. After washing, inspection under a stereo microscope at 30× or more finds no solder balls in the holes. The assembler has confirmed that the solvent does not attack an OSP film and that a soldered side stands the wash.

<!-- rule: SOL-35 -->
### Pitfall: Coplanarity on the Data Sheet Does Not Rule Out Bridging
- **Action**: For large packages on thick boards, do not take the 8 mil (0.20 mm) JEDEC coplanarity as proof that the joints will form. Measure the warpage of package and board together over the whole reflow range, above all at and above the melting point.
- **Conditions**: Coplanarity describes a free package. Bridging depends on combined shape in liquid solder. The sources give no universal hot warpage limit.
- **How to Check**: Request maker JESD22-B112 data and use production-like boards where possible. Compare local sums only within SOL-18 conditions. Otherwise leave bridging unverified pending analysis or trials for the actual package, board and profile.

<!-- rule: SOL-36 -->
### Pitfall: Blaming Only the Process for Poor Hole Fill
- **Action**: When wave-soldered holes show voids or poor fill, check board design, pallet and hole plating as well as the machine settings. Judge the joints by the latest IPC-A-610.
- **Conditions**: Voids are probably the most common defect of through-hole joints. Large ones weaken the joint.
- **How to Check**: Work through the table; its first four rows belong to the designer.

| Cause | What to look at |
| :--- | :--- |
| Hole too cool, design | Too many thick planes joined to the barrel, reliefs missing (SOL-21) |
| Hole too cool, pallet | Small openings, pins near the edge, trapped air (SOL-27) |
| Solder blown out by gas, hole size | Hole too tight on the lead: [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md) |
| Solder blown out by gas, part seating | Part body tight on the board without stand-off: [dfa-and-assembly.md](./dfa-and-assembly.md) |
| Outgassing from the board | Pinholes in the hole plating |
| No wetting | Poor plating, dirty hole or pin |
| Flux | Too little, none or far too much; spray nozzle distance or set-up |
| Process too cool | Too little preheat or contact time; flux not active |
| Process too hot | Too much preheat or contact time; flux burned off, surfaces oxidized again |

## Related Topics

- [thermal-management.md](./thermal-management.md)
- [dfa-and-assembly.md](./dfa-and-assembly.md)
- [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md)

## Not Covered Here

- For package gaps, courtyard excess, tall-part clearances and wave spacing, consult assembler rules and confirm whether IPC-7352 courtyard guidance applies.
- Percent paste coverage under exposed pads: part datasheet.
- Ask the assembler and stencil maker for stencil thickness, aperture web and reduction limits, pin-in-paste overprint distance, volume formula and hole gap.
- Verify EU RoHS/WEEE requirements and exemptions against current legislation and supplier declarations. The sources give no industry-wide acceleration transform for lead-free joint field life ([reliability-and-dfr.md](./reliability-and-dfr.md), REL-28).
- Board size and thickness that need support, machine sizes, distances to board edges, pallet openings and gold fingers: assembler.
- Bake specification for bare boards: fab and laminate maker.

## Quick Review Checklist

- [ ] Ratings cover each step, duration and location, including lead-free reflow (260°C default) and wave immersion, or lower measured exposure or separate soldering is agreed (SOL-01, SOL-15)
- [ ] Measured ramps, peak, dwell and time above each specified threshold meet part and paste limits. SAC cools no slower than about 1°C/s unless the paste maker agrees (SOL-02)
- [ ] The build includes a profile board per soldering step (SOL-03)
- [ ] Heavy parts are spread out, or the assembler has agreed (SOL-04)
- [ ] The assembler has stated whether the board needs support and that it fits the machines in width and height. A permanent stiffener stays out of every isolation gap (SOL-05, SOL-06)
- [ ] Designer paste matches reflowed SMT lands 1:1 except approved flux-only sites and exposed pads. Window exposed pads to datasheet coverage unless specified otherwise. List windowed pads in notes. Require full-pad paste on immersion silver. Verify full solder coverage for windowed exposed pads and other solder steps. Flux alone cannot meet a paste requirement. Check pin-in-paste openings, soldered OSP and immersion silver fixture pads, bare RF windows excluded from fixtures, approved compensation and paste suitability for the smallest aperture (SOL-07, SOL-08, SOL-09, SOL-33)
- [ ] No small two-pad part has one pad on a plane, pour or wide trace without relief while the other has only a thin trace (SOL-11)
- [ ] Alloy and process documented. No lead-free balls with tin-lead paste. Other parts match paste or meet the hand-prototype exception or SJT-14 study criteria (SOL-13)
- [ ] Bismuth solder is used only without lead or high service temperature. Brittleness, fillet lifting and dross are considered (SOL-14)
- [ ] MSL is listed for the lead-free peak. Bare boards are baked if the laminate absorbs moisture readily or storage was not controlled, and the fab has confirmed the finish for it (SOL-15, SOL-16)
- [ ] Check combined warpage through reflow for large BGAs and organic packages about 40 mm and larger or over 20 mm on boards ≥125 mil thick. For matching SOL-18 geometry and process stay below about 9 mil (0.23 mm) over 7 mm with margin. Otherwise require package-specific analysis or validated trials (SOL-17, SOL-18, SOL-35)
- [ ] Each through-hole part has a named method that the assembler offers (SOL-20)
- [ ] Mixed wave-soldered boards above about 2.36 mm (93 mil) are agreed with the assembler (SOL-21)
- [ ] On wave or selectively soldered boards, each bottom-side SMT part is glued, coarse-pitch and rated for the wave, or shielded, or outside the selective nozzle's area (SOL-22)
- [ ] On double-sided mixed assemblies verify gaps >250 mil (6.35 mm) on both faces from nearest SMT pad or body edge to wave-soldered through-hole pad edge, or confirm an agreed exception (SOL-23)
- [ ] Through vias of fine-pitch and BGA pads are shielded from the wave, or the joint provably stays well below melting (SOL-24)
- [ ] Wave-soldered long connectors and chip parts lie across the direction of travel, and no tall part there meets the wave before short ones, or the assembler has agreed (SOL-25)
- [ ] Wave-soldered parts are grouped, or the assembler has accepted a single one. They are off the board edge, or a removable edge is planned (SOL-26)
- [ ] A pallet, if used, covers all listed areas, holds loose parts, and exposes all wave-soldered pins clear of the opening edge. In wave soldering, gold fingers are taped and covered by the pallet (SOL-27, SOL-28)
- [ ] Pin-in-paste parts are reflow-rated with calculated volume, verified joints and bead clearance. Above 1.6 mm (63 mil) agree extra solder or shortened pins with specific wetting and inspection criteria (SOL-29, SOL-30, SOL-31)
- [ ] The notes forbid wiping off misprinted paste. The wash is confirmed for OSP and a side already soldered (SOL-34)
