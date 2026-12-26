# Panelization and Board Outline

## When to Read This

- Size or shape of a rigid board (flex: [flex-fabrication-and-terminations.md](./flex-fabrication-and-terminations.md)), and how many fit on a production panel.
- Several boards are assembled together, or one is too small or oddly shaped for the line.
- V-score, breakaway tabs and routing: choice and details.
- Outline, slots, cutouts, cavities, tooling holes, fiducials, datums, panel drawing.

Terms: **production panel** = the sheet the fab processes. **Assembly panel** (also array or subpanel) = the piece with one or more boards that goes through assembly. **Rail** = a scrap laminate strip along its edge. **Conveyor rails** = the machine guides carrying the panel. **Web** = the laminate left between opposite V-score grooves.

Where to start:
- Freezing a board outline: PNL-01 to PNL-05, PNL-19 to PNL-22.
- Designing an assembly panel: PNL-01, PNL-08 to PNL-11, PNL-26 to PNL-28, PNL-31.
- V-score or tab details: PNL-11 to PNL-18, PNL-33, PNL-34.
- Fiducials and datums on a single board: PNL-27 to PNL-30.

## Core Rules & Quantitative Guidelines

<!-- rule: PNL-01 -->
### Who Designs the Panel
- **Action**: Release single-board fabrication artwork. The fab lays out the production panel. The assembler defines the assembly panel. Design panels yourself only for volume or in-house assembly, with the production engineer.
- **Conditions**: Panel design depends on the machines and process of the company that runs the panel. For prototypes and small quantities the fab does it for you, and does it better.
- **Exceptions / Trade-offs**: Outline shape, copper pullback, parts near the edge and fiducials decide how the board can be panelized and separated, so settle PNL-11 before placement. IPC-2221 and IPC-2222 give further panel guidance.
- **How to Check**: Identify both panel owners. When suppliers design the panels, check for single-board artwork, assembler review of the outline and a defined separation method. Array deliveries also need a separate drawing (PNL-31).

<!-- rule: PNL-02 -->
### Boards per Production Panel
- **Action**: Before freezing the outline, compare alternatives by boards per production panel.
- **Limit / Target** (rule of thumb): Per axis, n = floor((U + g) / (a + g)). Use one unit for usable length U, board length a and gap g (zero for shared scores, PNL-04). Multiply axis counts. Try 90° rotation. For array delivery, substitute the array dimension for a, including rails and internal gaps. Apply g between arrays. Multiply arrays per panel by boards per array.
- **Conditions**: Series production. Fabs process and charge whole panels, and laminate, prepreg, foil, mask and chemicals are used up by panel area. Material is about 30 to 40% of total cost.
- **Exceptions / Trade-offs**:
  - Do not spend time on this for prototypes or a small build that will not be repeated.
  - If a small cut in area brings another row or pair of boards onto the panel, look for that area. In one example, 14 in² (90 cm²) less board area raised the count from six to eight on an 18 × 24 in (457 × 610 mm) panel.
  - Ask the fab for comments on the outline while you are still defining it. All cost drivers together are in [fabrication-cost-and-yield.md](./fabrication-cost-and-yield.md).
- **How to Check**: Reserve coupon space once (PNL-06) before counting. Reduce U for any separate strip inside the usable area. For irregular free area verify fit on the drawing. Record board count and utilization on the fab's panel for this outline and one slightly smaller along each axis.

Example for individual boards at equal panel price and yield, 18 × 24 in panel, 16 × 22 in usable, 0.1 in gap.

| Board | Area | Boards per panel | Cost per board |
| :--- | :--- | :--- | :--- |
| 5 × 7 in (127 × 178 mm) | 35 in² | 3 × 3 = 9 | Reference |
| 5.8 × 6 in (147 × 152 mm) | 34.8 in² | 2 × 3 = 6 | 50% more |

Effect of poor use on total cost, as one source gives it. The percentage is the used part of the usable area, not of the whole panel:

| Usable area filled | 100% | 90% | 80% | 70% | 60% | 50% |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Total cost | reference | +15% | +30% | +45% | +60% | +75% |

<!-- rule: PNL-03 -->
### Production Panel Sizes
- **Action**: Ask the fab which panel sizes it runs and fit the board to one of them. Without an answer, plan for 18 × 24 in (457 × 610 mm).
- **Limit / Target** (fab capability, confirm with your fab): See the table.
- **Conditions**: Practically every fab can build 18 × 24 in, so the design can move between fabs. One source says that any other size costs extra. A size new to the fab needs new tooling and causes delay. The bigger the panel, the fewer fabs can run it.
- **Exceptions / Trade-offs**: A panel only slightly larger than the board helps with advanced features, because the area to register is smaller (PNL-35). For mixed dielectrics and sequential lamination, one of the fab's fixed standard sizes works well. Fabs in Asia and Europe use metric sizes that differ slightly. Many Asian fabs cut panels to any size to save material.
- **How to Check**: The fab has confirmed in writing the panel size used in PNL-02. If it is not 18 × 24 in, a second fab can run it too, or the reason is recorded.

| Panel | Availability |
| :--- | :--- |
| 18 × 24 in (457 × 610 mm) | Most common |
| 20 × 27 or 21 × 27 in (508 or 533 × 686 mm) | Very common |
| 12 × 24, 14 × 18, 16 × 18, 21 × 24, 24 × 30, 24 × 32 in | Common; a fab usually has four to eight standard sizes |
| 24 × 36 in (610 × 914 mm) | Uncommon: very high volume or backplane specialists. 22 × 34 in was advanced capability in 2003 |
| Widths of 12, 13, 14, 16, 17 and 18 in, lengths of 14 to 24 in | List of one large Asian fab |

<!-- rule: PNL-04 -->
### Usable Area and Gap Between Boards
- **Action**: Plan with the usable area of the production panel, not its full size, and leave a gap between routed boards.
- **Limit / Target** (fab capability, confirm with your fab): Default for an 18 × 24 in panel: 16 × 22 in (406 × 559 mm) usable. Gap between board edges 0.100 in (2.5 mm). V-scored boards can stand edge to edge without a gap.
- **Conditions**: The border holds tooling, registration marks and copper thieving. The gap serves separation and applies between arrays too.
- **Exceptions / Trade-offs**: The sources disagree on the border. Most of them give the default, but one fab leaves only 15.2 in (386 mm) on the 18 in side. If your layout needs more, ask first.
- **How to Check**: Draw borders to scale. Verify complete boards or arrays, gaps and coupons fit the confirmed usable area.

| Case | Border | Usable area (18 × 24 in panel unless stated) |
| :--- | :--- | :--- |
| Multilayer panel, usual figure | 1 in (25 mm) on each side | 16 × 22 in |
| Two-layer panel | 0.5 in (13 mm) on each side | 17 × 23 in (432 × 584 mm) |
| General figure, no layer count given | 1.0 to 1.2 in (25 to 30 mm) in total per axis | 17 × 23 to 16.8 × 22.8 in |
| Large Asian fab, multilayer with solder mask | 1.8 in (46 mm) in total per axis; more on the 18 in side | 15.2 × 22.2 in (386 × 564 mm) |
| Same fab, chip packaging, 12 × 18 in panel | 2 and 3 in in total | 10.0 × 15.0 in (254 × 381 mm) |
| Same fab, HDI with microvias, 16 × 18 in panel | 2 and 3 in in total | 14.0 × 15.0 in (356 × 381 mm) |

A well-designed panel turns about 70% of its full area into boards. The nine 5 × 7 in boards of PNL-02 fill 73% of the full panel or 89% of the usable area: compare only on the same basis.

<!-- rule: PNL-05 -->
### Nesting and Rotating Odd Shapes
- **Action**: If the board is not a rectangle, rotate and nest two or more images into each other before you accept a poor count. Work it out with the fab.
- **Limit / Target** (example from a figure): Choosing a panel that held four boards instead of three raised its use from 60 to 75%. Two L-shaped boards, one turned by 180°, share one rectangle.
- **Exceptions / Trade-offs**: Gold edge fingers limit rotation and nesting (PNL-07). Turning a board on the panel against glass weave skew can cost boards per panel or force a larger panel, see [high-speed-materials-and-loss.md](./high-speed-materials-and-loss.md).
- **How to Check**: Compare boards per panel for the plain and the nested arrangement. Every edge can still be separated by a method from PNL-11.

<!-- rule: PNL-06 -->
### Coupons and Other Extras on the Panel
- **Action**: Reserve panel area for what the fab and you add outside the boards, and tell the fab early about your own coupons.
- **Conditions**: The table lists what may be added. A coupon usually counts as a separate image. Demanding registration needs extra tooling features, which take area from the boards. Some process equipment also limits panel size.
- **Exceptions / Trade-offs**:
  - Contents of coupons: impedance in [impedance-control.md](./impedance-control.md), microsections (one coupon per plating cycle) in [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md), insertion loss (up to 8 in or 20 cm long, by test method) in [high-speed-materials-and-loss.md](./high-speed-materials-and-loss.md), life of plated holes in [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md).
  - Distance of thieving copper from circuits and fiducials is in [dfm-and-fabrication.md](./dfm-and-fabrication.md).
- **How to Check**: Check all ordered coupons on the fab drawing. Count those inside arrays with the array and reserve separate space for others. Reconcile board count with pricing.

| Item | Purpose |
| :--- | :--- |
| Customer coupons | Your own inspection |
| Internal coupons | Destructive tests during manufacture |
| Tooling holes in the border | Register panel, artwork, drilling and routing |
| Thieving pattern on outer layers | Evens out the plated area |
| Venting pattern on inner layers | More even lamination |
| Text | Help for operators |

<!-- rule: PNL-07 -->
### Boards With Gold Edge Fingers
- **Action**: Arrange boards with plated edge fingers so that the fingers can lie at the edge of a panel piece during plating. Ask the fab for the extra gap this needs, and specify the chamfer of the fingers.
- **Conditions**: The fab usually shears or routes the panel into pieces, tapes them so that only the fingers are open, strips the solder there, and plates nickel and gold before the boards are cut out.
- **Exceptions / Trade-offs**: This limits rotation and nesting and can force a panel size with poorer use. The chamfer is cut after the boards are separated from the panel. If you want boards with fingers delivered in an array, ask whether the chamfer can still be made. Finger plating is in [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md).
- **How to Check**: On the panel drawing every row of fingers faces an edge that can be opened before plating. The fabrication drawing shows the chamfer. The fab has confirmed gap and boards per panel.

<!-- rule: PNL-08 -->
### Size and Shape of the Assembly Panel
- **Action**: Give what goes through the line two straight parallel edges and a size inside the range of the assembler's conveyor rails. If a board is too small or cannot slide along them, for example a round one, join several boards or add rails that are scrapped after assembly.
- **Limit / Target** (rule of thumb, confirm with your assembler): Smallest outer dimension at least 2 in (51 mm). Typical conveyor rails take widths from a few inches to over 20 in (508 mm).
- **Conditions**: Machine assembly. The production panel is often cut into assembly panels. An array of 3 by 5 gives 15 assemblies per pass, which saves line time.
- **Exceptions / Trade-offs**:
  - Keep to the line's standard dimensions. A panel only 1 cm (0.4 in) wider than the conveyor rails can cost much more, because the factory must retool.
  - Arrays of small boards also need less handling and make steps that need alignment, such as the fab's electrical test, more efficient.
- **How to Check**: The assembler has stated the smallest and largest panel for every machine on the line. Both your outer dimensions lie in that range, the smaller one at least 2 in unless the assembler accepts less.

<!-- rule: PNL-09 -->
### Panel Stiffness, Support and Openings
- **Action**: Place tabs so that every board is well supported during paste printing, placement and inspection. Do not simply pack in as many boards as possible. Fill a large opening or a poorly supported area with a knockout, a piece of laminate without parts or traces that is scrapped after separation.
- **Conditions**: With badly placed tabs, boards sag under the stencil or vibrate in the placement machine. The panel must also be stiff enough without a fixture while an inspection system moves it. Critical are panels with prerouted breakaway boards and bare boards thinner than 30 mil (0.76 mm).
- **Exceptions / Trade-offs**: If the panel will be wave soldered, large openings must be filled, because solder can lap over their edges onto the top side. Obtain the opening size threshold and its units from the assembler. For reflow alone filling is optional and serves stiffness.
- **How to Check**: On the panel drawing, look for boards or corners that hang far from a tab or rail, and for openings. For wave soldering, each opening above the assembler's limit has a knockout. For thin or prerouted panels, the assembler has confirmed that no carrier is needed.

<!-- rule: PNL-10 -->
### Rails and Removable Edges
- **Action**: Add a rail or a removable edge strip where parts, connectors or fiducials would otherwise stand in the strip the machines need. Remove it after soldering.
- **Limit / Target** (rule of thumb): Along the transport edges, keep the free strip that [placement-and-floorplanning.md](./placement-and-floorplanning.md) gives. No source gives a rail width. It follows from that strip and from the tooling holes (PNL-26) and fiducials (PNL-28) on the rail.
- **Conditions**: Parts close to the finished edge, overhanging parts, and through-hole connectors near the edge that must be wave soldered.
- **Exceptions / Trade-offs**: Every strip costs panel area and a separation step. Prefer a rotary cutter or V-score to routing for its removal (PNL-33). An edge with overhanging parts cannot be V-scored (PNL-15).
- **How to Check**: Draw the machine strip of the assembler on the panel. It contains no part bodies, tall or overhanging parts included. The drawing marks the rail as scrap and shows how it is removed.

<!-- rule: PNL-11 -->
### Choosing How Boards Are Separated
- **Action**: Choose the method from the shape and quality of each edge, and combine methods: score long straight edges, rout corners, curves, connector cutouts and edges that must be accurate or smooth.
- **Conditions**: See the table. Settle this before placement, because it decides copper pullback and part distances.
- **Exceptions / Trade-offs**: Scoring is cheap and fast and uses the panel best. Its broken edge is rough, less accurate and unsealed, so it can take up moisture. Routed edges are smooth and more accurate but need a gap between the boards.
- **How to Check**: Mark every edge of the board with its method. No curve is scored, no scored edge has an overhanging part, and every routed board is held by tabs. The assembler has agreed.

| Method | Use for | Do not use for | Rules |
| :--- | :--- | :--- | :--- |
| V-score | Straight edges of ordinary quality, hand or cutter separation | Curves, overhanging parts, very thin or very thick boards, edges with a tight fit | PNL-12 to PNL-16, PNL-34 |
| Routing with perforated tabs | Any shape, smooth edges, breaking by hand or cutting pliers | Edges where a small stub or burr at the tab does harm | PNL-17, PNL-18 |
| Routing with solid tabs | Strong panels | Lines without a mill, laser or tab cutter | PNL-17, PNL-33 |
| Punching | Very high volume, laminate suited to punching | Ordinary FR-4 | PNL-36 |
| Saw | A few boards, no other tool at hand | Series, fine edges | Copper-free channel in [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md) |

<!-- rule: PNL-12 -->
### V-Score Lines Run Straight and Edge to Edge
- **Action**: Draw every V-score as a straight line parallel to a panel side, from one panel edge to the other. For a board that is not rectangular, rout a slot along the contour and score a straight line beside it. Let the slot run across the score line, so that breaking the line frees the contour.
- **Conditions**: The blades run straight through and cannot stop or turn inside the board. Scoring in both directions is possible, the panel is then turned by 90°. Rout the round corners where score lines cross.
- **Exceptions / Trade-offs**: Interrupted scores (jump scores) need a machine with programmed blade distance, so ask the fab first. Otherwise a line also cuts everything else in its path, so boards must align in rows and columns.
- **How to Check**: Extend each score line across the whole panel. It crosses no board and no copper, except a test coupon meant to be cut (PNL-16). Each interrupted line has the fab's agreement.

<!-- rule: PNL-13 -->
### V-Score Web and Angle
- **Action**: On the drawing of the assembly panel, specify the remaining web and the full angle of the groove for your board thickness. Take a thinner web if the boards are broken by hand, a thicker one with a separation tool if the panel must stay stiff through assembly.
- **Limit / Target** (fab capability, confirm with fab and assembler): Webs in the table, each ± 4 mil (0.10 mm). Angle 30° ± 5°, cut from both sides, read here as the full angle. Blades of 20° to 30° and of 90° are in use.
- **Conditions**: Straight edges, 25 to 125 mil (0.64 to 3.18 mm). Outside, ask whether scoring is possible. Use unrounded mils. Between rows (39–40 or 70–71, endpoints excluded), obtain fab and assembler agreement on web before checking. For example, 1.00 mm ≈ 39.37 mil. For supplier panels (PNL-01) obtain dimensions and check copper and parts.
- **Exceptions / Trade-offs**:
  - One source's drawings suggest 30° per side, roughly doubling groove width (PNL-14). Another shows full angle. Specify “full angle” and confirm with the fab.
  - The web is the main factor in the breaking force. The angle and the width of the pieces follow, because they set the lever.
  - A common rule leaves one third of the thickness: 21 mil, not 15, on a 62 mil (1.57 mm) board. Default: the table, because it has a tolerance. Agree on a thicker web if the panel sags or is separated by a cutter.
  - One source asks for a much thicker board as the minimum for scoring. That contradicts this table and would exclude most boards, so ask the fab for its minimum.
- **How to Check**: Check web, tolerance, full angle, separation method and responsible party on the array drawing. Measure first-panel webs by caliper gauge or at the edge.

| Board thickness | Remaining web |
| :--- | :--- |
| 25 to 39 mil (0.64 to 0.99 mm) | 12 mil (0.30 mm) |
| 40 to 70 mil (1.02 to 1.78 mm) | 15 mil (0.38 mm) |
| 71 to 125 mil (1.80 to 3.18 mm) | 25 mil (0.64 mm) |

<!-- rule: PNL-14 -->
### V-Groove Width and Copper Pullback
- **Action**: Calculate surface groove width and keep copper and other features outside it with margin.
- **Limit / Target** (calculated from the geometry): Groove width G = (T − w) × tan(θ/2), with board thickness T, web w and full groove angle θ; each side reaches G/2 from score line. Pullback (default about 1 mm from edge, about half on tight boards): [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **Conditions**: Equal groove depths, sharp-tipped blade. Real grooves are wider: tips are intentionally blunted (chamfer or radius) against wear and breakage, worn blades cut deeper to hold web, and off-center webs widen one groove. Ask the fab for tip width.
- **Exceptions / Trade-offs**: A 90° included angle can consume the smaller pullback or even the default (52 mil or 1.32 mm reach at 125 mil with 21 mil web). For the ambiguous 30° ± 5° callout, plan with twice the stated angle and at least default pullback. Never double 90°. If its meaning is unclear, await fab confirmation.
- **How to Check**: Use maximum permitted thickness, minimum web and largest confirmed included angle below 180°, or the worst combination the fab permits. On both outer layers require score-line-to-copper spacing of at least unrounded G/2 plus a fab-confirmed margin for actual geometry. Exclude intentional coupon cuts (PNL-16). Leave unconfirmed geometry unverified.

| Fixed board thickness, web, angle | Reach G/2 if it is the full angle | G/2 if it is the angle of each side |
| :--- | :--- | :--- |
| 62 mil, 15 mil, 30° | 6 mil (0.16 mm) | 14 mil (0.34 mm) |
| 62 mil, 11 mil, 35° (worst web and angle at 62 mil) | 8 mil (0.20 mm) | 18 mil (0.45 mm) |
| 125 mil, 21 mil, 35° (worst web and angle at 125 mil) | 16 mil (0.42 mm) | 36 mil (0.92 mm) |
| 62 mil, 15 mil, 90° | 24 mil (0.60 mm) | — |

<!-- rule: PNL-15 -->
### Parts Near a V-Score
- **Action**: Do not score an edge that a part overhangs. Keep tall parts away from every score line, at the distance fab and assembler give for their tools.
- **Limit / Target** (rule of thumb, example only): Parts taller than 25 mm (1.0 in) at least 5 mm (0.2 in) from the score line.
- **Conditions**: Applies to both board sides. Some connectors are designed to overhang the edge.
- **Exceptions / Trade-offs**: The example says nothing about lower parts. Ask about the cutter that separates the assembled boards as well. Ceramic capacitors and other parts sensitive to bending need their own distance from separated edges. The sources give none for scored edges, so ask the part maker and the assembler, see [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md) (SJT-32).
- **How to Check**: Compare part bodies, not footprints, with every score line in the 3D view. No body crosses a line. Tall parts keep the distance confirmed for their height, and parts sensitive to bending the one confirmed for them.

<!-- rule: PNL-16 -->
### V-Score Dimensions, Alignment and Inspection
- **Action**: On a scored panel give these dimensions with tolerances: hole to score, score to score, top depth, bottom depth, web and angle. Measure hole to score from hole center to groove center, and score to score between groove centers. Provide features to align the blades.
- **Conditions**: Standard alignment uses two mechanically drilled holes on one axis of the panel. If the groove must match the outer-layer image closely, provide metal fiducials or holes in all four corners for a camera. The fab may add holes of its own for scoring. The sources give no position tolerance, so ask for it.
- **Exceptions / Trade-offs**: Grooves are cut in alternating directions, which gives edges of different quality. If one edge is critical, ask for a fixed cutting direction for that groove only, because it slows the work. Give each score an independent coupon trace with test points at both ends. Test every pair after scoring. An open passes and continuity flags a missing cut. This checks neither depth nor position. See [dft-and-bringup.md](./dft-and-bringup.md) (DFT-29).
- **How to Check**: Omit each score in turn on the overlay. Its trace must remain connected despite all other cuts. Verify all six dimensions and actual thickness on the drawing. Wrong programmed thickness shifts the web off center. On a sample cross-section compare both depths with the drawing and check for lateral offset between grooves.

<!-- rule: PNL-17 -->
### Breakaway Tabs
- **Action**: Put the perforation holes of a tab along the final edge of the board, not in the middle of the tab or at its outer edge. Use enough tabs to hold the board (PNL-09), but no more, because each one takes time to separate. Get the tab detail from the assembler.
- **Limit / Target** (rule of thumb): Five holes per tab are typical, three the minimum. With fewer, set them closer together. One source gives tabs a width of a few millimeters.
- **Conditions**: Holes elsewhere leave a stub of laminate that sticks out. Without holes, the cutter that removes the tab can leave a heavy burr.
- **Exceptions / Trade-offs**:
  - Solid tabs are stronger, but need a mill, a laser or a tab cutter. Ask the assembler which it has.
  - To break a perforated tab by hand, grip it with pliers, bend it up until it cracks, stop, then bend it back down and off, so that the board does not delaminate. Strong angle cutters also work.
- **How to Check**: On each perforated tab, at least three holes lie in a row on the board side, at the outline. Break a sample panel and look for stubs outside the outline and for delamination.

Example of a tab detail, read as inches because the figure prints no unit:

| Feature | Value |
| :--- | :--- |
| Width of the routed slot | 93 mil (2.36 mm) |
| Hole diameter | 31 mil (0.79 mm) |
| Hole pitch, center to center | 50 mil (1.27 mm); 19 mil (0.48 mm) between holes |
| Position of the row | Hole centers 10 mil (0.25 mm) outside the slot edge, toward the board |
| Holes per row | Five; one row on the board side, or a row on both sides of the tab |

<!-- rule: PNL-18 -->
### Parts and Copper Near Tabs
- **Action**: Keep parts and copper away from the perforation holes of every tab, and do not place tabs next to surface-mount parts.
- **Limit / Target** (rule of thumb): All parts at least 100 mil (2.5 mm) from the holes. Ceramic chip capacitors about twice as far, value in [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md). Copper: see [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **Conditions**: Measure from the edge of the holes, not from the board outline. With the example in PNL-17 the holes reach 26 mil (0.65 mm) into the board, so 100 mil from the holes is about 126 mil (3.2 mm) from the outline.
- **Exceptions / Trade-offs**: Bending and snapping can crack a ceramic capacitor, which then fails at once or much later. If the distance cannot be kept, move the tab. Precision resistors, voltage references and small chip-scale packages also suffer from bending.
- **How to Check**: Draw a keepout around each group of holes on both sides and run DRC for part bodies and for copper on all layers. Check ceramic capacitors with their own, larger keepout.

<!-- rule: PNL-19 -->
### Outline Data and Tolerance
- **Action**: Supply outline and cutouts as finished board dimensions, not as a router path. Put a tolerance on outline, cutouts and key slots, and treat them as fit requirements.
- **Limit / Target** (fab capability, confirm with your fab): A profile tolerance of 5 mil (0.13 mm) is acceptable to most fabs for routed and scored edges. State on the drawing whether you mean plus/minus or the total zone width; the source does not say.
- **Conditions**: The fab offsets the cutter centerline into scrap by one radius and compensates for bending. Supplying a tool path as outline introduces a radius error (PNL-23).
- **Exceptions / Trade-offs**: Too small is as bad as too large: a misplaced or wrong key slot prevents mounting. Do not rely on the 5 mil for a scored edge that is broken by hand (PNL-34). Rout edges that must fit tightly. If a routed edge or slot must lie accurately to the outer-layer copper, ask the fab for routing with camera alignment. No source gives its tolerance. Wording of the note: [fab-assembly-release-and-reviews.md](./fab-assembly-release-and-reviews.md).
- **How to Check**: The outline layer is one closed line that matches the mechanical drawing, and the drawing says "finished dimensions". For every edge, cutout and slot that mates with something, calculate the fit at both tolerance limits.

<!-- rule: PNL-20 -->
### Internal Corners and Router Size
- **Action**: Allow a radius at every internal corner, and make it as large as the mating part permits. Every internal corner must be routed.
- **Limit / Target** (fab capability): Typical routers have a diameter of 39 to 79 mil (1.0 to 2.0 mm). Default note: internal corners 1.0 mm (39 mil) radius maximum. Half the router diameter is the smallest radius it can leave, so this note still permits all of these routers.
- **Conditions**: A routed slot cannot be narrower than its router. The table gives the example of one shop.
- **Exceptions / Trade-offs**: A smaller maximum radius rules out the larger routers. Small routers cut much more slowly: 0.5 mm feeds at about a quarter of the rate of 2.0 mm. A 2003 capability chart lists a radius of 62 mil (1.57 mm) as standard and 16 mil (0.41 mm) as advanced. If the mating part allows it, ask whether a larger maximum than 1.0 mm costs less.
- **How to Check**: Compare the smallest internal radius and the narrowest slot in the outline with the fab's router list. Place the mating part in the 3D model with the largest radius the note permits.

| Router diameter | Smallest internal radius | Feed (example shop) |
| :--- | :--- | :--- |
| 0.50 mm (20 mil) | 0.25 mm (10 mil) | 0.3 m/min |
| 0.60 mm (24 mil) | 0.30 mm (12 mil) | 0.4 m/min |
| 0.80 mm (31 mil) | 0.40 mm (16 mil) | 0.6 m/min |
| 1.0 mm (39 mil) | 0.50 mm (20 mil) | 0.8 m/min |
| 1.6 mm (63 mil) | 0.80 mm (31 mil) | 1.1 m/min |
| 2.0 mm (79 mil) | 1.0 mm (39 mil) | 1.1 m/min |
| 3.175 mm (125 mil) | 1.6 mm (63 mil) | 1.2 m/min |

<!-- rule: PNL-21 -->
### Large Holes Are Cutouts
- **Action**: Draw a hole that is too large to drill as a board cutout, not as a padstack. Leave it out of the drill chart and tolerance it like the outline.
- **Limit / Target** (fab capability, confirm with your fab): Most fabs drill holes of less than 0.250 in (6.35 mm). Drilled holes hold ± 3 mil (0.08 mm) on the diameter, routed ones only the outline tolerance (PNL-19).
- **Exceptions / Trade-offs**: The same source also names 0.200 in (5.08 mm) as the border. Between 0.200 and 0.250 in ask the fab which way it makes the hole, and document it that way. If a large hole must be accurate, reduce it to a drilled size.
- **How to Check**: Sort the drill chart by size. It holds nothing of 0.250 in or more, and entries from 0.200 in up are agreed with the fab. Each larger hole is on the outline layer and has a tolerance.

<!-- rule: PNL-22 -->
### Slots
- **Action**: Tell the fab the finished size of each slot, and whether it is plated. Let the fab choose between routing and overlapping drill hits.
- **Limit / Target** (rule of thumb): Slots shorter than about 2 to 3 times the tool diameter are drilled hole by hole. Longer drilled slots are made ends first, then by halving the gaps, so that the bit bends less.
- **Conditions**: Routers can also make plated slots, and large unplated holes over which the resist film (tent) could break. A laser can cut slots and free shapes too.
- **Exceptions / Trade-offs**: The narrowest routed slot is set by the smallest router (PNL-20). Slots that lengthen creepage at an isolation barrier need the width that the safety standard demands, which may be more than the fab's minimum, see [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md) and Not Covered Here.
- **How to Check**: Each slot appears once in the data, on the drill or on the rout layer, with finished width, length and plating. Width and length pass the fab's limits, and an isolation slot also passes the safety standard.

<!-- rule: PNL-23 -->
### Material Left Between Holes and Cut Edges
- **Action**: Leave enough laminate between a non-plated hole and the board edge, and between two neighboring routed edges. Ask the fab for both minimum widths.
- **Conditions**: A hole too close to the edge breaks out. A thin strip between two cuts cracks or breaks. Copper to edge is a separate check, see [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **Exceptions / Trade-offs**: Perforation holes of tabs are meant to break and are exempt.
- **How to Check**: On a CAM copy use the finished cut boundary with zero stroke width. Alternatively, stroke each compensated cutter centerline at tool diameter and use the swept edge on the retained side (PNL-19). Represent non-plated holes by their bore diameters. Check shortest edge gaps, hole perimeter to cut (pad to trace) and cut to cut, ignoring nets. Apply respective fab minima.

<!-- rule: PNL-24 -->
### Thinned Edges and Cavities
- **Action**: Use depth-controlled routing to thin board edges for guide rails, or to open a cavity down to an inner layer. If the depth must be accurate relative to an inner copper layer, ask for electrical depth sensing and connect that layer, by extra holes and traces or bus bars, to a conductive board or panel edge.
- **Conditions**: The router senses when it touches the copper, so local differences in pressed thickness no longer count. Without this, depth is measured from the surface by contact, or from a map of measured points.
- **Exceptions / Trade-offs**: No source gives a depth tolerance. Copper that reaches the edge as a sensing connection breaks the usual pullback, so end it in scrap area and agree on it with the fab. It must never cross an isolation barrier, see [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **How to Check**: The drawing shows depth, tolerance and the surface or layer from which it is measured. For electrical sensing, trace the connection from the inner layer to the edge in the layout. Test the depth on a cross-section of the first panels.

<!-- rule: PNL-25 -->
### Quality of Routed Edges
- **Action**: Leave tool and direction to the fab, but name the edges and surfaces that are critical: edges that must be free of tips, slots whose two sides both belong to the product, and finishes that scratch easily.
- **Conditions**: One side of a router cut is always better than the other. The fab routes outlines counterclockwise and cutouts clockwise, so that the good side is on the board.
- **Exceptions / Trade-offs**:
  - Where both sides of a single cut are board, one of them gets the poorer edge.
  - A board can shift just before it comes free and keep a small tip, which must be removed by hand. If that is not acceptable, ask for burr-free ("pressure foot") routing.
  - Avoid cuts that free small loose pieces, because they clog the dust extraction and spoil the cut.
  - Routing comes after the final finish. For a delicate surface expect the fab to need a cover sheet over the stack.
- **How to Check**: The drawing marks the critical edges and surfaces. In the rout data, look for small pieces that fall out. Inspect first boards for tips, burrs and scratches.

<!-- rule: PNL-26 -->
### Tooling Holes
- **Action**: Put tooling holes on the assembly panel for test fixtures and through-hole assembly machines, and in the board itself if it goes through them singly. Leave the tooling of the production panel to the fab.
- **Limit / Target** (rule of thumb, confirm with your assembler): On the panel at least three holes, usually 125 mil (3.2 mm) in diameter, unplated, about 200 mil (5.1 mm) from the panel edge.
- **Conditions**: Taken to the hole center, 200 mil puts the end of the hole 263 mil (6.7 mm) from the panel edge. Its rail must be wider by the strip of laminate of PNL-23.
- **Exceptions / Trade-offs**:
  - Holes in a rail are lost when the boards are separated. A board that goes through such a fixture or machine after that, or is delivered singly for it, needs its own. In one published example each board has three. Before placement, ask the fixture builder for number, size and place, and whether unplated mounting holes will do.
  - If boards must stay on pins after they are cut out of the production panel, ask the fab whether it needs holes in them. This takes a product-specific fixture, seldom chosen for small volumes.
- **How to Check**: Count the holes on the assembly panel and on each board that goes through a fixture or such a machine singly. Check size, plating (none) and edge distance against the fixture data of assembler and test house. None lies under a part.

Tooling in the border of the production panel (fab capability):

| Feature | Typical |
| :--- | :--- |
| Lamination tooling holes | 0.125 to 0.250 in (3.2 to 6.4 mm) in diameter |
| Lamination tooling slots | 0.187 × 0.250 in (4.7 × 6.4 mm); four slots on the panel axes let the layers grow and shrink |
| Pins that hold the drill stack | 3/16 in (4.8 mm), hardened; thinner pins let the stack move |
| Pins for routing | Two or four by hand, two on one axis with automatic loading, two to eight in a pinned stack |

<!-- rule: PNL-27 -->
### Fiducial Size and Clear Area
- **Action**: Make fiducials in the outer copper layer of the side they serve, never in silkscreen. Open the solder mask around them, and keep silkscreen, paste, holes and other copper out of the opening.
- **Limit / Target** (rule of thumb, confirm with your assembler): Round copper pad of 40 mil (1 mm). Mask opening at least 2 times the pad diameter, 80 mil (2 mm); preferred 3 times, 120 mil (3 mm).
- **Conditions**: All boards placed by machine. Copper is positioned much more accurately than silkscreen. Contrast to the surroundings matters more than shape, and square pads work too.
- **Exceptions / Trade-offs**:
  - A fiducial is floating copper. Never put one, global or local, in an isolation gap, see [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md) (CLR-07).
  - Another working example is a 35 mil (0.89 mm) pad in a 100 mil (2.5 mm) opening.
  - The surface finish changes how a fiducial reflects light. Name the finish in the assembly data, so that the vision settings match, above all when you change it.
- **How to Check**: Verify one common padstack, pad size, opening, isolation exclusions and stated finish. DRC each served face: no copper except the fiducial pad on that outer layer, no holes, silkscreen or paste in the opening.

<!-- rule: PNL-28 -->
### Number and Position of Global Fiducials
- **Action**: Place global fiducials far apart near the corners of the board, on every side that carries surface-mount parts, and also on the assembly panel. Arrange them asymmetrically, so that a turned board cannot match.
- **Limit / Target** (rule of thumb, confirm with your assembler): Default to three marks in three corners per surface-mount side on each board and panel. Allow ≥150 mil (3.81 mm) from fiducial copper perimeter to the outline edge under the conveyor rail. The source omits the origin. Confirm this convention with the assembler.
- **Conditions**: Nearer to the edge the conveyor rails hide them. On a board that stays in a panel, the panel edge is the one they cover. Ask the assembler whether its own fiducials may stand closer to the board edge. Automated inspection also asks for three corners; after reflow, solder joints can serve instead.
- **Exceptions / Trade-offs**: The sources name two to four per board. Two can do on small boards if the assembler agrees. With four, shift one out of symmetry. The company that designs the panel adds the panel fiducials.
- **How to Check**: Count per surface-mount side. Reject patterns matching after 180° rotation or 90° on squares. Measure shortest copper-to-edge gap (for a 40 mil round pad, center ≥170 mil from straight edge). Check for obstruction by clamps, rails or parts.

<!-- rule: PNL-29 -->
### Local Fiducials
- **Action**: Ask the assembler which parts need local fiducials, and add them only there, on the same side as the part.
- **Limit / Target** (rule of thumb): Two per part, at diagonally opposite corners.
- **Conditions**: Candidates are fine-pitch parts and parts with many pins, such as a large processor or FPGA, with leads on four sides or with an area array. They also help where the board itself varies, for example uneven shrinkage of ceramic substrates.
- **Exceptions / Trade-offs**: Each local fiducial improves accuracy but slows placement, which counts in volume production. A single fiducial in the middle of the footprint is also in use, if the package leaves room there.
- **How to Check**: The list of parts with local fiducials comes from the assembler. Each has its two fiducials, or the agreed single one, with the padstack of PNL-27, and no neighboring part covers them.

<!-- rule: PNL-30 -->
### Datums
- **Action**: Dimension the board from at least two datum features. Take an unplated mounting hole near the lower-left corner as the X0, Y0 origin, or add one. Do not use a machined edge as a datum.
- **Conditions**: Edges are cut late in fabrication or assembly, so they are not a safe reference. Datums serve both alignment during manufacture and the final measurement. A nonfunctional hole or a surface feature will do.
- **Exceptions / Trade-offs**:
  - The sources differ on the hole: one wants a hole without function, another accepts an existing mounting hole. Default: the mounting hole. Add a separate hole if the mounting hole is so large that it is routed (PNL-21), because it is then less accurate.
  - Rectangular boards: two datum features along one edge line, preferably a third in another corner.
  - Round or elliptical boards: two features on the diameter or the major axis.
  - Assembly panels: use panel tooling holes as datums and locate the tooling holes of each board from them.
- **How to Check**: The drawing marks the datums, and every one is a hole or surface feature, none an edge. Each feature that mates at the next assembly has a dimension and a tolerance from them, supplied by the mechanical engineer. Add up the tolerances along each fit, because the CAM data contain none.

<!-- rule: PNL-31 -->
### Drawing of the Assembly Panel
- **Action**: For array delivery, supply a separate array drawing or obtain the assembler's drawing for review alongside single-board fabrication artwork.
- **Conditions**: If the assembler designs the array (PNL-01), check your board against that drawing.
- **Exceptions / Trade-offs**: In a published example with four boards, hole positions carry three decimal places, panel outline and distance from datum to edge two. It names no unit, so state yours. Notes: [fab-assembly-release-and-reviews.md](./fab-assembly-release-and-reviews.md).
- **How to Check**: Go through the list. From the drawing alone, number, position and orientation of the boards are unambiguous.

List: outer dimensions with tolerance; position and orientation of each board; datums (PNL-30); tooling holes with size and plating; panel fiducials; score lines with the dimensions of PNL-16; tabs with an enlarged view; rails and knockouts marked as scrap; special markings (PNL-32); special processes and their tolerances.

<!-- rule: PNL-32 -->
### Marking Bad Boards in a Panel
- **Action**: Agree with the assembler how a rejected board in a panel is marked and skipped. Provide a small silkscreen square next to each board for a mark after test, and, if the assembler uses them, a fiducial on the rail for each board.
- **Conditions**: Panels in which boards may be rejected by the fab, or are tested before separation. Covering the rail fiducial of a rejected board makes the placement machine skip it.
- **Exceptions / Trade-offs**: If the square lies on scrap, the mark is lost when the boards are separated. Put it on the board if failed boards must stay identifiable.
- **How to Check**: Every board has its own square, clearly assigned to it. The assembler has confirmed the method for skipping boards.

## Common Pitfalls, Myths & Trade-offs

<!-- rule: PNL-33 -->
### Routing Assembled Boards Apart
- **Action**: Choose a method that does not rout after soldering: a V-score, or perforated tabs that are cut or broken. This matters most for no-clean assemblies and boards with connectors.
- **Conditions**: Router dust stays in connectors and scratches contact surfaces. Vibration can harm some parts, above all with a worn router or a poor fixture. If you test boards while they are still in the panel, which saves handling, plan the separation after the test in the same way.
- **Exceptions / Trade-offs**:
  - Breaking by hand avoids dust and vibration but bends the board, so the distances of PNL-15 and PNL-18 matter more. If parts sensitive to bending cannot keep them and the tab cannot move, consider routing, or a machine that cuts the web or tab. The sources do not rank the methods by bending: have the assembler measure the strain at these parts and at large BGAs, see [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md) (SJT-26, SJT-32).
  - On lead-free boards, avoid a separation that bends the board soon after reflow (SJT-29 in the same file).
  - If the shape or solid tabs demand routing, agree with the assembler on fixture, router maintenance and how dust is kept out of connectors.
- **How to Check**: The process plan names the method for each cut after soldering. If one is routed, the reason is recorded, the assembler has described fixture and dust removal, and connector contacts of the first boards are inspected. For boards with parts sensitive to bending or large BGAs, separation has a strain record or a written reason why nothing bends.

<!-- rule: PNL-34 -->
### Scored Boards Come Out Larger
- **Action**: Expect a board broken out of a V-score to be a little larger than its outline. If it must fit a slot or an enclosure, leave room for this or rout the edge.
- **Limit / Target** (rule of thumb): A few mils (1 mil = 0.025 mm) on every broken side. No source gives an exact figure.
- **Conditions**: Mainly for breaking by hand, where the web leaves glass fibers sticking out. Separation with a roller cutter, blade or saw gives a better edge.
- **Exceptions / Trade-offs**: The tolerance of PNL-19 does not cover this growth.
- **How to Check**: Calculate the fit with the outline at its largest tolerance plus the growth. Measure separated sample boards from the real process, across the broken edges.

<!-- rule: PNL-35 -->
### Large Panels Do Not Suit Every Design
- **Action**: Do not count on mass lamination (lamination of full sheets) for a demanding board. Ask the fab which panel size and lamination method your layer structure allows, and count boards on that panel.
- **Limit / Target** (fab capability, confirm with your fab): Mass lamination is well suited to boards with the properties in the table.
- **Conditions**: Tight registration favors smaller panels. Hole tolerance by panel size: [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).
- **Exceptions / Trade-offs**: Many small boards leave too much blank space on a full sheet. Most resin systems with better electrical or thermal properties are not sold in large sheets.
- **How to Check**: Compare the design with each row. If one does not match, base price and count (PNL-02) on ordinary panels until the fab confirms mass lamination.

| Property | Well suited to mass lamination |
| :--- | :--- |
| Sheet size | 24 × 48, 36 × 48, 48 × 52 in, 1.5 × 2 m |
| Traces, spaces, hole-to-pad ratio | Medium or mainstream |
| Copper weight | Standard, typically |
| Cores | 4 mil (0.10 mm) or thicker; some fabs manage 2 mil (0.05 mm) |
| Dielectric | One resin system, mostly epoxy, no mix |
| Board size | Larger boards |

<!-- rule: PNL-36 -->
### Punched Boards Need Another Laminate
- **Action**: If very high volume could justify punching, talk to the board supplier before you choose laminate and outline.
- **Conditions**: Punching usually needs another laminate than ordinary FR-4. One source wrongly calls the CEM family glass-free. CEM-1 (paper core, woven glass only on the surfaces) can be punched. CEM-3 has a glass core too, so ask first. Punch and die demand very exact design allowances, which the sources do not give. For very low-cost single-sided boards, usually on paper-reinforced epoxy, one die punches all holes in one stroke and a second one cuts the outline.
- **Exceptions / Trade-offs**: Punched boards can be pressed back into their holes in the panel, go through assembly and test in it, and be pushed out at the end. The hole die needs a pin for each hole, so any hole change alters it.
- **How to Check**: The supplier has confirmed laminate, volume and design allowances in writing. An FR-4 board is not planned for punching without that confirmation.

<!-- rule: PNL-37 -->
### Several Designs on One Board
- **Action**: If you want to combine different designs on one panel, tell the fab and get its agreement. Do not hide them as a single board.
- **Conditions**: Some quick-turn fabs do not want several designs on one board, or do not allow panelization with tabs or V-scores.
- **Exceptions / Trade-offs**: If the fab accepts it only without tabs and V-scores, separate it with a saw, and keep the saw channel of [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md) free of copper on all layers.
- **How to Check**: The order states the number of designs, and the fab has agreed. If you will saw, no copper lies in the channel on any layer.

## Related Topics

- [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md)
- [placement-and-floorplanning.md](./placement-and-floorplanning.md)
- [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md)
- [fabrication-cost-and-yield.md](./fabrication-cost-and-yield.md)
- [dfm-and-fabrication.md](./dfm-and-fabrication.md)
- [fab-assembly-release-and-reviews.md](./fab-assembly-release-and-reviews.md)
- [dft-and-bringup.md](./dft-and-bringup.md)
- [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md)
- [impedance-control.md](./impedance-control.md)
- [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md)
- [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md)
- [high-speed-materials-and-loss.md](./high-speed-materials-and-loss.md)
- [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md)

## Not Covered Here

The sources give little or nothing. Use the document named.
- Slots and cutouts to lengthen creepage, minimum width that counts, extension beyond the pads: the applicable product safety standard and the fab's routing rules.
- Rail width; exact width, number and spacing of tabs: the assembler's panel guidelines.
- Smallest laminate strip between a non-plated hole and an edge or between two cuts, V-score position tolerance, cavity depth tolerance: the fab's design rules.
- Design allowances for punching: the board supplier's.

## Quick Review Checklist

- [ ] It is settled who designs the production and the assembly panel (PNL-01)
- [ ] Series counts for the current and slightly smaller outlines include array rails, gaps and coupon reservations where applicable (PNL-02)
- [ ] The fab has confirmed panel size, usable area and gap between boards (PNL-03, PNL-04)
- [ ] For odd shapes, a nested arrangement was compared (PNL-05)
- [ ] All ordered coupons are on the panel drawing, and boards per panel still match the price (PNL-06)
- [ ] Gold fingers face an edge that can be opened for plating, and the chamfer is specified (PNL-07)
- [ ] The assembly panel has two parallel transport edges, suits the assembler's machines, and measures at least 2 in (51 mm) unless the assembler accepts less (PNL-08)
- [ ] No board hangs far from a tab or rail, and for wave soldering large openings are filled (PNL-09)
- [ ] No part bodies in the machine strip along the transport edges; rails are marked as scrap (PNL-10)
- [ ] Every edge has a separation method that suits its shape and parts (PNL-11)
- [ ] V-scores are straight and cross the whole panel, or the fab accepts interrupted ones (PNL-12)
- [ ] At maximum thickness, minimum web and largest confirmed included angle, or the worst permitted combination, the groove clears copper on both faces by a fab-confirmed margin except at intentional coupon cuts (PNL-14)
- [ ] No part overhangs a scored edge, and tall or bend-sensitive parts keep the distance confirmed for them (PNL-15)
- [ ] The drawing of a V-scored assembly panel, yours or the assembler's, gives the six score dimensions with tolerances, the true board thickness and alignment holes or fiducials; web and full angle suit the way the boards are separated (PNL-13, PNL-16)
- [ ] Each score opens its own coupon trace. With only that score omitted, the trace remains connected (PNL-16)
- [ ] Tab perforations lie on the board edge, at least three holes per tab (PNL-17)
- [ ] Parts are at least 100 mil (2.5 mm) from perforation holes, ceramic chip capacitors about twice that, and copper keeps its own limit (PNL-18)
- [ ] Outline, cutouts and key slots have finished dimensions and tolerances. Every mating edge, cutout and slot fits at both limits (PNL-19)
- [ ] Internal corners allow a radius that the fab's routers can cut (PNL-20)
- [ ] Holes of 0.250 in (6.35 mm) and more are cutouts, those from 0.200 in (5.08 mm) agreed with the fab (PNL-21)
- [ ] Each slot has finished size and plating, and isolation slots meet the safety standard (PNL-22)
- [ ] Laminate between non-plated holes, edges and cuts meets the fab's minimum, except at tab perforations (PNL-23)
- [ ] Cavities and thinned edges have depth, tolerance and reference surface (PNL-24)
- [ ] Critical edges and delicate surfaces are marked; no small loose pieces fall out in routing (PNL-25)
- [ ] The assembly panel has at least three unplated tooling holes that match the fixtures; a board that goes through a fixture or through-hole machine singly has its own, or mounting holes the fixture builder accepts (PNL-26)
- [ ] Each served outer layer has only the fiducial pad in its opening (diameter ≥2 times pad diameter), free of holes, silkscreen and paste, outside isolation gaps (PNL-27)
- [ ] Each side with surface-mount parts has three global fiducials, or the number agreed with the assembler, on every board and on the assembly panel, asymmetric and at least 150 mil (3.81 mm) from copper perimeter to conveyed edge by default (PNL-28)
- [ ] Parts named by the assembler have local fiducials (PNL-29)
- [ ] Datums are holes or surface features, not edges, and mating features are toleranced from them (PNL-30)
- [ ] An array has its own complete drawing (PNL-31)
- [ ] Marking and skipping of bad boards is agreed (PNL-32)
- [ ] No cut after soldering is routed, or the reason is recorded and fixture and dust removal are agreed; with bend-sensitive parts or large BGAs, separation has a strain record or a written reason why nothing bends (PNL-33)
- [ ] The fit of scored edges allows for a few mils of growth (PNL-34)
- [ ] Panel size and lamination method suit the layer structure (PNL-35)
- [ ] Punching is planned only with the supplier's written confirmation (PNL-36)
- [ ] The fab knows and accepts several designs on one panel (PNL-37)
