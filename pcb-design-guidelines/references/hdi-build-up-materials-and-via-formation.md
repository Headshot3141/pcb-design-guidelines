# HDI Build-Up Materials and Via Formation

## When to Read This

- You are choosing the dielectric for the microvia layers of an HDI board, or writing its callout.
- You are agreeing with a fab how microvias are made: laser, photo, plasma, paste or other.
- Your layout has laser-drilled blind vias, and you need the laser's requirements for pads, foil, glass and alignment targets.
- A fab quotes a process or dielectric by trade name or abbreviation (ALIVH, BBIT, ABF, RCC) and you need to know what it is.
- You are weighing chips-first modules, imprinted circuits or embedded optical waveguides.

Where to start:
- First HDI board, laser microvias: HDM-01, HDM-02, HDM-04, HDM-05, HDM-07, HDM-13, HDM-14.
- Checking a stackup proposed by the fab: HDM-05, HDM-06, HDM-07, HDM-08, HDM-10, HDM-12, HDM-14.
- Small pads or small vias: HDM-03, HDM-12, HDM-15, HDM-16, HDM-29.
- Any-layer or paste-via board: HDM-22, HDM-23, HDM-30.

Terms: build-up layer = dielectric and copper added outside the core. Capture pad = pad at the top of a microvia. Landing pad = pad on the deeper layer where the microvia ends: "target pad" in the other files, "capture pad" at some fabs, so ask. Reinforced = with glass or aramid fiber. RCC = resin-coated copper foil, also called RCF. PID = photoimageable dielectric. LD = laser-drillable glass style. UV/YAG = ultraviolet solid-state laser. CO2 = infrared laser.

## Core Rules & Quantitative Guidelines

<!-- rule: HDM-01 -->
### Name Dielectric, Via Process and Metallization
- **Action**: Before layout starts, get three facts from the fab for every microvia layer: the dielectric, how the via is formed, and how it is made conductive. Compare suppliers on all three, not on a trade name.
- **Limit / Target** (fab capability): Options that have been used are in the table. About 21 combinations have been in use.
- **Conditions**: The usual combination is a laser via with electroless plus electroplated copper (HDM-02). Many build-up dielectrics have no IPC specification sheet, so the fab must supply their data.
- **Exceptions / Trade-offs**: The process changes the layout dimensions little. It does change the hole shape (HDM-17), the registration (HDM-15, HDM-16) and the materials you can use (HDM-02). Trace, space and pad sizes are in [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md).
- **How to Check**: The stackup note or the fab's quote has an entry for all three facts on each microvia layer. "HDI process" or a trade name alone is not an answer (HDM-30).

| Fact | Options |
| :--- | :--- |
| Dielectric | Photosensitive liquid or dry film; thermally cured liquid or dry film; RCC; FR-4 cores and prepregs; polyimide film; thermoplastics |
| Via formation | Laser (UV/YAG, UV excimer, CO2); photo process; mechanical drilling; plasma; printed via paste; etched solid copper posts; imprinting |
| Metallization | Electroless plus electroplated copper; electroless copper only; conductive paste; solid metal |

<!-- rule: HDM-02 -->
### Laser Vias by Default, Matched to the Dielectric
- **Action**: Prefer laser microvias. Check each process against the dielectric below.
- **Limit / Target** (fab capability): See the table.
- **Conditions**: Only laser works with all four structures. Cured resin improves registration over photovias. Skip vias need laser: [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md).
- **Exceptions / Trade-offs**:
  - Copper reflects CO2. Confirm how the fab opens it (HDM-12, HDM-13).
  - Glass is possible with thin or spread glass (HDM-07) and clean holes (HDM-18).
  - Plasma does not etch through glass. The sources mark plasma in RCC as conditional and do not say why (known drawback: HDM-21). They mark plasma in thermally cured resin as "No", but one text says that glass-free, nonphotoimageable resin can be plasma-etched.
- **How to Check**: Check each microvia process and surface pair. Require written justification for conditional pairs. Reject "No" except plasma in thermally cured resin with supporting cross-sections.

| Via process | Copper foil on glass-reinforced dielectric | RCC | Thermally cured resin, no foil | Photoimageable resin |
| :--- | :--- | :--- | :--- | :--- |
| Laser, UV/YAG | Conditional alone: cross-sections showing clean holes and intact landing pads (HDM-13) | Yes | Yes | Yes |
| Laser, CO2 | Conditional: etched window, direct through thin darkened foil or UV opening (preferred). CO2 alone needs the same cross-sections as UV alone | Conditional: etched window or direct through thin darkened foil | Yes | Yes |
| Photovia | No | No | No | Yes |
| Plasma | No | Conditional | No | No |

<!-- rule: HDM-03 -->
### Via Process by Diameter and Count
- **Action**: Choose diameter before process. Below 0.20 mm (8 mil) plan laser or other nonmechanical vias. Above 12 mil (0.30 mm) plan mechanical blind holes.
- **Limit / Target** (fab capability, approximate values read from a chart; confirm with your fab): See the table.
- **Conditions**: Photo, plasma, chemical etching and pressed bumps (HDM-22) form all vias in a layer at once, so via count adds no time. Laser and mechanical drills work sequentially.
- **Exceptions / Trade-offs**:
  - At 8 to 12 mil price both methods. Mechanically drilling through holes below 8 mil costs more.
  - Other rates: CO2 in bare resin 330 to 420/s, laser generally 500 to 1,000/s, mechanical 200/min. Laser is faster for small blind holes in resin or RCC. UV alone in glass prepreg (3 to 50/s) may be slower. Never schedule from these rates.
  - With fab evidence, HDM-29 extends only the lower end of the CO2 range to 50 µm (2 mil) and UV/YAG to as little as 20 µm (0.8 mil). Retain both upper bounds. Apply the separate HDM-29 restrictions below 50 µm and for severe cycling even inside the chart.
  - Depth limits for blind vias and drill sizes are in [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md). Materials that smear and clog a drill are better cut by a combined UV and CO2 laser.
- **How to Check**: Record formed bottom diameter before plating and, for taper, top opening. Use bottom for planning (HDM-17). Neither chart nor HDM-29 source identifies the measurement edge. Confirm matching basis and range with the fab or leave capability unverified. Compare the same opening in both sets of data. Require specific confirmation outside range, below 0.20 mm for mechanical or above 12 mil for laser.

| Process | Via diameter | Rate, vias per second |
| :--- | :--- | :--- |
| Excimer laser | 10 to 140 µm (0.4 to 5.5 mil) | 4,500 to 12,500 |
| UV/YAG laser | 25 to 155 µm (1 to 6 mil) | 70 to 200 |
| CO2 laser | 90 to 345 µm (3.5 to 14 mil) | 100 to 280 |
| Photo process | 100 to 350 µm (4 to 14 mil) | 4,000 to 23,000 |
| Plasma etching | 125 µm (5 mil) to 350 µm and larger | 10,000 to 27,000 |
| Chemical etching | 130 µm (5 mil) to 350 µm and larger | 15,000 to 41,000; the text says up to 50,000 |
| Mechanical drilling | 140 µm (5.5 mil) to 350 µm and larger | 11 to 30 |

<!-- rule: HDM-04 -->
### Choosing the Build-Up Dielectric
- **Action**: Start with thin, laser-drillable glass prepreg (HDM-07) when the build-up layer must be stable, stiff or withstand many thermal cycles. Choose RCC or another glass-free film when very thin dielectric, fast drilling or lower Dk matters more.
- **Limit / Target** (rule of thumb): See the tables. The first is one prepreg maker's rating.
- **Conditions**: Reinforced dielectrics are more stable in size, expand less and crack less in thermal cycling. Glass-free ones often have a lower Dk and may be photoimageable. RCC is the most common build-up material; its epoxy types behave like FR-4 without the glass.
- **Exceptions / Trade-offs**:
  - Cracks are common in glass-free build-up dielectrics in thermal cycling. In one thermal shock test, vias in them cracked at the pad, while UV/YAG laser vias in glass-reinforced dielectric had no failure. For products with severe cycling take a reinforced dielectric or ask for test data: [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md).
  - RCC has poor thickness control compared with prepreg; two-pass RCC is better than one-pass (HDM-09).
  - Nonwoven aramid drills almost as fast as glass-free film, keeps a smooth surface for fine lines, and can be combined with an FR-4 core. It absorbs more moisture; one paste-via board used low-moisture epoxy glass instead for that reason. Expansion and moisture handling are in [laminate-selection.md](./laminate-selection.md), joint life in [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md).
- **How to Check**: Write down which row of the second table decided the choice. For a glass-free film on a product with thermal cycling, the fab or supplier has shown cycling results for that film.

| Property | RCC | Conventional prepreg | 1086 LD prepreg |
| :--- | :--- | :--- | :--- |
| Dimensional stability | Poor | Good | Better |
| Thickness control | Poor | Good | Good |
| Surface smoothness | Good | Good | Better |
| Rigidity | Poor | Good | Good |
| Handling | Good | Good | Good |
| Drillability by laser | Excellent | Poor | Good |

| Main need | Dielectric |
| :--- | :--- |
| Laser vias and stability together | 1086 LD or similar uniform-glass prepreg |
| Fewest changes for a standard fab | Any copper-clad dielectric (HDM-08) |
| Thinnest dielectric, fastest laser drilling | RCC or resin film |
| Fast laser drilling with low in-plane expansion | Nonwoven aramid |
| Large openings, or very many vias on small panels | PID (HDM-19) |
| High signal speed | RCC with a low-Dk/Df resin (HDM-10) |

<!-- rule: HDM-05 -->
### Minimum Build-Up Thickness by HDI Category
- **Action**: Use the Type III minimums below. Get written fab confirmation for thinner layers.
- **Limit / Target** (standard value, IPC-2226 figures as sorted into categories A to C by a handbook; confirm against the current revision): See the table.
- **Conditions**: Type III only (two microvia layers on one or both sides). A gives best yield, C is hardest. For other structures get applicable limits. Geometry: [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md).
- **Exceptions / Trade-offs**:
  - **These are manufacturing limits, not insulation values.** No voltage is stated with them. Where the two layers carry very different voltages or the gap is safety insulation, take the minimum from [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md), even if the fab can go thinner.
  - Some products are thinner than category C: RCC down to 25 µm (1.0 mil) finished (HDM-09), polyimide PID at 37 µm (HDM-20), and nonwoven aramid with an equivalent thickness of 1.9 mil (48 µm).
  - A thin dielectric keeps the microvia short enough to plate. The foil above it counts in the depth: [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md). General board thickness is in [stackup-and-materials.md](./stackup-and-materials.md).
- **How to Check**: Default by function: compare pressed microvia build-up (including glass prepreg) with HDI dielectric, core with core, other bonding prepreg with prepreg, total with board. The source does not resolve overlap. For Category A build-up prepreg (75 µm as dielectric, 100 µm as prepreg), leave applicability unverified until the fab confirms the mapping. Verify separate safety thickness where applicable.

| Minimum | Category A | Category B | Category C |
| :--- | :--- | :--- | :--- |
| HDI dielectric | 75 µm (3 mil) | 62.5 µm (2.5 mil) | 50 µm (2 mil) |
| Core | 100 µm (4 mil) | 62.5 µm (2.5 mil) | 50 µm (2 mil) |
| Prepreg | 100 µm (4 mil) | 62.5 µm (2.5 mil) | 50 µm (2 mil) |
| Board | 725 µm (29 mil) | 600 µm (24 mil) | 500 µm (20 mil) |

<!-- rule: HDM-06 -->
### Callout by IPC-4104 Slash Sheet
- **Action**: Name a dedicated build-up dielectric by its IPC-4104 slash sheet, for example IPC-4104/1. Name the core, and any ordinary glass prepreg in the microvia layers, by IPC-4101. The two standards number their sheets differently.
- **Limit / Target** (standard value; confirm against the current revision): See the table.
- **Conditions**: IPC-4104 applies only to the HDI layers. Each sheet gives engineering and performance data of a dielectric, a conductor or a combination. Related documents are IPC-4101, IPC-4102, IPC-4103, IPC-CF-148 and IPC-MF-150. IPC-4101 callouts are in [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md).
- **Exceptions / Trade-offs**: Many dielectrics have no sheet. Then name the product and its supplier. Contact the supplier for special needs.
- **How to Check**: Every microvia dielectric in the stackup has a slash sheet number whose group matches the material, or a product name with its supplier.

| Material group | IPC-4104 sheets |
| :--- | :--- |
| Resin-coated foil | 12, 13, 19 to 22 |
| Photoimageable, nonreinforced | 1, 2, 7 to 10, 16 |
| Nonphotoimageable, nonreinforced | 6, 11, 17, 18 |
| Nonwoven aramid | 5, 23 |

<!-- rule: HDM-07 -->
### Glass Styles for Laser Microvias
- **Action**: In glass-reinforced microvia layers use one or two plies of thin glass, and call out a uniform (spread) style such as 1086 or 1087, or a style marked LD. Do not use heavy glass there.
- **Limit / Target** (fab capability): Resin content of 62 percent in a supplier's 1080, 1080 LD and 1086 LD prepregs; general advice is close to 70 percent. Fabric data of that supplier are in the table.
- **Conditions**: Resin ablates much faster than glass. At one laser setting a glass-rich spot can keep glass over the landing pad while a resin-rich spot is over-ablated. Uniform glass gives straighter via walls and a flatter, cleaner bottom.
- **Exceptions / Trade-offs**: Plain 106 or 1080 also work and are often tried first, but have open windows between the yarns, which puts the landing pad at risk (HDM-14). Glass data and resin fill are in [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md).
- **How to Check**: The stackup names the glass style of each laser-drilled opening. It is a uniform or LD style with one or two plies. For plain 106 or 1080 the fab has shown cross-sections of vias in that glass, with clean landing pads.

| Fabric | Thickness | Yarns per inch, warp × fill | Yarn width, warp | Base weight |
| :--- | :--- | :--- | :--- | :--- |
| 1080 | 0.057 mm (2.24 mil) | 60 × 48 | 0.19 mm (7.5 mil) | 48 g/m² |
| 1080 LD | 0.045 mm (1.77 mil) | 60 × 48 | 0.28 mm (11.0 mil) | 48 g/m² |
| 1086 LD | 0.045 mm (1.77 mil) | 60 × 61 | 0.29 mm (11.3 mil) | 55 g/m² |

<!-- rule: HDM-08 -->
### Copper-Clad or Unclad Dielectric
- **Action**: Default to copper-clad build-up. Discuss thin clad or unclad alternatives at any trigger below.
- **Limit / Target** (rule of thumb): Trigger on line width ≤75 µm (3 mil), space ≤75 µm or via diameter <75 µm. Either line or space alone triggers review by default.
- **Conditions**: Clad dielectric needs the fewest changes to a standard process and has the longest record with blind vias.
- **Exceptions / Trade-offs**: Etching thick foil limits fine lines and makes more waste. Plated copper on unclad dielectric bonds reliably only after much process work: ask for peel strength data (HDM-11). Etch limits by copper thickness are in [dfm-and-fabrication.md](./dfm-and-fabrication.md).
- **How to Check**: Check minima per layer. At any trigger verify starting copper and plating method with the fab.

<!-- rule: HDM-09 -->
### Resin-Coated Copper Thickness and Two-Pass Foil
- **Action**: Plan RCC layers inside the range of finished thickness on the market. Where the dielectric must not fall below a minimum, call out two-pass (C-stage plus B-stage) RCC.
- **Limit / Target** (fab capability; confirm with your fab): Finished dielectric 25 to 76 µm (1.0 to 3.0 mil). Most common foils are 1/2 oz (about 18 µm, 0.7 mil) and 3/8 oz (about 13 µm, 0.5 mil). Unreinforced coated microfoils go down to 9 to 12 µm (0.35 to 0.5 mil).
- **Conditions**: In two-pass foil the cured layer next to the copper stops the inner circuits from coming closer to the foil, while the B-stage layer flows around them. One-pass foil has one layer that must flow, fill and hold the thickness. RCC usually forms the outer dielectric, between layers 1 and 2 and between n and n−1.
- **Exceptions / Trade-offs**: The cured layer secures a minimum distance only as thick as itself. It does not turn the layer into safety insulation (HDM-05). RCC adds little stiffness (HDM-27).
- **How to Check**: The callout says one-pass or two-pass, the finished thickness over copper, and the foil. For two-pass foil it gives the thickness of the C-stage layer, which is at least your minimum.

<!-- rule: HDM-10 -->
### Electrical Data of Resin-Coated Copper
- **Action**: Calculate with the supplier's data for the chosen RCC at your frequency. For layers limited by speed or loss, ask for a low-Dk/Df resin such as polyphenylene ether (PPE) instead of epoxy.
- **Limit / Target** (measured example, one RCC): Dk 3.4 and Df 0.0205, both at 1 MHz. See the table for the rest.
- **Conditions**: The values are from one product. The codes in brackets give the conditioning before the test (C-24/23/50 for Dk and Df). Dk and Df are for 1 MHz: do not use them at GHz frequencies.
- **Exceptions / Trade-offs**: **The electric strength is a breakdown value from a short test, never an allowed voltage, a spacing or an insulation thickness.** Take those from [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md). Other coated foils without reinforcement read lower in Dk at 1 MHz: [high-speed-materials-and-loss.md](./high-speed-materials-and-loss.md).
- **How to Check**: The impedance calculation names the RCC product, its Dk and the frequency. No thickness in the design notes is justified by a V/mil figure.

| Property of one RCC (material data) | Value |
| :--- | :--- |
| Electric strength (D-48/50): breakdown, not allowed voltage | 1776 V/mil (about 70 kV/mm) |
| Insulation resistance (conditioning C-96/35/90) | 2.65 × 10⁵ MΩ |
| Surface resistivity (E-24/125; C-96/35/90) | 6.60 × 10⁸ MΩ; 4.71 × 10⁸ MΩ |
| Volume resistivity (E-24/125) | 7.17 × 10⁷ MΩ-cm |

<!-- rule: HDM-11 -->
### Qualification Questions for a Build-Up Dielectric
- **Action**: Before you commit to a build-up dielectric, get the fab's or supplier's answer to each question in the list.
- **Limit / Target** (rule of thumb): Many equipment makers want a copper adhesion of at least 6 lb/in (about 1.1 N/mm, 1.08 kg/cm) for 1 oz copper; the source counts 35.6 µm for 1 oz.
- **Conditions**: Ask for a higher adhesion on handheld products that must survive drop tests. If adhesion is critical, prefer a laser-via dielectric or RCC. RCC comes with a known peel strength; with liquid resin it depends on the cure and on the etching of the resin surface.
- **Exceptions / Trade-offs**: Fillers in the resin raise adhesion, but some slow down CO2 drilling. A thick coat is therefore often made in two passes, for example 40 µm unfilled resin with 20 µm filled resin on top, 60 µm (2.4 mil) in total. Peel strength compares only equal materials and foils: [laminate-selection.md](./laminate-selection.md).
- **How to Check**: Every question has a written answer. Peel strength is at least 6 lb/in for 1 oz copper, or a lower value was accepted in writing. The thermal shock data cover the planned number of build-up layers.

Questions:
- Is it chemically compatible with the core material and its process?
- Does plated copper stick well enough, and at which copper thickness was that measured?
- Does it keep a reliable distance between the copper layers?
- Does it meet the thermal needs, and is Tg high enough for wire bonding and rework?
- Does it survive thermal shock with several build-up layers: solder float, accelerated cycling, several reflows?
- Does it plate reliably to the bottom of the smallest microvia?
- For bare resin surfaces: is leftover plating catalyst removed? See [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md).

<!-- rule: HDM-12 -->
### Thin Outer Foil on Laser-Drilled Layers
- **Action**: On laser-drilled build-up layers use thin starting copper, and expect the fab to thin the foil further before drilling. Use these layers mainly for signals.
- **Limit / Target** (fab capability; confirm with your fab): See the table.
- **Conditions**: Thin foil speeds up drilling, makes window etching easier, gives finer lines, and shortens the microvia to be plated.
- **Exceptions / Trade-offs**: Thin outer copper does not mean thin copper on the layer where the via ends: HDM-14. Copper weights by layer are in [stackup-and-materials.md](./stackup-and-materials.md).
- **How to Check**: For each build-up layer the stackup shows starting foil, thinned foil and finished copper. The thinned value fits the row of the fab's laser method.

| Laser method | Foil at drilling |
| :--- | :--- |
| UV/YAG through the foil, fast | 6 to 9 µm (0.24 to 0.35 mil) |
| CO2 through etched windows in RCC | Thinned; ask for the value |
| CO2 directly through the foil | Less than 5 µm (0.2 mil) and darkened. Etched to about 5 µm, then the surface treatment takes 1 µm more |
| Same, with ultrathin RCC | 3 to 5 µm foil on a 70 µm (2 oz) carrier that is peeled off |

<!-- rule: HDM-13 -->
### Laser Type by Surface Structure
- **Action**: Ask which laser the fab uses on each microvia layer and compare it with the table. Expect a combined UV and CO2 laser for copper foil on glass-reinforced prepreg.
- **Limit / Target** (fab capability, speeds as stated by one source): See the table.
- **Conditions**: A laser via is made in two steps: open the copper, then remove the dielectric down to the landing pad. Copper thickness governs the first step; type and amount of glass and filler govern the second. The fab must set both for each diameter and construction, so list all in the inquiry. UV cuts copper, resin and glass. CO2 removes resin fast, but needs desmear and is reflected by copper.
- **Exceptions / Trade-offs**:
  - The sources disagree on CO2 and glass: a chart caption says it ablates only resin, the process text says it cuts glass more cleanly than UV. In the combined method CO2 follows after UV has cut the copper and part of the glass.
  - Slow drilling matters most in high-volume phones with up to 650,000 to 700,000 microvias per m² (about 420 to 450 per in²). Servers, routers and base stations have about a tenth of that, so drilling cost matters little. Automotive microvia boards also have foil on prepreg.
- **How to Check**: The quote names the laser per layer. The pair of surface and laser stands in the table as suitable or preferred. UV/YAG alone or CO2 alone in glass prepreg passes only with cross-sections of clean holes and intact landing pads.

| Surface | Laser | Remarks |
| :--- | :--- | :--- |
| Resin without foil | CO2: suitable, fastest; UV/YAG: suitable | CO2: 20,000 to 25,000 holes per minute; a dual head adds about 70 percent |
| RCC | UV/YAG, alone or plus CO2: suitable | UV/YAG alone: about 100 to 300 holes per second; no window needed; best position accuracy |
| RCC | CO2: suitable with etched windows or direct drilling | Windows limit small pads (HDM-15). Direct drilling is 30 to 40 percent slower than bare resin |
| Foil on glass prepreg | UV/YAG plus CO2: preferred | UV opens the copper, CO2 finishes the hole; no extra alignment |
| Foil on glass prepreg | CO2 alone: conditional | The copper must first be opened by etching, or thinned and darkened (HDM-12) |
| Foil on glass prepreg | UV/YAG alone: avoid if possible | About 3 to 50 holes per second; can leave glass fibers and damage the landing pad |

<!-- rule: HDM-14 -->
### Landing Pad Under a Laser Via
- **Action**: Provide solid landing copper under each laser via. Default: 1 oz (34.3 µm, 1.35 mil) present immediately before drilling that via.
- **Limit / Target** (fab capability): Most 0.5 oz designs had opens in one account. No minimum by laser type is given.
- **Conditions**: The beam must remove all resin and glass and still leave copper. CO2 leaves the landing copper intact, except when pulses overheat it. UV removes a little, mostly near the rim of the via. Keep the dielectric above landing pads even in thickness: a UV beam set for thick resin or a glass crossing damages the pad where resin is thin or the glass is open.
- **Exceptions / Trade-offs**: The 2003 advice specifies neither laser nor process stage. Fine lines and stacked layers favor thin starting foil. Prefer CO2 finishing and uniform glass or RCC.
- **How to Check**: Check solid pads by DRC or inspection. Check the fab stackup at each drilling step, including previous plating and thinning. Exclude later plating. A starting foil weight or final thickness alone leaves this check unverified. Require written fab confirmation for thinner landing copper naming thickness, laser and dielectric.

<!-- rule: HDM-15 -->
### Copper Windows and Small Pads
- **Action**: When capture and landing pads are smaller than 250 µm (10 mil) on RCC, do not accept CO2 drilling through conventionally etched windows. Agree on one of the methods in the list.
- **Limit / Target** (fab capability): 250 µm (10 mil) pad diameter, on the surface and on the landing layer.
- **Conditions**: The etched window decides where the hole goes. If the window is off center from the landing pad, the hole runs down beside the pad into the dielectric below, a serious defect.
- **Exceptions / Trade-offs**:
  - Methods for smaller pads: UV/YAG or combined UV and CO2; window etching with laser direct imaging, which keeps the CO2 speed; CO2 direct drilling through thinned foil; liquid resin instead of RCC.
  - At 250 µm and above, windows the size of the via, etched with the outer image, are a sound method and reduce misregistration between via and outer copper. They do not correct an error to the landing pad.
- **How to Check**: Find the smallest capture and landing pad of all microvias on RCC. If one is below 250 µm, the fab has named one of the four methods.

<!-- rule: HDM-16 -->
### Laser Alignment and Registration Allowance
- **Action**: Ask the fab what its laser aligns to, and add the targets it wants to the artwork. If it aligns to an inner layer, place targets on that layer near each part that uses blind vias. The microvia pads must cover the fab's total registration error, not only the laser accuracy.
- **Conditions**: The laser aligns to x-ray drilled holes, to ordinary drilled holes, to the next inner layer, or to a mix. For an inner layer it first clears a square window above the target (skiving), so that the camera sees a cross or circle. Keep needed traces and pads out of these windows. At HDI feature sizes fabs commonly use laser direct imaging, without artwork film.
- **Exceptions / Trade-offs**: The sources differ on who supplies the targets: the designer, or the fab as panel features such as fiducials or an etched dot mask. Settle it in writing. For sequential boards the drill and rout data must be split by process step.
- **How to Check**: The order notes say who adds the targets, on which layer and where. No needed copper lies in the skived windows. The fab's registration figure includes:
  - position accuracy of the laser and uneven hole diameters
  - panel movement after cure, and with temperature and humidity
  - alignment of the exposure machine, and movement of the artwork

<!-- rule: HDM-17 -->
### Tapered Via Shape
- **Action**: Ask for microvias that are wider at the top than at the landing pad. Reject bowl-shaped walls and copper that overhangs the hole mouth.
- **Conditions**: A taper plates better on wall and bottom than a straight wall. Tapered CO2 holes are made with two or three pulses. A third pulse belongs in a second pass over the panel, because three in a row can overheat the landing pad and leave smear.
- **Exceptions / Trade-offs**:
  - With etched windows, a beam much wider than the window gives a bowl; one slightly wider, and pulsed, avoids most of it; one slightly narrower leaves a small step after plating, which thinner foil reduces.
  - Not every process gives this shape: see the table. The hole at the landing pad is the smaller one, so state which diameter you mean ([vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md)).
- **How to Check**: For plated microvias, request a cross-section of the smallest via, before and after plating. No foil edge hangs over the hole and the wall has no bulge. The top is wider than the bottom, or the process is one of the straight types in the table and the plated copper is complete down to the landing pad.

| Process | Usual shape |
| :--- | :--- |
| Laser | Tapered; drawings often show it straight |
| Photo, liquid PID | Tapered |
| Photo, dry-film PID | Nearly vertical |
| Plasma, blind via | Bowl shaped, wider at the top, foil overhangs |
| Abrasive blast | Cup shaped |
| Wet etching | Wider at the top, or cup shaped |
| Mechanical drilling or punching | Straight |
| Hole filled with conductive paste (solid, not plated) | Straight in one figure, tapered in another |
| Bumps pierced through the dielectric (solid, not plated) | Wider at the bottom |

<!-- rule: HDM-18 -->
### Clean Laser Vias
- **Action**: For laser vias in glass-reinforced dielectric, require that the fab removes loose glass fibers and smear before plating. Ask how it checks this.
- **Limit / Target** (typical values): Blasting with aluminum oxide particles of about 20 µm, or an excimer laser for smear, each about 30 seconds per panel side.
- **Conditions**: Glass fibers left in the hole led to cracks through the via in a thermal shock test of vias made with a combined UV and CO2 laser. Chemical cleaning is possible; mechanical cleaning is preferred.
- **Exceptions / Trade-offs**: If burnt (carbonized) via walls are a problem, an ultrashort-pulse laser, 0.3 to 20 ps, can reduce or avoid them. It vaporizes the material with little heating around the hole.
- **How to Check**: The fab names its cleaning step. A cross-section of a via in the actual glass shows no fibers in the plating and no resin between plating and landing pad.

<!-- rule: HDM-19 -->
### When a Photovia Fits
- **Action**: Consider photovias only for very dense via patterns on small panels, mainly chip package substrates, or for large openings in the build-up layer. For ordinary boards stay with laser vias.
- **Limit / Target** (rule of thumb): The process pays above about 50,000 vias on an 18 × 24 in (457 × 610 mm) panel, which is about 115 per in² (18 per cm²). Users limit the panel to about 400 × 400 mm (16 × 16 in), so compare the density, not the panel count.
- **Conditions**: All holes are made in one exposure, so their number does not change the panel cost. The same holds for hole area: rectangular openings for embedded parts cost no more time. When the source was written, this was the only economical way to open large areas.
- **Exceptions / Trade-offs**: The resin shrinks in the final cure, after the holes are made, so holes move at random and the next pattern is hard to register. Small holes are hard to form, and only fabs in Japan then used it in volume. Phone boards exceed the 115 per in² and are still laser drilled, so density alone does not decide. Embedded parts are in [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md).
- **How to Check**: Calculate vias per in² of the panel for each build-up layer. For a photovia proposal, the density is above the value or large openings are needed, the panel fits, and the fab has shown its via-to-pattern registration.

<!-- rule: HDM-20 -->
### Choosing a Photoimageable Dielectric
- **Action**: Start with an epoxy PID. Take polyimide only if Tg, thermal expansion or Dk decides. Choose dry film for small capture pads and a flat surface, liquid for safe plating of the via.
- **Limit / Target** (rule of thumb; material data in the second table): See the tables. Ratings run from +2 (excellent) to −1 (poor). Typical thickness is 50 µm (2.0 mil) for liquid epoxy, 37 µm (1.5 mil) for liquid polyimide and 63 µm (2.5 mil) for dry-film epoxy.
- **Conditions**: Dry film gives nearly vertical walls, so the top opening and capture pad are smaller for the same bottom diameter. Liquid gives tapered walls. It follows the circuits below and often needs leveling, though many liquids level themselves. In one process (SLC) a dry film had virtually the same electrical data as the liquid. Other products differ: see the second table.
- **Exceptions / Trade-offs**:
  - These films have no glass: check thermal cycling (HDM-04). The three epoxy products expand 60 to 70 ppm/°C; no value is given for the polyimide.
  - Most epoxy types give a plated copper adhesion of at least 1.1 kg/cm (1.1 N/mm, 6 lb/in) at 25 µm copper. Product A below guarantees less.
  - The Dk of product D rises from 1 MHz to 1 GHz, which is unusual: ask for the value at your frequency.
  - Final cure is 145 to 175°C for four typical products; one description says 160°C for about one hour. The core must stand it.
- **How to Check**: The data sheet of the chosen PID gives thickness, Tg, expansion and Dk at your frequency. Tg covers rework and wire bonding (HDM-11). The capture pad was sized for the wall shape of the chosen form.

| Factor | Epoxy | Acrylate | Polyimide |
| :--- | :--- | :--- | :--- |
| Cost | +2 | +2 | −1 |
| Processability | +2 | +2 | −1 |
| Dk | 0 | 0 | +1 |
| Tg | 0 | −1 | +2 |
| Thermal expansion | +1 | −1 | +2 |
| Moisture | +1 | +1 | −1 |
| Adhesion on laminated copper | +2 | +1 | −1 |
| Adhesion of plated copper | +1 | +1 | −1 |
| "MIR" (not explained in the source) | +1 | 0 | 0 |
| Sum | +10 | +5 | 0 |

| Material data | A: liquid epoxy | B: liquid epoxy | C: liquid polyimide | D: dry-film epoxy |
| :--- | :--- | :--- | :--- | :--- |
| Dk at 1 MHz | 3.2 | 3.4 to 4.0 | 2.8 | 3.4 |
| Dk at 10 MHz / 1 GHz | - | - | - | 4.1 / 4.2 |
| Df at 1 MHz / 1 GHz | <0.01 / - | 0.02 / 0.015 | 0.004 / - | 0.007 / 0.01 |
| Tg | 140 to 180°C | 135°C | 300°C | 170°C |
| Expansion, ppm/°C | 60 to 70 | 60 to 70 | - | 60 to 70 |
| Peel strength | >9 N/cm (>5 lb/in) | 14 N/cm (8 lb/in) | - | - |
| Tensile modulus | - | 3.0 to 3.5 GPa | - | 2.8 GPa (4.0 × 10⁵ psi) |

<!-- rule: HDM-21 -->
### Plasma Vias
- **Action**: Use plasma etching mainly for through holes in thin flexible film. For a plasma-etched blind via, require a second copper etch that removes the overhanging foil at the hole mouth.
- **Limit / Target** (fab capability): Plasma-etched RCC layers on an FR-4 core (PERL process) have been produced as 4 to 12 layers, with buried vias and with through holes drilled before or after.
- **Conditions**: Plasma etches equally in all directions, and the copper foil is the mask. The undercut grows with depth. Through holes in film are etched from both sides, so the undercut stays harmless. In a blind via it is usually too large for reliable plating.
- **Exceptions / Trade-offs**: One source calls the process several times slower than others in volume production and sees it for small numbers of demanding flex and rigid-flex boards. In thin flex with very many holes per panel it can still be cheaper than a CO2 laser, because all holes are etched at once: [flex-fabrication-and-terminations.md](./flex-fabrication-and-terminations.md). The second etch also thins the surface copper, which helps fine lines. Newer equipment is claimed to avoid the bowl shape; ask for proof. RCC for this process comes with epoxy, BT, cyanate ester or PPE resin.
- **How to Check**: The process sheet shows the second copper etch for blind vias. A cross-section shows no foil edge over the hole. The dielectric is free of glass (HDM-02).

<!-- rule: HDM-22 -->
### Any-Layer Boards With Paste or Bump Vias
- **Action**: Consider paste-via or bump-via boards for thin commercial products such as phones, where any layer must connect to any other. Place these vias directly under the surface pads, and get the fab's design rules before layout.
- **Limit / Target** (fab capability; typical design rule, ALIVH-G phone board): 100 µm (4 mil) line and space; 200 µm (8 mil) via with 400 µm (16 mil) pad.
- **Conditions**: The vias are not plated. In standard ALIVH and BBIT the copper is patterned after the vias are in place, so registration is less critical. Finished two-sided layer pairs are then joined in one lamination, or single layers are added step by step. ALIVH-FB and the newer BBIT are pressed several times. Ask the fab to inspect and test finished pairs before lamination.
- **Exceptions / Trade-offs**:
  - Proprietary: the source names one company each for BBIT and NMBI, CMK and other Japanese licensees for ALIVH, a six-firm group for PALAP. Look for a second source before committing.
  - The ALIVH-G board, 8 layers, 0.8 mm (32 mil), passed two reflows and one rework, 500 thermal shocks from −25 to 125°C, 1000 h at 85°C and 85 percent humidity, and a phone drop test at 1.5 m. That is no proof for harsher use.
- **How to Check**: You have the fab's design rules, its reliability data for your temperature range, and its test plan for any layer pairs. A second supplier is named, or the risk is accepted.

| Process | Via | Structure and use |
| :--- | :--- | :--- |
| ALIVH | Laser hole filled with copper paste | Epoxy-aramid laminate; 6 to 10 layers in one lamination. ALIVH-G uses epoxy glass, with stacked microvias in the outer layers |
| ALIVH-FB | Same, 50 µm (2 mil) vias | 12.5 µm (0.5 mil) polyimide film; wire-bond and flip-chip substrates |
| BBIT | Cured silver-epoxy bumps pressed through standard FR-4 prepreg | Low-cost consumer boards; vias of a layer made at once, no drilling. A newer version with laser-drilled prepreg serves chip substrates |
| NMBI | Solid copper bumps etched from thick foil | Film or liquid dielectric; example bump 130 µm (5 mil) at its base |
| PALAP | Metal paste in patterned thermoplastic (PEEK) layers | One lamination for all layers; low Dk for high frequency; material can be recycled |

<!-- rule: HDM-23 -->
### Sintered Copper-Tin Paste Vias Between Layer Pairs
- **Action**: Where finished layer pairs of different materials must be joined, for example a flex pair to a rigid core or heat spreader, ask for sintered copper-tin paste vias in the bonding layer. Check that all materials stand the paste cure.
- **Limit / Target** (measured example): Cure is 30 min drying at 85°C, 2 min at 215°C and 40 min at 175°C. Up to four layer pairs (eight copper layers) have been joined.
- **Conditions**: The paste (transient liquid phase sintering, TLPS; OrmeLink) becomes a solid metal joint. The pairs can be polyimide film, FR-4 or BT, joined by a high-temperature adhesive with laser-cut or punched holes.
- **Exceptions / Trade-offs**: The published resistivity and sheet resistance of the paste contradict each other, so take the via resistance from the supplier and measure it.
- **How to Check**: The Tg and temperature rating of film, adhesive and laminate were compared with 215°C for 2 min and 175°C for 40 min. The supplier has given the resistance per via at your diameter.

| Example or property | Value |
| :--- | :--- |
| Paste via / pad | 100 µm / 100 µm (4 mil) |
| Plated via in the flex pair | 25 µm (1 mil) |
| Line / space | 37 µm / 50 µm (1.5 / 2 mil) |
| Printed traces from the same paste | 200 µm (8 mil) on 400 µm (16 mil) pitch, 28 to 38 µm (1.1 to 1.5 mil) thick |
| Adhesion, tensile pull, on FR-4 with Tg 125°C | 1300 psi (9.0 MPa) minimum |
| Adhesion, tensile pull, on copper | 2921 psi (20.1 MPa) average |

<!-- rule: HDM-24 -->
### Chips-First, Carrier-Formed and Imprinted Circuits
- **Action**: Use these structures only when the benefit in the table is a firm requirement, and qualify the one supplier with a sample build first.
- **How to Check**: The requirement that needs the structure is written down. The supplier has built a sample with your line, pad and layer count.

| Structure | Benefit | Drawback |
| :--- | :--- | :--- |
| Chips-first HDI for multichip modules | Laser vias connect directly to the aluminum pads of ordinary chips, without wire bonds, gold or bumps; very fine geometry; reliable enough for military use | Chips are bonded to a finished polyimide flex circuit (film usually 25 or 50 µm, 1 or 2 mil) before the wiring is done. The sputtering equipment limits the panel size |
| Carrier-formed build-up (Meiko-BU): surface pattern plated on a steel carrier, then laminated | Surface copper flush with the dielectric, vias under pads, no solder mask needed; can be bonded to FR-4 as a stiffener | More expensive because of the carriers |
| Imprinted circuits (ToolFoil): traces, pads and vias molded as recesses, then metallized | Every board copies one master, without resist, exposure or registration; high yield expected | A laboratory process when the source was written. Example features: 12 mil (0.30 mm) pads with 17 µm copper, 4 mil (0.10 mm) traces with pads on 25 mil (0.64 mm) pitch |

<!-- rule: HDM-25 -->
### Embedded Optical Waveguides
- **Action**: Consider polymer waveguides inside the board only for very-high-bandwidth links between boards or chips. Keep the slower buses electrical. Put the waveguide on an inner layer, with prepreg between it and the copper above, and place the optical packages directly over its ends.
- **Limit / Target** (project target: IBM milestone for 2015, published in 2010; not a limit): 360 Gbps over 0.15 m (6 in), 6.5 pJ per bit, 9 GBps per mm².
- **Conditions**: The optical layer is cladding, core, cladding, coated on a normal inner layer and imaged. It may stand alone or share the layer with copper traces. Each package end needs an opening through all layers above and a mirror at waveguide level. The transmitter is a laser array (VCSEL), the receiver a photodiode array. Example lamination: 150 to 350 psi (1.0 to 2.4 MPa), 180°C, 1 hour.
- **Exceptions / Trade-offs**: Electric and magnetic fields do not disturb light. Claimed against the electrical equivalent: waveguides 8, buses 20, cables 10 and connectors 7 times smaller, connectors also 20 to 40 percent faster, and 10,000 times more information in a 100 µm (4 mil) guide with many wavelengths. Packaging is 80 percent of the device cost.
- **How to Check**: A calculation shows that a copper link misses its loss budget at this rate ([high-speed-materials-and-loss.md](./high-speed-materials-and-loss.md)). In the layout, no copper, via or part lies in the light openings, on any layer between package and waveguide.

<!-- rule: HDM-26 -->
### Waveguide Polymer
- **Action**: Select by loss at operating wavelength, soldering temperature, damp heat and light stability. Within a polymer, comparable values favor 840 nm over 1300 or 1550 nm. Missing entries and the <1.0 bound cannot establish a ranking.
- **Limit / Target** (material data): Loss in dB/cm in the table. Good polymers stand a solder temperature above 230°C, decompose above 350°C and are tested to Telcordia 1209 and 1221 at 85°C and 85 percent humidity.
- **Conditions**: Loss of the waveguide in dB = value × length in cm, without the losses of mirrors and coupling.
- **Exceptions / Trade-offs**: Many polymers fail a check: polymer optical fiber is stable only below 80°C, laser dyes fade within days in light, and some delaminate or absorb moisture. "Above 230°C" does not prove that a polymer survives lead-free reflow, which is hotter: [laminate-selection.md](./laminate-selection.md).
- **How to Check**: Compare loss of the longest guide with the allocation for propagation alone. Example: 0.02 dB/cm × 30 cm = 0.6 dB. Add mirror, coupling and any other path losses for the module budget. Missing contributions leave total loss unverified. Check supplier data for peak reflow, damp heat duration and lamination.

| Polymer (maker) | 840 nm | 1300 nm | 1550 nm |
| :--- | :--- | :--- | :--- |
| Halogenated acrylate (Allied Signal) | 0.01 | 0.03 | 0.07 |
| Acrylate (JDSU/R&H) | 0.015 | 0.110 | 0.6 |
| Acrylate (Allied Signal) | 0.02 | 0.2 | 0.5 |
| Halogenated acrylate (Hitachi/NTT) | 0.02 | 0.07 | 1.7 |
| Siloxane (Dow Corning) | 0.02 | 0.4 | - |
| Polysilane film (Nippon Paint) | 0.02 | 0.1 | <1.0 |
| Polydimethylsiloxane (ILFA/Wacker) | 0.023 to 0.027 | 0.3 | - |
| Halo-polyacrylate (Exxelis) | 0.025 | 0.4 | 0.8 |
| Silesquioxane (Dow Chemical) | 0.031 | 0.05 | 0.5 |
| Polysiloxane (Fujitsu) | 0.17 | 0.43 | - |
| Polynorbornene (BF Goodrich) | 0.18 | - | - |
| Polyetherimide (General Electric) | 0.24 | - | - |
| Benzocyclobutene (Dow Chemical) | 0.8 | 1.5 | - |
| Epoxy-NanoSU-8-50 (Asahi) | - | 0.3 | - |
| Fluorinated polyimide (Amoco) | - | 0.4 | 1.0 |
| Teflon AF (DuPont) | - | 0.4 | - |
| Acrylate monomers (Optical interLink) | - | 0.6 | - |

## Common Pitfalls, Myths & Trade-offs

<!-- rule: HDM-27 -->
### Myth: Build-Up Layers Stiffen the Board
- **Action**: Calculate stiffness and handling strength from the glass-reinforced core alone when the build-up layers are RCC, resin film or PID.
- **Conditions**: The glass gives a board its rigidity. Glass-free layers add thickness but little stiffness.
- **Exceptions / Trade-offs**: Build-up layers of glass prepreg, such as 1086 LD, do add rigidity.
- **How to Check**: In the stackup, add up only the layers with glass. The stiffness check uses this thickness, not the total.

<!-- rule: HDM-28 -->
### Myth: Every Small Hole Is Laser Drilled
- **Action**: Ask how each hole of 6 mil (0.15 mm) or less will be made. Do not assume a laser, and do not rely on a mechanical drill near or below 4 mil (0.10 mm).
- **Limit / Target** (fab capability): Mechanical drilling becomes a special challenge near 4 mil (0.10 mm) and below.
- **Conditions**: Two chapters of the main source disagree. One says most holes of HDI size are still drilled mechanically, the other that laser is the clear winner by volume among HDI processes. A third contradicts itself on whether a mechanical drill can make microvias at all. The default for blind microvias stays laser (HDM-02).
- **Exceptions / Trade-offs**: One HDI process (HITAVIA) was developed for mechanical drilling: RCC or prepreg layers are drilled, plated and laminated in sequence. A mechanical drill makes a straight wall (HDM-17). Rules for mechanical blind vias are in [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md).
- **How to Check**: The drill table has a column with the process, laser or mechanical, for every hole of 6 mil or less.

<!-- rule: HDM-29 -->
### Trade-Off: Very Small Microvias and Landless Vias
- **Action**: Do not make microvias smaller than routing needs. Go below 50 µm (2 mil) only with a UV/YAG laser and the fab's agreement, and stay above 50 µm for severe thermal cycling. Treat vias without pads as a special process to agree on, never as a DRC setting.
- **Limit / Target** (fab capability; confirm with your fab): CO2 mass-production minimum 50 µm (2 mil). UV/YAG reaches 20 to 30 µm (0.8 to 1.2 mil), production scale unspecified.
- **Conditions**: The UV spot can be as small as about 20 µm wide (under 1 mil). It drills more slowly than CO2, most of all from about 125 µm (5 mil) up, where it must circle the hole. The CO2 spot is about 100 to 350 µm (4 to 14 mil).
- **Exceptions / Trade-offs**: Microvias of 50 µm failed after 100 cycles from −65 to 150°C in a test where larger ones survived, though one figure of the same test shows a 3 mil (76 µm) microvia as a failure. For severe cycling get test data at that size too: [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md). Landless vias raise density and ease registration. They were shown with plasma vias and are possible with imprinted circuits; no sizes are given.
- **How to Check**: List the microvias by diameter at the landing pad. None is below 50 µm without UV/YAG and the fab's agreement. On a product with severe thermal cycling all are above 50 µm, and the fab has shown cycling data for those of about 3 mil (76 µm) or less. None lacks a pad unless the fab has written design rules for it.

<!-- rule: HDM-30 -->
### Reading Process and Dielectric Trade Names
- **Action**: Translate a trade name into the three facts of HDM-01 with the tables. Then ask whether the product is still made, and by whom.
- **Conditions**: The lists are partial and dated: a listed product may no longer be sold.
- **Exceptions / Trade-offs**: Many photoimageable films can also be laser drilled. A film from the nonphotoimageable group can never be used for photovias.
- **How to Check**: The approved material and process list shows for each trade name the type from the tables, the current supplier, and the date of confirmation.

| Process name (company) | Via made by | Connection |
| :--- | :--- | :--- |
| CLLAVIS, PPBU, HDI (chips-first, HDM-24), Meiko-BU (carrier-formed, HDM-24) | Laser | Electroplated copper |
| HITAVIA (Hitachi) | Mechanical drill | Electroplated copper |
| DYCOstrate (Dyconex) | Plasma | Electroplated copper |
| SLC (IBM), DV Multi-PID (NEC) | Photo process | Electroplated copper |
| IBSS-AAP/10 (Ibiden) | Photo process | Electroless copper |
| DV Multi-AD (NEC) | Photo process in a figure, but laminates and RCC in the text: ask | Electroless copper |
| SSP (Ibiden) | Laser | Plated copper bumps |
| FACT-EV (Fujikiko) | Photo process | Plated copper posts |
| NMBI, NMTI (North Corp.); DYCOre (Dyconex) | Etching | Etched solid copper bumps |
| ALIVH (Matsushita) | Laser | Copper particles in epoxy |
| PALAP (Denso and others) | Laser | Copper paste |
| OrmeLink (Ormet) | Laser, plasma or photo | Sintered copper-tin paste |
| BBIT (Toshiba) | Bumps pierce the prepreg | Silver-epoxy paste |
| PARMOD (Parelec) | Drill, laser or photo | Metallo-organic paste, copper or silver |
| Unimec (Namics) | Punch or drill | Silver, palladium and copper pastes |
| MSF (Shinko), VIL (Victor) | Laser | Conductive paste |

| Dielectric type | Trade names |
| :--- | :--- |
| Photoimageable, liquid | Probelec 81/7081, Envision PDD-9015, MACu Via-C, MultiPosit 9500 CC |
| Photoimageable, dry film | ViaLux 81, DynaVia 2000 |
| Not photoimageable, dry film | Ajinomoto ABF |
| Not photoimageable, liquid or ink | TBR-25A-3, HBI-200BC, MACuVia-L, Envision liquid, BF Goodrich polynorbornene |
| Not photoimageable, form not stated | 3M electronic bonding film |

## Related Topics

- [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md): via types, microvia depth against diameter, drills, pads.
- [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md): structure types, sizes by category, skip vias, embedded parts.
- [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md): microvia life and tests.
- [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md): IPC-4101 callouts, glass, resin content.
- [laminate-selection.md](./laminate-selection.md): core laminate, reflow, aramid, peel strength.
- [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md): insulation between layers, breakdown ratings.
- [stackup-and-materials.md](./stackup-and-materials.md): board thickness and copper weight by layer.

## Not Covered Here

- Allowed voltage across a build-up dielectric. The sources give breakdown data only. Use the applicable safety standard named in [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- Current rating and resistance of microvias and paste vias. Use the fab's or paste supplier's data, and measure.
- Minimum landing pad copper per laser type, and registration error of laser, photo and plasma processes. Use the fab's design rules.
- Bend radius, spacing and coupling tolerance of embedded waveguides. Use the optical module and polymer suppliers' design rules.
- Which named dielectrics and processes are still sold. Ask the fab and the supplier.

## Quick Review Checklist

- [ ] For each microvia layer the fab has named dielectric, via process and metallization (HDM-01)
- [ ] Verify process compatibility with each surface dielectric. Require written fab justification for conditional pairs and cross-sections for plasma in thermally cured resin (HDM-02)
- [ ] Compare the same formed opening against both applicable process bounds on a confirmed basis. Apply HDM-29 to small laser vias. Require specific fab confirmation outside the range, for mechanical holes below 0.20 mm (8 mil) or for laser holes above 12 mil (0.30 mm) (HDM-03)
- [ ] Glass-free build-up film on a product with thermal cycling has cycling data (HDM-04)
- [ ] Check Type III minimums by function. Confirm overlapping rows with the fab and get written agreement for thinner values (HDM-05)
- [ ] Where facing layers have a high voltage difference, or the gap is safety insulation, the thickness comes from the safety standard, not from an HDI minimum; no thickness anywhere rests on a V/mil figure (HDM-05, HDM-10)
- [ ] Build-up dielectrics are called out by IPC-4104 sheet, glass prepregs by IPC-4101, others by product and supplier (HDM-06)
- [ ] Laser-drilled prepreg has one or two plies of uniform or LD glass, or of plain 106 or 1080 with clean cross-sections from the fab (HDM-07)
- [ ] For lines or spaces of 75 µm (3 mil) or less, or vias below 75 µm, starting copper and plating method are agreed (HDM-08)
- [ ] RCC with a required minimum thickness is the two-pass type, and its stated C-stage thickness is at least that minimum (HDM-09)
- [ ] The impedance calculation uses the Dk of the chosen build-up product at the right frequency (HDM-10, HDM-20)
- [ ] All qualification questions have written answers; peel strength is at least 6 lb/in (1.1 N/mm) for 1 oz copper, or a lower value was accepted in writing; thermal shock data cover the planned number of build-up layers (HDM-11)
- [ ] The stackup shows starting, thinned and finished copper of the build-up layers, and the thinned value fits the fab's laser method (HDM-12)
- [ ] The laser type fits the surface structure of each layer; UV/YAG or CO2 alone in glass prepreg is backed by cross-sections (HDM-13)
- [ ] Verify solid landing copper under every laser via. Below 1 oz at drilling, require written fab confirmation of thickness, laser and dielectric (HDM-14)
- [ ] Microvia pads below 250 µm (10 mil) on RCC do not use CO2 drilling through conventionally etched windows (HDM-15)
- [ ] Laser alignment targets are agreed: who adds them, layer and place; no needed copper lies in the skived windows; microvia pads cover the fab's total registration error (HDM-16)
- [ ] A cross-section shows a plated microvia without bulge or overhanging foil: tapered, or for a straight-hole process with complete copper at the bottom (HDM-17)
- [ ] The fab removes glass fibers and smear from laser vias in glass-reinforced dielectric (HDM-18)
- [ ] Via density or large openings, panel size and registration data support any photovia proposal (HDM-19)
- [ ] Plasma-etched blind vias get a second copper etch (HDM-21)
- [ ] For a paste-via or bump-via board, the fab's design rules and reliability data are on file, and the second source is settled (HDM-22)
- [ ] With sintered paste vias, film, adhesive and laminate stand the paste cure of 215°C (HDM-23)
- [ ] On every layer between optical package and waveguide end, the light opening is free of copper, vias and parts; longest guide fits its allocation and full path fits module budget; the polymer has data for your reflow peak, damp heat and lamination (HDM-25, HDM-26)
- [ ] No microvia is below 50 µm (2 mil) without a UV/YAG laser and the fab's agreement; for severe thermal cycling all are above 50 µm, with cycling data for those of about 3 mil (76 µm) or less (HDM-29)
- [ ] Trade names are translated, and current supply is confirmed (HDM-30)
