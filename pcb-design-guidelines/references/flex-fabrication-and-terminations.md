# Flex Fabrication and Terminations

## When to Read This

- You check holes, line pitch or outline of a flex against fab limits.
- Flex features must line up, and you need to know how far the material moves.
- You choose how the flex connects: solder, adhesive, ZIF or edge card connector, pressure contact, wire or tape bonding.
- You draw bare leads, contact bumps, a membrane switch or printed conductors on film.

Terms: **PI** = polyimide, **PET** = polyester film. **Pitch** = line width plus space. **Coverlay** = insulating cover of a flex. **Microvia** here = through or blind hole under 100 µm (4 mil). **Flying lead** = conductor with no insulation on either side. **TAB** = tape automated bonding. **ZIF** = zero insertion force. **FFC** = flat flex cable. **ACA** = anisotropic conductive adhesive, conducting only through its thickness. **Roll-to-roll** = made on a continuous web, not sheets.

Sizes are fab capability at the time of the sources: confirm them with your flex fab.

Where to start:
- Checking a layout: FLP-01, FLP-03, FLP-04, FLP-09, FLP-14, FLP-17.
- Choosing the connection: FLP-21 to FLP-23, then the method's rule.
- Plug-in flex tail: FLP-23, FLP-26, FLP-27.
- Chip or fine-pitch bonding: FLP-25, FLP-31 to FLP-34.

## Core Rules & Quantitative Guidelines

<!-- rule: FLP-01 -->
### Place the Design on the Process Map
- **Action**: Find the finest line pitch and the smallest via of the flex in the table, and approach only fabs that run that class of process. Agree limits with the fab before layout; stay in contact until release.
- **Limit / Target** (fab capability, approximate values read from two charts): See the table. From 160 µm (6.3 mil) pitch and 120 µm (4.7 mil) vias up, both charts call the design traditional.
- **Conditions**: The finer value decides the class. "High density" has no standard limit; most put it at lines or holes under 100 µm (4 mil).
- **Exceptions / Trade-offs**: The regions overlap, so near an edge the fab decides. The pitch labels of the process chart sit between its ticks: the table takes the larger, cautious reading; the other is about a quarter lower. For ultra-high density one text gives pitch below 20 µm and vias below 25 µm, finer than its own chart. Volume production of high-density flex, with flying leads or microbumps, is limited: weigh the fab's capability early.
- **How to Check**: The fab confirms in writing that it produces the rows of your smallest pitch and via in your volume.

| Way of sorting | Line pitch, µm (mil) | Via diameter, µm (mil) |
| :--- | :--- | :--- |
| Class: traditional | 135 (5.3) and up | 120 (4.7) and up |
| Class: high-density (HDI) | 35 to 150 (1.4 to 5.9) | 55 to 130 (2.2 to 5.1) |
| Class: ultra-high-density | 15 to 45 (0.6 to 1.8) | 25 to 75 (1.0 to 3.0) |
| Process: ordinary etching | 160 (6.3) and up | 115 (4.5) and up |
| Process: advanced etching | 45 to 200 (1.8 to 7.9) | 65 to 160 (2.6 to 6.3) |
| Process: semi-additive on laminate | 30 to 65 (1.2 to 2.6) | 40 to 90 (1.6 to 3.5) |
| Process: semi-additive on sputtered film | 25 to 40 (1.0 to 1.6) | 15 to 50 (0.6 to 2.0) |

<!-- rule: FLP-02 -->
### Specification of a High-Density Flex
- **Action**: Start from the table row that matches the use. For fine lines and microvias begin with dimensionally stable PI film, thin foil and adhesiveless laminate, and ask which matching processes the fab has.
- **Limit / Target** (typical values): See the table. Usual foils are 9 and 12 µm (0.35 and 0.5 mil), usual resist about 15 µm (0.6 mil).
- **Conditions**: Matching processes: laser, plasma, chemical or punched microvias; direct plating or a sputtered seed layer; thin or liquid resist; collimated or laser exposure; laser-drilled or photoimageable coverlay; optical inspection and contactless electrical test.
- **Exceptions / Trade-offs**: Thinner copper and film ease fine features but make a weaker circuit. Films, foils, laminates, coverlay: [flex-materials-and-coverlay.md](./flex-materials-and-coverlay.md).
- **How to Check**: The stack drawing names film, foil thickness and laminate type. The fab has marked each listed process as in-house, bought in or not available.

| Use | Preferred specification |
| :--- | :--- |
| Dense wiring | Pitch below 150 µm (6 mil), vias below 150 µm, base film 25 µm (1 mil) or thinner, conductor thinner than 12 µm (0.5 mil) |
| Dense surface mount | Small coverlay openings, lead-free finish by FLP-23, dense connections; flying leads below 100 µm (4 mil) pitch |
| Chip on flex, flip chip | Microbumps below 100 µm pitch, strongly bonded conductors, proven under vibration |
| Mechanical shock | Strong bond between layers, wide heat cycle range, high heat resistance |
| Salty moisture | High insulation resistance |

<!-- rule: FLP-03 -->
### Choosing the Hole Process
- **Action**: Decide first whether the hole joins two layers or passes through a multilayer, and whether it is blind. Strike the processes that cannot do it. Then choose by diameter (FLP-04), material (FLP-05) and hole count (FLP-07).
- **Limit / Target** (fab capability): See the table. The smallest diameters are demonstrated values, not design values; FLP-04 gives those.
- **Conditions**: Drilled through holes are the normal case. Micro blind vias on double-sided flex allow much denser surface mount.
- **Exceptions / Trade-offs**:
  - Drilling: very small bits limit how many circuits fit in one stack. One text allows drilled blind vias "in certain cases", the table does not. Default: do not plan them.
  - Punching pays only for high volume with repeated grid patterns, such as BGA substrates, because the tool is dear. It makes holes of about 70 µm in 25 µm (1 mil) film very fast.
  - Choice between via types and aspect ratio limits: [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).
- **How to Check**: Every hole type in the drill table names its process, and its column says "yes" for that type. "Possible" needs the fab's written consent.

| | Drilling | Punching | Laser | Plasma etch | Chemical etch | Photo polymer |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Smallest hole | about 50 µm (2 mil) | 70 µm (2.8 mil) | 10 µm (0.4 mil) | 70 µm | 70 µm | 70 µm |
| Through hole, double-sided | Yes | Yes | Yes | Yes | Yes | Yes |
| Through hole, multilayer | Yes | No | Possible | No | No | No |
| Blind via | No | No | Yes | Yes | Yes | Yes |
| Choice of materials | Wide | Wide | Wide | Fair | Small | Small |
| Roll-to-roll | No | Possible | Possible | Difficult | Possible | Possible |

<!-- rule: FLP-04 -->
### Via Diameter by Process, Volume and Film Thickness
- **Action**: For volume production intersect the large-volume process range with diameters at or above the film minimum. Smaller vias need thinner film.
- **Limit / Target** (fab capability): See the tables (second one approximate, from a chart). Vias above 0.25 mm (10 mil) can be drilled in all these films.
- **Conditions**: Double-sided PI flex, dielectric hole before plating. Laser endpoints bound reported capability, not physical limits. UV:YAG at 25 to 75 µm has no overlap with the 80 µm minimum for 50 µm PI.
- **Exceptions / Trade-offs**:
  - Mechanical drilling below 0.25 mm: one chart ends it between 0.15 and 0.25 mm (6 to 10 mil). Elsewhere, special bits drill below 100 µm (4 mil), and 50 µm in 50 µm laminate has been shown. Ask the fab first.
  - Reserve small-volume figures for short runs. Excimer demonstrated below 40 µm in 25 µm adhesiveless PI.
  - Chemical etching: the source table gives about 75 µm (3 mil) in large volume, its text 100 µm in 50 µm film; the larger is used.
  - Plasma etching may not suit volume production (FLP-06).
  - Rigid build-up layers differ: [hdi-build-up-materials-and-via-formation.md](./hdi-build-up-materials-and-via-formation.md).
- **How to Check**: Check every diameter against process and “new technologies” film values. Outside either, including empty intersections, change process or film, or obtain written fab confirmation for that diameter, film and volume. Also require confirmation for small runs, leading-edge figures, drilling below 0.25 mm and volume plasma etching.

| Process | Small volume, µm (mil) | Large volume, µm (mil) | Hole quality | Extra cleaning |
| :--- | :--- | :--- | :--- | :--- |
| Excimer laser | about 10 (0.4) | 25 to 150 (1 to 6) | Excellent | Needed |
| UV:YAG laser | about 15 (0.6) | 25 to 75 (1 to 3) | Good | Needed |
| CO2 laser | about 50 (2) | 75 to 250 (3 to 10) | Fair | Needed |
| Plasma etch | about 70 (2.8) | about 100 (4) | Fair | No |
| Chemical etch | about 50 (2) | 100 (4) by default | Fair | No |

| PI film, µm (mil) | Smallest via, new technologies, µm (mil) | Leading edge, µm (mil) |
| :--- | :--- | :--- |
| 75 (3) | 120 (4.7) | 85 (3.3) |
| 50 (2) | 80 (3.1) | 50 (2.0) |
| 25 (1) | 70 (2.8) | 35 (1.4) |
| 12.5 (0.5) | 65 (2.6) | 30 (1.2) |

<!-- rule: FLP-05 -->
### The Hole Process Must Suit Every Material
- **Action**: Check every layer the hole passes through in the table before you fix film or via type. For etched holes and openings choose a film that etches in mild alkaline chemistry.
- **Limit / Target** (fab capability): See the table.
- **Conditions**: Kapton and Apical grades etch easily, Upilex S needs dangerous chemistry. Cast or laminated adhesiveless laminate is hard to etch in standard alkaline solutions and needs plasma or strong chemistry.
- **Exceptions / Trade-offs**:
  - Lasers: UV:YAG suits holes through copper and film, excimer the finest holes in bare film, CO2 larger vias in quantity (fastest above 60 µm, 2.4 mil). Require cleaning after every laser.
  - A CO2 laser cuts copper only after an oxide treatment, then copper and film at once.
  - Film and laminate grades: [flex-materials-and-coverlay.md](./flex-materials-and-coverlay.md).
- **How to Check**: No layer in the hole has "No" for the chosen process, except copper that is first etched open (conformal mask, FLP-06) or oxide-treated for a CO2 laser. "Difficult", "Slow" or a CO2 laser through copper needs the fab's written method. For laser vias the process sheet names the cleaning step.

| Material | Drill, punch | Excimer | UV:YAG | CO2 laser | Plasma | Chemical |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Copper | Yes | Slow | Slow | No | No | Yes |
| Epoxy | Yes | Yes | Yes | Yes | Yes | Difficult |
| FR-4 | Yes | Slow | Slow | Yes | No | No |
| Kapton, Apical | Yes | Yes | Yes | Yes | Yes | Yes |
| Upilex, Espanex, NeoFlex | Yes | Yes | Yes | Yes | Yes | Difficult |

<!-- rule: FLP-06 -->
### Etched Microvias
- **Action**: Consider plasma or chemical etching for very many vias. Define each hole by etched openings in the copper cladding (conformal mask), on one side for a blind via, on both for a through hole. Expect undercut film below the copper edge. For a plasma-etched blind via require a second copper etch that removes the overhang.
- **Limit / Target** (fab capability): FLP-04. Plasma-etched through holes of 75 µm (3 mil) have been used, so dense that two sides can suffice.
- **Conditions**: Chemical etching is tailored to the polymer and suits PI best. Plasma etches almost any polymer, but not copper or glass-reinforced material. The undercut grows with depth, so it does little harm in through holes in thin film. The copper lip hinders cleaning and plating.
- **Exceptions / Trade-offs**:
  - One source finds plasma vias mainly in small quantities: with the second copper etch the process takes several times longer than others in mass production. Get a quote for your volume.
  - Chemical etching residue can break the connection to the copper below.
  - Four layers: a double-sided foil with a single-sided clad foil bonded to each side.
  - Plasma artwork can also define slots, cavities for recessed parts, a very accurate outline and thinned windows that bend.
  - Plasma blind vias: [hdi-build-up-materials-and-via-formation.md](./hdi-build-up-materials-and-via-formation.md).
- **How to Check**: Each blind via has a copper opening on one side, each through hole aligned openings on both. A cross-section after plating shows an unbroken wall under the copper edge and clean copper at the bottom.

<!-- rule: FLP-07 -->
### Cost of Small Holes
- **Action**: Drill large holes. Use lasers or etching for small ones, and let hole count decide between them. Do not shrink a drilled hole without need.
- **Limit / Target** (rule of thumb, read from charts for 50 µm (2 mil) material): Drilling is cheaper than UV:YAG above about 170 µm (7 mil). A drilled 100 µm (4 mil) hole costs about three times a drilled 200 µm hole. For 100 µm holes plasma is cheaper than a CO2 laser above about 16,000 holes per ft² (170,000 per m²).
- **Conditions**: Etching makes all holes of a panel at once, so one hole or millions cost the same to process. Of drilling, CO2 laser, plasma and chemical etching, none beats the last for 100 µm holes, if the film allows it (FLP-05).
- **Exceptions / Trade-offs**: Two charts disagree even on which is cheaper, UV:YAG or excimer: get a quote.
- **How to Check**: Count vias per panel and diameter. The quote prices each possible process.

<!-- rule: FLP-08 -->
### Copper Plating in Flex Holes
- **Action**: Specify plated copper thin where the circuit must bend, thicker in the holes for higher reliability.
- **Limit / Target** (rule of thumb): Nominally 20 µm (0.8 mil) for best flexibility. More than 25 µm (1.0 mil) in the holes for high reliability. One text finds 15 µm (0.6 mil) generally sufficient for through holes in double-sided flex.
- **Conditions**: Ordinary plating covers the whole panel surface as well as the holes, and plated copper is much more brittle than rolled foil. Adhesiveless laminate gives cleaner holes.
- **Exceptions / Trade-offs**: Default 20 µm; accept 15 µm only with the fab's test data. If the circuit needs both thick holes and thin traces, ask for selective ("button") plating, which needs one more imaging step. Dynamic areas carry no plated copper: [flex-and-rigid-flex.md](./flex-and-rigid-flex.md). Average and minimum by product class: [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).
- **How to Check**: The note gives hole copper as a number, and panel or holes-only plating. The fab's cross-section report meets it.

<!-- rule: FLP-09 -->
### Line Pitch by Copper Thickness
- **Action**: Choose the thinnest practical copper for fine lines. For volume products default to at least the large-volume pitch.
- **Limit / Target** (fab capability, approximate values read from a chart): See the table. These are pitches: 95 µm means a line of about 47 µm (1.9 mil) with equal space.
- **Conditions**: Etched circuits. On a panel-plated layer count foil plus plating. Etching also eats sideways, so thick copper ends as a trapezoid narrower than drawn.
- **Exceptions / Trade-offs**: FLP-10 reports finer lines at high yield on 12 µm (0.5 mil) foil. Substitute only for matching dry film and copper with written fab yield evidence. The 70 µm row is least certain. Ordinary limits: [dfm-and-fabrication.md](./dfm-and-fabrication.md).
- **How to Check**: Compare minimum pitch per layer with its thickness row. Between rows default to the next thicker (12 → 18 µm). For finer pitch or thickness outside the chart obtain written yield data for the actual process and volume.

| Copper to be etched, µm (mil) | Pitch, large volume, µm (mil) | Pitch, small volume, µm (mil) |
| :--- | :--- | :--- |
| 70 (2.8) | 190 (7.5) | 165 (6.5) |
| 35 (1.4) | 155 (6.1) | 120 (4.7) |
| 18 (0.7) | 95 (3.7) | 70 (2.8) |
| 9 (0.35) | 80 (3.1) | 45 (1.8) |
| 5 (0.2) | 60 (2.4) | 20 (0.8) |

<!-- rule: FLP-10 -->
### Resist and Exposure for Fine Flex Lines
- **Action**: Set line and space by each layer's resist and exposure capabilities. Treat pitch below 50 µm (2 mil) as special.
- **Limit / Target** (fab capability): Liquid resist achieved pitch below 40 µm (1.6 mil) without stated individual limits. Below 50 µm pitch every method requires alignment better than ±10 µm (0.4 mil).
- **Conditions**: For masked exposure below 50 µm pitch use collimated light and prefer glass masks over polyester film. Align opposing masks on double-sided flex. Correct images for flex distortion relative to holes. Thin dry film suits single-sided flex. Plated-hole tents need sufficient thickness to withstand etching.
- **Exceptions / Trade-offs**: Prefer laser direct imaging for tight registration. It corrects distortion in real time but may struggle below 25 µm (1 mil) lines and spaces. Reported limits differ. Default to 40 µm (1.6 mil) lines and spaces unless the fab demonstrates finer features. For finer exposure limits alone see [dfm-and-fabrication.md](./dfm-and-fabrication.md).
- **How to Check**: Compare line and space separately against applicable rows. For liquid resist obtain both fab limits and confirm pitch. Below 50 µm pitch verify alignment for every method. At these pitches check masked exposure for collimation and confirm any substitute for glass with the fab. Direct imaging needs fab proof at those dimensions.

| Resist or exposure | Individual line and space, µm (mil) |
| :--- | :--- |
| Screen-printed resist | Coarse patterns only |
| Dry film, 15 to 20 µm (0.6 to 0.8 mil) thick, on 12 µm copper | 30 to 40 (1.2 to 1.6) at high yield |
| Laser direct imaging | 30 to 40 (1.2 to 1.6), perhaps 25 (1) |
| Collimated light with glass mask | About 15 (0.6) |

<!-- rule: FLP-11 -->
### Semi-Additive Copper for Narrow, Thick Lines
- **Action**: Where a trace is too narrow for its thickness to be etched, such as a fine line for higher current, ask for a semi-additive process. For the finest lines ask for sputtered and plated conductors.
- **Limit / Target** (measured examples): A coil trace 10 µm (0.4 mil) wide and 25 µm (1 mil) thick. Sputtered and plated conductors thinner than 5 µm (0.2 mil) reach pitches below 10 µm (0.4 mil).
- **Conditions**: Copper is plated in resist channels on laminate with about 5 µm of copper, then resist and base copper are removed. Lines of 10 µm and finer need a base foil below 5 µm.
- **Exceptions / Trade-offs**: The last etch also takes some plated copper, so the line ends slightly narrower than drawn; the fab compensates. Current limits: [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md).
- **How to Check**: The line pitch fits the semi-additive rows of FLP-01, or the fab confirms a finer one in writing. The stack states base copper, plated copper and finished width, and the fab shows a cross-section of it.

<!-- rule: FLP-12 -->
### Etch Compensation and Edge Traces
- **Action**: Draw the finished width and label it so. Let the fab correct the artwork with a factor measured on test patterns of the same line, space and copper. Put a nonfunctional conductor beside the outer traces of a fine-pitch group.
- **Conditions**: The outer traces of a group etch differently from the middle ones.
- **Exceptions / Trade-offs**: The added conductor is floating copper: keep it out of isolation gaps ([clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md)) and away from impedance-controlled pairs unless it is in the calculation. On flex without a plane, ground it where capacitive coupling matters, because a floating conductor raises the coupling slightly: [flex-and-rigid-flex.md](./flex-and-rigid-flex.md) (FLX-27). General etch rules: [dfm-and-fabrication.md](./dfm-and-fabrication.md).
- **How to Check**: The fab states its factor for your copper and pitch. Every fine-pitch group has a dummy line at both edges, grounded where coupling matters, or the fab needs none.

<!-- rule: FLP-13 -->
### Fine Pitch on Panel-Plated Layers
- **Action**: Avoid the finest pitch on a flex layer that gets full-panel hole plating. Keep fine lines on an unplated layer, or ask for plating in the holes only.
- **Conditions**: Plating thickness varies over the panel, most on large panels. Uneven copper lowers etching yield and hole reliability, above all with small pitch.
- **Exceptions / Trade-offs**: A fab with suitable fixtures and care can hold even copper.
- **How to Check**: List the plated layers and their finest pitch. Each one below the traditional class of FLP-01 has selective plating or the fab's plating thickness range over the panel.

<!-- rule: FLP-14 -->
### How Much Flex Material Moves
- **Action**: Expect the pattern to shift against holes, coverlay and outline. Budget for it in every ring, opening and edge distance, and prefer dimensionally stable film where position matters.
- **Limit / Target** (material data): Bare standard PI film shrinks by roughly 0.1 percent after 30 min at 150°C, or 0.1 mm (4 mil) over 100 mm (3.9 in), and about twice that at 250°C. Values by film thickness and direction: [flex-materials-and-coverlay.md](./flex-materials-and-coverlay.md) (FLM-08); of laminates: FLM-19, FLM-20.
- **Conditions**: Copper keeps the laminate stable: where it is etched away the film shrinks. Film also shrinks once at its first strong heating, in both directions and apart from thermal expansion.
- **Exceptions / Trade-offs**: These are film values, not finished circuits: take the budget from the fab. Heating the film before etching cut the change on etching to less than half.
- **How to Check**: The fab states its shift per length for this laminate. Multiply by the longest distance between features that must match. Rings, coverlay openings and copper-to-edge distance still pass with that shift.

<!-- rule: FLP-15 -->
### Holding Tight Dimensions
- **Action**: Where flex dimensions are tight, accept a smaller fabrication panel. Keep as much copper as possible in the layout, widening and tapering traces where circuit performance allows.
- **Conditions**: Distortion is mostly random, so it cannot be scaled out in advance. A corrected mask may be needed for every lot, which waits until the mask is ready.
- **Exceptions / Trade-offs**: A smaller panel lowers output, but high output at low yield is worse. Laser direct imaging spares the mask (FLP-10). Limits for wide copper in bends, with impedance and with voltage: [flex-and-rigid-flex.md](./flex-and-rigid-flex.md).
- **How to Check**: The dimensions that must fit are marked on the drawing with tolerance. The fab names panel size and correction method for them. Large etched-off areas have a reason.

<!-- rule: FLP-16 -->
### What Makes a Flex Expensive
- **Action**: Go through the list with the flex fab before the design is fixed: small changes can lower total cost clearly. Do not carry over rigid-board habits.
- **Conditions**: Work after etching adds cost, because it usually takes more hand labor: coverlay lamination, surface finish, blanking, stiffener bonding, inspection. Cost drivers:
  - An odd outline that wastes panel area and slows the work.
  - Coverlay or cover coat, stiffeners, every further process: each can lower yield.
- **Exceptions / Trade-offs**: Whether one circuit or several is cheaper: [flex-and-rigid-flex.md](./flex-and-rigid-flex.md).
- **How to Check**: Each stiffener, coverlay type and process step has a stated purpose. The fab has commented on the outline and shown circuits per panel.

<!-- rule: FLP-17 -->
### Cutting the Outline
- **Action**: Plan on punching (blanking) the flex out of its panel, and draw radii, holes, slots and slits to the tool limits in the table. Choose the hard die for tight features or high volume, the steel rule die for speed and low cost. For prototypes, many curves or special shapes agree another method with the fab.
- **Limit / Target** (fab capability): See the table.
- **Conditions**: Accuracy is that of the tool. The position of the outline to the copper adds tooling hole error (FLP-19) and material movement (FLP-14). Keep all copper back from the outline, about a millimeter by default: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md) (CLR-16), which also excepts contacts that must reach the edge. A smaller distance must exceed the sum of die accuracy, hole error and material movement, and needs the fab's consent.
- **Exceptions / Trade-offs**: A steel rule die can also make a sharp corner; only radii between 0 and 0.5 mm are impossible. Default: round every inside corner. Steel rule blades wear sooner. Other methods: numerically controlled table cutter, laser, router, chemical milling (rare), and scissors for a single prototype. Rigid boards: [panelization-and-board-outline.md](./panelization-and-board-outline.md).
- **How to Check**: The fab names the method for prototypes and for production. Measure the smallest radius, hole and slot of the outline against the column of the chosen die. Smaller holes than the die allows are in the drill data instead. Run the copper-to-outline DRC on every layer; only edge contacts may fail it.

| | Steel rule die | Hard tool die |
| :--- | :--- | :--- |
| Accuracy over the whole tool | about 0.2 mm (8 mil) | about 0.01 mm (0.4 mil) |
| Smallest hole | 3 mm (118 mil) | 0.4 mm (16 mil) |
| Smallest slot | 1 mm (39 mil), round ends | 0.5 mm (20 mil) |
| Slit without a gap | Possible | No |
| Smallest corner radius | 0.5 mm (20 mil), or sharp | 0.1 mm (4 mil) |
| Tool delivery | Days | Weeks |
| Tool cost / cost per part | Low / moderate | High / low |

<!-- rule: FLP-18 -->
### Tear Stops and Clean Edges
- **Action**: Add tear stops where a tear could start: end every slit in a round hole. Require edges without nicks or tears on static and dynamic flex alike.
- **Conditions**: The lower the force that extends a tear (propagation tear strength, not the force that starts one), the more the design needs tear stops. Static flex can be torn during assembly.
- **Exceptions / Trade-offs**: The round hole is read from a drawing of steel rule die shapes. The hole must meet FLP-17 or be drilled.
- **How to Check**: Search the outline for slits: each free end has a hole. Propagation tear strength was compared between candidate films. The drawing says "no nicks or tears at the edge", and first articles are inspected for them.

<!-- rule: FLP-19 -->
### Holes for Parts and for Tooling
- **Action**: Put a tolerance on size and position of flex holes by their use. Agree with the fab on several sets of tooling holes, inside and outside the circuit, each set used for one process only.
- **Limit / Target** (fab capability): Machines with cameras punch tooling holes to ±50 µm (2 mil), also after coverlay lamination.
- **Conditions**: Too small a component hole hinders insertion, too large a one spoils the joint. Hole position matters most for automated insertion, and for tooling holes used in surface mount. For cutting the outline, use holes punched after coverlay lamination.
- **Exceptions / Trade-offs**: Tooling holes inside the circuit take room, so settle them before placement. Lead-to-hole size: [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md).
- **How to Check**: The hole table lists component, tooling and via holes separately with their tolerances. The fab has confirmed which set aligns the outline cut.

<!-- rule: FLP-20 -->
### Thin Sheets Need Special Handling at the Fab
- **Action**: Give flex to a fab whose conveyors are made for it, and very thin laminate to one that can guide it.
- **Limit / Target** (rule of thumb): Cores with 1.5 to 3 mil (0.04 to 0.08 mm) of insulation already need guiding.
- **Conditions**: Thin sheets sag, jam and etch unevenly. A support taped or clipped to the leading edge helps, but rigid-board conveyors still wrinkle and scratch flex. Roll processing is the alternative.
- **How to Check**: The fab confirms conveyors made for flex, names its guiding method, and shows line width over a whole sheet of this material.

<!-- rule: FLP-21 -->
### Permanent, Separable or Switch
- **Action**: For every flex connection decide first whether it is permanent, separable or an intermittent (switch) contact. For a separable one state the number of matings. Then pick the method, and ask connector suppliers before layout starts.
- **Conditions**: The method fixes pad length and width, finish and stiffener. Solder is the normal permanent joint for parts and connectors. Environment and expected reliability also count.
- **Exceptions / Trade-offs**: The flex itself can be one half of the connector (FLP-26 to FLP-28), which halves the number of connectors. Stiffeners under parts and plugs: [flex-and-rigid-flex.md](./flex-and-rigid-flex.md).
- **How to Check**: A list shows each end of the flex with type, matings, method, finish and stiffener. The mating number is within the connector's rating.

<!-- rule: FLP-22 -->
### Contact Pitch by Termination Method
- **Action**: Choose a permanent, separable or switch contact (FLP-21) supporting your pitch.
- **Limit / Target** (fab capability): Separable bump density of 20 contacts per cm² (130 per in²) gives no pitch.
- **Conditions**: Actual connector or adhesive limits govern. Check voltage spacing separately per [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **Exceptions / Trade-offs**: ACA overview pitch is 0.03 mm (1.2 mil). Default to listed products, 0.05 mm at best and 0.2 mm for flex on rigid (FLP-25). Zebra strips have relatively high contact resistance. Exclude supply, high-current and precision nets (FLP-30).
- **How to Check**: Match pad width plus gap to connector pitch. Verify bump pitch and pattern against supplier drawings. Meet adhesive, zebra strip, solder or bonding pitch limits. Check zebra contact resistance and current rating against load.

| Type | Method | Finest pitch, mm (mil) |
| :--- | :--- | :--- |
| Permanent | Array soldering | 0.35 (14) |
| Permanent | Row of solder joints | 0.15 (6) |
| Permanent | Wire bonding | 0.1 (4) |
| Permanent | Direct (TAB) bonding | 0.07 (2.8); latest TAB lines 0.04 (1.6), FLP-33 |
| Permanent | ACA, on glass or chip on film / on a rigid board | 0.05 (2) / 0.2 (8) |
| Separable | Surface-mount mated pair | 0.5 (20), some 0.2 (8) |
| Separable | ZIF connector | 0.25 (10) |
| Separable | Film connector | 0.1 (4) |
| Separable | Zebra strip | 0.2 (8) |
| Switch | Elastomer button, dome | 0.25 to 10 (10 to 390) |

<!-- rule: FLP-23 -->
### Finish by Termination
- **Action**: Give open coverlay copper a finish suiting its joint (table). Where soldered and contact ends coexist, specify two finishes and mark areas. Avoid noble metal by habit.
- **Conditions**: Hard gold resists wear; bonding depends on gold purity, thickness and adhesion. Electroless nickel/gold (such as ENIG) is common in coverlay openings.
- **Exceptions / Trade-offs**:
  - Mating contact metal decides solder vs hard gold: ask connector maker; never mate gold with tin. Tin/solder-to-tin needs thermal and vibration tests first: [connectors-press-fit-and-hardware.md](./connectors-press-fit-and-hardware.md) (CON-32).
  - Pure tin can grow whiskers across fine pitch and suits neither two reflows nor cold service; keep off beside close conductors: [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md) (CAF-21), [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md) (FIN-18, FIN-34).
  - Non-gold metals, sometimes carbon ink, suit separable contacts if connector maker agrees and mating-life testing passes; stay with hard gold for frequent mating.
  - Hot-air leveling (HASL) runs above 260°C, coats unevenly, and needs ≥ 0.5 mm (20 mil) pitch (FIN-07). OSP is simple, has limited shelf life, and must survive all reflows.
  - Name ENIG vs electroplated Ni/Au (FIN-03): keep electroplated gold thin on soldered pads (FIN-14) and electroplated Ni/Au off them under shock/vibration (FIN-10).
  - Strongly alkaline plating baths attack polymer film and adhesive.
  - Finish selection, thickness, storage, reflows, pitch, Ni/Au and wire-bond gold: [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md).
- **How to Check**: Each open copper area has one finish from its row (ENIG vs electroplated Ni/Au named) or a maker-accepted, contact-tested substitute; no pure tin beside close conductors; fab confirms bath suits film and adhesive.

| Joint | Finish |
| :--- | :--- |
| Soldering | Solder/lead-free solder plating, lead-free HASL (≥ 0.5 mm pitch), OSP, ENIG, or thin electroplated Ni/Au; tin only within limits above |
| FFC connector | Solder/lead-free solder plating; hard gold if contact is gold |
| Connector, pressure contact | Hard gold over nickel |
| Wire bonding, direct bonding | Direct bonding: soft gold over nickel. Gold wire: thick soft gold over nickel or ENEPIG; aluminum wedge: very thin gold (ENIG, ENEPIG, or gold flash on nickel) to avoid Kirkendall voids ([surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md), FIN-22) |
| ACA | Gold (FLP-25) |
| Open contact in printed silver | Carbon ink over silver (FLP-30) |

<!-- rule: FLP-24 -->
### Flex Soldered to a Board
- **Action**: When a flex is lap soldered to a rigid board, for example with a hot bar, add strain relief so that pulling or bending the flex does not load the joint.
- **Exceptions / Trade-offs**: Rounded edges, fillets and guides at the edge of a stiff part: [flex-and-rigid-flex.md](./flex-and-rigid-flex.md). Pad row, solder and bar: [connectors-press-fit-and-hardware.md](./connectors-press-fit-and-hardware.md).
- **How to Check**: The assembly drawing shows what holds the flex beside the joint. Pull and bend the flex of a sample: the solder joints do not move.

<!-- rule: FLP-25 -->
### Conductive Adhesive Joints
- **Action**: Use isotropic conductive adhesive for coarse pitch and ACA for fine pitch. Take pad pitch, finish and process from the adhesive you buy.
- **Limit / Target** (typical values, three ACA products): See the table. All ask for gold-plated pads.
- **Conditions**: Isotropic adhesive is filled densely, usually with silver, conducts in all directions and is printed or dispensed like paste, so it can short neighbors. ACA has sparse particles that join facing pads only. It comes as film or liquid and is common for display drivers.
- **Exceptions / Trade-offs**: Isotropic adhesive conducts somewhat less well than solder. Take resistance and current per contact from the data sheet.
- **How to Check**: Pitch, finish and temperature on the drawing match the adhesive data sheet. Film, coverlay and stiffener stand the bonding temperature.

| | Product A | Product B | Product C |
| :--- | :--- | :--- | :--- |
| Use | Film on glass, tape package | Film on glass, chip on film | Film on board, tape package |
| Smallest pitch | 70 µm (2.8 mil) | 50 µm (2 mil) | 200 µm (8 mil) |
| Film thickness | 25 µm (1 mil) | 20 µm (0.8 mil) | 45 µm (1.8 mil) |
| Bonding | 170°C, 15 s | 190°C, 10 s | 170°C, 20 s |
| Repair | Possible | Good | Possible |

<!-- rule: FLP-26 -->
### Flex in an Edge Card Connector
- **Action**: Bond the flex end to a stiffener that brings it to the thickness the connector requires, and shape a lead-in at the front edge.
- **Conditions**: Two forms, each on a stiffener with a beveled front edge:
  - Contacts on one flex: wrap the flex around the nose of the stiffener and bond it on the back.
  - One flex on each side: let both reach beyond the stiffener and bond them to each other as a small nib.
- **Exceptions / Trade-offs**: Take bevel, wrap and nib sizes from the connector maker's card drawing. Agree the wrap, a static bend, with the fab. Contact gold: [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md).
- **How to Check**: Stiffener, adhesives, films and copper add up to the connector's card thickness within tolerance. The drawing shows the lead-in. A sample goes in without lifting the front edge of the flex.

<!-- rule: FLP-27 -->
### ZIF Connectors for Thin Tails
- **Action**: Use a ZIF connector where a thin flex end plugs in directly. Do not push an end without stiffener into a connector that needs insertion force. Stiffened ends for edge card connectors: FLP-26.
- **Limit / Target** (fab capability): 0.25 mm (10 mil) contact pitch.
- **Conditions**: The latch opens the contacts and clamps the flex when closed. Thickness of the end and stiffener side come from the connector data sheet.
- **How to Check**: The exposed contacts face the contact side of the connector in the folded position. In the 3D model fingers or a tool reach the latch. Thickness and width of the end match the data sheet. No end without stiffener plugs into another type.

<!-- rule: FLP-28 -->
### Flex as One Half of a Pressure Contact
- **Action**: Press on flex only with a spring contact that has enough travel to follow the film as it creeps. Raise the contacts with bumps if flat pads do not contact safely. Where bumps are pressed from the back, keep pad and pitch large enough for the copper to stretch.
- **Limit / Target** (measured example): Over 60 pressed dimples with hard gold on the flex of an ink jet printer head connect reliably more than 1,000 times.
- **Conditions**: Flex is soft and creeps under lasting pressure. Pressed dimples are the cheap form, on PI or PET film. Other forms: two-step etched, plated up within or above the resist, plated through a coverlay opening, or a resilient bump under a contact whose surrounding film is cut away.
- **Exceptions / Trade-offs**: Too small a pad or pitch cracks the copper in pressing. If space is tight, take a plated or etched form.
- **How to Check**: Spring travel at end of life exceeds the thickness loss of the film, by the supplier's data or a loaded aging test. Sections of pressed bumps show no cracked copper. A mating test covers the specified number.

<!-- rule: FLP-29 -->
### Mated Pairs, Headers, Bulkhead and Crimped Connectors
- **Action**: Pick the connector by its task in the table. Support flex that carries a connector body from the back.
- **Exceptions / Trade-offs**: General connector rules, ratings and orientation of flat cables: [connectors-press-fit-and-hardware.md](./connectors-press-fit-and-hardware.md).
- **How to Check**: A connector soldered to flex has a stiffener, or the assembler needs none. For a piercing connector the maker lists your film and copper thickness.

| Task | Connector |
| :--- | :--- |
| Many tens of circuits, very low profile | Surface-mount mated pair, pitch in FLP-22 |
| Pin and socket | Through-hole header; the body keeps the pins aligned |
| Signals leaving a sealed box | Round bulkhead connector with weatherproof seal and screw ring |
| Contact without solder or finish | Insulation-piercing connector, crimped around the conductor |

<!-- rule: FLP-30 -->
### Zebra Strips and Switch Contacts
- **Action**: Use zebra strips (layered conductive and insulating rubber) only where current is low and contact resistance does not matter. For a switch on film draw a center pad in an open ring under a snap dome, or interleaved fingers under a conductive puck or film dome.
- **Limit / Target** (fab capability): Zebra strips resolve a pitch of 200 µm (8 mil).
- **Conditions**: A zebra strip touches each pad several times, but its contact resistance is fairly high. Switch circuits carry little current, so printed silver is enough, with carbon ink on open contacts (FLP-35).
- **Exceptions / Trade-offs**: Carbon and printed silver are poor conductors: check the resistance against the input circuit. Take pad sizes from the dome or puck maker. People press on these contacts, so keep hazardous voltage off them: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md) (CLR-09).
- **How to Check**: No supply, high-current or precision net runs through a zebra strip. For each switch, pattern and dome belong to the same maker's drawing, and no net is at hazardous voltage.

<!-- rule: FLP-31 -->
### Flying Leads
- **Action**: Use flying leads for two-sided bonding or soldering access. Align coverlay and base film openings. Choose the thickest copper the pitch allows. Anchor leads at both window edges until bonding.
- **Limit / Target** (fab capability, approximate values read from a chart): See the table.
- **Conditions**: One conductor layer, on single- or double-sided flex. The leads are bare wire: very heat resistant, but fragile. For leads that are cut and bonded in one step, add an etched or embossed notch where each one shall break.
- **Exceptions / Trade-offs**: Thinner copper gives finer pitch, but more damage and lower yield. Finish for bonding or soldering: FLP-23. Bare leads need the spacing of uncoated conductors: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **How to Check**: Verify overlapping openings, both film anchors until bonding and any required notch. Meet foil pitch unless specialized TAB capability is documented per FLP-33.

| Copper foil | Finest pitch of flying leads |
| :--- | :--- |
| 70 µm (2.8 mil) | 215 µm (8.5 mil) |
| 35 µm (1.4 mil) | 135 µm (5.3 mil) |
| 18 µm (0.7 mil) | 70 µm (2.8 mil) |
| 9 µm (0.35 mil) | 55 µm (2.2 mil) |

<!-- rule: FLP-32 -->
### Windows for Flying Leads
- **Action**: Keep prepunched film windows at 1.0 mm (39 mil) or wider. For smaller or denser windows choose laser, plasma or chemical etching from the table. Etched windows need a copper mask layer.
- **Limit / Target** (fab capability): See the table.
- **Conditions**: Punched film is unstable: leads and window are hard to align, and adhesive creeps out along the leads. Etching treats all windows at once: a large open area favors chemical etching, a small one a laser. Etching suits single-sided flex; double-sided needs special materials. Etched widths hold for thin film: chemical openings below 100 µm (4 mil) are given for 25 µm (1 mil) film. In 50 µm (2 mil) film plan 100 µm or more for both etching methods; for thicker film ask the fab.
- **Exceptions / Trade-offs**:
  - For punched or routed windows a table gives 0.8 mm, a chart about 0.24 mm, but less than 1.0 mm is difficult: use 1.0 mm.
  - Plasma leaves walls sloped at 30° to 60°, and the vacuum chamber limits the panel. Chemical etching leaves almost no slope but suits few films (FLP-05).
  - Laser: excimer below 50 µm on any film, but slow and dear for large windows. UV:YAG is faster for very small ones, but too slow and costly for larger ones. CO2 is far faster above 70 µm (2.8 mil), with poorer edges, more heat and plasma cleaning before plating. Its power needs close control on 18 µm copper with leads under 100 µm (4 mil).
- **How to Check**: Measure the narrowest window against the row, and etched ones against the film thickness. Draw plasma windows with the sloped wall: at the copper they are still wide enough. The fab names its cleaning step.

| | Punched or routed | Laser | Plasma | Chemical |
| :--- | :--- | :--- | :--- | :--- |
| Narrowest window, µm (mil) | 1000 (39) | 50 (2) | 100 (4) | 70 (2.8) |
| Dense leads | Limited | Good | Fair | Fair |
| Alignment | Difficult | Fair | Fair | Fair |
| Damage to leads | Serious | Small | Fair | Fair |
| Process cost | High | High | Low | Low |
| Investment for volume | Small | High | High | Medium |

<!-- rule: FLP-33 -->
### Tape (TAB) and Web Width
- **Action**: Fit TAB to standard webs. Check foil capability per FLP-31. Keep flying-lead pitch ≥40 µm (1.6 mil). Below that use chip on film without windows or flying leads.
- **Limit / Target** (fab capability): Webs of 35 mm (1.4 in, most common), 70 mm (2.8 in) and 155 mm (6.1 in). 40 µm is close to the limit for making and bonding flying leads. The table is read from a chart.
- **Conditions**: Narrow webs reduce movement for fine flex. Volume reel-to-reel TAB for small circuits began on 35 mm webs. Newer lines report 40 µm pitch on 155 mm webs. Foil thickness unspecified.
- **Exceptions / Trade-offs**: Below FLP-31 pitches or for unlisted foil, require supplier evidence of fabrication and bonding at that pitch, foil and web. Otherwise leave unverified.
- **How to Check**: Verify sprocket clearance, web pitch range and foil capability. Few suppliers achieve high yield on double-sided microvia TAB with fine flying leads. For that construction confirm achievable yield with the supplier or record the risk.

| Circuit | Pitch, µm (mil) | Web width, mm (in) |
| :--- | :--- | :--- |
| Flex, traditional | 120 to over 400 (4.7 to over 16) | 280 to over 400 (11 to over 16) |
| Flex, newer fine-line | 40 to 135 (1.6 to 5.3) | 140 to 280 (5.5 to 11) |
| TAB, traditional | 50 to 200 (2.0 to 7.9) | 35 to 100 (1.4 to 3.9) |
| TAB, newer | 40 to 95 (1.6 to 3.7) | 75 to 160 (3.0 to 6.3) |

<!-- rule: FLP-34 -->
### Microbumps on Flex
- **Action**: Decide whether the bumped connection is permanent, then choose place, shape and process of the bumps. Consider bumps built through the base film, a stable, reliable array.
- **Limit / Target** (fab capability): Bump and dimple arrays down to 50 µm (2 mil) are reported. Agree pitch and dielectric thickness with the fab.
- **Conditions**: Places: on bare traces, on pads with flexible photoimageable mask, through the coverlay, through the base film from the back, on one or both sides of flying leads. Bump density and reliability also decide. Uses: flip chip, chip-scale packages, test probes.
- **Exceptions / Trade-offs**:
  - Reflowed paste gives only spheres and suits larger balls. Plating suits small balls, discs, domes and columns.
  - An opening that is deep for its width gives a rounder bump, a wide one a flat disc. A plating mask gives straight, high bumps.
  - Openings: laser for small exact ones, etching for many cheap ones (FLP-06).
- **How to Check**: The drawing gives location, pitch, height, shape and metal of the bumps. The fab shows a height measurement over the array.

<!-- rule: FLP-35 -->
### Printed Conductors and Functions on Film
- **Action**: Use printed silver on PET film for large circuits with little current, such as membrane switches. Do not use it for power or fast signals, and do not solder to it. Resistors, sensors and heaters formed on the film are an alternative to separate parts.
- **Limit / Target** (typical uses): See the table.
- **Conditions**: Silver paste conducts far less than copper foil, but is cheapest for large circuits. Its acrylic binder does not stand ordinary soldering. Prebake PET film before printing, or it shrinks when the paste is cured.
- **Exceptions / Trade-offs**: Copper and carbon pastes are cheaper, but their conductivity is very low and unstable. Silver migrates between conductors at different potentials where residue and moisture occur. Leave none bare there, and put carbon ink on open contacts: [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md) (CAF-17). Embedded parts in rigid boards: [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md).
- **How to Check**: The resistance of the longest printed trace, from the paste maker's sheet resistance, suits the circuit. The drawing shows no solder joint on a printed conductor, and no bare silver beside another potential where moisture gets in.

| Material on film | Function |
| :--- | :--- |
| Nickel/chromium, tungsten | Resistors, heaters, strain gauges |
| Barium-titanium oxide | Capacitance |
| Tin oxide | Transparent electrode |
| Silicon film | Transistors, diodes, sensors |
| Organic light-emitting layer | Flexible display |

<!-- rule: FLP-36 -->
### Dry Packing and Drying Before Heat
- **Action**: Order flex sealed in moisture-proof packing, if needed with desiccant, that also prevents bending. Dry PI flex before every hot step: lamination, soldering, rework.
- **Conditions**: Many flex materials take up water. It turns to vapor in soldering and can delaminate the circuit. Its pressure doubles between tin-lead and lead-free temperatures. Dry packing also keeps the finish solderable. Preformed flex needs shaped trays.
- **Exceptions / Trade-offs**: Take temperature and time from the material maker. Drying times of bare film, which are no bake specification: [flex-materials-and-coverlay.md](./flex-materials-and-coverlay.md) (FLM-09). Baking of boards: [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md).
- **How to Check**: The order names the packing. The assembly instruction gives drying temperature and time, and how long opened flex may wait.

## Common Pitfalls, Myths & Trade-offs

<!-- rule: FLP-37 -->
### Finished Lines Can Be 20 Percent Narrower in Places
- **Action**: Size width-critical flex traces so that they still work with a nick, and state on the master drawing how width and spacing are judged.
- **Limit / Target** (rule of thumb): Up to 20 percent local width loss from nicks or mouse bites. No standard named. Check uniform narrowing separately against fabrication tolerances.
- **Conditions**: Matters more as lines get finer. Very many nicks point to a poor process.
- **Exceptions / Trade-offs**: Agree tighter limits for current or impedance. Acceptance: [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md) (QLT-20). Wording: [fab-assembly-release-and-reviews.md](./fab-assembly-release-and-reviews.md).
- **How to Check**: Agree the reference width and apply the permitted local reduction (20 percent leaves 80 percent). Recheck applicable current, resistance and impedance at that local width even with tighter limits. Use the allowed defect length where it affects performance.

<!-- rule: FLP-38 -->
### Myth: Roll-to-Roll Is Cheaper for Any Flex
- **Action**: Count on roll-to-roll only for high volumes of a standard construction, single-sided above all. Otherwise plan on sheets.
- **Conditions**: Roll lines are dedicated and have fixed limits. They suit double-sided flex less well and nonstandard constructions poorly. A full line from etching to blanking gives the cheapest single- or double-sided flex, but needs costly tooling.
- **How to Check**: Ask for two quotes, sheet and roll, at your yearly volume, with tooling listed apart.

<!-- rule: FLP-39 -->
### Press-Fit and Welded Joints Do Not Suit Flex
- **Action**: Do not plan press-fit pins in flex, and do not base a fine-pitch flex joint on resistance welding. Use solder, adhesive or an insulation-piercing connector.
- **Conditions**: Press-fit is not common in flex. Welding equipment is mostly made for coarse pitch.
- **Exceptions / Trade-offs**: Resistance welding is used to repair circuits. Ultrasonic lead bonding is a different process (FLP-31). Press-fit in rigid boards: [connectors-press-fit-and-hardware.md](./connectors-press-fit-and-hardware.md).
- **How to Check**: No press-fit part sits on a flexible area. No drawing calls for resistance welding of a fine-pitch row.

<!-- rule: FLP-40 -->
### Flex Proven in Tin-Lead May Fail Lead-Free
- **Action**: Qualify the flex again when assembly or rework changes to lead-free solder.
- **Limit / Target** (typical values): Process temperature 230°C for tin-lead, up to 260°C for lead-free.
- **Conditions**: The higher heat has brought new failures, for example microvias pulling out.
- **Exceptions / Trade-offs**: One replaced part counts as several heats. For the count, and for samples like the product, see [reliability-and-dfr.md](./reliability-and-dfr.md) (REL-16). Life tests of holes and microvias: [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md).
- **How to Check**: Samples like the product went through all planned reflows and reworks, counted that way, at the lead-free peak before electrical test and cross-section.

<!-- rule: FLP-41 -->
### Rare Ways of Making Copper Lines
- **Action**: Design for etched or semi-additive copper, the two processes that dominate in flex. Do not plan on traces of full-build electroless copper.
- **Conditions**: Electroless copper as the whole trace did not have the mechanical properties flex needs.
- **Exceptions / Trade-offs**: Ink-jet printed catalyst with electroless copper on it has had some commercial use. Lift-off of sputtered copper over resist is uncommon; if a fab uses it, avoid large copper-free areas, because the stripper cannot get under the copper there.
- **How to Check**: The fab's process sheet names etching or semi-additive plating. Any other process has flexing and adhesion test data; the fab approved empty areas for lift-off.

## Related Topics

- [flex-and-rigid-flex.md](./flex-and-rigid-flex.md): bends, stiffeners, rigid-flex
- [flex-materials-and-coverlay.md](./flex-materials-and-coverlay.md): films, foils, coverlay
- [connectors-press-fit-and-hardware.md](./connectors-press-fit-and-hardware.md): hot-bar pads
- [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md): finishes
- [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md): via types, hole copper
- [dfm-and-fabrication.md](./dfm-and-fabrication.md): ordinary etching
- [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md): voltage spacing

## Not Covered Here

No figure is given for these. Ask the party named:

- Size of tear stops, and the tear strength below which they are needed (fab, film maker).
- Dimensional change of a finished flex circuit (film and laminates: [flex-materials-and-coverlay.md](./flex-materials-and-coverlay.md), FLM-08, FLM-19, FLM-20), etch compensation, width of dummy edge lines, plating tolerance over a flex panel, component hole tolerance in flex (fab).
- Form and size of strain relief beside a lap-soldered flex, and of bevel, wrap and nib at an edge card end (assembler, connector maker).
- Smallest pad and pitch for pressed bumps, resistance and current of adhesive, zebra and printed contacts (supplier).
- Volume at which roll-to-roll pays, cost of flex features (quotes).
- Microbump pitch by film thickness, line and space of printed conductors (fab): the printed figures are unreliable.

## Quick Review Checklist

- [ ] The fab makes the smallest pitch and via in the planned volume (FLP-01)
- [ ] The stack names film, foil and laminate type; the fab marked its processes (FLP-02)
- [ ] Every hole type names a process that can make it; "possible" ones have the fab's consent (FLP-03)
- [ ] Vias meet process and film criteria or have written fab confirmation. Confirm small runs, leading-edge sizes, drilling below 0.25 mm and plasma etching in volume (FLP-04)
- [ ] No layer rules out the hole process, except copper first etched open or oxide-treated for a CO2 laser; difficult and slow layers have the fab's method; laser vias are cleaned (FLP-05)
- [ ] Etched blind vias have a copper opening on one side, through holes on both; plasma blind vias get a second copper etch (FLP-06)
- [ ] Small holes were priced for each possible process (FLP-07)
- [ ] The drawing gives hole copper and panel or holes-only plating (FLP-08)
- [ ] Pitch fits total etched copper using the next thicker row between values, or written fab yield evidence covers it (FLP-09)
- [ ] Verify line, space and pitch separately. Below 50 µm pitch require alignment better than ±10 µm for both methods. At these pitches confirm fab-proven direct imaging or collimated exposure through a glass mask or fab-qualified substitute (FLP-10)
- [ ] Lines too narrow to etch are semi-additive, with base, plating and finished width given (FLP-11)
- [ ] Widths are marked as finished; fine groups have dummy edge lines outside isolation gaps, grounded where coupling matters, or the fab needs none (FLP-12)
- [ ] The finest pitch is not on a panel-plated layer, or the fab gave its plating range (FLP-13)
- [ ] Rings, openings and edges still pass with the fab's material shift over the longest distance (FLP-14)
- [ ] Tight dimensions are marked, and panel size and correction method agreed (FLP-15)
- [ ] Each stiffener and extra process has a purpose; the fab commented on the outline (FLP-16)
- [ ] The cutting method is named, and radii, holes and slots meet its limits; copper other than edge contacts keeps its distance to the outline (FLP-17)
- [ ] Each slit ends in a hole, and the drawing forbids nicks and tears (FLP-18)
- [ ] Component and tooling holes have own tolerances; one tooling set is for the outline cut (FLP-19)
- [ ] The fab's conveyors suit flex, and it guides thin sheets (FLP-20)
- [ ] Each connection is listed as permanent, separable with matings, or switch (FLP-21)
- [ ] Match connector pitch and bump pattern, meet process pitch and verify voltage spacing. For low-current zebra strips check contact resistance and current rating against load (FLP-22)
- [ ] Each open copper area's finish suits its joint (ENIG vs electroplated Ni/Au named), mating contact, pitch (HASL ≥ 0.5 mm), and wire-bond method; no pure tin beside close conductors; non-gold separable contacts passed contact tests, tin/solder-to-tin pairs thermal/vibration tests (FLP-23)
- [ ] Every flex soldered to a board has strain relief on the assembly drawing (FLP-24)
- [ ] Adhesive joints follow the data sheet in pitch, finish and temperature (FLP-25)
- [ ] An edge card end has the connector's thickness and a wrapped or nib lead-in (FLP-26)
- [ ] Flex ends without stiffener plug only into ZIF connectors; contact side, thickness and latch access are right (FLP-27)
- [ ] Pressure contacts on flex are sprung, and a mating test covers the specified number (FLP-28)
- [ ] The connector fits its task and is supported, or the assembler needs no support (FLP-29)
- [ ] No supply, high-current or precision net uses a zebra strip; switches match the dome maker's drawing and carry no hazardous voltage (FLP-30)
- [ ] Anchor both ends until bonding. Check notches for simultaneous cutting and bonding. Meet foil pitch or document specialized TAB capability (FLP-31)
- [ ] Punched windows are at least 1.0 mm (39 mil) wide; smaller ones are lasered, or etched within the limit for their film (FLP-32)
- [ ] TAB fits its standard web with ≥40 µm flying-lead pitch and evidence for foil exceptions. Confirm yield or record risk for double-sided microvia TAB with fine flying leads (FLP-33)
- [ ] Bump location, pitch, height, shape and metal are on the drawing (FLP-34)
- [ ] Printed silver carries no power, fast signals or solder joints, and is covered beside other potentials where moisture gets in (FLP-35)
- [ ] Moisture-proof packing and a drying step are specified (FLP-36)
- [ ] Critical traces pass applicable electrical checks at the agreed local reduction. Check uniform narrowing separately (FLP-37)
- [ ] Roll-to-roll is planned only for high volume of a standard construction, with a quote (FLP-38)
- [ ] No press-fit part in a flexible area and no welded fine-pitch joint (FLP-39)
- [ ] The flex was qualified at the real solder peak, on samples like the product, with every rework heat counted (FLP-40)
- [ ] The copper process is etching or semi-additive, or another one with test data (FLP-41)
