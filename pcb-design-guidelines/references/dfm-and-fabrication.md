# Design for Manufacture of the Bare Board

## When to Read This

- You need the smallest trace, space or plane gap for a rigid board and copper weight, and what is free of charge. For flex see [flex-fabrication-and-terminations.md](./flex-fabrication-and-terminations.md).
- You set width and registration tolerances, or judge etching and plating effects.
- You deal with uneven copper, thieving, slivers, acute gaps or layer registration.
- You plan very small, deep or large holes, or a home-made prototype (DFM-30).

Where to start:
- New layout, no fab chosen: DFM-01 to DFM-03, DFM-05.
- Fine lines or heavy copper: DFM-03, DFM-08 to DFM-13, DFM-31.
- Controlled width or impedance: DFM-14 to DFM-17.
- Final manufacturing review: DFM-06, DFM-18 to DFM-21, DFM-29, DFM-31.

Terms: trace/space such as 6/6 = trace width / copper spacing in mil. Pitch = trace width + spacing. Plane gap = copper-to-copper spacing in a plane or pour, on one side (plane clearance in layout tools). Foil = copper on the laminate before plating. Print and etch = image the resist, then etch the traces. Panel plating = plate the whole surface and the holes, then image and etch. Pattern plating = plate only holes and traces, in channels of a resist, then etch the foil between them. Resist = light-sensitive film that carries the image. CAM = the fab's data preparation. Drill = drilled diameter.

## Core Rules & Quantitative Guidelines

<!-- rule: DFM-01 -->
### Choose the Fab and Record Its Limits Before Layout
- **Action**: Select the fab, or at least the production site you intend to use, before layout. Copy its no-extra-cost limits from its capability page into a table, and use them as the layout limits.
- **Limit / Target** (standard value): IPC producibility levels state how hard a board is to make. Level A: general complexity, preferred. Level B: moderate complexity, standard. Level C: high complexity, reduced producibility.
- **Conditions**: Record at least: minimum trace and space for each copper weight, for inner and outer layers; smallest drill; annular ring; registration; largest board at the lowest price; plating method (DFM-11).
- **Exceptions / Trade-offs**: With no fab chosen, use the default of DFM-02. For HDI features ask for test data, because HDI strains imaging, etching, hole formation, plating, registration and electrical test. IPC-9151 is the benchmark test and database for process capability. Choosing and auditing a fab is in [fabrication-cost-and-yield.md](./fabrication-cost-and-yield.md).
- **How to Check**: The table names the fab and the date of its list, and no field is empty. Each minimum in the design rules is equal to or above it. The fab has confirmed every exception in writing.

<!-- rule: DFM-02 -->
### Minimum Trace and Space of Ordinary Boards
- **Action**: For layout through 1 oz copper, default to ≥6 mil (0.1524 mm) trace and space. Below either, document why and get fab confirmation.
- **Limit / Target** (fab capability, confirm with your fab): See the table, for trace to trace, trace to pad and pad to pad.
- **Conditions**: Most sources omit copper weight. Apply stricter DFM-03 limits. For wider layout defaults, see [routing strategy](./layout-setup-and-routing-strategy.md).
- **Exceptions / Trade-offs**:
  - Check [safety spacing](./clearance-creepage-and-spacing.md) separately. Manufacturing limits cannot establish voltage clearance.
  - Check [trace sizing](./trace-sizing-and-current-capacity.md) for current and resistance. [Impedance](./impedance-control.md) and [crosstalk](./crosstalk-differential-and-routing.md) can also require wider traces or gaps.
  - Below 5 mil, cost rises and yield falls quickly, and outer layers cost more than inner ones: [cost and yield](./fabrication-cost-and-yield.md).
  - For volume, require production evidence below 5 mil trace width (DFM-28). The 6 mil layout default still applies. One source stops at 5 mil. Another allows 1.5 to 3 mil with special processes (DFM-13).
- **How to Check**: Run DRC against fab width and all three spacings. List sub-6 mil features, reasons and confirmations. Check whether CAM covers width or only spacing.

| Trace/space | Status |
| :--- | :--- |
| 6/6 mil (0.1524/0.1524 mm) | No extra charge, also at low-cost fabs. Layout default |
| 5/6 mil (0.13/0.15 mm) | Some fabs charge more below this size. |
| 5/5 mil (0.13/0.13 mm) | Pricing varies by fabricator. Get a current quote for the planned volume. |
| 4/4 mil (0.10/0.10 mm) | Standard at some fabs, extra charge at others |
| 3 mil trace, 4 mil space (0.08/0.10 mm) | Advanced capability in 2003 (DFM-04) |
| HDI boards, 3 to 5 mil by category | [HDI categories](./hdi-fanout-and-embedded-passives.md) |
| 3 mil and less | Special processes: DFM-13 |
| 2 mil trace (0.05 mm) | A few fabs, at extra charge |

<!-- rule: DFM-03 -->
### Minimum Trace and Space by Copper Weight
- **Action**: Raise minimum trace width, spacing and plane gap whenever a layer gets thicker copper. Get the fab's approval for each combination of copper weight and width.
- **Limit / Target** (fab capability, confirm with your fab): See the table. Also start with it for the narrowest copper web between two openings.
- **Conditions**: The table omits layer and copper basis (foil or finished). Ask the fab. Outer plating adds 1.3 to 1.4 mil (33 to 36 µm), raising minimum width. Planning defaults:
  - Unplated layers: read the table by foil weight, but use at least 6 mil (DFM-02). The 3 mil row for 0.5 oz needs the fab's confirmation.
  - All panel-plated layers (etch through foil and plating) and other plated layers on >1 oz foil: select the first row covering total thickness before rounding (1.35 mil/oz). For 0.5, 1 and 2 oz, add 1.3 mil to 0.675, 1.35 and 2.70 mil. Totals 1.975, 2.65 and 4.00 mil (~50, 67 and 102 µm) use 2, 2 and 3 oz rows (8, 8 and 10 mil). A true 4.10 mil exceeds 3 oz (4.05 mil), so use 4 oz (16 mil). Beyond the table ask the fab.
  - Other plated layers: at least 6 mil. Ask for the plating method before layout.
- **Exceptions / Trade-offs**:
  - A 5 mil (0.127 mm) plane gap cannot be made with 2 oz base copper.
  - Good fabs can beat the table: one published ten-layer example has 5 mil traces on 1 oz inner layers.
  - Above 1 oz use the table only for planning, and stay in close contact with the fab about what it can print and etch.
  - Where a voltage needs more, the larger value wins: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **How to Check**: List foil, plating and minimum trace, space, plane gap and web per layer. Check against fab limits or interim defaults. Layout tools miss this (DFM-31).

| Copper | Minimum trace and space |
| :--- | :--- |
| 0.5 oz | 3 mil (0.08 mm) |
| 1 oz | 6 mil (0.15 mm) |
| 2 oz | 8 mil (0.20 mm) |
| 3 oz | 10 mil (0.25 mm) |
| 4 oz | 16 mil (0.41 mm) |
| 5 oz | 20 mil (0.51 mm) |
| 6 oz | 25 mil (0.64 mm) |

<!-- rule: DFM-04 -->
### Standard, Advanced and Beyond
- **Action**: Design to the standard column. Use advanced values only where needed. Never go beyond them without the fab that will build the product.
- **Limit / Target** (fab capability of 2003, one source; use the current table of your fab): See the tables.
- **Conditions**: The columns show the kind of step between tiers, not today's limits. The default from trace to pad stays 6 mil (DFM-02), which low-cost fabs quote between any two copper features. The chart's standard value to surface-mount pads is larger, 10 mil: keep it where there is room, and check smaller gaps against the fab's current list. The same chart holds drill, via pad and antipad sizes ([vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md)), edge distance ([clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md)) and impedance tolerance ([impedance-control.md](./impedance-control.md)).
- **Exceptions / Trade-offs**: A feature just outside the standard tier, such as a 9 mil trace where the limit is 10 mil, should take the standard value if the circuit allows. Layer count alone is not the limit: boards with up to 50 layers have been made.
- **How to Check**: Mark each feature as standard, advanced or beyond by the fab's current list. Every "advanced" has a reason. Every "beyond" needs production examples or documented prototype-only acceptance (DFM-28).

| Tier | What it means |
| :--- | :--- |
| Standard | Very high volume, no special process monitoring, lowest cost |
| Advanced | Possible in volume with constant process control, special materials and drill compensation. Very difficult in high volume; few fabs |
| Beyond advanced | Very low or zero yield |

| Feature | Standard | Advanced |
| :--- | :--- | :--- |
| Trace width, inner and outer | 5 mil (0.13 mm) | 3 mil (0.08 mm) |
| Space, inner and outer | 5 mil (0.13 mm) | 4 mil (0.10 mm) |
| Trace to via pad | 5 mil (0.13 mm) | 4 mil (0.10 mm) |
| Trace to surface-mount pad | 10 mil (0.25 mm) | 4 mil (0.10 mm) |
| Layer-to-layer registration | ±8 mil (0.20 mm) | ±5 mil (0.13 mm) |
| Smallest component pitch | 25 mil (0.64 mm) | 10 mil (0.25 mm) |
| Thinnest base copper | 0.7 mil (18 µm) | 0.35 mil (9 µm) |
| Thinnest dielectric | 5 mil (0.13 mm) | 2.2 mil (0.06 mm) |
| Greatest board thickness | 187 mil (4.7 mm) | 500 mil (12.7 mm) |
| Average layer count | 10 | 16 |

<!-- rule: DFM-05 -->
### Staying in the Cheapest Tier
- **Action**: For a simple or low-cost board, keep every item of the list inside the fab's free options. If a small change, such as a trace 1 mil wider, brings the board into the tier without harm to the circuit, make it.
- **Limit / Target** (fab capability, typical low-cost fab, undated; look up the current list): See the table.
- **Conditions**: Each choice outside the free options adds cost.
- **Exceptions / Trade-offs**: Pay for more when the circuit needs it, and write down what you gain. Four layers cost more but are often justified: [stackup-and-materials.md](./stackup-and-materials.md). Finish and process must also suit the parts and the assembler: [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md).
- **How to Check**: Fill in the fab's order form with the real board data before release, and note each option that changes the price.

| Item | Free of extra charge | Costs extra |
| :--- | :--- | :--- |
| Trace and space | 6/6 mil (0.15 mm) or wider | Finer |
| Drill, pad and ring | Default via of [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md) | Smaller. Buried vias: most low-cost fabs do not offer them (same file) |
| Layers | 2 | 4 and more |
| Board size | Below 100 × 100 mm (3.9 × 3.9 in) | Larger |
| Thickness | 1.6 or 0.8 mm (63 or 31 mil) | 0.4 mm (16 mil) |
| Laminate | FR-4 with the default temperature range | Others |
| Finish | Leaded hot-air leveling (HASL) | Lead-free HASL, ENIG, bare copper |
| Silkscreen | Lines of 6 mil (0.15 mm) or wider | Finer |
| Mask and silkscreen color | Any at this fab | Most fabs may charge for all but green mask with white silkscreen: [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md) |
| Quantity | 10, if the fab charges the same as for fewer | - |

<!-- rule: DFM-06 -->
### Use Minimum Width and Space Only Where Needed
- **Action**: Treat the minimum as a local exception. After routing, spread traces away from each other and from pads, and widen traces where there is room. If only one of the two can grow, give the room to the space.
- **Conditions**: Shorts become more likely with the length run at minimum spacing, opens with the length at minimum width. Escapes from fine-pitch parts are the usual place for minimum values. Extra space also lets CAM widen a thin trace: in one example, traces drawn 1 mil wide with 14 mil gaps could be widened to 7 mil and kept 8 mil of space.
- **Exceptions / Trade-offs**:
  - Do not widen a controlled-impedance trace: [impedance-control.md](./impedance-control.md). Keep the calculated spacing within a differential pair.
  - Isolation gaps, spacings that a voltage requires and areas an antenna needs free count as obstacles, never as room: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md), [placement-and-floorplanning.md](./placement-and-floorplanning.md).
  - Spreading blocks routing channels for later changes, so do it once routing is finished, in the design data, not at each fab.
- **How to Check**: Sum the length at minimum width and at minimum space per layer. Each stretch outside pin fields has a neighbor or obstacle that prevents more room, or a controlled impedance or a differential pair sets its width or space. Rerun DRC afterwards.

<!-- rule: DFM-07 -->
### Fitting Traces Between Pads and Splitting a Pitch
- **Action**: Choose widths early to fit between IC leads or balls. At fine, fixed pitch use wider spaces than traces for etching and roughly equal widths for pattern plating.
- **Limit / Target** (calculation): For n traces, required gap = sum of widths + both pad-to-trace spacings + sum of the n − 1 intervening trace spacings (DFM-04). Table assumes equal spacings.
- **Conditions**: Etching undercuts resist. Equal finished trace and space require imaging a resist opening narrower than the trace. In pattern plating the opening becomes the trace, making narrow traces harder to image, while wider spaces reduce shorts.
- **Exceptions / Trade-offs**: Very thin resist copes with equal trace and space on etched layers. The source is unclear on which aim prevails in pattern plating, and gives no ratio for either process: ask the fab. BGA escape is in [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md).
- **How to Check**: Compare calculated and available gaps (pitch minus pad width for identical pads) at each fine-pitch part and via field. At fixed fine pitch on etched layers, require wider spaces unless very thin resist permits equality.

| Minimum trace/space | Gap for one trace | Gap for two traces |
| :--- | :--- | :--- |
| 6/6 mil | 18 mil (0.46 mm) | 30 mil (0.76 mm) |
| 5/5 mil | 15 mil (0.38 mm) | 25 mil (0.64 mm) |
| 4/4 mil | 12 mil (0.30 mm) | 20 mil (0.51 mm) |

<!-- rule: DFM-08 -->
### Fine Traces Need Thin Copper
- **Action**: Choose copper weight and finest trace together. When reducing width or spacing, consult the fab first, thin copper roughly proportionally and update the stackup.
- **Limit / Target** (example): On an unplated inner layer, shrinking from 10/10 to 6/8 mil fails DFM-03 on 2 oz foil (8 mil minimum) but passes on 1 oz. With 1.3 mil panel plating on 1 oz foil, 8 mil applies again.
- **Conditions**: Also when signals are routed on a power or ground layer to save layers: if that layer has thick copper, the signals need the width and spacing of the thick copper. Signals on plane layers are only a recorded exception: [grounding-and-return-paths.md](./grounding-and-return-paths.md). Thin copper also etches more evenly, which helps controlled impedance.
- **Exceptions / Trade-offs**:
  - Thinner and narrower copper both carry less current. If the thick copper was chosen for current, move the fine signals to another layer or widen the power path: [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md).
  - Very thin foil suits outer layers, which are plated up. Inner layers normally are not, so foil thickness there sets current and resistance.
  - Low-profile foil etches better but bonds less: [high-speed-materials-and-loss.md](./high-speed-materials-and-loss.md). Fine glass weave and reverse-treated foil are in [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md). Copper weights are in [stackup-and-materials.md](./stackup-and-materials.md).
- **How to Check**: Sort layers by copper weight. No layer above 1 oz carries fine-pitch escapes or default-width signals unless DFM-03 or the fab allows them.

<!-- rule: DFM-09 -->
### Process Floor of an Etched Trace and Gap
- **Action**: Judge with this limit whether a fine feature is possible at all on an etched layer. Design well above it.
- **Limit / Target** (rule of thumb): Smallest trace and smallest gap = resist thickness + thickness of the copper to be etched. See the table.
- **Conditions**: Print and etch, and panel-plated layers, where the etched thickness is foil plus plating. The space is the critical dimension: resist and copper form a channel, and the narrower and deeper it is, the harder it is to clear. In gaps of 3 mil (0.08 mm) and less, etchant additives meant for fine lines have in some cases made this worse.
- **Exceptions / Trade-offs**: This is a process floor, not a design rule: DFM-03 asks for much more. A special patented process has made 2 mil (50 µm) lines and spaces in 1 oz copper with a 1.4 mil resist. Do not count on it.
- **How to Check**: Ask the fab for resist type and thickness per layer and add the copper thickness. Then compute the top width of the trace (DFM-14) and decide whether it still serves.

| Resist | Copper to be etched | Floor for trace and gap |
| :--- | :--- | :--- |
| 0.4 mil (10 µm) coated | 1/4 oz foil, 0.35 mil | 0.75 mil (19 µm) |
| 1.2 mil (30 µm) dry film | 0.5 oz foil, 0.68 mil | 1.9 mil (0.05 mm), computed |
| 1.2 mil dry film | 1 oz foil, 1.35 mil | 2.6 mil (0.07 mm) |
| 1.2 mil dry film | 2 oz foil, 2.70 mil | 3.9 mil (0.10 mm), computed |

<!-- rule: DFM-10 -->
### Finest Line by Imaging Method
- **Action**: For lines below about 4 mil (0.10 mm), ask which resist and which exposure method the fab uses on that layer. The imaging figure is not the board's capability: etching or plating adds its own limit.
- **Limit / Target** (fab capability, confirm with your fab): Finest production line = resist thickness + 10 to 25 µm, usually. See the table.
- **Conditions**: Fine lines need thin dry film or liquid resist. Liquid resist is finer but less durable, used mainly on inner layers.
- **Exceptions / Trade-offs**: Laser direct imaging needs no phototool, so it suits prototypes, small lots, quick turns and designs that still change. In volume it pays through better yield.
- **How to Check**: The fab names resist thickness and exposure method. Resist thickness + 25 µm is at or below your finest line, or the fab shows production yield for it.

| Method | Resist thickness | Finest line |
| :--- | :--- | :--- |
| Dry film | 25 to 50 µm (1 to 2 mil), others for special use | about 35 to 75 µm (1.4 to 3 mil), computed |
| Liquid resist | 6 to 15 µm (0.2 to 0.6 mil) | Resolves below 25 µm (1 mil); high yield possible at 50 µm (2 mil) and less, but only with very good cleanliness in coating and drying |
| Direct digital imaging, exposure step only | - | 15 µm line and space, special setups 8 µm; edge roughness ±1 µm; position ±1 µm; side to side ±10 µm (3 sigma) |
| Resist printed by screen | - | 200 µm (8 mil) |

<!-- rule: DFM-11 -->
### Know the Plating Method Behind the Outer Layers
- **Action**: Before you fix the finest pitch and copper weight of a plated layer, ask whether the fab uses panel or pattern plating, and for its plot of copper thickness against pitch.
- **Limit / Target** (example of one production line, read from a chart): Greatest copper thickness for print and etch at each pitch, see the second table. Thicker copper at that pitch needs pattern plating. Do not interpolate, and do not use it for another line.
- **Conditions**: Pattern plating: the resist must be at least as thick as the plated copper, and the channel for the line must still develop. A channel below 38 µm (1.5 mil) is hard to resolve for 25 µm (1 mil) of plating, whatever the spacing. Thicker plating therefore forces wider lines.
- **Exceptions / Trade-offs**: The etchant follows the route. Cupric chloride is preferred for precise etching, but attacks etch resists of tin or tin-lead solder, so it serves inner layers, print-and-etch and panel-plated boards. Pattern-plated boards with tin resist usually use alkaline ammonia, which is faster and harder to stop on fine lines.
- **How to Check**: The fab states method, plated thickness and its own plot. Enter pitch and total copper of your finest plated layer: the point lies in the area of the method the fab will use.

| Method | Limited by | Strength | Weakness |
| :--- | :--- | :--- | :--- |
| Print and etch (no plating) | Smallest gap that can be cleared | Even copper, tight width | Not for thick copper with fine gaps |
| Panel plating | Etching through foil and plating | Even surface copper | Fine gaps become difficult |
| Pattern plating | Resist channel for the line | Only the foil is etched | Copper thickness depends on the pattern (DFM-18) |

| Pitch (trace + space) | Copper thickness at the dividing line |
| :--- | :--- |
| 2 mil (0.05 mm) | about 0.3 mil (8 µm) |
| 4 mil (0.10 mm) | about 0.4 mil (10 µm) |
| 5 mil (0.13 mm) | about 0.7 mil (18 µm) |
| 9 mil (0.23 mm) | about 1.0 mil (25 µm) |
| 10 mil (0.25 mm) | about 2.0 mil (51 µm) |

<!-- rule: DFM-12 -->
### Hole Plating Thickens Outer Traces
- **Action**: Do not put the finest traces on an outer layer of a board with deep, narrow holes or with filled and capped vias. If you must, get the finished surface copper from the fab first and have it confirm the finest trace and space at that thickness.
- **Limit / Target** (calculation): Copper plated on the surface ≈ copper needed in the middle of the hole / throwing power. Throwing power is the thickness in the middle of the hole divided by the thickness at its entrance. At 50 percent, the surface gets twice the copper of the hole middle.
- **Conditions**: Throwing power falls as the aspect ratio rises. The source's own figures for one ratio differ widely, so take the value from the fab. Conveyor lines with high current density have less of it. Hole copper and aspect ratios are in [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).
- **Exceptions / Trade-offs**: Cap plating of filled vias adds one or more plating cycles on the same surface. Start with the thinnest foil there: [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md). Some fabs plate only the holes and leave the traces at foil thickness: [stackup-and-materials.md](./stackup-and-materials.md).
- **How to Check**: Read the finished outer copper (foil + surface plating) in the fab's stackup report. The fab confirms the finest outer trace and space at that thickness, and names the throwing power at your aspect ratio.

<!-- rule: DFM-13 -->
### Processes for Lines of 3 Mil and Less
- **Action**: If the design needs lines of about 3 mil (0.08 mm) or less, choose the copper route with the fab before layout, and let it state width, thickness, tolerance and yield.
- **Limit / Target** (fab capability, confirm with your fab): See the table.
- **Conditions**: A line is "fine" for a given fab from the width at which its yield starts to drop below normal production. Lines of 1.5 to 3 mil (0.04 to 0.08 mm) in high volume may need special etchants, high-resolution resist, thin-clad laminate, thin base foil and controlled plating.
- **Exceptions / Trade-offs**: Thin foil has pinholes and is fragile; thin resist is easily damaged. If the thin copper cannot carry the current, it is built up by plating. On laser-drilled build-up layers the fab often thins the outer foil anyway: [hdi-build-up-materials-and-via-formation.md](./hdi-build-up-materials-and-via-formation.md).
- **How to Check**: The stackup names starting foil, plated copper and finished thickness for each such layer. The fab shows measured widths of production boards with the same copper.

| Route | Data |
| :--- | :--- |
| Thin foil | 5, 9 and 13 µm (0.2, 0.35 and 0.5 mil) are common; 3 µm (0.12 mil) exists. At 9 µm or less there is little sideways etching |
| Foil thinned at the fab | From 0.5 oz (18 µm) down to 3 to 9 µm; needs even foil and a well-controlled etch |
| Thin foil plus plating | 3 and 5 µm foil with 14 µm (0.55 mil) of plating gave 30 µm (1.2 mil) lines and spaces, 17 to 19 µm high (example) |
| Semi-additive copper | 0.05 to 0.2 mil (1.3 to 5 µm) base, then plated; no overhang or slivers, but the base must survive cleaning |
| Additive resin with sacrificial foil | Foil etched off completely before laser drilling and additive plating; for features finer than etching allows; good peel strength |

<!-- rule: DFM-14 -->
### Traces Are Trapezoids: Check the Top Width
- **Action**: For traces near the minimum width, calculate the width left at the top after etching, and decide whether top and base with their tolerance still suit the design.
- **Limit / Target** (physical limit): T = R − 2 × U, with T = top width, R = width of the resist line, U = undercut on one side. When etched to nominal, the base width B equals R. Measured example, 1 oz foil: U = 0.525 mil (13 µm), so the top is about 1 mil narrower than the base. See the table.
- **Conditions**: Etched layers. The trace is narrower at the top than at the laminate. Pattern-plated traces have another shape: plating can grow beyond the edge (outgrowth) and the foil under it is undercut. Together they form an overhang.
- **Exceptions / Trade-offs**: For current-carrying capacity use the more cautious allowance in [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md). Impedance calculations need the finished width and shape from the fab: [impedance-control.md](./impedance-control.md). Etch factor is F = 2 × t / (B − T), with t = foil thickness; large is good. Some fabs define it the other way round, so ask for the definition with the number.
- **How to Check**: Take U, with its definition, from the fab for your copper. Calculate T for the finest trace. Confirm with a cross-section.

| Base width, 1 oz foil | Top width with U = 0.525 mil, computed | Top as share of base |
| :--- | :--- | :--- |
| 2.6 mil (0.066 mm) | 1.55 mil (0.039 mm) | 60% |
| 3 mil (0.076 mm) | 1.95 mil (0.050 mm), as measured | 65% |
| 4 mil (0.10 mm) | 2.95 mil (0.075 mm) | 74% |
| 6 mil (0.15 mm) | 4.95 mil (0.126 mm) | 83% |

<!-- rule: DFM-15 -->
### Leave Room for Etch Compensation
- **Action**: Draw the finished width and say so in the notes. Leave the compensation to the fab, and enough space for it to widen the lines on its phototool.
- **Limit / Target** (measured example): 3 mil trace and space, 1 oz copper, cupric chloride, 1 mil resist. 25 s of extra etching, 18 percent more than nominal, took the base from 3.0 to 2.4 mil. See the table.
- **Conditions**: The fab draws the line wider and overetches slightly, which gives steeper sides. In tight spaces there is no room for this: the resist must be close to the final width and the etch time exact.
- **Exceptions / Trade-offs**: No universal allowance. One fab report plots stripline traces at 5.25 mil (0.133 mm) for a finished 4.75 mil (0.121 mm). Compare undercut or etch factor of two processes only at the same extent of etch, foil, resist, artwork and panel size.
- **How to Check**: Verify "finished width" in notes. Get fab compensation and minimum phototool gap for this copper. Two such traces widened symmetrically at fixed pitch each grow 0.50 mil total, 0.25 per edge. A drawn 6 mil gap becomes 6 − 0.25 − 0.25 = 5.50 mil. It must meet that phototool minimum.

| Etch time | Undercut per side | Etch factor (DFM-14) | Top width | Base width |
| :--- | :--- | :--- | :--- | :--- |
| 90 s | 0.05 mil (1 µm) | 0.90 | 2.9 mil (74 µm) | 6 mil (152 µm): neighbors still touch |
| 110 s | 0.30 mil (8 µm) | 1.75 | 2.4 mil (61 µm) | 4.0 mil (102 µm) |
| 125 s | 0.45 mil (11 µm) | 2.33 | 2.1 mil (53 µm) | 3.3 mil (84 µm) |
| 140 s (nominal) | 0.525 mil (13 µm) | 2.67 | 1.95 mil (50 µm) | 3.0 mil (76 µm) |
| 165 s | 0.75 mil (19 µm) | 3.11 | 1.5 mil (38 µm) | 2.4 mil (61 µm) |

<!-- rule: DFM-16 -->
### Width Tolerance on Inner and Outer Layers
- **Action**: Put a finished width tolerance in the notes, one for controlled and one for other traces, and say which nets each covers. Put the traces that need the tightest width on inner layers.
- **Limit / Target** (example notes, confirm with your fab): See the table.
- **Conditions**: Inner layers are only etched. Outer layers also get plating, which varies with the pattern. Width also varies with the place on the panel, the direction of the trace against panel travel, and the state of the etch bath.
- **Exceptions / Trade-offs**:
  - A percentage tolerance gives the fab room to adjust lines for impedance. Calculate current with the narrow end.
  - One published note template sets 25 µm for all conductors and 20 percent for noncontrolled traces, without saying which governs. Do not copy it unchanged.
  - A process fits a tolerance if six standard deviations of its width fit inside the full tolerance range. Ask for that figure for fine lines, for example from the IPC-9251 test vehicle.
  - Artwork must resolve ten times finer than the tolerance: 0.05 mil (1.3 µm) for ±0.5 mil.
  - Small BGA pads can vary more than expected: [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md).
- **How to Check**: Every net class falls under exactly one tolerance. Work out the narrow end, for example 6 mil − 20% = 4.8 mil, and repeat the current and impedance checks with it. If that is your specified minimum, nicks may locally go below it, here to 3.8 mil in Classes 2 and 3 and 3.4 mil in Class 1. Check the current of critical traces with that width: [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md).

| Traces | Tolerance on finished width |
| :--- | :--- |
| Inner layers, controlled impedance, many layers | ±0.5 mil (13 µm) |
| Outer layers, same board | ±1 mil (25 µm) |
| General note, features up to 10 mil (0.25 mm) | ±20% of the supplied data |
| General note, features of 10 mil and more | ±2 mil (0.05 mm) |

<!-- rule: DFM-17 -->
### Say Which Width You Mean
- **Action**: State in the procurement documents the minimum allowable trace width, and whether it is the minimum or the overall conductor width.
- **Limit / Target** (standard value): Minimum conductor width: at the narrowest place seen. Overall conductor width: everything visible from straight above, whether the foot of an etched trace or the outgrowth of a plated one.
- **Conditions**: The difference matters for current, inductance and impedance. Overall width is easy to measure without damage. On pattern-plated traces the outgrowth can hide the minimum width, which then needs a cross-section.
- **Exceptions / Trade-offs**: In a cross-section, conductor width is by convention measured at the widest point, so ask for the narrowest as a separate figure. Accepted boards may still have local nicks below the stated minimum: [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md).
- **How to Check**: The note contains the word "minimum" or "overall" and a number for each critical class. The inspection report uses the same term.

<!-- rule: DFM-18 -->
### Uneven Copper Plates and Etches Unevenly
- **Action**: Avoid isolated traces, pads and holes next to large copper areas on plated layers. Keep fine traces and controlled-thickness features out of such places, or even out the pattern (DFM-19).
- **Limit / Target** (fab capability): A horizontal panel-plating line normally holds surface copper within 10 percent. The sources give no figure for vertical lines or pattern plating.
- **Conditions**: Strongest in pattern plating, weaker in panel plating. Isolated features draw more current and plate thicker. That narrows plated holes, raises traces and makes solder mask cover worse. Uneven density can also leave single holes with too little copper, which shortens their life.
- **Exceptions / Trade-offs**: Etching is uneven too. Copper at the edge of a pattern clears before a broad area does, so fine traces there are undercut while the rest is still being etched. Modern etchers with less pooling of etchant have reduced this. In close parallel lines the outer ones etch faster than the middle ones. Lower plating current evens the thickness but takes longer. Vertical plating lines vary from panel to panel.
- **How to Check**: View each outer layer as filled copper and look for lone fine traces, pads or press-fit holes in empty areas beside planes or pours. For press-fit holes and controlled-impedance outer traces, ask the fab for plated thickness at the sparsest and densest place.

<!-- rule: DFM-19 -->
### Thieving on Outer Layers
- **Action**: For clearly uneven outer copper, let the fab add isolated pads or dots in empty areas. State permission and distances in the notes.
- **Limit / Target** (example note, confirm with your fab): See the table. The distances are for manufacture, not for voltage.
- **Conditions**: Most useful where plated thickness must be controlled: press-fit holes and outer traces with a target impedance.
- **Exceptions / Trade-offs**:
  - The sources differ on the means. One wants signal layers flooded with ground; another rejects a pour for this purpose and prefers isolated pads, which leave performance unchanged. Default: thieving on outer layers. Add a ground pour only for a purpose accepted in [grounding-and-return-paths.md](./grounding-and-return-paths.md) or [stackup-and-materials.md](./stackup-and-materials.md).
  - Never allow thieving in an isolation gap, its creepage path or any gap that a voltage requires. Floating copper there shortens the distance: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md). For antennas see [placement-and-floorplanning.md](./placement-and-floorplanning.md).
  - Some product notes forbid thieving altogether.
  - Thieving beside the board, on the panel, can cost board positions.
- **How to Check**: Check the note. Draw keepouts for every row, get fab edits and check added copper. Default to projected XY edge spacing across layers. Include fiducial copper at 100 mil unless the fab confirms a 50 mil exception. Never overlap traces directly beneath, even under a different spacing agreement.

| Thieving to | Distance |
| :--- | :--- |
| Copper on any layer, including underlying traces | 100 mil (2.54 mm) minimum |
| Fiducials (subject to copper row above) and unplated holes without hardware | 50 mil (1.27 mm) minimum |
| Mounting holes, screw heads and washers | Outside the keepout in [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md), at least about twice the 50 mil of the row above |
| Board edge and cut lines | At least the pullback in the same file |
| Traces in the signal layer directly beneath | Never above them |
| Isolation gaps, creepage paths, voltage gaps and antenna keepouts | None inside |

<!-- rule: DFM-20 -->
### Empty Areas and Solid Borders on Inner Layers
- **Action**: Fill large copper-free areas on plane layers if the design allows it. If not, tell the fab, so that it can choose prepreg with more resin. Break up wide solid copper borders into dots or stripes.
- **Conditions**: Worst with many layers or thick copper. Empty areas need much resin. Glass can then touch copper, voids can form, and the board gets thinner there. Next to wide copper borders on every layer, trapped gas collects in the sparse circuit areas and causes blisters and delamination.
- **Exceptions / Trade-offs**:
  - Fill is for clearly sparse places, not every open area on every layer. Connecting the fill and balancing a core are in [stackup-and-materials.md](./stackup-and-materials.md).
  - Never fill an isolation gap, an antipad or the area an antenna needs free ([placement-and-floorplanning.md](./placement-and-floorplanning.md)). A ground ring kept for EMC or ESD stays, so show it to the fab: [emc-emi-and-esd.md](./emc-emi-and-esd.md).
  - Prepreg choice is in [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md).
- **How to Check**: View all inner layers on top of each other. Mark areas empty on several layers, and wide borders that are solid on every layer. Each has fill, a dot or stripe pattern, a stated purpose, or a reply from the fab on resin content.

<!-- rule: DFM-21 -->
### Remove Acute Gaps, Slivers and Pinholes
- **Action**: Let traces enter pads without an acute angle between trace and pad edge, and fill narrow gaps that remain with copper. Remove thin copper slivers and small openings in planes and pours.
- **Limit / Target** (default): The sources give no smallest angle or size. Set the minimum copper width and the minimum opening of planes and pours to the trace and space of DFM-03 for that copper.
- **Conditions**: An acute gap leaves a narrow piece of resist, which sticks badly, breaks off and causes stray plating or redeposits. Thin copper slivers can come loose too, and pinholes can cost adhesion. DRC does not find all of these.
- **Exceptions / Trade-offs**: Antipads, thermal reliefs and other openings with a purpose stay. In high-voltage and isolation areas, put no copper into a gap that a voltage or a barrier requires ([clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md)), and allow the fab no correction without your approval ([fab-assembly-release-and-reviews.md](./fab-assembly-release-and-reviews.md)). Ordinary 90-degree trace corners are not meant here (DFM-29). Teardrops also fill the corner between trace and pad: [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).
- **How to Check**: Run the fab's or your CAM tool's checks for slivers, pinholes and acid traps on every copper layer. By eye, look at diagonal pad entries, pour edges between pads and rows of overlapping antipads. The fabrication notes allow the fab to correct such places, except in high-voltage and isolation areas.

<!-- rule: DFM-22 -->
### Metal Slivers From Plated Traces
- **Action**: If boards from a pattern-plating fab show metal slivers or shorts from them, ask for thinner starting foil and a review of the etching.
- **Limit / Target** (typical value): Tin etch resist is usually 0.3 mil (7.5 µm) thick on traces and in holes. It is stripped later and is not part of the finished board.
- **Conditions**: Undercut below and overplating above leave an overhanging edge. It breaks off and can bridge conductors. Overetching makes it worse.
- **Exceptions / Trade-offs**: Voids etched into plated holes are a different fault. There the tin cover was incomplete, and the remedy is thicker tin. A thin semi-additive base (DFM-13) avoids the overhang.
- **How to Check**: Ask for a cross-section of the finest plated trace: outgrowth plus undercut per side is the overhang. Compare it with the gap to the next trace.

<!-- rule: DFM-23 -->
### Registration Values and the Processes Behind Them
- **Action**: Get the registration tolerance from the fab and use it in the hole shadow of [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md). For many layers or tight tolerances ask for the processes listed here.
- **Limit / Target** (fab capability, confirm with your fab): See the table.
- **Conditions**: Ask for pinned foil lamination under vacuum, alignment holes punched after etching, and drill alignment by x-ray of inner layer targets. Do not allow riveted lamination without tooling pins on such boards.
- **Exceptions / Trade-offs**: The best values come from very well controlled fabs and cover layer to layer only, not drill wander.
- **How to Check**: The fab states its value for your layer count and panel, and what it covers. X-ray targets are on the panel: a stacked set of registration pads in the coupon, plus a locating pad and one pad per layer to measure the shift of each layer. After drilling, x-ray shows the holes centered in the pads.

| Case | Registration |
| :--- | :--- |
| Two layers on one laminate, very well controlled fab | within 1 mil (25 µm) |
| Layer pair to layer pair, alignment holes punched after etching | within 2 mil (51 µm) |
| Note in one fabrication template | ±50 µm (±2 mil) |
| 2003 chart, advanced | ±5 mil (0.13 mm) |
| 2003 chart, standard | ±8 mil (0.20 mm) |

<!-- rule: DFM-24 -->
### What Makes Layers Move
- **Action**: On boards with many layers, thin cores or small rings, allow for more misregistration, and rely on the fab's experience with the material, not on data sheet dimensional stability.
- **Limit / Target** (material data): Film artwork grows 18 ppm/°C. On a 24 in (610 mm) panel that is about 11 µm (0.4 mil) per °C, and film also grows with humidity. See the table.
- **Conditions**: Thin laminate is less stable than thick. Most movement happens in lamination, which commonly reaches 185°C or more, normally above the Tg of the laminate. The data sheet test only etches off the copper, bakes (commonly 150°C, 2 h), or both. Inner layers can shift so far that a hole breaks out of its pad or misses it.
- **Exceptions / Trade-offs**: Materials that move less are in [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md). High-density work such as chip-scale packages may need glass phototools instead of film. For sequential build-up ask whether the fab uses direct imaging, which needs no film and can scale the image to the real panel or measured holes.
- **How to Check**: Ask whether the fab has built this material, layer count and core thickness, and with which scaling and registration result. Compare that with your ring.

| Phototool | Expansion | Change with humidity |
| :--- | :--- | :--- |
| Polyester film (most production) | 18 ppm/°C | Yes |
| Soda lime glass | 9.2 ppm/°C | None |
| Low-expansion glass | 3.7 ppm/°C | None |
| Pyrex | 3.2 ppm/°C | None |
| Quartz | 0.5 ppm/°C | None |

<!-- rule: DFM-25 -->
### Drilled Depth and Stack Height
- **Action**: Check the smallest drill against the total depth it can drill in one stroke without breaking. For a thick board with small holes, expect fewer boards per stack, or one, and a higher price.
- **Limit / Target** (rule of thumb): Total drilled depth ≤ about 17 × drill diameter. Total drilled depth = panels × panel thickness + entry sheet + penetration into the backup board. Penetration = the drill diameter, at most 40 mil (1.0 mm), but never less than the drill point length + about 10 mil (0.25 mm). 17 is the outer limit: 15 already counts as aggressive. See the table.
- **Conditions**: Mechanical drilling. The flute must also be at least 50 mil (1.3 mm) longer than the total depth, and small bits have short flutes.
- **Exceptions / Trade-offs**:
  - This limits the drill stack, not the aspect ratio for plating, which is much lower: [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).
  - Peck drilling, commonly 3 to 5 steps with the drill fully withdrawn after each, cuts the depth per stroke: 0.206 in with a 13.5 mil drill is 15.3 diameters, or 3.8 per step with four steps. It breaks fewer drills and improves position, but takes longer and leaves rougher, smeared walls with more nail-heading (flared inner copper).
  - Holes are least accurate on the exit side, above all with small drills in thick panels. Dense fields of deep holes need strong vacuum and a stable machine.
- **How to Check**: For the smallest drill, stack height = (17 × drill − penetration − entry sheet) / panel thickness, rounded down. Below 1 the fab must use peck drilling or another method. Ask for the real stack height when price matters.

| Drill | Greatest total depth | Left for panels and entry sheet |
| :--- | :--- | :--- |
| 8 mil (0.20 mm) | 136 mil (3.5 mm) | about 124 mil (3.1 mm) |
| 10 mil (0.25 mm) | 170 mil (4.3 mm) | about 157 mil (4.0 mm) |
| 12 mil (0.30 mm) | 204 mil (5.2 mm) | about 191 mil (4.9 mm) |
| 13 mil (0.33 mm) | 221 mil (5.6 mm) | about 208 mil (5.3 mm) |

The right column uses point length + 10 mil, the larger value here. Points are 2.4 to 3.0 mil (0.06 to 0.08 mm) long in one example (13 mil drill interpolated).

<!-- rule: DFM-26 -->
### Small Drills Are Slow and Wear Out Early
- **Action**: Use the largest drill the routing allows, above all below 0.30 mm (12 mil). Do not count on mechanical drilling near or below 4 mil (0.10 mm).
- **Limit / Target** (example of one machine, 125,000 rpm): See the table. A bit reaches its cutting speed only if the spindle is fast enough: rpm = 12 × v / (π × d), with v in ft/min and d in inches.
- **Conditions**: Hits per bit also depend on laminate, stack height, copper layers and quality. More copper layers wear the bit faster. Lead-free and high-speed laminates do too, and may need plasma cleaning of the holes: ask whether the fab can process them.
- **Exceptions / Trade-offs**: A faster spindle shifts the limit: with 180,000 rpm the full 500 ft/min (152 m/min) is reached from 12 mil (0.30 mm) up; with 125,000 rpm even a 14.5 mil (0.37 mm) drill stays just below it. HDI holes of 6 mil (0.15 mm) and less are not always lasered: one handbook says most are still drilled mechanically. For your own choice use the drill tiers in [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).
- **How to Check**: In the drill table, count holes per size. For every size below 0.30 mm (12 mil), a larger size would break a ring, clearance or routing rule.

| Drill | Infeed | Hits per bit |
| :--- | :--- | :--- |
| 0.10 mm (4 mil) | 0.8 m/min | 500 |
| 0.15 mm (6 mil) | 1.3 m/min | 600 |
| 0.20 mm (8 mil) | 1.8 m/min | 800 |
| 0.25 mm (10 mil) | 2.4 m/min | 1000 |
| 0.30 mm (12 mil) | 2.9 m/min | 1200 |
| 0.35 mm (14 mil) | 3.2 m/min | 1300 |
| 0.40 mm (16 mil) | 3.5 m/min | 1500 |
| 2.2 to 2.5 mm (87 to 98 mil) | 1.8 to 2 m/min | 1000 |
| 3.1 to 3.175 mm (122 to 125 mil) | 1.8 m/min | 800 |
| 3.2 to 3.3 mm (126 to 130 mil) | 0.9 m/min | 500 |

<!-- rule: DFM-27 -->
### Large, Countersunk and Late-Drilled Holes
- **Action**: Expect extra steps for the holes of the table, and clear them with the fab. Avoid drilling after etching where you can, and keep traces away from holes and cutouts made that late.
- **Limit / Target** (fab capability, confirm with your fab): See the table.
- **Conditions**: Drilling after etching, and routing, leave the exit side without support from the backup board. That can cause haloing: cracks or delamination of the resin around the hole or cutout. Distances are in [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **Exceptions / Trade-offs**: The fab can break the chip by pausing the drill in steps or with chip-breaker tools. The source gives no diameter or copper weight where tangling starts.
- **How to Check**: Filter the drill table for sizes above 3.175 mm, countersinks, and unplated holes that pass through copper. Ask the fab how it makes each. On first boards inspect the exit side of late-drilled holes and cutouts for cracks and delamination.

| Hole | What happens |
| :--- | :--- |
| Above 3.175 mm (0.125 in), the drill shank | Drilled at a reduced infeed, half in the example of DFM-26 |
| 4.0 mm (0.157 in) and more | Predrilled at 15 to 35 percent of the diameter |
| Larger than the fab's drill limit | Routed as a cutout, with outline tolerance: [panelization-and-board-outline.md](./panelization-and-board-outline.md) |
| Large or countersunk, in thick boards or heavy copper | Long chips wrap around the drill and can cause wrong depths or missing holes |
| Drilled after etching | Haloing on the exit side |

## Common Pitfalls, Myths & Trade-offs

<!-- rule: DFM-28 -->
### Myth: A Working Prototype Proves the Tolerances
- **Action**: For volume, require production examples beyond advanced limits. Check the actual production site, even after successful prototypes.
- **Limit / Target** (examples from about 2003 that did not scale to volume): Two traces between the pads of a 1 mm pitch BGA; 8 mil (0.20 mm) holes in thick boards.
- **Conditions**: Many fabs gladly build prototypes that cannot be made in volume. The BGA example is read here as through-hole vias; smaller microvia pads leave more room: [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md).
- **Exceptions / Trade-offs**: A board that will never be built in volume may use such features if the price and the risk of delay are accepted.
- **How to Check**: Check written fab limits. Beyond them, record production quantity and yield or change the feature. For prototype-only builds, documented acceptance of cost and delay risk also suffices.

<!-- rule: DFM-29 -->
### Myth: 90-Degree Corners Are Acid Traps
- **Action**: Do not reroute 90-degree trace corners because of acid traps, and do not require traces to enter pads at 90 degrees. Do remove acute gaps at pads (DFM-21).
- **Conditions**: "Acid trap" has two meanings. One is etchant held in a 90-degree corner: proper rinsing removes it, and two sources reject it as a reason. The other is a narrow, acute gap in the copper that leaves loose resist: this one is real.
- **Exceptions / Trade-offs**: The inside of a sharp corner etches a little more slowly than the rest of the trace, so a trace of minimum width can keep some extra copper there. No size is given. Leaving pads straight is easier to read and looks better, but has no manufacturing reason. Electrical arguments are in [layout-setup-and-routing-strategy.md](./layout-setup-and-routing-strategy.md).
- **How to Check**: Search design rules and review comments for "acid trap". Each hit names an acute gap at a pad or pour. Those that name only a 90-degree bend are closed. If a fab rejects 90-degree bends for this reason, question its rinsing or choose another fab.

<!-- rule: DFM-30 -->
### Pitfall: Home-Etched and Milled Boards
- **Action**: Make a board in house only when you need a simple one within hours, and lay it out for the limits of the table. Otherwise order from a fab.
- **Limit / Target** (process capability): See the table.
- **Conditions**: These boards normally have no solder mask. Keep pads and traces well apart, spread traces as soon as they leave the pins, and use flux. Without mask, solder bridges form easily, and milled copper peels more easily, above all when heated.
- **Exceptions / Trade-offs**: Overetched traces carry less current than their drawn width suggests, or can be open. Underetched copper can short. Never use such a board for hazardous voltage on the strength of these values: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **How to Check**: The smallest feature and gap are at or above the row. Every layer change is a wire, a rivet or a lead soldered on both sides, unless your process plates holes. Before power-up, test neighboring nets for shorts and long traces for continuity.

| Process | Smallest feature | Other limits |
| :--- | :--- | :--- |
| Home etching | about 10 mil (0.25 mm) | Usually copper on one side; hand-drilled holes without plating |
| General milling | about 10 mil (0.25 mm) for a trace, pad or gap, so parts need a pitch of about 20 mil (0.51 mm) or more | No mask, no plated holes without a separate process. Use through-hole and large-pitch parts, or structures such as antennas. One desktop mill takes only 4 × 6 in (102 × 152 mm) |
| Professional mechanical and laser machines | spacing down to 2 mil (0.05 mm) | With added equipment also plated vias, multilayer boards and mask |

<!-- rule: DFM-31 -->
### Pitfall: The Layout Tool Does Not Know the Copper Weight
- **Action**: After every change of the stackup, review the trace, space and plane gap rules by hand for each layer whose copper changed. A clean DRC does not show that the copper can be etched.
- **Conditions**: Layout software checks the numbers you entered. It does not compare them with the copper thickness. Example: a late change to 2 oz for more current.
- **How to Check**: The rule set of each layer notes the copper weight it was made for, and that weight equals the one in the released stackup.

## Related Topics

- [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md): spacing for voltage, isolation gaps, copper to edge, holes and hardware.
- [layout-setup-and-routing-strategy.md](./layout-setup-and-routing-strategy.md): default widths, design-rule setup, corners.
- [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md): drill, pad, ring, hole shadow, aspect ratio, teardrops.
- [stackup-and-materials.md](./stackup-and-materials.md): copper weights, finished copper, balance.
- [fabrication-cost-and-yield.md](./fabrication-cost-and-yield.md): price, yield, choice of fab.
- [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md): HDI trace and space.
- [panelization-and-board-outline.md](./panelization-and-board-outline.md): panels, routed outlines, cutouts.
- [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md): solder mask openings, silkscreen limits, pads.
- [fab-assembly-release-and-reviews.md](./fab-assembly-release-and-reviews.md): wording of fabrication notes.

## Not Covered Here

- Current limits by fab class; the tiers here are years old. Use the fab's current table.
- Trace and space for heavy copper by layer type, foil and plating (DFM-03 is one general table). Use the fab's design rules.
- Copper thickness against pitch for your fab (DFM-11 shows one sample). Ask for its plot.
- How much a fab widens lines for etching, and the trace-to-space ratio in a fixed pitch. Use the fab's design rules.
- A percentage limit for copper density, and size and pitch of thieving pads. Let the fab place them.
- The smallest angle, sliver or pinhole. Use the fab's CAM checks.

## Quick Review Checklist

- [ ] The fab's limits are recorded with name and date; the design rules are at or above them, apart from exceptions the fab confirmed (DFM-01)
- [ ] No trace or space below 6 mil without a written reason and the fab's confirmation. For volume, production evidence below 5 mil trace width (DFM-02)
- [ ] Trace, space, plane gap and copper web of each layer fit its copper by the fab's value, or by the defaults of DFM-03 until it answers (DFM-03, DFM-31)
- [ ] Beyond advanced limits, production examples or documented prototype-only acceptance of cost and delay risk (DFM-04, DFM-28)
- [ ] For a low-cost board, every paid option in the order form has a reason (DFM-05)
- [ ] Minimum width and space occur only where pins, neighbors or obstacles force them, or where a controlled impedance or a differential pair sets them (DFM-06)
- [ ] Each fine-pitch part and via field fits all traces, both pad gaps and intervening gaps. At fixed fine pitch, etched spaces exceed trace width unless very thin resist permits equality. At that pitch pattern plating uses roughly equal trace and space (DFM-07)
- [ ] No fine-pitch escapes or signals of default width on copper above 1 oz unless the table or the fab allows it (DFM-08)
- [ ] Resist and imaging are agreed with the fab for lines below about 4 mil, the copper route for lines of about 3 mil and less (DFM-09, DFM-10, DFM-13)
- [ ] The plating method is known, and the finest outer traces fit the finished surface copper (DFM-11, DFM-12)
- [ ] The top width of near-minimum traces is calculated and accepted (DFM-14)
- [ ] The notes say "finished width", give one tolerance per net class, and name minimum or overall width (DFM-15, DFM-16, DFM-17)
- [ ] Press-fit holes and controlled outer traces are not isolated in empty areas, or thieving or the fab's thickness data covers them (DFM-18, DFM-19)
- [ ] Notes allow or forbid thieving. Default projected edge spacing is 100 mil to copper (50 mil to fiducials only by agreement), 50 mil to unplated holes without hardware. Respect mounting hardware, edge and cut-line keepouts. Never overlap traces directly beneath or enter isolation gaps, creepage paths, voltage gaps or antenna keepouts (DFM-19)
- [ ] Large empty areas on planes are filled or reported to the fab, isolation gaps and antenna areas stay empty, and no wide solid border repeats on every layer without a stated purpose (DFM-20)
- [ ] No acute gaps at pads, copper slivers or purposeless pinholes remain (DFM-21)
- [ ] The fab's registration value is known and used in the pad and antipad sizes (DFM-23, DFM-24)
- [ ] The smallest drill passes the 17 × diameter check for at least one board, or the fab has confirmed peck drilling or another method (DFM-25)
- [ ] Each drill size below 0.30 mm is needed, and holes above 3.175 mm, countersinks and late-drilled holes are cleared with the fab (DFM-26, DFM-27)
- [ ] No review comment asks for changes to 90-degree corners because of acid traps (DFM-29)
- [ ] An in-house board keeps the limits of its process and needs no plated holes, unless the process makes them (DFM-30)
