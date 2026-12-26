# CAF, Corrosion, Tin Whiskers and Conformal Coating

## When to Read This

- Holes, traces or planes at different DC potentials sit close together in a long-life or humid product.
- You choose a laminate or glass style against conductive anodic filaments.
- The board can get damp, dirty or cold enough for condensation, or carries high-impedance circuits.
- Parts, pads or cases have pure tin or bare silver.
- You choose a conformal coating or potting and the areas to keep free.

Where to start:
- Via field or connector with DC bias between holes: CAF-01 to CAF-05; CAF-10 for the glass, above all at 50 mil through-hole connectors.
- Laminate choice for a humid product: CAF-01, CAF-08 to CAF-11.
- Coating decision, before placement is final: CAF-23, CAF-24, CAF-32, then CAF-29 for the areas to keep free.
- Coated board going to release: CAF-25, CAF-26, CAF-29 to CAF-32, CAF-35.

Terms: CAF = conductive anodic filament, a copper salt that grows inside the board along the glass, from the anode (positive) to the cathode (negative). Dendrite = metal growing between conductors across a damp surface. Bias = lasting DC voltage between two conductors. RH = relative humidity. Wall to wall = distance between the drilled walls of two holes. Coating codes: AR acrylic, ER epoxy, SR silicone, UR urethane, XY parylene (para-xylylene).

## Core Rules & Quantitative Guidelines

<!-- rule: CAF-01 -->
### Rating the CAF Risk
- **Action**: Before placement, rate the board for CAF. The risk is real where three things meet: DC bias between close conductors, a path along the glass, and moisture taken up at any time in the board's life. Lower it by removing one of them. Start with the layout, the cheapest place to do it.
- **Limit / Target** (physical limit): Below a certain humidity CAF does not form. That threshold depends on voltage and temperature, and the sources give no value.
- **Conditions**: See the table. Rate the humidity over the whole life, with transport and storage. A dry place of use does not rule CAF out.
- **Exceptions / Trade-offs**:
  - A filament is a short, not a slow drift. It can also burn away and grow again, which gives an intermittent fault that is very hard to find.
  - Filaments are typically no larger than 50 µm (2 mil) in diameter and 0.2 mm (8 mil) in length. This is no safe distance: wider gaps have failed (CAF-02).
- **How to Check**: The design file states the largest DC voltage between neighboring nets, the humidity in use, storage and transport, and the service life. If any row of "higher risk" applies, CAF-02 to CAF-11 are worked through.

| Lower risk | Higher risk |
| :--- | :--- |
| Low voltage | Lasting DC bias between close conductors. Growth gets faster with voltage |
| Office equipment, low humidity | Outdoor use, cars, military, aircraft |
| Dry storage and transport | Harsh or unknown storage and transport |
| Few, gentle heat steps | Lead-free soldering, repeated heat cycles (CAF-11) |

<!-- rule: CAF-02 -->
### Hole Wall Distance Against CAF
- **Action**: For products with a long service life, keep the walls of neighboring holes at different DC potentials at least 0.65 mm apart, and further where there is room.
- **Limit / Target** (rule of thumb from field data): 0.65 mm (26 mil) wall to wall. As pitch: drill + 0.65 mm, so 0.98 mm (39 mil) for a 0.33 mm (13 mil) drill, plus the allowance under How to Check.
- **Conditions**: Data from telecommunication boards with 365 cycles a year. One dicy-cured high-Tg FR-4 from one fab could be expected to last at least 20 years. The source states no bias voltage, so this is not a voltage or safety spacing.
- **Exceptions / Trade-offs**:
  - Spacing for voltage comes on top, and the larger value wins: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md). Never use 0.65 mm for an isolation barrier: its distance comes from the safety standard (CLR-07, CLR-08).
  - 0.65 mm guarantees nothing at high bias. At 100 V, 85°C and 85 percent RH, three of four "CAF-resistant" laminates failed at 25 mil (0.64 mm) hole to hole, in line with the glass (CAF-08). At 250 V, filaments grew even in a corrosion test coupon with 2 mm (79 mil) spacing.
  - Dicy-cured high-Tg FR-4 suits lead-free soldering poorly: [laminate-selection.md](./laminate-selection.md). For another laminate or fab, ask for test data.
  - Where fine pitch leaves less, group equal potentials, stagger holes (CAF-04) and use a laminate tested at the actual spacing and bias (CAF-08). Recheck bias after regrouping. A pair without DC bias falls outside this check.
  - Models of barrel fatigue favor dense hole fields. That is no reason to go closer: [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md).
- **How to Check**: For each DC-biased pair subtract both drill radii from center distance. By default also subtract the fab's allowed drill wander and copper wicking (at most IPC-A-600) for each hole. Count combined pair allowances once. Below 0.65 mm fails this distance target regardless of mitigation. Assess mitigation and test evidence separately. Fabrication minimum: [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).

Test at 65°C, 85% RH, 10 V, 500 h, holes aligned with glass (chart readings; wall-to-wall vs. center-to-center and control laminate are unstated; some failures may be contamination, not CAF):

| Hole to hole | Failed circuits, control laminate | Failed circuits, better laminate | Better laminate, average log10 of ohms, start → end |
| :--- | :--- | :--- | :--- |
| 10 mil (0.25 mm) | 80% | 20% | 9.75 → 9.45 |
| 15 mil (0.38 mm) | 55% | 20% | 10.4 → 10.0 |
| 20 mil (0.51 mm) | 35% | about 16% | 10.8 → 10.05 |
| 25 mil (0.64 mm) | about 10% | none shown | 10.9 → 10.85 |

The better laminate averages well, yet up to 20 percent of its circuits fail. Ask for the share of failures.

<!-- rule: CAF-03 -->
### Which Conductor Pairs to Check First
- **Action**: Check CAF distances on inner layers in this order: hole wall to hole wall, hole to trace or plane, trace to trace, then layer to layer.
- **Limit / Target** (physical limit, trend only): Life rises steeply with distance and falls with voltage. In one hole-to-hole model the spacing term is L⁴/V², where L is the distance and V the voltage. In that term, half the distance costs a factor of 16 and twice the voltage a factor of 4.
- **Conditions**: Inner layers are not protected. Failure started in the most deeply buried layers. Copper close to the glass fibers speeds up growth.
- **Exceptions / Trade-offs**: Two other models use L²/V and Lⁿ/V. All of them have material constants that the sources do not give. Use them to compare two layouts, never to calculate a life or a smallest distance.
- **How to Check**: Run DRC by net class for drilled hole to hole, hole to copper and copper to copper on inner layers, and list the closest pair of each kind that carries DC bias.

<!-- rule: CAF-04 -->
### Stagger Biased Holes Against the Glass Weave
- **Action**: Place close holes at different DC potentials diagonally to the glass yarns, so that no glass bundle runs from one hole to the other.
- **Limit / Target** (geometry, no tested value): To screen for staggering, require absolute center offset on each weave axis greater than the sum of drill radii (one diameter for equal drills). This excludes a straight yarn line touching both holes. No tested offset or bundle width is given.
- **Conditions**: Yarns run at 0 and 90 degrees to the panel edge. Shorts come fastest where one bundle links two pads. Tests found staggered holes better than holes in line.
- **Exceptions / Trade-offs**:
  - A row along the warp (grain) can be the harder case, because its yarns are sometimes packed more densely and wet out worse. Ask the fab how the board lies on the panel.
  - Wicking enlarges the conductive zone by an unspecified amount. Keep the drill screen unchanged. Check wicking separately (CAF-02 and CLR-18 in [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md)).
  - Staggering lowers the risk but does not replace distance (CAF-02) or material (CAF-08).
- **How to Check**: On the drill layer use panel axes even for rotated boards. Neither drill wall may touch or enter the other's drill-width strip along either axis. Alternatively meet CAF-02 distance. Report staggering separately from distance.

<!-- rule: CAF-05 -->
### Biased Plane Next to a Hole or Pin
- **Action**: Treat the gap between an inner plane and a hole or pin at another DC potential as a CAF site. Set the antipad from the voltage, not from a general minimum gap.
- **Limit / Target** (example of a failure, not a limit): 5 mil (0.13 mm) between a +20 V plane and a −20 V pin on military hardware failed completely in the field.
- **Conditions**: The filament grew from the plane, the anode, to the pin. It held copper and bromide, and matching flux residue was found inside the board.
- **Exceptions / Trade-offs**: Default gaps in layout software and in a fab's capability table state no voltage. Take the gap from the voltage and the applicable standard: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md) (its rules CLR-04 and CLR-18).
- **How to Check**: For each plane, list the holes with a DC voltage to it. Per hole type, note voltage, smallest gap after drill wander, registration and wicking, and the spacing the standard requires. The gap is at least that spacing. For long life or humidity, CAF test data cover this gap and voltage.

<!-- rule: CAF-06 -->
### DC Voltage Through a Thin Dielectric
- **Action**: Check CAF also through the board: between a DC-biased trace or plane and the copper layer above or below it. Reduce the DC voltage across a thin dielectric where you can.
- **Limit / Target** (measured example): 100 V DC between traces and ground planes, 65°C, 95 percent RH, 10 days: filaments punched through the dielectric. With 100 V AC or no bias it did not happen. Fewer failures occurred at lower voltage. The dielectric thickness is not stated.
- **Conditions**: Copper compounds grow along the fibers from the positive trace to the plane. The short then burns the epoxy, and traces have melted.
- **Exceptions / Trade-offs**: Conformal coating does not help. A urethane coating seemed to make it worse. Take the minimum dielectric thickness and ply count from [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md) and [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md).
- **How to Check**: Mark each pair of facing layers in the stackup with its largest DC voltage. In products at higher risk (CAF-01), the pair with the highest voltage per thickness has layer-to-layer CAF data at that voltage and thickness. Without data, lower the voltage or make the dielectric thicker.

<!-- rule: CAF-07 -->
### Very Small Holes on a 0.5 mm Grid
- **Action**: Use very small drilled holes on a 0.5 mm grid only in products that stay in a controlled environment without humidity.
- **Limit / Target** (rule of thumb): Holes around 114 µm (4.5 mil) on a grid of 0.5 mm (20 mil).
- **Conditions**: Such fields tend to craze: fine cracks form in the laminate, and filaments grow in cracks.
- **Exceptions / Trade-offs**: Laser microvias can sit closer together than drilled holes, because no drill damage or drill wander is expected. The source says this of CAF test boards, without a pitch: confirm your spacing with CAF test data (CAF-08). Life of small holes: [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md).
- **How to Check**: Screen drilled pitches ≤0.5 mm. Apply the restriction only to the cited drill/grid combination in use, storage and transport. No tolerance defines “around”. For uncertain sizes or tighter grids request applicable data and leave extrapolations unverified. Consider wider grids or tested laser microvias.

<!-- rule: CAF-08 -->
### Ask for CAF Test Data, Not for a Label
- **Action**: Where CAF matters, choose a laminate with CAF test results at your smallest spacing and your bias or higher. Do not accept the words "CAF-resistant" as proof. Fix the tested resin, glass cloth, glass finish and laminate maker with the fab.
- **Limit / Target** (measured example, read from charts): See the table: four FR-4 laminates sold as CAF-resistant, 100 V, 85°C, 85 percent RH, holes in line with the glass. Pass = drop of less than a factor of 10. A value of 6 means failed.
- **Conditions**: The term has no agreed meaning. Results depend on laminate, maker, fab and hole pattern.
- **Exceptions / Trade-offs**:
  - The resin name alone proves nothing. With one resin, made by one fab at the same time, 40, 20, 0 and 0 percent of the coupons failed by 600 h. Only glass cloth and resin treating differed.
  - A new glass supplier or glass finish is a new material. After three lead-free reflows, with 16 mil (0.41 mm) wall to wall, 100 V, 65°C and 85 percent RH, one glass held about 10¹⁰ Ω for 1000 h. With another glass and finish, coupons fell to about 10⁴ to 10⁷ Ω, some almost at once.
  - CAF-resistant laminate often costs more. Keep it for products that need high reliability. A test far harsher than the use can rule out good, cheaper material.
- **How to Check**: The report names spacing, hole pattern, bias, climate, hours, preconditioning by reflow, failure limit and share of failed circuits. The laminate and glass in the fab's stackup are those in the report. Test method: [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md).

| Laminate | 15 mil (0.38 mm), log10 of ohms at 100 / 500 / 1000 h | 25 mil (0.64 mm), same | Result |
| :--- | :--- | :--- | :--- |
| A | 6.9 / 6.0 / 6.0 | 8.75 / 6.0 / 6.0 | Fail |
| B | 8.0 / 7.5 / 7.35 | 8.45 / 7.6 / 7.5 | Pass |
| C | 8.45 / 6.0 / 6.1 | 8.65 / 6.1 / 6.05 | Fail |
| D | 6.35 / 6.05 / 6.0 | 8.3 / 6.85 / 6.7 | Fail |

<!-- rule: CAF-09 -->
### Laminate Families Ranked by CAF Resistance
- **Action**: Use the ranking for a first choice. Take BT (bismaleimide triazine) where filaments must be ruled out as far as possible, then confirm with test data (CAF-08).
- **Limit / Target** (rule of thumb): Best to worst: BT > cyanate ester > CEM-3 > G-10 > FR-4 ≈ polyimide > epoxy/Kevlar > MC-2.
- **Conditions**: G-10 is woven glass with epoxy that is not flame retardant. CEM-3 is similar with chopped glass. MC-2 is a polyester and epoxy blend with a chopped glass core. The ranking merges tests by three groups.
- **Exceptions / Trade-offs**:
  - Polyimide is no step up from FR-4 for CAF.
  - The ranking covers CAF only. Cyanate ester ranks well here and has other drawbacks: [laminate-selection.md](./laminate-selection.md).
  - The IPC-4101 sheet for BT/epoxy (/30) is listed only as UL 94 HB. Where the product needs V-0 or V-1, confirm the class on the data sheet before you choose BT: [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md) (LPC-04).
  - Filaments need glass or another reinforcement. An unreinforced dielectric avoids them.
- **How to Check**: The family on the drawing is known. If polyimide or cyanate ester was chosen, a reason other than CAF is written down. The UL 94 class of the chosen sheet meets the product requirement.

<!-- rule: CAF-10 -->
### Glass Style and Resin for CAF
- **Action**: For boards at risk, choose thin glass that resin wets out completely, and enough resin. Prefer spread glass such as 1067 and 1086 to 106 and 1080.
- **Limit / Target** (typical values): See the table. Less resin and thicker glass mean more damage at the hole wall when drilling.
- **Conditions**: Keep a layer of resin between copper and glass. In a test with 8 mil (0.20 mm) lines and 9 mil (0.23 mm) spaces, a thicker surface resin layer gave fewer shorts between neighboring conductors. Resin fill: [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md).
- **Exceptions / Trade-offs**:
  - Take care with 50 mil (1.27 mm) through-hole connectors in multilayer boards with 7628 glass. Wide glass can split when drilled, and copper then seeps between the layers. The board can pass its electrical test and short later, which has caused several fires. The source does not define the 50 mil: by default read it as pin pitch, and ask for another glass style.
  - Avoid spread glass where resin of a neighboring prepreg ply must flow through it to fill thick inner copper: [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md) (LPC-17).
  - More resin raises the z expansion and shortens the life of plated holes. By default take a content that wets and fills the glass, not the highest on offer (LPC-18).
  - Resins with high purity, low water uptake and few ions help where CAF is critical. Chloride left in epoxy feeds the reaction.
- **How to Check**: The stackup names a glass style for each ply. Biased hole fields and 50 mil connectors have no 7628 around them, or the fab has shown cross-sections and CAF data for that pattern.

| Construction | Glass thickness | Resin share |
| :--- | :--- | :--- |
| Double-sided, 1.5 mm (59 mil), eight sheets of 7628 | 0.175 mm (6.9 mil) per sheet | 30 to 40% |
| Multilayer, thicker cloth | 0.10 mm (3.9 mil) per layer | 45 to 50% |
| Multilayer, thinnest cloth | 0.035 mm (1.4 mil) per layer | 55 to 65% |

<!-- rule: CAF-11 -->
### CAF Questions for Laminate Maker, Fab and Assembler
- **Action**: For a board at risk, send the questions in the table before you release it.
- **Limit / Target** (rule of thumb): FR-4 can separate from its glass above about 260°C (500°F). Heat cycles do the same. The source does not name the cure. In a test with six reflows at 260°C, dicy-cured boards failed and phenolic ones survived, so choose the class in [laminate-selection.md](./laminate-selection.md) (LAM-06, LAM-07).
- **Conditions**: Filaments need a gap between glass and resin. Poor wetting, drilling, depaneling and soldering heat all make such gaps. Lead-free soldering raises CAF failures clearly.
- **Exceptions / Trade-offs**: Many materials suited to lead-free do better after reflow, so ask for data after reflow and do not assume either way. Measles (white spots at weave crossings) did not add to CAF in tests, but are not accepted at high voltage: [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md).
- **How to Check**: Each question has a written answer, and the number of heat steps is agreed.

| Ask | Question |
| :--- | :--- |
| Laminate maker | Does the resin wet the glass completely? Does the glass finish (coupling agent) suit this resin, and does the bond survive drilling and use? |
| Laminate maker | Is the glass cleaned before each coating? Is the chloride left in the resin low? Does the curing agent take up moisture? |
| Laminate maker | Is the material stable at the lead-free peak, and does it expand little? |
| Fab | How are drill wear, cracks at the hole wall and wicking controlled? |
| Fab | How are desmear and first copper limited so that they do not attack the glass bond? How are they rinsed? |
| Fab | How clean are inner layers before lamination? How is prepreg stored? Does the press cycle fill the glass without voids? |
| Assembler | How many heat steps are there, and how long above Tg (glass transition temperature)? How are boards separated? |

<!-- rule: CAF-12 -->
### CAF in Rigid-Flex Boards
- **Action**: Check biased holes and planes in the glass-reinforced sections of a rigid-flex board like those of a rigid board.
- **Conditions**: The film layers contain no glass and are immune. Filaments also grow in cracks left by delamination.
- **How to Check**: Mark the sections with glass in the stackup. For each biased hole there, CAF-02 to CAF-05 are done.

<!-- rule: CAF-13 -->
### Fine Spacing Under DC Bias on the Surface
- **Action**: Treat fine-pitch pads and close traces with a DC voltage between them as a dendrite risk. Widen the gap where there is room. Otherwise ask for a clean board or a harmless flux residue, and keep moisture away.
- **Limit / Target** (physical limit, trend only): Electric field E = V/d, with V the voltage and d the gap. Risk rises as the gap shrinks. The sources give no safe field or gap.
- **Conditions**: Four things act together: board and metal, contamination, voltage gradient and moisture. Without a water film on the surface nothing migrates. Heat speeds it up. Trouble from residue on bare boards is usually seen at low voltage, 10 V or less, so low voltage is no protection.
- **Exceptions / Trade-offs**:
  - Dendrites can burn off and grow back, which looks like a random fault. An arc can leave a carbon track for good.
  - Solder alloys differ. Published potentials of their metal pairs (lower resists corrosion better): eutectic Sn-Pb 0.010 V, Sn-51In 0.201 V, Sn-57Bi 0.323 V, Sn-9Zn 0.624 V, Sn-3.5Ag 0.937 V, Sn-80Au 1.636 V.
- **How to Check**: List the smallest surface gaps with DC bias in each net class, and the voltage across each. For each, the spacing follows [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md), the flux and cleaning decision is made ([dfa-and-assembly.md](./dfa-and-assembly.md)), and moisture is kept out by enclosure or coating (limits in CAF-22), or a biased humidity test has passed.

<!-- rule: CAF-14 -->
### Condensation
- **Action**: Look for every moment at which the board is colder than the dew point of the air around it, even for minutes. Prevent it or prove by test that the board stands it.
- **Conditions**: Check the whole temperature range, switching on and off, and moves from cold to warm, humid air. Check whether water can drip from a colder cable or antenna onto the board. In water, dendrites grow very quickly, and faster at high voltage.
- **Exceptions / Trade-offs**: Coating helps against condensation, but it does not replace the humidity test (CAF-33). A device that always stays warmer than the air may not need a condensing test.
- **How to Check**: The test plan has a condensing humidity test, or a written reason, with board and air temperature for each operating state, why condensation cannot occur.

<!-- rule: CAF-15 -->
### Leakage in High-Impedance and Patient Circuits
- **Action**: Require extra spacing and cleanliness for analog measurement inputs and medical circuits with patient sensors. Low insulation resistance can disrupt analog measurements and cause patient shock.
- **Limit / Target** (physical limit, trend only): Surface resistance R = ρ × d / A, with ρ the resistivity, d the gap and A the leakage cross-section. Half the gap gives half the resistance. Never estimate actual resistance from this geometry.
- **Conditions**: Insulation resistance varies with process chemicals and falls gradually in humidity with ionic contamination.
- **Exceptions / Trade-offs**: Neither cleaning nor coating replaces the medical safety standard’s isolation, creepage and clearance requirements ([clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md), CLR-04, CLR-07, CLR-08). Cover-coat sensitive flex conductors. After humidity in one 100 V AC test, resistance between two covered flex traces fell about a hundredfold ([flex-materials-and-coverlay.md](./flex-materials-and-coverlay.md), FLM-29). Use measured DC values for leakage.
- **How to Check**: After humidity measure assembled insulation resistance R per sensitive net, uncoated and again if coated (CAF-27). At the specified DC test voltage V compare leakage V/R with its allowed maximum, or R with a matching minimum. Missing conditions or limits leave compliance unverified.

<!-- rule: CAF-16 -->
### Flux Residue on Bare Copper
- **Action**: Do not leave organic acid flux residue on bare, biased copper in humid use. Cover the copper with mask or finish, and have the residue removed or proven harmless.
- **Limit / Target** (measured example): See the table: rise of trace resistance in percent as copper corrodes. Load 1 is 4.5 × 10⁻⁴ mol of acid, load 2 twice that. Averages of ten uncoated traces on single-sided epoxy glass.
- **Conditions**: Twice the residue gave clearly more than twice the corrosion. Malic acid was the worst.
- **Exceptions / Trade-offs**: A hotter test is not a harder one. At 85°C most acid evaporates or breaks down, and little corrosion follows. A flux that passes at 85°C and 85 percent RH can still corrode at 40 or 60°C.
- **How to Check**: In products for humid use, no biased trace or test pad is bare copper. The flux corrosion report includes a test at 60°C and 93 percent RH, as the source recommends (40°C is not hot enough). 10 days should be enough. Flux choice and washing: [dfa-and-assembly.md](./dfa-and-assembly.md).

| Acid | 85°C/85% RH, 7 days, load 1 | 40°C/93% RH, 20 days, load 1 | Same, load 2 | 60°C/93% RH, 20 days, load 1 | Same, load 2 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Abietic | 0.1 | 0.2 | 1.5 | 0.4 | 1.6 |
| Succinic | 0.1 | 0.2 | 2.0 | 0.5 | 2.1 |
| Glutaric | 0.1 | 0.7 | 3.6 | 0.8 | 4.3 |
| Adipic | 0.1 | 0.6 | 3.4 | 1.1 | 3.7 |
| Malic | 0.2 | 0.9 | 6.9 | 2.0 | 8.7 (nine traces, one broke) |

<!-- rule: CAF-17 -->
### Bare Silver Next to Another Potential
- **Action**: Leave no immersion silver exposed and unsoldered beside a conductor at another potential where residue and moisture can occur.
- **Conditions**: Silver ions move easily in an electric field. Exposed silver can also tarnish and creep.
- **Exceptions / Trade-offs**: Do not count on solder mask as a barrier. Dendrites can grow under it.
- **How to Check**: On a board with silver finish that can see moisture, compare mask and paste layers. Every pad without paste is covered, soldered another way, or has no neighbor at another potential. Rules for this finish: [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md).

<!-- rule: CAF-18 -->
### Dissimilar Metals
- **Action**: Where different metals sit close together and moisture is possible, do not expose a small area of the less noble metal beside a large area of the nobler one.
- **Conditions**: Moisture joins the two into a cell, and the small area corrodes very fast. No voltage from the circuit is needed. A bias of the right polarity can speed it up.
- **Exceptions / Trade-offs**: A large area of the less noble metal next to a small noble one is seldom serious, above all if the two metals are close in potential.
- **How to Check**: List the places where different metals are exposed side by side. For each, note which one is less noble and compare the exposed areas. The less noble one is the larger, or both are sealed against moisture.

<!-- rule: CAF-19 -->
### Cleanliness of the Bare Board
- **Action**: State in the purchase documents how clean bare boards must be and how it is tested. This matters most for no-clean assembly, where nothing washes off fab residue. Control the parts as well.
- **Limit / Target** (standard value): The sources give no number. Use IPC-5701 for bare boards, J-STD-001 for assemblies. Confirm the current revisions.
- **Conditions**: Ionic and organic tests do not see each other's dirt. Ask for the one you need, or both. Boards with solder mask get an additional test before masking. Skip washing after assembly only if a qualification test shows it is safe.
- **Exceptions / Trade-offs**:
  - The usual extract (ROSE) test suits rosin flux that can corrode. Organic fluxes, as used in hot air solder leveling (HASL), may need ion chromatography.
  - Resin build-up layers can hold plating catalyst, normally palladium, that later migrates. Ask the fab to confirm its removal; the method is often a trade secret.
  - Some via plug materials leach ions later: [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md).
  - Voids and delamination between biased conductors collect moisture and residue. Chlorides and sulfides formed in industrial air act like flux residue and can also short conductors.
- **How to Check**: The fabrication notes name test, limit and stage (before mask, finished). Unwashed assemblies, no-clean included, have a qualification report covering their residue. Others show no visible residue of cleanable or activated flux. No finished assembly shows loose dirt, lint, dross or lead clippings.

<!-- rule: CAF-20 -->
### Water-Soluble Flux and HASL Fluids
- **Action**: On boards with tight biased spacing, avoid HASL and water-soluble fluxes that contain polyglycols, or have the exact product tested for CAF. Keep the time above Tg short.
- **Limit / Target** (measured example): Coupons with water-soluble flux and a hotter profile had ten times lower surface insulation resistance than with a gentler one. One reflow at 240 to 245°C with HASL fluid raised extracted bromide from 0.07 to 7.9 µg/cm². A second one gave 4.2 µg/cm². Chloride did not rise.
- **Conditions**: Polyglycols soak into the epoxy during soldering and make it take up more water. How much depends on temperature and on time above Tg.
- **Exceptions / Trade-offs**: Finishes without this fluid are in [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md).
- **How to Check**: If CAF-01 gives a higher risk and biased spacing is tight, the finish is not HASL, and flux data sheets or the supplier exclude polyglycols. Otherwise a CAF test was run on coupons that saw the same flux, fluid and profile.

<!-- rule: CAF-21 -->
### Tin Whiskers
- **Action**: Avoid pure tin and zinc plating next to close conductors, on the board and on parts. For high reliability, track the lead finish of every part, and replace or mitigate 100 percent tin.
- **Limit / Target** (typical values, no safe spacing): Commonly 50 µm (2 mil) long and 1 to 2 µm thick. Other sources: about 1 µm by some tens of µm; longer than 1 mm; 0.5 to 10 µm thick and up to 1 cm (0.4 in) long.
- **Conditions**: Whiskers grow from tin, zinc and cadmium. They need no voltage and no moisture. Stress in the plating drives them. They can touch the next lead or the enclosure, or break off and short something else. Leadless passives and leaded packages now often have pure tin ends.
- **Exceptions / Trade-offs**:
  - No measure removes the risk. Combine several from the table.
  - ENIG on the board avoids tin, but adds loss on RF traces: [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md).
  - Lead added to the tin is ruled out where RoHS applies, because it limits lead to 1000 ppm by weight. Bismuth or antimony have been noted to help.
- **How to Check**: The parts list has a column for lead finish. Each entry with 100 percent tin on a high-reliability board has a measure from the table. No design relies on a gap as protection.

| Measure | Note |
| :--- | :--- |
| Finish without pure tin or zinc | First choice |
| Matte tin over thick, pore-free nickel, no brighteners | Nickel keeps copper from stressing the tin |
| Anneal the tin, and reflow it above 232°C | 232°C is the melting point of tin |
| Dip leads in hot tin-lead solder | Practical for large odd-form parts, only where lead is allowed |
| Conformal coating | A whisker can pierce its own coating, but bends at the coating of the next lead. Needs even, sufficient thickness everywhere |

<!-- rule: CAF-22 -->
### Coating Under DC Bias, Heat and Humidity
- **Action**: Set spacing as if there were no coating, and do not use coating as a cure for CAF. Coating works on the surface. Filaments grow inside the board.
- **Limit / Target** (measured example): Coated combs, 8 mil (0.20 mm) lines and 9 mil (0.23 mm) spaces on 5 to 7 mil (0.13 to 0.18 mm) epoxy glass, failed within 2 to 5 days at 85°C, 80 percent RH and 78 V.
- **Conditions**: Shorts formed below the surface, or broke out at the anode and grew back through the coating. Shorts through the board came only above 75°C and 85 percent RH.
- **Exceptions / Trade-offs**: Only voltage spacing may use a safety standard's coated value under CLR-12 in [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **How to Check**: Verify any coating credit against CLR-12. Check CAF independently without credit.

<!-- rule: CAF-23 -->
### When to Coat a Board
- **Action**: Coat for a customer requirement, concealment or an unmet reliability need below. For prolonged or continuous wetting use a watertight enclosure and coat the boards inside. For other environmental exposure consider a sealed enclosure first.
- **Conditions**: Cleaning, masking, unmasking and touch-up add cost. Coating complicates repairs.
- **Exceptions / Trade-offs**:
  - Coating moves the impedance of surface traces. Fast surface lines are usually left uncoated: [impedance-control.md](./impedance-control.md).
  - It is too thin and soft against shock, vibration and handling. At most it supports parts in mild vibration; do not count on that with parylene (CAF-24). Heavy parts need staking: [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md).
  - Laminates that take up much water may need a coating: [laminate-selection.md](./laminate-selection.md).
- **How to Check**: Document each reason. Verify both measures for prolonged or continuous wetting (CAF-33). For other environmental protection explain why an enclosure alone falls short.

| Reason to coat | Note |
| :--- | :--- |
| Humid or condensing air | CAF-14, CAF-33 |
| Dirt, dust, corrosive gas, liquid splashes, mold, fungus | A clean coating does not feed mold |
| Loose debris | Above all in space hardware, where it floats around |
| High voltage close together, above all at altitude | Does not replace spacing (CAF-22, CAF-27) |
| Tin whiskers | CAF-21 |
| Customer requires it | Ask which type and thickness |
| Hiding the circuit | Thick opaque epoxy, or potting (CAF-36) |

<!-- rule: CAF-24 -->
### Choosing the Coating Type
- **Action**: Choose the type by temperature range, moisture and repair. Take acrylic, but not a UV-cured one, if boards will be repaired or changed. Take parylene if moisture protection comes first and no rework is planned.
- **Limit / Target** (material data; confirm on the data sheet): See the table. Ratings are for condensation / humidity / whisker mitigation.
- **Conditions**: The coating must survive the whole temperature range of the product.
- **Exceptions / Trade-offs**:
  - The sources disagree on silicone: one rates it poor in humidity, another calls it moisture resistant and uses it in cars. Default: use it in humidity only after a test.
  - They also disagree on temperature: epoxy up to 125°C or about 150°C, silicone from −70°C or from −55°C. Use the narrower range unless the data sheet says more.
  - Space and aircraft: one source rejects urethane and epoxy for outgassing, another uses urethane in space for low outgassing. Silicone can outgas too, above all the type cured at room temperature. Decide by outgassing data of the product, limits in [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md). Parylene gives off least.
  - Gas from silicone not fully cured can corrode the board. Silicone can also contaminate the work area and spoil adhesion elsewhere.
- **How to Check**: The coating data sheet covers lowest and highest product temperature. The type fits the repair plan.

| Type | Temperature | Ratings | Rework | Strengths | Limits |
| :--- | :--- | :--- | :--- | :--- | :--- |
| AR | −65 to 125°C | Good / excellent / good | Easiest, mild solvent such as acetone. UV-cured: hard | Easy to apply; military and consumer use | Solvent splash attacks it. Shrinks, may not suit all cold uses |
| ER | −40 to 125°C | Poor / poor / excellent | Very hard, not by solvent | Tough, chemical vapor, CTE near the board | Cure shrinkage stresses fragile parts, cracks |
| SR | −55 to 200°C (one source: from −70°C) | Excellent / poor / good | Sources disagree: hard, or fairly easy by scraping or heat. Default: hard | Flexible, heat; automotive | Low abrasion resistance, contaminates |
| UR | −65 to 125°C | Poor / good / excellent | Hard, by heat or scraping | Chemicals, solvents, adhesion | Hard, can crack. Browns when soldered through |
| XY | −65 to 200°C | All excellent | Almost impossible: abrasion or plasma | Most even, no pinholes, highest dielectric strength; biomedical | Vacuum batch process. Little support: parts need staking or bonding in any case, [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md) (SJT-35) |

- Some urethanes and silicones swell and loosen in solvent. Soaking a whole board stresses joints and parts.
- One table lists solvent removal for one epoxy type, but such solvents also attack board and parts.
- Repair opened parylene with another material. It does not stick well to itself.

<!-- rule: CAF-25 -->
### Cure Method and Its Side Effects
- **Action**: Name type and cure method together, and check the risks in the table with the coater.
- **Conditions**: All types but XY can be brushed or sprayed. All but XY and heat-cured ER can be applied by selective machine. For dipping use solvent-based UR, ER or AR, or UV-cured SR. XY is only vapor deposited. SR, ER and XY gain from a primer (CAF-31).
- **How to Check**: Drawing or process sheet gives type and cure method. Each risk in its row has an answer from the coater.

| Type and cure | Good for | Risks |
| :--- | :--- | :--- |
| UR solvent | Moisture, abrasion | Solvent fumes, moisture disturbs cure, long cure, can revert, not for cold, health hazard |
| UR heat | Moisture, abrasion, solvents, cold | Fumes, cure depends on thickness and mass, violent reaction with water |
| UR UV | Moisture, abrasion, solvents, cold | Incomplete cure in shadow, odor, brittle when hot, hard to rework, needs the right UV wavelength |
| SR room temperature | Moisture, heat, cold | Needs moisture to cure, short work life, high CTE |
| SR UV | Moisture, cold | Incomplete cure in shadow, odor |
| SR catalyzed | Moisture, heat, cold | Cure can be inhibited, difficult adhesion |
| ER solvent | Heat, abrasion | Fumes, cure can be inhibited, not for cold, difficult process, contamination, hard to rework |
| ER heat | Heat, abrasion, solvents | Cure depends on thickness and mass, high shrinkage, not for cold, poor cure at edges |
| ER UV | Abrasion, solvents | Incomplete cure in shadow, odor, brittle when hot, hard to rework, wavelength |
| ER catalyzed | Heat, abrasion, solvents | Cure can be inhibited, odor, short work life, hard to rework |
| AR solvent | Moisture, easy rework, simple cure | Fumes, flammable, strict viscosity control, cure can be inhibited |
| AR heat | Moisture, easy rework, simple cure | Cure depends on thickness and mass, can be inhibited, high shrinkage, not for cold |
| AR UV | Moisture, simple cure | Incomplete cure in shadow, odor, brittle when hot, hard to rework, wavelength |
| XY vapor | Moisture, abrasion, solvents, cold, full coverage | Difficult batch process, full masking of all areas to keep free, hard to rework |

<!-- rule: CAF-26 -->
### Coating Thickness and Inspection
- **Action**: Name the material specification, IPC-CC-830 (confirm the current revision), not only a trade name: [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md) (QLT-05). Specify the thickness by type, and have it measured on a coupon coated together with the boards. Ask for a coating with UV tracer so that gaps show under black light.
- **Limit / Target** (standard value; the source names no standard, so confirm in the current assembly standard, such as IPC-A-610): AR, ER and UR 0.03 to 0.13 mm (1 to 5 mil). SR 0.05 to 0.21 mm (2 to 8 mil). XY 0.01 to 0.05 mm (0.4 to 2 mil).
- **Conditions**: Too thin protects badly. Too thick hinders rework and can stop a board from fitting its rack or card guide.
- **Exceptions / Trade-offs**: One source describes coatings of up to 0.25 to 0.50 mm (10 to 20 mil) as thin. That is far above the ranges by type. Do not specify it.
- **How to Check**: Check specification, type and range on the drawing and measured coupon thickness against that range. Under black light verify no bare spots in required areas and no coating in keepouts. Inspect corners, lead tips and shadows. No voids, cracks or loose coating may bridge conductors. Verify full cure separately and clarity unless an opaque type was ordered.

<!-- rule: CAF-27 -->
### Coating for High Voltage or High Impedance
- **Action**: Where a circuit works with more than about 10 MΩ, or at high voltage, choose a coating with high resistivity and very good moisture resistance.
- **Limit / Target** (rule of thumb): Volume resistivity above 10¹⁵ Ω·cm.
- **Conditions**: At such impedance, leakage through coating and laminate is no longer small. A coating with a low moisture and insulation resistance value is a poor choice for humid use.
- **Exceptions / Trade-offs**: Dielectric strength, and what coating means for spacing, are in [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md). In the ratings of CAF-24, epoxy is poor against moisture.
- **How to Check**: Confirm data sheet resistivity >10¹⁵ Ω·cm and a post-humidity value. Check coated leakage against the matching CAF-15 limit.

<!-- rule: CAF-28 -->
### Coating for Cold or Wide Temperature Swings
- **Action**: For service below −10°C use a soft coating, and check its glass transition temperature Tg against the limit below.
- **Limit / Target** (rule of thumb): Tg below the coldest required temperature, or at 25°C and above.
- **Conditions**: Coatings stiffen in the cold and pull on parts. A stiff one has cracked a BGA ball. A Tg inside the cold range makes the coating harden suddenly. See the table for three urethanes (stiffness in GPa, read from a chart).
- **Exceptions / Trade-offs**:
  - A Tg of 25°C or more alone does not make a coating soft. Below −10°C check the stiffness too.
  - Use a hard coating only where abrasion and handling matter more.
  - Under epoxy, cover fragile parts with a soft buffer first, above all with wide temperature swings. Epoxy shrinks as it cures.
- **How to Check**: Compare Tg and stiffness at the lowest temperature from the data sheet. Temperature cycling of coated samples shows no cracked parts or joints.

| Temperature | Hard | Medium | Soft |
| :--- | :--- | :--- | :--- |
| −50°C | 3.85 | 1.4 | 0.1 |
| −20°C | 3.2 | 0.9 | 0.05 |
| 0°C | 2.5 | 0.75 | near 0 |
| 20°C | 1.75 | 0.7 | near 0 |
| 50°C | 0.9 | 0.5 | near 0 |
| 80°C | 0.25 | 0.2 | near 0 |

<!-- rule: CAF-29 -->
### Areas to Keep Free of Coating
- **Action**: During layout, mark every part and area that must stay uncoated, and pass the list to the assembly drawing. Never release a note that only says "coat the entire board".
- **Conditions**: Go through the table. Check the data sheet of every part with an opening. The wording is in [fab-assembly-release-and-reviews.md](./fab-assembly-release-and-reviews.md).
- **Exceptions / Trade-offs**: Parts not marked "no-clean" can generally be coated. For a part marked so, ask its maker. The sources give no keepout distance in mm: agree it with the coater.
- **How to Check**: The drawing shows each area of the table that exists on the board, on both sides. The coater has confirmed distance and masking for each.

| Keep free | Why |
| :--- | :--- |
| Connector: mating side, and the back if it is open. Never fill the shell | Coating creeps along the pins into the contacts. Pins need some play to align |
| Board edges in card guides | Fit, and ground contact of the card |
| Mounting holes and their ground contact | Hole gets smaller, ground is lost |
| Test points | Probes must reach metal. Test before coating or mask them |
| Adjusting screws and openings of trimmers, potentiometers | Block or fill. Do not use XY, vapor enters every gap |
| Sockets | Mask, and insert the parts after coating |
| Pressure, humidity and temperature sensors, any part with a vent | A covered opening stops the sensor |
| LEDs, optical and infrared parts, fiber connectors | Coating can be opaque to UV or IR, and darkens with age |
| Gap under BGAs | CAF-30 |
| Fast and RF surface traces calculated without coating | Coating shifts their impedance: [impedance-control.md](./impedance-control.md) (IMP-09). Mask or finish stays on the copper (CAF-16) |

<!-- rule: CAF-30 -->
### No Coating Under BGAs
- **Action**: Keep liquid coating from flowing under a BGA. Mask its edges, or put a permanent bead of thick, non-running adhesive around it. If the gap must be filled, use an underfill made for that.
- **Conditions**: Coating under the package shrinks and crushes the balls in temperature cycling.
- **Exceptions / Trade-offs**: The permanent bead saves the step of removing the mask. Underfill: [dfa-and-assembly.md](./dfa-and-assembly.md).
- **How to Check**: Each BGA on a coated board is marked as underfilled, masked or dammed, and the bead has room beside its neighbors. A sectioned sample shows no coating between the balls.

<!-- rule: CAF-31 -->
### Preparing the Board for Coating
- **Action**: Plan five steps before coating: clean, check the surface energy, mask the areas to keep free (CAF-29), prime where needed, and bake dry.
- **Limit / Target** (rule of thumb): Surface energy of the solder mask above 40 dyn/cm (see the table). Bake 4 h at 93°C.
- **Conditions**:
  - Coat only a cleaned board, by default never over no-clean residue. Exception: a tested pair of flux and coating, [dfa-and-assembly.md](./dfa-and-assembly.md).
  - Measure each approved solder mask with dyne pens. Masks on one list are not equal.
  - Moisture sealed in corrodes traces and feeds dendrites and CAF. Baking matters most for laminates that take up water, such as polyimide.
- **Exceptions / Trade-offs**:
  - Some parts do not stand 93°C: qualify a lower temperature with its own time.
  - A passed tape test (IPC-TM-650, 2.4.1.6) does not prove adhesion. Below 40 dyn/cm coating can still peel after temperature cycles.
  - A changed mask on control coupons (from over 44 to 30 dyn/cm) once made them fail, although the boards measured above 40. Use the same mask on both and measure both: even then etching and plating give the board a higher surface energy than a simple coupon.
  - Smooth plastic bodies with mold release hold coating badly. Plan a primer for ER, SR and XY. Where it does not wet the board, the coating peels: use another primer. Large fluoropolymer parts need plasma etching or roughening, best before assembly.
- **How to Check**: The process sheet lists wash, dyne value, masking, primer and bake, with numbers where they exist. Adhesion is tested on boards that went through the whole assembly process and temperature cycles.

| Surface energy | Expected adhesion |
| :--- | :--- |
| Above 40 dyn/cm | Good |
| 35 to 40 | Generally good, some peeling under severe conditions |
| 30 to 35 | Poorer, more peeling under severe conditions |
| Below 30 | Poor in any climate test |

<!-- rule: CAF-32 -->
### Coating Method and Part Placement
- **Action**: Settle the coating method before placement is final, and place parts to suit it.
- **Conditions**: See the table. Spray needs a line of sight, and UV cure needs light. Tall parts cast shadows on low ones behind them.
- **Exceptions / Trade-offs**: With shadowed areas, use a UV coating that has a second cure by heat or moisture.
- **How to Check**: Confirm method with coater. For dip, keep every uncoated area above the bath or fully masked. Verify spray coverage under black light, especially in shadows. Check process records for UV exposure and completion of any secondary cure in shadows. Fluorescence shows coverage only.

| Method | Placement and masking |
| :--- | :--- |
| Dip | Suits coatings with a long pot life. Put all parts that stay uncoated along one edge, the top one, so it stays above the bath. Anything else needs full masking. Acrylic cannot be built up by dipping again |
| Automatic spray | Full masking of keepouts. Shadows are worst, no area gets special care |
| Hand spray | Turn the angle by 90° for each pass |
| Selective machine | Best choice with many keepouts: hardly any masking. A continuous stream gives a sharp edge, an atomizing nozzle a thinner layer. Four or five axes reach around tall parts |
| Vapor (XY only) | Strictest masking. Vapor enters every leak, and trapped air can push masks off in the vacuum |

## Common Pitfalls, Myths & Trade-offs

<!-- rule: CAF-33 -->
### Myth: Coated Means Waterproof
- **Action**: Do not use coating as the only protection for a board that stays wet or gets wet for long periods. Use a watertight enclosure and coat the board inside it.
- **Conditions**: Coatings resist moisture for a time but let it through in the end. They are not a hermetic seal.
- **Exceptions / Trade-offs**: One source says coating protects against condensation, another that it may not be enough. Default: count it as help, and still run the humidity test.
- **How to Check**: The product specification says how long the board can be wet. For more than passing condensation, the enclosure has its own sealing requirement. The humidity test is done on coated boards.

<!-- rule: CAF-34 -->
### Myth: Lead-Free Solder Means Tin Whiskers
- **Action**: Do not choose leaded solder only for fear of whiskers from lead-free joints.
- **Conditions**: Modern lead-free solder alloys do not have the problem. Pure tin plating on leads, cases and pads does (CAF-21).
- **How to Check**: A whisker entry in the risk list names a plated surface, not the solder alloy.

<!-- rule: CAF-35 -->
### Coating That Does Not Cure or Is Not Rated
- **Action**: Try the coating on samples of all materials on the finished board, and ask its maker what stops the cure. Where the assembly stays hot for long, take a coating with the UL flammability rating the product needs.
- **Conditions**: Residue on boards or parts can stop catalyzed coatings and some epoxies from curing. Soft or peeling spots protect nothing. An unrated coating in lasting heat can put people in danger.
- **Exceptions / Trade-offs**: High elongation means better resistance to cracks and abrasion.
- **How to Check**: The trial covers mask, part bodies, adhesives, flux and temporary mask, with no tacky area. The UL certificate names coating and rating.

<!-- rule: CAF-36 -->
### Potting Is Not Just More Coating
- **Action**: Pot a board only where coating is not enough, such as severe vibration, shock and heat cycles together, or against copying. Check the stress on solder joints first, above all on large parts such as BGAs.
- **Conditions**: Potting must stick to all surfaces: first clean off flux and cleaning residue. Car electronics under the hood are the usual case for full potting. Leave paths for the material to flow around and under all parts. Voids concentrate stress. Uneven density bends the board.
- **Exceptions / Trade-offs**:
  - Repair and probing become very difficult. Some materials come off with a solvent such as acetone, or with heat and pliers.
  - Trapped air can expand and burst when pressure changes. For aircraft and space also check outgassing.
  - Visual and X-ray inspection mostly miss voids and uneven density.
- **How to Check**: The board is cleaned and fully tested before potting. Section a potted sample and look for voids under and between parts. Potted samples pass temperature cycling, and pressure cycling if the product sees it. Goals and tests: [reliability-and-dfr.md](./reliability-and-dfr.md).

## Related Topics

- [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md): voltage spacing, isolation, dielectric strength of coating
- [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md): via pitch, antipads, drill wander
- [laminate-selection.md](./laminate-selection.md): lead-free FR-4, water uptake
- [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md): glass styles, resin fill, plies, UL 94 class
- [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md): silver, tin, HASL, outgassing limits
- [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md): plug materials
- [dfa-and-assembly.md](./dfa-and-assembly.md): flux, washing, underfill
- [impedance-control.md](./impedance-control.md): coated fast traces
- [flex-materials-and-coverlay.md](./flex-materials-and-coverlay.md): cover coat, leakage
- [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md): hole life
- [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md): staking
- [reliability-and-dfr.md](./reliability-and-dfr.md): environments, qualification
- [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md): CAF and insulation resistance tests, specifications
- [fab-assembly-release-and-reviews.md](./fab-assembly-release-and-reviews.md): coating notes

## Not Covered Here

- Distance in mm between coating and the areas to keep free (CAF-29): agree it with the coater.
- A spacing safe against whiskers: none of the lengths in CAF-21 is a limit.
- CAF distance by voltage, humidity limit for CAF, constants of the life models: CAF test data of the laminate (IPC-TM-650, 2.6.25).
- Limits for ionic contamination: J-STD-001 for assemblies; for bare boards IPC-5701, limit agreed with the fab.
- Dk, loss and dielectric strength of coatings, and limits for potting stress: material data sheet.

## Quick Review Checklist

- [ ] DC bias, humidity over the whole life and service life are written down, and the CAF risk is rated (CAF-01)
- [ ] For long life, DC-biased hole pairs have ≥0.65 mm between drilled walls after allowances. Assess mitigation and voltage spacing separately (CAF-02)
- [ ] The closest biased pair of each kind on inner layers is known (CAF-03)
- [ ] Close biased holes are staggered against the weave, or meet the distance of CAF-02 (CAF-04)
- [ ] Plane gaps around biased holes meet the spacing the standard requires for the voltage; for long life or humidity, CAF test data cover gap and voltage (CAF-05)
- [ ] In products at higher CAF risk, the facing layers with the highest DC voltage per thickness have layer-to-layer CAF data, or a lower voltage or thicker dielectric was chosen (CAF-06)
- [ ] Drilled holes around 114 µm on 0.5 mm grids stay humidity-free (CAF-07)
- [ ] Where CAF matters, test data match laminate, glass, spacing and bias (CAF-08)
- [ ] Polyimide or cyanate ester has a written reason other than CAF; the UL 94 class of the laminate fits the product (CAF-09)
- [ ] No 7628 around biased hole fields or 50 mil through-hole connectors, or sections and CAF data exist (CAF-10)
- [ ] For boards at risk, laminate maker, fab and assembler have answered the CAF questions (CAF-11)
- [ ] Glass sections of rigid-flex are checked like rigid boards (CAF-12)
- [ ] The smallest surface gaps with DC bias are listed, with flux, cleaning and moisture protection settled (CAF-13)
- [ ] A condensing test is planned, or a written reason says why condensation cannot occur (CAF-14)
- [ ] After humidity each sensitive net meets its leakage or insulation-resistance limit at the specified DC voltage, uncoated and again if coated. Missing conditions or limits leave compliance unverified. Patient circuits meet the medical safety standard (CAF-15, CAF-27)
- [ ] In humid use, no biased trace or test pad is bare copper, and the flux corrosion report covers 60°C and 93 percent RH (CAF-16)
- [ ] No exposed silver beside another potential where residue and moisture can occur (CAF-17)
- [ ] Where different metals are exposed close together and can get damp, the less noble one has the larger area, or both are sealed (CAF-18)
- [ ] Bare-board cleanliness test, limit and stage are in the purchase documents; unwashed assemblies have a qualification report, others no visible flux residue (CAF-19)
- [ ] Boards at higher CAF risk with tight biased spacing use neither HASL nor fluxes with polyglycols, or the exact process passed a CAF test (CAF-20)
- [ ] On high-reliability boards each pure tin part finish has a mitigation (CAF-21)
- [ ] Only voltage spacing takes authorized coating credit. CAF passes independently (CAF-22)
- [ ] Document coating reasons. Except for prolonged or continuous wetting, justify environmental coating beyond enclosure protection (CAF-23)
- [ ] Specify coating, type, cure method and thickness to suit temperature and repair needs. Film thickness on a coupon coated with the boards meets the specified range for that type (CAF-24, CAF-25, CAF-26)
- [ ] Any coating on circuits above about 10 MΩ or at high voltage has more than 10¹⁵ Ω·cm and a data sheet value after humidity (CAF-27)
- [ ] Below −10°C the coating is soft, or hard for a stated reason. Its Tg is below the coldest temperature, or 25°C or more (CAF-28)
- [ ] Every keepout of the table is on the assembly drawing, both sides (CAF-29)
- [ ] BGAs are underfilled, masked or dammed before coating (CAF-30)
- [ ] Wash, dyne value, masking, primer and bake are in the process sheet, and adhesion was tested after temperature cycles (CAF-31)
- [ ] Placement and masking suit application. Verify coverage and cure separately (CAF-32)
- [ ] Prolonged or continuous wetting requires a watertight enclosure and coating inside. Humidity-test coated boards (CAF-23, CAF-33)
- [ ] Coating was tried on all board materials, and has a UL rating where the board stays hot (CAF-35)
- [ ] Boards are cleaned and tested before potting; potted samples were sectioned for voids and passed temperature cycling, and pressure cycling where it occurs (CAF-36)
