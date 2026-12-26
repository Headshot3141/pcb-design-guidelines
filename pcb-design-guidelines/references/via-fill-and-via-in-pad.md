# Via Fill, Via Protection and Via-in-Pad

## When to Read This

- You want to put a via inside a solder pad, or directly beside one.
- You must decide whether vias are left open, tented, plugged, filled, or filled and plated over.
- You are writing the via fill, cap plating or wrap plating data for the fab.
- A BGA with vias in its pads shows solder voids or short joint life.

Where to start:
- Via in or next to a capacitor or IC pad: VFP-01 to VFP-06, VFP-26 to VFP-28.
- Ordinary vias, open or covered: VFP-01, VFP-05 to VFP-12.
- Buried vias (VFP-16, VFP-17) and filled, plated-over vias: VFP-03, VFP-11, VFP-13 to VFP-24, VFP-33.
- BGA with microvias in its pads: VFP-04, VFP-22, VFP-25 to VFP-27, VFP-29 to VFP-32.

Terms: tent = solder mask over the via without filling the hole. Plug = material that closes the hole. Fill = material in the whole hole. Cap = copper plated over the fill. Wrap = hole-wall copper that continues around the knee onto the surface, below the cap. Knee = the corner where hole wall and surface meet. Conformal via = plated on wall and bottom only, with an open recess. Open via = neither covered nor filled.

## Core Rules & Quantitative Guidelines

<!-- rule: VFP-01 -->
### Choosing a Via Protection
- **Action**: Assign treatments by location before layout. Check every applicable row, including what must stay out of the via. Apply pad and IC proximity checks where the via reaches that surface.
- **Conditions**: The panel design, the fab's process and the final finish narrow the choice. Settle whether the material is organic or conductive, whether it can be plated, and whether it goes in before or after the final finish.
- **Exceptions / Trade-offs**: Tents and plugs cost less than fill and are common on Class 1 and 2 boards. Filled types are mature for Class 3 (VFP-23).
- **How to Check**: List each via span and drill size with its place and treatment. No via type is without an entry, and the fab has confirmed that it offers each treatment.

| Place of the via | Treatment |
| :--- | :--- |
| Through-hole via away from solder pads, no access needed | Tent on both sides as a cover (VFP-07, VFP-08). Plug or fill for closure, subject to the VFP-11 dry film exception |
| Beside a solder pad | Solder mask between pad and hole, or plug (VFP-05) |
| Under or near an IC, outside solder pads | Move or mask, including the ring. Plug alone is insufficient (VFP-06) |
| In a solder pad, through-hole | Fill, planarize, plate over. For heat paths and prototypes see VFP-02, VFP-03 and VFP-08 |
| In a solder pad, blind | Copper fill or fill and plate over; open only within VFP-04 |
| Under an exposed pad or thermal ball | Complete fill for through holes (VFP-02, VFP-08) |
| Blind microvia outside pads | Plug near solder pads, under ICs or with immersion silver or OSP. Elsewhere see VFP-09 for finish and mask options |
| Buried | Resin from lamination or separate fill (VFP-16, VFP-17) |
| Where vacuum, flux or interface material matters | Fill or plug. For specific wicking risks see VFP-07 and VFP-11 |

<!-- rule: VFP-02 -->
### No Open Through-Hole Via in a Solder Pad
- **Action**: Never put an open through-hole via in a component solder pad that is reflow soldered. Put the via beside the pad (VFP-05). If it must be in the pad, use a blind via, or fill the through-hole via and plate over it.
- **Conditions**: In reflow the solder wicks down the hole and leaves too little for the joint. Good reasons for a via in the pad are very fine-pitch BGAs, no room for a pad with a short trace to an offset via (dog-bone), and lowest inductance at a critical decoupling capacitor. When BGA fanout needs it is in [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md).
- **Exceptions / Trade-offs**:
  - Vias on a heat path are the exception: under a QFN exposed pad or thermal ball, and around converter power pins. Through holes are allowed, but require complete fill in soldered pads (VFP-08). Choose the material per [thermal-management.md](./thermal-management.md).
  - Other vias in pads need a thermal relief where they join a plane: [thermal-management.md](./thermal-management.md).
  - Prototype outside that heat-path case: mask over the far side of the hole is the cheapest way to hold the solder, if the mask closes the hole (VFP-07). The closed well can trap chemicals that cause failure later, so do not use it for production.
  - The sources disagree on how freely to use via-in-pad. Some praise the area saved and the better high-frequency behavior. Another avoids it because it adds time and cost and makes rework harder. Default: only for a reason named above. Many low-cost fabs do not offer it.
- **How to Check**: Use DRC or a script to list vias in surface-mount pad openings. Include auxiliary vias around converter pins within solder reach (THM-34). Exclude the pin hole itself. Check blind vias under VFP-04. Heat-path through-hole vias here need complete fill (VFP-08). Other through-hole vias need fill and plating over, except for the prototype tent above. Each has a written reason, and the fab offers it.

<!-- rule: VFP-03 -->
### Filled, Planarized and Plated-Over Via in a Pad
- **Action**: For a via under a solder or bond pad, specify a hole that is totally filled, planarized flush with the pad and plated over with copper. Require a platable fill that does not shrink into a dimple.
- **Conditions**: Resin or paste fill, in through-hole or blind vias. The steps are fill, planarize, roughen, catalyze, plate. Conductive fill can usually skip the catalyst step. Vias filled with plated copper follow VFP-22, heat-path vias VFP-02. Filling also keeps the solder paste volume steady.
- **Exceptions / Trade-offs**: Few plugging materials survive roughening and plating and still hold the copper after soldering. The sources give no dimple limit. A flat surface matters most for wire bonding.
- **How to Check**: The fabrication note says "filled, planarized, plated over" and names the drill sizes and sides. Fab and assembler have agreed on a largest dimple depth. A cross-section after thermal stress shows no gap between fill and cap.

<!-- rule: VFP-04 -->
### Unfilled Blind Vias in Pads
- **Action**: Use an unfilled blind via in a pad only where a partly voided joint is acceptable, such as at a decoupling capacitor. In BGA pads whose joint life is critical, use filled blind vias, preferably copper-filled.
- **Conditions**: A blind via has no open far end, so it does not drain the pad. It gives a low-inductance contact to the layer below and leaves routing channels free on the other layers.
- **Exceptions / Trade-offs**: One source says a blind via in a pad causes no assembly problem. Others ask for a filled, planar surface, and tests found gas trapped in the recess as solder voids. Both hold: the open blind via loses no solder but can leave a void. The tests are in VFP-25 and VFP-30. Copper fill has its own price in via life (VFP-29).
- **How to Check**: List the blind vias in pads that are not called out as filled. None sits in a BGA pad, unless a thermal cycling test of that package on this construction meets the product's life target.

<!-- rule: VFP-05 -->
### Vias Beside Solder Pads
- **Action**: Keep solder mask between the pad opening and the hole of a neighboring via. For a given via position at a decoupling capacitor choose the first option in the table that the fab can build. Elsewhere any of them will do.
- **Limit / Target** (rule of thumb): If a trace separates pad and via, make it at least 20 mil (0.5 mm) long, so that a mask bridge covers it, and no longer than needed. For ground connections the source makes it 20 mil (0.5 mm) wide.
- **Conditions**: Reflowed surface-mount pads. The source does not say between which edges the 20 mil is measured. Default: the visible trace between the pad edge and the via pad edge.
- **Exceptions / Trade-offs**:
  - For the same placement relative to the capacitor, touching the pad minimizes trace inductance, but the mask geometry is tight and hard to control. Via position can outweigh trace length. See placement and the inductance cost of a 20 mil trace in [decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md).
  - A shorter trace is acceptable if the fab confirms that the mask web between pad opening and hole holds. Web limits are in [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md).
  - The trace of option 3 also works as a thermal relief. With options 1 and 2, or with a trace shorter than 20 mil, the via needs a relief where it joins a plane, except on a heat path. Accepted trace widths and cases are in [thermal-management.md](./thermal-management.md).
  - On high-voltage nets, first take the via position and spacing from [decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md) and [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
  - If the board is wave soldered, a through-hole via of a surface-mount pad should instead sit as far from the component leads as practical, ideally with its bottom pad shielded from the wave: [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md).
- **How to Check**: Overlay solder mask, pads and drills. No opening joins a pad to an open neighboring hole. Apply VFP-06 near ICs and VFP-02 inside pads. For each via closer than 20 mil to its pad, the fab has confirmed the mask web, or the via is plugged or filled. On the plane layers, vias of options 1 and 2 and vias on a trace shorter than 20 mil have spokes, heat paths excepted.

| Order | Option | Needs |
| :--- | :--- | :--- |
| 1 | Via at or touching the pad, mask web between pad opening and hole | Fab holds this web |
| 2 | Via at or touching the pad, plugged | Photoimageable ink so close to the pad (VFP-10) |
| 3 | Trace of at least 20 mil under a mask bridge | Room, and some extra inductance |

<!-- rule: VFP-06 -->
### Untented Vias Near and Under ICs
- **Action**: Outside solder pads, move vias away from IC pads and out from under the body, or cover them with solder mask. Plugging alone leaves a possible solder bridge to an exposed ring.
- **Conditions**: Solder can bridge pad and via or wick under the part. The short cannot be seen without removing the chip. It has happened even with TQFP parts.
- **Exceptions / Trade-offs**: Thermal vias inside an exposed pad stay in the solder area and follow VFP-02. Vias left open for probing on a prototype must also stay away from IC pads. The sources give no minimum distance.
- **How to Check**: Overlay the solder mask openings of vias outside solder pads with component bodies and pads. Require no opening over hole or ring on the IC side under the body or within the exclusion distance. Verify fab coverage at that drill size. Check both sides of through holes per VFP-08 and plug blind microvias per VFP-09. For openings beside IC pads, ask the assembler for the minimum distance.

<!-- rule: VFP-07 -->
### Tenting Ordinary Vias
- **Action**: On production boards, cover vias that need no soldering and no probe access with solder mask. Name in the notes which vias must be tented, and require every one of them to be covered.
- **Conditions**: Tents prevent shorts in assembly. A closed tent can help a vacuum fixture pull the board onto test pins. That alone does not establish a reliable seal. Default for required vacuum hold-down: plug or fill (VFP-11).
- **Exceptions / Trade-offs**:
  - A tent of liquid photoimageable (LPI) mask, the usual type, is a cover against shorts, not a seal: LPI generally cannot span an open hole. Default against solder, moisture, flux or loss of vacuum: plug or fill.
  - One source recommends dry film tents specifically against solder, moisture or flux wicking under components. Dry film can span holes, but it is too thick for some assembly and often too weak for ENIG or immersion tin baths. Use it only under the conditions in [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md) (FIN-37): written agreement of fab and assembler, vacuum lamination, no fine pitch and a qualified finish.
  - The sources differ on tents in production. One uses them there to prevent shorts, but warns that chemicals trapped in the hole can cause failure over time. Default: tent on both sides for ordinary boards, plug or fill where the product must last long.
  - On a first prototype, open vias are useful probe points. For production give each net that the fixture probes a real test point: [dft-and-bringup.md](./dft-and-bringup.md).
  - Blind microvias are not simply covered, see VFP-09.
- **How to Check**: Verify tented through holes have no mask opening on either side, except the far-side prototype tent in VFP-02. Vias that must be closed have a plug or fill callout, or qualified dry film only for the wicking case above. Confirm closure for that hole size. For vacuum or other needs see VFP-11. For all other tented vias the fab has confirmed that its mask covers vias of this drill size. No net on the fixture list relies on a tented via.

<!-- rule: VFP-08 -->
### Protect Both Sides
- **Action**: When a through-hole via is tented, covered or plugged, specify the protection on both sides of the board.
- **Conditions**: If only one side is protected before an inert final finish, a ring-shaped gap in the copper forms where plug and hole wall meet. Trapped microetch, flux or other corrosive chemistry can attack it.
- **Exceptions / Trade-offs**:
  - Heat-path vias in a soldered pad (VFP-02) cannot carry mask on the pad side. Have the whole hole filled, and ask the fab how it keeps finish chemistry out of a plug set from one side.
  - Only a prototype outside the heat-path case may use a one-sided tent in a solder pad. Confirm it closes the far side (VFP-02).
  - Some plug materials leach out later. That raises ionic contamination and can start electrochemical migration, see [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md).
- **How to Check**: Read the mask or plug layers of both sides together. Verify tents, covers and plugs on both sides except for the far-side prototype tent allowed above. Require a complete fill callout for heat-path through holes in soldered pads. Question any one-sided tent or plug note outside the stated exceptions.

<!-- rule: VFP-09 -->
### Blind Microvias Under Solder Mask
- **Action**: Do not just coat a blind microvia with solder mask that stays in the hole. Use one of three ways: open the mask so that the hole develops clean and gets the final finish, protect the hole with an inert final finish before the mask, or plug it completely.
- **Conditions**: Air caught in the small hole expands. It can form a blister, or break out and expose the copper to corrosive chemistry.
- **Exceptions / Trade-offs**:
  - The finish limits the choice, see [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md) (FIN-11, FIN-16, FIN-17, FIN-30). With immersion silver or OSP, plug the hole: silver must not stay bare after assembly, and OSP copper that gets no solder oxidizes.
  - A finish under the mask can only be clean gold over nickel, never tin or solder. It also covers all other copper that is bare at that step. On fast outer traces its nickel adds loss.
  - The first way needs a mask process that develops small holes clean: VFP-12. Near solder pads and under ICs an opening conflicts with VFP-05 and VFP-06; plug there.
- **How to Check**: Ask the fab which of the three it uses. Outside solder pads, require plugging near solder pads, under ICs or with immersion silver or OSP. Also check IC-side mask coverage under VFP-06. Elsewhere verify a clean mask opening, gold over nickel before mask, or a full plug or fill.

<!-- rule: VFP-10 -->
### Plugging Ink
- **Action**: Where the plug must be flat or the hole fully covered, specify a plugging ink with high solids or 100 percent solids instead of LPI solder mask. For plugs very close to solder pads, specify a photoimageable product.
- **Conditions**: LPI contains solvent. As it dries, the plug shrinks, dimples and thins at the knee. Imaging keeps the ink off the pads. Inks exist as thermal cure, UV cure, photoimageable, conductive and platable types.
- **Exceptions / Trade-offs**: LPI is acceptable if a second mask coat covers the plug, or if the via's ring does not take up solder or other finish. The sources give no distance for "very close". Default: use the photoimageable type wherever VFP-05 option 2 applies.
- **How to Check**: The note names the ink type. Plugs of VFP-05 option 2 name a photoimageable type. If a plug is LPI, a second coat is called out or the fab confirms that the rings take no finish.

<!-- rule: VFP-11 -->
### Reasons to Fill Through-Hole Vias Outside Pads
- **Action**: For each applicable row specify fill or at least a plug, subject to the narrow dry film exception below.
- **Conditions**: Through-hole vias that are not in a solder pad. Vias in pads follow VFP-02.
- **Exceptions / Trade-offs**: Qualified dry film per VFP-07 is an alternative only against solder, moisture or flux wicking under components. This does not cover vacuum, residues, dripping flux or interface material. If only solder mask flatness or fluid is the problem, ask whether a plug is enough before paying for a planarized fill (VFP-24).
- **How to Check**: Check the notes for fill or plug wherever the table applies. Accept a dry film substitution only for the wicking case under VFP-07, with no other reason requiring fill or plug.

| Reason | What happens in open holes |
| :--- | :--- |
| Vacuum hold-down or transport in production or assembly | Vacuum is lost |
| Acid residue | Attacks the copper at the hole opening, up to an open circuit |
| Flux or solvent residue | Blows out in reflow |
| Flux in soldering | Drips through to the other side |
| Solder mask ink in the holes | Nodules at the opening during solder or gold plating |
| Flat mask surface, or flat core for build-up layers | Dips over the holes |
| Thermal interface material on the board | Material enters the holes, see [thermal-management.md](./thermal-management.md) |

<!-- rule: VFP-12 -->
### Small Holes That Must Stay Free of Mask
- **Action**: List the smallest hole that has to be free of solder mask, and have the fab choose mask, coating method and development for it.
- **Limit / Target** (fab capability): Mask left in the holes, from least to most: see the table. The sources give no smallest diameter.
- **Conditions**: Every coating method puts some liquid mask in the holes. It must be developed out before the cure.
- **Exceptions / Trade-offs**: The source is not consistent about curtain coating: one passage groups it with spray as leaving less, another puts it level with double-sided screening.
- **How to Check**: Ask the fab for the smallest hole it develops clean with its method. The smallest open hole in the drill table is not below it.

| Coating method | Mask in the holes |
| :--- | :--- |
| Spray | Least |
| Curtain coating, simultaneous double-sided screening | Moderate |
| Single-sided screening | Most |

<!-- rule: VFP-13 -->
### Conductive or Nonconductive Fill
- **Action**: Specify nonconductive fill with plating over it as the default. Choose conductive fill only if a calculation shows that its extra conduction is needed, and accept its cost and voids.
- **Limit / Target** (typical values): Some silver-filled materials cost about twice as much as nonconductive ones. Conductive fills reach 3.5 to 7.8 W/m-K (VFP-14); copper has about 389 W/m-K.
- **Conditions**: In a via with 0.3 mm (12 mil) drill and 25 µm (1 mil) plating, such a fill adds only about 2 to 5 percent to the heat the copper wall conducts. The plated wall does the work.
- **Exceptions / Trade-offs**:
  - The sources disagree. One recommends conductive fill for via-in-pad and calls it practically free of shrinkage and extremely reliable in assembly. Another finds it very costly, hard to process and typically voided. The first describes one product, the second fabrication experience, hence the default.
  - For thermal vias compare a larger via with thicker plating first: [thermal-management.md](./thermal-management.md).
- **How to Check**: Every conductive fill in the notes has a calculation: fill conductivity × fill area against copper conductivity × wall area. The fab has shown cross-sections of its conductive fill at this drill size.

<!-- rule: VFP-14 -->
### Properties of Fill Materials
- **Action**: Choose a fill made for the purpose by glass transition temperature Tg, thermal expansion (CTE) and proven lead-free capability. For lead-free assembly prefer a higher Tg and a lower CTE above Tg.
- **Limit / Target** (material data, some years old; confirm on the current data sheet): See the table. A dash means no data given.
- **Conditions**: A mismatch between fill, laminate and copper can harm the via. The table is for comparison and does not recommend a product.
- **Exceptions / Trade-offs**: Good values help the fill through the reflow profile. They do not prove longer life (VFP-33). Many data sheets leave out the modulus, so ask for it.
- **How to Check**: Compare the data sheet of the offered fill with the table. The supplier confirms your reflow peak temperature and number of cycles.

| Fill | Type | Conductivity (W/m-K) | Tg (°C) | CTE below / above Tg (ppm/°C) | Pencil hardness |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Peters PP 2795 | Nonconductive, ceramic filler | - | 140 | 40 / 150 | 9H |
| Peters PP 2794 | Nonconductive, ceramic filler | - | 115 | 40 / 105 | - |
| San-Ei PHP-900 IR-10F | Nonconductive | - | 160 | 32 / 83 | - |
| Taiyo TCHP-200 DB4 | Nonconductive, two-part | - | 130 | 24 / 78 | 8H |
| DuPont CB-100 | Conductive, copper/silver | 3.5 | 115 | 35 / 47 | 4H |
| Tatsuta AE 3030 | Conductive, copper/silver | 7.8 | 171 | 40 / 86 | - |
| Taiyo SCHP-7901 | Conductive, silver | 6.7 | 110 | 45 / 120 | 4H |

<!-- rule: VFP-15 -->
### Fill Process by Material Type
- **Action**: Ask which type of fill the fab uses for through-hole vias, and check it against the table. Do not accept solder mask ink as the fill of small holes that must be flat or plated over.
- **Limit / Target** (fab capability; confirm with your fab): Conductive paste is typically used for vias of 6 to 25 mil (0.15 to 0.64 mm), aspect ratios of 1:1 to 6:1 with vacuum assist, and cores of 6 to 85 mil (0.15 to 2.2 mm).
- **Conditions**: Judge a fill by ease of printing, ease of planarizing, and adhesion to hole wall and panel surface. Screen printing is the usual method, because it fills many selected holes at once.
- **Exceptions / Trade-offs**: Solder mask ink may still plug a via that needs neither, see VFP-10.
- **How to Check**: The fab names type and method. For paste, compare drill, core thickness and their ratio with the limits above. The source does not say whether the via size is drilled or finished, so ask near the limits.

| Type | Strength | Weakness |
| :--- | :--- | :--- |
| Dual-cure epoxy (UV and heat) | Stable half-cured state, easy to grind flat | Adhesion to the copper in the hole needs attention: types with an acrylic component may need a black oxide or chemical etch pretreatment |
| Photoimageable dielectric | Excess washes off, no planarizing step | Two coats recommended although one pass often fills; second coat needed on cores of 30 mil (0.76 mm) or less |
| Conductive paste | Adds some heat and current conduction | Cost and voids (VFP-13) |
| Single-cure thermal resin | Good adhesion to copper | Half-cured state hard to control; only if holes are filled completely, without voids |
| Solder mask ink | Easy to fill | Solvent and shrinkage, residue in dishes at small holes, lower adhesion to copper |
| Resin-coated foil | No separate fill step | Only a limited range of low-aspect-ratio holes |

<!-- rule: VFP-16 -->
### Core Vias Filled by the Lamination Resin
- **Action**: Keep buried vias in a core small and the core thin enough that the resin of the build-up lamination fills them. Otherwise order a separate fill and planarizing step.
- **Limit / Target** (fab capability; confirm with your fab): Finished hole 0.3 mm (12 mil) or less, and core thickness 0.6 mm (24 mil) or less. Both must hold. With resin-coated copper, 80 µm (3.1 mil) of resin is preferred.
- **Conditions**: Finished hole means after plating, not the drill.
- **Exceptions / Trade-offs**:
  - One figure shows cores up to 0.8 mm (31 mil) for lamination with resin-coated copper. Default: 0.6 mm, unless the fab confirms more.
  - Separate filling is costly. It also protects the hole edge, so the fab can form finer annular rings on the core, and it leaves no dip above the hole. Order it for these reasons too.
- **How to Check**: For each buried via span compare finished hole and core thickness with both limits. For dense groups (VFP-17), exceeded limits, fine rings or a flat surface, the notes call for a separate fill.

<!-- rule: VFP-17 -->
### Dense Buried Vias: Prefill and Minimum Fill
- **Action**: By default have dense groups of buried vias filled with resin or paste before the build-up lamination. Do not rely on the prepreg there, even if the holes meet VFP-16.
- **Limit / Target** (source recommendation, no document named. Confirm the applicable IPC acceptance standard): Resin fills at least 60 percent of each buried via.
- **Conditions**: Agree with the fab which groups are dense from local count per area, hole sizes, depths, copper pattern and available bonding resin. Local resin starvation can weaken the bond around a group. No density cutoff is given. Without a fab assessment leave density unverified.
- **Exceptions / Trade-offs**: The 60 percent recommendation applies only to buried vias. For vias in solder pads follow VFP-02 through VFP-04 and VFP-08. Completely fill vias to be plated over and filled vias reaching an outer layer with immersion silver (VFP-26).
- **How to Check**: Verify a separate prefill operation for dense groups in the process plan. Independently sum finished hole area × length × count for each size left to lamination and check prepreg resin covers that volume plus local bonding needs. For the 60 percent check obtain the agreed inspection method and microsection evidence. The source specifies neither volume nor section area as the basis. Without a defined basis leave fill percentage unverified.

<!-- rule: VFP-18 -->
### Wrap Copper on Filled Vias
- **Action**: For every via that is filled and plated over, specify a minimum thickness of the wrap copper after planarizing, verified by cross-section. Ask the fab how it keeps planarizing from grinding it away.
- **Limit / Target** (standard value; confirm against the current IPC-6012 and IPC-A-600, because the wrap requirement is under revision): See the table.
- **Conditions**: Without wrap, cap and hole wall meet in a butt joint, which can crack at the knee or lift with the pad. The wrap runs without a break from the plated hole onto the annular ring.
- **Exceptions / Trade-offs**: The Class 3 value is considered conservative, because planarizing is hard to keep even across a panel. Some suppliers have processes of their own that lower the risk of a thin wrap. Accept less only with their test data.
- **How to Check**: The note gives wrap thickness and length. Ask where on the panel the coupon sits, because coupons at the panel edge may not match the product.

| Wrap copper | Meaning |
| :--- | :--- |
| 0.5 mil (12.7 µm) | Minimum thickness for Class 3 in the IPC-6010 series, as last reported |
| 0.2 mil (5 µm) | Accepted in some material reviews for some Class 2 environments. Review data, not a requirement |
| Below 0.2 mil (5 µm) | Data suggest a higher risk of failure |
| 25 µm (1 mil) | Minimum length along the surface, from the edge of the drilled hole, at every filled plated hole |

<!-- rule: VFP-19 -->
### Cap Plating: When It Is Needed
- **Action**: Plate over the fill where the surface must serve as a solder pad, a bond pad or a circuit feature. If the fill only keeps prepreg resin out of buried holes, ask for the version without a cap as well.
- **Limit / Target** (standard value): No plating void in the cap may expose the fill.
- **Conditions**: For a plated-over via, the first question about a fill is how well it can be plated.
- **Exceptions / Trade-offs**: Both versions can fail. Gas from the fill or poor adhesion can lift the cap in later lamination or soldering. Fills without a cap can separate from the laminate above.
- **How to Check**: Each filled via type is marked "cap" or "no cap" with its reason. The fab shows thermal stress results and cross-sections for the chosen version, with this fill and laminate.

<!-- rule: VFP-20 -->
### Match the Fill to the Plating Sequence
- **Action**: Write down the order of drilling, filling and plating for all via types before the fill is chosen, and have the fab confirm that the fill survives each later step.
- **Conditions**: See the table. Other holes on the same surface go through the same chemistry as the filled ones.
- **How to Check**: Question for the fab: which desmear and which copper process does the filled via see, and what peel strength does the cap reach on this fill? Compare the answer with the table.

| Step | Risk | Remedy |
| :--- | :--- | :--- |
| Permanganate, common in electroless copper lines | Not compatible with some fills; early cap failures were traced to it | Plasma desmear, the usual recommendation |
| Strong plasma, as in full etchback of unfilled vias on the same board | Roughens ceramic-filled material too much | Fill without ceramic, or another drill order that protects the filled vias |
| Direct electroplating on conductive fill | Cap separates because of poor adhesion | Electroless copper first (the usual recommendation), or proven peel strength |
| Plating on nonconductive fill | No conductive surface | Electroless, then electrolytic copper |

<!-- rule: VFP-21 -->
### Copper Build-Up, Fine Lines and Uneven Surfaces
- **Action**: Do not put the finest traces on a layer with filled and capped vias. Keep the starting foil there as thin as possible. Clear via fill with the fab before you combine it with heavy copper, rigid-flex, soft or unreinforced material, or any construction where the circuit pattern shows through (imprints) on the surface.
- **Limit / Target** (example): First panel plating at least 0.7 mil (18 µm) over the whole surface, which also sets the wrap. Then a local "button" of 0.6 mil (15 µm), with artwork 12 mil (0.30 mm) larger than the drill. The cap adds more.
- **Conditions**: On 0.5 oz foil (0.68 mil) the first step alone gives about 1.4 mil (35 µm) to etch, before the cap. Several filled structures on one surface often need several plating cycles.
- **Exceptions / Trade-offs**: At the vias the panel can be several mils thicker than in open areas, which makes even sanding difficult. Soft or unreinforced materials can distort or gouge.
- **How to Check**: Ask the fab for the total copper of each such layer after the last plating. Compare it with the trace and space limits for that copper in [dfm-and-fabrication.md](./dfm-and-fabrication.md). Any filled via on heavy copper, rigid-flex, soft or unreinforced material, or a surface with an imprinted circuit pattern has the fab's written consent.

<!-- rule: VFP-22 -->
### Copper-Filled Blind Vias
- **Action**: Where a blind via in a pad must not cause solder voids, order "copper-filled", not "plated". If a via must stay open, order it "unfilled" and have a cross-section checked.
- **Limit / Target** (fab capability): Depth about equal to the diameter; slightly deeper is possible. The limits are in [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).
- **Conditions**: Conformal plating leaves a recess. Copper fill grows from the bottom up and needs its own plating bath and strong flow along the surface. Without enough flow the via is only coated.
- **Exceptions / Trade-offs**:
  - A shallow dimple can remain, so agree on a limit (VFP-03).
  - If the fill is plated through a dot pattern, the copper above the via must be planarized. The other method plates the full panel.
  - Small vias can close by themselves: 3 mil (76 µm) microvias ordered unfilled were found filled.
  - One source ranks copper-filled microvias among the least robust, see VFP-29.
- **How to Check**: The note identifies copper-filled vias by span, diameter and group (VFP-23). A cross-section shows solid copper, or an open recess if "unfilled" matters.

<!-- rule: VFP-23 -->
### Via Protection Callout and Qualification
- **Action**: Put the data below in the procurement documents. Use the application guide in IPC-4761, Table 5-1, to choose the type before layout.
- **Limit / Target** (standard value; confirm the current revision): IPC-4761 (published in 2006) defines Types I to VII. The planarized fills of this file are Types V and VII, mature for Class 3 boards.
- **Conditions**: IPC-4761 classifies the protection. When the sources were written, no industry standard covered the fill or plug material itself, so it needs the same care as the base laminate, above all for lead-free assembly.
- **Exceptions / Trade-offs**: One named material can limit the choice of fabs or send the job to a separate filling service. Name several acceptable ones, or agree on the material with the fab. A fab's favorite fill is not automatically proven for your via structure.
- **How to Check**: Match notes, drill locations and mask files. Each via maps to exactly one treatment specification or explicit "none" (RLS-22). Check every applicable row. The wording of notes is in [fab-assembly-release-and-reviews.md](./fab-assembly-release-and-reviews.md).

| Item | Content |
| :--- | :--- |
| Which vias | Hole symbol, diameter with basis and layer span. For different treatments at identical geometry, tie distinct symbols to locations by plot, feature IDs, coordinates or a dedicated treatment layer (RLS-22) |
| Treatment | Tented; plugged; filled with nonconductive or conductive material (specify whether plated over flat and flush); copper-filled; unfilled. Record via-in-pad separately as a location, with the actual treatment |
| Side | Tents, covers and plugs on both sides of through holes, except for the nonthermal prototype tent in a solder pad (VFP-02, VFP-08). Identify its far side explicitly |
| Type | IPC-4761 type |
| Material | Acceptable brands, or a written agreement |
| Wrap and cap | Thickness and length (VFP-18), cap or no cap (VFP-19) |
| Plug other than solder mask | Agree which UL 94 flammability and IPC-SM-840 tests apply. Consider especially solvent and cleaning-agent resistance and non-nutrient testing |
| Filled-via qualification | Preproduction build tested for the end-use environment; consider thermal shock on bare boards for lot acceptance, above all for lead-free. The fab's control of planarization matters more than the type of fill: [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md) |

<!-- rule: VFP-24 -->
### Cost of Via Fill and Agreement With the Fab
- **Action**: Discuss via fill with the fab during layout, not at release. Check that your own fill specification can be produced.
- **Limit / Target** (typical values, some years old): Roughly 25 to 50 US dollars per panel for process time and material, without setup and minimum lot charges. Ask for a current quote.
- **Conditions**: The cost is per panel. With automated equipment the labor cost is relatively flat, and the material is the largest variable (VFP-13).
- **Exceptions / Trade-offs**: A planarized fill with a cap adds process steps that a tent or plug does not need. Cost drivers in general are in [fabrication-cost-and-yield.md](./fabrication-cost-and-yield.md).
- **How to Check**: The quote shows fill, cap, setup and lot charges as separate lines. The fab has accepted the fill, wrap and dimple values in writing before routing is finished.

<!-- rule: VFP-25 -->
### Microvia Size and Depth for Fewer Solder Voids
- **Action**: If microvias in pads stay unfilled, make them small and only one layer deep. Avoid diameters of 6 to 8 mil (0.15 to 0.20 mm) and spans from layer 1 to layer 3.
- **Limit / Target** (measured example, tin-lead solder): See the table. Target: 4 mil (0.10 mm), layer 1 to layer 2.
- **Conditions**: The figures are shares of all voids found, not void rates, and they do not add up to 100 percent. The source does not explain the rest. Use them as a ranking.
- **Exceptions / Trade-offs**:
  - Smaller microvias have a shorter fatigue life in a model and more manufacturing defects in a test, so do not go below 4 mil only to reduce voids. See [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md).
  - A 4 mil via needs a dielectric thin enough for the depth limit in [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).
  - One source allows microvias in pads down to layer 2 or layer 3 without fill. For BGA pads the test speaks against layer 3.
  - Thinner boards gave more voids. Finer pitch did not: voids fell with pitch, except on 1.27 mm (50 mil) BGAs.
  - Microvias centered in the pad and "off-design" ones had the most voids; copper-filled and "inverted" ones had almost none. The source defines neither "off-design" nor "inverted", so do not count on moving a via off center to reduce voids.
- **How to Check**: List the unfilled microvias in BGA pads with diameter and span. None is 6 mil or larger or passes layer 2, unless the void level of a test build has been accepted.

| Microvia in pad | Share of all voids |
| :--- | :--- |
| 4 mil (0.10 mm) | 6 percent |
| 6 mil (0.15 mm) | 40 percent |
| 8 mil (0.20 mm) | 46 percent |
| One layer deep | 12 percent |
| Layer 1 to layer 3 | 56 percent |

<!-- rule: VFP-26 -->
### Surface Finish With Vias in Pads
- **Action**: If solder voids over unfilled microvias are a concern, prefer immersion silver or OSP to ENIG. If the board gets immersion silver, require every filled via that reaches an outer layer to be completely filled.
- **Limit / Target** (measured example, tin-lead solder): ENIG gave 25 percent more voids than immersion silver.
- **Conditions**: With ENIG the voids were on the component side after the first reflow and on the board side after the second.
- **Exceptions / Trade-offs**:
  - The finish depends on much more than voids, see [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md).
  - Immersion silver can bring another kind of void: flat rows just above the pad, probably caused by the fab's silver bath. Ask for the cross-sections named in [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md) (FIN-17).
  - With silver or OSP, plug the blind microvias outside pads (VFP-09).
  - Copper fill removes almost all voids, but see VFP-29.
  - For immersion silver the source asks for complete fill of all filled vias and gives no reason. Buried vias never meet the finish, so by default they stay with VFP-17.
- **How to Check**: For an ENIG board with unfilled microvias in BGA pads, the void risk is accepted in writing or the vias are changed to copper-filled. For immersion silver, the notes require complete fill, and cross-sections show it, with no line of voids above the pads.

<!-- rule: VFP-27 -->
### Reflow and Solder for Vias in Pads
- **Action**: Tell the assembler which parts have vias in their pads. To reduce voids there, work on the reflow profile first: longer soak, lower peak, shorter reflow time.
- **Limit / Target** (measured example, tin-lead solder): Soak extended above 150°C. For lead-free solder, a simulation found the least voiding with 3.8 percent silver (Sn95.5Ag3.8Cu0.7), and more as silver fell below 3.5 percent.
- **Conditions**: The three profile changes helped "to some extent". Paste type, particle size and printing twice had little effect.
- **Exceptions / Trade-offs**:
  - Do not choose the silver content by voids alone. For products that are dropped, low silver is better: [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md) (SJT-13). Reduce the voids there with copper-filled vias (VFP-22).
  - Adding silver to eutectic tin-lead paste made voids smaller. Good final wetting matters more than fast wetting, because it fills the via and drives out the flux.
  - Profile limits and alloy choice are in [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md).
- **How to Check**: The assembly notes list the parts with vias in pads. X-ray images of the first build show the voids at these pads, before and after a profile change.

<!-- rule: VFP-28 -->
### Vias in Chip and MELF Pads: Agree on the Fillet
- **Action**: If the pad of a chip or cylindrical (MELF) part contains a via, agree with the assembler on solder acceptance criteria before the build.
- **Conditions**: The standard minimum fillet height may not be reachable on such a pad. The limits by class are in [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md).
- **How to Check**: List chip and MELF parts with a via in a pad. The assembly documents contain an agreed criterion for them.

## Common Pitfalls, Myths & Trade-offs

<!-- rule: VFP-29 -->
### Copper Fill: Better Solder Joint, Weaker Microvia
- **Action**: Decide on copper fill by the failure that limits the product. Fill microvias in BGA pads where solder joint life is critical. Leave surface microvias unfilled where no solder joint sits on them.
- **Limit / Target** (rule of thumb): See the ranking.
- **Conditions**: Copper-filled microvias fail by corner cracks. The solder joint suffers from voids over open vias (VFP-30).
- **Exceptions / Trade-offs**: The same source supports both sides, and its judgment of copper fill comes from a time when the process was new. If both the joint and the via are critical, use copper fill and prove the via with a thermal cycling test. A cap on a single microvia neither helps nor harms if the process is sound. Stacking and life data are in [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md).
- **How to Check**: Each copper-filled microvia is in a pad or has another written reason, such as stacking. For critical products the fab shows cycling data of its copper-filled microvias.

| Microvia | Life of the via | Voids in the solder joint above |
| :--- | :--- | :--- |
| Surface, no fill | Best | About four times those without a via, in one test |
| Buried, filled by lamination resin | Second | No joint above |
| Third-party fill material | Lowest | No data |
| Copper-filled | Lowest | Almost none |

<!-- rule: VFP-30 -->
### Unfilled Vias in Pads Shorten Lead-Free BGA Life
- **Action**: Do not assume that a BGA lasts as long on open microvias in its pads as on plain pads. Test the package in use, or fill the vias with copper.
- **Limit / Target** (measured example): A 192-ball BGA with SAC solder, cycled from 0 to 100°C, lost about 36 percent of its characteristic life, see the table. The average void content of the corner and adjacent balls was about four times higher.
- **Conditions**: Characteristic life is the number of cycles at which about 63 percent have failed. The slope β describes the spread. The effect depends on the package: an 84-ball BGA had no failures in the same test.
- **Exceptions / Trade-offs**: The authors blame the voids over the conformal vias, but their failure analysis was not conclusive. Limited data suggest that lead-free joints suffer more than tin-lead joints: they void more over microvias and crack somewhat more often on the board side, where these voids are. In a model, microvias in the board under a wafer-level package, next to the solder joints, also shortened joint life, see [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md).
- **How to Check**: List lead-free BGAs with open microvias in the pads. For each, reduce the predicted life by a factor from a test of the same package. Without a test, change to copper-filled vias.

| Construction | Characteristic life (cycles) | Slope β |
| :--- | :--- | :--- |
| No via in pad | 1951 | 3.258 |
| Via in pad, conformal | 1241 | 3.086 |

<!-- rule: VFP-31 -->
### Via-in-Pad Under Drop, Bending and Thermal Cycling
- **Action**: At 0.4 mm (16 mil) pitch, choose via-in-pad by the load that matters most. For products that can be dropped, do not combine a package that has vias in its pads with a board that has them too, unless a drop test passes.
- **Limit / Target** (measured example): See the table.
- **Conditions**: Fine-pitch BGA with microvias in the package substrate and in the board. Both microvias and solder joints cracked. The source does not say whether the first name in "via / no via" is the package or the board; package first is likely.
- **Exceptions / Trade-offs**: At 1 mm (40 mil) pitch, via-in-pad by itself was no risk in cyclic bending of a 196-ball BGA. Higher loads can still crack the dielectric and then break traces and vias, so limit board bending.
- **How to Check**: Name the governing load in the requirements. Ask the package maker whether its substrate has vias in the pads. For a portable product with vias on both sides, a drop test report exists.

| Load | Result |
| :--- | :--- |
| Thermal cycling | Package with vias in pads 20 percent better than without |
| Drop | Via / no via: first failure after 148 drops. Vias on both sides: failure after 7 drops |
| Bend cycling | Vias on both sides best, then no via / via |

<!-- rule: VFP-32 -->
### Myth: The Largest Void Is the Worst
- **Action**: Judge voids by place and shape as well as by size. Look first at whether a void lies in the path of the fatigue crack.
- **Limit / Target** (measured example): Filled microvias cycled between −55 and 125°C: cracks formed after 325 cycles in samples with and without voids. 2 of 65 samples without voids degraded sooner than 22 of 29 with voids.
- **Conditions**:
  - Solder joint above a microvia: a void in the crack path does more harm than a bigger one elsewhere. Size and effect depend on part, ball size, microvia size and board thickness.
  - Inside a filled microvia: a large void with round corners cracks less easily than a small one with sharp corners, because plastic strain concentrates at sharp corners. A void can even relieve stress.
- **Exceptions / Trade-offs**: This is no permission for voids. Single-cure resin fill must be free of them (VFP-15), and acceptance limits still apply: [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md).
- **How to Check**: The void report gives position and shape, from cross-sections, not only the percentage from X-ray. Voids near the board-side interface of the ball are marked.

<!-- rule: VFP-33 -->
### Myth: The Right Fill Makes a Hole Reliable
- **Action**: Do not count on a fill with low CTE and high Tg to save a hot-running board or a weak barrel. First choose laminate, plating thickness and via size.
- **Conditions**: One source finds little data for a benefit at high operating temperature. In a model the stress in the hole wall fell with lower CTE and lower modulus of the fill, but stayed above the yield stress of copper for every fill tried.
- **Exceptions / Trade-offs**: Among fills that plate well, still prefer low CTE, low modulus and, for lead-free reflow, high Tg (VFP-14). Barrel life, and the open dispute about solder-filled holes, are in [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md).
- **How to Check**: Search the design notes for claims that the fill improves reliability. Each needs test data for this hole, laminate and fill. Resin or paste fill gives no credit toward plating or aspect ratio. The separate fab-confirmed copper-filled blind-via exception (VFP-22) follows VIA-20 in [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).

## Related Topics

- [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md): via types, drill, pad, aspect ratio, hole plating.
- [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md): BGA fanout, when fine pitch needs microvias in pads, stacked or staggered microvias.
- [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md): life and tests of holes and microvias.
- [thermal-management.md](./thermal-management.md): thermal vias, their fill, thermal relief.
- [decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md): via positions at capacitor pads.
- [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md): solder mask openings and webs.
- [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md): mask types and finishes.
- [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md): joint voids, drop and bending.

## Not Covered Here

- The largest hole that solder mask can tent: fab's design rules.
- The smallest distance from an untented via to a pad: assembler's design rules, together with the fab's limit for the mask web.
- The largest dimple in a filled via under a pad: agree on it with fab and assembler.
- What each of the IPC-4761 Types I to VII looks like: IPC-4761 itself.
- Diameter and depth limits of nonconductive fill: fab's design rules. VFP-15 has them for conductive paste only.

## Quick Review Checklist

- [ ] Every via type has a treatment that the fab offers (VFP-01)
- [ ] In reflowed pads outside heat paths, fill and plate over through-hole vias or verify a closed far-side tent on prototypes only. Require complete fill for all heat-path through-hole vias in soldered pads, including auxiliary vias within reach of converter pin solder (VFP-02, VFP-08)
- [ ] Vias in pads with resin or paste fill, heat-path vias excepted, are called out as filled, planarized and plated over, with an agreed dimple limit (VFP-03)
- [ ] No unfilled blind via sits in a BGA pad unless a test of that package meets the life target (VFP-04, VFP-30)
- [ ] For reflow, a mask web separates each adjacent open via from the pad opening. For touching vias or traces shorter than 20 mil (0.5 mm), confirm the web with the fab or plug or fill the via. Apply VFP-06 near ICs. Vias in, at or touching pads, or on shorter traces, have thermal reliefs at planes, heat paths excepted (VFP-02, VFP-05)
- [ ] Outside solder pads, vias under or close to ICs have mask over hole and ring even if plugged (VFP-06)
- [ ] Through-hole vias of production boards that need no soldering or probing are tented, plugged or filled. Those that must be closed are plugged or filled, or use qualified dry film solely against solder, moisture or flux wicking under components (VFP-07, VFP-11)
- [ ] Protect tented, covered or plugged through-hole vias on both sides. Only nonthermal prototype vias in solder pads may use a far-side tent alone (VFP-02, VFP-08)
- [ ] Outside solder pads, plug blind microvias near solder pads, under ICs or with immersion silver or OSP. Apply VFP-06 mask coverage where required. Elsewhere verify a clean mask opening, gold over nickel before mask, or a full plug or fill (VFP-09)
- [ ] Plugs that must be flat use high-solids ink, and plugs very close to pads a photoimageable one; LPI only with a second coat or where the ring takes no finish (VFP-10)
- [ ] Check fill or plug for vacuum, acid, flux or solvent, mask ink, mask or core flatness and interface material. Only the VFP-07 wicking exception permits dry film (VFP-11)
- [ ] The smallest mask-free hole is one the fab can develop clean (VFP-12)
- [ ] Conductive fill is used only where a calculation shows the need (VFP-13)
- [ ] The fill supplier confirms the reflow peak and number of cycles (VFP-14)
- [ ] Core vias without separate fill are at most 0.3 mm (12 mil) after plating, in cores of at most 0.6 mm (24 mil) or a greater thickness the fab confirmed; dense groups have separate prefill. Verify local resin volume and documented fill measurement independently (VFP-16, VFP-17)
- [ ] The notes give wrap thickness and length for each filled and plated-over via, checked against the current IPC-6012 (VFP-18)
- [ ] Each filled via type is marked "cap" or "no cap" (VFP-19)
- [ ] The fab confirmed that the fill survives its desmear and plating steps (VFP-20)
- [ ] Trace and space on layers with capped vias fit the total plated copper. The fab agreed to filled vias on heavy copper, rigid-flex, soft or unreinforced material, and surfaces where the circuit pattern imprints (VFP-21)
- [ ] Copper-filled microvias are called out as such, with span and diameter (VFP-22)
- [ ] The fab accepted the fill, wrap and dimple values in writing before routing was finished (VFP-24)
- [ ] The documents name the IPC-4761 type, each treatment group by location even at shared sizes and spans, and the fill brands or an agreement (VFP-23)
- [ ] Unfilled microvias in BGA pads are smaller than 6 mil (0.15 mm) and end on layer 2, or a test build was accepted (VFP-25)
- [ ] On immersion silver boards every filled via that reaches an outer layer is completely filled (VFP-26)
- [ ] Every copper-filled microvia is in a pad or has another written reason (VFP-29)
- [ ] The assembler knows which parts have vias in their pads, and fillet criteria are agreed for chip and MELF parts among them (VFP-27, VFP-28)
- [ ] Products that can be dropped do not have vias in the pads of both package and board at 0.4 mm (16 mil) pitch, unless a drop test passed (VFP-31)
