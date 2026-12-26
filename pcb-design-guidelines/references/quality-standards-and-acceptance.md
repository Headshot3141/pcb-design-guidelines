# Quality Standards and Acceptance

## When to Read This

- You choose the IPC class of a product, or need the standard for a design, material, process or test.
- You judge delivered bare boards (laminate, copper, holes, solder mask, flatness) or soldered assemblies (fillets, hole fill, leads, voids).
- You specify or read an insulation resistance, humidity or CAF test.

Terms: **bare board** = the board as delivered by the fab, **assembly** = the board with its parts soldered. **Microsection** = polished cross-section. **Coupon** = test pattern on the production panel, tested in place of the board. **Lot** = boards of the same material, process, construction and conditions. **CAF** = conductive anodic filament, copper that grows along the glass fibers. **RH** = relative humidity. **Land** = the pad a part or lead is soldered to. **Minimum electrical clearance** = the spacing the design requires for its voltage: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).

The limits here judge finished work. Design with more margin.

Where to start:
- Class and standards for a new board: QLT-01 to QLT-07.
- Judging bare boards: QLT-11, QLT-13, QLT-16 to QLT-25, and QLT-33 (limits in other files).
- Judging solder joints: QLT-26 to QLT-33.
- Insulation and CAF tests: QLT-34 to QLT-38. Flux coupon pitfall: QLT-41.

## Core Rules & Quantitative Guidelines

<!-- rule: QLT-01 -->
### Product Class Before Layout
- **Action**: Fix the IPC product class with the customer before you choose parts or start the layout. Decide by the effect of a failure, not by industry.
- **Limit / Target** (standard value): See the table. The classes mean the same for bare boards (IPC-6011 with IPC-6012 or IPC-6013) and assemblies (J-STD-001, IPC-A-610).
- **Conditions**: The class sets inspection and test depth, acceptance limits, part quality and so cost.
- **Exceptions / Trade-offs**: The sources place military equipment in Classes 1, 2 and 3, so the market does not decide. Producibility levels A, B and C are something else, how hard the board is to make: [dfm-and-fabrication.md](./dfm-and-fabrication.md).
- **How to Check**: The requirements name one class for board and assembly, and say what a failure in use would cause. That fits the table.

| Class | Meaning | Examples |
| :--- | :--- | :--- |
| 1, general electronics | Function is what counts, looks do not matter, limited life is accepted. Least inspection | Toys, consumer products, some computers and peripherals |
| 2, dedicated service | High performance and long life. Uninterrupted service wanted, not critical. Normal inspection; most boards | Communication equipment, business machines, instruments |
| 3, high reliability | Must work without interruption or on demand. Failure can endanger people. Harsh environment possible | Life support, flight control, critical military systems |
| 3/A | Stricter than Class 3 | Space and military avionics |

<!-- rule: QLT-02 -->
### Standard, Class and Exceptions in the Documents
- **Action**: Name build standard, acceptance standard and class on the fabrication drawing and on the assembly drawing or contract. Write each deviation as an exception to the standard, not as a workmanship manual of your own.
- **Limit / Target** (standard value; confirm the current revisions): The usual set is in the table.
- **Conditions**: The fab may assume Class 2. Industry standards or an internal manual may fill gaps. Confirm with customer and suppliers. Without evidence of agreement mark class and dependent checks `unverified`. Inspectors know industry standards better than custom manuals.
- **Exceptions / Trade-offs**:
  - Industry standards lag behind new technology and can ask too much or too little: add requirements where that matters (QLT-08). Where two standards overlap, agree which one rules.
  - IPC-A-610 shows what is acceptable; J-STD-001 sets the soldering process requirements.
- **How to Check**: Match both sets of documents to the agreement (QLT-01). Notes: [fab-assembly-release-and-reviews.md](./fab-assembly-release-and-reviews.md).

| Item | Build to | Accept to |
| :--- | :--- | :--- |
| Rigid board | IPC-6011 with IPC-6012 | IPC-A-600 |
| Flex board (rigid-flex: QLT-05) | IPC-6011 with IPC-6013 | IPC-A-600 |
| HDI layers, in addition | IPC-6016 | As the base board |
| Assembly | J-STD-001; for space work with its space addendum (similar to NASA-STD-8739.3) | IPC-A-610 |

<!-- rule: QLT-03 -->
### Check the Status of a Standard Before You Cite It
- **Action**: Look up the current revision and status of every document with its issuer before you put it on a drawing. This holds for all documents in this file.
- **Conditions**: The sources span many years and contradict each other in places (see the table). A supplier must meet whatever the drawing cites, even where its criteria no longer matter.
- **How to Check**: The list of cited documents has a column "revision, checked on". None from the table is cited without a reason.

| Cited as | What the sources say | Do |
| :--- | :--- | :--- |
| MIL-STD-2000, -2000A (soldering) | Rescinded for future production; one source still lists it | Use J-STD-001 and IPC-A-610; keep it only for an old contract |
| MIL-PRF-55110, MIL-P-55110 (rigid boards) | One source: superseded by MIL-PRF-31032. Others list both | Ask the customer. "MIL-SPEC" for a board probably means MIL-PRF-31032 |
| IPC-4652 (metal foil) | Misprint | Cite IPC-4562 |
| IPC-ET-652 (electrical test) | Others name IPC-9252 | Use IPC-9252 |
| GR-78-CORE (telecom, solder mask) | Accepts IPC-SM-840 Class T as equal | Usually no separate callout |
| A-A-56032D (epoxy marking ink) | Usual military callout; others passed on a waiver. An older two-part epoxy specification was still cited | Ask the customer. IPC-4781 for silkscreen ink (legend ink) was then a draft: check its status |

<!-- rule: QLT-04 -->
### Design Standards by Board Type
- **Action**: Start from the generic design standard IPC-2221 and add the standard of the board type. Get them before the design starts.
- **Limit / Target** (standard value; status as in QLT-03): See the table.
- **Exceptions / Trade-offs**: On a microvia board the HDI documents cover the build-up layers. The core still follows the conventional ones.
- **How to Check**: The design file lists IPC-2221 plus each row that fits. A flex, HDI, RF or embedded-part board names its own standard.

| Subject | Document |
| :--- | :--- |
| Terms; generic design | IPC-T-50; IPC-2221, IEC 61188 |
| Rigid organic; PC cards; organic multichip modules | IPC-2222; IPC-2224; IPC-2225 |
| Flex and rigid-flex | IPC-2223; JPCA DG-02 and DG-04; MIL-STD-2118 |
| HDI and microvias; embedded parts | IPC-2226 (rules, structures, wiring density), IPC-2315 (guide); IPC-7092 |
| Current capacity of traces; voltage spacing and product safety | IPC-2152; see [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md) |
| Controlled impedance and high-speed logic; high-speed packaging; RF and microwave | IPC-2141; IPC-2251; IPC-2252 |
| Multilayer cores; multilayer design; grid systems | IPC-4121; JPCA DG-01; IPC-1902 (equals IEC 60097) |
| Documentation; dimensions and tolerances; reading drawings | IPC-2611 to IPC-2618; IPC-2615; DOD-STD-100 |
| Data transfer; netlist | IPC-2581, IPC-2511 to IPC-2518; IPC-D-356 |

<!-- rule: QLT-05 -->
### Standards for Bare Boards and Materials
- **Action**: Call out the performance standard of the board type, and each material by its specification, not by trade name alone.
- **Limit / Target** (standard value; status as in QLT-03): See the table.
- **Conditions**: IPC-6011 is generic: add the standard of the board type. The sources name IPC-6013 for flex only: check whether the current revision covers rigid-flex. IPC-4104 covers only build-up layers, so the core needs IPC-4101.
- **How to Check**: The notes cite the row of the board type, and laminate, foil, finish, mask and any coverlay have a document number. Callouts: [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md). Finish thickness: [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md).

| Subject | Document |
| :--- | :--- |
| Rigid; flex; PC cards; organic multichip modules | IPC-6012; IPC-6013, IPC-6202 (single- and double-sided flex); IPC-6014; IPC-6015 |
| HDI; embedded passives; microwave and high frequency | IPC-6016, JPCA-HD01; IPC-6017; IPC-6018 |
| Acceptability; cleanliness | IPC-A-600; IPC-5701 |
| Electrical test; solderability | IPC-9252; J-STD-003 |
| Test methods | IPC-TM-650 (2.6.8 thermal stress, 2.6.26 current-induced cycling of plated holes, 2.4.28 peel); IEC 61189 |
| Fab capability; small plated holes | IPC-1710 (self-declaration), IPC-9151 (benchmark); IPC-TR-609 |
| Military; other bodies | MIL-PRF-31032, MIL-PRF-55110 (QLT-03), MIL-P-50884 (flex and rigid-flex); IEC 62326 (capability approval), JPCA-PB01 |
| Safety; flammability | UL 796, UL 796F (flex); UL 94 |
| Rigid laminate; high-speed laminate | IPC-4101; IPC-4103 |
| HDI materials; resin-coated metal | IPC-4104; IPC-CF-148 |
| Woven E-glass; nonwoven E-glass, aramid, paper | IPC-4412; IPC-4130, IPC-4411, IPC-4110 |
| Flex film; cover and bonding film; metal-clad film; pressure-sensitive adhesive | IPC-4202; IPC-4203; IPC-4204; IPC-FC-234 |
| Metal foil; copper-Invar-copper | IPC-4562; IPC-CF-152 |
| ENIG; immersion silver; immersion tin; ENEPIG | IPC-4552; IPC-4553; IPC-4554; IPC-4556 |
| Solder mask; conformal coating; via protection | IPC-SM-840; IPC-CC-830; IPC-4761 |
| Conductive adhesive: surface mount; isotropic; anisotropic film | IPC-3406; IPC-3407; IPC-3408 |

<!-- rule: QLT-06 -->
### Standards for Parts, Assembly and Handling
- **Action**: Apply J-STD-001 and each relevant package, material and process standard.
- **Limit / Target** (standard value; status as in QLT-03): See the table.
- **Exceptions / Trade-offs**: Compare the part maker's own land pattern with the standard: [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md).
- **How to Check**: Check assembly notes for J-STD-001, IPC-A-610, class and flux, paste and alloy standards. Verify a row and footprint record per package family.

| Subject | Document |
| :--- | :--- |
| Land patterns | IPC-7351. Check IPC-7352 as an external reference. Confirm applicable standard and edition |
| Stencils; temperature profiles | IPC-7525; IPC-7530 |
| Bottom termination parts; BGA | IPC-7093; IPC-7095, J-STD-032 (bumps, columns) |
| Flip chip | IPC-7094, J-STD-026 (design), J-STD-027 (outlines), J-STD-028 (bumps) |
| Part mounting; surface mount; bare chips; multichip modules | IPC-CM-770; IPC-SM-780; IPC-SM-784; IPC-MC-790 |
| Ceramic chip capacitors; surface-mount connectors, soldered; solderless | EIA-CB-11; IPC-C-406; IPC-CI-408 |
| Package outlines; carrier tape 16 to 56 mm; tape for radial; axial parts | EIA-JEP-95, EIA-PDP-100; EIA-481-2; EIA-468; EIA-296 |
| Soldered assemblies, with cleanliness levels | J-STD-001; handbooks IPC-HDBK-001, IPC-AJ-820 |
| Acceptability; rework, repair and modification | IPC-A-610; IPC-7711, IPC-7721 |
| Flux; paste; alloy; marking of the solder category | J-STD-004; J-STD-005; J-STD-006; IPC-1066 |
| Testability; boundary scan, digital; mixed-signal | SMTA TP-101; IEEE 1149.1; IEEE 1149.4 |
| Solderability of leads and wires | J-STD-002 (Category 1: used soon after the test; 3: long storage) |
| Moisture: classification; handling; parts other than ICs | J-STD-020; J-STD-033; IPC-9503 |
| Cleaning: general; aqueous; semi-aqueous; solvent | IPC-CH-65; IPC-AC-62; IPC-SA-61; IPC-SC-60 |
| ESD handling; surface insulation resistance | JESD625; IPC-9201 |

<!-- rule: QLT-07 -->
### Standards for Reliability Tests and Thermal Data
- **Action**: Pick the board-level test standard by the load, and ask suppliers for data taken to it. Compare the thermal resistance of packages only if measured on the same type of JEDEC test board.
- **Limit / Target** (standard value; status as in QLT-03): See the table.
- **Conditions**: IPC/JEDEC-9702 and IPC/JEDEC-9707 contain no pass or fail limit. IPC/JEDEC-9704 gives sample limits for strain and strain rate by board thickness. Set your own: [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md).
- **Exceptions / Trade-offs**: For handheld products some suppliers prefer drop to shock tests. Several add vibration to simulate shipping.
- **How to Check**: Each load in the environment list has a standard and a limit in the test plan: [reliability-and-dfr.md](./reliability-and-dfr.md). Both thermal datasheets name the same JESD51 board: [thermal-management.md](./thermal-management.md).

| Load or subject | Document |
| :--- | :--- |
| Design of reliable surface-mount assemblies | IPC-D-279 |
| Thermal or power cycling of joints | IPC-9701; IPC-SM-785 (accelerated tests) |
| Bending once, four-point; at one point; repeated | IPC/JEDEC-9702; IPC/JEDEC-9707; JESD22-B113 (handheld) |
| Strain gauges on boards in production | IPC/JEDEC-9704 |
| Drop, handheld; shock of a subassembly; guidelines | JESD22-B111; JESD22-B110; IPC/JEDEC-9703 |
| Pad cratering; shear of solder balls; preconditioning before tests | IPC-9708; JESD22-B117; JESD22-A113 |
| Vibration, shock and environment, military | MIL-STD-810 (vibration and shock: methods 514, 516) |
| JEDEC thermal board, surface mount: leaded, low conductivity; leaded, high conductivity; direct thermal attachment; area array | JESD51-3; JESD51-7; JESD51-5; JESD51-9 |
| Same, through-hole: leads at the edge; array | JESD51-10; JESD51-11 |
| Junction-to-board test conditions | JESD51-8 |

<!-- rule: QLT-08 -->
### Agreement With Fab and Assembler
- **Action**: Settle the points in the table with fab and assembler before the first order. Add to the industry standards only what the product needs.
- **Conditions**: Criteria should cover form (dimensions, flatness, solderable surfaces), connection, and insulation, at delivery and over the product's life, and fit the soldering and rework to come.
- **Exceptions / Trade-offs**: Unneeded criteria cost money. Company standards dwell on past failures, so review old clauses.
- **How to Check**: Each row has a written answer from the supplier.

| Point | Settle |
| :--- | :--- |
| Repairs, X-outs | Are repaired boards allowed, and panels with bad boards marked as X-outs? |
| Panel; permissions; electrical test | What must the panel contain? Which changes need your approval? Test method, voltage and lowest resistance (QLT-34) |
| Soldering stress | Number of reflow, wave, hand soldering and rework steps, leaded or lead-free |
| Mask beyond IPC-SM-840 | Each extra requirement and how it will be met ("AABUS", as agreed between user and supplier) |
| Lead-free | Are lead-free parts, solder and process allowed? |
| Material changes | Notice of changes in board resin, package substrate and its mask, or molding compound, with new data |

<!-- rule: QLT-09 -->
### Qualification Tests and Lot Tests
- **Action**: State which tests are done once, to qualify design and process, and which per lot. Keep the lot list short.
- **Limit / Target** (typical values, flex circuits; confirm in the current IPC-6013): Thermal stress on molten solder at about 288°C (550°F). Rework simulation: solder and desolder a lead five times. Thermal cycling at most −65 to +150°C with 10 min to 1 h dwell; −55 to +125°C is most common for bare boards. Moisture and insulation resistance: cycling from 25°C, 80 percent RH to 65°C, 98 percent RH.
- **Conditions**: Coupons have the construction and shape of the circuit they stand for. Some tests wear out the sample, so not every board can get them.
- **Exceptions / Trade-offs**: The electrical test of every board stays: [dft-and-bringup.md](./dft-and-bringup.md). Tests for rigid boards: [reliability-and-dfr.md](./reliability-and-dfr.md) and [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md).
- **How to Check**: The test plan has the columns "qualification" and "every lot", and each test is marked in at least one.

<!-- rule: QLT-10 -->
### Sampling Plan and Rejected Boards
- **Action**: Use a sampling plan in which one bad part fails the whole lot (C = 0). Send boards that miss a requirement to a review by quality, production and design, not straight to scrap or assembly.
- **Conditions**: C is the number of bad parts allowed. Older AQL plans such as MIL-STD-105 accept a lot with a few bad boards.
- **Exceptions / Trade-offs**: After a failed lot the supplier may inspect all boards and remove only the bad ones. The review decides on use, repair, rework or scrap by the effect on function. Do not pass doubtful boards on: assembly can add 10 to 20 times their cost.
- **How to Check**: The purchase documents say C = 0 and define the lot. Each accepted deviation has a recorded reason.

<!-- rule: QLT-11 -->
### Solderability and Wetting of Bare Boards
- **Action**: Until a supplier has proven itself, test a sample of every lot for solderability after artificial aging, parts to J-STD-002 and boards to J-STD-003. Reject weak lots before assembly.
- **Limit / Target** (standard value; confirm in the current J-STD-003): Solder fully wets every surface to be soldered. Nonwetting (bare metal showing) fails. Dewetting (solder drawn back into mounds) fails wherever a part is attached.
- **Conditions**: Test parts again if they are two or more years old by date code or receipt date. For boards use a specimen or a coupon processed with the panel. The best test is the soldering method you will really use.
- **Exceptions / Trade-offs**: Dewetting is allowed only on ground or voltage planes in Classes 1 and 2. For finished joints see QLT-27.
- **How to Check**: Reports name method, aging and coating durability. Receiving inspection flags old date codes.

<!-- rule: QLT-12 -->
### Test Coupons
- **Action**: Ask for coupons where a test would destroy the board or cannot be done on it, with holes drilled by the same tools and parameters. Ask for one coupon per plating cycle, so that blind and buried vias are checked too.
- **Limit / Target** (standard value; coupon names from IPC-2221, confirm the current revision): At least three of the smallest holes in a line for the microsection. Coupon names: A/B for through holes (component holes, solderability, rework simulation, thermal stress), A/B1 for blind vias, A/B2 and A/B3 for buried vias.
- **Conditions**: If non-functional pads are removed, the holes of the microsection coupon need pads on all layers. Otherwise inner connections cannot be judged. Coupons for life tests keep the pad stack of the product: [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md) (PTH-19).
- **Exceptions / Trade-offs**: Coupons take panel area and usually sit at the edge, so they can differ from the boards. For impedance, stackup and plating also put test structures into the board: [impedance-control.md](./impedance-control.md).
- **How to Check**: Compare the plating cycles in the stackup with the coupons on the panel drawing. Each cycle has one, with its smallest hole.

<!-- rule: QLT-13 -->
### Magnification and Section Directions
- **Action**: Inspect by eye at low magnification and go higher only to confirm a doubtful spot. Check layer registration by X-ray, or by sections in both x and y.
- **Limit / Target** (standard value, no document named): Visual faults of a bare board: 3 diopters, about 1.75×. Conductor pattern: below 3×. Joints with leads cut after soldering: 10×. Microsection: 100×, higher only if undecided. For dimensions use whatever makes them accurate.
- **Conditions**: High magnification shows shadows that look like faults. One vertical section shows a shift in one direction only. A horizontal section shows the whole ring and its smallest width.
- **How to Check**: The report states the magnification, and for multilayer boards shows the X-ray image or both section directions.

<!-- rule: QLT-14 -->
### Names of Drilling Faults
- **Action**: In a report on a hole section, name the exact fault, not "roughness". The name points to the cause.
- **Conditions**:
  - Mechanical: burr (ridge on the outer copper), debris, debris pack (residue in voids), loose fibers, voids (fibers torn out). Many voids point to the infeed per turn.
  - Heat: smear (resin bonded to copper or laminate), plowing (furrows in the resin). Plowing points to the spindle speed.
  - Either: delamination, nail-heading (burr on inner copper).
- **How to Check**: The report uses these names and says if copper or laminate is affected.

<!-- rule: QLT-15 -->
### Solder Mask Standard and Class
- **Action**: Call out solder mask by IPC-SM-840 with its own class. The mask class is not the product class of QLT-01.
- **Limit / Target** (standard value; confirm against the current revision): Class T = telecommunication, Class H = high reliability.
- **Conditions**: The standard covers physical, chemical, thermal and electrical properties. Old revisions numbered the classes: "Class 2" was typical commercial use.
- **How to Check**: The mask note reads IPC-SM-840 with T or H. A number as mask class has been clarified. Mask type and thickness: [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md).

<!-- rule: QLT-16 -->
### Bow and Twist
- **Action**: State the largest bow and twist on the fabrication drawing, with the lower value as soon as the board carries surface-mount parts.
- **Limit / Target** (standard value; confirm in the current IPC-6012): At most 0.75 percent with surface-mount parts, 1.5 percent without.
- **Conditions**: Bow = the board is curved, with its four corners in one plane. Twist = one corner stands out of the plane of the others. The method is IPC-TM-650 2.4.22. Look up there which length the percentage refers to, because the sources do not say.
- **Exceptions / Trade-offs**:
  - An example note allows 0.010 in per inch (1.0 percent). That is too loose for a surface-mount board.
  - A fab chart of 2003 gives 1 percent as standard and 0.5 percent as advanced. Ask whether 0.75 percent costs extra.
  - Card guides and enclosures can need less. Flatness below one large package is a separate value: [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md). Causes: [stackup-and-materials.md](./stackup-and-materials.md).
- **How to Check**: The drawing has value and method. The report states bow and twist in percent, both at or below the value.

<!-- rule: QLT-17 -->
### Laminate Faults: Accept or Reject
- **Action**: Identify the fault and check remaining conductor spacing. Apply the high-voltage exception before the table.
- **Limit / Target** (standard value; confirm in current IPC-A-600 and IPC-A-610): Use the table. Defaults are conservative screening criteria. Without agreed criteria leave contractual acceptance `unverified`.
- **Conditions**: Measling (usually thermal) and crazing (usually mechanical) usually do not spread if they arise during assembly. Blisters and delamination can grow in use. Steam from trapped moisture can rupture plated holes.
- **Exceptions / Trade-offs**:
  - Mark high voltage on drawings (threshold unspecified). Reject measles on high-voltage bare boards. Default to rejection on high-voltage assemblies of every class pending agreed criteria.
  - Sources call minor weave exposure cosmetic or major. Bare glass wicks moisture and chemicals. Default to rejection or review on bare boards. The clearance exception covers assemblies only.
  - 2007 tests found no added CAF from measles. Measling or crazing from weak laminate warns of worse problems. Filaments can grow in crazing or delamination cracks. For CAF risk agree tighter limits across sustained DC bias per [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md) (CAF-01, CAF-07).
- **How to Check**: Inspect visually (QLT-13). Measure each fault and its conductor gap against the table, any tighter agreed limit, and minimum electrical clearance.

| Fault | Bare board | Assembly |
| :--- | :--- | :--- |
| Small burrs, nicks, scratches, cut fibers | Rigid boards: cosmetic, except at edge contacts or where insulation falls below its limit. Inspect static and dynamic flex edges for nicks and tears. Default to rejection pending agreed criteria ([flex-fabrication-and-terminations.md](./flex-fabrication-and-terminations.md), FLP-18) | Same (default) |
| Particle in the laminate | Translucent (nonmetallic): accept. Opaque (metallic): accept only if conductor spacing stays at or above the minimum | Same (default) |
| Measles (white spots at weave crossings) | Accept except high voltage | High voltage: see exception. Otherwise Classes 2 and 3 reject above 50% of the span between inner conductors. Other classes: `unverified` pending agreed criteria |
| Crazing (connected white spots) | Require minimum conductor-to-conductor and copper-to-edge spacing, span ≤50% of conductor spacing and no propagation in process-equivalent thermal testing | Default screen only, ≤50% of inner-conductor spacing pending agreed criteria |
| Weave texture (pattern visible, fibers covered) | Accept | Same (default) |
| Weave exposure (fibers bare) | Major fault | Accept if the minimum electrical clearance remains |
| Blister, delamination | Major fault. If seen in a microsection: reject, and inspect the whole lot again by eye | At most 25% of the distance between plated holes or buried conductors |

<!-- rule: QLT-18 -->
### Haloing and Edge Delamination
- **Action**: Limit haloing (a light zone of cracked or parted laminate around holes and machined edges) by the distance to the nearest conductor.
- **Limit / Target** (standard value; confirm in the current IPC-A-600 and IPC-A-610): Bare board: at most 50 percent of that distance. Assembly: edge spacing reduced by at most 50 percent of the drawn value or 2.5 mm (98 mil).
- **Conditions**: The spacing left must also meet the electrical requirement.
- **Exceptions / Trade-offs**: Assembly precedence is unclear. Default to the smaller loss. Allow for up to half the spacing lost or tighten limits where safety depends on it: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **How to Check**: Subtract measured penetration. Example: 0.5 mm (20 mil) minus 50% leaves 0.25 mm (10 mil). Voltage adequacy assumes a documented minimum ≤0.25 mm. Without it mark `unverified`. Check clearance and creepage separately.

<!-- rule: QLT-19 -->
### Voids in the Laminate
- **Action**: Judge laminate voids only outside the thermal zone around plated holes. Inside it they are exempt after thermal stress.
- **Limit / Target** (standard value; confirm in the current IPC-A-600): Rigid boards: at most 0.08 mm (3 mil). Flex boards and flex parts of rigid-flex: at most 0.5 mm (20 mil), also for the sum of voids in one plane.
- **Conditions**: In the rigid-flex figure the thermal zone ends at most 0.08 mm (3 mil) beyond the edge of the land. IPC-A-600 defines it in detail.
- **Exceptions / Trade-offs**: Smaller voids are not considered harmful. Larger ones collect moisture, stress the plated holes and raise the CAF risk. Causes are trapped air, too little prepreg, poor flow or cure.
- **How to Check**: Mark the zone in the section after thermal stress and measure every void outside it.

<!-- rule: QLT-20 -->
### Local Narrowing of Traces
- **Action**: Size critical traces for the narrowest place the standard lets the fab deliver, or forbid the reduction on the drawing for these nets.
- **Limit / Target** (standard value, IPC-6012; confirm the current revision): Edge roughness, nicks, pinholes and scratches may reduce the width below the specified minimum by 30 percent in Class 1 and by 20 percent in Classes 2 and 3. For flex a source gives 20 percent without naming a standard.
- **Conditions**: The allowance is taken from the minimum width in the purchase documents, also if you call it "minimum conductor width": [dfm-and-fabrication.md](./dfm-and-fabrication.md).
- **Exceptions / Trade-offs**: Voids and pinholes (copper missing down to the laminate) count as lost width and should not lie in pads. Dents do not count. Pits, hollows that thin the copper, are almost impossible to see: do not rely on inspection.
- **How to Check**: Worst width = specified minimum × 0.7 (Class 1) or × 0.8 (Classes 2 and 3). A 10 mil minimum can locally be 7 or 8 mil. Current and voltage drop still work there: [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md).

<!-- rule: QLT-21 -->
### Annular Ring and Breakout
- **Action**: Reject zero ring or breakout at every trace-to-pad junction, inner and outer. Apply purchase minima throughout.
- **Limit / Target** (standard value; confirm current IPC-6012): At tangency the hole just touches the pad boundary (zero ring). Breakout crosses it. Neither is allowed at the junction, even if permitted elsewhere.
- **Conditions**: Breakout there cuts the current capacity. A missing inner ring is a sign of severe misregistration.
- **Exceptions / Trade-offs**: The sources give no smallest ring by class. State your own for outer and inner layers. Pad sizes and how the ring is measured: [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).
- **How to Check**: Outer layers by eye, inner layers by X-ray or sections in x and y (QLT-13).

<!-- rule: QLT-22 -->
### Voids in Plated Holes
- **Action**: Apply separate limits to voids in the hole copper and in the finish on top of it. Also inspect holes by eye: a section shows only a few.
- **Limit / Target** (standard value, class not stated; confirm in the current IPC-6012): See the table.
- **How to Check**: Divide the holes with voids by all holes on the board. Measure each void against hole length or board thickness. Copper thickness in the hole by class: [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).

| What | How inspected | Limit |
| :--- | :--- | :--- |
| Copper | By eye | At most 5 percent of the holes, one void per hole, shorter than 5 percent of the hole length |
| Finish | By eye | At most 5 percent of the holes, three voids per hole, each shorter than 5 percent of the hole length |
| Copper | Microsection | One void per section, at most 5 percent of the board thickness, none where inner copper meets the plating |

<!-- rule: QLT-23 -->
### Cracks, Separation and Lifted Lands
- **Action**: Judge cracks in foil and hole plating by the table. Reject any separation between inner foil and plating, and bare boards with lifted lands before thermal stress.
- **Limit / Target** (standard value; confirm in the current IPC-6012 and IPC-A-600): See the table.
- **Exceptions / Trade-offs**: Lifted lands that appear only after the thermal stress test are allowed. If a section shows one before it, inspect the whole lot by eye.
- **How to Check**: Microsections before and after thermal stress (QLT-13). The report gives the letter of each crack.

| Type | Fault | Accept |
| :--- | :--- | :--- |
| A | Crack in outer foil only | All classes |
| B | Crack through outer foil and into, but not through, the plating | Class 1 only, if the plating left meets the minimum in the standard |
| C | Crack in inner foil | Never |
| D | Crack through outer foil and plating | Never |
| E, F | Crack in the barrel plating; at the corner of the hole | Never |
| – | Separation of inner foil and plating (post separation, also inner-layer separation, ILS) | Never |

<!-- rule: QLT-24 -->
### Smear and Etchback in Plated Holes
- **Action**: Allow no resin smear between inner copper and hole plating. If the drawing asks for positive etchback, give the depth and allow no negative etchback.
- **Limit / Target** (standard value; confirm in the current IPC-6012): Etchback depth 0.005 to 0.08 mm (0.2 to 3 mil).
- **Conditions**: Etchback is effective if at least the top or bottom face of the inner copper is joined to the plating, on both visible sides of the hole and on every layer.
- **Exceptions / Trade-offs**: Without a request for etchback, negative etchback should be minimal or absent. Too much etchback makes rough walls and weak holes. Whether to ask for it at all is disputed: [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md). Copper wicking into the glass has a limit of its own (QLT-33).
- **How to Check**: The microsection shows no resin between inner copper and plating. If etchback is specified, its depth is measured on every layer.

<!-- rule: QLT-25 -->
### Adhesion of Copper, Faults of the Solder Mask
- **Action**: Where pads or traces must stand soldering and rework, order a peel strength test after dip or reflow soldering. Reject solder mask with blisters, scratches or voids that bridge different nets or could let solder bridge them, and with tunnels along the traces (soda strawing) that are open to the outside.
- **Conditions**: Peel strength is the force per width that peels copper from the laminate. Plating adhesion is checked by tape test, IPC-TM-650 2.4.1. The tunnels, where the mask does not touch laminate or trace, trap flux and dirt. Wrinkled, flaking, peeling or delaminated mask collects moisture and dirt, can lower insulation and raises the risk of metal migration.
- **Exceptions / Trade-offs**: On an assembly, blisters or flaking that only expose bare copper can count as a process indicator (QLT-26). The sources give peel minimums for materials, not for finished boards: agree on one with the fab. Faults of flex coverlay: [flex-materials-and-coverlay.md](./flex-materials-and-coverlay.md).
- **How to Check**: The report gives peel strength after soldering. Inspect the mask by eye between close conductors, and along the traces at mask openings, where a tunnel would open.

<!-- rule: QLT-26 -->
### Defect or Process Indicator
- **Action**: Decide on each defect: rework, repair, scrap or use as is. Do not rework process indicators. Record them, and correct the cause when their number rises.
- **Limit / Target** (standard value, IPC-A-610; confirm the current revision): Target = nearly perfect, wanted but not required. Acceptable = not perfect, but sound and reliable in its environment. Process indicator = no effect on form, fit or function, may be delivered as it is. Defect = may not be good enough in form, fit or function for its use.
- **Conditions**: A defect of one class is also one in all higher classes.
- **Exceptions / Trade-offs**: Repair and use as is may need the customer's agreement.
- **How to Check**: The record puts each finding into one of these groups. Defects have a decision, indicators a count over time.

<!-- rule: QLT-27 -->
### Solder Joints in General
- **Action**: Check for wetting on both sides, concave fillet and visible lead or termination outline. Apply joint criteria (QLT-28 to QLT-30). State whether lead-free solder is allowed.
- **Limit / Target** (standard value; confirm in the current IPC-A-610): See the table.
- **Exceptions / Trade-offs**:
  - Judge rough, grainy lead-free joints by flow, fillet and wetting. On tin-lead this appearance suggests dirt or overheating. Assess hot tears, tin whiskers, tin pest and hotter processes separately.
  - A gull-wing lead may lack a toe fillet. Its strength comes from the heel. Extra solder does not ensure a better joint.
- **How to Check**: Inspect visually against the table for the product class. Agree on a hidden-joint inspection plan and X-ray coverage per [dft-and-bringup.md](./dft-and-bringup.md).

| Finding | Verdict |
| :--- | :--- |
| Nonwetting (bare metal showing) | Reject |
| Dewetting | Accept a small amount if the fillet still meets its minimum and the rest is well wetted |
| Crack or fracture | Reject in all classes |
| Voids, pits, blowholes, pinholes in plated holes with leads | With wetted lead and land and QLT-30 fillets: Class 1 accept, Classes 2 and 3 process indicator. For visible surface joints use QLT-28 or QLT-29 and agreed void criteria. BGA: QLT-33 |
| Too little solder | Defect if below the minimum of its type |
| Fillet so convex that it hides the lead | Defect at holes without plating |
| Solder on the body or end seal | Reject unless QLT-29 permits contact for that lead type, material and class |
| Joint moved while it froze | Not allowed. A rough look alone is no fault if wetting is complete |

<!-- rule: QLT-28 -->
### Chip, MELF and Castellated Joints
- **Action**: Judge flat-end chips, cylindrical MELFs and castellated parts (metallized edge grooves) by the table. If a chip or MELF land has a via, agree on separate criteria first: the fillet may miss its minimum.
- **Limit / Target** (standard value; confirm in the current IPC-A-610): See the table. Of two values in a cell the smaller counts. End overhang is never permitted.
- **Conditions**: W = termination width (MELF: diameter), P = land width, H = termination height, R = termination length, S = land length, G = solder thickness below part. Side overhang must not break minimum electrical clearance. On chips and MELFs solder may reach end metal, not the body. Chips must overlap both lands (no length given).
- **Exceptions / Trade-offs**:
  - A chip on its side (billboard) passes only with width to height at most 2:1, full wetting between land and end metal, full end overlap, no side or end overhang, terminations with three or more faces, and in Class 3 a size of at most 1206. It may still be wrong for high-frequency or high-vibration products.
  - MELF side joint length and end overlap do not apply to parts metallized only on the end faces.
  - Castellations: text asks for a joint beyond the part edge in all classes, at least one visible fillet in Class 1, and no max height; table differs. Default: meet both (land extends past part).
- **How to Check**: Measure overhang and joint width from above, fillet height from the side. For chips and MELFs, measure end joint width at the narrowest fillet side. Vias in lands: [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md).

| Part and feature | Class 1 | Class 2 | Class 3 |
| :--- | :--- | :--- | :--- |
| Chip: side overhang, at most | 50% W or 50% P | Same | 25% W or 25% P |
| Chip: end joint width, at least | 50% W or 50% P | Same | 75% W or 75% P |
| Chip: fillet height, at least | Wetting visible on the end faces | Same | G + 25% H or G + 0.5 mm (20 mil) |
| MELF: side overhang, at most | 25% W or 25% P | Same | Same |
| MELF: end joint width, at least | Wetting visible | 50% W or 50% P | Same as 2 |
| MELF: side joint length, at least | Wetting visible | 50% R or 50% S | 75% R or 75% S |
| MELF: end overlap, at least | Wetting visible | 50% R | 75% R |
| MELF: fillet height (end and side), at least | Wetting visible on upright termination faces | Same | G + 25% W or G + 1.0 mm (39 mil) |
| Castellated: side overhang, at most | 50% W | 50% W | 25% W |
| Castellated: end joint width, at least | 50% W | 50% W | 75% W |
| Castellated: side joint length, at least | Wetting visible | Depth of the castellation | Same as 2 |
| Castellated: fillet height, at least | Wetting visible | G + 25% H | G + 50% H |
| Castellated: fillet height, at most | G + H | G + H | G + H |

<!-- rule: QLT-29 -->
### Gull-Wing and J-Lead Joints
- **Action**: Judge gull-wing, flat ribbon and L leads and J-leads by the table. Look at the heel fillet first.
- **Limit / Target** (standard value; confirm in the current IPC-A-610): See the table.
- **Conditions**: W = lead width, L = foot length, T = lead thickness, G = solder thickness. All classes and lead types require evident wetting at G. Maintain electrical clearance at sides and toes.
- **Exceptions / Trade-offs**: The fine-pitch gull-wing, ribbon and L lead footnote adds a 0.5 mm (20 mil) side minimum without defining pitch or precedence. Confirm classification per agreed standard. Default to both minima. For uncertain classification affecting acceptance or a foot too short to meet both, leave disputed comparisons `unverified` pending agreement. Enforce confirmed minima. For Classes 2 and 3 the toe-down heel fillet must reach mid-bend (outside). No numeric maximum. High gull-wing fillets can stiffen leads, reduce reliability and risk shorts near the body. Tighten per QLT-02 if needed: [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md) (SOL-33).
- **How to Check**: Measure overhang from above, heel height from the side. Compare L with 3 W for gull-wing, ribbon and L leads.

| Feature (gull-wing, ribbon and L lead unless named) | Class 1 | Class 2 | Class 3 |
| :--- | :--- | :--- | :--- |
| Side overhang, at most | Smaller of 50% W and 0.5 mm (20 mil) | Same as 1 | Smaller of 25% W and 0.5 mm (20 mil) |
| End joint width, at least | 50% W | 50% W | 75% W |
| Side joint, foot of 3 W or longer | Smaller of W and 0.5 mm (20 mil) | Longer of 3 W and 75% L | Same as 2 |
| Side joint, foot shorter than 3 W | Smaller of W and 0.5 mm (20 mil) | 100% L | 100% L |
| Max fillet height | Not stated | May touch body or end seal of parts such as SOIC and SOT, not ceramic or metal | Same as 2 |
| Heel fillet height, at least | Wetting visible | G + 50% T | G + T |
| J-lead: side overhang, at most | 50% W | 50% W | 25% W |
| J-lead: end joint width, at least | 50% W | 50% W | 75% W |
| J-lead: side joint length, at least | Wetting visible | 150% W | 150% W |
| J-lead: max fillet height | Does not touch body | Same | Same |
| J-lead: heel fillet height, at least | G + 50% T | G + 50% T | G + T |

<!-- rule: QLT-30 -->
### Solder Fill of Plated Holes With Leads
- **Action**: Judge soldered through-hole pins by the table. If your product needs more than the minimum fill, for example because of thermal shock, say so on the assembly drawing.
- **Limit / Target** (standard value; confirm in the current IPC-A-610): See the table. The target in all classes is 360° wetting of land and barrel.
- **Conditions**: Solder flows from the secondary to the primary side. The 25 percent that may stay empty include the dips on both sides together.
- **Exceptions / Trade-offs**: A footnote lets Class 2 have less than 75 percent fill, without a value or condition. Default: 75 percent, unless the current standard allows less for your case. Vias and plated holes without a lead need no fill and are usually masked during soldering. If they meet solder, wetted hole walls are enough. Unwetted walls are only a process indicator.
- **How to Check**: X-ray or section for the fill, wetted angle by eye on both sides. Look first at pins on ground and power planes: [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md).

| Criterion, at least | Class 1 | Class 2 | Class 3 |
| :--- | :--- | :--- | :--- |
| Vertical fill | Not specified | 75% | 75% |
| Wetting of lead and barrel, primary side | Not specified | 180° | 270° |
| Land covered with solder, primary side | 0 | 0 | 0 |
| Fillet and wetting of lead and barrel, secondary side | 270° | 270° | 330° |
| Land covered with solder, secondary side | 75% | 75% | 75% |

<!-- rule: QLT-31 -->
### Lead Protrusion and Leads Cut After Soldering
- **Action**: Choose lead length and board thickness so that the lead end shows in the solder without sticking out too far. If leads must be cut after soldering, have the joint reflowed, or inspected at 10×.
- **Limit / Target** (standard value; confirm in the current IPC-A-610): See the table.
- **Conditions**: Protrusion is measured from the top of the land to the outermost point of lead or solder tip. The shock of the cutter can crack the joint. No crack between lead and solder is allowed.
- **Exceptions / Trade-offs**: Minimum electrical clearance and design height can demand less than the table.
- **How to Check**: Lead length below the body or stand-off, minus board thickness: longest lead and thinnest board for the maximum, shortest lead and thickest board for the minimum.

| Limit | Class 1 | Class 2 | Class 3 |
| :--- | :--- | :--- | :--- |
| Minimum, single-sided board | Lead visible in the solder | Same | Long enough to bend over (clinch) |
| Minimum, double-sided and multilayer | Lead end visible in the solder | Same | Same |
| Maximum | No danger of a short in use | 2.5 mm (98 mil) | 1.5 mm (59 mil) |

<!-- rule: QLT-32 -->
### Polarity and Marking on the Assembly
- **Action**: Reject every assembly with a polarized part the wrong way round, in all classes. Reject missing, incomplete or illegible characters in required markings.
- **Limit / Target** (standard value; confirm in the current IPC-A-610): A mark passes if it can be read and cannot be taken for another letter or number.
- **Conditions**: Markings must stay legible through test, cleaning and assembly. The drawings say which marks are required and where.
- **Exceptions / Trade-offs**: Reference designators need not be visible after assembly to pass. For debugging they should be: [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md).
- **How to Check**: Compare each polarized part with the mark beside it, such as "+". Read the required marks after the last cleaning step.

<!-- rule: QLT-33 -->
### Accept Limits Kept in Other Files
- **Action**: Take these limits from the rule in the table, and add them to your inspection list.
- **Conditions**: They count like the limits above.
- **How to Check**: Each row that applies to your board is on the inspection list with its value.

| Subject | Where |
| :--- | :--- |
| Voids in BGA balls: defect above a quarter of the ball | [dft-and-bringup.md](./dft-and-bringup.md), DFT-31 |
| Solder balls, splashes, icicles, bridges; copper wicking at plated holes (value in IPC-A-600) | [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md), CLR-23; CLR-18 |
| Wrap copper (confirm the current standard), fill and cap of filled vias | [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md), VFP-17 to VFP-19 |
| Copper thickness in plated holes | [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md), VIA-26 |
| Press-fit pins; screw threads and roll pins; terminals; wires; wire-wrap | [connectors-press-fit-and-hardware.md](./connectors-press-fit-and-hardware.md), CON-20, CON-28 to CON-31 |
| Height, tilt and lead damage of through-hole parts; adhesive on pads, leads and end caps | [dfa-and-assembly.md](./dfa-and-assembly.md), DFA-36; DFA-29 |
| Staking adhesive on axial parts | [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md), SJT-35 |
| Jumper wires | [prototype-bring-up-and-rework.md](./prototype-bring-up-and-rework.md), BRG-20, BRG-21 |
| Ionic and organic residue; conformal coating: thickness by type, bare spots, voids, cure | [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md), CAF-19; CAF-26 |
| Flex coverlay: separation, voids, squeeze-out, wicking | [flex-materials-and-coverlay.md](./flex-materials-and-coverlay.md), FLM-30 |

<!-- rule: QLT-34 -->
### Insulation Test of the Bare Board
- **Action**: For the electrical test of the bare board, specify test voltage and lowest insulation resistance between separate nets.
- **Limit / Target** (typical values; confirm in the current IPC-9252): Test voltage 40 to 500 V DC. Lowest resistance 100 to 500 MΩ.
- **Conditions**: Low resistance lets leakage current disturb circuits and can reveal process residue.
- **Exceptions / Trade-offs**: The voltage can break down the thin dielectric of embedded capacitors, so state the highest allowed: [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md). The test does not prove insulation for high voltage or safety. That takes a withstand voltage test and the required distances: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **How to Check**: Fabrication note and test certificate state both numbers.

<!-- rule: QLT-35 -->
### Humidity and Bias Tests of Surfaces
- **Action**: Choose the test by the question, then write climate, bias, time and pass limit into the order. Test comb patterns with the real finish, solder mask and flux.
- **Limit / Target** (standard and typical values; confirm the current test methods): See the table (– = not given).
- **Conditions**: Usual patterns: IPC-B-25 board (process qualification), Y coupon in production boards (process control). The tests are empirical.
- **Exceptions / Trade-offs**: The 10⁸ Ω limit is for bare boards with solder mask; no source gives a pass limit for flux residue. Hotter is not always harsher: weak organic flux acids evaporate or decompose at 85°C, corroding copper less than at 40°C and most at 60°C (60°C, 93% RH recommended for flux corrosion): [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md). Flux choice: [dfa-and-assembly.md](./dfa-and-assembly.md).
- **How to Check**: The report gives every column. Surface resistivity (ohms per square) = measured resistance × total length of the parallel traces between anode and cathode / their separation.

| Test and question | Climate | Bias | Time | Pass |
| :--- | :--- | :--- | :--- | :--- |
| SIR (surface insulation resistance): dirt on the surface, bulk conductivity | 35 to 45°C, 85 to 92% RH | None during exposure | – | – |
| MIR (moisture and insulation resistance): condensing tropical climate | Cycling 25 to 65°C, 90 to 98% RH | 10 to 100 V DC | – | Resistance as agreed; no blisters, measles, warp or delamination |
| MIR, IPC-SM-840A, typical commercial class | 50°C, 90% RH | 100 V DC | 7 days | At least 10⁸ Ω |
| Electromigration, IPC-SM-840A | 85°C, 90% RH | 10 V DC, limited to 1 mA | 7 days | No significant change of current; also inspect for metal migration under the microscope |
| Dendrites from flux residue, common test, no standard named | 85°C, 85% RH | −20 V DC | 1000 h | – |
| Electrochemical migration and CAF in general | Constant, 35 to 85°C, 85 to 92% RH | 10 to 100 V DC, by product | – | – |
| Military, MIL-P-55110 | MIL-STD-202 Method 106; Method 402 condition A | 100 V DC (Method 106) | See standard | See standard |

<!-- rule: QLT-36 -->
### CAF Test Conditions
- **Action**: Specify a CAF test with every line of the table filled in. Test down to the smallest spacing on your board and at its highest DC bias or more, with the glass styles and resin contents of your stackup, but not far beyond what the product needs.
- **Limit / Target** (typical values and one example; method IPC-TM-650 2.6.25, confirm the current revision): See the table.
- **Conditions**: Results also depend on board thickness, layer count, laminate maker and hole direction. Compare data only if these agree. The voltages in the table are habits: if the product has more between conductors, test at more ([caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md), CAF-08).
- **Exceptions / Trade-offs**: After lead-free reflow weak laminates get worse, and many made for lead-free get better. So test as received and after reflow. A test much harsher than the use rules out good, cheaper materials.
- **How to Check**: The report states every line. Its bias is at least the largest DC voltage between these conductors. Ask whether "spacing" means wall to wall or center to center, since some sources do not say. Design distances: [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md).

| Item | Common practice | Example from one program |
| :--- | :--- | :--- |
| Preparation | – | 3 lead-free reflow cycles, then 96 h at test climate without bias |
| Climate | 65 or 85°C, 85% RH | 65°C, 85% RH |
| Bias | 10 or 100 V | 100 V |
| Time | 500 to 1000 h | At least 500 h, better 1000 h |
| Failure | Below a set resistance, often also a drop of more than a factor of 10 | Drop by a factor of 10 from the value after the 96 h, or below 10⁸ Ω |
| Test board | 10 layers, often one ply of 2116 per core and prepreg, holes about 10, 15, 20 and 25 mil (0.25, 0.38, 0.51 and 0.64 mm) apart; 1 MΩ in series is common | See QLT-37 |

<!-- rule: QLT-37 -->
### CAF Test Board Layout
- **Action**: Design the CAF coupon with several hole spacings, more than one drill size, and hole rows in x and y, in line with the glass and staggered. Put other pairs into sections of their own. Make planes the anode (positive) and holes the cathode.
- **Limit / Target** (examples, no standard values): See the table (– = not given).
- **Conditions**: Two drill sizes show the effect of hole quality and drill wander. Stay inside the drilling limits of the fab. A small anode facing a large cathode corrodes too fast.
- **Exceptions / Trade-offs**: The polarity is for test boards only. On a product a positive plane next to a hole is a CAF risk: [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md).
- **How to Check**: Compare like spacings. Coupon minimum ≤ product minimum. For equal drills, center distance = wall spacing + drill diameter before plating.

| Feature | Example 1 | Example 2, to qualify laminate and supplier |
| :--- | :--- | :--- |
| Hole spacing | 10, 15, 16, 20 mil (0.25, 0.38, 0.41, 0.51 mm), wall to wall | 0.27, 0.38, 0.50, 0.65 mm (10.6, 15, 20, 26 mil), basis unspecified. Confirm before comparison |
| Drills; center distance | 10 mil (0.25 mm): 20, 25, 26, 30 mil. 35 mil (0.89 mm): 45, 50, 51, 55 mil | – |
| Patterns | Per drill and spacing: each 10 × 10 array has 10 rows × 9 adjacent gaps = 90 sites along its axis. X + Y = 180, two drills = 360 per spacing | Daisy chains, aligned and staggered |
| Sections, separated by scoring | Trace to trace, microvia to microvia, hole to hole, hole to trace, layer to layer, press-fit hole to hole | – |
| Climate and time | QLT-36 | 65°C, 85% RH, 500 h; bias not given |

## Common Pitfalls, Myths & Trade-offs

<!-- rule: QLT-38 -->
### Low Insulation Resistance Is Not Always CAF
- **Action**: Have at least some failed nets of every insulation or CAF test examined before you change the laminate. Look at the surface too.
- **Conditions**: Dirt from the fab and current along the surface give the same low reading. Causes found: true CAF (copper salt along the glass); residue of a silver finish; a rayon fiber in the laminate; a hollow glass filament that let copper migrate.
- **Exceptions / Trade-offs**: Example, read from a chart: holes 20 mil (0.51 mm) wall to wall, 65°C, 85 percent RH, 100 V. Some coupons fell to about 10⁷ Ω because of silver residue on the surface.
- **How to Check**: The failure report shows leakage path and metal or residue. Resistance curves alone do not justify a new laminate.

<!-- rule: QLT-39 -->
### Myth: Class 3 Is a Different World From Class 2
- **Action**: Read which limits change between the classes before you pay for Class 3.
- **Conditions**: For bare boards the step is smaller than many expect, and a Class 2 board may happen to meet most or all Class 3 limits. Products that met Class 3 have failed in the field.
- **Exceptions / Trade-offs**: If the customer demands Class 3, a Class 2 order that meets its limits is not enough: the class also sets inspection and test depth.
- **How to Check**: The reason for the class is written down (QLT-01), and reliability is shown by separate tests: [reliability-and-dfr.md](./reliability-and-dfr.md).

<!-- rule: QLT-40 -->
### Myth: Lead-Free Means RoHS Compliant
- **Action**: Check parts and solder against all RoHS-restricted substances, not only lead.
- **Limit / Target** (standard value; confirm the current directive): 10 restricted substances, including lead.
- **Exceptions / Trade-offs**: Some parts comply only through an exemption and still contain harmful substances. Note which ones.
- **How to Check**: Every parts list line and the solder have a RoHS declaration, not just "Pb-free".

<!-- rule: QLT-41 -->
### Pitfall: A Flux Corrosion Coupon That Measures CAF
- **Action**: When you test how strongly flux residue corrodes copper, keep the bias low enough that no CAF forms. Do not count on wide spacing alone.
- **Limit / Target** (example): 60°C and 93 percent RH, where 10 days should be enough. Coupon: 0.5 mm (20 mil) between anode and cathode, 8.6 µm (0.34 mil) copper, 50 V. An older coupon with 2 mm (79 mil) and 250 V failed by CAF, not by corrosion.
- **Conditions**: The coupon has thin, bare copper anode traces between broad cathode traces. A long, thin trace makes the rise in resistance easy to measure. At this climate corrosion probably runs faster than the acid evaporates.
- **How to Check**: Sense resistors are outside the humidity chamber. A section of a failed trace shows attack on the copper and no filament in the glass.

## Related Topics

- [fab-assembly-release-and-reviews.md](./fab-assembly-release-and-reviews.md): drawing notes and data files
- [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md): clearance, solder residue, withstand test
- [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md): annular ring, copper thickness in holes
- [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md): wrap copper, via fill and cap
- [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md): spacing against CAF, cleanliness
- [dft-and-bringup.md](./dft-and-bringup.md): electrical test, X-ray, BGA voids
- [reliability-and-dfr.md](./reliability-and-dfr.md): qualification plan, thermal cycling
- [fabrication-cost-and-yield.md](./fabrication-cost-and-yield.md): choice of the fab

## Not Covered Here

- Smallest annular ring by class: no source value. Use the current IPC-6012.
- Wrap copper by class: the two units in the source disagree. Confirm the value in VFP-18 ([via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md)) against the current standard.
- Pass limits of SIR and migration tests for flux residue, and the voltage above which measles are rejected: no source value. Agree on them with customer and assembler from the current standards.
- Peel strength of finished boards (QLT-25): the sources give minimums for materials only. For laminate see IPC-4101, for build-up dielectrics HDM-11 in [hdi-build-up-materials-and-via-formation.md](./hdi-build-up-materials-and-via-formation.md).
- Copper wicking from hole walls into the glass, and spacing lost to rough conductor edges: no source value. Take the wicking allowance from the current IPC-A-600 for CLR-18: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).

## Quick Review Checklist

- [ ] One justified class agreed before layout appears with standards and exceptions in fabrication and assembly documents (QLT-01, QLT-02)
- [ ] Revision and status of every cited document were checked; doubtful ones have a reason (QLT-03)
- [ ] Design and performance standards match the board type, each material has its specification, and each load a test standard and pass limit (QLT-04, QLT-05, QLT-07)
- [ ] Repairs, X-outs, panel content, changes needing approval, electrical test, soldering steps, mask requirements beyond IPC-SM-840, lead-free and material changes are settled in writing (QLT-08)
- [ ] Tests are split into qualification and every lot, and the sampling plan is C = 0 (QLT-09, QLT-10)
- [ ] Lots from unproven suppliers and parts two or more years old are tested for solderability (QLT-11)
- [ ] Each plating cycle has a coupon; if non-functional pads are removed, its microsection holes have pads on all layers (QLT-12)
- [ ] The mask note cites IPC-SM-840 with Class T or H (QLT-15)
- [ ] Bow and twist are at most 0.75 percent with surface-mount parts, 1.5 percent without, or less if the enclosure needs it (QLT-16)
- [ ] Mark high voltage and apply its exception first. Otherwise accept bare-board measles. On assemblies reject measles spanning >50% between inner conductors for Classes 2 and 3. Other classes remain `unverified` without agreed criteria. Agree tighter crazing and delamination limits for CAF risk (QLT-17)
- [ ] Remaining edge spacing meets electrical limits after permitted loss, with tighter drawing limits where needed (QLT-18)
- [ ] Critical traces still work at 80 percent of their specified minimum width (Class 1: 70 percent), or the drawing forbids the reduction (QLT-20)
- [ ] Trace junctions retain positive ring meeting purchase minima (QLT-21)
- [ ] Section reports show no crack the table rejects, no separation, no smear (QLT-23, QLT-24)
- [ ] Class, joint criteria, applicable fine-pitch limits and exceptions for vias in chip and MELF lands are agreed (QLT-27, QLT-28, QLT-29)
- [ ] Lead protrusion fits class and electrical clearance, and products with thermal shock state the solder fill they need (QLT-30, QLT-31)
- [ ] The fabrication note gives insulation test voltage and lowest resistance, and a voltage limit if capacitors are embedded (QLT-34)
- [ ] Humidity and CAF test orders state climate, bias, time and failure limit; CAF orders also spacing, reflow preparation and a bias not below that of the product (QLT-35, QLT-36)
- [ ] RoHS declarations cover all restricted substances (QLT-40)
