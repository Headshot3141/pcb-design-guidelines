# Surface Finish and Solder Mask

## When to Read This

- You must choose the finish for exposed pads and holes.
- You write the finish or solder mask line of the fabrication notes.
- The board has gold fingers, press-fit holes, wire-bond pads, a pressure-contact socket or keypad contacts.
- You must choose a solder mask: type, color, gloss, thickness, halogen-free or space-grade.
- Pads solder badly, or joints break off cleanly.

Where to start:
- Choosing a finish: FIN-01, FIN-02, then the rule for that finish.
- Writing the fabrication note: FIN-03 to FIN-06, FIN-25 to FIN-27, FIN-30.
- Card-edge contacts: FIN-20, FIN-21.
- Solder mask for a new board: FIN-25 to FIN-30.

Terms: HASL = hot air solder leveling. OSP = organic solderability preservative. ENIG = electroless nickel, immersion gold. ENEPIG = electroless nickel, electroless palladium, immersion gold. EPIG = the same without nickel. Electroplated (electrolytic) metal needs a current, electroless and immersion metal does not. Hard gold is alloyed for wear, soft gold is pure. LPI = liquid photoimageable solder mask. 1 µm = 39.4 µin (microinch), 1 mil = 1000 µin.

## Core Rules & Quantitative Guidelines

<!-- rule: FIN-01 -->
### Choosing the Finish
- **Action**: List what the finish must do: pitch, soldering steps, storage, contacts, wire bonds, press-fit, fast outer nets, environment, RoHS. Strike every finish that fails a line of the table. Of those left take one your fab and assembler run routinely. If contacts or bond pads need another finish than the soldered pads, use two (FIN-24).
- **Limit / Target** (rule of thumb): If no line of the table applies, the default is HASL for a smallest pitch of 0.5 mm (20 mil) or more, lead-free if the product must meet RoHS or any joint gets bismuth solder (FIN-06), and ENIG for finer pitch.
- **Exceptions / Trade-offs**: One source on dense boards rates thin electroplated nickel/gold (FIN-14) as lowest risk and rejects ENIG for complex boards because of black pad. Others find ENIG excellent if the fab controls its bath: this is the default, on the conditions of FIN-12. Without proof of control, use ENEPIG or thin electroplated nickel/gold.
- **How to Check**: No line of the table that applies to a pad names its finish under "Avoid".

| Need | Suitable | Avoid |
| :--- | :--- | :--- |
| Pitch below 0.5 mm, dense boards | ENIG, ENEPIG, immersion silver, thin electroplated Ni/Au | HASL (FIN-07) |
| Two reflows, or reflow plus wave | ENIG, ENEPIG, HASL; OSP within FIN-08 | Immersion tin |
| Long or uncertain storage | HASL, ENIG, ENEPIG | Immersion tin, gold directly on copper; OSP and silver without the measures in FIN-05 |
| High shock or vibration | HASL, OSP, immersion silver, each within its own rule | Electroplated Ni/Au; ENIG without a test (FIN-10) |
| Fast or RF nets on outer layers | EPIG; OSP and immersion silver within FIN-11 | Thick nickel (FIN-11) |
| Card-edge contacts, high wear | Hard gold on those contacts only (FIN-20) | Every soldering finish, except ENEPIG in the cases of FIN-20 |
| Gold wire bonding | ENEPIG, soft gold (FIN-22) | ENIG, hard gold |
| Press-fit | Immersion tin, ENEPIG, others in FIN-19 | HASL thick enough to narrow the hole |
| Air with sulfur, or hot and humid storage | ENIG, ENEPIG | Immersion silver (FIN-17), OSP (FIN-16), immersion tin (FIN-18) |
| Thick board with small holes, plus wave soldering or rework | Any but HASL | HASL, unless its solder shock fits the count in FIN-39 |
| Tight holes or traces under lasting DC bias, where moisture can get in (risk rating: [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md)) | ENIG, ENEPIG | HASL, unless this fluid and process passed a CAF test; immersion silver left bare beside another potential |
| Operation in the cold | Any finish without pure tin | Immersion or plated tin (FIN-34) |

<!-- rule: FIN-02 -->
### Properties of the Common Finishes
- **Action**: Use the table to compare finish trade-offs and find a second choice.
- **Conditions**: "ns": not stated in sources. Storage means before soldering, properly packaged. HASL, OSP, immersion silver and tin form copper-tin joints; nickel finishes form more brittle nickel-tin joints, though nickel prevents copper dissolution.
- **How to Check**: In needed columns, "No", "poor" or "ns" requires another finish, a second finish on those pads (FIN-24), or written fab confirmation.

| Finish | Flat | Storage | Fixture probing | Contact surface | Wire bond | Main risks |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| HASL | No | Excellent | Good, preferred | ns | ns | Uneven pads, bridges at fine pitch, heat shock at the fab, more ions left from the flux |
| OSP | Yes | Up to 12 months, some types less | Poor unless soldered over | No, insulating. For press-fit barrels see FIN-19 | No | Touching, heat and humidity destroy it; copper stays bare after assembly |
| ENIG | Yes | Over 12 months | Good | Excellent | Aluminum and copper wedge, not gold | Black pad, brittle joint under fast strain |
| ENEPIG | Yes | Over 12 months | ns | Excellent | Gold, aluminum, copper | Price follows palladium; hard to rework |
| Immersion silver | Yes | 12 months in special packaging | Good when soldered over, ≥ 80 mil (2.0 mm) spacing ([dft-and-bringup.md](./dft-and-bringup.md) DFT-07, DFT-15) | Usable, tarnishes | Perhaps aluminum | Tarnish, creep corrosion, planar voids, migration |
| Immersion tin | Yes | Short | ns | ns | ns | Grows into its copper, whiskers, soft |
| Electroplated Ni/Au, thin | Yes | Good | ns | Good, hard gold for wear | See FIN-22 | Price, needs a current path, brittle joint |

<!-- rule: FIN-03 -->
### Finish Callout in the Documents
- **Action**: In the fabrication notes name one finish for all exposed pads, with its specification, and any second finish with its pads. Do not leave the finish open, and do not ask for bare copper without a strong, written reason.
- **Limit / Target** (rule of thumb): Bare copper left open for more than a week oxidizes and is hard to solder.
- **Conditions**: Bare copper usually costs more than a finish, because it is not standard. IPC-6012 lists more than 25 finishes, so "gold" alone does not define one. Add the coating durability category (FIN-05). Another finish also changes how placement cameras see the fiducials ([panelization-and-board-outline.md](./panelization-and-board-outline.md)), so tell the assembler. Wording of notes: [fab-assembly-release-and-reviews.md](./fab-assembly-release-and-reviews.md).
- **How to Check**: The note gives finish type, specification with revision, thickness or "per specification", durability category, and the areas with another finish. It says whether nickel/gold means ENIG or electroplated, because their records differ.

<!-- rule: FIN-04 -->
### Finish Thickness
- **Action**: Call out the current IPC specification of the finish and let it set the thickness. Add your own number only where there is no specification.
- **Limit / Target** (standard value, confirm against the current standard revision): See the table. The IPC minimums are statistical: the mean of the measurements less four standard deviations must still reach them, on a pad of about 1.5 × 1.5 mm (60 × 60 mil).
- **Conditions**: Contact gold is in FIN-20, wire-bond gold in FIN-22, electroplated gold for soldering in FIN-14.
- **Exceptions / Trade-offs**:
  - ENEPIG palladium: the sources give a maximum of 0.15 µm in one place, 0.3 µm (12 µin) in another. Take it from the current IPC-4556.
  - Immersion tin is often quoted as 0.6 to 1.2 µm typical. The IPC minimum wins, because tin turns into a copper-tin compound in storage and enough pure tin must remain.
  - Do not call out the outdated 2005 issue of the silver specification.
- **How to Check**: Ask for the fab's X-ray fluorescence (XRF) report with mean and standard deviation, measured on a pad of the stated size. Mean − 4σ is at or above the minimum, and mean + 4σ at or below a stated maximum. For OSP ask for the coupon measurement.

| Finish | Specification | Layer | Thickness |
| :--- | :--- | :--- | :--- |
| HASL | None in the sources | Solder | 2 to 40 µm (80 to 1600 µin) typical, very uneven |
| OSP | None in the sources | Organic film | 0.1 to 0.6 µm (4 to 24 µin) typical; high-temperature types up to 1.0 µm (39 µin) |
| ENIG | IPC-4552 | Nickel | 3 to 6 µm (118 to 236 µin) |
| ENIG | IPC-4552 | Gold | At least 0.05 µm (2 µin); typical 0.075 to 0.125 µm (3 to 5 µin). A later draft (Rev A) set 1.6 to 4.0 µin (0.04 to 0.10 µm) |
| ENEPIG | IPC-4556 | Nickel | 3 to 6 µm (118 to 236 µin) |
| ENEPIG | IPC-4556 | Palladium | At least 0.05 µm (2 µin); maximum see above |
| ENEPIG | IPC-4556 | Gold | At least 1.2 µin (0.03 µm); a draft amendment set at most 2.8 µin (0.07 µm) |
| Immersion silver | IPC-4553A | Silver | 0.12 to 0.4 µm (5 to 16 µin); typical 0.2 to 0.3 µm (8 to 12 µin) |
| Immersion tin | IPC-4554 with 2011 amendment | Tin | At least 1.0 µm (40 µin); typical 1.15 to 1.3 µm (46 to 52 µin); no maximum |
| EPIG | None at the date of the source | Palladium, gold | From the supplier, for the intended use |

<!-- rule: FIN-05 -->
### Storage Time and Coating Durability Category
- **Action**: Estimate the time from board manufacture to the last soldering step, and state the matching coating durability category in the purchase documents.
- **Limit / Target** (standard value, confirm against the current J-STD-003): See the table.
- **Conditions**: Category sets sample aging before solderability testing. The category 3 definition here gives no upper storage duration or shelf-life guarantee. Assemblers commonly want over a year before assembly and over two weeks between steps.
- **Exceptions / Trade-offs**:
  - Some OSP formulations meet category 3 with 12 months of shelf life under supplier conditions. Others meet only category 1 or 2. Store cool and dry.
  - Immersion silver needs airtight packaging, and special packaging for 12 months.
  - Immersion tin cannot be made thicker to store longer: the reaction stops when the copper is covered.
  - Category 3 can bring difficulty, extra cost or delay.
- **How to Check**: Verify order category and qualified finish life under actual packaging and storage. Check planned and actual age through last soldering. If planned storage exceeds qualified life, shorten it, change finish or obtain longer qualification. For over-age stock require evidence of continued solderability. Without evidence leave shelf life unverified.

| Category | Storage before soldering | Heat exposure |
| :--- | :--- | :--- |
| 1, minimum | Up to 30 days | Minimum |
| 2, average | Up to 6 months | Moderate |
| 3, maximum | Over 6 months | Possibly severe |

<!-- rule: FIN-06 -->
### Leaded or Lead-Free Finish
- **Action**: Decide first whether the product must meet RoHS. If so, or if any joint gets bismuth solder, order a lead-free finish. For RoHS also qualify every component, the solder and the solder mask as compliant. "HASL" alone often means tin-lead, so write the alloy type.
- **Conditions**: Leaded HASL is often the cheapest, lead-free slightly dearer: compare prices. Lead-free HASL alloys include tin-copper, tin-silver-copper, tin-copper-nickel and tin-copper-nickel-germanium.
- **Exceptions / Trade-offs**:
  - Outside RoHS, as on non-commercial prototypes, tin-lead HASL is acceptable. Most labs with lead-free solder accept it, and lead-free solder can go on top. But such mixed joints with tin-silver-copper are less reliable than matched ones, so match finish and solder on products that must last: [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md).
  - Do not put bismuth solder on tin-lead HASL, not even in a second step or rework. Lead in the joint can form an alloy that melts at 96°C, and the joint may fall apart at high service temperature: [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md).
  - Lead-free HASL runs hotter: include that step when you choose the laminate ([laminate-selection.md](./laminate-selection.md)) and the mask (FIN-29).
- **How to Check**: RoHS yes or no is written down. If yes, finish, parts list, solder and mask have a statement of compliance. No board with bismuth solder in any step has tin-lead HASL.

<!-- rule: FIN-07 -->
### HASL and Pitch
- **Action**: Use HASL only where the smallest pad pitch is 0.5 mm (20 mil) or more. Choose a flat finish for finer pitch.
- **Limit / Target** (fab capability): HASL is proven for lead pitches down to 0.5 mm. Below that, assembly is difficult or impossible.
- **Conditions**: The solder height varies widely (FIN-04). At 0.5 mm and above that does little harm: the paste is 0.1 to 0.2 mm (4 to 8 mil) thick, melts together with the HASL solder and levels itself. Below it, uneven pads and solder bridges decide. At any pitch the hot step can plug vias, warp the board and shift its dimensions.
- **Exceptions / Trade-offs**: "HASL is too uneven for surface-mount parts" is a myth above this pitch, unless the coating is grossly out of specification.
- **How to Check**: Sort the parts list by pitch. With HASL, no part is below 0.5 mm.

<!-- rule: FIN-08 -->
### Number of Soldering Steps
- **Action**: List all reflows, wave, selective soldering and rework. For each pad or barrel count prior exposures and qualify through its own soldering step.
- **Limit / Target** (rule of thumb): Table counts the assembly sequence. A hole soldered in the final wave after two reflows sees two prior exposures and three operations through soldering. Track board solder shocks separately against qualification (include HASL, FIN-39).
- **Conditions**: Finishes without nickel let copper and coating react or oxidize with every step. Holes that are soldered last, on thick boards or on heavy ground planes, suffer most.
- **Exceptions / Trade-offs**: Older guidance cautions against OSP for complex boards or two soldering steps. Use the newer conditional count below.
- **How to Check**: Verify the sequence. For OSP and immersion finishes request an assembly trial showing full wetting and hole fill after the final step.

| Finish | Assembly sequence |
| :--- | :--- |
| HASL | No limit stated; the coating itself has used up one heat cycle of the board |
| OSP, high-temperature type | Two reflows plus one wave, if well coated, stored cool and dry and not overheated. Test hole fill on mixed boards 2.36 mm (93 mil) thick or more |
| Immersion tin | One side only by default. Reflow of the first side uses up the thin tin on the other |
| Immersion silver | Said to do better than tin on the second side, but without firm data. Ask for a trial |
| ENIG, ENEPIG | No limit stated; the nickel protects the copper |
| Gold directly on copper | Not for several heat steps |

<!-- rule: FIN-09 -->
### Lead-Free Wetting and Loss of Copper
- **Action**: With lead-free solder, expect less spreading and more copper dissolved than with tin-lead. Choose a gold-topped finish or another flux where solder must reach the pad corners. Choose a finish with a nickel barrier where copper has long contact with molten solder.
- **Conditions**: On bare copper or OSP pads the corners may stay uncovered. On through holes the pad and fillet on the side away from the solder source may be incomplete. The main cause is the higher surface tension of the tin-rich alloys, not the longer heating. Copper loss matters most in plated holes. How much is lost, and in which steps: [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).
- **Exceptions / Trade-offs**: The sources give no accept limit for uncovered pad corners. Take it from the current IPC-A-610 and agree it with the assembler. General joint criteria: [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md).
- **How to Check**: On first articles look at pad corners and at the fillets on the far side of the holes. For boards without nickel that will see wave soldering or connector rework, cross-section a hole after the last step and compare the remaining copper with the specified minimum.

<!-- rule: FIN-10 -->
### Finish for Shock, Vibration and Joint Strength
- **Action**: For products with strong shock or vibration, keep electroplated nickel/gold off the soldered pads, and use ENIG only after a shock or high-strain-rate test on that finish. Before you commit to a new finish, test it for strain rate and thermal cycling under the product's real conditions.
- **Conditions**: Solder joins to the nickel, and the nickel-tin compound is more brittle than copper-tin. ENIG joints have a good record, but a small, unpredictable share breaks cleanly at the pad under fast strain in shipping, testing and handling. The cause is not settled, and lead-free solder shows the same failure.
- **Exceptions / Trade-offs**:
  - ENEPIG has a stronger interface than ENIG and is rated the strongest joint with tin-silver-copper solder. No source shows it in shock, so test it too.
  - On OSP the joint can grow voids in long, hot operation, which matters if the product sees shock: [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md).
  - If the package pads have nickel, copper from the board pad can cross the ball and form a brittle layer on the package side. Nickel on the board makes this less likely. Test both choices.
- **How to Check**: Read the shock and vibration requirement. If there is one, the soldered pads do not have electroplated nickel/gold, and a test report exists for the chosen finish with the real package. Look for clean breaks between pad and joint.

<!-- rule: FIN-11 -->
### Finish on Fast and RF Outer Traces
- **Action**: Check nickel coverage on fast and RF outer nets. Prefer nickel-free trace finishes or apply mask before ENIG or ENEPIG so only pads receive nickel.
- **Conditions**: Mask before ENIG or ENEPIG leaves covered traces copper. On open traces, high-frequency surface current encounters lossy nickel. In the measurement quoted by these sources, differential pairs lost far more than single lines. Values per inch: [high-speed-materials-and-loss.md](./high-speed-materials-and-loss.md).
- **Exceptions / Trade-offs**:
  - Nickel at the thin end of the 3 to 6 µm range hurts less, but do not go below the minimum.
  - Nickel-free choices are OSP, immersion silver and EPIG. EPIG can also be soldered, used as a contact and bonded with gold wire, and suits very fine pitch, where nickel would narrow the gaps between pads.
  - An open trace gets no solder: OSP copper oxidizes (FIN-16), bare silver tarnishes, creeps and can migrate (FIN-17). Cover it with mask where you can. Default: OSP or silver there only in a dry, clean environment.
  - HASL has no nickel layer, but on single lines at 10 GHz tin-lead HASL lost almost as much as ENIG.
  - Electroplated nickel/gold over the whole outer layer covers the traces too, masked or not.
  - Solder mask changes the trace impedance: [impedance-control.md](./impedance-control.md).
- **How to Check**: Map plating sequence and coverage on all fast and RF outer nets. Check open copper for environmentally suitable OSP, silver or EPIG, or include its finish in the loss budget. Include nickel/gold under mask in that budget too.

<!-- rule: FIN-12 -->
### ENIG
- **Action**: Use ENIG for flat, fine-pitch pads that also need long storage, good probing or a contact surface. Order it to the current IPC-4552, from a fab that can show control of its nickel and gold baths.
- **Conditions**: Thickness is in FIN-04. ENIG wets very well. Its flat pads can reduce tombstoning and improve assembly yield. It protects the copper from the solder and strengthens plated holes if the nickel is free of defects ([plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md)). It needs no current path. Known fault: black pad (FIN-35).
- **Exceptions / Trade-offs**:
  - It costs more than the simple finishes (FIN-15) and is hard to rework.
  - With tin-lead solder it gave more voids over via-in-pad microvias than immersion silver or OSP: [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md).
  - The baths are hot and slow, so mask and laminate must stand them (FIN-28).
- **How to Check**: The fab shows its XRF report, nickel corrosion check against the chart in the current IPC-4552, and bath control records. If it cannot, choose another fab or finish.

<!-- rule: FIN-13 -->
### ENEPIG
- **Action**: Use ENEPIG when one finish must serve soldering, wire bonding and contacts, or when joint strength matters more than price. Order it to the current IPC-4556.
- **Conditions**: Thickness is in FIN-04. Ask for no more gold than that, except for wire-bond gold agreed with the fab (FIN-22). ENEPIG suits fine pitch, press-fit, membrane and steel-dome contacts, and connectors with low or zero insertion force. The palladium keeps the nickel away from the gold, which lowers the black pad risk.
- **Exceptions / Trade-offs**: It costs more than ENIG. One source finds that it sometimes solders a little less well, another calls its joint with tin-silver-copper solder the most robust. Run a wetting trial with your paste. "Solves black pad" is too strong: too long in the gold bath corrodes the nickel here too.
- **How to Check**: The note cites IPC-4556 and no private gold thickness, except wire-bond gold agreed with the fab. The fab reports three layers by XRF.

<!-- rule: FIN-14 -->
### Electroplated Nickel/Gold on Soldered Pads
- **Action**: If you solder to electroplated nickel/gold, keep the gold thin, over a complete nickel layer. Keep contact and wire-bond gold off soldered pads.
- **Limit / Target** (rule of thumb):
  - Gold: more than 5 µin (0.13 µm), so that it has no pores, and at most 10 µin (0.25 µm), so that the joint does not turn brittle.
  - Nickel: at least 100 µin (2.5 µm). One sample note for dense boards asks for 150 to 200 µin (3.8 to 5.1 µm).
  - Gold in the finished joint: below 2 percent by weight is held to be safe.
- **Conditions**: Finer pitch means less solder, so the same gold gives a higher share: [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md).
- **Exceptions / Trade-offs**: Reported limits for gold in the joint run from 2 to 10 percent; one study saw no harm from 30 to 230 µin (0.76 to 5.8 µm). Another source advises against soldering to it at all, but means the thick version (0.5 to 1.5 µm of gold). The default is the low limit. Palladium between nickel and gold does no harm. Not for strong shock (FIN-10). It pays where rejects cost more than the finish.
- **How to Check**: The note gives a range for gold with a maximum, not only a minimum. The XRF report shows it on the smallest soldered pads. Beta backscatter or XRF can measure gold to about 1 µin on 5 mil (0.13 mm) pads.

<!-- rule: FIN-15 -->
### Cost of the Finish
- **Action**: Choose among the common finishes for technical reasons. Let the price decide only when electroplated or electroless gold comes in.
- **Limit / Target** (typical values, one cost model): See the table. Percent of the total board cost, compared with tin-lead HASL.
- **Conditions**: The cheapest finish differs by fab. HASL is often the lowest offer, although the model puts OSP lower.
- **How to Check**: Quote two finishes, and compare the difference with the value of the parts on the board.

| Finish | Change in total board cost |
| :--- | :--- |
| OSP | −3% |
| HASL, tin-lead | 0% |
| Immersion silver | +1% |
| Immersion tin | +3% |
| ENIG | +7% |
| Electroless gold | +23% |

<!-- rule: FIN-16 -->
### OSP
- **Action**: Prefer OSP for inexpensive soldered boards assembled promptly with little handling. Default to high-temperature OSP for any lead-free profile, even one reflow. Solder fixture pads. Use another finish on contacts except press-fit barrels (FIN-19).
- **Limit / Target** (rule of thumb): OSP decomposition temperature must far exceed peak. Lead-free at 260°C exceeds tin-lead at 225°C by 35°C.
- **Conditions**: Flux or molten solder penetrates the insulating film. Touch or misprint solvents can damage it. Fabs often apply it last, after electrical test, routing and separation. Let boards settle at room temperature and controlled humidity before packing to avoid moisture discoloration.
- **Exceptions / Trade-offs**:
  - Despite its flatness, OSP is uncommon for fine pitch or high-aspect-ratio holes. Limits unspecified, so run trials.
  - Unsoldered copper oxidizes after assembly. Keep RF probe windows free of solder and paste under FIN-11 and [dft-and-bringup.md](./dft-and-bringup.md) (DFT-13, DFT-15).
  - Assembled lead-free OSP boards are harder to rework.
- **How to Check**: Check high-temperature designation for any lead-free cycle, decomposition margin and assembler confirmation of misprint solvent compatibility. Verify solder on fixture pads. No OSP alone on fixture pads, keypads or contacts except FIN-19 press-fit barrels.

<!-- rule: FIN-17 -->
### Immersion Silver
- **Action**: Use immersion silver for flat, solderable, nickel-free pads. Leave silver bare only on fiducials, press-fit holes and FIN-11 open fast traces.
- **Conditions**: Handling-sensitive, often applied last like OSP (FIN-16). Use an anti-tarnish overlay.
  - Use oversized mask openings. If [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md) requires mask-defined pads, change finish.
  - Print full-pad paste except on windowed exposed pads and pads soldered in another documented step (e.g. wave). Flux alone is no further exception. See [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md) (SOL-07, SOL-33).
  - Paste and reflow production fixture pads unless another documented step solders them. Space them ≥ 80 mil (2.0 mm) apart, by default edge to edge. Keep RF probe windows free of paste and solder, outside fixture coverage (FIN-11, [dft-and-bringup.md](./dft-and-bringup.md) DFT-07, DFT-13, DFT-15).
  - Fill selected vias completely per [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md).
- **Exceptions / Trade-offs**:
  - Airborne sulfur tarnishes silver, defeating weak no-clean flux. Avoid polluted, hot or humid storage and assembly.
  - Moisture and residue can grow bridges from bare silver to other conductors at different potentials, including silver pads, even under mask. See [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md).
  - Rows of tiny voids above pads have caused field failures, probably from the fab's silver bath.
- **How to Check**: Overlay CAM mask and paste with fixture targets. Verify openings, coverage, spacing and bare RF windows. Have the assembler confirm complete solder coverage on windowed and other-step pads. Where paste is required, confirmed omission fails even with silver-specific approval and full solder coverage. Record both separately. Uncertain applicability or evidence stays unverified. Check airtight bags on arrival. Verify the fab's soldered sample-pad cross-sections show no line of voids above the pad.

<!-- rule: FIN-18 -->
### Immersion Tin
- **Action**: Consider immersion tin for compliant pins (FIN-19) and prompt one-sided assembly. Order it to IPC-4554 with its 2011 amendment.
- **Conditions**: Flat, lead-free immersion tin (FIN-04) solders like HASL when fresh. A brittle copper-tin compound consumes tin during room-temperature storage and each heat step, impairing wetting.
- **Exceptions / Trade-offs**: Two sources favor its smoothness and solderability. Others limit it to cheap, short-lived products or one-sided assembly. One rejects pure tin for whisker risk. The default is conservative. For plated tin, pore-free nickel separates copper from tin. Whiskers: [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md). Pure tin also fails in the cold (FIN-34).
- **How to Check**: Storage time and soldering steps fit FIN-05 and FIN-08. The compound can falsify a thickness reading, so ask how the fab separates pure tin from it.

<!-- rule: FIN-19 -->
### Finish in Press-Fit Holes
- **Action**: Mark press-fit holes for the fab. Consider friction and match finish, finished hole size and tolerance to the connector maker's specification.
- **Conditions**: Candidate barrel finishes include OSP copper (FIN-16 exception), tin, gold, silver and tin-lead. Use only finishes the connector maker accepts or has qualified by testing for that hole. Pressing scrapes thin oxides off pin and barrel. See [connectors-press-fit-and-hardware.md](./connectors-press-fit-and-hardware.md) for holes and keepouts.
- **Exceptions / Trade-offs**: HASL and thick plating can narrow barrels or bulge at entry, spoiling contact. OSP and immersion finishes barely affect diameter.
- **How to Check**: Check the drawing against the connector specification for finish, final diameter and tolerance after finishing. For HASL or thick plating, measure sample holes after finishing and again after reflow. Measure insertion force on a sample.

| Finish in the hole | Friction and use |
| :--- | :--- |
| Tin-lead, plated and not reflowed | Low, lubricates the pin. Preferred for backplanes that may contain lead; spares the board the heat of HASL |
| Gold over nickel, ENEPIG | Low, ENEPIG slightly lowers the force |
| Immersion or plated tin | High friction. Immersion tin suits compliant pins. One source prefers electroplated tin for lead-free press-fit backplanes. If soldering, keep tin out from under mask to prevent melting and lifting (FIN-30) |
| OSP on copper | High force, copper is one of the least slippery surfaces |
| Immersion silver | Subject to connector approval, friction not stated |

<!-- rule: FIN-20 -->
### Gold on Card-Edge Contacts and Sliding Contacts
- **Action**: Plate card-edge fingers and other often-mated contacts with hard gold over low-stress nickel. Take both thicknesses, board thickness, bevel and tolerances from the mating connector's maker.
- **Limit / Target** (rule of thumb): If the maker gives nothing, use at least 30 µin (0.76 µm) hard gold over at least 200 µin (5.1 µm) low-stress nickel.
- **Conditions**: Nickel makes the contact last longer and keeps copper out of the gold. State the gold type (classic callout: MIL-G-45204 Type II, confirm it is current) and let the fab name the alloy. Sources differ: 0.2% cobalt, or about 3% nickel, chromium or iron.
- **Exceptions / Trade-offs**:
  - Never solder to this thick contact gold (FIN-14).
  - Exclude alkaline sulfite gold from edge fingers because it wears poorly (FIN-40).
  - Mate gold with gold, never with tin: [connectors-press-fit-and-hardware.md](./connectors-press-fit-and-hardware.md).
  - Connectors with low or zero insertion force and keypad domes also work with ENEPIG.
  - Use a card edge for fast or RF signals only with a connector made for it, such as SFP or PCIe.
  - Give contact gold and its nickel in µin: the same figures in µm ask for about 40 times too much.
- **How to Check**: Compare the note with the connector drawing: gold type, gold and nickel minimum, bevel, board thickness with tolerance. All other copper keeps its distance from the edge: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).

| Case | Gold, hard unless noted | Nickel below |
| :--- | :--- | :--- |
| Non-military edge contacts | 25 to 50 µin (0.64 to 1.27 µm) | Low-stress |
| Military (MIL-STD-275, old) | 50 to 100 µin (1.27 to 2.54 µm) | At least 200 µin (5.1 µm), low-stress |
| One cost model | At least 30 µin (0.76 µm), type not stated | At least 100 µin (2.5 µm) |
| Socket pads, example | At least 20 µin (0.51 µm), type not stated | Not stated |
| BGA sites, survey question only. Soldering unspecified. Exclude from soldered lands (FIN-14) | 30 µin (0.76 µm), type not stated | Not stated |
| Tolerance, automatic tab plating | 40 ± 2 µin (1.02 ± 0.05 µm) | – |
| Tolerance, manual plating | 40 ± 10 µin (1.0 ± 0.25 µm) | – |

<!-- rule: FIN-21 -->
### Current Path and Place for Electroplated Fingers
- **Action**: Give every electroplated contact an electrical connection for the plating current. Tie the edge fingers together with a bus bar, and put all fingers at the board edge so that the fab can use its tab plating line.
- **Limit / Target** (typical values, one cost model): See the table: percent added to the board cost, with at least 30 µin (0.76 µm) gold over at least 100 µin (2.5 µm) nickel.
- **Conditions**: On a tab line only the edge dips into the bath. Gold on sites inside the board needs extra resist steps (selective plating) and costs more than twice the extra of tab plating. The amount of gold follows from thickness × area. Panel layout, spacing and rotation of finger boards, and the chamfer: [panelization-and-board-outline.md](./panelization-and-board-outline.md).
- **Exceptions / Trade-offs**: ENIG, ENEPIG and all immersion finishes need no connection.
- **How to Check**: In the CAM data every electroplated finger connects to the bus bar. The fab says where it wants the bus bar and how it is removed, and confirms the current path of gold sites inside the board. In assembly the fingers stay clear of solder, flux and hands: [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md), [prototype-bring-up-and-rework.md](./prototype-bring-up-and-rework.md).

| Layers | Tab plating | Selective plating |
| :--- | :--- | :--- |
| 2 | +21% | +50% |
| 4 | +12% | +29% |
| 6 | +8% | +20% |
| 8 | +6% | +15% |
| 10 | +5% | +11% |
| 12 | +4% | +9% |

<!-- rule: FIN-22 -->
### Finish for Wire-Bond Pads
- **Action**: Match the finish to wire metal and bonding method, and agree the gold thickness with the company that bonds. Use soft, pure gold (99.99%) for gold wire, never hard gold.
- **Limit / Target** (typical values): See the table.
- **Conditions**: The nickel of ENIG creeps through thin immersion gold, and gold wire then no longer holds. Palladium or thick gold stops it. For aluminum wedge bonds the opposite holds: thick gold can cause voids.
- **Exceptions / Trade-offs**: ENEPIG gold of 4 to 8 µin gives the bonder more margin, but it lies above the draft limit for immersion gold (FIN-04) and needs a modified bath. Agree it with the fab in writing. Immersion silver may work for aluminum wire.
- **How to Check**: The assembly drawing names wire metal and method, and the finish appears in that row of the table. Ask the bonding company for trial bonds on boards from the real fab, also after storage.

| Wire and method | Finish | Gold |
| :--- | :--- | :--- |
| Aluminum, ultrasonic wedge at room temperature | ENIG, ENEPIG, or a gold flash on nickel | Very thin |
| Copper, wedge | ENIG, ENEPIG | As in FIN-04 |
| Gold, thermosonic | ENEPIG | At least 1.2 µin (0.03 µm); 4 to 8 µin (0.1 to 0.2 µm) for more margin |
| Gold, thermosonic | Electroplated soft gold over several µm of nickel | 0.5 to 1.5 µm (20 to 59 µin) |
| Gold, on pads that are also soldered | Electroless soft gold on top of ENIG | Thinner than electroplated, because it is more even; costly |
| Die attach | Pure soft gold, 60 to 90 Knoop (MIL-G-45204 Types I and III, confirm) | Not stated |

<!-- rule: FIN-23 -->
### Pressure Contacts of LGA Sockets
- **Action**: Finish the lands under a solderless LGA socket with electroplated gold over electroplated nickel, often hardened, which makes the contact last longer. Test any other finish for lasting contact first.
- **Limit / Target** (typical values): One sample note asks for at least 20 µin (0.51 µm) of gold on socket pads. The socket maker's value goes first.
- **Conditions**: Only for sockets that press on the board. Soldered LGA packages get a soldering finish.
- **How to Check**: The socket drawing names finish and thickness. The lands are listed as a selective gold area (FIN-24) and the fab confirms their plating current path (FIN-21).

<!-- rule: FIN-24 -->
### Two Finishes on One Board
- **Action**: Apply hard or thick gold only to the contacts that need it, and give the soldered pads their own finish. Mark both areas on a drawing layer.
- **Conditions**: Selective gold is usually combined with OSP. Extra resist opens only the gold sites, which get nickel and gold before the outer layer is etched. Selective gold and OSP each replace HASL. Gold over the whole board is rare: too dear.
- **Exceptions / Trade-offs**: Fingers plated on a tab line can follow after mask and HASL.
- **How to Check**: The drawing shows each gold area with its thickness. No area carries two finishes and no pad is without one. The fab confirms the order of the steps.

<!-- rule: FIN-25 -->
### Solder Mask Type
- **Action**: Specify liquid photoimageable (LPI) solder mask to IPC-SM-840 for rigid boards. Cover the traces with it, and leave copper open only on purpose (soldering, contact, probing).
- **Conditions**: LPI gives excellent coverage, resolution and alignment. Liquid masks are over 98 percent of use. Performance class: [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md). Demands beyond IPC-SM-840 need a written agreement with the fab. Openings and webs: [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md).
- **Exceptions / Trade-offs**: Screen-printed mask, cured by UV or heat, is enough for simple boards without fine features. Dry film is a specialty (FIN-37). Flexible circuits need a mask or coverlay made for flex, even if they never move in use: [flex-materials-and-coverlay.md](./flex-materials-and-coverlay.md).
- **How to Check**: The note says LPI, the standard with class, color and both sides. For a flex or rigid-flex board it names the flexible material.

<!-- rule: FIN-26 -->
### Solder Mask Thickness
- **Action**: On surface-mount boards state a maximum thickness, and a minimum where the mask must protect. Have it measured where it is thinnest, usually at the corner of a trace.
- **Limit / Target** (typical values): One example note asks for 25 µm ± 10 µm (0.6 to 1.4 mil). The sources give no general maximum: agree it with assembler and fab.
- **Conditions**: Too thick a mask makes small parts stand up in reflow, leaves open joints in wave soldering and disturbs paste printing (too much paste, solder balls). Flip chips and fine pitch need the tightest limit.
- **Exceptions / Trade-offs**: Mask over fast outer traces is part of the impedance: [impedance-control.md](./impedance-control.md).
- **How to Check**: Cross-section a coupon: thickness at the trace corner at or above the minimum, on the flat copper next to fine-pitch pads at or below the maximum.

| Aim | Mask thickness |
| :--- | :--- |
| Paste printing, small parts, flip chip | Thinner |
| UL 94 flammability | Thinner, on thicker laminate |
| Closely spaced traces, no crevices | Thinner |
| Cover of tall outer copper | Thicker |
| Resistance to the ENIG bath | Thicker may help |

<!-- rule: FIN-27 -->
### Solder Mask Color and Gloss
- **Action**: Order green mask unless you have a reason for another color. On prototypes and all boards you may have to debug use green, yellow or red, not black, blue or white.
- **Conditions**: Under black, blue and white mask the traces are very hard to see. A color not loaded in the fab's machine often costs extra, and so does silkscreen that is not white. Clear mask exists too.
- **Exceptions / Trade-offs**: In production any color is allowed. Pigment is a general source of chlorine, so check colored masks for low-halogen products (FIN-29). Mask comes glossy, semigloss, satin or matte. Satin or matte can reduce solder balls.
- **How to Check**: The quote has no surcharge for color, or you accept it. On a prototype you can follow outer traces by eye.

<!-- rule: FIN-28 -->
### Mask, Finish and Silkscreen as One Set
- **Action**: Have the fab confirm that solder mask, finish and silkscreen ink are qualified together, and again if one changes.
- **Conditions**: Most finishes go on after the mask, so the mask must survive the bath. The failure is a mask that breaks down over traces or lifts at the edge of openings.
- **How to Check**: The fab names mask and ink and states that they are qualified with this finish. First articles pass a tape test, with sound edges at the openings. Silkscreen printed before the finish has survived it; printed after HASL it holds on a surface without flux residue.

| Finish | Effect on the mask |
| :--- | :--- |
| ENIG, ENEPIG | Hot, long baths; attack differs from bath to bath. Too strong a microetch undercuts the mask |
| Immersion tin | As ENIG |
| Immersion silver | One source says it may attack the edge of the mask, another calls it harmless. Ask |
| OSP | Very little |
| HASL | Heat; more with lead-free solder, which is also harder to clean off |

<!-- rule: FIN-29 -->
### Mask for Lead-Free and Halogen-Free Boards
- **Action**: For lead-free assembly qualify mask for repeated soldering at your peak. For a halogen-free claim specify limits and test method for mask and laminate.
- **Limit / Target** (standard value, confirm against the current standard revision): Halogens in cured mask, see the table.
- **Conditions**: The sources put lead-free soldering 10 to 35°C above tin-lead, depending on the process. Too much heat makes the mask brittle, discolors, cracks or loosens it. Most fabs also require the mask to meet RoHS.
- **Exceptions / Trade-offs**: "Halogen-free" does not mean zero. Masks usually contain no bromine, but often chlorine from pigment and resin. Laminate limits: [laminate-selection.md](./laminate-selection.md).
- **How to Check**: For lead-free assembly, verify mask data sheet testing covers peak and step count. Inspect a board after all steps for cracks, color change and lifting. Independently, for a halogen-free claim compare the cured-mask report with the specified limits below.

| Specification | Chlorine | Bromine | Sum |
| :--- | :--- | :--- | :--- |
| IEC 61249 | under 900 ppm | under 900 ppm | under 1500 ppm |
| JPCA-ES-01-1999 | under 900 ppm | under 900 ppm | not stated |

<!-- rule: FIN-30 -->
### Solder Mask Only Over Bare Copper
- **Action**: Specify solder mask over bare copper (SMOBC). Allow no tin, solder, or their residue under the mask.
- **Conditions**: Tin and solder melt under the mask in assembly. The mask comes loose, solder runs and shorts, and dirt collects in the gap. Mask also sticks badly to tin and to the copper-tin compound. The board must be clean and dry before coating.
- **Exceptions / Trade-offs**:
  - Clean gold over nickel is accepted.
  - Backplanes that are never soldered may have tin or tin-lead on the traces.
  - Plated and reflowed tin or tin-lead is still possible on simple boards without mask over the plating.
- **How to Check**: The note says "solder mask over bare copper", or "over bare copper or gold/nickel". On a cross-section of a masked trace there is no tin or solder layer between copper and mask.

<!-- rule: FIN-31 -->
### Mask Over Thick Outer Copper
- **Action**: Tell the fab the finished height of the outer copper, plating included, and ask how it covers tall trace edges.
- **Conditions**: Thin mask may not cover tall copper. Curtain coating skips areas when the circuit is too high for its settings. Screen printing and spraying need enough ink too. The sources give no height limit.
- **How to Check**: Cross-section the tallest traces and measure the mask at the corner (FIN-26). Look along the trace edges for bare copper.

<!-- rule: FIN-32 -->
### Mask for Special Uses
- **Action**: If the product falls into a group of the table, add the extra requirement to the mask note.
- **Limit / Target** (standard value, confirm against the current issue): See the table.
- **Conditions**: A UL 94 rating of a mask holds only for the base material, construction and thickness that were tested. Most masks contain no flame retardant.
- **Exceptions / Trade-offs**: The outgassing limits apply to every material on space hardware, not only the mask. The NASA list also contains materials that failed, so being on the list proves nothing.
- **How to Check**: For each group that applies, a certificate or test report names the mask, the base material and the value.

| Product | Extra requirement |
| :--- | :--- |
| Must have a flammability class | UL 94 rating of the mask on your laminate and construction |
| Space hardware | Total mass loss at most 1.0%, collected volatile condensable material at most 0.10%, from the NASA list or an independent laboratory |
| Substrate that becomes part of a chip package | JEDEC tests in addition to IPC, a robust mask with low moisture uptake |
| Will be conformal coated | Mask surface qualified for adhesion of the coating: [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md) |

<!-- rule: FIN-33 -->
### New Mask or New Fab
- **Action**: Before you raise volume with another solder mask or fab, run a small lot through your whole assembly process.
- **Conditions**: Test everything that touches the mask: pastes and fluxes, cleaners, all heat steps, adhesives, underfills, temporary masks and tapes. Each pair of mask and flux can leave different residues. Temporary (peelable or dissolvable) masks have no industry standard and can swell or blister.
- **How to Check**: The trial report has a result for each material, plus ionic and visual cleanliness after assembly. The fab note names the approved masks.

## Common Pitfalls, Myths & Trade-offs

<!-- rule: FIN-34 -->
### Pure Tin in the Cold
- **Action**: Do not use a pure tin finish on products that work at low temperature.
- **Limit / Target** (physical limit): Below about 13°C white tin can change into brittle gray tin, which swells and crumbles ("tin pest"). The change is strongest at −40°C.
- **Exceptions / Trade-offs**: The damage is rare, and slow near 13°C. A little bismuth or antimony counters it.
- **How to Check**: Compare the lowest operating temperature with 13°C. If it is lower for long periods, no pad, hole or contact keeps pure tin after assembly, or the tin has a stated dopant.

<!-- rule: FIN-35 -->
### Black Pad on ENIG
- **Action**: Black pad cannot be inspected out. Prevent it by the choice of fab or finish.
- **Conditions**: The gold bath attacks an uneven nickel layer too long, and the nickel under the gold corrodes. Solder then wets badly, or the joint breaks off the nickel and leaves a dark pad, often with fine cracks like dried mud. One source ties it to phosphorus in the nickel bath, another to impurities in the plating bath.
- **Exceptions / Trade-offs**: No quick test finds bad lots, and affected boards must be scrapped. One finish supplier claims that a well-run bath never produces it. With expensive parts plan as if it could.
- **How to Check**: Signs are discolored pads, higher contact resistance, intermittent opens at electrical test, and defects tied to one lot. Pull a part from a suspect board: a clean, dark, dull pad points to black pad. Then stop the whole lot and ask for the nickel corrosion report (FIN-12).

<!-- rule: FIN-36 -->
### Extra Gold "To Be Safe"
- **Action**: Do not raise the immersion gold thickness of ENIG or ENEPIG above the specification.
- **Limit / Target** (standard value from drafts, confirm against the current standard revision): Maximum 4.0 µin (0.10 µm) for ENIG and 2.8 µin (0.07 µm) for ENEPIG.
- **Conditions**: More gold means more time in the gold bath, and that is what corrodes the nickel. The 2002 issue of IPC-4552 had no maximum. Its "typical range" was often misread as the limits.
- **Exceptions / Trade-offs**: If a contact or gold wire needs more, use another process for those pads: hard or soft electroplated gold, or electroless gold (FIN-20, FIN-22).
- **How to Check**: A gold thickness written next to ENIG or ENEPIG lies inside the current specification. The only exception is wire-bond gold agreed with the fab (FIN-22).

<!-- rule: FIN-37 -->
### Dry Film Mask for Tented Vias
- **Action**: If vias must be closed against solder, flux or moisture, plan plugged or filled vias. Do not count on LPI mask to span an open hole.
- **Conditions**: LPI generally cannot tent vias. Choice of tenting, plugging or filling, and hole sizes: [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md).
- **Exceptions / Trade-offs**: One source recommends dry film for tented vias. Another counts it as a specialty: expensive, thick, laminated in vacuum, and often too weak for ENIG or immersion tin baths. Thick film over tight traces also leaves crevices that trap flux and speed up corrosion. So use dry film only if fab and assembler agree, without fine pitch, and with a finish it is qualified for. For plugging, epoxy may be better than a second pass of LPI.
- **How to Check**: Check plug or fill callouts. For dry film verify no fine pitch, finish qualification, vacuum lamination, assembler agreement and written fab consent.

<!-- rule: FIN-38 -->
### Finish and Thermal Fatigue Life
- **Action**: Do not choose between immersion silver, OSP and nickel/gold because of the thermal fatigue life of tin-silver-copper joints. Decide by wetting, first joint quality and shock.
- **Limit / Target** (measured example): Data for joints with SAC387 to SAC396 on all three finishes fall on one line (correlation 96%) over more than a factor of ten in cyclic strain.
- **Conditions**: This is about slow thermal cycling. In fast strain the finishes do differ (FIN-10).
- **How to Check**: A claim of longer joint life for a finish needs cycling data against another finish with the same part, board and solder.

<!-- rule: FIN-39 -->
### HASL and the Life of Plated Holes
- **Action**: On thick boards with small holes, count HASL as one solder shock already used, and prefer another finish if the board also faces wave soldering or rework.
- **Conditions**: The board is dipped in molten solder. Plated holes survive only a certain number of such shocks, and the solder dissolves copper at their edges. The other finishes are applied without molten solder.
- **Exceptions / Trade-offs**: One source calls HASL the only finish that harms holes, but in one cycling test it outlasted tin, and ENIG lasted longest. Nickel helps only without defects: broken nickel made holes fail sooner than none. Test data: [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md). Fluids used with HASL can also raise the risk of conductive filaments between tightly spaced holes: [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md).
- **How to Check**: The count of solder shocks, HASL included, stays within the number the board is qualified for.

<!-- rule: FIN-40 -->
### Gold, Silver and Substitutes on Contacts
- **Action**: Choose gold for contacts because it does not oxidize, not for its conductivity. Do not replace copper with silver to conduct better, or contact gold with a substitute you have not tested.
- **Limit / Target** (physical limit, bulk resistivity in µΩ·cm): Silver 1.59, copper 1.68, gold 2.2, aluminum 2.65, tin 12.6.
- **Conditions**: Gold is about 30 percent worse than copper, silver less than 10 percent better. Oxide raises the contact resistance of most metals, not of gold.
- **Exceptions / Trade-offs**:
  - 18-karat gold alloy and nickel/palladium have varying surfaces. Rhodium is hard to plate, tends to be thin and porous, and lifts.
  - Alkaline sulfite gold (180 Knoop) wears poorly despite exceeding ordinary hard gold (150 Knoop) in hardness. Exclude it from edge connectors (FIN-20).
  - The old MIL-STD-275 banned plated silver. Immersion silver as a soldering finish (FIN-17) is another matter.
  - Hard gold on everything is no upgrade: it is dear, makes solder joints brittle and in rare cases causes corrosion.
- **How to Check**: Check FIN-20 exclusions. Unless using its hard gold, test wear and contact resistance through the planned mating count.

<!-- rule: FIN-41 -->
### Gold Directly on Copper and Other Rare Finishes
- **Action**: Do not order gold directly on copper for soldered pads. Accept it only for boards that are assembled soon, with one heat step, after a solder trial.
- **Conditions**: Gold and copper mix even at room temperature. The surface discolors, and one source finds the compound brittle and hard to solder.
- **Exceptions / Trade-offs**: Another reports immersion gold on copper that still soldered after more than 3 years, yet advises against long storage. The default is the cautious side. Electroless palladium alone (0.1 µm, 4 µin) worked in the 1990s and gave way to immersion silver because of its price.
- **How to Check**: Any note with "gold" names what lies under it: nickel, or palladium for EPIG. If neither is named, ask the fab.

## Related Topics

- [high-speed-materials-and-loss.md](./high-speed-materials-and-loss.md): trace loss by finish
- [impedance-control.md](./impedance-control.md): mask and coating
- [laminate-selection.md](./laminate-selection.md): halogen limits, UL 94, heat, drying
- [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md): copper lost in holes
- [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md): tenting, plugging, filling, voids
- [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md): copper beside card-edge contacts
- [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md): mask openings, webs, mask-defined pads
- [connectors-press-fit-and-hardware.md](./connectors-press-fit-and-hardware.md): press-fit holes, contact metals, LGA sockets
- [panelization-and-board-outline.md](./panelization-and-board-outline.md): finger boards, chamfer, fiducials
- [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md): profiles, stencil, bismuth solder, gold fingers
- [prototype-bring-up-and-rework.md](./prototype-bring-up-and-rework.md): gold fingers in rework
- [dft-and-bringup.md](./dft-and-bringup.md): test pads by finish
- [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md): gold in small joints, voids, shock
- [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md): hole life by finish
- [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md): CAF, tin whiskers, silver migration, conformal coating
- [flex-materials-and-coverlay.md](./flex-materials-and-coverlay.md): mask and coverlay
- [flex-fabrication-and-terminations.md](./flex-fabrication-and-terminations.md): flex terminations
- [fab-assembly-release-and-reviews.md](./fab-assembly-release-and-reviews.md): wording of notes
- [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md): IPC-SM-840 classes, joint criteria

## Not Covered Here

- Layout, board thickness, bevel and tolerance of card edges: use the connector maker's drawing.
- Current limits of the finish specifications: the sources know IPC-4552 of 2002, IPC-4553A of 2009, IPC-4554 of 2007 (amended 2011) and IPC-4556 of 2013, but only drafts of IPC-4552 Rev A and the IPC-4556 amendment. Use the current issues.
- A maximum for solder mask thickness, and the copper height a mask covers: ask the assembler and the fab.
- Limits for OSP by pitch or hole aspect ratio: use the OSP supplier's data sheet and an assembly trial.

## Quick Review Checklist

- [ ] No need of the board has the chosen finish under "Avoid" (FIN-01)
- [ ] Note finish, specification, durability category and any second finish and area. Compare planned and actual age through last soldering with qualified life under actual packaging and storage. Require solderability evidence for over-age stock (FIN-03, FIN-05)
- [ ] Thickness follows the current IPC specification where one exists; the fab reports measured values: XRF, for OSP the coupon (FIN-04)
- [ ] RoHS yes or no is written down; if yes, finish, parts, solder and mask are declared compliant. The HASL alloy is stated, lead-free for RoHS or any bismuth solder (FIN-06)
- [ ] With HASL, no part has a pitch below 0.5 mm (FIN-07)
- [ ] Finish proven through each site's soldering step. Separate board shock count checked (FIN-08, FIN-39)
- [ ] With shock or vibration: no electroplated nickel/gold on soldered pads, and a test report for the finish (FIN-10)
- [ ] Fast and RF outer nets use suitable OSP, silver or EPIG on open copper or budget finish loss. Include nickel/gold under mask. Exclude RF windows from paste, solder and fixture coverage (FIN-11, FIN-16, FIN-17)
- [ ] An ENIG fab has shown thickness, nickel corrosion check and bath control (FIN-12)
- [ ] Soldered electroplated gold is above 5 and at most 10 µin, over at least 100 µin nickel (FIN-14)
- [ ] Lead-free OSP is high-temperature. Solder fixture pads. No OSP alone on contacts or keypads except press-fit barrels (FIN-16, FIN-19)
- [ ] Immersion silver has airtight bags, oversized mask openings and full-pad paste. Verify complete solder coverage for windowed exposed pads and other solder steps. Flux alone cannot satisfy required paste. Fixture pads are soldered and ≥ 80 mil (2.0 mm) apart, by default edge to edge. Only fiducials, press-fit holes and FIN-11 open fast traces may remain bare (FIN-17)
- [ ] Press-fit holes are marked. Finish, finished size and tolerance match connector specifications. Check sample insertion force (FIN-19)
- [ ] Edge contacts use hard gold over low-stress nickel at specified or default thicknesses in µin. Exclude alkaline sulfite gold. ENEPIG only for low or zero insertion force (FIN-20)
- [ ] Electroplated edge fingers lie at the board edge and connect to a bus bar; the fab confirms the current path of other electroplated sites (FIN-21)
- [ ] Wire-bond pads match wire metal and method; no hard gold, and no ENIG for gold wire except under electroless soft gold (FIN-22)
- [ ] Mask note: type, IPC-SM-840 with class, color, sides, and on surface-mount boards a maximum thickness (FIN-25, FIN-26)
- [ ] Prototype mask is green, yellow or red (FIN-27)
- [ ] The fab confirms mask, finish and silkscreen as a qualified set (FIN-28)
- [ ] Lead-free mask qualification covers peak and step count. For halogen-free claims specify mask and laminate limits and test method. Verify the cured-mask report meets those limits (FIN-29)
- [ ] Mask lies over bare copper or clean gold/nickel, never over tin or solder on boards that will be soldered (FIN-30)
- [ ] The fab knows the height of thick outer copper (FIN-31)
- [ ] UL 94, space, chip package or coating requirements for the mask are met where they apply (FIN-32)
- [ ] On products that work in the cold, no pad, hole or contact keeps pure tin without a dopant after assembly (FIN-34)
- [ ] ENIG and ENEPIG gold stays inside the current specification, except wire-bond gold agreed with the fab (FIN-36)
- [ ] Plug or fill vias requiring closure. Dry film requires no fine pitch, qualified finish, vacuum lamination, assembler agreement and written fab consent (FIN-37)
