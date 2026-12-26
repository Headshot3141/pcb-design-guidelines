# Stackup and Materials

## When to Read This

- You choose the number and order of copper layers for a rigid board.
- You need a board thickness, a copper weight, or the copper thickness for a current or impedance calculation.
- A board bows or twists, or must not.
- You agree a stackup with the fab, or check the one it returns.

Where to start:
- New board, simple or low cost: STK-02, STK-04 or STK-05, then STK-18 and STK-22.
- New board with fast signals: STK-01, STK-03, STK-10 to STK-13, then the order or example for your layer count (STK-05 to STK-09).
- Copper thickness for a calculation: STK-21, STK-23, STK-24.
- Stackup for release, or a board that must stay flat: STK-15 to STK-17, STK-19, STK-25 to STK-27, STK-29.

Terms: a layer is a copper layer, counted from L1 at the top. A core is fully cured laminate with copper on both sides. Prepreg is partly cured laminate that bonds cores and foils. Foil or base weight is the copper before processing, finished copper that after etching and plating.

## Core Rules & Quantitative Guidelines

<!-- rule: STK-01 -->
### Order of Steps for a Stackup
- **Action**: Fix the overall board thickness first, then work through the list below before layout starts. Repeat with the fab until all goals are met.
- **Conditions**: The goals conflict: cost, manufacturability, impedance, crosstalk, plane capacitance and number of routing layers. Parts and connectors usually set the layer count: more pins and finer pitch need more routing layers and vias, and low core voltages at high current need more or thicker planes.
- **Exceptions / Trade-offs**: On boards with wide, fast buses do step 2 first, because the plane capacitance then sets the number of planes. Before you accept a finer-pitch package, check whether its escape routing needs extra layers.
- **How to Check**: The stackup table shows, for every layer, its use, finished copper, the dielectric below it and its reference plane. The dielectrics and finished copper add up to the board thickness within its tolerance (STK-19).

1. Estimate the number of signal layers (STK-02, STK-03).
2. Set the number of power and ground planes from current and plane capacitance, see [power-integrity-and-pdn.md](./power-integrity-and-pdn.md).
3. Arrange the layers: a plane next to every signal layer, power planes next to ground planes, symmetrical about the center (STK-10 to STK-12, STK-15).
4. Set copper weights from the current (STK-22), and decide whether lead-free assembly, speed, heat, lasting DC bias in humidity ([caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md)) or packages with low expansion ([solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md)) call for a special laminate, see [laminate-selection.md](./laminate-selection.md). Both enter the impedance.
5. Mark each pair of facing layers with its largest voltage. Where it is high, the minimum dielectric thickness comes first: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md). Then set the height of each signal layer above its plane for crosstalk (STK-13).
6. Set trace widths for impedance, see [impedance-control.md](./impedance-control.md).
7. Set the spacing between power and ground planes for capacitance.
8. Fill up to the overall thickness between adjacent signal layers (STK-13).

<!-- rule: STK-02 -->
### Choosing Between One, Two, Four and More Layers
- **Action**: Use the fewest layers that carry the routing and still give every signal a solid return plane. Place the parts first, judge the free area, then pick the fitting row of the table. Use an even number (STK-28).
- **Limit / Target** (rule of thumb): Go from two to four layers when the traces do not fit on the top layer plus short cross-unders on the bottom (1 to 1.5 routing layers) and the board cannot grow.
- **Conditions**: An autorouter trial tests the routing density. For a first number of signal layers from the leads per area see [layout-setup-and-routing-strategy.md](./layout-setup-and-routing-strategy.md).
- **Exceptions / Trade-offs**: Four layers cost more than two everywhere, from about 20 percent more to tenfold by region and fab. Get a quote: [fabrication-cost-and-yield.md](./fabrication-cost-and-yield.md). A larger board is often cheaper than more layers.
- **How to Check**: The design file names the reason for each layer pair above two: routing density, ground plane, plane capacitance or current.

| Board | Start with |
| :--- | :--- |
| Only very slow edges, for example over 1 µs, and very short routes | One layer is possible. It saves money only as an unplated, punched volume board ([fabrication-cost-and-yield.md](./fabrication-cost-and-yield.md)). With faster digital edges or longer routes, a board without a ground plane will probably fail EMC tests |
| Routing fits on the top layer with short cross-unders | 2 layers (STK-04) |
| RF board of low density | 2 layers: parts and traces on L1, solid ground on L2 |
| Footprints fill most of the outline, or the routing does not fit | 4 layers (STK-05) |
| Fast digital or RF signals, and the routing would cut up the ground on a 2-layer board | At least 4 layers, so that one plane stays unbroken |
| Wide, fast buses that need plane capacitance | More than 4 layers (STK-07, STK-08) |
| Many high-pin-count packages with controlled impedance | Count by STK-03 |

<!-- rule: STK-03 -->
### Counting Planes With the Signal Layers
- **Action**: For controlled impedance boards count one plane for about every signal layer you add. Compare the alternatives below first.
- **Limit / Target** (rule of thumb): Total layers are about 1.6 to 2.2 times the signal layers in published stackups. A high-performance board often has 20 or more layers, about half of them planes.
- **Conditions**: Two signal layers may share the space between two planes, which saves planes (STK-11). One signal layer between two planes is electrically ideal but costs one plane per signal layer.
- **Exceptions / Trade-offs**:
  - Finer lines cut the layer count if the fab keeps its yield: [dfm-and-fabrication.md](./dfm-and-fabrication.md).
  - Above about eight through-hole layers, compare an HDI board. A four-layer HDI board is quoted at about the price of an eight-layer through-hole board of the same wiring density: [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md).
  - If the board has run out of via sites, more signal layers do not help. Consider buried vias (STK-14).
  - At the same board thickness, more layers shorten the life of plated holes: [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md).
- **How to Check**: Count signal layers and planes in the stackup table, then test each signal layer with STK-10.

| Total layers | Signal layers | Planes | Remark |
| :--- | :--- | :--- | :--- |
| 10 | 6 (4 with controlled impedance) | 4 | STK-08 |
| 14 | 8 | 6 | STK-09 |
| 16 | 10 | 6 | STK-09 |
| 22 | 10 | 10 | 2 outer layers for pads only, STK-09 |

<!-- rule: STK-04 -->
### Two-Layer Board Assignment
- **Action**: Place parts on top and route signals and power there. Reserve the bottom for continuous ground except for necessary cross-unders.
- **Limit / Target** (typical values): One cured core with copper on both sides, 64, 32 or 16 mil (1.6, 0.8 or 0.4 mm) thick; default: STK-18.
- **Conditions**: Boards whose routing fits by STK-02.
- **Exceptions / Trade-offs**: Keep each cross-under gap below 0.5 in (12.7 mm exact). Allow unavoidable gaps ≥0.5 in only with return straps beside crossing traces. Center one strap if only one fits or no trace crosses. If ground cannot stay whole, use four layers or a power and ground grid. See [GND-19 to GND-21](./grounding-and-return-paths.md). Unplanned two-sided routing risks crosstalk and supply noise. Thin boards can warp (STK-17).
- **How to Check**: Inspect bottom ground for antipads, isolation gaps (STK-10) and cross-unders only. No cross-under splits ground. Check gap lengths and strap placement or the alternative grid against the grounding file. Never bridge isolation.

<!-- rule: STK-05 -->
### Four-Layer Order
- **Action**: Default to signal and power, ground, ground, signal and power (L1 to L4). Place parts on L1.
- **Conditions**: Two routing layers are enough. Power runs as wide traces on L1 and L4, with small local shapes between ICs and their capacitors.
- **Exceptions / Trade-offs**: Common advice uses power and ground as the inner pair. The default is better: both routing layers have ground as neighbor, and a plain via can join the planes wherever a signal changes layers. When a power plane is right (above about 20 A in total to several devices, or another stated reason) is decided in [power-integrity-and-pdn.md](./power-integrity-and-pdn.md).
- **How to Check**: Check L2 and L3 for continuous ground except antipads and isolation gaps (STK-10), and L1–L4 signal vias for nearby ground vias ([grounding-and-return-paths.md](./grounding-and-return-paths.md)). Document a strong reason for any permitted alternative and address its conditions and drawbacks.

| Order L1 / L2 / L3 / L4 | Use | Drawback |
| :--- | :--- | :--- |
| signal+power / ground / ground / signal+power | Default. Low noise, symmetrical, all routing visible for debugging | Two routing layers |
| signal / ground / power / signal | High total current, subject to STK-10 | L4 returns in the power plane; planes can be joined only through capacitors |
| signal+power / ground / signal+power / ground | Second routing layer between two ground planes | Slightly asymmetrical, can warp in heating |
| ground / signal+power / signal+power / ground | Signals inside | Parts break up the top ground, so return currents of L2 detour and make noise; routing cannot be seen |
| signal+power / ground / signal+power in X / signal+power in Y | Only if density forces it and six layers are not possible. Route L3 and L4 at right angles, so that their return currents in L2 do not overlap. Most important: antipads of signal vias must not overlap in L2, where all three signal layers return | L4 has no plane next to it (STK-11): keep fast and controlled impedance traces off it |
| signals and power on all four | Connectivity alone. Reject under STK-10 | No return plane, so noise as soon as digital signals switch |

<!-- rule: STK-06 -->
### Four-Layer Build and Dielectrics
- **Action**: Use the fab's actual dielectric thickness from each signal layer to its reference plane. Expect a thick central core and thin outer prepregs.
- **Limit / Target** (fab capability, undated examples): See the table. The outer dielectric differs by a factor of almost two between fabs.
- **Conditions**: Foil builds with plated holes through the whole board. L2 and L3 lie far apart, so they form no useful power and ground capacitor.
- **Exceptions / Trade-offs**: Prefer the build with the thinner outer prepreg when signals are fast (STK-13). A build with 7628 glass is a poor choice with 50 mil (1.27 mm) through-hole connectors or close holes under DC bias: [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md).
- **How to Check**: Match impedance and crosstalk inputs to the current stackup. Reuse L1–L2 for L4–L3 only if the fab confirms equal thickness.

| Build, overall | L1 | L1 to L2 | L2 | L2 to L3 | L3 | L3 to L4 | L4 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Low-cost fab A, 1.6 mm ±10% | 18 µm foil plated to 35 µm | 0.11 mm (4.3 mil), Dk 4.29 | 35 µm | 1.13 mm (44 mil), Dk 3.96 | 35 µm | 0.11 mm (4.3 mil), Dk 4.29 | 18 µm foil plated to 35 µm |
| Low-cost fab B | 35 µm | 0.2 mm (7.9 mil), one ply of 7628 glass | 17.5 µm | 1.065 mm (42 mil) | 17.5 µm | 0.2 mm (7.9 mil), one ply of 7628 glass | 35 µm |
| Example, 63 mil (1.6 mm) | 1 oz | 8 mil (0.20 mm) | 1 oz | 39 mil (0.99 mm) | 1 oz | 8 mil (0.20 mm) | 1 oz |

<!-- rule: STK-07 -->
### Six- and Eight-Layer Orders
- **Action**: Choose an order in which every signal layer has a plane as neighbor. Never use signal, signal, power, ground, signal, signal.
- **Conditions**: Whether the board needs plane capacitance is decided in [power-integrity-and-pdn.md](./power-integrity-and-pdn.md).
- **Exceptions / Trade-offs**: In a symmetrical six-layer board a close power and ground pair leaves only two well-placed signal layers. If you need the pair and more signals, go to eight layers. Separating power and ground to pair signals with planes lowers the plane capacitance and raises the supply inductance: restore the capacitance another way, for example with fill on very small boards.
- **How to Check**: Name the plane next to each signal layer. If the same nets run on outer and inner layers, the calculated widths give both the same impedance.

| Order from L1 | Signal layers | Use |
| :--- | :--- | :--- |
| signal, ground, signal, signal, ground, signal | 4 | Power as wide traces; no plane capacitance needed |
| signal, power, signal, signal, ground, signal | 4 | One main supply (STK-10, STK-12); planes far apart, so little plane capacitance |
| signal, ground, power, ground, ground, signal | 2 | Close pair needed on six layers (worked out from STK-10, STK-12 and STK-15) |
| signal, signal, power, ground, signal, signal | 4 | Do not use: the outer layers have no plane next to them |
| signal, ground, signal, power, ground, signal, ground, signal | 4 | Eight layers with a close pair in the center (worked out the same way) |

Same 62 mil (1.57 mm) board, 1 oz copper, 5 mil (0.13 mm) traces and gaps (see STK-08), before and after reordering:

| Item | signal, signal, power, ground, signal, signal | signal, power, signal, signal, ground, signal |
| :--- | :--- | :--- |
| Dielectrics, top to bottom (mil) | 12, 10, 12, 10, 12 | 6, 7, 30, 7, 6 |
| Dielectrics, top to bottom (mm) | 0.30, 0.25, 0.30, 0.25, 0.30 | 0.15, 0.18, 0.76, 0.18, 0.15 |
| Outer signal layers | 34% coupling | 17% coupling |
| Inner signal layers | 25% coupling | 10% coupling |

Use this table only for layer order and the crosstalk trend. Do not assume 56 Ω for both geometries in the right column. The separate surface microstrip chart disagrees, and the 5 mil width falls outside the asymmetric stripline formula’s range. Verify both geometries with a field solver for the actual stackup per [impedance-control.md](./impedance-control.md).

<!-- rule: STK-08 -->
### Ten-Layer Example With Two Plane Pairs
- **Action**: Start a fast ten-layer board from the table: two power and ground pairs with 3 mil dielectric, four buried controlled impedance layers each next to a plane, and outer layers for pads, short pin connections and non-critical signals.
- **Limit / Target** (example values): Overall 62.5 mil (1.59 mm) ±10%, impedance ±10%, laminate thickness ±1 mil (0.025 mm). Inner copper 1 oz. Outer copper 0.5 oz foil plated to 2 mil (51 µm).
- **Conditions**: Two main supplies, or one on both power planes, plus small local planes, for example for a processor core. 5 mil traces in 1 oz copper are finer than the planning value: have the fab confirm them, or use 0.5 oz and recalculate the widths: [dfm-and-fabrication.md](./dfm-and-fabrication.md).
- **Exceptions / Trade-offs**:
  - The outer layers have 80 Ω, so do not route 50 to 56 Ω nets there. For S3 and S4 one version of this stackup prints 5 mil and another 6 mil for the same 55 Ω.
  - Build each 3 mil prepreg opening between power and ground from two thin plies. Two plies of style 106 start at about 3.5 mil (0.09 mm); the fab confirms the pressed thickness. If two plies do not fit, have the fab rework the stackup with the pair on a core. Core and prepreg then swap in every opening. Prepreg between signal layer and plane holds height and impedance less tightly. A ply count is no voltage rating: [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md).
- **How to Check**: Add the column: 49 mil of dielectric and about 15 mil of copper give about 64 mil, inside the tolerance. Each 3 mil prepreg opening shows two plies. Then recalculate every width with a field solver.

| Layer | Use | Trace width | Impedance | Dielectric below |
| :--- | :--- | :--- | :--- | :--- |
| L1 | Signal 1, non-critical | 7 mil (0.18 mm) | 80 Ω | 7 mil (0.18 mm) prepreg |
| L2 | Signal 2 | 5 mil (0.13 mm) | 56 Ω | 5 mil (0.13 mm) core |
| L3 | Power A | - | - | 3 mil (0.076 mm) prepreg |
| L4 | Ground | - | - | 6 mil (0.15 mm) core |
| L5 | Signal 3 | 5 or 6 mil (0.13 or 0.15 mm) | 55 Ω | 7 mil (0.18 mm) prepreg |
| L6 | Signal 4 | 5 or 6 mil (0.13 or 0.15 mm) | 55 Ω | 6 mil (0.15 mm) core |
| L7 | Power B | - | - | 3 mil (0.076 mm) prepreg |
| L8 | Ground | - | - | 5 mil (0.13 mm) core |
| L9 | Signal 5 | 5 mil (0.13 mm) | 56 Ω | 7 mil (0.18 mm) prepreg |
| L10 | Signal 6, non-critical | 7 mil (0.18 mm) | 80 Ω | - |

<!-- rule: STK-09 -->
### Patterns for 14 to 22 Layers
- **Action**: Repeat the block "two signal layers, then a power and ground pair" through the board. Give every main supply its own close ground plane, and mirror the order about the center.
- **Limit / Target** (example values): 14 and 16 layers in 93 mil (2.4 mm) overall, inner copper 1 oz, 5 mil (0.13 mm) traces at 50 Ω (16 layers: inner layers only, ±5 Ω). The 16-layer board has outer 0.5 oz foil plated to 2 mil (51 µm); for 14 layers the outer copper is not given. The 22-layer example has 1 oz or 0.5 oz copper, and dielectrics can be as thin as 3 mil (0.076 mm).
- **Exceptions / Trade-offs**: In the 16-layer example +5 V has no ground plane beside it, only fill on the neighboring signal layers, and reaches less than half the capacitance it has in the 14-layer example. Values and use of such fill: [power-integrity-and-pdn.md](./power-integrity-and-pdn.md). In both boards the outer two layers on each side are signal layers (STK-11). Glass plies in the 3 mil openings, and 5 mil traces in 1 oz copper: STK-08.
- **How to Check**: Compare your stackup with the pattern layer by layer. Each supply that needs plane capacitance has a ground plane at the thin dielectric.

| Board | Order from the top; numbers are dielectrics in mil (5 mil = 0.13 mm, 7 mil = 0.18 mm, 3 mil = 0.076 mm) |
| :--- | :--- |
| 14 layers | S1 7 S2 5 **+3.3V 3 Gnd** 5 S3 7 S4 5 **+5V 3 Gnd** 5 S5 7 S6 5 **+3.3V 3 Gnd** 5 S7 7 S8 |
| 16 layers | S1 5 S2 5 **+3.3V 3 Gnd** 5 S3 5 S4 5 **+5V** 5 S5 5 S6 5 **Gnd** 5 S7 5 S8 5 **+3.3V 3 Gnd** 5 S9 5 S10 |
| 22 layers (dielectrics not given) | Pads, Gnd, S1, S2, **V1, Gnd**, S3, S4, **V2, Gnd**, S5, S6, **Gnd, V3**, S7, S8, **Gnd, V4**, S9, S10, Gnd, Pads |

<!-- rule: STK-10 -->
### A Plane Next to Every Signal and Power Layer
- **Action**: Put a solid plane, normally ground, directly next to every signal layer and next to every power plane. Include at least one ground plane without any cut.
- **Conditions**: Decide this together with the layer count, because it adds layers beyond the routing layers.
- **Exceptions / Trade-offs**:
  - At a galvanic isolation barrier every plane is split and the gap stays empty on all layers: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md). This overrides every request for a continuous plane or for fill in this file. The uncut plane then applies to each side on its own.
  - A power reference normally needs its own close ground (STK-12). The separated orders there and the four-layer power option (STK-05) permit power references without a close pair. Always check [GND-17](./grounding-and-return-paths.md) for fast signals.
  - An outer layer may lie one signal layer away from the plane only for pads, short pin connections and non-critical signals. Exclude both fast and controlled impedance nets (STK-11). A slow single-sided board (STK-02) has no plane.
- **How to Check**: Record each signal layer's adjacent plane and net, each power plane's neighboring ground or the applicable exception. Verify one uncut ground plane per isolated region on multilayer boards. Check slots and splits per [grounding-and-return-paths.md](./grounding-and-return-paths.md).

<!-- rule: STK-11 -->
### Adjacent Signal Layers and Outermost Layers
- **Action**: Put at most two signal layers next to each other, and only with a plane on both sides of the pair. Put only one signal layer outside the outermost plane.
- **Conditions**: Traces on two adjacent signal layers must not run directly above each other. Route the layers at right angles; see [crosstalk-differential-and-routing.md](./crosstalk-differential-and-routing.md).
- **Exceptions / Trade-offs**:
  - Advice differs. One view wants a ground plane between any two signal layers; another accepts pairs between two planes for logic, to save planes. Default: pairs with crossing routing directions. Use a plane between single layers only for signals that must be isolated from each other.
  - Two signal layers on the outside are acceptable only if the outermost carries just pads, short pin connections and non-critical signals, as in STK-08. Its impedance is high and hard to control. The same holds for the four-layer order with three signal layers (STK-05).
- **How to Check**: Count signal layers between planes: never more than two. If two signal layers lie outside the outermost plane, a net class check shows no controlled impedance or fast net on the outermost one.

<!-- rule: STK-12 -->
### Signal Layers and the Power and Ground Pair
- **Action**: Pair each power plane directly with ground across thin dielectric. Route signals between power and ground only when power has its own ground on the opposite side, except as below.
- **Conditions**: More than four layers; four cannot have a close pair in the center. Dielectric thickness and capacitance: [power-integrity-and-pdn.md](./power-integrity-and-pdn.md). Glass plies in the thin opening: STK-08.
- **Exceptions / Trade-offs**:
  - Sources disagree about fast signals between power and ground. Keep signals out of charge-storing pairs to avoid coupling.
  - STK-07's separated six-layer order and STK-09's 16-layer +5 V plane allow separation and power references only if that supply needs little plane capacitance or gets it from fill. All five GND-17 conditions still apply to fast signals.
  - If there are inner signal layers, put fast clocks and other signals with fast edges there, between ground planes or as the Action allows. When outer layers are acceptable: [impedance-control.md](./impedance-control.md).
  - The center of the stackup is the usual place for the pair and helps symmetry. The pair of the widest bus works better close below the components.
- **How to Check**: Verify adjacent ground for each power plane or document why no close pair is needed. Check power references per STK-10.

<!-- rule: STK-13 -->
### Signal-to-Plane Height and Spare Thickness
- **Action**: Make the dielectric between each fast signal layer and its nearest plane as thin as the fab can build reliably. Reach the overall thickness last, by thickening the dielectric between adjacent signal layers, or between the outer layers and the first buried layers.
- **Limit / Target** (rule of thumb): About 6 mil (0.15 mm) or less on multilayer boards with controlled impedance. Traces within 4 mil (0.10 mm) of the plane are much less sensitive to crosstalk than traces 6 mil or more away, so go below 6 mil where crosstalk is critical.
- **Conditions**: Fab capability, confirm with your fab: 5 mil (0.13 mm) was the thinnest commonly stocked core around 2003, 3 mil (0.076 mm) the limit of conventional processing, and standard laminates go down to 2 to 2.5 mil (0.05 to 0.06 mm). Thinner special cores serve power and ground pairs: [power-integrity-and-pdn.md](./power-integrity-and-pdn.md).
- **Exceptions / Trade-offs**:
  - Between layers at very different voltages the safety requirement sets the minimum thickness: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
  - A thinner dielectric needs narrower traces for the same impedance. Nets with a loss budget may need wider traces, and so a thicker dielectric: [high-speed-materials-and-loss.md](./high-speed-materials-and-loss.md). Then widen the spacing by a crosstalk calculation at the real height.
  - Thicken the outer dielectric only if the outer layers carry no controlled impedance traces; otherwise only the space between adjacent inner signal layers.
  - Two-layer boards and four-layer boards with 8 mil prepreg (STK-06) miss the limit: widen the trace spacing or choose another build.
  - Prepreg plies and fill: [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md).
- **How to Check**: List the height of each signal layer above its nearest plane. Every controlled impedance layer of a multilayer board is at about 6 mil or less, or the crosstalk calculation was done at the real height. Spare thickness lies only where it raises neither the height of a fast signal layer nor the spacing of a plane pair that needs capacitance.

<!-- rule: STK-14 -->
### Layer Order for Buried Vias
- **Action**: Without buried vias, put one plane between neighboring pairs of signal layers. If all signal pairs need buried vias, put both layers of each pair on one core, and put two planes between neighboring pairs.
- **Conditions**: High layer counts. The second plane is redundant as a signal reference; it forces the next signal pair onto one core. Where the board has power planes, make the two planes a power and ground pair (STK-12).
- **Exceptions / Trade-offs**: The extra planes add layers and cost. A signal layer and its plane on the same core give better impedance control, so buried vias in the signal cores work against it: the height then depends on prepreg. An eight-layer example with buried vias has signal cores L2-L3 and L6-L7 and a power and ground core L4-L5. When buried vias are worth it: [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).
- **How to Check**: Mark the cores in the stackup drawing. Each buried via starts and ends on the two sides of one core, or of a subassembly that is drilled and plated before the next lamination ([hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md)).

<!-- rule: STK-15 -->
### Symmetry About the Center
- **Action**: Mirror the stackup about its center line: layer type (signal or plane), copper thickness, dielectric thickness and material.
- **Limit / Target** (example): Six layers with 18, 18, 18 | 35, 35, 18 µm of copper are wrong. With 18, 35, 35 | 35, 35, 18 µm they are right. The bar marks the center.
- **Conditions**: All multilayer boards. Unequal layers build in stress when the board cools after lamination, so it warps.
- **Exceptions / Trade-offs**: The alternating four-layer order (STK-05) and builds with special laminate on one side only are not symmetrical. Use them for a stated reason, keep the thicknesses mirrored, and ask the fab how much warpage to expect.
- **How to Check**: Compare the stackup table from both ends: L1 with the last layer, L2 with the one before it, and so on. Every difference has a reason and the fab's agreement.

<!-- rule: STK-16 -->
### Copper Balance Across Each Core and Layer
- **Action**: Compare the copper area on the two sides of each core. Where one side is dense and most copper is etched off the other, add ground fill to the sparse side. Use the same copper weight on both sides of a core.
- **Conditions**: Large imbalance, for example isolated traces on L1 above a nearly full L2. Fill also evens out etching in areas with few traces.
- **Exceptions / Trade-offs**:
  - Never put fill or thieving into an isolation gap, and connect fill on each side only to the ground or supply of that side: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md). This also holds for STK-17 and STK-30.
  - In a multilayer board a core with a signal layer on one side and a plane on the other is normal and good for impedance. A matching core on the other side of the center balances it (STK-15), so fill only large empty areas.
  - A two-layer board with a solid bottom plane and few traces on top may stay unfilled at nominal 1.6 mm (62 to 64 mil) or thicker (STK-17).
  - Do not fill every layer by habit (STK-30). Connect every fill area to ground or, for capacitance, to a supply; unconnected copper picks up noise. The exception is thieving, small separate copper pads that even out plating: [dfm-and-fabrication.md](./dfm-and-fabrication.md). Pours on signal layers: [grounding-and-return-paths.md](./grounding-and-return-paths.md).
  - Different weights on one core add process steps and cost.
- **How to Check**: View the two layers of each core side by side, and list the copper weight of both. Large empty areas opposite solid copper have fill, unless a matching core mirrors them or the two-layer exception applies. DRC finds no copper without a net, except stacking stripes (STK-27) and thieving pads. No copper lies in an isolation gap.

<!-- rule: STK-17 -->
### Thin Two-Layer Boards and Large Thin Boards
- **Action**: Keep a two-layer board at nominal 1.6 mm (62 to 64 mil) or thicker if the bottom is a solid plane and the top has only a few traces. If it must be thinner, balance the top with ground fill (STK-16).
- **Limit / Target** (rule of thumb): Below nominal 1.6 mm such a board may warp or twist.
- **Conditions**: Copper and laminate expand differently, and here one side has most of the copper.
- **Exceptions / Trade-offs**: Thin, large boards also sag when reflow holds them only by the edges, even with copper planes. Plan a stiffener or pallet, see [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md).
- **How to Check**: Two layers, below 1.6 mm nominal, plane on one side: the other side has connected ground fill in its open areas.

<!-- rule: STK-18 -->
### Board Thickness Default
- **Action**: Use 62 mil (1.57 mm, sold as 1.6 mm) unless a connector, the product or the layer count gives a strong reason for another value. Settle it before the stackup is designed.
- **Limit / Target** (standard values): 62, 62.5, 63 and 64 mil are roundings of the same 1/16 in board.
- **Conditions**: Edge-launch and card-edge connectors, header pin lengths, tooling and hardware are made for the standard thicknesses. Take the connector's required thickness and tolerance from its data sheet.
- **Exceptions / Trade-offs**: Fabs can laminate almost any thickness from about 10 to 300 mil (0.25 to 7.6 mm). High layer counts need more: 90 mil (2.29 mm) is commonplace, and many products exceed 100 mil (2.54 mm).
- **How to Check**: Add dielectrics and finished copper of the planned stackup. If the sum does not fit 62 mil with the dielectrics of STK-13, take the next standard thickness. Compare with the data sheet of every edge connector and through-pin part.

| Nominal | mil | mm |
| :--- | :--- | :--- |
| 1/32 in | 31 to 32 | 0.8 |
| 1/16 in, default | 62 to 64 | 1.6 |
| 3/32 in | 93 to 94 | 2.4 |
| 1/8 in | 125 | 3.2 |
| Other sizes on a low-cost order form | 16, 24, 39, 47, 79 | 0.4, 0.6, 1.0, 1.2, 2.0 |

<!-- rule: STK-19 -->
### Board Thickness Tolerance
- **Action**: State the thickness with a tolerance, and state between which surfaces it is measured. Give the widest tolerance the product accepts.
- **Limit / Target** (fab capability, confirm with your fab): ±10% at 39 mil (0.99 mm) and thicker, ±15% below. Example: 63 mil ±10% (1.60 mm ±10%).
- **Conditions**: By default thickness runs from the outer surface of the top copper to that of the bottom copper, without solder mask and silkscreen. Some fabs specify it over the mask: in one ten-layer example 66.8 mil (1.70 mm) after lamination became 71.2 mil (1.81 mm) over plated copper and mask.
- **Exceptions / Trade-offs**: Another source assumes about ±5 mil (0.13 mm) for all boards under 62 mil, which is ±16% at 31 mil. A tighter tolerance raises the price steeply: [fabrication-cost-and-yield.md](./fabrication-cost-and-yield.md).
- **How to Check**: The drawing shows nominal value, tolerance and measuring surfaces. Both limits fit the slot, connector or enclosure. The sum of the stackup lies inside the tolerance.

<!-- rule: STK-20 -->
### Thicker or Thinner Than the Default
- **Action**: Before leaving 62 mil, find the dominant load or process in the first table. If rows conflict, decide which failure matters more and record it.
- **Limit / Target** (rule of thumb): Relative cost: second table. Stay at 62 mil unless there is a strong reason not to.
- **Conditions**: The cost basis is ±10% tolerance at 62 mil and above. Below that the source prints "+5 mil" (0.13 mm), probably meant as ±5 mil.
- **Exceptions / Trade-offs**: Judge thickness together with the stiffness and expansion of the laminate. Minimum thickness for HDI classes: [hdi-build-up-materials-and-via-formation.md](./hdi-build-up-materials-and-via-formation.md).
- **How to Check**: The design file names the dominant row. For a thick board, the aspect ratio of the smallest hole is checked against [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).

| Requirement | Direction | Detail |
| :--- | :--- | :--- |
| Solder joint life in thermal cycling | Thinner | Chip scale packages lasted half as long on 1.575 mm (62 mil) as on 0.4 mm (16 mil) boards; [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md) |
| Vibration, shock, drop, heavy heat sinks | Thicker or stiffer | Raises the resonance frequency; same file |
| Life of plated holes | Thinner | 20 percent more thickness raised the copper stress by 8 to 30 percent in a simulation; [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md) |
| Wave soldering and soldered through-hole parts | Thinner | Mixed boards with fine-pitch parts get difficult above about 93 to 100 mil (2.36 to 2.54 mm). Lead-free solder fills holes less well, so the limit may be lower. Conditions and thicker boards: [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md) |
| Press-fit backplane that sees no soldering heat | May be much thicker | The heat that strains plated holes is missing |
| Header pins and enclosure | Thinner | Pins may not pass fully through a thick board |
| Flatness and handling | Thicker | Thin boards flex and warp (STK-17) |

| Thickness | Two-layer cost | Multilayer cost |
| :--- | :--- | :--- |
| 31 mil (0.79 mm) | −5% | −3% |
| 46 mil (1.17 mm) | +1% | 0% |
| 62 mil (1.57 mm) | 0% | 0% |
| 78 mil (1.98 mm) | +10% | +4% |
| 93 mil (2.36 mm) | +20% | +17% |
| 125 mil (3.18 mm) | +43% | +21% |
| 140 mil (3.56 mm) | - | +24% |

<!-- rule: STK-21 -->
### Copper Weight and Nominal Thickness
- **Action**: Convert foil weight to thickness with the table. Use it for the foil as delivered, not for finished copper (STK-23).
- **Limit / Target** (standard values, IPC foil designators): 1 oz = 34.3 µm = 1.35 mil. Weight is per square foot. Formula: thickness = weight / density, with 0.029 oz/ft² per µm of copper.
- **Conditions**: "35 µm" and "1.4 mil" are common roundings of 1 oz, "18 µm" and "0.7 mil" of 0.5 oz. The copper is the same.
- **Exceptions / Trade-offs**: Delivered foil is normally at the low end of its thickness tolerance, not at nominal.
- **How to Check**: Match starting foil entries to table rows or common roundings. Check finished copper per STK-23 and STK-24. Measure a cross-section for exact thickness.

| Designator | Foil | Weight (oz/ft²) | Weight (g/m²) | Thickness (µm) | Thickness (mil) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| E | 5 µm | 0.148 | 45.1 | 5.1 | 0.20 |
| Q | 9 µm | 0.249 | 75.9 | 8.5 | 0.34 |
| T | 12 µm | 0.350 | 106.8 | 12.0 | 0.47 |
| H | 0.5 oz | 0.5 | 152.5 | 17.1 | 0.68 |
| M | 0.75 oz | 0.75 | 228.8 | 25.7 | 1.01 |
| 1 | 1 oz | 1 | 305.0 | 34.3 | 1.35 |
| 2 | 2 oz | 2 | 610.0 | 68.6 | 2.70 |
| 3 | 3 oz | 3 | 915.0 | 102.9 | 4.05 |
| 4 | 4 oz | 4 | 1220 | 137.2 | 5.40 |
| 5 | 5 oz | 5 | 1525 | 171.5 | 6.75 |
| 6 | 6 oz | 6 | 1830 | 205.7 | 8.10 |
| 7 | 7 oz | 7 | 2135 | 240.0 | 9.45 |
| 10 | 10 oz | 10 | 3050 | 342.9 | 13.50 |
| 14 | 14 oz | 14 | 4270 | 480.1 | 18.90 |

<!-- rule: STK-22 -->
### Choosing the Copper Weight
- **Action**: Use 0.5 oz or 1 oz foil on every layer unless a row of the table asks for more or less. For more current or less resistance widen the trace first; where there is room, that adds no cost.
- **Limit / Target** (standard values and rules of thumb): See the table. 0.5 oz and 1 oz are the weights most fabs stock; one source calls 0.5 oz the easiest to get. The price differs by a few percent at most: [fabrication-cost-and-yield.md](./fabrication-cost-and-yield.md).
- **Conditions**: The sources differ on what is standard: 1 oz outside and 0.5 oz inside, or 0.5 oz outside and 1 oz inside. Part of this is naming: an outer layer sold as "1 oz" can be 0.5 oz foil plated up. State foil and finished copper separately (STK-23).
- **Exceptions / Trade-offs**: Heavier copper needs wider traces and gaps, so match the weight to the narrowest trace: [dfm-and-fabrication.md](./dfm-and-fabrication.md). Other weights can need a special order, and the lead time can cost more than the copper. At one prototype fab, five boards rose from $5 to $49 with 2 oz outer copper (undated). Trace current is in [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md), planes for heat in [thermal-management.md](./thermal-management.md).
- **How to Check**: Each layer with other than 0.5 or 1 oz foil has a calculation or a fab requirement behind it. The fab has confirmed the narrowest trace and gap at that weight.

| Layer or use | Foil weight |
| :--- | :--- |
| Signal layers, ordinary | 0.5 or 1 oz |
| Dense signal layers, fine lines | 0.5 oz (18 µm) or thinner |
| Power and ground planes | 0.5 or 1 oz; 2 oz only for very high power |
| Outer layers with plated holes | 0.5 oz plated up, or 1 oz |
| Cores drilled and plated as buried via pairs | Thin starting foil |
| Second layer, under laser-drilled blind vias | 1 oz: most designs with 0.5 oz there suffered opens. Thinner only with the fab's written confirmation: [hdi-build-up-materials-and-via-formation.md](./hdi-build-up-materials-and-via-formation.md) |
| High current | 2 oz or more. Consider it when one device draws more than about 40 A DC, when the board distributes 20 to 50 A in total, when the voltage drop must be very low, or for heat spreading |
| Above 3 oz | Harder to process; 4 oz can mean special order and lead time |

<!-- rule: STK-23 -->
### Finished Copper on Inner and Outer Layers
- **Action**: Calculate impedance, resistance and current with finished copper, not with foil weight. Ask the fab whether it plates the whole outer layer or only the holes, and note it in the stackup table.
- **Limit / Target** (typical values, confirm with your fab): See the table.
- **Conditions**: Etching and cleaning thin the inner layers. Hole plating adds copper to the outer layers unless resist covers them. Inner layers are not plated on boards with only through holes. Hole wall plating is in [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).
- **Exceptions / Trade-offs**: The same width gives different impedance on inner and outer layers. Traces are not rectangular after etching, more so with heavy copper. For outer traces below 6 mil (0.15 mm) on a plated layer ask the fab first: [dfm-and-fabrication.md](./dfm-and-fabrication.md). At 4 mil (0.10 mm) or less it may need thinner foil. Do not let the fab change copper thickness to reach an impedance: the current capacity changes with it.
- **How to Check**: The copper thickness in each calculation equals the finished value of that layer in the fab's stackup report.

| Layer and foil | Finished thickness |
| :--- | :--- |
| Inner, 0.5 oz | about 0.6 mil (15 µm) |
| Inner, 1 oz | about 1.2 to 1.3 mil (30 to 33 µm) |
| Outer, 0.5 oz foil, plated | about 1.8 to 2.1 mil (46 to 53 µm); one low-cost fab only 35 µm (1.4 mil) |
| Outer, 1 oz foil, plated | about 2.3 to 2.8 mil (58 to 71 µm), depending on the process |
| Outer, 1 oz foil, only holes plated | about 1.35 mil (34 µm) |

<!-- rule: STK-24 -->
### Minimum Copper After Processing
- **Action**: Use the minimum of the table, not the typical value, for worst-case current, resistance and voltage drop.
- **Limit / Target** (standard values from IPC-2221, confirm against the current standard revision): See the table.
- **Conditions**: Smallest acceptable conductor thickness by starting foil. A similar table for judging delivered boards is in IPC-A-600.
- **Exceptions / Trade-offs**: The external column assumes a plated layer. If the fab plates only the holes (STK-23), do not use it: ask for the guaranteed minimum.
- **How to Check**: The worst-case calculation names the foil weight and layer type and uses the matching minimum, or process data of the fab on finished conductors.

| Starting foil | Inner layer, minimum | Outer layer after plating, minimum |
| :--- | :--- | :--- |
| 1/8 oz | 3.5 µm (0.14 mil) | 20 µm (0.79 mil) |
| 1/4 oz | 6 µm (0.24 mil) | 20 µm (0.79 mil) |
| 3/8 oz | 8 µm (0.31 mil) | 25 µm (0.98 mil) |
| 0.5 oz | 12 µm (0.47 mil) | 33 µm (1.30 mil) |
| 1 oz | 25 µm (0.98 mil) | 46 µm (1.81 mil) |
| 2 oz | 56 µm (2.20 mil) | 76 µm (2.99 mil) |
| 3 oz | 91 µm (3.58 mil) | 107 µm (4.21 mil) |
| 4 oz | 122 µm (4.80 mil) | 137 µm (5.39 mil) |

<!-- rule: STK-25 -->
### How Much of the Stackup to Fix
- **Action**: Own and record the stackup yourself, but fix only what the design depends on, using the table. Before you copy a prototype recipe into the production drawing, check that the production fab can get the materials.
- **Limit / Target** (material data): The same 4 mil (0.10 mm) of FR-4 has a dielectric constant from 3.91 to 4.37 at 1 GHz, depending on the glass and resin. Values by construction, and foil classes: [high-speed-materials-and-loss.md](./high-speed-materials-and-loss.md).
- **Conditions**: When you fix materials, allow no change until the impedance has been recalculated. A changed construction is the most common reason why boards from two fabs differ.
- **Exceptions / Trade-offs**:
  - Sources disagree. Specifying impedance alone can reduce cost, delays and refused bids. Fixing every glass style can prevent inconsistent performance. Use the table as the default.
  - In every row the copper thickness stays fixed (STK-23).
  - In every row also fix each dielectric that insulates between layers at very different voltages: minimum pressed thickness ([clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md)) and number of plies ([laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md)).
  - If the laminate was accepted by a reflow or CAF (conductive anodic filament) test, fix that laminate and its maker in every row.
- **How to Check**: Choose one of the first three rows. Add any special laminate and CAF controls. Check the drawing against all applicable restrictions above and below. Include no unnecessary brand or glass style. See [fab-assembly-release-and-reviews.md](./fab-assembly-release-and-reviews.md) and [impedance-control.md](./impedance-control.md).

| Board | You fix | The fab may choose |
| :--- | :--- | :--- |
| No controlled impedance | Layer order, thickness, copper, laminate class, minimum thickness of insulating dielectrics | Its standard build for this layer count, material brand |
| Controlled impedance, ordinary speed | The above, impedance values and reference planes, other minimum dielectrics if needed | Trace width, dielectric height and dielectric constant, to reach the impedance |
| High speed, where crosstalk, plane capacitance or equal behavior from several fabs matters | The above, plus laminate type, pressed thickness, glass style and resin content of every dielectric opening, and the foil profile class (for smoother foil its roughness or product name) | Nothing without your recalculation and approval |
| Special laminate for loss, space flight or RF | Also fix material on affected layers. For material-controlled space flight builds fix all materials | The fab may choose ordinary laminate elsewhere only where the other controls allow. Stay within class, name it before release and check the mix per [high-speed-materials-and-loss.md](./high-speed-materials-and-loss.md) and [laminate-selection.md](./laminate-selection.md) |
| Any board with a CAF risk (lasting DC bias between close holes, tracks or other copper, humidity, long life), or a multilayer board with 50 mil (1.27 mm) through-hole connectors | In addition to its row: glass style and resin content of the openings concerned: [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md) | Nothing in these openings without your approval |

<!-- rule: STK-26 -->
### Stackup Review With the Fab Before Layout
- **Action**: Before you design impedance-controlled structures, look at the fab's standard stackups and stocked materials, and adapt the layout to one if you can. Have the fab review any other stackup, and every stackup with controlled impedance, before routing starts.
- **Conditions**: Any controlled impedance, differential pair, special material or custom dielectric. Name special materials before the stackup is settled, and check their supply for production too.
- **Exceptions / Trade-offs**: Adapting often changes the layout only slightly and can save thousands of dollars and weeks. A custom construction is justified by a physical limit, such as a minimum dielectric, or by impedance, crosstalk or capacitance.
- **How to Check**: Compare the fab's report with your request: overall thickness, pressed dielectric of each opening, finished copper, line widths, simulated impedance, drill depth and aspect ratio. Resolve each difference before routing.

Request and fab's report for one ten-layer transmitter board. The controlled L1 and L2 lines illustrate fab adjustments only. This order conflicts with STK-11 (see [HSL-18](./high-speed-materials-and-loss.md)).

| Item | Requested | Fab's report |
| :--- | :--- | :--- |
| Thickness | Standard 62 mil (1.57 mm) | Specified as 66.0 ±6.6 mil (1.68 ±0.17 mm), because 62 mil made one dielectric too thin. Expected over mask and plated copper: 71.2 mil (1.81 mm) |
| L1 coplanar line, 50 ±5 Ω | 18.50 mil (0.47 mm) wide | Plotted 19.25 mil (0.489 mm), finished 18.50 mil, simulated 51.6 Ω |
| L2 stripline, 50 ±5 Ω | 4.00 mil (0.102 mm) wide | Plotted 5.25 mil (0.133 mm), finished 4.75 mil (0.121 mm), simulated 49.9 Ω |
| Blind vias | Smaller hole | Hole enlarged: too deep for its diameter |
| Laminate | Low loss for the 50 Ω lines on L1 and L2 | Low-loss material only from L1 to L3, FR-4 type elsewhere |

<!-- rule: STK-27 -->
### Stacking Stripes at the Board Edge
- **Action**: On high-speed multilayer boards, draw a copper stripe on every layer across one routed board edge, each longer than the one above. Routing the board out of the panel exposes them, so the layer order can be seen by eye and the thicknesses measured under a microscope.
- **Limit / Target** (rule of thumb): Stripe 50 mil (1.27 mm) wide, half inside and half outside the outline. Length 200 mil (5.1 mm) on L1 and 100 mil (2.5 mm) more on each further layer: 200 + 100 × (n − 1) mil on layer n, or 1100 mil (27.9 mm) on L10. Place the stripes above one another, aligned at one end. Add a trace segment 50 mil long and 5 mil (0.13 mm) wide across the edge, 50 mil beyond the other end of each stripe. Keep at least 10 mil (0.25 mm) between a stripe and any other copper, and indent planes to get it.
- **Conditions**: The stripes belong to no net. They cost nothing and, unlike a coupon, stay with the board.
- **Exceptions / Trade-offs**: The 10 mil is a fabrication distance, not a voltage spacing. Keep stripes away from hazardous voltages, and never let them cross or shorten an isolation gap: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md). They are deliberately exempt from the copper-to-edge pullback in that file.
- **How to Check**: Overlay all copper layers at that edge. The stripes align at one end, grow in step with the layer number and touch nothing. A fabrication note tells the fab not to remove or change them. On delivered boards read the order at the edge.

## Common Pitfalls, Myths & Trade-offs

<!-- rule: STK-28 -->
### Myth: An Odd Layer Count Saves Money
- **Action**: Use an even number of layers. If five are enough, order six and use the extra layer as a plane or for routing.
- **Conditions**: Copper layers are made in pairs. For an odd count the fab normally builds the next even number and etches one layer away, so a five-layer board costs more than a six-layer board. An odd count is also harder to balance.
- **Exceptions / Trade-offs**: An odd build can be right when routing or a thicker dielectric calls for it. Then keep the core thicknesses balanced. Five-layer example: three equal cores, L1-L2, L3-L4, and L5 on a core with copper on one side only. This puts cores on the outside; the cost, the yield risk and how the fab should make the single-sided core are in [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md). A single-sided board (STK-02) is one layer by nature.
- **How to Check**: Count the copper layers, planes included. An odd number above one needs a stated reason, balanced cores and the fab's agreement.

<!-- rule: STK-29 -->
### Myth: The Fab Can Flatten a Warped Design
- **Action**: Design flatness in with STK-15 and STK-16. Do not accept mechanical straightening as the cure for an unbalanced stackup.
- **Conditions**: A board bent flat returns to its natural shape in the heat of reflow or wave soldering.
- **Exceptions / Trade-offs**: Board and package warpage add up at BGA joints: [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md). Acceptance limits for bow and twist, which are tighter with surface-mount parts, are in [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md).
- **How to Check**: If delivered boards warp, or were flattened, check symmetry and copper balance first. Ask the fab for flatness measured after a reflow cycle, not only as delivered.

<!-- rule: STK-30 -->
### Myth: Flooding Every Layer Balances the Stackup
- **Action**: Do not pour copper on every layer at random for balance. Give each signal layer a solid neighboring plane, mirror the stackup, and add fill only where a core side or a layer is clearly sparse.
- **Exceptions / Trade-offs**: Two sources advise pours in all open areas, for balance, even etching and even plating. Fill at the sparse places meets the first two aims; for plating use thieving: [dfm-and-fabrication.md](./dfm-and-fabrication.md). Fill for plane capacitance needs its own calculation: [power-integrity-and-pdn.md](./power-integrity-and-pdn.md).
- **How to Check**: Each fill area on a signal layer has a stated purpose (balance, capacitance, heat, or another one accepted in [grounding-and-return-paths.md](./grounding-and-return-paths.md)), a net, and vias to its plane if there is one. Only thieving pads have no net. A general fill against crosstalk or EMI is not accepted.

<!-- rule: STK-31 -->
### Myth: The Fewest Layers Give the Lowest Cost
- **Action**: Remove layers only until the next step would leave a signal layer or a power plane without its neighboring ground plane.
- **Conditions**: Boards with fast edges. The money saved is then spent on EMI fixes. A multilayer board costs more, but better signal integrity, supply noise and EMC typically more than make up for it.
- **Exceptions / Trade-offs**: Do not add layers by reflex either: each adds cost, and yield drops on thicker, more complex boards. A two-layer board with a whole ground plane (STK-04) satisfies this rule. The exceptions of STK-10 apply.
- **How to Check**: Before removing a layer pair, repeat the check of STK-10 on the reduced stackup. Compare the saving with the cost of one failed EMC test and respin.

## Related Topics

- [laminate-selection.md](./laminate-selection.md): grades, thermal data, lead-free suitability.
- [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md): foil or core build, prepreg, glass style, plies.
- [high-speed-materials-and-loss.md](./high-speed-materials-and-loss.md): Dk and loss, foil classes, mixed laminates.
- [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md): isolation gaps, insulation between layers.
- [impedance-control.md](./impedance-control.md): trace width, tolerance, notes.
- [power-integrity-and-pdn.md](./power-integrity-and-pdn.md): power by plane or trace, plane pairs, fill.
- [layout-setup-and-routing-strategy.md](./layout-setup-and-routing-strategy.md): signal layers from part density.
- [grounding-and-return-paths.md](./grounding-and-return-paths.md): plane continuity, layer changes, straps, pours.
- [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md): current and voltage drop.

## Not Covered Here

- A percentage limit for copper imbalance between layers, and a way to calculate warpage. Ask the fab for its design rules.
- A data rate at which a board needs more layers or a fixed laminate construction. Decide by STK-02 and STK-25.
- A maximum board thickness for lead-free through-hole soldering. Ask the assembler, with the pins' actual copper connection.

## Quick Review Checklist

- [ ] Every layer in the stackup table has a use, finished copper, dielectric and reference plane, and the sum meets the board thickness (STK-01, STK-19)
- [ ] Each layer pair above two has a stated reason (STK-02)
- [ ] Two-layer bottom ground stays continuous except for isolation, antipads and permitted cross-unders (straps at ≥0.5 in), or uses a planned grid (STK-04)
- [ ] Four layers have continuous L2 and L3 ground apart from isolation and antipads, or a justified permitted alternative (STK-05)
- [ ] Calculations use each actual signal-to-reference thickness (STK-06)
- [ ] No six-layer board uses signal, signal, power, ground, signal, signal (STK-07)
- [ ] Every signal layer has a neighboring plane and every power plane a neighboring ground plane, or one of the listed exceptions is stated (STK-10, STK-12)
- [ ] A multilayer board has at least one ground plane uncut apart from an isolation gap, and no plane or fill lies in an isolation gap (STK-10, STK-16)
- [ ] Each 3 mil prepreg opening between planes has two plies (STK-08)
- [ ] At most two signal layers lie next to each other between planes; if two lie outside a plane, the outermost carries no fast or controlled impedance net (STK-11)
- [ ] Keep signals out of charge-storing pairs. Above four layers, pair each power plane with an adjacent ground across thin dielectric. Signals can separate it from another ground on the opposite side. Only the separated STK-07 six-layer supply and STK-09 16-layer +5 V supply may lack a close pair, if they need little plane capacitance or get it from fill. Fast signals referencing power always meet all five GND-17 conditions (STK-05, STK-10, STK-12)
- [ ] On multilayer boards, controlled impedance layers are about 6 mil (0.15 mm) or less from their plane, or crosstalk was calculated at the real height (STK-13)
- [ ] Each buried via joins the two sides of one core, or of a subassembly plated before the next lamination (STK-14)
- [ ] Layer types, copper, dielectrics and materials mirror about the center, or the fab has agreed to each difference (STK-15)
- [ ] No core has solid copper opposite large empty areas, unless a mirrored core matches it or it is a two-layer board of nominal 1.6 mm (62 mil) or more; both sides of a core have the same copper weight, or the extra cost is accepted (STK-16)
- [ ] A two-layer board thinner than nominal 1.6 mm (62 mil) with a plane on one side has ground fill on the other (STK-17)
- [ ] The thickness is 62 mil (1.57 mm) or has a stated reason, and fits every edge connector and through pin (STK-18, STK-20)
- [ ] The drawing gives thickness, tolerance and measuring surfaces; the tolerance is no tighter than needed (STK-19)
- [ ] Foil other than 0.5 or 1 oz has a calculation or a fab requirement behind it (STK-22)
- [ ] Impedance and typical resistance use finished copper; worst-case current and voltage drop use the minimum copper (STK-23, STK-24)
- [ ] Drawing fixes only required details across applicable rows, including minimum pressed thickness and ply count between layers at very different voltages (STK-25)
- [ ] Before routing, the fab reviews every nonstandard stackup and every build with controlled impedance, differential pairs, special materials or custom dielectrics. Resolve each difference (STK-26)
- [ ] Stacking stripes, if used, align at one end, grow by layer, stay 10 mil (0.25 mm) or more from other copper, and keep clear of hazardous voltages and isolation gaps (STK-27)
- [ ] The layer count is even, or a multilayer odd count has a reason, balanced cores and the fab's agreement (STK-28)
- [ ] Fill on signal layers has an accepted purpose, a net, and vias to its plane if there is one (STK-30)
