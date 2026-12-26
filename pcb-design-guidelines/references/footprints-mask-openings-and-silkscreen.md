# Footprints, Mask Openings and Silkscreen

## When to Read This

- You create, download or check a library footprint.
- You choose the board pad for a BGA or CSP.
- You size a hole for a component lead.
- You set solder mask clearance and webs, also at fine pitch.
- You draw silkscreen: text, designators, part marks and board marks.

Where to start:
- New or downloaded footprint: FPT-01, FPT-03, FPT-05, FPT-06, FPT-08.
- BGA or CSP pads: FPT-13 to FPT-17.
- Component holes: FPT-18, FPT-19, FPT-20.
- Mask and silkscreen rules in the CAD tool: FPT-23 to FPT-28.
- Silkscreen marks and text: FPT-21, FPT-22, FPT-27 to FPT-33.

Terms: land = board pad for a soldered part. Padstack = all pads, holes and openings of one pin. Courtyard = area a part claims. NSMD (non-solder-mask-defined) = mask opening larger than the copper pad, so the copper sets the soldered area. SMD in this file = solder-mask-defined: the mask covers the copper edge, so its opening sets the area. Web (dam) = strip of mask between two openings. CSP = chip-scale package. AOI = automated optical inspection.

## Core Rules & Quantitative Guidelines

<!-- rule: FPT-01 -->
### Check Every Footprint Against the Datasheet
- **Action**: Before you use a footprint you did not draw, compare it with the part's mechanical drawing, whatever its source. Do the same with your own before release. Go through the table.
- **Conditions**: Body shape and pin positions can be unclear in the data. Clarify them with the maker before placement. For a dimension the datasheet leaves out, use the JEDEC outline of the package.
- **Exceptions / Trade-offs**: More than one land pattern can be right for the same part (FPT-08), so a difference from the datasheet is a question, not automatically an error.
- **How to Check**: A second person ticks each line of the table with the drawing open. Measure pad pitch, row distance and pad size in the CAD tool, not by eye.

| Item | What must be right |
| :--- | :--- |
| Pads | Number, position, size, and which pin each one is |
| View | The drawing shows the part from above, or you have mirrored a bottom view |
| Mask and paste | Mask opening for each soldered pad. Paste per FPT-11, including documented exceptions |
| Origin and rotation | FPT-03 |
| Height | Entered for the 3D check. It also affects the solder needed, and so the pad |
| Placement boundary | FPT-04 |
| Silkscreen | Outline at the true part edge if used (FPT-32), pin 1 and polarity marks (FPT-21, FPT-22) |
| Thermal vias in the pattern | Library vias are often too small: [thermal-management.md](./thermal-management.md) |

<!-- rule: FPT-02 -->
### Library Standard and Names
- **Action**: Use one written standard for footprint names, padstack shapes and pad-to-hole ratios, and follow it for every part. Let technically qualified people build and maintain the library.
- **Limit / Target** (standard value): The IPC naming convention contains part type, lead span, body size, height and number of pins. Another library's or your own convention will do if it meets all your needs.
- **Conditions**: Pad values differ strongly from source to source. One standard helps designers, fab, test and assembler. A model made for one tool cannot be used in every other tool, even if the maker calls the set integrated, so check it again after a transfer.
- **Exceptions / Trade-offs**:
  - Parts with exactly the same body size may share one generic footprint, because pin functions come from the schematic. First check height, lead shape, exposed pad and orientation mark of each part.
  - Chip size codes exist in an inch and a metric form. In the inch code the first two digits are the length between the terminals, the last two the width, in hundredths of an inch. Write the unit system into the footprint name. Package choice: [dfa-and-assembly.md](./dfa-and-assembly.md).
- **How to Check**: List all footprint names of the design. Each follows the convention, and each chip size names inch or metric. For a footprint used by several part numbers, every part number has passed FPT-01.

<!-- rule: FPT-03 -->
### Origin and Rotation of the Footprint
- **Action**: Put the origin of every surface-mount footprint at the center of the part, and that of every through-hole footprint on pin 1. Do not rely on the assembler to correct an offset.
- **Conditions**: The pick-and-place file is written from these origins. An offset origin can make the machine place the part with the same offset. The rotation tells the machine how the part must lie.
- **How to Check**: Export the pick-and-place file and overlay its coordinates on the assembly drawing. Each surface-mount coordinate lies in the middle of its body. For one part of each footprint, compare the rotation with the drawing.

<!-- rule: FPT-04 -->
### Courtyard and Collision Check
- **Action**: Draw a courtyard on its own layer in every footprint. Set design rules for part to part, part to board outline and part to drilled hole. If the tool supports 3D models, add them and check with them too.
- **Conditions**: Two touching courtyards make the tool report a conflict or push the parts apart. Many part makers supply 3D models free of charge. A border in silkscreen can do the same job by eye, but see FPT-32 for boards with AOI.
- **Exceptions / Trade-offs**: The sources give no courtyard margin. Take it from the land pattern standard or the assembler. Reasons for more spacing, such as soldering and rework, are in [dfa-and-assembly.md](./dfa-and-assembly.md).
- **How to Check**: DRC lists no footprint without a courtyard and no overlap. Then the mechanical engineer checks the assembly for interference with the enclosure, as in [placement-and-floorplanning.md](./placement-and-floorplanning.md).

<!-- rule: FPT-05 -->
### Same Pin Name in Symbol and Footprint
- **Action**: Give each schematic pin and its pad the same name: 1 to 1, 2 to 2, and for a BGA A1 to A1. If a new footprint does not match an existing symbol, draw a new symbol. Check every mapping by eye, connectors above all.
- **Conditions**: Footprint errors are very common in the first version of a board. An error in one library symbol appears everywhere the symbol is used. Connectors and ICs with the same pin count usually, but not always, share a numbering scheme.
- **Exceptions / Trade-offs**: If the tool allows only numbers for a BGA, write a conversion table and have it checked. With three balls in row A, ball B1 becomes pin 4, which is easy to get wrong. A symbol whose pins are named by function (FPT-06) may serve several footprints.
- **How to Check**: For each new symbol, read pin name, pad name and datasheet function side by side, line by line. A clean electrical or design rule check does not count (FPT-34).

<!-- rule: FPT-06 -->
### Name Pins of Polarized Parts and Transistors by Function
- **Action**: In symbol and footprint, name the pads of diodes and polarized capacitors A (anode) and K (cathode). Name those of transistors G, S, D or B, E, C. Do not use 1, 2, 3 for them.
- **Conditions**: Datasheets do not agree whether pin 1 of a diode is the cathode. Three-pin transistors come in variants with other pin orders that may differ by one letter in a 14-character part number. If polarity is swapped in the CAD data, a machine places the part wrong, even where a person would have noticed.
- **Exceptions / Trade-offs**: C is also used for the cathode of a diode. Choose one letter for the whole library, since symbol and footprint must match. K avoids a mix-up with the collector C.
- **How to Check**: Search the library for diodes, LEDs, polarized capacitors, MOSFETs and bipolar transistors with numbered pads. There are none. For each three-pin part compare the pin order with the datasheet page of the exact order code.

<!-- rule: FPT-07 -->
### Connector Check on Paper at 1:1
- **Action**: Print the layout at 1:1, mark pin 1, and lay the real connector and its mate on it. Confirm direction, orientation, gender and mating for every connector.
- **Conditions**: It is easy to take the bottom view in a datasheet for the top view, which reverses all connections.
- **Exceptions / Trade-offs**: On flat flex cables (FFC) also check on which side the conductors are exposed at each end: both forms are sold, and the wrong one mirrors the pinout. Receptacles with contacts on both sides do not replace this check: [connectors-press-fit-and-hardware.md](./connectors-press-fit-and-hardware.md).
- **How to Check**: Measure a known distance on the print to prove the scale. With the mating pair joined, follow pin 1 from board to board. It arrives on the net the schematic shows.

<!-- rule: FPT-08 -->
### Land Pattern Source and Density Level
- **Action**: Compare the maker’s land pattern with IPC. Set a library density level for typical boards. Match corresponding pads in shape and size across equivalent footprints on each board.
- **Limit / Target** (standard value): For surface-mounted parts, IPC defines the three land sizes below. The sources name IPC-7351 and, in older guidance, IPC-SM-782. Confirm the applicable current IPC standard and edition. The finished joints should pass J-STD-001 and IPC-A-610.
- **Conditions**: The land must leave room for solder at toe, heel and sides of the lead. Consider every process the part goes through. Joint quality also depends on stencil opening, paste and reflow profile: [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md). Lead-free solder wets less well, which is one more reason to check pad size and solder volume.
- **Exceptions / Trade-offs**:
  - Sources differ on fixed versus board-specific levels. Depart from the library level only for a documented reason covering a whole package type. Inconsistent pads complicate inspection programming.
  - Preserve intentional differences within footprints, including mixed BGA pads (FPT-15) and a teardrop pad at the trailing end for wave soldering: [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md).
  - For isolation and hazardous voltages, check every relevant pad and pin pair. If larger lands or rings violate clearance or creepage, reduce the pattern across that package type or change packages: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **How to Check**: Overlay the maker’s pattern and the IPC pattern for your level on the footprint. Explain differences and compare corresponding pads. Measure copper spacing edge to edge. Separately check shortest air clearance and shortest surface creepage against their respective limits (CLR-01).

| Level | Other names | Use |
| :--- | :--- | :--- |
| Minimum land | High density, small | Space is tight and little solder is acceptable |
| Nominal land | Medium density | Ordinary density |
| Maximum land | Low density, large | Hand assembly, room for the iron |

<!-- rule: FPT-09 -->
### Longer Pads for Hand Soldering
- **Action**: Lengthen pads slightly outward only on footprints that will really be soldered with an iron, for example fine-pitch QFP and QFN parts joined by drag soldering. Leave all others at the datasheet pattern.
- **Conditions**: The iron needs bare pad beside the lead. On a QFN a pad that projects from under the body also lets a fillet form at the upper edge of the pin.
- **Exceptions / Trade-offs**:
  - The sources give no length. Start with the maximum land level of FPT-08. Voltage and isolation gaps limit the pad, see there.
  - Parts without reachable pads need reflow and keep the datasheet pattern. An exposed pad under a hand-soldered part: [prototype-bring-up-and-rework.md](./prototype-bring-up-and-rework.md).
  - QFNs sold as side-wettable form this fillet by design and need no X-ray for these joints.
- **How to Check**: List the footprints with lengthened pads. Each is on the list of hand-soldered parts, and none belongs to a part whose pads lie fully under the body. In the 3D view the pad is visible beyond each pin.

<!-- rule: FPT-10 -->
### Trace Width at a Soldered Pad
- **Action**: Keep a trace that enters a soldered pad narrower than the pad, and widen it only after it has left the pad.
- **Limit / Target** (rule of thumb): Trace width at most about 60 percent of the pad size. For a rectangular pad use the side the trace enters: a pad 20 mil (0.5 mm) wide takes a trace of up to 12 mil (0.3 mm).
- **Conditions**: Wide copper draws heat from the joint during soldering. Enter without an acute angle: [dfm-and-fabrication.md](./dfm-and-fabrication.md).
- **Exceptions / Trade-offs**:
  - Pads in a large copper area on purpose, short wide ground traces to a via, and the short supply and ground copper between an IC and its decoupling capacitors follow other rules: heat paths and reliefs in [thermal-management.md](./thermal-management.md), capacitor connections in [decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md), shared BGA pads in FPT-15.
  - A high current that needs more width is split over several layers or gets its wide trace beyond the pad: [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md).
- **How to Check**: List traces whose width at a soldered pad exceeds 0.6 × the pad width. Each has one of the exceptions above, or gets a neck at the pad.

<!-- rule: FPT-11 -->
### Copper, Mask and Paste of a Surface-Mount Pad
- **Action**: Give each surface-mount padstack one outer-layer copper pad. By default, use one mask opening larger than copper and one paste opening equal to copper.
- **Conditions**: The paste opening defines the stencil aperture. For adjustments and exposed-pad windows see [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md). Mask clearance follows FPT-24.
- **Exceptions / Trade-offs**:
  - On flex, coverlay holds the pad down and sets pad and opening ([flex-and-rigid-flex.md](./flex-and-rigid-flex.md), FLX-20); paste stays on bare copper.
  - Mask-defined pads have a mask opening smaller than copper, with paste matching the mask opening (FPT-14, FPT-16).
  - Omit paste at fiducials and wave-soldered pads. For melting-ball BGAs, CSPs and flip chips, reserve flux alone for flip chips or unprintable pads. Require part-maker approval and document omissions (SOL-07, SOL-33). Non-melting CBGAs and CCGAs need paste.
  - Immersion silver requires oversized mask openings and full-pad paste. For windowed exposed pads and other solder steps, the assembler confirms full solder coverage. Flux alone cannot satisfy required paste. Record silver-specific approval and coverage evidence separately (FIN-17). Bare silver is limited to fiducials, press-fit holes and open fast traces under [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md) (FIN-11, FIN-17).
  - On OSP or immersion silver, paste and reflow production fixture pads unless another documented step solders them. Other finishes may omit fixture paste. Exclude bare RF probe windows (no paste or solder) from fixture coverage. Check FIN-11. See [dft-and-bringup.md](./dft-and-bringup.md) (DFT-13, DFT-15).
- **How to Check**: Overlay CAM layers against the test plan. Flag missing mask or paste openings, paste outside copper or on mask, paste or solder on RF windows and conflicting test assignments. Document permitted exceptions or fix each discrepancy.

<!-- rule: FPT-12 -->
### Mask and Paste Layers Show Openings
- **Action**: Read mask and paste layers as negatives: a drawn area is an opening. View the mask layer over the copper before release and confirm that it exposes every pad to be soldered and nothing by accident. Correct artwork now, not at the fab.
- **Conditions**: The paste layer is needed only if a stencil is made. Send it if the fab also assembles the boards. The finish goes on all copper the mask leaves open.
- **Exceptions / Trade-offs**: After a mistake the fab must strip the mask. That is easy after coating, harder after imaging and perhaps impossible after curing. The strippers can damage the laminate, and small holes filled with mask may not come clean, so the panel may be lost.
- **How to Check**: Open the output files, not the layout, in a viewer. Overlay mask on copper for both sides, then paste on copper. Count the openings of one large part against its pins.

<!-- rule: FPT-13 -->
### BGA Pad Size From the Package Pad
- **Action**: Match the package’s wetted diameter or draw the board pad slightly smaller.
- **Limit / Target** (rule of thumb): Use the unrounded nominal wetted area ratio, board/package, from 0.80 to 1 inclusive. For circles, diameter ratio √0.80 to 1 (about 89.44% to 100%). Another source’s 10% diameter reduction gives 81% area.
- **Conditions**: Tin-lead and lead-free BGAs and CSPs, especially below 0.8 mm (31 mil) pitch. Use mask opening for SMD, copper for NSMD on both sides.
- **Exceptions / Trade-offs**:
  - Smaller pads tend to fail first. Slightly smaller board pads increase joint height and relieve the package side, where most failures occur. Stay near equal because unequal pads can cost up to 25% of fatigue life.
  - A much smaller board pad moves the failure to the board and brings it much earlier.
  - Fanout can set a lower upper limit for the ball pad: [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md).
  - A larger soldered area can help highly strained corner joints. Do not get it by making the board pad larger than the package pad. Joint height and life: [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md).
- **How to Check**: Get package pad type and wetted size from the drawing, datasheet or maker. Some drawings omit the JEDEC Publication 95 terms introduced in 2004. Check nominal area, then tolerances (FPT-17).

Rounded examples only, wetted diameters in mm (mil). Do not use rounded entries as limits. For a 0.35 mm package pad, a 0.31 mm board pad gives only about 78.45% area and falls short.

| Package pad | Largest board pad | 10 percent smaller | Smallest board pad |
| :--- | :--- | :--- | :--- |
| 0.60 (23.6) | 0.60 (23.6) | 0.54 (21.3) | 0.54 (21.1) |
| 0.50 (19.7) | 0.50 (19.7) | 0.45 (17.7) | 0.45 (17.6) |
| 0.40 (15.7) | 0.40 (15.7) | 0.36 (14.2) | 0.36 (14.1) |
| 0.35 (13.8) | 0.35 (13.8) | 0.32 (12.4) | 0.31 (12.3) |
| 0.30 (11.8) | 0.30 (11.8) | 0.27 (10.6) | 0.27 (10.6) |

<!-- rule: FPT-14 -->
### NSMD or SMD Pads for a BGA
- **Action**: Use NSMD board pads by default. Consider SMD board pads only where drop, shock or vibration dominates, or where pads share copper (FPT-15). Decide with the table.
- **Conditions**: NSMD is general practice for ball pitches of 1.27 to 0.8 mm (50 to 31 mil). The industry's preference was formed on tin-lead boards. Lead-free joints are stiffer and can tear a pad with the resin below it out of the board (pad cratering). The mask over the edge of an SMD pad holds it down.
- **Exceptions / Trade-offs**: The sources disagree on temperature cycling. One says the mask edge concentrates stress and shortens joint life. Another reports a tin-lead test in which SMD boards lasted somewhat longer, because the joints were slightly taller. It explains the preference for NSMD by quality: mask that shifts over a pad gives joints of uncontrolled shape and early failures. Default: do not choose SMD for longer cycling life, and test if joint life decides. Data: [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md).
- **How to Check**: Compare mask opening and copper of each BGA pad. Every SMD pad has a written reason from the table. Boards with SMD pads for shock have a temperature cycling test as well as a shock test.

| Operating condition | Board pads |
| :--- | :--- |
| No special load, or temperature cycling dominates | NSMD |
| Drop, shock or vibration dominates, above all with lead-free solder | Consider SMD, drawn as in FPT-16. Test shock and temperature cycling |
| Shock and temperature cycling both severe | No default. Test both constructions |
| Pitch below 0.8 mm with joined power or ground pads | SMD for the joined pads, NSMD for signals (FPT-15) |
| Immersion silver finish | NSMD only. If SMD is needed, change the finish: [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md) |
| Fab states no mask registration tolerance | NSMD |
| BGA on flex | Pad held by the coverlay (FLX-20), not NSMD. Agree the form with fab and assembler, and test |

<!-- rule: FPT-15 -->
### BGA Balls That Share One Copper Area
- **Action**: Where the pitch is below 0.8 mm (31 mil) and single pads leave no way to route, join neighboring balls of the same power or ground net in one copper area. Define each joined pad with its own mask opening, and keep the signal pads NSMD.
- **Conditions**: Without separate openings, solder would spread over the shared copper. Such a mix is sometimes unavoidable at this pitch. The fanout itself is in [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md).
- **Exceptions / Trade-offs**: The part now has two kinds of pads. Give both the same wetted diameter (FPT-13): the opening of the joined pads equals the copper of the signal pads. Not with immersion silver (FPT-14).
- **How to Check**: Each joined ball has its own round opening and a mask web between openings. This overrides FPT-25’s shared-opening exception. All joined balls are on one net. Compare the opening of a joined pad with the copper diameter of a signal pad: they are equal.

<!-- rule: FPT-16 -->
### Drawing a Mask-Defined Pad
- **Action**: For an SMD pad draw the mask opening at the wetted diameter you want, and make the copper larger by enough that a shifted opening still lies fully on copper. By default make the paste opening equal to the mask opening, not to the copper.
- **Limit / Target** (calculated, confirm the tolerance with your fab): Copper diameter ≥ opening + 2 × R, with R the mask registration tolerance in any direction. An example note allows ±3 mil (0.08 mm), so the copper is at least 6 mil (0.15 mm) larger than the opening.
- **Conditions**: Shape and position of the mask on the pad decide how the BGA solders. If the opening slides off the copper, the wetted area changes from ball to ball.
- **How to Check**: Calculate copper minus opening for each SMD pad and compare it with 2 × R of the chosen fab. Overlay paste on mask: no paste lies on the mask around these pads. The fabrication note against mask on pads names these pads as an exception: [fab-assembly-release-and-reviews.md](./fab-assembly-release-and-reviews.md).

<!-- rule: FPT-17 -->
### Tolerance of Small BGA Pads
- **Action**: Obtain fab tolerances before sizing BGA pads. Avoid significant oversize even at the upper extreme.
- **Limit / Target** (measured example): Pads drawn at 12 mil (0.30 mm) NSMD came out between 9 and 15 mil (0.23 to 0.38 mm). That is 56 to 156 percent of the intended area.
- **Conditions**: Matters most at fine pitch, where little solder makes the joint sensitive. Calculate as worst case or root sum of squares, by the land pattern standard (FPT-08).
- **Exceptions / Trade-offs**: For a fixed package diameter, centering the drawn diameter between the FPT-13 limits allows about ±5% of package diameter, ±0.7 mil (0.018 mm) for 14 mil (0.35 mm). With wider tolerances, prioritize the upper limit. A drawn diameter of 90% with ±10% of package diameter (±1.4 mil, 0.035 mm) meets the upper limit, but the smallest manufactured pad falls to 64% area. Beyond this seek tighter tolerances or another fab.
- **How to Check**: Record both diameter extremes and any lower excursion. Target maximum ≤ package diameter. Justify any slight excess with engineering evidence. No excess allowance is quantified, so leave unsupported exceptions unverified. Measure first boards at the largest BGA’s center and edge.

<!-- rule: FPT-18 -->
### Specify the Finished Hole for Leads
- **Action**: For a hole that takes a lead, a pin or mounting hardware, specify the finished diameter, measured with plating and surface finish on, not the drill.
- **Limit / Target** (physical limit): Finished hole = drill − 2 × plating thickness of the wall. Example: a 13 mil drill with 1.3 mil of plating leaves 10.4 mil (0.26 mm).
- **Conditions**: Small roughness and nodules in the barrel are allowed, but the hole must not fall below the minimum in the documents. They hinder insertion and solder flow and cause voids. The formula covers the copper plating. Hot-air leveling and thick electroplated finishes narrow the hole further: [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md).
- **Exceptions / Trade-offs**: Vias take no lead, so their fit does not matter, only their plating. Drill sizes and hole tolerance: [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).
- **How to Check**: In the drill table every hole with a lead or screw has a finished diameter with a tolerance, and the drawing says that plating and finish are included. Check both lead and hole extremes (FPT-19).

<!-- rule: FPT-19 -->
### Lead-to-Hole Gap for Soldering
- **Action**: For each lead size, use the maker’s hole or, if unspecified, the current standard (one source names IPC-2221) or calculate from both lead extremes and tolerances.
- **Limit / Target** (rule of thumb): Nominal gap of 0.07 to 0.15 mm (3 to 6 mil) between lead and finished hole, for solder to rise.
- **Conditions**: The source omits the basis. Default per side, thus 0.14 to 0.30 mm (about 6 to 12 mil) diametral difference. Another source pairs 75 mil (1.9 mm) holes with 62 mil (1.57 mm) quarter-brick power pins. The 13 mil (0.33 mm) difference narrows with plating if 75 mil denotes drill, which is unclear.
- **Exceptions / Trade-offs**:
  - Too small: flux gas drives the solder out and leaves large voids, and leads jam. Too large: the wave can flood the top side and cause bridges.
  - The tolerance includes drill run-out, etchback, plating, lead diameter and insertion accuracy.
  - The lead finish adds to the diameter. Hot-dipped solder is uneven and thickest near the lead end, above all on DIP, axial and radial parts. It may have been added after purchase, against tin whiskers or to replace gold.
  - Pin-in-paste soldering can gain from a smaller gap, because less solder is needed, but too small a gap causes voids: [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md). Press-fit pins follow the connector maker: [connectors-press-fit-and-hardware.md](./connectors-press-fit-and-hardware.md).
- **How to Check**: For the default, check the gap at both extremes. Example for centered round leads, in mm. Finished leads 0.56–0.60 and finished hole 0.80 ±0.05 give minimum gap (0.75 − 0.60)/2 = 0.075 and maximum (0.85 − 0.56)/2 = 0.145 per side. Include insertion error separately. A ±0.08 mm hole tolerance leaves no room for this lead variation. If no common size works, seek tighter tolerances or a fit specified by the maker or standard. Sample leads must drop in freely.

<!-- rule: FPT-20 -->
### Odd Leads and the Pad Around a Component Hole
- **Action**: For transformers, relays, switches, connectors and large power parts, settle hole shape and size from the real lead during board design. Confirm that the lead can be soldered.
- **Conditions**: Such leads can be square, ribbon-shaped or oversized. The base can be copper or nickel alloy or a refractory metal such as molybdenum, usually under a solderable layer and a protective finish. For a square lead the diagonal is the diameter to use in FPT-19. The hole distance of an axial part must leave a straight piece of lead between body and bend: [dfa-and-assembly.md](./dfa-and-assembly.md).
- **Exceptions / Trade-offs**: The sources give no pad diameter for component holes. Use the part maker's pad or the current IPC standard, and take pad-to-hole ratios from the written standard of your library (FPT-02). Never go below the annular ring in [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md). Voltage and isolation gaps limit the pad size, see FPT-08.
- **How to Check**: Measure a sample lead at its widest place and compare it with the smallest finished hole. The datasheet names lead material and finish. In the CAD tool the annular ring check passes for all component holes.

<!-- rule: FPT-21 -->
### Pin 1 Marks
- **Action**: Mark pin 1 of every IC and connector. Place a visible silkscreen dot or triangle outside the fitted body beside pin 1 wherever space permits.
- **Conditions**: The mark serves assembly, inspection, tracing signals and replacing parts. On through-hole parts also make pad 1 square, so that the pin can be found without silkscreen.
- **Exceptions / Trade-offs**: A clipped outline can hide under the part and only supplements the mark. Without local space, mark pin 1 on the assembly drawing and in the remote group (FPT-30). If neither board location fits, use the drawing alone and record why.
- **How to Check**: Check board marks with 3D models fitted. Verify visibility and assignment locally or remotely. For drawing-only exceptions verify identification there. Match every pin 1 to the datasheet top view.

<!-- rule: FPT-22 -->
### Polarity Marks
- **Action**: Mark the polarity of every polarized part on the silkscreen, outside the body: electrolytic and tantalum capacitors, diodes and LEDs. Also make sure that the circuit can never reverse the voltage across a polarized capacitor.
- **Conditions**: All electrolytic and tantalum capacitors have a + and a − lead. Reversed, the capacitor heats up and may explode, and its electrolyte can short other parts.
- **Exceptions / Trade-offs**: Common for through-hole electrolytic capacitors: solid ink under the negative side, and a plus sign beside the positive lead outside the body. The ink under the part is hidden later, so the plus sign is the mark to check. Keep solid ink off the pads (FPT-27).
- **How to Check**: Filter the parts list for polarized parts. With 3D models shown, each has a visible mark, and it agrees with pad names (FPT-06), schematic and datasheet. In the schematic, follow each polarized capacitor through power-up, power-down and a reversed supply: the voltage never changes sign.

<!-- rule: FPT-23 -->
### Where to Open the Solder Mask
- **Action**: Cover all outer copper with solder mask and open it only over pads that will be soldered and over copper on the list of exceptions. Give each pad its own opening instead of one large window over several pads and a trace.
- **Conditions**: Mask keeps the solder on the pads, helps against bridges between close pads and protects fine traces. For wave or dip soldering it is a must on every board with outer traces, or solder bridges between many of them.
- **Exceptions / Trade-offs**:
  - Openings that carry no part are needed for test pads (they get solder with OSP or immersion silver: [dft-and-bringup.md](./dft-and-bringup.md)), fiducials ([panelization-and-board-outline.md](./panelization-and-board-outline.md)), contacts, and bonds to chassis or screws ([grounding-and-return-paths.md](./grounding-and-return-paths.md)). Vias have rules of their own: [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md).
  - If you remove mask over an RF line, stop the window before the part and leave a few mils (around 0.1 mm) of mask around its footprint. Otherwise paste wicks from the pads onto the bare copper.
  - Defects of the mask itself, such as blisters and flaking: [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md).
- **How to Check**: Overlay mask on copper. Each opening belongs to one soldered pad or to a line on the exception list. No opening shows a trace beside a pad, and no two soldered pads share one opening unless FPT-25 allows it.

<!-- rule: FPT-24 -->
### Mask Clearance Around a Pad
- **Action**: Set the mask clearance of NSMD pads to at least the fab's minimum and not less than its mask registration tolerance. Keep the edge of each opening just as far from traces and pours that do not connect to the pad.
- **Limit / Target** (fab capability, confirm with your fab): See the table. Clearance is per side, from copper edge to mask edge.
- **Conditions**: Openings can shift, and they shrink if the mask is overexposed. Too little clearance puts mask on the pad and reduces the solder fillet. Too little distance to a neighbor bares its copper.
- **Exceptions / Trade-offs**:
  - A clearance equal to the registration tolerance has no reserve for shrinking. Use the fab's standard value where pads are far apart and its finest value only where the web needs the room (FPT-25).
  - The 10 mil value is old and leaves no web at fine pitch. Ask for the current one.
  - Laser imaging of the mask avoids most registration error. It is slower, and the equipment is expensive, so ask whether the fab offers it. Ink-jet mask was new when the source was written.
- **How to Check**: Run an annular ring check of the mask layer against the copper layer for the clearance, then a spacing check of mask edge to other copper. Both use the fab's values. State the smallest pad area that must stay free of mask, and compare the first boards with it.

| Value | Per side |
| :--- | :--- |
| Mask clearance, standard, 2003 chart | 10 mil (0.25 mm) |
| Mask clearance, advanced, 2003 chart | 3 mil (0.08 mm) |
| Registration to copper, example fabrication note | ±3 mil (0.08 mm) |

<!-- rule: FPT-25 -->
### Smallest Mask Web
- **Action**: Keep a web of solder mask between all neighboring openings, and make it at least as wide as the fab can hold. Calculate it before you fix pad width and mask clearance of a fine-pitch part.
- **Limit / Target** (fab capability, confirm with your fab): Webs of 2.5 to 3 mil (0.06 to 0.08 mm) are frequent. The finest are 1 to 1.5 mil (0.03 to 0.04 mm), not possible with every mask, and need a changed imaging process. Default until the fab answers: 3 mil.
- **Conditions**: Measure minimum web W edge to edge. For NSMD subtract both facing clearances from copper gap G. Equal clearances C give W = G − 2 × C. For round SMD openings subtract both radii from center distance, or one diameter for equal openings. Apply the limit also between pad openings and via openings or bare holes. Fine webs need photoimageable mask. Keep FPT-24 spacing to traces so mask slivers can be imaged and adhere.
- **Exceptions / Trade-offs**: For narrow webs, ask the fab about smaller clearance, then a mask process for finer webs, then try smaller lands (FPT-08). Shared openings risk bridges. Use only as a last resort with assembler agreement, never on joined BGA copper (FPT-15). Do not draw a web below the fab's limit: it breaks down or lifts.
- **How to Check**: Run a minimum spacing check between openings on the mask layer at the fab's web limit. Check the finest pitch by hand. The table assumes equal NSMD clearances.

| Web to hold | Copper gap needed, clearance 3 mil per side | Copper gap needed, clearance 10 mil per side |
| :--- | :--- | :--- |
| 3 mil (0.08 mm) | 9 mil (0.23 mm) | 23 mil (0.58 mm) |
| 1.5 mil (0.04 mm) | 7.5 mil (0.19 mm) | 21.5 mil (0.55 mm) |
| 1 mil (0.03 mm) | 7 mil (0.18 mm) | 21 mil (0.53 mm) |

<!-- rule: FPT-26 -->
### Mask at Non-Plated Holes and Board Edges
- **Action**: Set a larger mask clearance at non-plated holes and along the board edge than at pads. Get both values from the fab.
- **Conditions**: During exposure, light spreads through the bare laminate and prints a ghost image in the mask. The sources give no value.
- **How to Check**: Compare the mask layer with the layer of non-plated holes: every such hole has an opening larger than the hole, by at least the fab's value. Check the distance from mask to the routed outline in the same way.

<!-- rule: FPT-27 -->
### Silkscreen Clearance
- **Action**: Keep silkscreen off pads, mask openings, vias and non-plated holes. Set a DRC rule from silkscreen to mask opening and check it yourself before release.
- **Conditions**: Ink shifts and bleeds. Ink on a pad reduces the area that can be soldered. Most fabs cut away all silkscreen over pads, so a designator may arrive in pieces. The sources give no distance, so use the fab's.
- **Exceptions / Trade-offs**: Text over an open via is hard to read. Tented vias are no exception: one source says that the fab deletes text on vias as it does on pads, and the screen can skip over copper features. Specify nonconductive ink: [fab-assembly-release-and-reviews.md](./fab-assembly-release-and-reviews.md).
- **How to Check**: Overlay the silkscreen in turn with mask, copper pads, vias and non-plated holes in the output files. There is no overlap, and distances meet the fab's value.

<!-- rule: FPT-28 -->
### Silkscreen Text Size and Direction
- **Action**: Draw silkscreen with a stroke at or above the fab's minimum and characters large enough to read. Let all text read in one of only two directions, and align general text with the top edge of the board as it is used.
- **Limit / Target** (fab capability for the stroke, rule of thumb for the height): Stroke at least 6 mil (0.15 mm) at no extra cost, height at least 50 mil (1.3 mm). Confirm the stroke with your fab.
- **Conditions**: Some fonts stay readable at small size and others do not. Use the tool's default font unless you have seen a sample. Bottom text must look mirrored in the layout tool, which shows the board from above.
- **Exceptions / Trade-offs**:
  - The sources give a ratio of height to stroke of 6 to 10, or of at least 8. Default: 8 to 10. Thicker strokes run together.
  - Smaller characters are acceptable with a strong reason, such as many labels at a connector. At 6 mil stroke and the lowest ratio of 6 the smallest height is 36 mil (0.9 mm). Below that use a finer process (FPT-29).
  - One source advises against bottom silkscreen without a strong reason. Parts or test points on the bottom are such a reason.
- **How to Check**: DRC on stroke and height. Print the board at 1:1: all text is readable, and it runs in only two directions. Bottom text reads correctly in a view from below.

| Height | Stroke for ratio 8 to 10 |
| :--- | :--- |
| 50 mil (1.3 mm) | 6 mil (0.15 mm) |
| 60 mil (1.5 mm) | 6 to 7.5 mil (0.15 to 0.19 mm) |
| 80 mil (2.0 mm) | 8 to 10 mil (0.20 to 0.25 mm) |
| 100 mil (2.5 mm) | 10 to 12.5 mil (0.25 to 0.32 mm) |

<!-- rule: FPT-29 -->
### Finer Marking Than Screened Ink
- **Action**: If dense parts need text finer than FPT-28 allows, ask the fab for photoimageable (LPI) silkscreen ink, also called legend ink. Always choose an ink color that contrasts with the mask.
- **Conditions**: LPI silkscreen ink resolves fine features even over uneven copper. Special inks of this kind have much pigment, can be thin and chip less. Text can also be etched in copper, but not in an isolation gap (FPT-33). Ask the fab which legend process it uses and what minimum stroke it supports. Its standard process may suffice.
- **Exceptions / Trade-offs**:
  - A second solder mask in another color also gives sharp edges at tight tolerance, at some extra cost. It must be thicker than LPI silkscreen ink to give the same contrast and chips more easily. Default: LPI silkscreen ink first.
  - A single ink area larger than the UL 94 test strip, 0.5 × 5 in (12.7 × 127 mm), counts as a coating of its own and needs its own UL qualification. Keep every solid area smaller, or ask the fab for a qualified ink.
- **How to Check**: The fab confirms process, smallest stroke and price in writing. Measure the largest solid ink area against the strip.

<!-- rule: FPT-30 -->
### Reference Designators: Position and Visibility
- **Action**: Put each designator next to its part, outside the body, so that it clearly belongs to that part and can still be read after assembly.
- **Conditions**: Designators speed up hand assembly, inspection, test and repair. For hand assembly have the distributor print the designator on each bag of parts.
- **Exceptions / Trade-offs**:
  - No room beside the part, but room close by: put the text there and draw a line to the part.
  - No room for a whole cluster: repeat its outlines in a clear area with the designators inside, in the same arrangement and orientation, and draw a line from the cluster to the group.
  - Still no room: move the designators to the assembly drawing. Handle pin 1 separately under FPT-21. See [fab-assembly-release-and-reviews.md](./fab-assembly-release-and-reviews.md).
  - Acceptance rules do not require designators to be visible once parts are fitted. Visible ones are a design target where space allows, not a reason to reject boards.
- **How to Check**: Show 3D models and search for text under bodies. Pick ten designators at random: each can be assigned to one part without the CAD file. Every part without a designator on the board is on the assembly drawing.

<!-- rule: FPT-31 -->
### Designator Letters and Renumbering
- **Action**: Give every part a unique designator of class letter and number, and follow one letter convention. After routing and before release, renumber by position: top side left to right and top to bottom, then the bottom side the same way.
- **Limit / Target** (standard value): Standards for designators are ASME Y14.44 and IEEE 315. They differ slightly from the IPC convention. The table shows letters common in industry. It does not follow one standard exactly.
- **Conditions**: Some schematic tools allow the same designator twice. Order by position makes parts easier to find in test and repair.
- **Exceptions / Trade-offs**: The source lists two letters for some parts. Default: J for connectors, D for LEDs, FD for fiducials. FB for ferrite beads appears only in one of its figures. If a customer names a standard, that standard wins.
- **How to Check**: The tool reports no duplicate and no unknown prefix. After renumbering, annotate back to the schematic, import its netlist into the board once more, and see no difference.

| Letter | Part | Letter | Part |
| :--- | :--- | :--- | :--- |
| A, AR | Amplifier | M | Meter |
| B, MG | Motor, motor generator | MH | Mounting hole |
| BT | Battery, cell, solar cell | MK | Microphone |
| C | Capacitor | P | Connector, mechanical feature, fiducial, screw hole |
| CB | Circuit breaker | PS | Power supply |
| D | Diode, Zener, Schottky, transient suppressor, LED | Q | Transistor, FET, SCR, TRIAC |
| DS | Display, lamp, LED | R | Resistor |
| E | Antenna, other electrical part | S | Switch |
| F | Fuse | T | Transformer |
| FB | Ferrite bead | TB | Terminal board or strip |
| FD | Fiducial | TP | Test point |
| FL | Filter | U | Integrated circuit |
| H | Hardware, screw | VR | Voltage regulator |
| J | Connector, jack | W | Wire, cable |
| K | Relay, contactor | X | Holder for fuse, lamp, battery |
| L | Inductor, choke | Y | Crystal, oscillator |

<!-- rule: FPT-32 -->
### Part Outlines on the Silkscreen
- **Action**: Decide by the way the board is inspected. On boards that go through AOI leave silkscreen outlines around parts off. On boards assembled or inspected by hand show which pads belong together.
- **Limit / Target** (rule of thumb): Two-pin parts of any size: a rectangle around the footprint, or two short lines beside the gap between the pads, in line with the outer pad edges and clear of the body. A part symbol between the pads only for 0805 (inch code) and larger.
- **Conditions**: Closely packed resistors and capacitors are hard to tell apart without marks. Outlines confuse AOI systems.
- **Exceptions / Trade-offs**: Ink stands above the surface. Under a part smaller than 0805 it can lift the part enough to turn it in reflow or handling, so keep the body area free of ink. If a board is assembled by hand first and by machine later, put the outlines on the assembly layer and print them only for the prototypes. Keep polarity and pin 1 marks in both cases, subject to FPT-21. More on AOI: [dft-and-bringup.md](./dft-and-bringup.md).
- **How to Check**: The assembler states whether AOI is used and accepts the marks. No ink lies under the body of a part smaller than 0805. On hand-built boards every pad of a dense group can be assigned to its partner.

<!-- rule: FPT-33 -->
### What Else to Print on the Board
- **Action**: Print what people need to assemble, test, repair and use the board, at least the lines marked "always" in the table.
- **Conditions**: A board with a missing mark can still work if every part is placed with care. But missing, wrong or hidden marks cost assembly time, cause mistakes and can affect function. A missing file name can lead to assembly with the wrong files.
- **Exceptions / Trade-offs**:
  - Version and date can be made in copper instead of ink.
  - Fab marks traditionally go on the secondary side, but any place you specify will do. If the fab cannot etch them, allow silkscreen ink.
  - Voltage may need more than the 50 mil (1.27 mm) in the table. Never put a copper mark, or the area for fab marks, in an isolation gap or a gap that a voltage requires, because floating copper shortens the distance: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
  - A solid ink box has the size limit of FPT-29.
- **How to Check**: Go through the table with the 1:1 print. Fabrication and assembly drawings give place and type of each mark, for flex circuits the master drawing, and the first boards match them. No copper mark and no area for fab marks lies in an isolation or voltage gap. After cleaning and test every character is still clearly legible.

| Mark | When | Detail |
| :--- | :--- | :--- |
| Board name or number, revision or date code, your name or company | Always | Same name as the layout file |
| Pin 1 | On board where possible | Follow FPT-21 for remote or drawing-only marks |
| Polarity | Always | FPT-22 |
| Room for the fab's name or logo, date code and UL mark | Always | Say on which side. Etched marks at least 50 mil (1.27 mm) from other copper in one example note |
| Test stamp and inspector mark of the fab | If the place matters | Name side and place in the notes |
| Bar code or serial number | Boards tracked by unit or inspected on an automated line | One fixed place on every assembly, outlined in silkscreen if a label is stuck on after test. Automated inspection needs a bar code with assembly number and serial number |
| White box for pen notes | Prototypes, boards marked by hand | Solid ink, for example in a corner |
| Type and rating of replaceable parts | Fuses and similar | Next to the holder |
| Part values | Hand-built boards | Close to the part, if there is room |
| Test points and header pins | Boards debugged by people | Real signal names, and which pin is ground. Not only J2 |
| LEDs, switches and jumpers | Same | What the LED shows, what the switch does, which jumper position is open and which connected. Clear without a lookup table |
| Pin counts | Large ICs and connectors | A tick at every fifth or tenth pin, or numbers at the corners |
| Assembly number, country of assembly | As required | - |

## Common Pitfalls, Myths & Trade-offs

<!-- rule: FPT-34 -->
### A Clean DRC Does Not Prove the Footprint
- **Action**: Do not accept passed electrical and design rule checks as proof that footprints and pin numbers are right. Inspect symbols, mapping and footprints by eye as well.
- **Conditions**: The checks compare layout with schematic. If symbol and footprint carry the same wrong pin, both agree and the check passes.
- **How to Check**: The review record names, for each new or changed library part, who compared it with the datasheet and when. Reviews: [design-reviews-and-checklists.md](./design-reviews-and-checklists.md).

<!-- rule: FPT-35 -->
### A Missing Toe Fillet Is Not a Weak Gull-Wing Joint
- **Action**: Shape gull-wing lands so that a good heel fillet can form and solder fills the gap under the foot. Judge joint strength by the heel, not by the toe.
- **Conditions**: Most of the strength comes from the heel fillet and the solder under the lead. Toe fillets add no noticeable strength. They may be missing, because the cut end of the lead is bare copper, which ordinary no-clean flux does not clean.
- **Exceptions / Trade-offs**: The land pattern standard still asks for land beyond toe and sides, for the process and for inspection. Keep that (FPT-08). If the lead is about as wide as the pad, side fillets have no room, which is no fault by itself. What a delivered joint must show: [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md).
- **How to Check**: Overlay the lead's foot at its largest and smallest position on the land. In both cases land remains behind the heel. In a joint section the heel is wetted and the gap filled.

## Related Topics

- [thermal-management.md](./thermal-management.md): thermal vias and relief at pads
- [dfa-and-assembly.md](./dfa-and-assembly.md): package choice, part spacing, bend distance of leads
- [placement-and-floorplanning.md](./placement-and-floorplanning.md): 3D fit check
- [connectors-press-fit-and-hardware.md](./connectors-press-fit-and-hardware.md): press-fit holes, flat flex cables
- [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md): stencil, pin-in-paste, pads for wave soldering
- [prototype-bring-up-and-rework.md](./prototype-bring-up-and-rework.md): hand soldering of exposed pads
- [dfm-and-fabrication.md](./dfm-and-fabrication.md): acute gaps at pads
- [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md): current in necks at pads
- [decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md): copper at decoupling capacitors
- [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md): mask type, immersion silver
- [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md): joint life with NSMD and SMD pads
- [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md): BGA fanout
- [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md): drill, hole tolerance, annular ring
- [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md): tenting, vias in pads
- [grounding-and-return-paths.md](./grounding-and-return-paths.md): mask openings for chassis bonds
- [panelization-and-board-outline.md](./panelization-and-board-outline.md): fiducials
- [flex-and-rigid-flex.md](./flex-and-rigid-flex.md): pads and coverlay openings on flex
- [dft-and-bringup.md](./dft-and-bringup.md): test pads, AOI
- [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md): voltage and isolation gaps
- [fab-assembly-release-and-reviews.md](./fab-assembly-release-and-reviews.md): drawing notes, assembly drawing
- [design-reviews-and-checklists.md](./design-reviews-and-checklists.md): reviews
- [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md): accept limits for joints, marking and solder mask

## Not Covered Here

- Land pattern dimensions (toe, heel, side and courtyard) for leaded, chip and QFN parts: use the part datasheet and confirm the applicable IPC standard and edition. Check IPC-7352 as an external reference.
- The nominal 0.07–0.15 mm lead-to-hole gap has no stated basis (per side or total). FPT-19 assumes per side. Follow specified maker or standard hole sizes.
- Pads, spacing and stencils for 0201 and 01005 parts: use the part datasheet and the assembler's design rules.
- Pad diameter around a component hole: use the part datasheet and the current IPC design standard.
- Distances from silkscreen to pad and from mask to non-plated hole and board edge: use the fab's design rules.
- Extra pad length for hand soldering: use the maximum land level, or a trial.

## Quick Review Checklist

- [ ] A second person compared every new or downloaded footprint with the datasheet, view from above confirmed (FPT-01, FPT-34)
- [ ] Footprint names follow one convention; chip sizes say inch or metric (FPT-02)
- [ ] Origins: surface-mount center, through-hole pin 1 (FPT-03)
- [ ] Every footprint has courtyard and height; DRC shows no overlap (FPT-01, FPT-04)
- [ ] Symbol pins and pads carry the same names (BGA in a tool that allows only numbers: checked conversion table). Diodes and polarized capacitors use A and K (or C for the cathode in the whole library), transistors G, S, D or B, E, C (FPT-05, FPT-06)
- [ ] Every connector and mate was laid on a 1:1 print (FPT-07)
- [ ] One land level per package type, compared with maker's pattern and current IPC standard (FPT-08)
- [ ] Lengthened pads only on hand-soldered parts (FPT-09)
- [ ] Isolation and hazardous-voltage pads meet separate air clearance and surface creepage limits (FPT-08, FPT-09, FPT-20)
- [ ] Traces at soldered pads are at most about 60 percent of the pad width, except in the listed cases (FPT-10)
- [ ] Check output mask and paste openings for reflowed pads. Document approved flux-only sites (SOL-33). Immersion silver needs full-pad paste (FIN-17). Verify full solder coverage for windowed pads and other solder steps. Flux alone cannot satisfy required paste. OSP and immersion silver fixture pads need paste and reflow or another documented solder step per DFT-15. Keep DFT-13 RF windows bare and outside fixture coverage (FPT-11, FPT-12)
- [ ] For each BGA or CSP pad, nominal wetted board-pad area divided by corresponding wetted package-pad area is 0.80–1.00 before rounding. Check both manufactured diameter extremes separately, record undersize and justify any slight oversize with engineering evidence (FPT-13, FPT-17)
- [ ] BGA pads on rigid boards are NSMD, or SMD with a reason from the table; no SMD on immersion silver (FPT-14)
- [ ] Only below 0.8 mm pitch when individual pads prevent routing, join neighboring balls on the same power or ground net. Keep signals NSMD. Each joined ball has a separate round opening matching signal-pad copper diameter, with webs between openings. Exclude immersion silver (FPT-15)
- [ ] The copper of SMD pads exceeds the opening by at least twice the mask registration tolerance, with no paste on the mask around them (FPT-16)
- [ ] Specify finished hole size and tolerance including plating and finish for leads and hardware. For soldered leads use the maker’s hole if given. Otherwise use the current standard or check both default extremes (smallest hole/largest finished lead and largest hole/smallest finished lead), including insertion error. Press-fit and pin-in-paste follow separate rules (FPT-18, FPT-19)
- [ ] Odd-shaped leads were measured; pads of component holes meet the annular ring (FPT-20)
- [ ] Polarity and local or remote pin 1 marks remain visible after assembly and match datasheets. If local pin 1 cannot fit, verify it on the assembly drawing and in the remote group. Use the drawing alone only if neither board location fits and the reason is recorded (FPT-21, FPT-22)
- [ ] Mask openings: one per soldered pad, plus listed exceptions (FPT-23)
- [ ] NSMD mask clearance, and the distance from each opening to copper not connected to the pad, are at least the fab's minimum and its registration tolerance (FPT-24)
- [ ] Check minimum edge-to-edge web against fab limits (default 3 mil). Shared openings require assembler agreement as a last resort after clearance, process and land-level alternatives. Never share openings on joined BGA copper (FPT-15, FPT-25)
- [ ] Mask clearance at non-plated holes and board edge follows the fab's values (FPT-26)
- [ ] Silkscreen keeps the fab's distance from pads, mask openings, vias and non-plated holes (FPT-27)
- [ ] Silkscreen stroke at least the minimum of the fab's process (6 mil (0.15 mm) until it answers). Height at least 50 mil (1.3 mm), down to 36 mil (0.9 mm) with a written reason, less only with a finer process (FPT-28, FPT-29)
- [ ] No solid ink area over 0.5 × 5 in (12.7 × 127 mm) unless the ink is UL-qualified (FPT-29)
- [ ] Each designator is unique and assignable to its part, on board or assembly drawing (FPT-30, FPT-31)
- [ ] Board and schematic were compared again after renumbering (FPT-31)
- [ ] Silkscreen outlines suit the inspection method; no ink under parts smaller than 0805 (FPT-32)
- [ ] The board has name, revision or date, owner and room for fab marks; a fixed place for serial number or bar code if units are tracked, for a bar code if inspection is automated (FPT-33)
- [ ] No copper mark and no area for fab marks lies in an isolation or voltage gap (FPT-29, FPT-33)
- [ ] Gull-wing lands leave room for a heel fillet at both extreme foot positions (FPT-35)
