# Vias, Pad Stacks and Hole Geometry

## When to Read This

- Choosing a via type, pad stack, drill, antipad or pitch.
- Checking via depth against diameter.
- Finding the hole shadow.
- Writing hole plating, annular ring or backdrill notes.

Where to start:
- Ordinary board, first via setup: VIA-01, VIA-07, VIA-08, VIA-12, VIA-17, VIA-18, VIA-22, VIA-23.
- High layer count or BGA via field: VIA-11, VIA-12, VIA-17, VIA-18, VIA-22, VIA-23, VIA-25.
- Blind, buried or microvias: VIA-02 to VIA-05, VIA-20, VIA-21, VIA-34.
- Gigabit nets and stubs: VIA-29 to VIA-33.

Terms: drill = drilled diameter. Finished hole = diameter after plating. Annular ring = copper beyond the hole, per side. Antipad = clearance hole in a plane. Aspect ratio = depth / drill. Hole shadow = area the drilled hole can reach (VIA-11). Web = plane copper between two antipads.

## Core Rules & Quantitative Guidelines

<!-- rule: VIA-01 -->
### Through-Hole Vias by Default
- **Action**: Connect layers with plated through-hole vias of modest aspect ratio. Use blind vias, buried vias or microvias only for a reason you can write down (VIA-02).
- **Conditions**: Also for return vias between inner ground planes (VIA-06). The through-hole via is the cheapest and most common type.
- **Exceptions / Trade-offs**: "Microvia" is a size, not another word for blind via. The sources put the limit at 6 mil (0.15 mm) or 8 mil (0.20 mm) diameter, so give the diameter and the layers instead of the word alone.
- **How to Check**: List the via types in the design file with their layer spans. Every type that is not through-hole has a written reason.

| Type | Layers | Extra work and cost |
| :--- | :--- | :--- |
| Through-hole via | Full board thickness; called a PTH when it also takes a component lead | None: baseline |
| Blind via | One outer layer to an inner layer | Second drill operation or more (VIA-03) |
| Buried via | Between inner layers only | Core drilled, plated and etched first, then laminated again. Often 50 to 100 percent more than a simply laminated board with the same layer count |
| Microvia | Usually one dielectric layer, blind or buried, down to about 2 mil (50 µm) | Usually laser drilled; tends to add a little less than drilled blind vias |

<!-- rule: VIA-02 -->
### When Blind or Buried Vias Pay Off
- **Action**: Use blind or buried vias only when through-hole vias block so many routing channels that the board cannot be routed, or for a reason under Exceptions. First try a better autorouting setup. Confirm that the fab offers the via type.
- **Conditions**: They take space only on the layers they join. One site can serve different layer pairs at once, and buried vias can sit off grid, which helps the autorouter. Typical cases: a very dense board, high-I/O array packages, or parts on opposite sides whose vias collide.
- **Exceptions / Trade-offs**:
  - Other sufficient reasons: a ball pitch below 1 mm (39 mil), or a lower HDI quote for a through-hole board above about eight layers ([hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md)); a via that must sit in a solder pad, such as a blind via for low inductance at a decoupling capacitor ([via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md)); via loss or a stub that must be cut on a gigabit or RF net (VIA-30, VIA-32); or circuits that must be electrically separated from the other board side, above all shielded RF circuits, because through vias let RF fields escape (EMC-33 in [emc-emi-and-esd.md](./emc-emi-and-esd.md)).
  - Blind or buried vias are no safety isolation barrier: see CLR-07 in [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
  - Most low-cost fabs do not offer buried vias.
  - Without free via sites, more signal layers do not help; buried vias can.
  - Smaller or more complex vias lower the yield and raise the price.
- **How to Check**: Show the reason: unrouted nets, blocked channels, ball pitch, lower HDI quote, pads that need a via inside, analyzed via loss or stub, or circuits to be separated. Get quotes with and without the via type.

<!-- rule: VIA-03 -->
### Blind Via Process by Via Count
- **Action**: Choose drilled blind vias (laser or controlled depth) when a board needs few of them. Consider photo-imaged vias only for very large numbers. Avoid blind vias made by sequential lamination.
- **Limit / Target** (fab capability): See the table.
- **Conditions**: Controlled-depth drilling needs an area without conductors below the target layer, because the drill cannot stop at an exact depth. Get the free distance from the fab.
- **Exceptions / Trade-offs**: One source says drilled blind vias are plated together with the through holes. Another counts an extra plating operation, so ask.
- **How to Check**: Ask the fab which process it will use. In the CAD tool, inspect the inner layer below each controlled-depth via for copper inside the free area.

| Process | Extra steps | Fits |
| :--- | :--- | :--- |
| Controlled depth or laser drilling | One more drill operation | Few blind vias |
| Photo-imaged dielectric | Several steps, but ten thousand vias cost the same as one | Very many vias; not large boards with many layers. Few suppliers when the source was written, so check |
| Sequential lamination of layers 1 and 2 | Two sets of drilling and plating; the thin subassembly is often damaged | Only when nothing else works: the most expensive method |

<!-- rule: VIA-04 -->
### Few Layer Pairs and Lamination Cycles
- **Action**: Use as few different via spans as possible, and do not let blind via spans overlap on the same layers (HDI microvias: see Exceptions). Send the planned set of spans to the fab before routing.
- **Conditions**: Each unique layer pair adds a drill step. Blind and buried vias usually mean a series of lamination and plating cycles. Drilled buried vias always do.
- **Exceptions / Trade-offs**: Overlapping blind spans need tighter alignment and may need another lamination cycle, which adds much time and cost. Staggered or stacked microvias and skip vias of an HDI build-up are not meant: agree their structure with the fab, see [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md). Blind and buried vias in ordinary feature sizes are a mature technology; sequential boards with microvias below 0.15 mm (6 mil) count as build-up technology, see [hdi-build-up-materials-and-via-formation.md](./hdi-build-up-materials-and-via-formation.md).
- **How to Check**: List each start and stop layer in the drill table. No two blind spans share layers unless the fab has agreed (HDI structures included). The fab has confirmed the number of lamination cycles in writing.

<!-- rule: VIA-05 -->
### Buried Vias Need the Signal Pair on One Core
- **Action**: In a board that is laminated once, put both signal layers of a pair with buried vias on one core, on opposite sides.
- **Conditions**: Buried vias are drilled and plated in the core before lamination. Eight-layer example: signal pairs 2/3 and 6/7 on their own cores, power and ground pair 4/5 on the core between them.
- **Exceptions / Trade-offs**:
  - Sequential and HDI boards: a subassembly can be laminated, drilled and plated first. Its through holes become buried vias that span all of it, for example layers 2 to 5 of six, its blind or laser-drilled holes shorter ones: [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md).
  - If every core pairs a signal layer with a plane, no signal pair can use buried vias. On boards with many layers, buried vias on all signal pairs need two planes between neighboring pairs. The second only forces the next pair onto one core and adds layers and cost. Layer order: [stackup-and-materials.md](./stackup-and-materials.md).
- **How to Check**: Mark core and prepreg on the stackup drawing. Every buried via span is the two faces of one core, the full thickness of a subassembly drilled and plated before the next lamination, or a blind or laser-drilled hole in it that the next lamination covers.

<!-- rule: VIA-06 -->
### Joining Inner Layers With a Through-Hole Via
- **Action**: To connect only inner layers, for example two ground planes, use a through-hole via and keep traces of other nets on the top and bottom layers away from where the drill passes.
- **Conditions**: The via keeps its pads on the outer layers, because plating needs them (VIA-25).
- **Exceptions / Trade-offs**: Join only planes on the same side of an isolation barrier, and keep vias out of its gap: CLR-07 in [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **How to Check**: Run DRC of copper to via pad and copper to hole on the outer layers. No via joins planes from two sides of a barrier.

<!-- rule: VIA-07 -->
### Pad Stack Contents and Field Names
- **Action**: Define each via’s drill, pads at connections and both ends (VIA-25), antipads on unconnected planes it crosses and solder mask on both sides.
- **Conditions**: A drilled hole connects to any copper it cuts. Most tools add the antipads from the net names. Holes for soldered leads also need a thermal relief at planes: [thermal-management.md](./thermal-management.md).
- **Exceptions / Trade-offs**: "Via diameter" may mean drill or pad, "diameter" often the outer pad. Verify whether "hole size", "drill size" or "drill hole" means drill or finished hole.
- **How to Check**: VIA-08 example in mil. For 1.4 mil plating per side, enter 13 in a drilled field or 13 − 2 × 1.4 = 10.2 in a finished field. Check the exported tool value against the drill chart and fab agreement. For finished-size data export 10.2, converting once. Export 13 only as explicitly drilled (VIA-10). Read as finished, 13 would imply a 15.8 mil drill at this plating. Check concentric 25 mil pads and a plane antipad.

<!-- rule: VIA-08 -->
### Default Through-Hole Via Size
- **Action**: Start with the smallest no-charge via your fab offers. Default: 13 mil (0.33 mm) drill, 25 mil (0.64 mm) pads.
- **Limit / Target** (fab capability, low-cost tier; confirm with your fab): Finished hole about 10.2 mil (0.26 mm). Annular ring 6 mil (0.15 mm) per side beyond the drill: 13 + 6 + 6 = 25. Most low-cost fabs drill down to about 0.3 mm (11.8 mil) free of charge, so 13 mil stays on the safe side.
- **Conditions**: Larger vias suit open boards. Go smaller only in tight layouts. Net class defaults: [layout-setup-and-routing-strategy.md](./layout-setup-and-routing-strategy.md).
- **Exceptions / Trade-offs**: Power may require larger or parallel vias ([trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md)). Always check VIA-12 and VIA-18.
- **How to Check**: Confirm standard sizes and cost. Nominal ring alone cannot prove capture (VIA-12).

<!-- rule: VIA-09 -->
### Smallest Drill by Fab Tier
- **Action**: Choose the drill from the highest row that still routes. Below 0.20 mm (8 mil) plan a laser or other non-drilled via.
- **Limit / Target** (fab capability; confirm with your fab): See the table.
- **Conditions**: The aspect ratio (VIA-18) can force a larger drill than the table.
- **Exceptions / Trade-offs**: The sources disagree on the end of mechanical drilling: 8 mil in two, 6 mil (0.15 mm) in most manufacturers' standard stackups in a third. Default: 8 mil. Small bits break, cost more and make clean holes harder. Holes under about 14 mil (0.35 mm) lasted about half as long in one thermal cycling test: [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md).
- **How to Check**: For each drill below 0.30 mm (12 mil) in the drill table, the fab has confirmed size, board thickness and price.

| Drill | Status |
| :--- | :--- |
| 0.33 mm (13 mil) and larger | No extra charge even at low-cost fabs |
| 0.30 mm (12 mil) | Smallest routine hole in boards thicker than 32 mil (0.8 mm); smallest that plates reliably in very high quantity at 100 mil (2.5 mm) and thicker |
| 0.20 mm (8 mil) to below 0.30 mm (12 mil) | Costs more at many fabs; may need reverse pulse plating. Limits in a 2003 chart: 12 mil standard, 8 mil advanced, but 10 mil (0.25 mm) advanced for drilled blind and buried vias |
| Below 0.20 mm (8 mil) | Laser or other non-drilled via |

<!-- rule: VIA-10 -->
### Finished Hole, Drill and Standard Drill Sizes
- **Action**: For holes that take a lead or pin, specify the finished hole; the drill follows from the plating. For vias without leads, work from the drill.
- **Limit / Target** (rule of thumb): Drill = finished hole + 3 mil (0.08 mm), for 1.5 mil of plating per side. Other examples use 1 to 1.4 mil per side. Plated hole tolerance: ±3 mil (0.08 mm) standard, ±2 mil (0.05 mm) advanced.
- **Conditions**: Drill tolerance itself is about ±0.5 mil, negligible next to the hole wander of VIA-11. Lead-to-hole fit: [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md).
- **Exceptions / Trade-offs**: Press-fit holes take size, tolerance and finish from the connector maker and are marked for the fab: [connectors-press-fit-and-hardware.md](./connectors-press-fit-and-hardware.md). A tight total range of finished hole size raises cost: [fabrication-cost-and-yield.md](./fabrication-cost-and-yield.md). Vias without leads can have an open lower tolerance: one example drill chart gives 10 mil via holes +3/−10 mil, the via pad example of the same source ±3 mil. Only the plus side enters the pad calculation.
- **How to Check**: Mark chart and drill file sizes finished (usual fab reading) or explicitly drilled (VIA-07). Separate press-fit holes. Use standard drills: metric steps of 0.05 mm from 0.15 to 6.40 mm.

| Drill | mil | Nearest wire gauge number: mil |
| :--- | :--- | :--- |
| 0.15 mm | 5.9 | 97: 5.9 |
| 0.20 mm | 7.9 | 92: 7.9 |
| 0.25 mm | 9.8 | 87: 10.0 |
| 0.30 mm | 11.8 | 83: 12.0 |
| 0.35 mm | 13.8 | 80: 13.5 (81: 13.0) |
| 0.40 mm | 15.7 | 78: 16.0 |
| 0.50 mm | 19.7 | 76: 20.0 |
| 0.60 mm | 23.6 | 73: 24.0 |
| 0.80 mm | 31.5 | 68: 31.0 or 67: 32.0 |
| 1.00 mm | 39.4 | 61: 39.0 |

<!-- rule: VIA-11 -->
### Hole Shadow and Its Manufacturing Tolerance
- **Action**: Use hole shadows for antipads, copper keepouts and worst-position capture on any board. Get fab tolerances for this panel and layer count.
- **Limit / Target** (fab capability): Hole shadow diameter = drill + manufacturing tolerance. The tolerance is a total on the diameter: 12 mil (0.30 mm) means up to 6 mil off center in any direction. See the table.
- **Conditions**: The tolerance covers drill wander, layer-to-layer registration, artwork error and laminate shrinkage in lamination. Plated copper may lie anywhere out to the edge of the shadow, so insulation starts there. Larger panels need more.
- **Exceptions / Trade-offs**:
  - Default until the fab answers: 16 mil (0.41 mm). It covers registration at a standard fab but no drill wander, so get the fab's figure before a gap must hold a voltage.
  - Some examples allow much less: 2 mil on the diameter in a simplified pad calculation, about 6 to 10 mil in fabrication notes. They count hole position only: do not use them for the hole shadow.
  - Laminate movement alone = distance × movement rate, an offset in one direction that counts twice on the diameter. Material standards limit it to 300 ppm, 6 mil (0.15 mm) over 20 in (508 mm). Real movement was closer to 500 ppm: 10 mil (0.25 mm), or 20 mil (0.51 mm) on the diameter, more than the default above. Stable laminates moved 200 ppm, 4 mil (0.10 mm). Figures from the 1990s.
  - Registration processes: [dfm-and-fabrication.md](./dfm-and-fabrication.md).
- **How to Check**: List each drill, fab-confirmed total diameter allowance relative to copper (including wander and registration) and shadow.

| Case | Total on the diameter |
| :--- | :--- |
| Top-tier fab, many layers, board 100 mil (2.5 mm) and thicker, 16 × 18 in (406 × 457 mm) panel | 10 mil (0.25 mm) |
| Same, 18 × 24 in (457 × 610 mm) panel | 12 mil (0.30 mm) |
| Layer registration alone, 2003 chart, advanced: ±5 mil | 10 mil (0.25 mm), plus drill wander |
| Same, standard: ±8 mil | 16 mil (0.41 mm), plus drill wander |

<!-- rule: VIA-12 -->
### Capture Pad Diameter
- **Action**: Size the pad so that copper surrounds the hole at the worst drill position. Use the largest pad that still routes, and never less than the row of the table for your board.
- **Limit / Target** (fab capability; confirm with your fab): See the table. Rings are per side, measured from the drilled edge.
- **Conditions**: For vias. For holes with leads take the pad from the part maker or the current IPC standard, with at least the ring of this table, see [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md). The ring also depends on copper weight. The 6 mil value holds for 0.5 to 1 oz (17 to 34 µm); ask for thicker copper. Drill wander, drill offset, imaging offset and overetching all eat into the ring.
- **Exceptions / Trade-offs**:
  - The sources measure from different edges, which explains most of the spread. The normal minimum of 2 mil per side counts from the hole shadow, not from the drill.
  - A pad of twice the finished hole gives less than 6 mil of ring for drills under about 18 mil, so use the larger result.
  - A low-cost fab makes 6 mil free of charge. An older cost study finds no adder only from 7 mil up, and 8 percent of board cost at 6 mil. Ask for the price at your ring.
  - An older source asks for 10 mil of ring for laminate that moves 500 ppm, and 4 mil for stable laminate. Wide rings block routing channels.
  - With a small remaining ring, pad tilt strains the corner of the hole more in thermal cycles, see [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md).
  - On boards etched with a tented dry film, the fab can plug holes with resist to protect small rings. Ask when the ring is tight.
- **How to Check**: Check nominal (pad − drill) / 2 against table and fab limits in CAD or CAM on signal and plane layers. For worst capture check remaining ring beyond confirmed shadow against VIA-13, allowing for etch. Ordinary 13/25 gives 6 mil nominal. Provisional +16 gives a 29 mil shadow and (25 − 29) / 2 = −2 mil, so this estimate cannot show capture. Capture stays unverified without fab tolerances.

| Board | Pad diameter | Ring per side |
| :--- | :--- | :--- |
| Ordinary board, 0.5 to 1 oz copper | The larger of drill + 12 mil (0.30 mm) and 2 × finished hole | 6 mil (0.15 mm) or more |
| Many layers, 100 mil and thicker, 16 × 18 in panel, top-tier fab | Hole shadow + 4 mil = drill + 14 mil (0.36 mm) | 7 mil (0.18 mm) |
| Same, 18 × 24 in panel | Hole shadow + 4 mil = drill + 16 mil (0.41 mm) | 8 mil (0.20 mm) |
| Absolute minimum by a simplified calculation, only with the fab's agreement | Finished hole + 10 mil (0.25 mm), for example 20 mil for a 10 mil hole | about 4 mil (0.10 mm) |
| 2003 chart, smallest via pad, standard | 31 mil (0.79 mm) with a 12 mil drill | 9.5 mil (0.24 mm) |
| 2003 chart, smallest via pad, advanced | 22 mil (0.56 mm) outer, 20 mil (0.51 mm) inner, with an 8 mil drill | 7 and 6 mil |
| HDI board | [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md) | - |

The 20 mil example is built up as 10 mil hole + 3 mil hole tolerance + 2 mil drill oversize for plating + 2 mil position = 17 mil largest hole, + 3 mil ring allowance on the diameter.

<!-- rule: VIA-13 -->
### Annular Ring Callout and Breakout
- **Action**: State the minimum annular ring in the fabrication notes, separately for outer and inner pads. Forbid breakout where the trace enters the pad, on every layer and in every case.
- **Limit / Target** (project examples): Class 2, eight layers: 125 µm (5 mil) nominal, 100 µm (4 mil) minimum. Board with many layers: 2 mil (0.05 mm) minimum on all signal layers, also the normal minimum beyond the hole shadow (VIA-12).
- **Conditions**: Outer ring: from the inside surface of the hole plating to the pad edge at the narrowest point, including the plating. Inner ring: from the drilled wall, without the plating. The pad of a centered 13/25 mil via measures about 7.4 mil outside and 6 mil inside.
- **Exceptions / Trade-offs**: If only the end of the trace touches the plating, the joint is weak and will fracture in soldering. The sources give no smallest ring by class. Judging finished boards: [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md).
- **How to Check**: The note gives a value for outer and one for inner pads and names the edge each is measured from. Drawn ring (VIA-12) minus half the manufacturing tolerance is not below the ring you demand, unless the fab accepts it. The 4 mil example fails this for a 6 mil drawn ring and a 12 mil tolerance: ask the fab before you copy it. The 2 mil example passes with the many-layer pads of VIA-12: 8 − 12/2 = 2 mil and 7 − 10/2 = 2 mil.

<!-- rule: VIA-14 -->
### Larger Drill or Wider Ring in a Fixed Pad
- **Action**: When the pad size is fixed, take the largest drill that still leaves the ring of VIA-12. Go smaller only to gain ring or routing width.
- **Conditions**: A larger hole plates more evenly, allows more boards per drill stack and costs less. A smaller one leaves more margin for misregistration and more conductor width at the pad.
- **How to Check**: For each pad size compute the ring at the next larger standard drill. If it still meets VIA-12, use that drill.

<!-- rule: VIA-15 -->
### Teardrops on Small Pads
- **Action**: Add teardrops where a trace enters a small pad, above all when the ring is near the fab's minimum. Leave large pads without them.
- **Limit / Target** (project example): Pads of 24 mil (0.61 mm) and smaller. For a 24 mil pad the example adds a second 24 mil pad, its center moved 2 mil (0.05 mm) toward the trace.
- **Conditions**: The larger junction keeps an off-center hole from cutting the trace off its pad.
- **Exceptions / Trade-offs**: Teardrops do not replace the ring of VIA-12. On flex all pads get them: [flex-and-rigid-flex.md](./flex-and-rigid-flex.md) (FLX-19).
- **How to Check**: Filter pads of 24 mil and smaller with a trace attached and look for the teardrop. Rerun the spacing DRC. State in the notes whether the fab may add teardrops itself.

<!-- rule: VIA-16 -->
### Elongated Pads Beside Tight Traces
- **Action**: Where a trace must pass close to a plated hole, consider an elongated pad with its narrow side facing the trace, to widen the gap.
- **Conditions**: The gap beside a pad is narrower than between traces, so shorts can form there: it is hard to etch clear, and in additive processes the narrow resist is often underplated. The pad can shrink only in a direction in which laminate movement and drill wander are small enough: ask the fab for that direction.
- **Exceptions / Trade-offs**: The narrow side has less ring. Specifications differ on how much of the hole the pad must capture: agree it with the fab.
- **How to Check**: Measure the ring on the narrow side against the fab's minimum, and the trace-to-pad space against the DRC minimum.

<!-- rule: VIA-17 -->
### Via Pitch and Hole-to-Hole Distance
- **Action**: Pitch ≥ sum of pad radii + copper spacing. Meet fab minimum hole-wall spacing. Prefer wider pitch.
- **Limit / Target** (rule of thumb, 25 mil pads and 6 mil copper spacing): 31 mil (0.79 mm) minimum, 35 mil (0.89 mm) robust, which leaves 10 mil between pads. With a 13 mil drill the walls are then 18 or 22 mil (0.46 or 0.56 mm) apart. Rows through a 1 oz plane need 47 mil (1.19 mm) with the default antipad (VIA-22, VIA-23), or staggering.
- **Conditions**: Between holes that are too close, the board material can break. Allow for drill wander, which is worse with small drills and when the drill enters at an angle.
- **Exceptions / Trade-offs**:
  - Boards for lead-free assembly: a through-hole via pitch of 0.8 mm (31 mil) is considerably more prone to internal delamination than 1 mm (39 mil) or more. Tested on a 20-layer board, 2.92 mm (115 mil) thick. On thick boards keep 1 mm or more in via fields, or have the laminate tested at the tighter pitch.
  - Denser holes last longer in a barrel fatigue model: a different failure, no reason to go tighter.
  - Holes at different DC potentials also need distance against conductive filaments (CAF). For products with a long service life the default distance is more than both wall distances above, see [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md). Voltage spacing: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **How to Check**: Check fab hole spacing by DRC on all nets, including same-net pairs. Walls = pitch − (drill radius 1 + drill radius 2). For DC-biased pairs, by default subtract wander and wicking toward the gap for each hole (count combined pair allowances once). For long life, a shorter gap fails the CAF-02 distance target even with mitigation. Report mitigation and matching CAF-08 test evidence separately.

<!-- rule: VIA-18 -->
### Through-Hole Aspect Ratio
- **Action**: Before layout, divide board thickness by the smallest plated through-hole drill diameter. Aim for 6:1 or less. Go to 8:1 with the fab's agreement, and avoid 10:1 and more.
- **Limit / Target** (fab capability; confirm with your fab): See the tables.
- **Conditions**: Plating solution must flow through the hole and leave enough copper in the middle. The drilled diameter counts, not the finished hole.
- **Exceptions / Trade-offs**:
  - The stricter 3:1 and 5:1 limits come from reliability texts. One of them divides by the finished hole, which gives a higher number: a 62 mil (1.57 mm) board with a 13 mil drill is about 4.8:1 by drill and 6.1:1 by the 10.2 mil finished hole. The same handbook reports tests at 11.5:1, so read 5:1 as a warning on life (VIA-19), not as what fabs can make.
  - One source gives both 6:1 and 8:1 as the limit without special process control. The default takes the lower.
  - One source gives 10:1 as the normal maximum and 20:1 at some fabs. The default follows the sources that name plating control and hole life as reasons.
  - For lead-free assembly keep below 10:1 in any case, because the hotter reflow can damage deep holes at once or shorten their life.
  - Cost rises above the standard tier, see [fabrication-cost-and-yield.md](./fabrication-cost-and-yield.md).
- **How to Check**: For each board or subassembly plated through, divide its thickness by its smallest plated through-hole drill diameter. Compare with the table and the fab's written limit above 6:1. Check holes plated from one end separately (VIA-20).

| Ratio (thickness / drill) | Status |
| :--- | :--- |
| Up to 3:1 | No concern named in the sources |
| Above 3:1 | Good plating process control matters |
| Above 5:1 | Good coverage gets difficult; not recommended by one reliability source |
| Up to 6:1 | Standard: most high-volume processes |
| Above 6:1 to 8:1 | Higher-performance boards; most good fabs plate 8:1 in very high quantity without special process control. Another source calls 8:1 optimal and 10:1 reduced manufacturability |
| Above 8:1, below 10:1 | Nears the limits of fabrication and reliability; hole cleaning, chemistry and plating current need extra care. Example request to a fab: 13.5 mil holes in a 125 mil board (9.3:1) |
| 10:1 and more | Special process control; above 10:1 probably reverse pulse plating (VIA-28) |
| 15:1 | Counted as aggressive; demonstrated |

Greatest board thickness = drill × ratio. Mil dimensions govern this table. Compare actual dimensions before rounding. At 13 mil drill, 2.0 mm gives about 6.06:1, above 6:1.

| Drill | 6:1 | 8:1 |
| :--- | :--- | :--- |
| 8 mil (0.20 mm) | 48 mil (1.2 mm) | 64 mil (1.6 mm) |
| 10 mil (0.25 mm) | 60 mil (1.5 mm) | 80 mil (2.0 mm) |
| 12 mil (0.30 mm) | 72 mil (1.8 mm) | 96 mil (2.4 mm) |
| 13 mil (0.3302 mm) | 78 mil (1.9812 mm) | 104 mil (2.6 mm) |
| 16 mil (0.41 mm) | 96 mil (2.4 mm) | 128 mil (3.3 mm) |

<!-- rule: VIA-19 -->
### Lower Aspect Ratio for Longer Hole Life
- **Action**: If the product sees many thermal cycles, lower the aspect ratio further: first by a thinner board, then by a clearly larger hole. Do not take the limits of VIA-18 as proof of life.
- **Limit / Target** (measured and modeled examples, read from charts): See the table. They show a trend, not a life prediction.
- **Conditions**: Measured: thermal shock from −65 to 125°C, mixed hole sizes and constructions, wide scatter. Several plotted ranges end near 400 cycles. Modeled: −30 to 150°C, two-layer board 1.6 mm (63 mil) thick with 32 µm (1.3 mil) plating. Ratio = thickness / finished hole.
- **Exceptions / Trade-offs**: Do not expect clearly longer life from enlarging a via within 8 to 14 mil (0.20 to 0.36 mm): a model (8 to 12 mil) and a test from −55 to 145°C (8 to 14 mil) showed little difference. In milder cycling, 0 to 100°C on a 96 mil (2.4 mm) board, no failures occurred above 18 mil (0.46 mm) or below 5.3:1 in 6000 cycles. Smaller holes failed. The study does not specify drilled or finished diameter. Life by hole size (PTH-30), plating, laminate and pitch: [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md).
- **How to Check**: Record temperature range and cycle count. For life estimates above 5:1 (board thickness / smallest finished plated through-hole diameter), require matching coupon data by default regardless of cycling severity or count (PTH-03, PTH-19). Without it leave life unverified.

| Ratio (finished hole) | Median cycles, measured, about | Cycles, modeled, about |
| :--- | :--- | :--- |
| 1.2:1 | - | 1900 |
| 2.1:1 | - | 730 |
| 3:1 | half of the samples between 310 and 400 | - |
| 3.2:1 | - | 455 |
| 3.7:1 | 350 | - |
| 4.5:1 | 285 | - |
| 5.6 to 6:1 | 175 | - |
| 6.4:1 | - | 310 |
| 6.9:1 | 155 | - |
| 8:1 | - | 275 |
| 9:1 | 55 | - |

<!-- rule: VIA-20 -->
### Blind Via and Microvia Aspect Ratio
- **Action**: Make a blind via or microvia no deeper than its diameter. Aim for a depth of two thirds of the diameter or less. Plan it from layer 1 to layer 2, or from layer n to layer n−1.
- **Limit / Target** (fab capability; category rows are IPC-2226 values, confirm against the current revision): See the table. Aspect ratio = via depth / diameter.
- **Conditions**: Solution enters one end, trapping air. Example inside a 62 mil board: 4 mil (0.10 mm) laser via bottom, 4 mil pressed prepreg, no base copper gives 1:1. Requires fab agreement and excludes Category A. Adding 1 mil of base copper gives 5/4 = 1.25:1, beyond even the copper-fill example. Sequentially laminated blind vias plate through their subassembly (VIA-18). The handbook splits two IPC-2226 ranges into A to C. Specify dimensions: [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md).
- **Exceptions / Trade-offs**:
  - Define the diameter. IPC-2226 uses the hole at the target pad, the bottom of the cone. Another source measures at the top opening, which gives a lower ratio for the same hole.
  - One source gives 2:1 or 1:1 for laser vias, depending on the fab. All others stay near 1:1, so do not plan on 2:1.
  - To go deeper, use staggered or stacked microvias (same link).
- **How to Check**: For vias plated from one end check (dielectric + outer base copper, VIA-21) / bottom diameter against the category limit. Confirm above 0.67:1 with the fab. Only agreed copper-filled exceptions may exceed 1:1, up to 1.2:1.

| Depth to diameter | Status |
| :--- | :--- |
| 0.5:1 | Most manufacturable for laser vias |
| 0.67:1 to 0.75:1 | What most fabs ask for; the source gives both figures |
| Below 1.0 | HDI Category A limit |
| 1.0 | HDI Category B and C limit; general limit for blind vias |
| Up to 1.2:1 | Possible for copper-filled blind vias |

<!-- rule: VIA-21 -->
### Base Copper Counts in Microvia Depth
- **Action**: Add the thickness of the outer base copper to the microvia depth. For small microvias ask for thin base copper or none.
- **Limit / Target** (example): A 50 µm (2 mil) via through 45 µm (1.8 mil) of dielectric has 0.9:1 without base copper and 1.2:1 with 15 µm (0.6 mil) of it.
- **Conditions**: A deeper via can plate shut at the top before the bottom has enough copper.
- **How to Check**: Calculation: (base copper + dielectric above the target pad) / diameter, compared with VIA-20. Take both thicknesses from the fab's stackup.

<!-- rule: VIA-22 -->
### Antipad Size on Unconnected Planes
- **Action**: Put an antipad on every copper layer the hole must not connect to. Make its diameter the hole shadow plus two insulation gaps, one per side. Do not take the gap from a via default.
- **Limit / Target** (physical limit for the geometry): Antipad = drill + manufacturing tolerance (VIA-11) + 2 × insulation gap. Use the larger of (a) voltage spacing plus lateral wicking and (b) fab minimum gap at this copper weight. Follow CLR-04 and CLR-18 in [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md). Obtain applicable internal spacing from IPC-2221 and product safety requirements, wicking allowance from fab within IPC-A-600 limits. Missing inputs leave the comparison unverified.
- **Conditions**: The table shows sizes fabs can make. None of them states a voltage, so none is an insulation distance. HDI categories: VIA-20.
- **Exceptions / Trade-offs**:
  - An antipad does not replace an isolation barrier. Keep holes and planes of the two sides apart, with no via or pad in the gap on any layer: CLR-07 in [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
  - A low-cost default of 6 mil (0.15 mm) gap around the hole is a 25 mil antipad for a 13 mil drill. A tolerance of 12 mil leaves no gap at all, so use it only if your fab's tolerance leaves the gap you need.
  - Default for ordinary low-voltage boards while the fab's figures are missing: drill + 16 mil tolerance (VIA-11) + twice the smallest space for the copper weight in [dfm-and-fabrication.md](./dfm-and-fabrication.md). That is drill + 28 mil (0.71 mm) for 1 oz planes and drill + 32 mil (0.81 mm) for 2 oz. Still check (a). Where antipads would merge, go smaller only with the fab's own tolerance and gap.
  - A 5 mil (0.13 mm) gap between a +20 V plane and a −20 V pin has failed in the field through a conductive filament, see [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md).
  - Thicker copper needs larger gaps, and layout software may not warn you.
  - Bigger is not always safer: oversized antipads merge and slot the plane (VIA-23).
- **How to Check**: Calculation per hole type: gap = (antipad − drill − manufacturing tolerance) / 2. It must be at least (a) for the highest voltage between hole and plane, wicking included, and at least (b). Then inspect every plane layer: each unconnected hole has its antipad.

| Source of the size | Smallest antipad (diameter) |
| :--- | :--- |
| 2003 chart, standard, smallest via drill 12 mil | 36 mil (0.91 mm) |
| 2003 chart, advanced, smallest via drill 8 mil | 24 mil (0.61 mm) |
| HDI Category A (IPC-2226 value, confirm the current revision) | Finished hole + 700 µm (28 mil) |
| HDI Category B | Finished hole + 24 mil (about 0.6 mm). The source's 66 µm cannot be right |
| HDI Category C | Finished hole + 500 µm (20 mil) |

<!-- rule: VIA-23 -->
### Plane Web Between Antipads
- **Action**: Keep plane copper between neighboring antipads, nowhere narrower than the fab's smallest web at that copper weight ([dfm-and-fabrication.md](./dfm-and-fabrication.md)). Where a trace crosses a via field, make the web under it at least 1.5 times the trace width and keep the trace inside the web. Never let antipads of signal vias merge in the reference plane.
- **Limit / Target** (rule of thumb): Web = pitch − (antipad radius 1 + antipad radius 2). A web of 1.5 times the trace width keeps the impedance rise below 5 percent. A 5 mil (0.13 mm), 50 Ω trace over a 5 mil web rises to nearly 80 Ω.
- **Conditions**: Merged antipads form a slot that the return current must go around. Rows of connector or DIP pins on 100 mil (2.54 mm) centers can form the same slot. Return paths: [grounding-and-return-paths.md](./grounding-and-return-paths.md).
- **Exceptions / Trade-offs**: Large antipads lower via loss (VIA-30), but the web limits them. When it is too small, stagger the vias, use a smaller drill, a smaller panel or a narrower trace. Do not cut the insulation gap of VIA-22.
- **How to Check**: Calculate the web in each direction of the via field, compare it with both minimums, and view every reference plane with antipads shown. Pitch − (shadow radius 1 + shadow radius 2) leaves one web and two gaps. The shadows below hold for a top-tier fab; otherwise use your fab's tolerance (VIA-11):

| 12 mil drill | Room at 50 mil (1.27 mm) pitch | Room at 1 mm (39.4 mil) pitch |
| :--- | :--- | :--- |
| 18 × 24 in panel, shadow 24 mil | 26 mil (0.66 mm) | 15.4 mil (0.39 mm) |
| 16 × 18 in panel, shadow 22 mil | 28 mil (0.71 mm) | 17.4 mil (0.44 mm) |

Example: a 5 mil trace needs a 7.5 mil web. At 1 mm pitch on the larger panel that leaves 7.9 mil, just under 4 mil (0.10 mm) per gap. That is below the planning value for 1 oz planes and possible with 0.5 oz, if VIA-22 asks for no more.

<!-- rule: VIA-24 -->
### Unplated Holes
- **Action**: Give an unplated mounting hole no pads on any layer, and an antipad on every plane, calculated as in VIA-22 with the gap for the voltage between the hardware in the hole and the plane.
- **Conditions**: The hole wanders like any other. A screw in it may sit at chassis or safety earth potential, so no generic gap applies.
- **Exceptions / Trade-offs**: A hole through copper without a ring needs a second drilling step; copper-free space around it avoids that. A hole too large for the fab to cover with resist needs the second step in any case. Outer copper to hole and screws: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **How to Check**: Filter unplated holes: pad size is zero on all layers, and each plane shows an antipad with the calculated gap. Ask the fab for the largest hole it can tent.

<!-- rule: VIA-25 -->
### Non-Functional Pads
- **Action**: Keep pads at both ends of every plated span: both faces for through holes, entry and target for blind, actual start and stop layers within the board for buried. Specify removal of unconnected intermediate pads.
- **Conditions**: Removing them matters most where traces pass at minimum spacing: less copper runs close together, so there are fewer shorts. On gigabit nets it also helps against via loss (VIA-30).
- **Exceptions / Trade-offs**:
  - The sources disagree. Several recommend removal and see no benefit in the pads. A stress model finds that inner pads relieve the hole in FR-4 and add stress in Kevlar-polyimide. Default: remove. If thermal cycling is severe on an FR-4 board with deep holes, ask for test data on the pad stack you order, see [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md).
  - If they are removed, ask for coupons with pads on all layers for the cross-section, at least three of the smallest holes in a line. Life coupons keep the product pad stack (PTH-19).
- **How to Check**: Compare notes and layers. Keep end pads and connected pads even on gigabit nets. Check removal only between the ends, subject to the reliability exception.

<!-- rule: VIA-26 -->
### Hole Plating Thickness
- **Action**: Specify the copper in the hole wall as average and absolute minimum, by product class and IPC-6012. State that it is the finished thickness.
- **Limit / Target** (standard value; confirm against the current IPC-6012): See the table.
- **Conditions**: The average is taken at three places in the hole. A cross-section ground more than 10 percent off the hole center reads too thick. Outer copper is thicker than its foil only if the fab also plates the outer traces (panel or pattern plating) and not just the holes. Calculate impedance and current with finished copper: [stackup-and-materials.md](./stackup-and-materials.md). HDI categories: VIA-20.
- **Exceptions / Trade-offs**:
  - Thicker plating lengthens thermal cycle life of holes and microvias: [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md).
  - Etchback is disputed. One view wants foil projecting into the hole (positive etchback) against cracks at the inner layers. Another ranks this as the least reliable connection and a flush wall as the best. Do not specify it from habit; ask for the fab's data.
- **How to Check**: The note has both numbers and the word "finished". The fab's report shows the three readings and the lowest one.

| Case | Copper in the hole |
| :--- | :--- |
| IPC recommendation, Class 1 | 12 µm (0.5 mil) average minimum |
| IPC recommendation, Classes 2 and 3 | 25 µm (1.0 mil) average minimum |
| Common note for average-sized holes up to 10:1, deliverable by most suppliers | 25 µm (1.0 mil) average, 20 µm (0.8 mil) absolute minimum |
| Stricter example note, eight layers, Class 2 | 25 µm (1.0 mil) absolute minimum |
| HDI Categories A and B / C (IPC-2226 values) | 25 µm (1.0 mil) / 30 µm (1.2 mil) minimum |
| General description of a through-hole via | typically about 1 oz (34 µm, 1.35 mil) final thickness |
| Double-sided flex, best flexibility | 20 µm (0.8 mil) nominal; 15 µm (0.6 mil) only with the fab's test data, see [flex-fabrication-and-terminations.md](./flex-fabrication-and-terminations.md) |
| Flex, higher reliability | More than 25 µm (1.0 mil) |

<!-- rule: VIA-27 -->
### Copper Lost After Plating
- **Action**: For lead-free soldering, raise the minimum hole copper to allow for copper dissolved into the solder. Ask the fab how much later steps remove, and require the thickness after them.
- **Limit / Target** (measured example): Losses of up to 12 µm (0.5 mil) have been reported with lead-free solder.
- **Conditions**: On boards with mask over bare copper, every step after plating thins the wall. Hot-air leveling and rework of large through-hole connectors or pin grid arrays are the worst.
- **Exceptions / Trade-offs**: Nickel over the copper protects it from later etching and developing. The sources give no new minimum thickness. Thicker plating also shrinks the finished hole (VIA-10) and thickens the outer copper.
- **How to Check**: Compare specified minimum − expected loss with the thickness the product needs. For a 20 µm minimum and 12 µm loss only 8 µm would remain. Ask for a cross-section after soldering and the allowed number of reworks.

<!-- rule: VIA-28 -->
### Plating of High-Aspect-Ratio Holes
- **Action**: Above 8:1, confirm before layout that the fab's plating bath and line are made for the ratio, and ask for mid-hole copper on boards of the same thickness and drill.
- **Limit / Target** (fab capability): Such holes need low current density for a long time, about 5 to 20 A/ft² (0.5 to 2.2 A/dm²). Conveyor lines run at 40 A/ft² (4.3 A/dm²) and more, which leaves less copper in the middle.
- **Conditions**: The edge of the hole attracts more current than the middle, so the middle is thinnest. The ratio of the two is called throwing power. It falls as the aspect ratio rises, and it also depends on the bath.
- **Exceptions / Trade-offs**: Published figures at one ratio differ widely with the process, so do not calculate with them. When throwing power is low, the outer copper grows much thicker than the wall copper, which hurts fine outer traces: [dfm-and-fabrication.md](./dfm-and-fabrication.md).
- **How to Check**: Ask for the copper at mid-hole and at the entrance for this thickness and drill, and the current density used. The mid-hole value must meet VIA-26.

<!-- rule: VIA-29 -->
### Via Capacitance and Inductance
- **Action**: Model a signal via between neighboring layers as a small capacitor, and a via from a power pin to a plane as an inductor. Calculate with the drilled diameter, not the finished hole.
- **Limit / Target** (measured example): C ≈ 0.25 pF × (d / 13 mil) × (h / 100 mil), with d = drilled diameter and h = via height. Measured on 100 mil (2.54 mm) tall vias: 0.25 pF at 13 mil, 0.6 pF at 30 mil, 0.8 pF at 40 mil.
- **Conditions**: Capacitance follows the surface of the drilled cylinder. A 30 mil via in a 250 mil (6.35 mm) backplane had 2.5 times the 100 mil value. The single layer averages scatter from 0.22 to 0.32 pF at 13 mil and from 0.56 to 0.76 pF at 30 mil.
- **Exceptions / Trade-offs**: From top to bottom layer the inductance is in series with the signal and offsets part of the capacitance. Reactance falls with frequency: 0.3 pF is about 530 Ω at 1 GHz and 53 Ω at 10 GHz. Many vias along one trace lower its impedance: [impedance-control.md](./impedance-control.md). Power via inductance: [decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md).
- **How to Check**: Calculation. For scale, a 50 Ω trace has 3.5 pF per inch (1.4 pF/cm), so a 13 mil via in a 100 mil board equals about 70 mil (1.8 mm) of trace.

<!-- rule: VIA-30 -->
### Low-Loss Vias on Gigabit Nets
- **Action**: On gigabit nets, use small connection and required end pads (VIA-25), antipads as large as the web allows (VIA-23), and return vias and decoupling capacitors close to the signal vias. Shorten the via or its stub if analysis demands it (VIA-32).
- **Limit / Target** (rule of thumb): A poor via loses 0.5 to 1.0 dB, a well designed one less than 0.25 dB, each.
- **Conditions**: Loss depends on the distance of the return path, pad count, size and position, the layers the traces connect on, the spacing within a differential pair and any stub. Blind and buried vias are shorter but cost more.
- **Exceptions / Trade-offs**: Large holes, such as press-fit pins in thick backplanes, add reflections and jitter from about 2.4 Gb/s. Loss budgets: [high-speed-materials-and-loss.md](./high-speed-materials-and-loss.md).
- **How to Check**: Count the vias per link and multiply by the simulated loss of your via, or by 1.0 dB if you have none. The sum fits the via share of the loss budget. A return via stands beside each signal via.

<!-- rule: VIA-31 -->
### Backdrill Specification
- **Action**: For each backdrilled hole, name the side to drill from, the must-not-cut layer that carries the signal, and the must-cut layer that the drill has to pass. Keep other copper on the drilled layers clear of the wider drill.
- **Conditions**: Example: the signal enters on layer 1 and leaves on layer 4 of a ten-layer board. Must not cut is layer 4, must cut is layer 5, drilled from layer 10. The work can be done from either side. The hole is plated through first, because a blind via this deep could not be plated.
- **Exceptions / Trade-offs**: A stub always remains between the two layers. The machine holds depth within a couple of µm, but board thickness tolerances add to it. The drill tip reaches deeper than its full diameter, by about 0.23 × diameter for a 130° point and 0.30 × diameter for 118°. Drill size, clearance and leftover stub length come from the fab.
- **How to Check**: The drill table lists side, both layers and nets for each backdrill. Run DRC of copper to the backdrill diameter given by the fab, on every layer from the entry side to the must-cut layer. Simulate the net with the longest stub the fab can leave.

## Common Pitfalls, Myths & Trade-offs

<!-- rule: VIA-32 -->
### Myth: Every Via Stub Must Be Removed
- **Action**: Leave stubs of ordinary vias alone on digital nets at 5 Gbps and below. Above that, and on RF transitions, analyze or simulate the stub before paying for backdrilling or blind vias.
- **Limit / Target** (rule of thumb): See the table.
- **Conditions**: A stub, the plated barrel beyond the last connected layer, causes reflections and loss at high frequency.
- **Exceptions / Trade-offs**: On gigabit nets a poor via loses 0.5 to 1.0 dB, and removing the stub is one of several remedies (VIA-30). But many designs work with the stub, and unneeded backdrilling costs a lot more. If the stub must go, backdrilling is usually cheaper and faster than blind vias. Branch stubs on a net: [transmission-lines-and-terminations.md](./transmission-lines-and-terminations.md).
- **How to Check**: List nets above 5 Gbps, RF stripline-to-outer-layer transitions, and large press-fit holes from 2.4 Gb/s, with their longest stub. Each stub is analyzed, simulated or marked for removal.

| Case | Stub |
| :--- | :--- |
| Ordinary via, digital net, 5 Gbps and below | Ignore; rarely a problem |
| Above 5 to 10 Gbps | No stub limit in the sources; default: simulate |
| Above 10 Gbps | Can be serious: simulate, then decide |
| RF transition between stripline and outer layer | Can spoil the match: analyze, then decide |
| Large press-fit holes in thick backplanes, 2.4 Gb/s and up | Reflections add jitter: simulate |
| Press-fit holes in very fast backplanes (up to 28 Gb/s) | Plan to backdrill |

<!-- rule: VIA-33 -->
### Myth: Vias Must Be Banned to Protect Signals
- **Action**: Do not forbid layer changes on ordinary digital nets because of via capacitance. For fast, controlled-impedance or RF nets, follow [impedance-control.md](./impedance-control.md).
- **Limit / Target** (rule of thumb): Vias drilled 13 mil (0.33 mm) or less, in a board of about 100 mil (2.5 mm), had no significant effect on signals with 200 ps edges. A note in the same source is more cautious: vias are not visible to edges slower than 0.3 ns. In thicker boards the capacitance grows with via height (VIA-29).
- **Conditions**: In a simulated 12 in (305 mm), 50 Ω line, a 0.3 pF via in the middle reflected much less than the CMOS load at the end.
- **Exceptions / Trade-offs**: Other sources advise keeping fast and RF traces on one layer where possible. A layer change has two other effects: layers of different impedance reflect more than the via itself, and without a return path beside the via, edges of 1 ns or faster put noise between the planes ([grounding-and-return-paths.md](./grounding-and-return-paths.md)). The finding does not hold for large holes (VIA-30) or for stubs at high data rates (VIA-32).
- **How to Check**: Search the design rules for a via ban or count limit. Each one names a net class and a reason other than "vias are bad". Estimate the capacitance with VIA-29.

<!-- rule: VIA-34 -->
### Myth: Only a Few Blind Vias Cost Little
- **Action**: Treat each layer pair as a switch: use as many vias on it as you want, or remove the pair completely.
- **Limit / Target** (fab capability): One via between two layers costs the same as 1,000 between the same layers.
- **Conditions**: The price comes from the extra drill step and the higher price tier, and the lead time grows with it.
- **Exceptions / Trade-offs**: More vias on a second layer pair are not free: the new pair is another step (VIA-04). Other special features behave alike, see [fabrication-cost-and-yield.md](./fabrication-cost-and-yield.md).
- **How to Check**: Count the vias per layer pair. For a pair with only a few, try to reroute them as through-hole vias or on a pair already in use.

## Related Topics

- [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md): fill, cap, via-in-pad.
- [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md): HDI sizes, stacked microvias, BGA fanout.
- [fab-assembly-release-and-reviews.md](./fab-assembly-release-and-reviews.md): drill charts, drill files, notes.

## Not Covered Here

- Backdrill oversize, clearance to other copper and leftover stub length: use the fab's backdrill rules.
- A general minimum hole-to-hole distance, and the manufacturing tolerance of ordinary two- and four-layer boards: use the fab's design rules.

## Quick Review Checklist

- [ ] Every blind, buried or microvia type has a written reason, and the fab offers it (VIA-01, VIA-02)
- [ ] Blind via spans do not overlap unless the fab agreed (HDI included), and the fab confirmed the lamination cycles (VIA-04)
- [ ] Every buried via span is one core, a whole subassembly plated before the next lamination, or a blind or laser-drilled hole in it that the next lamination covers (VIA-05)
- [ ] No via joins planes from two sides of an isolation barrier, and none stands in its gap (VIA-06, VIA-22)
- [ ] CAD, export and fab agree after hole conversion. Check pad diameters on copper layers (VIA-07)
- [ ] The default via has no up-charge, or the cost is accepted (VIA-08)
- [ ] The fab confirmed every drill below 0.30 mm (12 mil); holes below 0.20 mm (8 mil) are laser or other non-drilled vias (VIA-09)
- [ ] Lead holes are specified as finished sizes; press-fit holes are marked and follow the connector maker; via sizes given as drill are marked "drilled" (VIA-10)
- [ ] The fab gave its hole shadow tolerance, drill wander and registration included (VIA-11)
- [ ] Nominal and worst-position rings meet applicable inner and outer limits (VIA-12, VIA-13)
- [ ] The notes give outer and inner minimum ring and forbid breakout where the trace enters the pad (VIA-13)
- [ ] Pads of 24 mil (0.61 mm) and smaller have teardrops where a trace enters (VIA-15)
- [ ] Hole-to-hole DRC uses the fab's value; via fields on thick lead-free boards have 1 mm (39 mil) pitch or more, or a laminate tested at their pitch (VIA-17)
- [ ] For long life, DC-biased pairs meet the CAF-02 distance after wander and wicking. Report mitigation and matching tests separately ([caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md)). Always check voltage spacing (VIA-17)
- [ ] For each board or subassembly plated through, thickness / smallest plated through-hole drill ≤6:1 unless the fab confirmed more in writing. Avoid ≥10:1 and keep lead-free below 10:1 (VIA-18)
- [ ] Through-hole life estimates above 5:1 by finished diameter have matching coupon data (VIA-19)
- [ ] Check blind vias and microvias by (dielectric + outer base copper) / bottom diameter. Require <1:1 for A and ≤1:1 otherwise. Confirm above 0.67:1 with the fab. Agreed copper-filled exceptions may reach 1.2:1. Sequentially laminated blind vias follow VIA-18 (VIA-20, VIA-21)
- [ ] Every antipad is at least drill + manufacturing tolerance + twice the larger of voltage spacing plus wicking and the fab's smallest gap (VIA-22)
- [ ] The web under each trace in a via field is at least 1.5 times the trace width, no web is below the fab's minimum, and no signal via antipads merge in a reference plane (VIA-23)
- [ ] Unplated holes have no pads, and their antipads include the voltage to the hardware in the hole (VIA-24)
- [ ] Keep end and connected pads on each plated span. State whether unused intermediate pads stay. If removed, order all-pad microsection coupons. Life coupons match the product pad stack (VIA-25, VIA-19)
- [ ] The note gives average and minimum finished copper in the hole, with an allowance for lead-free soldering (VIA-26, VIA-27)
- [ ] Above 8:1 the fab showed mid-hole copper for this thickness and drill (VIA-28)
- [ ] Nets above 5 Gbps, RF stripline-to-outer-layer transitions, and large press-fit holes from 2.4 Gb/s, have their stub analyzed, simulated or marked for removal (VIA-32)
- [ ] Each backdrill lists side, must-not-cut layer and must-cut layer (VIA-31)
- [ ] No layer pair exists for only a few vias that could use another pair (VIA-34)
