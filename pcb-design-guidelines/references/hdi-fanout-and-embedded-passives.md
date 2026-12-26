# HDI Structures, BGA Fanout and Embedded Components

## When to Read This

- Deciding if a dense board needs microvias (HDI) and which structure.
- HDI microvia, pad, trace and spacing sizes.
- Fine-pitch BGA fanout, or boards out of routing space.
- Embedded passives or chips.

Where to start:
- HDI choice and cost: HDI-01 to HDI-05.
- HDI layout setup: HDI-05 to HDI-13.
- BGA fanout: HDI-14 to HDI-18, HDI-33. Out of routing space: HDI-19, HDI-34.
- Embedded parts: HDI-20 to HDI-32 (resistors HDI-23, capacitors HDI-28 and HDI-29, spiral inductors HDI-30, chips HDI-31).

Terms: core = laminated HDI center; build-up = layer outside core; capture/target pad = microvia start/end; stacked = microvias directly atop each other; staggered = offset; skip via = passes a layer untouched; via-in-pad = via in solder pad; dog-bone = pad, short trace, adjacent via; formed = made from a board layer; placed = embedded chip. Pins/in² counts both sides.

## Core Rules & Quantitative Guidelines

<!-- rule: HDI-01 -->
### Reasons to Move to HDI
- **Action**: Stay with through-hole vias while they can connect every part. Use HDI when parts on both sides are so dense that their pads cannot reach the inner layers through through-hole vias, or when pitch or pin count of an array package demands it (HDI-14).
- **Limit / Target** (rule of thumb): HDI territory starts at an average of about 110 to 130 connections/in² (about 20/cm²), counted over both sides.
- **Conditions**: Typical triggers: parts on both sides, closer parts, finer pitch with more pins, shorter connections.
- **Exceptions / Trade-offs**:
  - At the same layer count, a build-up board costs more than a conventional multilayer. It can be cheaper when it needs fewer layers (HDI-03).
  - Side benefits: less inductance and capacitance per via, more ground copper around dense parts.
  - Example: a processor board shrank from 4 × 4 in (102 × 102 mm, 10 layers, surface mount) to 2 × 2 in (51 × 51 mm, 2+2+2 build-up).
- **How to Check**: Show the trial fanout that fails with through-hole vias, or the cost comparison of HDI-03.

<!-- rule: HDI-02 -->
### Density Limit of Through-Hole Boards
- **Action**: Before choosing a stackup, compare the average pins per part and the parts per area with the table. If your point reaches the band, plan blind and buried vias or HDI instead of more through-hole layers.
- **Limit / Target** (rule of thumb, read from two charts): See the table. Both limits fall steadily between the rows.
- **Conditions**: Conventional design rules, with each surface-mount pad joined to a via by a trace.
- **Exceptions / Trade-offs**: The band equals about 80 to 135 pins/in² (12 to 21/cm²). HDI can be the cheaper choice well below it (HDI-03). Below about 6 pins per part the charts disagree: the band comes before the first limit, so use the band. Judge the area of a single dense part by itself.
- **How to Check**: Calculation: total pins / number of parts, and number of parts / board area. How to count: [layout-setup-and-routing-strategy.md](./layout-setup-and-routing-strategy.md).

| Average pins per part | HDI starts to pay, parts/in² (per cm²) | Through-hole limit band, parts/in² (per cm²) |
| :--- | :--- | :--- |
| 2.5 | about 100 (16) | - |
| 3 | - | 38 to 45 (5.9 to 7.0) |
| 7.3 | about 14 (2.2) | - |
| 10 | - | 10.5 to 13 (1.6 to 2.0) |
| 20 | - | 5 to 6 (0.8 to 0.9) |
| 80 | about 1 (0.16) | - |
| 82 to 96 | - | 1 (0.16) |

<!-- rule: HDI-03 -->
### Cheapest Structure for a Pin Density
- **Action**: At actual pins/in², select the lowest RCI among feasible entries with DEN ≥ demand in the detailed tables. Get two or three quotes before going beyond about eight through-hole layers.
- **Limit / Target** (fab capability, price data from 2011): RCI (relative cost index) = price relative to an eight-layer through-hole board. DEN = greatest average pin density in pins/in², both sides.
- **Conditions**: FR-4. Other materials raise the RCI.
- **Exceptions / Trade-offs**:
  - Rule of thumb: four-layer HDI costs about as much as eight-layer through-hole for similar density. B and C at four layers: 0.83 to 1.05 for 40 to 80 pins/in² versus 1.00 for 30.
  - DEN ranks structures only. Through-hole densities here fall below those based on signal layers alone in [layout-setup-and-routing-strategy.md](./layout-setup-and-routing-strategy.md).
  - Other cost drivers: [fabrication-cost-and-yield.md](./fabrication-cost-and-yield.md).
- **How to Check**: Record demand and quotes, including HDI above eight through-hole layers. At 125 pins/in² the cheapest through-hole entry is 24 layers, RCI 8.53.

Samples only. Letters identify columns below and in HDI-04. T = total copper layers, S = signal layers in these cost tables. "-" = stacking costs more.

| Pins/in² (≈ per cm²) | Cheapest unstacked, T | RCI | Stacked, S: RCI | Through-hole T: RCI |
| :--- | :--- | :--- | :--- | :--- |
| 20 (3) | Through-hole, 4 | 0.62 | - | 4: 0.62 |
| 40 (6) | B, 4 | 0.83 | - | 10: 1.30 |
| 60 (9) | B, 6 | 0.99 | - | 12: 1.70 |
| 80 (12) | C, 4 | 1.05 | - | 16: 2.97 |
| 120 (19) | B, 8 | 1.21 | - | 24: 8.53 |
| 160 (25) | C, 6 | 1.24 | - | 36: 22.79 |
| 200 (31) | D, 6 | 1.46 | - | 40: 26.26 |
| 260 (40) | F, 6 | 1.74 | - | none |
| 300 (47) | F, 8 | 2.06 | H, 6: 1.9 | none |
| 400 (62) | F, 10 | 2.50 | H, 8: 2.3 | none |
| 600 (93) | F, 12 | 3.10 | H, 10: 2.7 | none |
| 1000 (155) | F, 16 | 5.00 | H, 12: 3 | none |

RCI/DEN. N counts core copper layers in x+N+x, T = N + 2x. A = through-hole. B = 1+N+1, microvias L1–L2 and mirrored. C adds buried L2–L(T−1). Example C: T=6, N=4, microvias L1–L2 and L6–L5, buried L2–L5. D adds skip L1–L3 to C. E = 2+N+2, staggered L1–L2 and L2–L3. F adds buried L2–L(T−1) to E, G instead L3–L(T−2). Treat four-layer E as cost data only (N=0).

| T | A | B | C | D | E | F | G |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 4 | 0.62/20 | 0.83/40 | 1.05/80 | 1.26/135 | 1.38/135 | - | - |
| 6 | 0.78/20 | 0.99/60 | 1.24/160 | 1.46/200 | 1.60/200 | 1.74/260 | 1.91/280 |
| 8 | 1.00/30 | 1.21/120 | 1.49/180 | 1.74/240 | 1.90/240 | 2.06/300 | 2.25/320 |
| 10 | 1.30/40 | 1.51/200 | 1.83/210 | 2.11/260 | 2.30/260 | 2.50/400 | 2.73/440 |
| 12 | 1.70/60 | 1.92/210 | 2.31/230 | 2.62/300 | 2.85/300 | 3.10/600 | 3.37/650 |
| 14 | 2.24/70 | 2.48/220 | 2.95/250 | 3.32/360 | 3.61/360 | 3.91/800 | 4.25/860 |
| 16 | 2.97/80 | 3.22/260 | 3.81/300 | 4.25/420 | 4.61/440 | 5.00/1000 | 5.43/1100 |
| 18 | 3.92/100 | 4.21/300 | 4.95/400 | 5.47/560 | 5.93/580 | 6.42/1250 | 6.96/1350 |
| 20 | 5.14/105 | 5.48/360 | 6.41/500 | 7.04/680 | 7.62/700 | 8.23/1500 | 8.90/1600 |
| 22 | 6.67/110 | 7.08/400 | 8.23/600 | 8.99/800 | 9.70/840 | 10.45/1800 | 11.27/1850 |
| 24 | 8.53/125 | 9.03/460 | 10.41/700 | 11.32/>1000 | 12.17/>1000 | 13.07/>2000 | 14.04/>2000 |
| 26 | 10.68/130 | 11.30/500 | 12.92/800 | 13.96/>1000 | 14.96/>1000 | 16.00/>2000 | 17.11/>2000 |
| 28 | 13.09/135 | 13.83/540 | 15.65/900 | 16.82/>1000 | 17.93/>1000 | 19.09/>2000 | 20.32/>2000 |
| 30 | 15.63/140 | 16.50/580 | 18.47/- | 19.73/>1000 | 20.94/>1000 | 22.18/>2000 | 23.48/>2000 |
| 32 | 18.17/145 | 19.17/620 | 21.21/>1000 | 22.53/>1000 | 23.79/>1000 | - | - |
| 34 | 20.59/150 | 21.69/660 | 23.73/>1000 | - | - | - | - |
| 36 | 22.79/160 | 23.96/700 | 25.94/>1000 | - | - | - | - |
| 38 | 24.68/180 | 25.91/740 | - | - | - | - | - |
| 40 | 26.26/200 | - | - | - | - | - | - |

<!-- rule: HDI-04 -->
### Cost and Density With Stacked Microvias
- **Action**: Consider stacked microvias only when you need about 300 pins/in² (47/cm²) or more, and weigh the lower cost against their shorter life (HDI-08).
- **Limit / Target** (fab capability, price data from 2011): RCI and DEN as in HDI-03. TWD = total wiring density; the source gives no unit, so only compare entries.
- **Conditions**: Without stacking, an eight-layer 2+4+2 camcorder board with photo-formed vias, drawn staggered, still carried 0.5 mm (20 mil) pitch packages edge to edge at over 600 pins/in² (93/cm²).
- **Exceptions / Trade-offs**: The stacked chart labels rows S but repeats through-hole prices for T. Never infer core count from S. Confirm actual total layers before comparing quotes.
- **How to Check**: The quote states structure, stack height and total layers, with the life data of HDI-08.

Stacked RCI/DEN/TWD. b indicates buried vias. H = 2+bN+2, I = 3+bN+3, J = 4+bN+4, K = microvias on every layer (4+4 and 5+5).

| Signal layers S | H | I | J | K |
| :--- | :--- | :--- | :--- | :--- |
| 6 | 1.9/300/140 | 2.3/300/148 | 2.7/300/180 | 2.9/500/250 |
| 8 | 2.3/500/175 | 2.7/600/250 | 3/700/270 | 3/800/300 |
| 10 | 2.7/600/245 | 3/800/290 | 4/900/340 | 4/1000/350 |
| 12 | 3/1000/280 | 4/1000/333 | 4/1000/380 | 4/1200/400 |
| 14 | 4/1200/350 | 5/1200/370 | 5/1200/405 | - |
| 16 | 5/1300/405 | 5/1300/420 | - | - |

<!-- rule: HDI-05 -->
### Structure and Design Rules Before Layout
- **Action**: Fix three things with the fab before you set CAD rules: the HDI structure, the build-up method and the design rule category (HDI-09). Choose the cheapest that meets density and performance.
- **Conditions**: The fabrication method decides which rules are possible. Estimate density and cost with HDI-02 to HDI-04.
- **Exceptions / Trade-offs**: Via processes and build-up materials: [hdi-build-up-materials-and-via-formation.md](./hdi-build-up-materials-and-via-formation.md). CAD functions to check: [layout-setup-and-routing-strategy.md](./layout-setup-and-routing-strategy.md).
- **How to Check**: Before the first trace, the fab has named structure, via process, lamination cycles and category in writing.

<!-- rule: HDI-06 -->
### HDI Structure Types and Notation
- **Action**: Name the structure on the drawing by its IPC-2226 type and by x[C]x: build-up layers on one side, core, build-up layers on the other side. List every via span too: the type alone is not clear enough.
- **Limit / Target** (standard value; confirm against the current IPC-2226): See the table.
- **Conditions**: The core may be rigid or flexible, from one circuit layer up to a multilayer. Core codes: [CA] has internal vias only, [CB] has internal and external vias, [CC] or [P] is passive and connects nothing.
- **Exceptions / Trade-offs**:
  - The source contradicts itself: it also allows buried vias in a Type I core, and writes Type III as "more than 2" in places, but its examples have two layers per side.
  - IPC-2222 numbers ordinary boards: Type 3 has no blind or buried vias, Type 4 has them. So write "HDI Type III", never "Type 3".
- **How to Check**: The drawing shows type, x[C]x and a list of via spans, and all three agree.

| Type | Structure | Vias and use |
| :--- | :--- | :--- |
| I | 1[C]0 or 1[C]1 | Microvias from the outer layer to the next, plus through holes from surface to surface |
| II | 1[C]0 or 1[C]1 | As Type I, plus vias buried in the core. These are filled before the HDI dielectric is applied, or by the resin of that lamination if core and holes are small enough: [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md) |
| III | 2[C]0, 2[C]2 or more | Two or more microvia layers on a side, with vias in the core and/or from surface to surface |
| IV | 1 or more build-up layers on [P] | Build-up over a passive substrate, such as a metal core |
| V | No core | Two-sided layer pairs, rigid or flex, laminated together once. Always an even layer count |
| VI | Other | Connections not made by plating: conductive paste, anisotropic film, piercing posts |

<!-- rule: HDI-07 -->
### Simplest HDI Type and Core Vias
- **Action**: Start with Type I. Go to Type II when Type I cannot carry the density, and to Type III only when routing is very tight and the fab has no better build-up method. Use microvias first as blind vias from an outer layer to the next one, and let plated through holes end at the core wherever the type allows.
- **Limit / Target** (fab capability): Up to three build-up layers per side is common practice. Up to four microvia layers may be needed for parts with hundreds of pins.
- **Conditions**: Holes that end at the core become buried vias and leave the build-up layers free, which gains most with two or more of them per side. Full-height holes are for leaded parts and few side-to-side connections: each wastes its area and the site beside the solder pad.
- **Exceptions / Trade-offs**:
  - Each build-up layer is a full process cycle, so cost and yield loss add up. In Type III made by conventional lamination, keep the starting copper as thin as possible. The last dielectric needs enough resin to fill the microvias below.
  - Two multilayers laminated back to back also separate dense board sides, but are very costly and mostly replaced by HDI.
- **How to Check**: The fab's process plan lists the lamination cycles. For a second microvia layer on a side, show the trial routing that fails with one. On Types II and III, each full-height hole without a leaded part has a reason.

| Type | Example | Process |
| :--- | :--- | :--- |
| I | 6 layers | One lamination, one plating cycle for microvias and through holes. The most economical HDI |
| II | 6 layers | A 4-layer board is made first, its holes filled (HDI-06), then L1 and L6 are added. Microvias and through holes are plated together |
| III | 8 layers | 4-layer core, then L2 and L7, then L1 and L8, each pair with its own microvias |

<!-- rule: HDI-08 -->
### Staggered Microvias by Default
- **Action**: Stagger across build-up layers. Stack only filled microvias for density or heat. Minimize height and offset stacks from filled buried vias by default.
- **Limit / Target** (fab capability): Available constructions include filled microvias stacked on filled buried vias and simpler staggered unfilled microvias.
- **Conditions**: Stress collects at the bottom microvia of a stack and grows with every via added, most with the first ones. Tested stacks were far less robust than staggered vias. Corner cracks, above all in copper-filled stacks, and delamination are reported. Figures: [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md).
- **Exceptions / Trade-offs**:
  - Stacking can lower cost (HDI-04), but two sources favor staggering for reliability.
  - For heat, stacked (nested) microvias give the shortest path to the plane: [thermal-management.md](./thermal-management.md).
- **How to Check**: Overlay spans. Require reason, fill and fab thermal cycling data after preconditioning for each height (PTH-25). Allow stacking on a buried via only with passing data for that exact construction including overlap. Otherwise verify fab offset.

<!-- rule: HDI-09 -->
### Design Rule Category A, B or C
- **Action**: Choose the easiest category that still routes the board. Do not plan Category C for an ordinary product board.
- **Limit / Target** (fab capability, the source's estimates; confirm with your fab): See the table.
- **Conditions**: The letters are a handbook's split of the two ranges of IPC-2226 (preferred and reduced producibility) into three. Fabs may not know them, so send the numbers of HDI-10 and HDI-11. IPC-2315 (2000) prints the same microvia and outer spacing values as high yield/low cost, common and top-level.
- **Exceptions / Trade-offs**: Tighter means fewer suppliers, smaller panels, lower yield and higher cost.
- **How to Check**: Every CAD rule is at or above the fab's production limits in imaging, etching, layer alignment, via formation and plating.

| Category | Meaning | HDI fabs that can make it |
| :--- | :--- | :--- |
| A | Relaxed tolerances, highest yield, lowest cost | 100 percent |
| B | The conventional HDI process | 75 percent, in production |
| C | For packages, chip-on-board, flip-chip interposers and modules. Often smaller panels, limited volume | about 20 percent |

<!-- rule: HDI-10 -->
### Microvia, Pad and Hole Sizes by Category
- **Action**: Use category sizes. Maximize routable microvia size except for unfilled vias in solder pads.
- **Limit / Target** (standard value, IPC-2226 as shown for a Type III board; confirm against the current revision and with your fab): See the table, in µm (mil).
- **Conditions**: Nominal ring = (pad − local opening before plating) / 2. Subtract top opening at capture, bottom at target, drill for through holes (table holes finished). Allow for laser position, cure, humidity and imaging errors.
- **Exceptions / Trade-offs**:
  - Large unfilled microvias in solder pads gave more solder voids. Keep them small and one layer deep, or copper-filled: [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md).
  - A through-hole drill is about finished + 3 mil (0.08 mm). Rings are then 5.5, 4.5 and 3.5 mil (0.14, 0.11, 0.09 mm) in Categories A, B and C, below those for ordinary boards in [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).
  - The ambiguous "microvia diameter" at capture is interpreted as pad diameter. Category A 300 µm solder copper cannot contain a 350 µm capture pad. Confirm combined land and mask geometry with fab and assembler or move the via.
  - The top of the Category C hole range leaves no ring in a 250 µm pad. Enlarge the pad for such holes.
  - The smallest microvias tested, 50 µm (2 mil), failed first in severe thermal cycling: [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md).
  - IPC-2315 also lists an "exotic" fab level: 35 µm (about 1.4 mil) microvias, 150 µm (6 mil) pads. Ask first.
  - Other category limits: aspect ratio, hole plating and antipad in [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md); surface copper to unplated hole in [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md); least dielectric, core and board thickness in [hdi-build-up-materials-and-via-formation.md](./hdi-build-up-materials-and-via-formation.md).
  - "Microvia" means 150 µm (6 mil) or less to IPC, but any blind via to one source. State diameter and layers.
- **How to Check**: Compare pads with category sizes and rings with fab limits at largest openings. Missing top diameter leaves capture unverified. Check depth against bottom diameter per VIA-20.

| Feature | Category A | Category B | Category C |
| :--- | :--- | :--- | :--- |
| Microvia hole at the target pad | 125 to 200 (5 to 8) | 100 to 200 (4 to 8) | 75 to 250 (3 to 10) |
| Microvia capture pad | 350 (14) | 300 (12) | 250 (10) |
| Microvia target pad | 350 (14) | 300 (12) | 250 (10) |
| Width of a surface-mount pad with a via in it | 300 (12) | 250 (10) | 250 (10) |
| Smallest plated through hole, finished | 250 (10) | 200 (8) | 150 (6) |
| Smallest surface pad of a through hole | finished + 350 (14) | finished + 300 (12) | finished + 250 (10) |
| The same pad at the smallest hole | 600 (24) | 500 (20) | 400 (16) |
| Smallest unplated hole | 350 (14) | 300 (12) | 300 (12) |

<!-- rule: HDI-11 -->
### HDI Trace Width and Spacing by Category
- **Action**: Set width and spacing by layer and category. Use agreed dimensions before rounding (HDI-15).
- **Limit / Target** (standard value, IPC-2226 as shown for a Type III board; confirm against the current revision and with your fab): See the table, in µm/mil.
- **Conditions**: The source states no copper weight: ask for limits at your finished thickness, and for the missing inner trace-to-trace spacing. Ordinary boards: [dfm-and-fabrication.md](./dfm-and-fabrication.md). Typical trace and space / via diameter by market in 2013: chip package substrates 10/25 µm (0.4/1 mil), phones 50/100 µm (2/4 mil), computers (not laptops) and telecom 100/125 µm (4/5 mil).
- **Exceptions / Trade-offs**: These are manufacturing limits and carry no voltage. Where the voltage or an isolation barrier asks for more, that spacing wins: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md). Use them for escapes and slow nets; long parallel runs and sensitive nets need more: [crosstalk-differential-and-routing.md](./crosstalk-differential-and-routing.md). Width also depends on impedance ([impedance-control.md](./impedance-control.md)) and current ([trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md)).
- **How to Check**: DRC with separate values for outer, landing and other inner layers. None is below the column of the category you ordered.

| Feature | Category A | Category B | Category C |
| :--- | :--- | :--- | :--- |
| Trace width, outer layer | 125/5 | 100/4 | 87/3.5 |
| Trace spacing, outer layer | 125/5 | 100/4 | 87/3.5 |
| Trace width, layer with microvia target pads | 125/5 | 100/4 | 75/3 |
| Trace width, other inner layers | 125/5 | 75/3 | 75/3 |
| Trace to target pad, inner layer | 125/5 | 100/4 | 75/3 |
| Pad to pad, inner layer | 125/5 | 75/3 | 75/3 |

<!-- rule: HDI-12 -->
### Vias That Reach the Third Layer
- **Action**: To connect L1 with L3, use two staggered microvias, or a laser-drilled skip or stepped via if the fab offers it. Put a solid stop pad on the layer where the laser must end. Do not plan skip or stepped vias as photo or plasma vias: those connect only neighboring layers.
- **Limit / Target** (typical value): A blind via from L1 to L3 is about 250 µm (10 mil) in diameter, so that it plates reliably.
- **Conditions**: The full depth counts for the aspect ratio: [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).
- **Exceptions / Trade-offs**:
  - With a buried via in the core, skip vias reach nearly the density of two staggered layers without one, for 5 to 9 percent less (columns D and E of HDI-03). Staggered layers with a buried via (column F) reach more.
  - Avoid L1-to-L3 vias in solder pads: they gave far more solder voids than vias one layer deep: [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md).
  - In aramid laminate, stepped vias can join up to four layers per side without sequential lamination. Ask if it is still offered.
- **How to Check**: Check L2 and L3 at each such via against the table. The fab has confirmed via type and aspect ratio.

| Via | Middle layer (L2) | Landing layer (L3) |
| :--- | :--- | :--- |
| Skip via, no contact to L2 | Opening in the copper around the via | Solid pad |
| Stepped (telescope) via, larger on top, smaller below | Ring-shaped pad: the beam passes its opening, the via also lands on L2 | Solid pad |
| Single hole through L2 copper | Copper around the hole, joined to its wall | Solid pad |

<!-- rule: HDI-13 -->
### Free Zone Below Drilled Blind Vias
- **Action**: Below every blind via drilled mechanically to a controlled depth, keep the layers free of conductors within reach of the drill, tip included. Get the free depth from the fab and make the dielectric there thick enough.
- **Limit / Target** (physical limit): Length of the drill tip = r / tan(α), with r the drill radius and α half the point angle. That is 0.30 × drill diameter for a 118° point, 0.23 for 130° and 0.065 for 165°.
- **Conditions**: The dielectric there absorbs the tolerances of depth and board thickness. Plating the hole: [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).
- **Exceptions / Trade-offs**:
  - Laser blind vias need no extra dielectric below the target pad, because copper reflects most of the CO₂ laser light. Target pad and copper thickness: [hdi-build-up-materials-and-via-formation.md](./hdi-build-up-materials-and-via-formation.md).
  - Depth tolerance depends on the machine's reference. Electrical contact with the board surface keeps it very small to that surface.
- **How to Check**: Ask the fab for the depth tolerance and its reference. Free depth below the target layer ≥ tip length + tolerance. A 0.30 mm (12 mil) drill with a 130° point has a 0.07 mm (2.8 mil) tip. No copper lies under the hole inside that depth.

<!-- rule: HDI-14 -->
### Fanout Method by Ball Pitch
- **Action**: Choose the BGA fanout from the ball pitch with the table, then prove it with HDI-15. If the pads leave no room for a dog-bone, use blind via-in-pad.
- **Limit / Target** (rule of thumb): See the table.
- **Conditions**: High pin count or a fully populated array can need microvias at a larger pitch too.
- **Exceptions / Trade-offs**:
  - The sources disagree: one requires blind vias below 1 mm, others recommend blind via-in-pad below 0.8 mm. By HDI-15, 25 mil via pads fit down to about 1 mm, small Category B or C pads also at 0.8 mm. Default: blind vias below 1 mm.
  - Plan for solder voids in via-in-pad. Filling and capping: [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md).
  - Below 0.8 mm, balls of the same power or ground net can share one copper area. That changes the pad definition: [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md).
  - In lead-free soldering, through-hole vias at 0.8 mm pitch are considerably more prone to delamination than at 1 mm or more. Below 1 mm, above all on thick boards, use a laminate tested at that pitch: [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md). At 0.8 mm the walls are also closer than the default distance against conductive filaments in long-life products: [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md).
  - Very small drilled holes on a 0.5 mm (20 mil) grid can craze the laminate and let filaments grow in humid use. Laser microvias are not meant: [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md).
- **How to Check**: List each array package with pitch and fanout method. A trial fanout of the densest connects every used ball on the planned layers. Lead-free boards with through-hole vias below 1 mm pitch have laminate test data for it.

| Pitch | Fanout |
| :--- | :--- |
| 1 mm (39 mil) and larger | Through-hole vias in dog-bones, where the layer count, HDI-15 and the plane web (HDI-17) allow. At exactly 1 mm a 13 mil drill with the default antipad leaves no web in 1 oz planes: agree a smaller pad stack with the fab, or use blind vias |
| Below 1 mm (39 mil), down to 0.8 mm (31 mil) | Blind microvias, as dog-bones or in the pad. Through-hole vias only if HDI-15, the plane web (HDI-17) and the laminate allow |
| Below 0.8 mm (31 mil) | Blind via-in-pad: the most efficient routing |
| About 0.4 mm (16 mil) with parts on both sides | Build-up board with laser vias down to 0.1 mm (4 mil) |
| Bare chips at 0.254 mm (10 mil) and less | Microvias only |

<!-- rule: HDI-15 -->
### Room Between Balls and Vias
- **Action**: Check each BGA for dog-bone fit and traces per channel.
- **Limit / Target** (physical limit): Maximum ball pad diameter = √2 × P − D − 2 × S. For n ≥ 1 traces require nW + 2G + (n−1)H ≤ P − D. P = pitch, D = via pad diameter, S = outer gap, W = width, G = pad-to-trace gap, H = intertrace gap.
- **Conditions**: Center vias between four balls at ball pitch. Table uses listed mil pads and mil rules (HDI-11 for categories), assuming H = G (inner trace to target pad). Use target-layer widths for microvias, other inner widths for through holes. Verify H with fab.
- **Exceptions / Trade-offs**:
  - No impedance or crosstalk margin. At 1 mm pitch with 25 mil pads, one trace allows equal width and gaps of (1 mm − 25 mil) / 3 ≈ 4.79 mil (0.12 mm). Via-in-pad removes dog-bone limits. Omitting vias frees channels.
  - Two traces between pins at 1 mm BGA pitch failed to scale from prototype to volume ([dfm-and-fabrication.md](./dfm-and-fabrication.md)). The via type was unspecified. At ≤1 mm default to at most one trace between through-hole vias unless the fab shows volume examples.
  - B and C through holes need thin boards. At 6:1 a finished 8 mil hole (11 mil drill) allows 66 mil (1.68 mm), a finished 6 mil hole (9 mil drill) 54 mil (1.37 mm). Increase pads on thick boards: [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).
- **How to Check**: Recalculate before rounding with actual rules. Check ball pad fit and sum channel capacities over layers against escapes within the production limit. Category B microvia at 1 mm: 12 mil pad and 4 mil rules fit two. A 300 µm pad and 100 µm rules fit three exactly. At 0.4 mm the metric gap just meets 100 µm. The 12 mil pad leaves 95.2 µm, below 4 mil.

Cells: trace count / ball pad diameter limit in mm (rounded down). "-" means via or outer pad spacing fails.

| Via, rules, pad in mil | 1.0 mm | 0.8 mm | 0.65 mm | 0.5 mm | 0.4 mm |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Through-hole, 6/6 mil rules, 25 | 0/0.47 | 0/0.19 | - | - | - |
| Through-hole, Category A, 24 | 1/0.55 | 0/0.26 | - | - | - |
| Through-hole, Category B, 20 | 2/0.70 | 1/0.42 | 0/0.20 | - | - |
| Through-hole, Category C, 16 | 3/0.83 | 2/0.54 | 1/0.33 | 0/0.12 | - |
| Microvia, Category A, 14 | 2/0.80 | 1/0.52 | 0/0.30 | 0/0.09 | - |
| Microvia, Category B, 12 | 2/0.90 | 1/0.62 | 1/0.41 | 0/0.19 | - |
| Microvia, Category C, 10 | 4/0.98 | 3/0.69 | 2/0.48 | 1/0.27 | 0/0.13 |

<!-- rule: HDI-16 -->
### Power and Ground Balls of a Fine-Pitch BGA
- **Action**: Where blind vias cannot reach the power plane, take the power balls on layer 1 to through-hole vias in open areas of the footprint or just outside the array, with traces as short as possible. Connect the other balls to layer 2 with blind vias in the pads.
- **Limit / Target** (example): Shown for a memory with 25 mil (0.64 mm) pitch.
- **Conditions**: Power planes usually lie deeper than layer 2, where a blind via can hardly reach.
- **Exceptions / Trade-offs**: The added traces raise SSN (Vcc and ground bounce): [critical-length-reflections-and-noise.md](./critical-length-reflections-and-noise.md). Via spans that reach the plane (HDI-07) avoid the detour. Vias per supply pin: [decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md).
- **How to Check**: On layer 1, no power trace runs past a free via site. The PDN estimate contains the trace inductance.

<!-- rule: HDI-17 -->
### Open Corridors for Planes Under a BGA
- **Action**: Arrange the fanout vias in four groups, so that a via-free corridor in the shape of an X or a + leads the planes to the center of the BGA. Check the plane copper left between the vias too.
- **Exceptions / Trade-offs**: With through-hole vias at fine pitch the antipads merge. Category A and B antipads at the smallest hole are 38 and 32 mil (0.97 and 0.81 mm) in diameter. At 0.8 mm (31.5 mil) pitch no plane copper is left between the vias, at 1 mm about 1 and 7 mil (0.03 and 0.19 mm). A web below the fab's minimum for the copper weight counts as none: [dfm-and-fabrication.md](./dfm-and-fabrication.md). These antipads state no voltage: check gap and web by VIA-22 and VIA-23 in [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md). Blind vias leave the deeper planes whole.
- **How to Check**: View each plane alone with antipads shown. A continuous copper path, nowhere below the fab's web minimum, leads from outside to the center balls, and signal vias of neighboring balls do not form a slot.

<!-- rule: HDI-18 -->
### Via and Layer Budget of a BGA
- **Action**: On a board with through-hole vias, plan one via for each connected ball, and more wiring layers than for a leaded fine-pitch part with the same pin count. Before you accept a finer pitch, compare the layer count of both packages (HDI-15).
- **Conditions**: Each through-hole via blocks every layer. Finer pitch leaves fewer traces per channel, and extra layers raise the price and can sharply reduce the number of able fabs.
- **Exceptions / Trade-offs**:
  - Terminating a parallel-terminated bus before the BGA can halve the wiring under it, with a limit on the stub: [transmission-lines-and-terminations.md](./transmission-lines-and-terminations.md).
  - Solder joints of finer pitch parts also last less long: [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md).
  - Grids and fanout order: [layout-setup-and-routing-strategy.md](./layout-setup-and-routing-strategy.md).
- **How to Check**: Count connected balls and free via sites under and around the part. Fan it out before you fix the layer count.

<!-- rule: HDI-19 -->
### Order of Steps to Gain Routing Room
- **Action**: If the outline is free, price a larger board first. Raise the routing density in this order: (1) smaller via pads and holes, (2) narrower traces and spaces, both only down to sizes the fab makes at high yield, (3) more signal layers, as long as free via sites remain, (4) blind or buried vias. Above about eight layers, compare step 3 with an HDI board first (HDI-03).
- **Limit / Target** (example): In one design, cutting pads from 55 to 25 mil (1.40 to 0.64 mm) doubled the wiring density. A finer trace pitch can gain less.
- **Conditions**: Pads around through holes are the widest obstacles in a channel. Densities per layer: [layout-setup-and-routing-strategy.md](./layout-setup-and-routing-strategy.md).
- **Exceptions / Trade-offs**: Compare the price of finer lines, small holes and more layers: [fabrication-cost-and-yield.md](./fabrication-cost-and-yield.md). Trace limits of ordinary boards: [dfm-and-fabrication.md](./dfm-and-fabrication.md). The source ranks step 4 last for its cost, but newer price data show HDI below boards with many layers. When parts on opposite sides block each other's vias, go to blind vias at once, in a dog-bone or in the pad.
- **How to Check**: The layout notes show why each earlier step was not enough or cost more. No size is below the fab's high-yield limit. Step 4: show the missing via sites or blocked channels.

| Step | What it asks of the material |
| :--- | :--- |
| Narrower traces | Very low profile foil, which adheres less |
| More layers | Tight thickness control, registration, thermal reliability |
| Smaller vias and pads | Stable laminate that withstands heat at small via distances |

<!-- rule: HDI-20 -->
### When Embedding Parts Pays Off
- **Action**: Consider parts inside the board only when surface area, density or electrical performance is the limit. Compare the cost of the whole product, not of the bare board.
- **Conditions**: Embedded parts free the surface, shorten paths and allow a smaller board or more boards per panel.
- **Exceptions / Trade-offs**:
  - The sources disagree on cost. An older one says buried resistors always cost more than chips, so only lack of space justifies them; a newer one, that a shorter parts list often offsets the board price. Default: extra cost until a quote shows otherwise.
  - Formed parts take more area than chips, growing with the value. Values far apart may need more layers.
  - Thin core as a plane pair: [power-integrity-and-pdn.md](./power-integrity-and-pdn.md).
- **How to Check**: The decision names the limit that surface parts cannot meet, and compares quotes for board, parts and assembly with and without embedding.

<!-- rule: HDI-21 -->
### Drawbacks to Accept Before Embedding
- **Action**: Before embedding, check each point below and agree on it with fab, material supplier, assembler and test.
- **Conditions**: Reference standard: IPC-7092. Confirm the current revision.
- **Exceptions / Trade-offs**:
  - No rework is possible inside the board.
  - Tolerances are harder to meet, and trimming is slow and expensive.
  - Not all values exist. Makers of sheet resistor material offer one decade. Above about 100 nF/cm² (650 nF/in²), capacitance is not available commercially, although one emerging process is listed higher (HDI-28).
  - The designer must size each formed part, and prototypes can be costly.
  - Test tools for embedded parts are lacking. Electrical test can break down the thin dielectric of an embedded capacitor, and charging it slows the test. Get the allowed test voltage from the material supplier. Bare-board test: [dft-and-bringup.md](./dft-and-bringup.md).
- **How to Check**: A list with one line per embedded part: value, needed tolerance, and the tolerance the fab guarantees. The fabrication notes name the nets with embedded capacitors and the highest allowed test voltage.

<!-- rule: HDI-22 -->
### Formed or Placed Parts
- **Action**: Form the parts whose value is not critical. Use placed chips where the value must be held closely. Never put formed and placed parts on the same layer, and cover formed parts with a protective layer before chips are mounted.
- **Conditions**: Protection: a polymer coating, or a laminated layer of glass-reinforced clad or resin-coated foil. In an IPC-7092 example, chips sit above the covered core in prepreg with cut-outs.
- **Exceptions / Trade-offs**: Few board shops have the steps for placed parts: solder or conductive paste, placement, and reflow or cure between laminations. One example needs two laminations and two microvia cycles before the build-up starts.
- **How to Check**: Each embedded part is marked formed or placed, with its layer. No layer has both. The fab has confirmed the process steps before layout. The parts list is split by layer: [fab-assembly-release-and-reviews.md](./fab-assembly-release-and-reviews.md).

| | Formed | Placed |
| :--- | :--- | :--- |
| Cost | Per layer: one costs about as much as a full layer | Per part |
| Size | Grows with the value | Same body for many values |
| Value | One sheet value per layer for foil or plated material; drifts with aging, temperature and moisture | Wide choice, stable |
| Effect on the fab | Very little | Extra processes, few shops |

<!-- rule: HDI-23 -->
### Cost of a Formed Resistor Layer
- **Action**: Compare incremental cost per formed resistor with a mounted chip. Use the layer for all suitable similar-value resistors.
- **Limit / Target** (example, undated and old): Turning a power layer into a buried resistor layer added up to 200 USD per panel.
- **Conditions**: Thousands of resistors on one layer cost no more than one if they share all process steps. Include extra print and cure cycles in quotes (HDI-25).
- **How to Check**: Price both options per good board, counting yield once ([fabrication-cost-and-yield.md](./fabrication-cost-and-yield.md), CST-08). Unknown quote basis leaves cost unverified. Divide the board price increase by resistors moved per board. Check for savings or document the space constraint.

<!-- rule: HDI-24 -->
### Value of a Formed Resistor
- **Action**: Set the value by the number of squares between the copper terminations. Fold the resistor into a serpentine for higher values.
- **Limit / Target** (physical limit): R = Rs × (n + 0.56 × k). Rs = sheet resistance in Ω per square, n = straight squares (length / width), k = corner squares at right-angle bends.
- **Conditions**: Exclude copper overlap. Mark one full width-by-width square per bend. Measure straight runs between facing square edges or from a termination edge to the first square. Square size is immaterial.
- **Exceptions / Trade-offs**: First fix length and width from space, current, power, tolerance and frequency, then choose the material that gives the value. Ask the material supplier for current and power limits.
- **How to Check**: Calculation for each resistor. At 100 Ω per square: 3 squares long = 300 Ω, 1 long and 2 wide = 50 Ω, 1 long and 5 wide = 20 Ω. Example: five straight runs each 2 widths long between or outside four corners give (10 + 4 × 0.56) × 100 = 1224 Ω.

<!-- rule: HDI-25 -->
### Resistor Material and Sheet Value
- **Action**: Pick the resistor technology with the fab from the range you need. Group resistors of similar value on one layer. For printed resistors use as few pastes as possible.
- **Limit / Target** (fab capability; confirm with the material supplier): See the table.
- **Conditions**: Foil and plated material give one sheet value per layer. Printed polymer pastes can put several on one layer, with a print and cure cycle for each.
- **Exceptions / Trade-offs**: Paste values are usually 10 to 15 times apart, and the shape gives the values between: 100, 1000 and perhaps 50,000 Ω per square cover 10 Ω to 100 kΩ. The table does not say whether it means finished or sheet resistance.
- **How to Check**: For each resistor, value / sheet value gives effective squares including weighted bends (HDI-24), and the shape fits its space. If not, change the sheet value or use the surface.

| Process | Material | Range |
| :--- | :--- | :--- |
| Etched from resistor foil | NiCr or NiP thin film | 10 Ω to 1 kΩ |
| Etched from resistor foil | Pt thin film | 100 Ω to 10 kΩ |
| Screen or stencil print | Polymer or ceramic thick film | 10 Ω to 1 MΩ |
| Plating | Selective, additive | 10 Ω to 1 kΩ |
| Inkjet | Selective, additive | 10 Ω to 10 kΩ |
| Photoimaged | Filled photopolymer | 10 Ω to 10 kΩ |

<!-- rule: HDI-26 -->
### Footprint of a Formed Resistor
- **Action**: Draw the resistor and its copper terminations as one footprint with the supplier's dimensions. Define every listed item. Make the terminations and the resistor shape (print or window) flashed pads or custom apertures, not drawn lines.
- **Conditions**: Printed (additive) material must overlap both terminations, drawn wider than the print. For etched foil (subtractive) they are as wide as the line, with the resistor window wider on both sides. Alignment and overlap are critical. Scale the artwork for material and process.
- **Exceptions / Trade-offs**: Print width and resistor width differ in one drawing: ask the supplier which counts for HDI-24. A resistor can also be a ring around a plated hole on an inner layer, or a plug between an outer pad and inner copper.
- **How to Check**: Compare each item with the supplier's design guide. In the CAM output, each termination and resistor shape is a single flash.

Items to define: resistor length and width, smallest and largest; termination size along and across the current (drawings call either one "termination width"); overlap of material on the termination (additive) or of the window beyond each side of the line (subtractive); termination extension beyond the resistor edge (additive); line width; distance from resistor to drilled holes and other copper; encapsulated zone (ceramic thick film).

<!-- rule: HDI-27 -->
### Tolerance and Trimming of Formed Resistors
- **Action**: Use formed resistors untrimmed only where the circuit accepts the fab's untrimmed tolerance. For a closer value, order laser trimming or place a chip. For trimmed resistors, design the untrimmed value below the target, with access for probes and laser.
- **Limit / Target** (fab capability): Small elements, such as those inside an antipad on a 50 mil (1.27 mm) hole pitch, come close to ±20 percent. Placed 0201 and 01005 chip resistors have 5 percent (thick film) or 0.5 percent (thin film).
- **Conditions**: A laser cut can only raise the resistance, with an L-shaped cut to about 1.9 times the start value in one chart. A probe card measures many resistors at once, a flying probe one.
- **Exceptions / Trade-offs**: Trimming is slow and expensive, yet one source calls it a necessary step. The ±20 percent is given only for small elements: ask for the tolerance of larger and of trimmed ones.
- **How to Check**: The parts list says "trim" or "no trim" for each formed resistor. The circuit calculation holds at the untrimmed tolerance for every "no trim" part.

<!-- rule: HDI-28 -->
### Area of a Formed Capacitor
- **Action**: Calculate plate area from the technology's capacitance density. Use formed capacitors mainly for low-picofarad timing, filtering and decoupling.
- **Limit / Target** (physical limit): C = 0.00885 × Dk × A / t (C in pF, A = plate area in mm², t = dielectric thickness in mm). Per area: 885 × Dk / t in pF/cm² (t in µm).
- **Conditions**: About 1 pF to a few µF, by technology and area.
- **Exceptions / Trade-offs**:
  - Formula versus table in nF/cm²: ceramic film 53 versus 93, filled photopolymer 1.77 versus 1.5. Planning default for minimum capacitance: lowest comparable estimate across formula and normalized columns. Require supplier density for actual material, thickness and frequency to resolve discrepancies. Otherwise leave sufficiency unverified.
  - On a ceramic film capacitor, dielectric and ceramic conductor extend beyond the copper plate. Define all three, plus via, via pad, antipad through the plate, via-to-ceramic spacing and line width.
  - No voltage ratings are given: get working and bare-board test voltages from the material supplier (HDI-21, HDI-29). Safety insulation and V/mil limits: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md) (CLR-10, CLR-24). Continuous DC bias across thin glass-reinforced dielectrics in heat and humidity risks layer-to-layer CAF: [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md) (CAF-06).
- **How to Check**: Area = C / density. For 100 pF at a supplier-confirmed 700 pF/cm² (≈4500 pF/in²), round 100/700 up to 0.143 cm². A 3.8 mm (0.15 in) square gives about 101 pF. Verify supplier working and test voltages cover the design.

| Technology | Dk | Thickness, µm (mil) | Capacitance per cm² (× 6.45 per in²) |
| :--- | :--- | :--- | :--- |
| FR-4 laminate | 4.5 | 50 (2.0) / 25 (1.0) | 78 / 156 pF |
| Polyimide laminate, unfilled | 3.5 | 25 (1.0) | 122 pF |
| Proprietary filled laminate | 4.2 | 24 (0.9) / 12 (0.5) | 140 / 310 pF |
| Polyimide laminate, filled | 11 | 14 (0.6) | 700 pF |
| Epoxy laminate, filled | 15 | 16 (0.6) | 850 pF |
| Photopolymer, filled | 22 | 11 (0.4) | 1.5 nF |
| Ceramic thick film, printed | 1500 | 25 (1.0) | 93 nF as printed |
| Sol-gel film, emerging | 150 | 0.5 (0.02) | 150 to 300 nF |

<!-- rule: HDI-29 -->
### Embedded Capacitance Laminates
- **Action**: Choose material by capacitance per area, Dk and Df at operating frequencies, and required fab process, then verify board area gives enough total capacitance.
- **Limit / Target** (material data, undated; confirm with supplier): See table. Columns differ by up to about 4 percent. Convert nF/in² × 1000 / 6.4516 to pF/cm² and apply HDI-28.
- **Conditions**: RCF = resin-coated foil. S here = sequential lamination needed. B = both sides etch like an ordinary core. Required plane capacitance: [power-integrity-and-pdn.md](./power-integrity-and-pdn.md).
- **Exceptions / Trade-offs**:
  - Thin or filled dielectrics need special handling and cost more, but down to 8 µm (0.3 mil) give 6 to 20 times the capacitance of 100 µm (4 mil) glass epoxy.
  - Dk by type: glass epoxy about 4, filled glass-free epoxy or polyimide 10 to 20, ceramic films 100 to 2000.
  - A single thin prepreg ply between planes at different voltages is higher risk; prefer a core (LPC-15). Buried-capacitance cores with double-treated foil (IPC-4101 letter Z) do not suit blind or buried via plating without written fab agreement (LPC-25), and very thin cores must not use standard-profile foil (LPC-24): [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md).
  - No voltage rating is given. Ply count, perpendicular electric strength (V/mil) and in-plane dielectric breakdown (kV) cannot establish working voltage. Get working and test voltages from the supplier, and safety insulation from [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md) (CLR-10, CLR-24). Continuous DC bias across thin glass-reinforced cores or prepregs in heat and humidity can grow layer-to-layer CAF: [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md) (CAF-06).
  - For formed resistors too, ask for capacitance laminate with resistor foil as one electrode.
- **How to Check**: Usable plane area (excluding holes and antipads) × confirmed density ≥ required value. Supplier's allowed voltage covers largest plane-to-plane voltage. Fab confirms stock, process, no standard-profile foil on very thin cores, and written agreement if letter Z foil meets blind or buried vias.

| Form | Thickness, mil (µm) | nF/in² | pF/cm² | Dk at 1 MHz / 1 GHz | Df at 1 MHz / 1 GHz | Process | Product in the source |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Core | 0.24 (6) | 19.7 | 3183 | 21/18 | 0.025/0.08 | S | 3M C2006 |
| Core | 0.63 (16) | 10.7 | 1705 | 30/26 | 0.019/0.035 | S | FaradFlex BC16T |
| Core | 0.47 (12) | 10.0 | 1592 | 21/18 | 0.025/0.08 | S | 3M C1012 |
| Core | 0.31 (8) | 7.49 | 1194 | 10.5/10 | 0.016/0.021 | B | FaradFlex BC8TM |
| Core | 0.55 (14) | 6.13 | 977 | 15/13 | 0.025/0.08 | S | 3M C0614 |
| Core | 0.47 (12) | 4.59 | 698 | 9.6/8.5 | 0.019/0.021 | B | FaradFlex BC12TM |
| Core | 0.31 (8) | 3.19 | 508 | 4.4/3.48 | 0.015/0.016 | B | FaradFlex BC8M |
| Core | 0.47 (12) | 2.10 | 335 | 4.4/3.5 | 0.015/0.02 | B | FaradFlex BC12M |
| Core | 0.48 (12) | 1.64 | 261 | 3.5/3.5 | 0.005/0.0054 | B | InterraHK HK4 |
| Core | 0.63 (16) | 1.57 | 250 | 4.4/3.5 | 0.015/0.02 | B | FaradFlex BC16M |
| Core | 0.71 (18) | 1.11 | 177 | 3.5/3.5 | 0.005/0.0054 | B | InterraHK HK4 |
| Core | 0.94 (24) | 1.05 | 168 | 4.4/3.48 | 0.016/0.021 | B | FaradFlex BC24M |
| Core | 0.98 (25) | 0.913 | 146 | 4.0/3.8 | 0.02/0.022 | B | Sanmina BC-1000 |
| Core | 1.00 (25) | 0.787 | 125 | 3.5/3.5 | 0.005/0.0054 | B | InterraHK HK4 |
| Core | 2.00 (51) | 0.494 | 79 | 4.4/4 | 0.02/0.022 | B | Sanmina BC-2000 |
| Core | 3.00 (76) | 0.307 | 49 | 4.1/3.94 | 0.012/0.014 | B | Any standard laminate |
| Film | 1.97 (50) | 3.65 | 582 | 32/- | 0.007/- | S | NipFlex |
| RCF | 0.79 (20) | 12.8 | 2046 | 45/43 | 0.021/0.023 | S | FaradFlex MC45TR |
| RCF | 1.97 (50) | 5.14 | 819 | 45/43 | 0.021/0.023 | S | Oak-Mitsui MCF-HD-45 |
| RCF | 1.0 (25) | 0.899 | 143 | 4.0/3.8 | 0.019/0.021 | S | Oak-Mitsui MHCG100G |
| RCF | 1.6 (41) | 0.534 | 85 | 3.8/3.3 | 0.015/0.018 | S | Oak-Mitsui MR500/100 (LM) |
| Prepreg | 1.10 to 1.30 (28 to 33) | 0.675 to 0.877 | 108 to 140 | 3.9 to 4.3/3.4 to 3.6 | 0.009 to 0.02/0.0093 to 0.022 | S | 106, 1037, 1067 LD |
| Prepreg | 1.70 to 1.77 (43 to 45) | 0.533 to 0.568 | 85 to 91 | 4.2 to 4.3/3.5 to 3.6 | 0.02/0.022 to 0.025 | S | 1078, 1080, 1086 LD |
| Prepreg | 2.00 (51) | 0.427 | 68 | 3.8/3.72 | 0.012/0.0156 | S | 106 |
| Prepreg | 2.50 (64) | 0.351 | 56 | 3.9/3.87 | 0.012/0.0152 | S | 1080 |

<!-- rule: HDI-30 -->
### Formed Spiral Inductors
- **Action**: Form only low inductances in the board copper. Calculate each spiral with inductor design software or a field solver.
- **Limit / Target** (fab capability): One layer: up to about 10 nH. Spirals on several layers: up to 30 nH. With ferromagnetic material in or beside the spiral: possibly up to the 100 nH range.
- **Conditions**: The value follows from line width, spacing, number of turns, shape and conductor length. The inner end of a one-layer spiral needs a crossing connection on another layer.
- **Exceptions / Trade-offs**: Spirals need careful imaging and etching to a close tolerance.
- **How to Check**: Simulate at nominal width and both ends of the fab's etch tolerance: the circuit works at all three. Any value above 30 nH is a surface part, or the fab has shown samples.

<!-- rule: HDI-31 -->
### Chip Sizes for Placing Inside the Board
- **Action**: Choose chips by body thickness first, then by value. Give the fab the thickness including its tolerance, so that the dielectric and its cut-out fit.
- **Limit / Target** (standard value; confirm with the part data sheet): See the table.
- **Conditions**: Choice of dielectric, working voltage and value is limited for small capacitors. The source prints tolerances with a plus sign only; they may mean ±.
- **Exceptions / Trade-offs**: Thinner parts may exist for the embedding market.
- **How to Check**: The parts list gives length, width, greatest thickness, tolerance and working voltage for each placed part. Each cut-out is at least as deep as the thickest part of its layer.

| Part | Size, mm | Thickness, mm (mil) | Values |
| :--- | :--- | :--- | :--- |
| Resistor 01005 | 0.40 × 0.20, +0.02 | 0.13 (5.1), +0.02 | All standard |
| Resistor 0201 | 0.60 × 0.30, +0.03 | 0.23 (9.1), +0.03 | All standard |
| Capacitor 01005 | - | 0.20 (7.9) | C0G 5 to 100 pF; X7R 68 to 470 pF |
| Capacitor 0201 | - | 0.30 (11.8) | C0G 5 to 100 pF; X7R 68 to 10,000 pF |
| Thin capacitor family | - | 0.15 (5.9) | May be limited |
| Silicon capacitor (MIS), for DC blocks with wire bonds, VHF to millimeter wave | 0.23 × 0.30 at 0.8 pF to 1.5 × 1.70 at 1000 pF | 0.13 (5.1) | 0.8 to 1000 pF |

Terminal lengths of the resistors on their two faces: 01005 0.10 +0.03 mm (4 mil) on both; 0201 0.10 +0.05 mm (4 mil) and 0.15 +0.06 mm (6 mil).

<!-- rule: HDI-32 -->
### Embedded Chips and Dies
- **Action**: Give an embedded die a cavity as deep as the die plus its bonds or bumps, and define its filling. Match the part's contact metal to the connection. For heat, mount the die face up on a solid copper plane.
- **Conditions**: The plane spreads the heat: [thermal-management.md](./thermal-management.md).
- **Exceptions / Trade-offs**: Few fabs offer the process (HDI-22), and a failed die cannot be replaced (HDI-21). Ask the fab for the cavity clearances.
- **How to Check**: The stackup drawing shows cavity depth ≥ die thickness + bond or bump height. The data sheet of the part confirms the contact metal. The copper plane under a face-up die is solid, without vias of other nets.

| Connection | Cavity and filling | Contact metal |
| :--- | :--- | :--- |
| Face up, wire or ribbon bonds | Covers die and bond height; epoxy, or resin that flows from the prepreg | Not given in the sources |
| Face up, plated microvias onto the die | The board resin encloses the die in lamination | Copper alloy pads on the die; chip passives need copper-plated terminals |
| Flip chip, face down | Polymer underfill before lamination | Solderable copper pads with bumps; solder that suits the pads and the finish of the core |

## Common Pitfalls, Myths & Trade-offs

<!-- rule: HDI-33 -->
### Myth: A Blind Via Fanout That Works for Memory Works for Any BGA
- **Action**: Before you choose blind vias alone, prove that all signals of the part can be wired on layers 1 and 2, or n and n−1. If not, plan more microvia layers or core vias.
- **Conditions**: One microvia layer suits parts with few pins and all connections flowing in one direction, like a bus, but not processors, FPGAs and other parts with high pin count.
- **Exceptions / Trade-offs**: Core vias or more build-up layers (HDI-06) reach deeper, at higher cost.
- **How to Check**: Trial route on two layers only. Every signal leaves the array, or a via span takes the rest deeper.

<!-- rule: HDI-34 -->
### Myth: More Layers Always Finish the Routing
- **Action**: When a board with many layers has no free via sites left, do not add signal layers. Move the routing vias into buried vias or microvias.
- **Conditions**: A through-hole via blocks its site on every layer, a buried via between two neighboring signal layers only on those.
- **Exceptions / Trade-offs**: If via sites are still free, another layer can help (HDI-19). If the outline is free, price a larger board too, in most cases cheaper than more layers: [fabrication-cost-and-yield.md](./fabrication-cost-and-yield.md). Buried vias need the signal pair on one core and add cost: [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).
- **How to Check**: Overlay all layers in the area that fails and count the free via sites. With none left, more layers will not help.

<!-- rule: HDI-35 -->
### Buried Resistors Only for Parallel Termination
- **Action**: Bury termination resistors in the Vtt plane only for parallel terminations, never for series ones, and only when the surface has no room for chips.
- **Conditions**: A parallel terminator joins a component pin to the Vtt plane, so it can sit in the antipad of the pin. A series resistor has a net at both ends.
- **Exceptions / Trade-offs**: The tolerance of such small elements is poor (HDI-27). Values: [transmission-lines-and-terminations.md](./transmission-lines-and-terminations.md).
- **How to Check**: Each buried terminator has one end on Vtt. The termination still works at both ends of the fab's resistor tolerance.

## Related Topics

- [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md): via pads (VIA-12), aspect ratio, antipad.
- [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md): via-in-pad.
- [hdi-build-up-materials-and-via-formation.md](./hdi-build-up-materials-and-via-formation.md): dielectrics, via processes.
- [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md): microvia life.
- [layout-setup-and-routing-strategy.md](./layout-setup-and-routing-strategy.md): density, BGA grids, fanout order.
- [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md): BGA ball pads (FPT-13).

## Not Covered Here

- Tested via/pad/trace sets below 1 mm BGA pitch, dog-bone traces, layers per ball row/pin count (HDI-15 is computed): fab rules and BGA vendor PCB guide.
- NFC, RFID, wireless-charging coils: NFC or charger IC antenna guide.
- Embedded resistors, capacitors, inductors: minimum sizes, overlaps, process tolerances, current/power density, usable inductor formula (fab and supplier guides, IPC-7092).
- Current HDI limits (sizes here date from ~2000–2010, IPC-2226/IPC-2315): check with your fab.
- Staggered microvia offset, drilled blind-via depth tolerance and free zone, embedded-die cavity clearance: fab design rules.

## Quick Review Checklist

- [ ] A failed through-hole fanout or a cost comparison justifies HDI; a through-hole board above eight layers has an HDI quote (HDI-01, HDI-03)
- [ ] The fab confirmed structure, via process, lamination cycles and category before layout (HDI-05)
- [ ] The drawing names the HDI type, x[C]x and every via span (HDI-06)
- [ ] Microvias are staggered. Stacks need fill, justification and cycling evidence by height. Offset from buried vias unless that overlap was also qualified (HDI-08)
- [ ] Hole, pad, trace and spacing values match one category and the fab's production limits (HDI-09, HDI-10, HDI-11)
- [ ] Both rings meet fab limits at maximum local openings. Separately check (dielectric + outer base copper) / bottom diameter against VIA-20 category limits. Agreed copper-fill exception ≤1.2:1 (HDI-10)
- [ ] Spacing meets both fabrication and applicable voltage or isolation limits (HDI-11)
- [ ] L1-to-L3 vias have the right copper on L2 and a solid pad on L3, and stay out of solder pads (HDI-12)
- [ ] No copper lies within drill tip plus depth tolerance below a drilled blind via (HDI-13)
- [ ] Check BGA fanout by pitch, ball pad fit and trace count. At ≤1 mm plan at most one trace between through-hole vias unless the fab shows volume examples (HDI-14, HDI-15)
- [ ] A trial fanout connects every used ball on the planned layers (HDI-14, HDI-33)
- [ ] Power balls routed on layer 1 have short traces, and planes reach the center of the BGA (HDI-16, HDI-17)
- [ ] Embedding answers a limit that surface parts cannot meet, with quotes for both versions (HDI-20)
- [ ] No layer holds both formed and placed parts, and the fab confirmed its process (HDI-22)
- [ ] Every formed resistor has a number of squares, a tolerance and "trim" or "no trim" (HDI-24, HDI-27)
- [ ] Verify density discrepancies with supplier. Formed capacitors have calculated area and supplier-confirmed voltages; capacitance laminates have enough usable plane area, supplier-confirmed voltage, no standard-profile foil on very thin cores, and written fab agreement if letter Z foil meets blind or buried vias (HDI-28, HDI-29)
- [ ] Each cut-out is at least as deep as the thickest placed part of its layer; a die cavity also covers bonds or bumps (HDI-31, HDI-32)
- [ ] Buried terminators are parallel terminations to Vtt only (HDI-35)
- [ ] The fabrication notes name the nets with embedded capacitors and their highest test voltage (HDI-21)
