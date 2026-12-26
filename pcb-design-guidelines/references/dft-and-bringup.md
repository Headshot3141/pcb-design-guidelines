# Design for Test and Inspection

## When to Read This

- Adding production test points, or deciding which nets can go without.
- Choosing between in-circuit, functional and boundary-scan test, or preparing data for a test fixture.
- Wiring a JTAG chain, or preset, clear and enable pins that a tester must control.
- Planning bare-board test, optical inspection or X-ray.

Where to start:
- New board: DFT-01 to DFT-03, then DFT-09 and DFT-10.
- Placing test pads: DFT-06 to DFT-08, DFT-12, DFT-14 to DFT-17.
- Schematic review for testability: DFT-09, DFT-22 to DFT-27.
- Board with BGAs: DFT-18, DFT-19, DFT-31, DFT-33.

Terms: in-circuit test (ICT) = testing each part and connection through probes on the nets. Bed of nails = fixture with one spring-loaded probe (nail) per test pad. Flying probe = tester that moves a few probes from pad to pad. Boundary scan = test through register cells at IC pins, over JTAG. AOI = automated optical inspection. Backdriving = the tester forces a pin against the output that drives it.

## Core Rules & Quantitative Guidelines

<!-- rule: DFT-01 -->
### Settle the Test Strategy Before Placement
- **Action**: Bring the test engineer in at the start of the project. Agree on volume, method, equipment and cost, then mark in the schematic which nets need access. Place the test points during parts placement, before routing.
- **Conditions**: Settle it together with board size, fine lines and two-sided mounting. Once a dense bus is routed, there is no room for test points. For products with several subassemblies, also fix the order of inspection and test, so that nothing has to be unscrewed for a test.
- **Exceptions / Trade-offs**: References: SMTA TP-101E testability guidelines, with 32 guidelines for probing fixtures, and IEEE 829 and IEEE 1149 on test methods. Confirm the current revisions.
- **How to Check**: Before routing starts, a written test plan names the test method for each build. Every net that the plan needs has a schematic note or a test point symbol, and those test points are already placed.

<!-- rule: DFT-02 -->
### Choosing the Test Method by Volume and Access
- **Action**: Test small runs by hand or with a simple jig. Design in in-circuit test for high volume. Give the board the access that the chosen tester needs.
- **Limit / Target** (rule of thumb): In one deliberately exaggerated example, manual test takes 30 minutes per board at $100 per hour: $5,000 for 100 boards, $5 million for 100,000. In-circuit test takes seconds. A bed-of-nails fixture typically costs $5,000 to $10,000 or more, as much as manual test of 100 to 200 boards in the example. Layout, programming and engineering come on top. Prices are dated.
- **Conditions**: In-circuit and combinational testers need a bed of nails and access to nearly every net. Functional testers mostly connect only at the edge connectors.
- **Exceptions / Trade-offs**:
  - A late design change can invalidate a functional test. Of an in-circuit test only the affected portion is reprogrammed.
  - Programming a manufacturing defect analyzer often takes less than 10% of the time of a functional test. It cannot power the board. It suits products, usually low-cost and high-volume, for which less fault coverage and less exact diagnosis are acceptable.
  - Functional and specification testers are becoming rare, often justified only by a contract or regulation.
- **How to Check**: Compare the cost of manual test (per board times volume) with fixture, programming and layout cost. The tester in the test plan matches the access in the layout: nails for in-circuit test, connector signals for functional test. For a manufacturing defect analyzer, the plan accepts its lower coverage.

| Tester | Typical cost ($, dated) | Programming time | Fault location | Fault coverage | Remarks |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Manufacturing defect analyzer | 10,000 to 100,000 | 1 to 2 days | Fair | Poor | No digital coverage; needs a known good board for programming |
| In-circuit | 100,000 to 1 million | 5 to 10 days | Best | Good | Fixture is a major part of preparation time |
| Combinational (in-circuit and functional) | 100,000 to 1 million | 10 to 30 days | Best | Best | Functional program is a major part of preparation time |
| Functional | 100,000 to 1 million | 1 to 4 months | Fair | Fair | Needs very high skill |
| Specification | 1,000 to 100 million | Weeks to years | Poor | Not stated | Needs very high skill |

<!-- rule: DFT-03 -->
### Matching Test and Inspection to Likely Defects
- **Action**: Plan electrical test and inspection together, and put the effort where defects are likely. Neither method finds every type of defect.
- **Limit / Target** (typical values): Typical shares of the defects in surface-mount assembly are in the table. E = found by electrical test, M = found by mechanical or structural inspection, including optical and X-ray.
- **Conditions**: The shares describe a typical process, not your assembler's. A defect that keeps returning can point to a layout fault.
- **How to Check**: For each row, name the step of the test plan that finds this defect on your board. No row is empty. Compare with the assembler's own defect data.

| Defect | Share | Found by | Common causes |
| :--- | :--- | :--- | :--- |
| Solder open | 35% | M or E | Too little solder, paste stencil defects, tombstoning, bent pins |
| Missing part | 15% | M or E | Shock, abrasion, too little glue |
| Bad part | 15% | E | Dead on arrival, handling damage, electrostatic damage |
| Solder bridge | 10% | M or E | Too much solder, paste stencil defect, pins off their pads, bent pins |
| Misaligned or insufficient solder | 10% | M | See solder open |
| Solder balls, voids | 5% | M | Not stated |
| Wrong part | 5% | E | Handling or operator error, mismarked packages, wrong specification |
| Misoriented part | 5% | E | Handling or operator error |

<!-- rule: DFT-04 -->
### Test Mode and Production Jig
- **Action**: Provide a test mode that exercises every function of the device. Plan a production jig, with its software, that tests all functions and needs only two actions: insert the board and press Start, then take it out.
- **Conditions**: Usual jig tasks are programming ICs, in-circuit tests, boundary scan, writing and reading back every memory bit, measuring voltages and currents, pressing buttons and checking LEDs. Each task needs access on the board. The test mode also helps in bring-up.
- **Exceptions / Trade-offs**: A programming footprint without a fitted part can serve both a pogo-pin cable and the jig, see [prototype-bring-up-and-rework.md](./prototype-bring-up-and-rework.md).
- **How to Check**: List every function of the product with the jig task that proves it and the test point, connector or JTAG pin that the task uses. No function lacks an entry.

<!-- rule: DFT-05 -->
### Fast Diagnosis and High Yield After Test
- **Action**: Design the board so that a failure leads quickly to one part or joint. Observe signals at the pins of each device and not only at the board's outputs. Where several boards form one system, set a higher target for the board yield after test.
- **Limit / Target** (project target, one computer maker's scorecard, an example only):

| Criterion | Best score | Middle scores | No points |
| :--- | :--- | :--- | :--- |
| Time to diagnose a failed board | Up to 10 min | Up to 20 min, up to 30 min | More than 40 min |
| Digital coverage of in-circuit test | More than 98% | More than 95%, more than 90% | Less than 90% |
| Stress test in production | None | Up to 3 h in place; or up to 6 h in place plus up to 3 h static | Longer |

- **Conditions**: Follow [dfa-and-assembly.md](./dfa-and-assembly.md) (DFA-07) left to right, using the first match. Leave exactly 90% coverage and diagnosis over 30 through 40 min unscored. Longer stress testing is an interpretation of conflicting bands. In one case an open input joint caused a wrong output one IC later, implicating two ICs with their buffers and bond wires, a resistor and six joints. Avoid costly stress testing (chambers, fixtures, time) through parts, layout and process choices.
- **Exceptions / Trade-offs**: With 97% good boards after test and 20 boards in a system, only 0.97^20 = 54% of the systems turn on. Aim for yields after test of 99% and higher. Finding a fault costs far more in a system than in a board.
- **How to Check**: For an open input joint on each main IC, list which test shows it and how many suspects remain. For systems, raise the board yield to the power of the number of boards and compare with the target.

<!-- rule: DFT-06 -->
### Test Pad Shape and Diameter
- **Action**: Make production test pads round, with no solder mask and no silkscreen on the contact area, and join them to the net by a short trace.
- **Limit / Target** (rule of thumb, confirm with your test house):

| Pad diameter | Use |
| :--- | :--- |
| 40 mil (1.0 mm) | Default, for reliable contact |
| 35 mil (0.889 mm) | Default minimum and common target when space is tight |
| 30 mil (0.762 mm) to below 35 mil | Only with written test-house approval for that diameter, including 32 mil (0.8128 mm) |

- **Conditions**: Spring-loaded probes in a bed of nails. Mask or ink on the pad blocks the probe.
- **Exceptions / Trade-offs**:
  - One source specifies 35 mil because misses increase below it. Another permits down to 30 mil. Smaller pads fall outside both recommendations.
  - For a clip or a hand-held probe, a larger pad or a soldered test point (for example Keystone 5018 or 5029 for surface mount, 5001 for a hole) is easier to use.
  - The data of the fixture probe decides the final size.
- **How to Check**: Run DRC on production fixture pads. Verify diameter against the table and probe data, full mask opening and no silkscreen. A smaller pad than 30 mil misses even the lower recommendation.

<!-- rule: DFT-07 -->
### Test Pad Spacing and Grid
- **Action**: Put all test pads on one common grid, 100 mil (2.54 mm) center to center or more. Go closer only where density forces it, and only in steps.
- **Limit / Target** (rule of thumb, confirm with your test house):

| Case | Spacing |
| :--- | :--- |
| Default | 100 mil (2.54 mm) grid or wider; cheapest probes, easiest access |
| Little space | 75 mil (1.9 mm) grid, higher fixture cost |
| Closest | 50 mil (1.27 mm) grid, significantly higher fixture cost |
| Immersion silver finish | At least 80 mil (2.0 mm) between test pads |

- **Conditions**: All test pads must be reachable at the same time. A 100 mil grid also fits pin headers and perforated boards for simple jigs.
- **Exceptions / Trade-offs**:
  - The source gives neither a reason for the 80 mil on immersion silver nor the edges it is measured from. Default: from pad edge to pad edge. A 40 mil pad then needs 120 mil (3.0 mm) center to center, so the 100 mil grid is too tight. The closer grids in the table are not for silver boards. If there is no room, choose another finish: [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md).
  - Treat test pads as accessible conductors even when soldered. For fixture pad finishes see DFT-15. At hazardous voltage and near an isolation barrier, the spacing comes from [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md), however fine the probe grid is.
- **How to Check**: DRC between test pads with the value of the table for this finish. Report test pads that are off the grid and give each a reason. The test house has accepted any grid below 100 mil.

<!-- rule: DFT-08 -->
### All Test Pads on One Side
- **Action**: Choose one test side before you place the first test pad, and put all production test pads there. Take the side without parts, or the secondary side if both sides carry parts.
- **Conditions**: One-sided probing uses a plain bed of nails. Two-sided probing needs a clamshell fixture, which costs significantly more. On surface-mount boards the leads cannot be probed from the back, so most nets need a test pad there on purpose.
- **Exceptions / Trade-offs**: If some net cannot reach the test side, first try boundary scan (DFT-10). Accept a clamshell fixture only with the test house's quote. A fixture with sensor plates on top of the parts is a clamshell anyway (DFT-25). Reserve area for test pads in two-sided placement: [placement-and-floorplanning.md](./placement-and-floorplanning.md).
- **How to Check**: The test point report shows one side for all production test pads. If it shows both, the test plan names a clamshell fixture and its cost.

<!-- rule: DFT-09 -->
### Which Nets Get a Test Point
- **Action**: For in-circuit test without boundary scan, give every net at least one test point, including address, data and other bus lines. Spread many extra test points for power and ground over the whole board.
- **Limit / Target** (rule of thumb): One test point per signal net. The sources give no count for power and ground.
- **Conditions**: Choose the nets from the test plan. If you cannot reach all of them, these come first: input and output of each supply, clocks, data lines, enable lines, and outputs such as "power good", also when the design does not use them. Processors and other complex devices need access for diagnosis too, or very expensive adapters. Prefer major parts with built-in test features.
- **Exceptions / Trade-offs**:
  - High-density boards rarely have room for every net. Then follow DFT-10.
  - A board tested over JTAG needs only a few access points.
  - Fast and RF nets get no added branch, see DFT-12 and DFT-13.
- **How to Check**: Run the test point report of the CAD tool: nets without a test point, with one, and with several. Each net without one is covered by boundary scan, inspection or another written reason. View the power and ground test points alone: none of the board's quarters is empty.

<!-- rule: DFT-10 -->
### Boards Without Room for Full Access
- **Action**: Where one test point per net does not fit, choose processors, FPGAs, CPLDs and BGAs with boundary scan. Then spend the remaining test points on the nets that boundary scan cannot reach.
- **Conditions**: Nets between boundary-scan devices can be tested with no probe on them. In one example, a chain of four devices has probes only on its outer nets and its data input and output. A net with a probe at one end and a boundary-scan pin at the other is tested by both together.
- **Exceptions / Trade-offs**: Boundary scan removes many access points, but not all. Analog nets, supplies and nets of parts without boundary scan still need theirs, unless DFT-27 applies.
- **How to Check**: Sort nets by scan access at both ends, one end or neither. The last two groups need probes or written reasons. Check chain access separately (DFT-26) and document scan coverage (DFT-27).

<!-- rule: DFT-11 -->
### Test Point Audit and Fixture Data
- **Action**: Define test points as such in the CAD database, audit every net for access, and export a test point location file for the fixture builder. Send intelligent CAD data along, not only Gerber files.
- **Conditions**: The file lists net name, side of access, X and Y location, and the test point name if there is one. Plain ASCII is enough. For a custom fixture add wiring diagrams, the pinout of the connectors on the back plate, drawings of special features such as switch actuators, and cutouts for tall parts.
- **Exceptions / Trade-offs**: A board released as Gerber files only, without test points, proved impossible to test. If variants of the board leave parts out on purpose, also give test and inspection a list of them, or they will report the parts as missing. Formats and the rest of the release package are in [fab-assembly-release-and-reviews.md](./fab-assembly-release-and-reviews.md).
- **How to Check**: Compare the file with the netlist: every net name exists, and each net is in the file or on the list of exceptions of DFT-09. Overlay the XY data on the layout: every point falls on its pad. Also run the CAD tool's test point check: pads under parts, outside the allowed area, covered by mask or silkscreen, too close to parts, holes or the edge, and covered vias used as test points.

<!-- rule: DFT-12 -->
### No Stubs From Test Points on Critical Nets
- **Action**: On fast, RF or otherwise critical nets, do not run a branch to a test pad or solder a hook onto the trace. Leave the test pad out, or use a test point that does not disturb the net, such as a directional coupler (DFT-13).
- **Conditions**: The trace to a test pad is a stub that reflects. A pad in the line of the trace needs no branch, but it adds copper to an otherwise even trace: avoid that too.
- **Exceptions / Trade-offs**:
  - The sources give no stub length for test points. Treat a branch that cannot be avoided as any other stub: limits, nets that allow none, and the simulation for every stub on a clock-type net are in [transmission-lines-and-terminations.md](./transmission-lines-and-terminations.md) (TLN-16, TLN-17).
  - For critical digital nets consider boundary scan (DFT-10).
  - A solder mask opening over the trace adds no branch (DFT-13, option 4).
- **How to Check**: Report all branches on critical nets. None ends at a test pad, unless it is inside the stub limit of the net class and, on a clock-type net, also simulated. No test pad widens the trace.

<!-- rule: DFT-13 -->
### Measurement Access on RF Lines
- **Action**: Build in a measuring point from the table for each RF line that must be measured. Do not plan to touch the trace with an ordinary oscilloscope, multimeter or logic analyzer probe, or to fork it.
- **Conditions**: With a connector, the line must end in it and be disconnected from the circuit behind it.
- **How to Check**: Record each RF measurement and location. Verify no fork. Option 1 fits one resistor only, with no long unused branch. For option 4 check FIN-11 and classify RF windows separately from fixture pads in CAD and the test plan, even if both carry a test point flag. Exclude windows from the fixture file (DFT-11).

| Option | How it works | Limits |
| :--- | :--- | :--- |
| 1. Small RF connector (such as U.FL) with two 0 Ω resistor sites | One resistor leads the signal to the connector, the other past it. Fit only one | Good for presence and approximate level. The resistor's inductance adds an error that grows with frequency and resistor size: not for signal integrity measurements |
| 2. Connector with built-in switch, in series with the line | Without a cable it passes the signal; a plugged cable takes it and disconnects the rest | Mostly up to 6 GHz, some types 12 GHz. Loss about 0.2 dB, some types up to 1.8 dB. Example: Murata MM8130-2600B |
| 3. Directional coupler, as a part or as a strip beside the line | Takes a small share of the signal. The strip adds no parts or pads to the line | Lower level than the original. Length and gap come from a calculator or simulation. Suits signal integrity measurements |
| 4. Mask opening on the trace | Low-loading high-frequency probe only | Small bare window without paste or solder. Nickel adds loss, silver tarnishes, OSP copper oxidizes. Settle finish first with [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md) (FIN-11, FIN-16, FIN-17) |

<!-- rule: DFT-14 -->
### Vias and Pins as Probe Targets
- **Action**: For production, give each probed net a real test pad. Use a via, an empty hole or a soldered lead as a probe target only if the fixture builder accepts it and fits the matching probe head.
- **Limit / Target** (rule of thumb): Via target outer pad diameter 35 to 40 mil (0.889 to 1.016 mm), down to 30 mil only under DFT-06.
- **Conditions**:
  - The via must be free of solder mask on the test side. Do not cover only the other side: trapped chemistry corrodes the hole.
  - Leave it open on both sides, away from IC pads and not under an IC on either side, where it can cause hidden shorts. Or have it filled and plated over, and probe it like a flat pad: [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md) (VFP-06, VFP-08).
  - With OSP or immersion silver, use a test pad with solder (DFT-15) instead of an open via.
- **Exceptions / Trade-offs**:
  - The sources disagree. One calls vias too small and fragile for a production fixture and wants them covered. Others count them among the usual targets, because they save area. Default: a separate pad.
  - Covered vias help a vacuum fixture to hold the board.
  - On a first prototype, open vias are good points for a needle probe or a repair wire, because test pads on every net are not practical there.
- **How to Check**: Filter the fixture list for targets that are not test pads. For each one the fixture builder has confirmed target, pad size and probe head, and the mask file shows an opening on the test side. No unfilled via among them is covered on the other side, lies under an IC, or has an OSP or silver finish.

| Target | Probe head |
| :--- | :--- |
| Flat test pad | Spear or needle |
| Open via or empty plated hole | Crown or star |
| Lead of a soldered through-hole part | Cup |

<!-- rule: DFT-15 -->
### Solder on Test Pads of OSP and Silver Boards
- **Action**: On OSP or immersion silver boards, stencil paste and reflow every production fixture pad unless another documented step solders it. Keep RF probe windows bare (DFT-13).
- **Conditions**: OSP copper without solder oxidizes in reflow and wave soldering. The oxide is hard to pierce even with sharp probes, so boards must be reseated and probes wear out early. On immersion silver, paste on the test pads is part of the finish's design rules, together with the spacing of DFT-07.
- **Exceptions / Trade-offs**: Residue of no-clean flux on the solder can block the probe as well. One source calls solder-coated pads plus water-clean paste and flux the best strategy for OSP, but notes that most large manufacturers have dropped washing. Default: solder on the pads, and settle the flux in DFT-16. Other finishes are in [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md).
- **How to Check**: Overlay paste on classified targets. Fixture pads need openings or a documented alternative solder step. Exclude RF windows from fixture coverage and verify no solder there. Resolve conflicting assignments before crediting access.

<!-- rule: DFT-16 -->
### Flux Residue on Test Pads
- **Action**: Keep test pads as far as possible from wave pallet openings. Tell the assembler that these pads will be probed, and settle flux and probe type together. If probing, rework, inspection or coating is critical, prefer a cleanable flux to cleaning a no-clean one.
- **Conditions**: Hardened no-clean residue insulates. Sprayed flux creeps under the pallet and hardens on the pads, where the wave does not wash it off. Old or dirty pallets make it worse.
- **Exceptions / Trade-offs**:
  - Single-point probes pierce residue better than crown heads. Do not simply raise the spring force: strong springs bend the board, damage joints or pierce pads.
  - Lead-free residues can be more tenacious, but the same source elsewhere finds current cleaning adequate.
  - Flux choice: [dfa-and-assembly.md](./dfa-and-assembly.md). Pallet layout: [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md). Test before conformal coating, or mask the test pads: [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md).
- **How to Check**: Ask the pallet maker how far from an opening a pad stays clean, and overlay the planned openings on the test pads. Each closer pad has a reason why it cannot move. On the first build, retest every "open" after cleaning the pad: many false opens mean residue, not bad joints.

<!-- rule: DFT-17 -->
### Room for the Fixture
- **Action**: Lay out the board so that a fixture can locate it, support it and reach every pad. Settle the points below with the fixture builder before placement ends.
- **Limit / Target** (rule of thumb): Do not place test pads close to parts taller than 0.200 in (5.1 mm). The sources give no distance: ask the fixture builder.
- **Conditions**:
  - The fixture locates the board on precise pins, so the board or its panel needs tooling holes. Number, size and place are in [panelization-and-board-outline.md](./panelization-and-board-outline.md).
  - The board lies on a plate with a hole under each test pad and is pulled down by vacuum, a press or both. Leave clearance along the edges, where it is easiest to support.
  - Boards tested while still in the panel can use its tooling holes.
  - Test pads must stay reachable after an LGA socket with its heat sink and bolster plate is fitted. A bolster plate with cutouts can open the access.
- **Exceptions / Trade-offs**: One fixture can do both in-circuit and functional test if it has nails of two lengths. Pressed fully, all nails touch. Pressed halfway, only the long ones do, so the short ones no longer load the inner nets. Mark the nets that need long nails, for example at the board edge.
- **How to Check**: Overlay test pads, tooling holes and part heights on the test side. List the test pads next to parts taller than 0.200 in: none, or accepted by the fixture builder. Repeat the check with sockets, plates and heat sinks fitted.

<!-- rule: DFT-18 -->
### Test Points and Supports at BGAs
- **Action**: Plan counts early. Distribute fixture pads evenly within each BGA's projected outline on the opposite face. Order a full top plate instead of push fingers.
- **Conditions**: Probes push on the board under the package and strain its joints. Push fingers on the other side concentrate the stress. A rigid top plate with the negative shape of the assembled board milled into it (zero-flex plate) spreads the force. The plate is expensive, but the source judges the cost worthwhile, and it may allow more test points.
- **Exceptions / Trade-offs**:
  - If push fingers are used, keep them away from package corners. The sources give no distance; prove the fixture with DFT-19.
  - At final test it is very hard to remove test points.
- **How to Check**: Overlay the opposite face on the BGA outline. Avoid clusters at edges or corners. No open vias under ICs (DFT-14). Check the fixture drawing for a full top plate or for finger distances to package corners backed by a strain measurement.

<!-- rule: DFT-19 -->
### Strain Check of the Test Fixture
- **Action**: Before release, measure board strain at critical BGAs with strain gauges, on real boards in the real fixture, at closing and at opening. Compare strain and strain rate with the limits for the package.
- **Limit / Target** (measured example, not a limit): In one fixture, principal strain jumped from almost zero to −400 µε within 0.1 s at closing, later peaked at −380 µε, and returned to zero within 0.6 s at release (approximate, read from a chart). The chart's peak of 490 µε is shear strain: do not compare it with limits for principal strain.
- **Conditions**: Most critical on boards thinner than 93 mil (2.4 mm) and on lead-free assemblies, whose high-temperature OSP can need more probe force. Thick boards can suffer too, depending on package, warpage, finish and number of test points. Fixtures close fast for better probe contact, which raises the strain rate. If the test follows soon after lead-free reflow, measure on freshly soldered boards and look for pads torn out of the laminate, which then happens at lower strain: [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md) (SJT-29).
- **Exceptions / Trade-offs**: The same force strains a thin board more, although the sample limits allow thin boards more strain. Limits by board thickness and strain rate: [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md). Method: IPC/JEDEC-9704; confirm the current revision. Avoid needless repeat runs on large server or network boards: repeated bending can crack BGA joints too.
- **How to Check**: The fixture report gives peak principal strain (absolute value) and strain rate at the corner joints of each critical BGA for closing and opening. All values are inside the limits agreed for that package. For lead-free boards it also gives the time since reflow, no longer than in production.

<!-- rule: DFT-20 -->
### Lock Test Points Once a Fixture Exists
- **Action**: When a fixture has been built, lock the test points in the CAD database and keep their positions in every later revision.
- **Conditions**: A pad is easy to move, a fixture is not.
- **Exceptions / Trade-offs**: If a move is unavoidable, get a fixture modification quote first. Ask for pins in replaceable receptacles, because pins wear out and soldered ones are hard to replace.
- **How to Check**: Compare the test point files of the old and new revision. Name, side and XY position of every old point are the same, or the fixture change is ordered.

<!-- rule: DFT-21 -->
### Probe Access for Measuring Passive Parts
- **Action**: Give both terminals of each passive part that will be measured a test point. If other parts form a parallel path around it, give the node in the middle of that path a test point too.
- **Conditions**: The tester grounds the middle node, which is called guarding. Current through the parallel path then bypasses the meter. Complex networks can need several guard points.
- **Exceptions / Trade-offs**: For high accuracy, or extremely different part values in the network, the tester uses extra sense wires. Ask whether they need their own test points.
- **How to Check**: For each measured part, trace every path between its two terminals through other parts. Each path has a test point on a node inside it, or the test engineer accepts the lower accuracy.

<!-- rule: DFT-22 -->
### Pins the Tester Must Control
- **Action**: On boards for in-circuit test, tie unused preset and clear pins through a resistor to the power rail that keeps them inactive, never directly. Do not hard-wire output enables either, and give all these pins a test point.
- **Limit / Target** (rule of thumb): 100 Ω for preset and clear pins.
- **Conditions**: A tester can override the resistor and set the state of the circuit. In a deep sequential circuit this decides between a test of milliseconds and one of hours. A directly tied pin cannot be controlled. Through the output enables the tester switches off the outputs that drive the part under test instead of backdriving them. Backdriving can damage junctions or bond wires within milliseconds. It may be necessary to disable several levels of logic.
- **Exceptions / Trade-offs**:
  - An IC with an input wired directly to ground, or with an output wired back to an input, may not fit its ready-made library test. Test sections that do not fit are deleted, and coverage falls.
  - Unused pins of a microcontroller are a different case: low noise asks for a direct connection to ground, see [emc-emi-and-esd.md](./emc-emi-and-esd.md). The decision per pin type is in [design-reviews-and-checklists.md](./design-reviews-and-checklists.md).
- **How to Check**: From the netlist, list the preset, clear and output enable pins that sit directly on a supply or ground net. For a board with in-circuit test the list is empty, or each entry has the test engineer's agreement. Each pin tied through a resistor has a test point on the pin side of it.

<!-- rule: DFT-23 -->
### Control and Observation of Buried Logic
- **Action**: For each part of the circuit that is hard to test, ask two questions: can the tester set it, and can the tester see it? Add access first for signals buried in logic and for signals that only a rare, long sequence activates.
- **Conditions**: In an FPGA or custom IC, spare pins can do this. For example, one spare output can carry the exclusive OR of three buried signals, and one spare input can force a buried node to 1 through an OR gate. Hold such an input at 0 in normal use with a pull-down resistor, so that the tester can still set it to 1.
- **Exceptions / Trade-offs**: The cost is extra logic and pins. An added gate also delays the path it sits in, so keep it out of critical paths.
- **How to Check**: For each state machine, counter and buried signal the test plan names the pin that sets it and the pin that shows it. Spare test inputs have a resistor that sets their normal state.

<!-- rule: DFT-24 -->
### Shorts Test Before Power
- **Action**: Plan the in-circuit test in this order: shorts, passive parts, power on, digital test, power off. Apply power only to boards that passed the shorts test.
- **Limit / Target** (typical values): The tester uses less than 0.2 V in the tests without power, so that semiconductor junctions between nets do not turn on.
- **Conditions**: Power on a shorted board can endanger board and operator, and a short confuses the search for other faults.
- **Exceptions / Trade-offs**: Complex analog and mixed-signal ICs need power, so the tests without power do not suit them: plan a functional test. The test bus of DFT-27 checks the joints and the passive parts at their analog pins, not the function of the IC.
- **How to Check**: The test program shows the stop after a failed shorts test. All supply nets and ground have test points for this test.

<!-- rule: DFT-25 -->
### Access for Finding Open Joints Under ICs
- **Action**: For a capacitive open-joint test, give every net of the tested IC, connector or switch a test point, and leave its top free for a sensor plate.
- **Limit / Target** (typical values): A good joint shows a capacitance on the order of 100 fF. An open joint lowers the reading by a factor of 2 to 10.
- **Conditions**: One pin gets a small AC signal, all other nets of the part are grounded through nails, and an insulated plate is pressed on the part. The test needs no board power or device test program, but an IC package must contain a leadframe. A digital test can hardly tell an open input joint from a bad device.
- **Exceptions / Trade-offs**: The sensor plates sit in a clamshell top. For IC packages without a leadframe use boundary scan (DFT-27) or X-ray (DFT-31).
- **How to Check**: The test engineer lists the parts for this test. Each IC has a leadframe. Each part has a free top (no heat sink) and a test point on every connected net.

<!-- rule: DFT-26 -->
### JTAG Chain Wiring
- **Action**: Wire the IEEE 1149.1 devices as one chain: TDO of one device to TDI of the next, with TCK and TMS in parallel to all. Bring TCK, TMS, TDI of the first device and TDO of the last to a connector or to test points.
- **Limit / Target** (standard value): Four signals are mandatory, a fifth is optional.

| Signal | Function | Timing |
| :--- | :--- | :--- |
| TCK | Test clock | – |
| TMS | Selects the test mode | Read at the rising edge of TCK |
| TDI | Test data in | Read at the rising edge of TCK |
| TDO | Test data out | Valid at the falling edge of TCK |
| TRST* (optional) | Resets the test port, active low | Independent of TCK |

- **Conditions**: The standard sets no connector size or shape, so use one that your programmer or tester already has. Each device has a 1-bit bypass register, so devices that are not under test add only one bit each.
- **Exceptions / Trade-offs**: If a device has TRST*, add a pull-down resistor on the board, so that the test port stays in reset in normal use. The tester must be able to drive TRST* high, so bring it out as well. The source gives no value and says that the resistor is a safety measure: five TCK pulses with TMS high also reset the port. TCK is a clock with several loads; route and terminate it as in [transmission-lines-and-terminations.md](./transmission-lines-and-terminations.md).
- **How to Check**: Trace from external TDI through every device to external TDO in order, with none skipped or reversed. Verify shared controls at each device and access to each TRST* with pull-down. Internal TDO–TDI links need no individual probe if a shift test demonstrates chain continuity (DFT-27).

<!-- rule: DFT-27 -->
### What Boundary Scan Can Replace
- **Action**: Use the EXTEST function of IEEE 1149.1 devices to find shorts and opens between ICs, and in system test also in backplanes and cables. For mixed-signal devices with IEEE 1149.4, bring the analog test pins AT1 and AT2 to the tester too.
- **Limit / Target** (rule of thumb): Software often prepares a boundary-scan board test in a day, where it might otherwise have taken weeks.
- **Conditions**: Reading and shifting out inputs can locate open joints and avoid blaming ICs. For 1149.4, force known current through the part via AT1. Measure both terminal voltages via AT2. Account for switch impedance and nonlinearity. With negligible voltmeter loading, divide the voltage difference by that current for impedance. Test resistors, capacitors, inductors, shorts and opens at analog pins without probes.
- **Exceptions / Trade-offs**: Remove a test point because of 1149.4 only when the test engineer has shown which test replaces it.
- **How to Check**: Use maker scan descriptions and software coverage reports against DFT-10 lists. Check serial continuity by shifting through the whole chain. Claim individual fault localization only with separate evidence. For uncovered nets or links, provide probe access or document the exception. Unproven coverage remains unverified.

<!-- rule: DFT-28 -->
### Electrical Test of Every Bare Board
- **Action**: Specify 100% bare-board electrical testing for opens and shorts against the CAD netlist in fabrication notes.
- **Conditions**: Internal patterns and interconnections cannot be inspected visually after fabrication. IPC-9252 holds the test parameters; confirm the current revision.
- **Exceptions / Trade-offs**:
  - Testers can learn connections from Gerbers or a known good “golden” board. Both can miss Gerber errors. The golden board is least accurate. For netlist formats and comparison see [fab-assembly-release-and-reviews.md](./fab-assembly-release-and-reviews.md) (RLS-12, RLS-13).
  - Boards with embedded capacitors: the test voltage can break down the thin dielectric, and charging slows the test. State the highest allowed voltage, see [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md).
  - Test voltage and lowest insulation resistance are in [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md).
  - A passed bare-board test does not replace a functional test after assembly.
- **How to Check**: Check quote and notes for 100% testing against supplied nets. Require written fab confirmation identifying the netlist file or accepted container and verified CAD net section used (RLS-12), including revision.

| Method | Use it for |
| :--- | :--- |
| Flying probe | HDI boards, where the grid of a bed-of-nails tester is too coarse; small and fast prototype lots. Lower throughput, no fixture |
| Bed of nails | Volumes that pay for a fixture, which is expensive and slow to build |

<!-- rule: DFT-29 -->
### Coupon for Missing V-Scores
- **Action**: Give each V-score an independent coupon trace with a test point at each end. Measure every pair after scoring.
- **Limit / Target** (rule of thumb): Per line, open passes and continuity flags a missing cut.
- **Conditions**: Cut an I once or a U at least once. This detects skipped scoring or individual missing lines, without proving depth or position. See [panelization-and-board-outline.md](./panelization-and-board-outline.md).
- **How to Check**: Overlay coupons and omit each score in turn. Its pair must remain connected despite all other cuts. Tell the fab to expect opens despite connected artwork.

<!-- rule: DFT-30 -->
### Optical Check of Bare Boards
- **Action**: Expect the fab to inspect the etched layers by AOI against your artwork, and require it for high-density boards. When boards arrive, inspect them under magnification before anything is soldered on, and take a high-resolution picture of each.
- **Conditions**: AOI flags width and spacing violations, excess copper, missing pads, slivers, thin resist, shorts, cuts, and holes that break out of their pads. It compares either with set rules, for example no line under 150 µm (6 mil), or with the design data.
- **Exceptions / Trade-offs**: If an outside assembler receives the boards directly, this inspection is its job: agree on it. A flatbed scanner is good enough. The pictures show later whether a fault was there on arrival. Reputable fabs remake boards free if the mistake was theirs.
- **How to Check**: The incoming record holds one picture per board and its findings.

<!-- rule: DFT-31 -->
### Inspection Method by Joint Type
- **Action**: For each package on the parts list choose an inspection method that can see its joints. Plan X-ray for hidden joints, and automated inspection for passives of 0402 and smaller.
- **Limit / Target** (standard value, confirm current revision): The cited BGA defect threshold is more than 25% of a ball. Leave comparison unverified until the applicable criterion confirms threshold, measurement basis (projected area or volume) and aggregation (individual or combined voids per ball). Small voids near pads in a crack path can be worse than larger ones elsewhere. See [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md) (SJT-19) and [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md).
- **Conditions**: X-ray of BGAs looks for bridges, incomplete reflow, cracks, misalignment that violates the electrical clearance, missing or damaged balls, and voids. AOI finds tombstones, misaligned and missing parts, bridges, and joints with no solder or far too little or too much. It does not measure fillet height or solder volume.
- **Exceptions / Trade-offs**: One source wants X-ray on every board with BGAs, another where volume or reliability justifies it, with sampling or none once the process is stable. Default: X-ray every board of the first builds, then agree on sampling from the results.
- **How to Check**: Record inspection method per package. Verify assembler equipment, DFT-33 X-ray for hidden joints and void reports matching the criterion with sizes and positions.

| Joint or part | Visual | AOI after reflow | X-ray |
| :--- | :--- | :--- | :--- |
| Leaded parts above 0.5 mm (20 mil) pitch, except SOT | Obvious defects and some lifted leads, poor wetting or insufficient solder with limited repeatability | Yes | Yes |
| Pitch of 0.5 mm and below | Hard: heel fillet at 0.5 mm pitch only 0.08 mm (3 mil) high, behind the lead | Can miss defects or give many false calls | Yes |
| SOT | As for larger-pitch leads | Can miss defects or give many false calls | Yes |
| J-leads (joint under the body edge) | Hard | Not always possible | Yes |
| BGA, CSP and other ball arrays | No, except the outer row | No | Yes, cross-sectional |
| PGA, some connectors, SIP, multichip modules | No | No | Yes; joints in plated holes cross-sectional |
| 0402 (40 × 20 mil), 0201 (0.6 × 0.3 mm, 24 × 12 mil), 01005 (0.10 × 0.30 to 0.20 × 0.40 mm by supplier) | Not reliable | Yes, if no tall part stands close | Yes |

<!-- rule: DFT-32 -->
### Heights and Free View for Inspection
- **Action**: Get the height clearance of the assembler's inspection system for both board sides, and keep parts, heat sinks and daughter boards inside it. Place parts so that the joints to be inspected are clearly visible, with no tall part very close to a small one.
- **Conditions**: No general height exists: the machine that will be used sets it. AOI uses lights and cameras at several angles, so a tall neighbor hides a small part. In mass production, also decide which critical parts a person must be able to see during assembly.
- **Exceptions / Trade-offs**:
  - The sources give no ratio of spacing to height. Part spacing is in [dfa-and-assembly.md](./dfa-and-assembly.md).
  - Silkscreen outlines around parts confuse AOI: [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md).
  - Inspection machines also need a free strip along the transport edges and a board stiff enough to be moved: [placement-and-floorplanning.md](./placement-and-floorplanning.md) and [panelization-and-board-outline.md](./panelization-and-board-outline.md).
- **How to Check**: Compare the highest part on each side with the machine's limit, daughter boards included. In the 3D view, look at each small part next to a tall one from the camera angles the assembler gives: its joints are visible.

<!-- rule: DFT-33 -->
### X-Ray Type and Parts Opposite Dense Structures
- **Action**: Plan cross-sectional X-ray for boards with parts on both sides, for joints in plated holes and for BGAs. If only transmission X-ray is available, place nothing opposite or under dense parts such as transformers, large capacitors and thick steel heat sinks.
- **Conditions**: Transmission X-ray shines straight through the board. Solder and dense parts on both sides overlap in the picture. It suits boards with surface-mount parts on one side only. Cross-sectional X-ray pictures a slice about 0.2 to 0.4 mm (8 to 16 mil) thick, so it shows top and bottom separately. Copper leads are practically invisible to both types.
- **Exceptions / Trade-offs**: The same source says that X-ray can inspect BGA joints, but that transmission X-ray cannot measure them accurately, because it does not show the joint's bottom. Default: cross-sectional for BGAs. Only that type is credited with finding too little solder in them.
- **How to Check**: Ask the assembler which type it uses. If transmission: the board has surface-mount parts on one side only, and no BGA or plated-hole joint relies on it. Overlay both sides: nothing lies opposite a dense part.

| Property | Transmission | Cross-sectional |
| :--- | :--- | :--- |
| Boards | Surface mount on one side | One or two sides, surface mount, through-hole, mixed |
| Joints | J-lead, gull-wing, chip parts, SOT, hidden or not | The same, plus BGA and plated holes |
| Finds | Opens, too little or too much solder, bridges, pins off their pads, voids, missing parts, reversed tantalum capacitors | The same, plus too little solder in BGA and plated-hole joints |

## Common Pitfalls, Myths & Trade-offs

<!-- rule: DFT-34 -->
### Myth: A Board That Passes Electrical Test Has No Defects
- **Action**: Do not count on electrical test alone. Use inspection for defects that cause no fault on the tester: too little solder, misalignment, an open power pin, a missing decoupling capacitor.
- **Conditions**: All decoupling capacitors between the same two nets measure as one summed capacitance. If one is missing or tombstoned, the change is likely smaller than the summed tolerances. The board passes with less noise immunity.
- **Exceptions / Trade-offs**: Visual inspection finds a missing capacitor but can miss an open joint. X-ray in slices can check presence, solder and the direction of polarized capacitors.
- **How to Check**: Find each group of parallel capacitors in the netlist. The test plan names optical or X-ray inspection for them, not in-circuit test.

<!-- rule: DFT-35 -->
### Myth: Production Test Proves the Design
- **Action**: Validate the design with simulation and design tools before production. Give the test team a short list of the critical parameters that must be checked on every board, with limits.
- **Conditions**: Production test looks for manufacturing defects and should only verify that the critical parameters found during design stay under control. For example, delays along a path can add up to too much with no defective part, a fault that is hard to trace.
- **How to Check**: The list exists, and each entry has a limit, a test point or connector pin, and a test step.

<!-- rule: DFT-36 -->
### Myth: Full Visual Inspection Is a Safety Net
- **Action**: Use visual inspection for small volumes and obvious defects, such as solder bridges and larger parts missing or reversed. Rely on automated inspection for joint quality.
- **Limit / Target** (measured example): In one study the same inspector repeated only about 50% of the defect calls on the same assembly, and two inspectors agreed on about 28%. The boards had no very fine pitch joints or 0603 parts, which are harder to inspect.
- **Conditions**: A person checks about 5 joints per second, and far fewer against military specifications: up to half an hour for 4,000 joints. Automated systems can exceed 100 joints per second and are typically about ten times more repeatable.
- **Exceptions / Trade-offs**: Low repeatability also causes needless rework. Visual inspection is an alternative at volumes too low for automation, and quickly shows when a process has gone wrong.
- **How to Check**: The test plan does not name visual inspection as the only check for joints of fine-pitch parts, passives of 0402 and smaller, or hidden joints.

## Related Topics

- [prototype-bring-up-and-rework.md](./prototype-bring-up-and-rework.md): probe points, programming footprints
- [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md), [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md): finishes, open and covered vias
- [panelization-and-board-outline.md](./panelization-and-board-outline.md), [placement-and-floorplanning.md](./placement-and-floorplanning.md): tooling holes, V-scores, transport strips
- [transmission-lines-and-terminations.md](./transmission-lines-and-terminations.md): stub limits
- [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md): hazardous voltage
- [emc-emi-and-esd.md](./emc-emi-and-esd.md), [design-reviews-and-checklists.md](./design-reviews-and-checklists.md): unused pins
- [fab-assembly-release-and-reviews.md](./fab-assembly-release-and-reviews.md), [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md): release files, test values, acceptance
- [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md): strain limits, pad cratering, voids
- [dfa-and-assembly.md](./dfa-and-assembly.md), [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md): scorecard, flux, part spacing, wave pallets
- [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md), [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md): silkscreen, coating
- [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md): embedded capacitors

## Not Covered Here

- Flying probe on assembled boards: one source names it as a possible tester, none gives pad size, spacing or height limits. Use the test house's or assembler's flying-probe access rules.
- Tooling-hole tolerance for fixtures, and distance of push fingers from packages: ask the fixture builder.
- Distance from a test pad to a tall part, the board edge or a pallet opening: ask the fixture builder and pallet maker.
- Number of power and ground test points: ask the test engineer.

## Quick Review Checklist

- [ ] Before routing, the test plan gave volume, method, equipment and cost, its nets were marked in the schematic, and their test points were placed (DFT-01)
- [ ] The access fits the chosen tester, its fault coverage is accepted, and its cost was compared with manual test (DFT-02)
- [ ] Every defect type has a test or inspection step that finds it (DFT-03)
- [ ] Every product function has a jig task and the access it needs (DFT-04)
- [ ] An open input joint on each main IC can be traced to a few suspects (DFT-05)
- [ ] Round fixture pads free of mask and silkscreen meet the 35 mil (0.889 mm) minimum or have written approval down to 30 mil (DFT-06)
- [ ] Test pads sit on a grid of 100 mil (2.54 mm) or more, or the test house accepted 75 or 50 mil; with immersion silver they are at least 80 mil (2.0 mm) apart, by default edge to edge (DFT-07)
- [ ] At hazardous voltage and near an isolation barrier, test pad spacing meets [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md), whatever the probe grid (DFT-07)
- [ ] All production test pads are on one side, or a clamshell fixture is planned (DFT-08)
- [ ] Each net has access, demonstrated scan coverage or a written reason. Power and ground targets are distributed (DFT-09, DFT-10)
- [ ] The test point file has net, side and XY position and agrees with the netlist, and parts left out per variant are listed (DFT-11)
- [ ] On critical nets no test pad widens the trace or hangs on a branch, except a branch inside the stub limit of its net class, on clock-type nets also simulated (DFT-12)
- [ ] Each RF line that must be measured has a coupler, connector or mask opening with a suitable finish, not a fork (DFT-13)
- [ ] Confirm targets other than test pads, sizes and probe heads with fixture builder. Open test-side mask. Via target outer pads measure 35–40 mil (0.889–1.016 mm), down to 30 mil only per DFT-06. Unfilled via targets open both sides, clear of IC pads and bodies, without OSP or immersion silver (DFT-14)
- [ ] Solder OSP and immersion silver fixture pads by reflow or documented alternative. Reserve bare RF windows for low-loading high-frequency probes and exclude from fixture files and coverage (DFT-13, DFT-15)
- [ ] Test pads are as far as possible from wave pallet openings, and the flux was chosen with probing in mind (DFT-16)
- [ ] Tooling holes and edge support exist, and no test pad is close to a part over 0.200 in (5.1 mm) unless the fixture builder accepts it (DFT-17)
- [ ] Pads opposite BGAs are spread evenly and push fingers absent or away from corners (DFT-18)
- [ ] The fixture passed a strain check at closing and opening, on freshly soldered boards if lead-free boards are tested soon after reflow (DFT-19)
- [ ] Test points have not moved since the fixture was built, or the fixture change is ordered (DFT-20)
- [ ] Measured passive parts have access to both terminals and to guard nodes, or the test engineer accepts less accuracy (DFT-21)
- [ ] In-circuit test: no preset, clear or output enable pin is hard-wired without the test engineer's agreement; those tied through a resistor have a test point on the pin side (DFT-22)
- [ ] Buried and rarely active signals can be set and observed (DFT-23)
- [ ] The test applies power only after the shorts test has passed, and all supply nets and ground have test points (DFT-24)
- [ ] Parts for the capacitive open-joint test have a free top and test points on all connected nets; ICs among them have a leadframe (DFT-25)
- [ ] Verify JTAG order, accessible endpoints and shared controls, and accessible pulled-down TRST* where fitted. Demonstrate continuity by shifting end to end (DFT-26, DFT-27)
- [ ] Match scan coverage to unprobed nets and links. Probe uncovered paths or document exceptions. Require separate evidence for individual fault localization (DFT-10, DFT-27)
- [ ] Order 100% bare-board electrical test against CAD nets. Obtain written fab confirmation of file or accepted container, net section and revision used (DFT-28)
- [ ] Each V-score independently opens a coupon trace, which stays connected if only that score is missed (DFT-29)
- [ ] Bare boards are inspected and photographed before assembly, by you or by the assembler (DFT-30)
- [ ] Inspect each package with a suitable method. Report BGA void sizes and positions. Leave acceptance unverified until threshold, measurement basis and aggregation per ball are confirmed (DFT-31)
- [ ] Part heights on both sides fit the inspection machine, and joints to be inspected are visible (DFT-32)
- [ ] Transmission X-ray is used only with surface-mount parts on one side, nothing opposite dense parts, and no BGA or plated-hole joint relying on it (DFT-33)
- [ ] Parallel decoupling capacitors are checked by inspection, not by in-circuit test (DFT-34)
- [ ] The test team has a list of critical parameters with limits (DFT-35)
- [ ] Visual inspection is not the only check for fine-pitch, very small or hidden joints (DFT-36)
