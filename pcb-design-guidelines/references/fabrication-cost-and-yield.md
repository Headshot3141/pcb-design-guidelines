# Fabrication Cost and Yield

## When to Read This

- You want to know what makes a board expensive, and which value you can relax to save money.
- You must choose between more layers, a larger board and finer lines.
- A tolerance, copper weight, hole size or special feature is about to go on the drawing, and you want its price.
- You want to compare two layouts by complexity, expected yield and price before asking for quotes.
- You are choosing a fab, checking its claims, or deciding which certifications to ask for.

Terms: **baseline** = the choice that adds nothing to the fab's standard price. **First-pass yield** = the share of boards that pass electrical test without repair. **Cost effect** = the change of the total board cost in percent against the baseline.

All cost effects in this file come from one undated handbook cost model unless a rule says otherwise. Use them to rank choices, then get a quote.

Where to start:
- Making a board cheaper: CST-04, then the rule of each driver that applies (CST-05 to CST-20).
- Layers, area or finer lines: CST-07 to CST-11.
- Comparing two layouts by calculation: CST-06, CST-21 to CST-23.
- Choosing a fab: CST-25 to CST-30.

## Core Rules & Quantitative Guidelines

<!-- rule: CST-01 -->
### Decide Cost Before Detailed Layout
- **Action**: Settle layer count, board size, via types, trace and space class, laminate and tolerances with the fab before detailed placement and routing. Weigh board, assembly, test and repair cost together.
- **Limit / Target** (rule of thumb): About 60% of the manufacturing cost is fixed when only 35% of the design effort is spent. One older study puts 75% of the recurring manufacturing cost down to the drawing and the specifications. The factory controls only the rest.
- **Conditions**: Applying design for manufacture and assembly from the start has cut assembly cost by up to 35% and board cost by up to 25%. These are best cases. A design change costs more at every stage up to prototype manufacturing, so do not count on late trial and error or repeated quotes to lower the price.
- **Exceptions / Trade-offs**: A one-off prototype on a low-cost service needs only CST-09 and the fab's free options in [dfm-and-fabrication.md](./dfm-and-fabrication.md).
- **How to Check**: Before placement is frozen, the design file lists each choice named above, its reason, and the date on which the fab's engineering or tooling team commented on it.

| End of stage | Manufacturing cost fixed (approx.) | Design cost spent (approx.) |
| :--- | :--- | :--- |
| Product planning | 20% | 13% |
| System design | 48% | 23% |
| Physical design concepts | 69% | 40% |
| Detailed design | 80% | 72% |
| Manufacturing links | 89% | 88% |
| Prototype | 97% | 100% |

<!-- rule: CST-02 -->
### What the Price Is Made Of
- **Action**: Judge every layout choice by three effects: material, process steps and first-pass yield. These are the parts of the price you control.
- **Limit / Target** (calculation): Design-dependent cost = (direct material + process cost before scrap) / first-pass yield. Price = design-dependent cost + design-independent cost + profit.
- **Conditions**: Material is copper foil, prepreg, clad cores and solder mask, and follows from board area, laminate type, number of layers and number of prepreg plies. Laminate is the largest part. Plated metal is negligible except gold.
- **Exceptions / Trade-offs**: Yield counts so much because boards are hard to rework and many customers want failed boards scrapped, not repaired, so the fab starts more panels. Assemblies can be repaired, but the labor and parts are usually passed on to you.
- **How to Check**: For each proposed change write down its effect on material, steps and yield. Calculated example: at equal material and process cost, a yield of 75% instead of 90% raises the cost by 20%.

<!-- rule: CST-03 -->
### Stay Inside the Fab's Standard Price Matrix
- **Action**: Keep laminate, outer finish, smallest trace and smallest hole within the fab's standard set. Follow its recommended rules and tolerances also when time matters.
- **Limit / Target** (fab capability): A standard design can usually be made in a couple of days, sometimes in one. Complex designs can take weeks.
- **Conditions**: Fabs quote from a matrix of board size and layer count that assumes these standard features. Anything else is a price adder or a separate price model.
- **Exceptions / Trade-offs**: Rarely used processes cost more per board, because their yearly cost is spread over fewer units. Example: a process that costs $100,000 a year adds $10 to each of 10,000 units.
- **How to Check**: Ask the fab which laminate, finish, trace, space, drill and tolerances its standard price assumes. List each item of the design outside that set, with its adder and its reason.

<!-- rule: CST-04 -->
### Rank the Cost Drivers
- **Action**: Go through the table from top to bottom and relax the first item that the circuit does not need. Ask the fab for its own fabrication complexity matrix, which gives cost points to each choice, and rank with that when you can get it.
- **Limit / Target** (rule of thumb): The order follows the highest cost class of each factor in one company's matrix for an 18 × 24 in (457 × 610 mm) panel. The points are left out, because the published table contradicts itself.
- **Conditions**: The matrix counts what the fab charges for a feature. Yield is divided in separately (CST-23), so a factor that acts mainly through yield, such as trace width, ranks low here and still costs a lot (CST-10).
- **Exceptions / Trade-offs**:
  - Boards per panel is not a row, because points count per panel. It divides everything, so check it first: [panelization-and-board-outline.md](./panelization-and-board-outline.md).
  - Do not add up the percentages of the linked tables. Each comes from changing one factor, while yield losses of several factors build on each other (CST-31).
- **How to Check**: Fill in the baseline column for your board. For each row that is off the baseline there is a reason, or the row is changed.

| Rank | Driver | Baseline or cheap class | Details |
| :--- | :--- | :--- | :--- |
| 1 | Holes per panel | Fewest holes | CST-17 |
| 2 | Layer count | 2, then 4 | CST-07 |
| 3 | Smallest hole | 13 mil (0.33 mm) and larger | CST-15 |
| 4 | Laminate | FR-4; CEM-3 is slightly cheaper. Polyimide is the dearest of the four classes in this matrix; cyanate ester and, on multilayers, aramid cost more still | [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md) |
| 5 | Impedance tolerance | None; ±10% where needed; ±5% costs far more | [impedance-control.md](./impedance-control.md) |
| 6 | Finish | Organic coating cheapest, nickel/gold dearest | [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md) |
| 7 | Gold edge fingers | None; each side with fingers adds | [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md) |
| 8 | Annular ring | 7 mil (0.18 mm) or more; 6 mil (0.15 mm) where the fab lists it as free | CST-16 |
| 9 | Trace and space | 6/6 mil (0.15 mm) or more | CST-10 |
| 9 | Solder mask | Liquid mask is cheaper than dry film, one side cheaper than two | [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md) |
| not ranked | Board thickness | 62 mil (1.57 mm) or thinner | [stackup-and-materials.md](./stackup-and-materials.md) |
| not ranked | Thickness and hole tolerance, copper weight, lamination cycles | - | CST-12 to CST-14, CST-18 |

<!-- rule: CST-05 -->
### Special Features: Pay Once or Not at All
- **Action**: Leave out every special step in the table unless the design needs it. Once one is needed, use it wherever it helps, because more of the same usually costs nothing extra.
- **Limit / Target** (fab capability): One blind via costs the same as 100 between the same two layers. The increase comes with the step from none to the first.
- **Conditions**: True for features that add a process step: HDI, blind and buried vias, microvias, plugged vias, thicker copper.
- **Exceptions / Trade-offs**:
  - A blind or buried via on another layer pair is a new step.
  - Ordinary drilled holes are not free: drilling is paid by machine time (CST-17).
  - A very fine trace width sets the price class once, but yield keeps falling with the length you route at it (CST-19).
  - One-time charges for setup and simple tooling can be added to the first order or spread over several.
- **How to Check**: Search the drawing, notes and drill table for each item of the table. Every hit has a reason. For a feature used only a few times, try to remove all of them.

| Kind of extra | Examples |
| :--- | :--- |
| Extra or repeated process step | Blind and buried vias, hole plugging, beveling or chamfering, countersinks, V-scoring, plated edges, plated slots, assembly on both sides (at least two passes of placement and reflow) |
| Tighter control | Narrow tolerance on board thickness, on hole size, or on impedance |
| Manual work, always dearer than automatic | Manual taping or masking, separating boards by hand, hand placement of parts that no placement machine can load |

V-scoring can need extra registration holes in the panel. Countersinks are normally made before the boards are separated, chamfers afterwards on another machine.

<!-- rule: CST-06 -->
### Compare Layouts of the Same Circuit
- **Action**: Sketch at least two solutions for a board that will be built in volume, for example fewer layers with more vias and finer lines against more layers with coarse lines. Choose the one with the lowest overall cost that meets the electrical needs.
- **Limit / Target** (measured example): The same schematic of 50 parts and 182 signal nets fitted a 24.56 in² (158 cm²) board in three ways, see the table. The source does not name the cheapest.
- **Conditions**: Compare board area, boards per panel, layers, holes, smallest trace and space, smallest drill, complexity (CST-21) and price index (CST-23).
- **Exceptions / Trade-offs**: Do not rely on one round of quotes. A price also reflects the market and how much the supplier wants the order. In a second example a consumer board went from six to four layers, 1,655 to 1,156 holes and 8 to 12 mil traces (0.20 to 0.30 mm), after several small ICs were merged into one device. The smaller outline gave eight boards per panel instead of six. Predicted yield rose and price fell; the source's figures for price are inconsistent and left out.
- **How to Check**: The design file has a table with these items for each alternative, and quotes from at least two fabs for the last two candidates.

| | Design 1 | Design 2 | Design 3 |
| :--- | :--- | :--- | :--- |
| Layers | 6 | 4 | 4 |
| Trace/space | 12/12 mil (0.30 mm) | 8/7 mil (0.20/0.18 mm) | 6/6 mil (0.15 mm) |
| Vias | 130 | 270 | 234 |
| All holes | 791 | 931 | 895 |
| Trace length | 412 in (10.5 m) | 467 in (11.8 m) | 412 in (10.5 m) |

<!-- rule: CST-07 -->
### Cost of Layers
- **Action**: Use the fewest layers that carry the routing and keep the return planes, and add layers in pairs. For planning take the row of the table. For more than six layers, and before any decision, get a quote.
- **Limit / Target** (rule of thumb, relative board price, two layers = 1): See the table.
- **Conditions**: Every pair adds material, inner layer imaging, etching and inspection, and more chances for defects. Price per area climbs faster and faster with the layer count.
- **Exceptions / Trade-offs**:
  - The sources disagree most on the first step. At one time four layers cost only 20% more than two in Asia, and 75% more in North America. Two sources simply say double. At low-cost prototype services the smallest order was 3.5 to 10 times dearer (undated). Default for planning: double.
  - In Asia the step from four to six was the large one (75%); in North America it was 43%.
  - Too few layers can cost more than they save, because of the EMI fixes that follow. The lower limit is in [stackup-and-materials.md](./stackup-and-materials.md).
  - If all signals need controlled impedance, each added signal layer brings a plane with it, so it counts double.
- **How to Check**: Each layer pair above two has a named reason. The quote shows the price with one pair less, unless the return planes forbid it.

| Layers | Planning values of two sources | Cost study, Asia | Cost study, North America | Chinese volume prices per area, July 2012 |
| :--- | :--- | :--- | :--- | :--- |
| 4 | 2 | 1.2 | 1.75 | 1.3 |
| 6 | 3 | 2.1 | 2.5 | 2.1 to 2.2 |
| 8 | 4 (one source) | 2.8 | 3.3 | 2.9 to 3.0 |
| 10 | - | 3.7 | 4.3 to 4.4 | 3.8 to 4.2 |
| 12 | - | 4.8 | 5.5 to 5.8 | 4.8 to 5.5 |
| 14 | - | - | - | 6 to 7 |
| 16 | - | - | - | 8.3 to 9 |

Added cost of each step in the cost study (Asia / North America): 2 to 4 layers 20% / 75%, 4 to 6 75% / 43%, 6 to 8 33% / 33%, 8 to 10 32% / 30%, 10 to 12 30% / 28%.

<!-- rule: CST-08 -->
### Before Adding a Layer Pair
- **Action**: When routing room runs out, price two alternatives before you add layers: a larger board, and a finer trace pitch that the fab still makes at high yield.
- **Limit / Target** (rule of thumb): In most cases the extra layers cost more than the extra area.
- **Conditions**: The larger board needs a free outline, with no card cage or enclosure that fixes it. Finer pitch pays only inside the range where the fab's yield is high; beyond it, yield drops sharply.
- **Exceptions / Trade-offs**:
  - A larger board can lose a row of boards on the panel or cross a price step (CST-09). Then the layers may be cheaper.
  - If the board has run out of via sites, more signal layers do not help either. Compare buried vias or HDI: [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md).
  - Do not over-specify the other way: spare layers and finer rules chosen to save layout time cost money too, see [layout-setup-and-routing-strategy.md](./layout-setup-and-routing-strategy.md).
- **How to Check**: Compare prices per good board for a larger board, finer pitch and two more layers, or document why an option is infeasible. Recount board positions for each outline. Divide a yield-inclusive panel quote by the good boards it covers, with no further yield adjustment. Divide pre-yield material and process cost per panel by (positions × first-pass yield fraction) before adding other costs and profit (CST-02). Verify quote basis or leave the comparison unverified.

<!-- rule: CST-09 -->
### Board Size Step at Low-Cost Fabs
- **Action**: For prototypes at a low-cost fab keep both sides of the outline below the fab's cheapest size. If nothing else sets the size, 3.5 × 2 in (89 × 51 mm), the size of a business card, is convenient.
- **Limit / Target** (fab capability, undated; confirm with your fab): Below 100 × 100 mm (3.94 × 3.94 in). Draw at most 3.9 × 3.9 in (99 × 99 mm); 3.8 × 3.8 in (96.5 × 96.5 mm) is safer. Above the step the price went from about $1 to more than $10 per board.
- **Conditions**: Small orders priced by size class. Exceeding the limit on one side is enough to pay more.
- **Exceptions / Trade-offs**: In series production compare the number of boards per production panel instead: [panelization-and-board-outline.md](./panelization-and-board-outline.md).
- **How to Check**: Measure the outline in the fabrication data. If one side exceeds the limit, enter the size in the fab's order form once as drawn and once below the limit, and compare prices.

<!-- rule: CST-10 -->
### Cost of Trace Width and Spacing
- **Action**: Keep trace and space at 6/6 mil (0.15 mm) or wider on every layer. Where finer lines are unavoidable, put them on inner layers rather than outer ones. Go to 4/4 mil (0.10 mm) or below only when it saves enough layers (CST-11).
- **Limit / Target** (fab capability, cost effect on a multilayer board; confirm with your fab): See the table.
- **Conditions**: The smallest value on the layer counts. Narrow lines need tighter control of imaging and etching, and the fab starts extra panels to cover scrap.
- **Exceptions / Trade-offs**:
  - Wider than 8/8 mil saves almost nothing. Use spare room for spacing.
  - Other figures differ. One source gives 5 mil trace and 6 mil space as an example of the limit without extra cost, and says the fab may add 10% or more below it. An older chart puts 3 mil lines at about 2 to 3 times the price of 6 mil lines. At one low-cost fab a prototype order rose from $5 to $40 at 5/5 mil. Default: the table for ranking, the quote for the decision.
  - Which widths fabs can make, also by copper weight, is in [dfm-and-fabrication.md](./dfm-and-fabrication.md).
- **How to Check**: DRC report of the smallest width and space per layer. For each layer below 6/6 mil, a quote with and without it.

| Trace/space | Inner layers | Outer layers |
| :--- | :--- | :--- |
| 10/10 mil (0.25 mm) | −2% | −2% |
| 8/8 mil (0.20 mm) | −1% | 0% |
| 6/6 mil (0.15 mm) | 0% | 0% |
| 5/5 mil (0.13 mm) | +3% | +6% |
| 4/4 mil (0.10 mm) | +8% | +17% |
| 3/3 mil (0.08 mm) | +20% | +32% |
| 2/2 mil (0.05 mm) | +30% | - |

<!-- rule: CST-11 -->
### Finer Lines Against More Layers
- **Action**: Go to finer lines when they remove signal layers and the fab shows that it holds its yield at that width. Avoid 3 mil (0.08 mm) traces on boards with a high layer count, where their surcharge is largest. Use 4 mil (0.10 mm) there only when the comparison below shows a gain.
- **Limit / Target** (rule of thumb): At equal wiring density and equal yield, board cost is almost linear with layer count, see the table. Halving the trace from 6 to 3 mil halved the signal layers.
- **Conditions**: The table is one calculated example: 6 × 8 in (152 × 203 mm) board, large quantity, yield held at 65 to 68% in every row. Below 5 mil yield normally falls quickly, so the first two rows count only if the fab keeps its yield.
- **Exceptions / Trade-offs**: Saving one layer pair usually pays for 4/4 mil (CST-07, CST-10). The older chart suggests saving about two to four layers from 6 to 4 mil, four to seven from 6 to 3 mil. Unless quotes show savings, plan to remove at least four pairs (eight layers) at 3 mil and two pairs (four layers) otherwise.
- **How to Check**: Compare layers, minimum width and fab yield for both versions. Get quotes for smaller layer savings. Above eight layers at 4 mil or finer, compare a third option with wider lines or HDI.

| Trace–space | Total layers | Signal layers | Board cost |
| :--- | :--- | :--- | :--- |
| 3–3 mil | 8 | 4 | 55% |
| 4–4 mil | 10 | 6 | 64% |
| 5–6 mil | 12 | 7 | 77% |
| 5–7 mil | 14 | 8 | 87% |
| 6–6 mil | 16 | 8 | 90% |
| 7–8 mil | 20 | 10 | 100% |

Older price chart, price relative to 6 mil lines at the same layer count (read from the chart, approximate):

| Layers | 3 mil | 4 mil | 5 mil | 7 mil | 10 mil |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 2 to 8 | 1.9 to 2.2 | 1.4 to 1.5 | 1.1 to 1.2 | 0.8 to 0.9 | 0.7 to 0.75 |
| 10 to 14 | 2.3 to 2.5 | 1.4 to 1.5 | 1.1 | 0.8 to 0.9 | 0.6 to 0.7 |
| 18 to 22 | 2.7 to 2.8 | 1.5 to 1.6 | 1.1 to 1.2 | 0.8 | 0.6 |

<!-- rule: CST-12 -->
### Cost of Copper Weight
- **Action**: Use 0.5 oz (17 µm) or 1 oz (34 µm) foil on every layer. Leave this range only for current, resistance, heat or line width, and use the same weight on both sides of a core.
- **Limit / Target** (fab capability, cost effect; confirm with your fab): See the table. Weights are foil weights per square foot.
- **Conditions**: Between 0.5 and 1 oz the price differs by 3% at most; the cheapest pair is 0.5 oz outside and 1 oz inside, or whatever your fab stocks. From 2 oz up the extra is processing. Below 0.5 oz it is lost yield. A core with different weights on its sides, for example 1 oz with 0.5 or 2 oz, needs more process steps.
- **Exceptions / Trade-offs**:
  - The metal itself is cheap. What heavy copper really costs is etching tolerance: small features on that layer must grow ([dfm-and-fabrication.md](./dfm-and-fabrication.md)).
  - Low-cost prototype services can charge several times the price for 2 oz. Which weight to use, and the price of one such order, is in [stackup-and-materials.md](./stackup-and-materials.md).
  - Where two values stand, the source shows two curves and does not explain the second one.
- **How to Check**: The stackup table shows equal weights on both sides of every core, or a reason. Each layer outside 0.5 to 1 oz has a calculation and a quoted adder.

| Foil | Inner layers | Outer, multilayer | Outer, two-layer board |
| :--- | :--- | :--- | :--- |
| 0.25 oz (9 µm) | - | −1 or +3% | +15 or +26% |
| 0.375 oz (13 µm) | - | +3% | +20% |
| 0.5 oz (17 µm) | 0 or +3% | 0% | 0% |
| 1 oz (34 µm) | 0% | +1% | 0% |
| 2 oz (69 µm) | +9% | +5% | +8% |
| 3 oz (103 µm) | +20% | +8% | +13% |
| 4 oz (137 µm) | +28% | - | - |

<!-- rule: CST-13 -->
### Cost of a Tight Board Thickness Tolerance
- **Action**: Give the thickness the widest tolerance the product accepts. If a card guide or edge connector needs a tight one, prefer a board of 62 mil (1.57 mm) or less.
- **Limit / Target** (fab capability, cost effect on four-layer boards; confirm with your fab): Add both tolerance magnitudes to find total range. For example, +4/−3 mil spans 7 mil.
- **Conditions**: The extra grows with the layer count, so expect more than the table above four layers.
- **Exceptions / Trade-offs**: The usual ±10% is a range of about 12 mil at 62 mil, 19 mil at 93 mil and 25 mil at 125 mil, and costs little or nothing extra. On a 31 mil board ±15% gives 9.3 mil, bracketed by +1% and +6%. The normal tolerances are in [stackup-and-materials.md](./stackup-and-materials.md).
- **How to Check**: Bracket cost between adjacent populated rows without interpolation. For gaps, dashes, unsupported boards or brackets allowing both outcomes at the project's cost threshold, leave the decision unverified and request a fab estimate. For example, 9.3 mil is unresolved at a 2% threshold. If the cost increase exceeds the threshold, name the part requiring the tolerance.

| Total range | 31 mil board | 62 mil board | 93 mil board | 125 mil board |
| :--- | :--- | :--- | :--- | :--- |
| 20 mil (0.51 mm) | - | - | - | +1% |
| 18 mil (0.46 mm) | - | - | - | +2% |
| 16 mil (0.41 mm) | - | - | 0% | +6% |
| 12 mil (0.30 mm) | 0% | - | +2% | +9% |
| 10 mil (0.25 mm) | +1% | - | +6% | +28% |
| 8 mil (0.20 mm) | +6% | 0% | +10% | +47% |
| 7 mil (0.18 mm) | +10% | +10% | +24% | +66% |
| 6 mil (0.15 mm) | +19% | +29% | +48% | - |
| 5 mil (0.13 mm) | +38% | - | - | - |

<!-- rule: CST-14 -->
### Cost of a Tight Finished Hole Tolerance
- **Action**: Allow a total range of 5 mil (0.13 mm) or more on every finished hole size. Ask for less only on holes that need it, such as press-fit holes.
- **Limit / Target** (fab capability, cost effect; confirm with your fab): 6 mil (0.15 mm) 0%, 5 mil (0.13 mm) +1%, 4 mil (0.10 mm) +7%, 3 mil (0.08 mm) +12%.
- **Conditions**: Total range = plus + minus: ±3 mil and +2/−4 mil are both 6 mil. Basis: 62 mil (1.57 mm) board, aspect ratio up to 3:1. At 4 mil and below the fab must use panel plating.
- **Exceptions / Trade-offs**: Panel plating also adds copper to the outer layers before etching, which limits fine lines: [dfm-and-fabrication.md](./dfm-and-fabrication.md). So one tight hole size can change the price and the smallest trace of the whole board. Vias without leads can have a wide minus tolerance: [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md). Hole sizes for press-fit pins: [connectors-press-fit-and-hardware.md](./connectors-press-fit-and-hardware.md).
- **How to Check**: Add plus and minus for each line of the drill table. Every line below 5 mil names the connector or part that needs it, and the fab has stated its plating method.

<!-- rule: CST-15 -->
### Cost of Small Drills and High Aspect Ratio
- **Action**: Keep the smallest drill at 13 mil (0.33 mm) or larger on a 62 mil (1.57 mm) board, and the ratio of board thickness to drill at 6:1 or lower. Avoid small vias in thick boards.
- **Limit / Target** (fab capability, cost effect at 62 mil thickness; confirm with your fab): See the tables. A usual 13 mil (0.33 mm) via drill counts as baseline: it is free at low-cost fabs.
- **Conditions**: Drilled diameter, not finished hole. Small bits are fragile, deep narrow holes are hard to plate, and both lower the number of boards drilled in one stack.
- **Exceptions / Trade-offs**: The two tables do not agree. An 8 mil drill in 62 mil is 7.75:1, about +4 to +10% by ratio but +20 to +30% by size. Take the larger. Larger drills than the baseline save almost nothing. How far a fab can go is in [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).
- **How to Check**: Sort the drill table. Take the smallest plated drill, calculate thickness / drill, read both tables. If either shows more than 0%, the reason is density you can point to, or the drill grows.

| Smallest drill | Two-layer board | Multilayer board |
| :--- | :--- | :--- |
| 8 mil (0.20 mm) | +30% | +20% |
| 10 mil (0.25 mm) | +13% | +9% |
| 13.5 mil (0.34 mm) | 0% | 0% |
| 16 mil (0.41 mm) | 0% | 0% |
| 25 mil (0.64 mm) | −2% | 0% |
| 35 mil (0.89 mm) | −2% | −1% |

| Aspect ratio | 1:1 | 2:1 | 3:1 | 4:1 to 6:1 | 7:1 | 8:1 | 9:1 | 10:1 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Cost effect | −15% | −10% | −2% | 0% | +4% | +10% | +15% | +25% |

<!-- rule: CST-16 -->
### Cost of a Small Annular Ring
- **Action**: Draw pads with a ring of 7 mil (0.18 mm) or more per side where there is room. Shrink the ring only where routing needs the space.
- **Limit / Target** (fab capability, cost effect; confirm with your fab): 10 mil (0.25 mm) −2%, 8 and 7 mil (0.20 and 0.18 mm) 0%, 6 mil (0.15 mm) +8%, 5 mil (0.13 mm) +18%, 4 mil (0.10 mm) +24%.
- **Conditions**: The figures contain the yield up to and including drilling. Small rings lose boards when hole and image do not line up.
- **Exceptions / Trade-offs**: At least one low-cost fab lists 6 mil as free, and the default via uses it, so ask for the price at 6 mil before you enlarge pads. A smaller hole in the same pad also widens the ring, but see CST-15. Ring rules and the edge they are measured from: [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).
- **How to Check**: Use (pad diameter − drill diameter) / 2 per padstack for drilling cost. Below 7 mil confirm free pricing or document routing need.

<!-- rule: CST-17 -->
### Hole Count and Drilling Cost
- **Action**: Minimize holes per panel. Favor larger drills and avoid small drills in thick boards.
- **Limit / Target** (calculation): Per drill size, stacks = round up (panels / panels per stack). Physical hits = holes per panel × stacks. Loads = round up (stacks / simultaneous stations). Sum times across loads and drill sizes. Bit cost = (hits / hits per use) × (new bit cost + all resharpening costs) / uses per bit, assuming no breakage. Fragile small bits can cost more. Typical cost ~0.1 cent per hole. Compare per 1,000.
- **Conditions**: Each hole risks opens or shorts. Thickness and small drills limit stack height. For full loads, one panel per stack instead of two doubles hits, time and bit consumption.
- **Exceptions / Trade-offs**: Keep ground, thermal and return vias and decoupling connections. Dozens cost little, thousands per panel matter (CST-04 ranks hole count first).
- **How to Check**: Use the drill file to compare alternatives (holes per board × boards per panel plus panel holes). Confirm stacking for thickness and smallest drill, stations and partial-load times.

Example (replace with fab data): 120 panels × 17,675 holes, two panels per stack, four stacks per load. For the 13.5 mil drill, 60 stacks × 7,000 = 420,000 hits, 15 loads × 1.12 h = 16.80 h. With 121 panels: 61 stacks (last single), 427,000 hits, 16 loads (last one station), 17.92 h if unchanged time per load. The original job costs $14.21/panel, $0.80/1,000 holes. Labor costs most, then bits, then overhead. Two smallest drills take 70% of machine time.

| Drill | Holes per panel | Machine time | Hits per bit use | Bit cost, all panels |
| :--- | :--- | :--- | :--- | :--- |
| 13.5 mil (0.34 mm) | 7,000 | 16.80 h | 1,000 | $245.00 |
| 16 mil (0.41 mm) | 5,000 | 12.00 h | 1,000 | $170.00 |
| 22.5 mil (0.57 mm) | 3,125 | 7.20 h | 1,250 | $71.25 |
| 35 mil (0.89 mm) | 1,500 | 2.85 h | 1,500 | $28.50 |
| 52 mil (1.32 mm) | 800 | 1.50 h | 2,000 | $10.32 |
| 70 mil (1.78 mm) | 250 | 0.60 h | 2,500 | $2.76 |

<!-- rule: CST-18 -->
### Lamination Cycles and Build-Up Layers
- **Action**: Keep the number of lamination cycles as low as the vias allow. On HDI boards use no more build-up layers than the fanout needs.
- **Conditions**: Buried and most blind via structures need sequential lamination, and often a separate drill and plate process for each sub-board. Pressing is one of the longest operations. High layer count and thick boards are also pressed with fewer boards per opening.
- **Exceptions / Trade-offs**: Yield loss accumulates with each build-up layer, and each layer must lie flat enough for the next image. HDI can still be cheaper than many through-hole layers; relative prices are in [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md). Which blind vias avoid an extra cycle, and what buried vias add: [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md). Filled and capped vias: [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md).
- **How to Check**: Let the fab state the number of press cycles and drill and plate runs for your via spans. Remove one span or build-up layer on paper and ask for the price again.

<!-- rule: CST-19 -->
### Yield Falls With the Length of Fine Lines
- **Action**: Limit the total length routed at minimum width and at minimum spacing, not only the minimum values. Treat opens and shorts as the main yield risk of the layout.
- **Limit / Target** (rule of thumb): If a length L of critical line gives the yield Y, then k times that length gives Y^k. Calculated example: 95% at 1,000 in (25 m) becomes 60% at 10,000 in (254 m). Two of the published charts fall faster at long lengths, so take Y^k as the favorable case.
- **Conditions**: Defects are assumed to be spread at random along the lines, so yield = e^(−ν × L), with ν the defects per length. ν rises as the pitch shrinks and differs widely between fabs. Total yield = this value × the yield of all other processes. Besides width and spacing, holes, annular rings and fine-pitch parts cause yield loss.
- **Exceptions / Trade-offs**:
  - The published charts agree on the trend but differ widely in absolute yield, so no table is given. Between 2 and 5 mil (0.05 and 0.13 mm) trace width, each extra mil (0.025 mm) allows about 4 to 10 times the length at the same yield. Between 2 and 6 mil (0.05 and 0.15 mm) spacing, each extra 2 mil (0.05 mm) allows 4 times the length or more.
  - Below 5 mil (0.13 mm) the length a fab can make at good yield shrinks quickly.
  - How to spread and widen traces after routing is in [dfm-and-fabrication.md](./dfm-and-fabrication.md).
- **How to Check**: Report the trace length at minimum width, and the parallel length at minimum spacing, for each layer. Try the layout with the minimum used only in pin fields, and compare the two sums. For series production below 5 mil ask the fab for its yield at your length.

<!-- rule: CST-20 -->
### Inner Layers That Need No Inspection
- **Action**: Where density allows, keep inner layer traces and spaces at or above the width the fab makes at 100% yield. Then ask it to price the layers without inspection.
- **Limit / Target** (example case, not measured): If a fab has 100% inner layer yield at 8/8 mil (0.20 mm), a design at 8 mil or more may need no inspection. Get your own fab's figure.
- **Exceptions / Trade-offs**: The fab decides whether inspection can be dropped, from its process and the layer. Do not count the saving before it confirms.
- **How to Check**: Compare the smallest trace and space on each inner layer with the 100% figure of the fab. The quote says whether these layers are inspected.

<!-- rule: CST-21 -->
### Complexity Index of a Board
- **Action**: Calculate the complexity index CI for each layout alternative, always with the same formula and units, and prefer the lower one. Change the layer count first (third power), then the hole count and the smallest hole (second power each).
- **Limit / Target** (calculation): CI = area × (holes / area)² × layers³ × (thickness / hole) / (trace × ring × hole)
- **Conditions**: Area = one face in in². Count all drilled holes including blind and buried, and all copper layers. In mil use board thickness, minimum trace width, smallest finished hole and minimum ring across vias. CI ring = (via pad diameter − its finished hole diameter) / 2. CST-16 uses drill diameter for drilling cost.
- **Exceptions / Trade-offs**:
  - The source prints the formula without thickness / hole, but the index values of all 13 boards in CST-22 and the constants fitted to them contain it. It also gives indexes below 100 on another, unexplained scale. Never compare indexes calculated in different ways.
  - At the same number of holes, a larger board has a lower index, because area cancels out once. The index does not see boards per panel, copper weight, tolerances, finish or laminate, so judge those separately (CST-04).
- **How to Check**: Recalculate this example: 105.9 in², 4,842 holes (45.7 per in²), 6 layers, 82.7 mil thick, 6 mil trace, 4 mil ring, 12 mil hole. CI = 1.14 × 10⁶. Then calculate yours.

Calculated effect of single changes:

| Change | CI is multiplied by |
| :--- | :--- |
| 8 to 6 layers | 0.42 |
| 6 to 4 layers | 0.30 |
| 20% fewer holes | 0.64 |
| Smallest hole 8 to 12 mil | 0.44 |
| Smallest ring 4 to 5 mil | 0.80 |
| Smallest trace 5 to 6 mil | 0.83 |
| Area +20%, same holes | 0.83 |

<!-- rule: CST-22 -->
### First-Pass Yield From the Complexity Index
- **Action**: Ask the fab for its two yield constants A and B, or for its yield curve, and read the expected first-pass yield at your index. Without them use the index only to rank layouts.
- **Limit / Target** (calculation): Yield in % = 100 / exp[(log₁₀(CI) / A)^B]. A shifts the curve to higher complexity, B makes it steeper. Some printed versions divide by A inside the logarithm; only this form reproduces the published curves and data.
- **Conditions**: The constants describe one fab. It fits them by regression to 10 to 15 boards in production, with low, medium and high complexity, and at least 10 runs each. Yield is taken at electrical test without repair.
- **Exceptions / Trade-offs**: The curve is flat for simple boards and steep near its bend, so the same added complexity costs little on the one and much on the other. It gives the most likely value. A single lot can differ widely through handling, operators and machine condition.
- **How to Check**: Put the fab's constants and one of its running boards into the formula, and compare with that board's average yield over at least 10 runs. If the result misses it by more than a few points, the constants may be out of date or belong to another index formula: ask (CST-21).

Calculated yield for published constants. The first row fits measured boards with CI from 3 × 10³ to 10⁷; its value at 10⁸ is an extrapolation of that fit:

| Constants | CI 10⁴ | 10⁵ | 10⁶ | 10⁷ | 10⁸ | 10¹⁰ | 10¹² |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| A 12.57, B 3.17 (measured boards) | 97% | 95% | 91% | 86% | 79% | - | - |
| A 12.5, B 7 | 100% | 100% | 99% | 98% | 96% | 81% | 47% |
| A 11.5, B 7 | 100% | 100% | 99% | 97% | 92% | 69% | 26% |
| A 10.5, B 7 | 100% | 99% | 98% | 94% | 86% | 49% | 8% |
| A 11.5, B 9 (one company's own) | 100% | 100% | 100% | 99% | 96% | 75% | 23% |
| A 11.5, B 5 | 99% | 98% | 96% | 92% | 85% | 61% | 29% |

Measured boards of one fab, average of 10 runs each (undated). Trace, ring and hole are the smallest values:

| Layers | Size (in) | Holes per in² | Thickness (mil) | Trace / ring / hole (mil) | CI | Yield |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 4 | 1.25 × 2.66 | 66.2 | 32.0 | 7 / 8 / 14 | 2.72 × 10³ | 99.0% |
| 4 | 5.38 × 5.67 | 36.7 | 55.1 | 7 / 5 / 18 | 1.27 × 10⁴ | 95.0% |
| 4 | 6.05 × 1.09 | 57.5 | 46.2 | 6 / 5 / 12 | 1.49 × 10⁴ | 95.2% |
| 6 | 6.05 × 1.455 | 62.9 | 50.0 | 6 / 5 / 14 | 6.40 × 10⁴ | 94.6% |
| 6 | 6.05 × 1.41 | 101.8 | 50.0 | 6 / 5 / 14 | 1.62 × 10⁵ | 94.3% |
| 6 | 5.21 × 4.33 | 68.2 | 72.4 | 6 / 5 / 10 | 5.46 × 10⁵ | 92.5% |
| 6 | 11.5 × 9.21 | 45.7 | 82.7 | 6 / 4 / 12 | 1.14 × 10⁶ | 90.0% |
| 8 | 11.5 × 8.9 | 31.4 | 62.0 | 5 / 5 / 8 | 2.01 × 10⁶ | 88.2% |
| 8 | 7.24 × 11.46 | 63.6 | 61.9 | 5 / 5 / 14 | 2.17 × 10⁶ | 87.5% |
| 12 | 9.6 × 10.37 | 49.9 | 47.0 | 5 / 5 / 13 | 4.77 × 10⁶ | 87.7% |
| 10 | 11.79 × 9.49 | 53.9 | 62.0 | 5 / 5 / 12 | 5.60 × 10⁶ | 87.0% |
| 8 | 11.46 × 6.51 | 80.6 | 61.9 | 6 / 5 / 8 | 8.00 × 10⁶ | 87.1% |
| 12 | 12.78 × 4.2 | 75.2 | 62.0 | 6 / 5 / 10 | 1.08 × 10⁷ | 85.1% |

<!-- rule: CST-23 -->
### Price Index for Comparing Designs
- **Action**: Compare each design's fab cost points after adjusting for first-pass yield once. Poor yield can outweigh fewer points.
- **Limit / Target** (calculation): Price index = pre-yield points per panel / first-pass yield as a fraction. Per board: divide by the boards per panel.
- **Conditions**: Points are the fab's real charges, divided by the smallest charge that is not zero. They cover board size and count per panel, layers, laminate, trace and space, hole count, smallest hole, solder mask and silkscreen, finish, gold contacts, and special features. They hold for one fab, one panel size and one assumed volume.
- **Exceptions / Trade-offs**: Use the index to rank, not to predict a price. The published conversion to a price in percent disagrees with its own examples, and the published point tables have reversed limits, so neither is given here.
- **How to Check**: Calculate the index for the present design and for one alternative with the points of the same fab and date. Confirm the ranking with quotes. Calculated example: equal points at 90% and 75% yield differ by 20% in index.

<!-- rule: CST-24 -->
### Producibility Score When No Data Exist
- **Action**: If no fab data are available, let design and manufacturing agree on a simple score and use it for all designs. Do not send a design out without any review.
- **Limit / Target** (rule of thumb): Score = sum over all factors of coefficient × weighting. The weighting runs from 1 (easy to make) to 100 (impossible today), so a lower score is better.
- **Conditions**: Order of preference: measured data (can take months), then an agreed score (one or two days of work for a small group), then expert opinion, then nothing.
- **Exceptions / Trade-offs**: The score means nothing by itself. Calibrate it on your own earlier products of the same type: stay near the scores of those that ran smoothly and below those that caused trouble. The source words this the other way round, which contradicts its own scale. For bare boards prefer CST-21, because the factors multiply and a sum does not show that.
- **How to Check**: Score two or three earlier boards first. If the troublesome one does not come out higher, correct the coefficients. Then score the new design.

Steps:
1. List the factors, for example board size, number of holes, smallest trace, smallest drill.
2. Rank them by vote or in pairs. Divide by the smallest value that is not zero; the results are the coefficients.
3. Agree which value of each factor means 1, 25, 50, 75 and 100.
4. Calculate. Example: board size 1.5 × 36, holes 3.0 × 18, trace 4.0 × 31 gives 54 + 54 + 124 = 232.

Example of a weighting scale for the smallest drill (illustration only, no capability table): 50 mil (1.27 mm) = 1, 22 mil (0.56 mm) = about 25, 18 mil (0.46 mm) = about 35, 11 mil (0.28 mm) = 50, 1 mil (0.025 mm) = 100.

<!-- rule: CST-25 -->
### Ask More Than One Fab Early
- **Action**: Discuss stackup, via spans and drill sizes with at least two fabs before layout, and again when they change. Ask each what it would change to make the board cheaper.
- **Conditions**: Changes that mean nothing to you can matter a lot to the fab. In a ten-layer example, a second fab proposed making some vias larger so that they could be drilled mechanically instead of by laser, which saved a significant amount.
- **Exceptions / Trade-offs**:
  - For a simple board inside the free options of a low-cost fab, its web page answers the questions.
  - Compare fabs by the whole cost of a board, not by its price. A failed board also costs its parts, troubleshooting and delay. If one of several equally capable fabs is noticeably cheaper, expect shortcuts, or a price that rises later. A fab far more capable than the board needs costs too much as well.
- **How to Check**: The file holds the written comments of two fabs on the same stackup and via table. Each proposal is accepted, or rejected with a reason.

<!-- rule: CST-26 -->
### Match the Fab to the Board
- **Action**: Send simple boards to a low-cost service, and boards with special needs to a high-performance fab. Decide before layout, because the limits differ.
- **Limit / Target** (fab capability, service lists of one source; look up the current ones): See the table.
- **Conditions**: Low-cost services do not take unusual or very sensitive work. For halogen-free, non-dicy, lead-free-compatible or polyimide laminates, choose a fab that has a developed process for that material. Experience with standard FR-4 does not carry over, because hole preparation, pressing, drilling and inner layer bonding differ.
- **Exceptions / Trade-offs**: A barebones 24-hour service can be right for a first trial of a two-layer circuit.
- **How to Check**: Compare the design with each row. One need from the last row rules out a low-cost service unless its list offers it. For special laminates ask for boards made with the same material.

| Item | Low-cost services |
| :--- | :--- |
| Best fit | Simple two- or four-layer boards |
| Layers offered | Mostly 1, 2, 4 and 6; one goes to 14 |
| Laminate | FR-4; one uses FR408 for four layers, good enough for some RF work |
| Flex | At some |
| Barebones 24-hour service | 2 layers, limited size, no solder mask, no silkscreen |
| Needs a high-performance fab | Blind vias, particular copper weights, very small trace widths, other special requirements |

<!-- rule: CST-27 -->
### Evidence for Capability Claims
- **Action**: Before a first order with special features or for volume, ask the fab for proof that it builds this type of board. Do not accept its own statement alone.
- **Limit / Target** (standard value): IPC-1710 is the format for the self-declaration. Support it with sample boards or test data. IPC also lists fabs whose products were tested and inspected to standards such as IPC-6012 and IPC-A-600.
- **Conditions**: A self-declaration can contain claims that nobody has checked. The more complex the board, the more a visit is worth: see boards of your type running through production, and talk to their customers. Fabs that build such boards routinely also give the best design advice. Boards on display prove nothing, because they are often rejects with hidden defects. Watch the quality of a fab's deliveries and survey it again from time to time, because people and capability change. If a contract manufacturer buys the boards, do not leave the choice of the fab to it alone.
- **Exceptions / Trade-offs**: For a simple prototype the least check is to inspect the boards you get (CST-28).
- **How to Check**: The file holds the declaration, and samples or test data for a board of similar layers, lines and holes. If the fab claims an IPC class, there is evidence for that class. What the classes demand is in [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md).

<!-- rule: CST-28 -->
### Prototype at the Production Fab
- **Action**: Have prototypes built by the fab that will make the series. Never start production at a fab that has not first built prototypes of this board, even if the design is proven elsewhere.
- **Conditions**: Fabs differ. A board that works from one can fail from another. So do the plants of one fab: restrict the order in writing to the approved plant, or the work can move to a weaker one.
- **Exceptions / Trade-offs**: If early prototypes come from a quick low-cost service, order another small run from the production fab before the series. Try a new fab with boards that no project depends on, for example part of an order whose rest goes to an approved fab. A prototype alone does not prove that a tight feature can be made in volume, see [dfm-and-fabrication.md](./dfm-and-fabrication.md).
- **How to Check**: Inspect the prototypes of the production fab: holes centered in their pads, no smeared copper or shorts, even solder mask. Record the result with the fab's name and site. The purchase order allows only that site.

<!-- rule: CST-29 -->
### Keep a Second Source Possible
- **Action**: Prefer widely available laminates, finishes and processes. Use only combinations supported at every site. For example, trace minima 4 and 6 mil require ≥6 mil. Layer maxima 12 and 16 require ≤12 layers.
- **Conditions**: Volume, long life or dispersed manufacture. Plan fabrication and assembly together.
- **Exceptions / Trade-offs**: If only one supplier meets the need, record the risk. Recheck availability periodically as technology spreads.
- **How to Check**: Verify each site meets all limits together. Name a second fab per laminate, finish and special process or document the exception.

<!-- rule: CST-30 -->
### Certifications to Require, and Whether They Are Real
- **Action**: List the certifications the product needs before asking for quotes. Then check that each certificate exists, comes from a recognized body, covers the company, and has not expired.
- **Limit / Target** (standard values; confirm the current revision and the law): See the table.
- **Conditions**: Some companies keep claiming expired certificates, some have claimed IPC certification falsely, and some show papers from no official body.
- **Exceptions / Trade-offs**: A certificate does not guarantee good boards. It does not replace samples and inspection (CST-27, CST-28).
- **How to Check**: Ask for each certificate or registration with number, scope and date, and confirm it with the body that issued it. REACH is not a certification: ask the company to declare in writing that it complies.

| Name | What it covers | When to ask |
| :--- | :--- | :--- |
| ISO 9001 | Quality management | Always: the minimum |
| AS9100 | ISO 9001 plus aerospace requirements; revision D was current in 2025 | Aerospace |
| ISO 13485 | Quality management for medical devices | Medical products; the FDA may require it |
| ITAR registration | Company registered for defense-related goods and data; a registration, not a certificate | If the company will export items or information that ITAR covers |
| UL, flame only | Materials and process give a board that meets a fire rating | Always ask for at least one of the two UL forms. This one is enough when only the fire rating matters |
| UL, full recognition | The same, plus tolerances and limits of the finished board, such as mask and copper thickness | When these must be covered too |
| RoHS | Restricted substances in the electrical part: components, solder, board | Where the law applies |
| REACH | Restricted chemicals in every part of the product | Where the law applies |

## Common Pitfalls, Myths & Trade-offs

<!-- rule: CST-31 -->
### Myth: Every Value Is Within Limits, So the Yield Is Fine
- **Action**: Judge the combination of size, layers, trace, ring and holes, not each value alone. Use the complexity index (CST-21) when several are near their limit.
- **Conditions**: Values that do no harm singly can together lower the yield a lot. Calculated example with the index: 8 instead of 6 layers, 5 instead of 6 mil trace and 8 instead of 12 mil hole, all else equal, multiply CI by about 6.
- **How to Check**: Count the values that sit at the fab's limit. With two or more, calculate CI and ask the fab for the expected yield of the combination.

<!-- rule: CST-32 -->
### Myth: A Single-Layer Board Is Much Cheaper Than Two Layers
- **Action**: Do not give up the second layer, and with it a ground plane, to save money on an ordinary order. Take two layers unless a quote shows a real difference.
- **Limit / Target** (rule of thumb): One and two layers cost about the same in material and processing. Neither needs lamination.
- **Conditions**: Ordinary glass-epoxy boards with drilled holes.
- **Exceptions / Trade-offs**: Another source calls single-sided boards the least expensive type. It means boards without plated holes, many of them punched, so the difference shows in large volumes of simple boards. Punching is in [panelization-and-board-outline.md](./panelization-and-board-outline.md), and when one layer is acceptable in [stackup-and-materials.md](./stackup-and-materials.md).
- **How to Check**: Get both prices for the real quantity. If one layer is chosen, the file shows the saving and says why no ground plane is needed.

## Related Topics

- [dfm-and-fabrication.md](./dfm-and-fabrication.md): what fabs can make, free options of a low-cost fab, spreading traces, plating methods.
- [laminate-selection.md](./laminate-selection.md): relative price of FR-4 types, low-cost grades, choice of special laminates.
- [stackup-and-materials.md](./stackup-and-materials.md): lowest sensible layer count, thickness and its cost, copper weight, normal thickness tolerance.
- [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md): cost by laminate type.
- [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md): cost of finishes and gold fingers.
- [impedance-control.md](./impedance-control.md): cost of the impedance tolerance.
- [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md): via types, drill, ring and aspect ratio limits.
- [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md): price of HDI structures against pin density.
- [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md): filled, plugged and capped vias.
- [panelization-and-board-outline.md](./panelization-and-board-outline.md): boards per panel, panel sizes, separation.
- [layout-setup-and-routing-strategy.md](./layout-setup-and-routing-strategy.md): wiring demand against capability, default widths.
- [connectors-press-fit-and-hardware.md](./connectors-press-fit-and-hardware.md): press-fit holes.
- [dfa-and-assembly.md](./dfa-and-assembly.md): assembly sequence, use of the second side.
- [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md): IPC classes, standards, acceptance limits.

## Not Covered Here

- Current prices, and how price depends on quantity and delivery time: the sources give only dated examples. Use quotes from your fab for the real quantity and date.
- A full procedure for surveying a fab (steps, audit agenda, question lists): the sources contain one, but it is purchasing work and is left out. Use CST-27, CST-28, the fab's IPC-1710 declaration, and IPC-9151, the benchmark test for real capability.
- Cost points for assembly: the published tables contradict each other. Ask the assembler.

## Quick Review Checklist

- [ ] Layers, size, via types, line class, laminate and tolerances were discussed with the fab before placement was frozen, or the board is a one-off prototype within the free options and size limit of a low-cost service (CST-01, CST-09)
- [ ] Every item outside the fab's standard price matrix is listed with adder and reason (CST-03)
- [ ] Each driver that is off its baseline has a reason (CST-04)
- [ ] Every special feature has a reason, and one that is used only a few times could not be removed (CST-05)
- [ ] For a volume board, at least two layouts were compared on the same list of items (CST-06)
- [ ] Each layer pair above two has a named reason (CST-07)
- [ ] Before a layer pair was added, a larger board and a finer pitch were priced per good board with yield counted once or ruled out (CST-08)
- [ ] A prototype for a low-cost fab stays under its cheapest size on both sides, or the higher price is accepted (CST-09)
- [ ] Trace and space are 6/6 mil or more, or the quoted extra is accepted (CST-10)
- [ ] For finer lines chosen to save layers, confirm retained yield with the fab. Save at least four pairs (eight layers) at 3 mil and two pairs (four layers) otherwise, unless quotes show savings. Above eight layers at 4 mil or finer, compare a third option using wider lines or HDI (CST-11)
- [ ] Copper weights are 0.5 or 1 oz and equal on both sides of each core, or have a reason (CST-12)
- [ ] Check total thickness range against cost. Request a fab estimate for uncertain decisions. Above the project's cost increase threshold, document the part requiring the tolerance (CST-13)
- [ ] Finished hole range is 5 mil or more, or a part needs less (CST-14)
- [ ] The smallest drill is 13 mil or more on a 62 mil board, and thickness / drill is 6:1 or less on any board, or density justifies the extra (CST-15)
- [ ] For drilling cost use (pad diameter − drill diameter) / 2. Rings below 7 mil are free or needed for routing (CST-16)
- [ ] Holes per panel were counted and compared; no ground, thermal or return vias and no decoupling connections were dropped to save cost (CST-17)
- [ ] The fab has stated the number of lamination cycles for a board with blind or buried vias (CST-18)
- [ ] The length at minimum width and spacing is known per layer and limited to where it is needed (CST-19)
- [ ] CI uses consistent formula, finished-hole rings and thickness / finished hole (CST-21)
- [ ] Any calculated yield uses the constants of the fab that will build the board; without them the index only ranks layouts (CST-22)
- [ ] For a board that needs more than a low-cost service's free options, two fabs commented on stackup, vias and drills (CST-25)
- [ ] The fab's type and laminate experience fit the board (CST-26)
- [ ] For volume or special features there is evidence beyond the fab's own statement (CST-27)
- [ ] The production fab has built and passed prototypes of this board, and the order allows only the approved plant (CST-28)
- [ ] For a volume or long-lived product, or one built far from the design site, each laminate, finish and process has a second source, or the risk is recorded. All intended sites support the chosen combination (CST-29)
- [ ] Two or more values at the fab's limit led to a yield question about the combination (CST-31)
- [ ] Every required certificate or registration was confirmed as real and current, and REACH compliance, where required, is declared in writing (CST-30)
