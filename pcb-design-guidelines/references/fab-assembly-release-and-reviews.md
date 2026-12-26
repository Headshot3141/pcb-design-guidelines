# Release Data, Drawings and Notes for Fab and Assembly

## When to Read This

- Preparing release packages for fab, assembler and test house.
- Choosing Gerber, ODB++ or IPC-2581, or exporting drill data, netlist, parts list or placement file.
- Writing fabrication or assembly drawings, hole tables, stackups or notes, or marking DNP parts and coating keepouts.

This file specifies required data and wording; values belong to linked files. Fill in [bracketed] text. Terms: finished size = hole size after plating and finish; Tg, Td = laminate glass transition and decomposition temperatures; AVL = approved vendor list for an internal part number; DNP = do not populate; CAM = fab data preparation.

Where to start:
- Simple two-layer board: RLS-01 to RLS-05, RLS-09, RLS-11, RLS-12, short drawing (RLS-15, RLS-16, RLS-37).
- Fabrication notes: RLS-18, tables of RLS-19 to RLS-23, then RLS-11, RLS-13, RLS-24, RLS-25, RLS-36.
- Multilayer or controlled-impedance board: RLS-15 to RLS-17, RLS-10, RLS-14, RLS-26.
- Assembler release: RLS-01, RLS-28 to RLS-33.

## Core Rules & Quantitative Guidelines

<!-- rule: RLS-01 -->
### What Each Receiver Needs
- **Action**: Prepare one package each for fab, assembler and production test, from the same released revision. Send every table line that applies.
- **Conditions**: Missing data stops the job. Keep the table of routing rules and the supply voltage of each power layer on an internal engineering drawing, not for outsiders.
- **Exceptions / Trade-offs**:
  - A fab can build from layer images, drill data, outline and layer order alone. Send the netlist all the same (RLS-12).
  - Simple board, one fab assembling too: with its agreement send three files (archive, placement file, parts list). Include Gerbers with outline, drills and tools, netlist, fabrication drawing (RLS-37), assembly drawing, instructions, applicable paste data and all remaining applicable items in the archive. No content waived. Supply separate files if required.
  - Send the parts list before the layout is final, to find price, lead time and discontinued parts early.
  - One source says most fabs also require foil thickness, stack height, revisions of drill and rout files, coupon handling, even press cycles, etch rates and plating current. Agree who supplies each. Useful extras: your DFM results with criteria, and part positions, to fit mask clearances to the soldering process.
- **How to Check**: Map each receiver's rows to files or embedded data. Explain exclusions.

| Item | Fab | Assembler | Test | Rule |
| :--- | :--- | :--- | :--- | :--- |
| Contents list, contact, README | Yes | Yes | - | RLS-02 |
| Images of all copper, mask and silkscreen layers | Yes | Outer layers | - | RLS-03 |
| Paste layers | See RLS-03 | Yes, for the stencil | - | RLS-03 |
| Outline and cutouts | Yes | Yes | - | RLS-04 |
| Drill and tool data | Yes | Yes | - | RLS-09 |
| Netlist | Yes | - | Yes | RLS-12 |
| ODB++ or IPC-2581 | If allowed | If allowed | If allowed | RLS-05, RLS-06 |
| Fabrication drawing with stackup, hole table and notes | Yes | - | - | RLS-15 |
| Drawing of the assembly panel, if boards ship in one | Yes | Yes | - | [panelization-and-board-outline.md](./panelization-and-board-outline.md) |
| Parts list, plus AVL for assembler purchases | - | Yes | - | RLS-28, RLS-29 |
| Placement file | - | Unless declined per RLS-31 | - | RLS-31 |
| Assembly drawing and instructions | - | Yes | - | RLS-32 to RLS-34 |
| Schematic | - | If it tests | Yes | - |
| Code for programmable parts | - | Yes | - | - |
| Test point file | - | If the board is tested | Yes | [dft-and-bringup.md](./dft-and-bringup.md) |
| Packing and delivery instructions | Yes | Yes | - | - |

<!-- rule: RLS-02 -->
### File Names, Contents List and README
- **Action**: Put part number, revision and function into every file name. Add a contents list and a README that explains everything unusual, even if nobody asks for them.
- **Conditions**: Examples: 424242_B_LAYER_1.PHO, 424242_B_DRILL.DRL, 424242_B_FABDWG.DXF. TOP.GBR names neither board nor revision. File extensions differ between CAD tools, so the list must say what each file is.
- **Exceptions / Trade-offs**:
  - For a small order without document control, start all files the same, for example with your name, then file type, board name and date code, joined by underscores, without spaces.
  - Instructions can also go on their own Gerber layer, where the fab is less likely to miss them. It may be taken for copper (RLS-04), so name it as text and list it in the README as "not copper".
- **How to Check**: From names and list alone, a stranger can tell the board, revision and purpose of every file, and which odd features are meant.

The list and README hold: board number, revision, release status and date; every file with its content; the stackup to be built; intended oddities, such as joined nets (RLS-14); who owns the design and what may not be passed on; name and contact of the designer.

<!-- rule: RLS-03 -->
### One Image File per Layer
- **Action**: For separate artwork, export one file for each copper layer, both solder masks, both silkscreens and both paste layers, plus outline and drill data. Add files for via plugging or test probing where used.
- **Limit / Target** (typical names, they differ between tools): See the table for a two-layer board. Each further copper layer adds one file.
- **Conditions**: The drill file is easily forgotten, because some tools export it separately.
- **Exceptions / Trade-offs**: The assembler or stencil maker needs the paste layers even if the fab gets them too. Draw them as in [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md). Leave out a layer the board does not have, such as bottom paste with no parts there, and say so in the list.
- **How to Check**: Count: copper files equal the layer count of the stackup, and there is an outline and a drill file with hole coordinates. A drill report alone (for example .DRR) is not a drill file.

| Content | Top | Bottom |
| :--- | :--- | :--- |
| Copper | .GTL | .GBL |
| Solder mask openings | .GTS | .GBS |
| Silkscreen (legend, overlay) | .GTO | .GBO |
| Paste openings | .GTP | .GBP |
| Outline or keepout | .GKO | same file |
| Holes | .DRL or a text file | same file |

<!-- rule: RLS-04 -->
### Outline In, Other Mechanical Layers Out
- **Action**: Always include one layer with the finished outline and the cutouts, and say which line is the finished edge. Leave out every other mechanical layer unless the fab needs it.
- **Conditions**: The router follows the outline. Without it many fabs will not start, because they cannot tell your board from the next one on the panel. Mechanical layers printed as copper by mistake short pads and traces.
- **Exceptions / Trade-offs**:
  - A keepout layer can serve as the outline layer. In one convention the finished edge is the middle of its strip, see [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md). State this, or the board comes out in another size.
  - CAD tools normally write no router program. Supply outline and cutouts, and let the fab make the tool path. Outline data and tolerance: [panelization-and-board-outline.md](./panelization-and-board-outline.md).
- **How to Check**: In a viewer the outline is one closed line with the dimensions of the drawing. Each remaining mechanical layer has a stated reason in the contents list.

<!-- rule: RLS-05 -->
### Choosing the Output Format
- **Action**: Confirm formats with fab and assembler. Without a reply default to RS-274X, Excellon and IPC-D-356. Use ODB++ or IPC-2581 with receiver acceptance and company approval (RLS-06). Check embedded nets per RLS-12 and RLS-13.
- **Conditions**: Prefer a format that needs no guessing: nothing defined outside it, layer order and nets included, copper areas as outlines. What is missing the fab rebuilds by hand, and small unapproved changes slip in.
- **Exceptions / Trade-offs**: Intelligent formats carry more, but not every fab reads them. The sources, several years old, call RS-274X the most universal and expected IPC-2581 to need years to spread. Confirm before you send only one of them. Tools should write RS-274X by default; check it.
- **How to Check**: The receiver has confirmed the format in writing or lists it. Open a Gerber file as text: the apertures are defined inside. If they are in a separate list, it is RS-274-D: export again.

| Format | Contains | Use |
| :--- | :--- | :--- |
| RS-274-D with separate aperture list | Coordinates with code numbers for widths and pads | Avoid. There is no standard for the list |
| RS-274X | One layer image with embedded apertures | Default for artwork, always with drill files and netlist |
| Excellon (NC drill) | Hole positions and tool numbers | Default for drilling (RLS-09) |
| ODB++ | Layers, drills, nets, parts; can hold parts list and AVL | One data set for fab, assembly and test |
| IPC-2581 | Same scope, vendor independent, built on ODB++ | Same. IPC-2584 lists what a bare board needs |
| GenCAM (IPC-2511), IPC-D-350, DirectCAM | Neutral CAM formats | Only if the receiver asks for them |
| Native CAD database | Schematic, parts, packages; no plain view of the copper layers | Assembly and test, never the only data for the fab |
| PDF, HP-GL, HP-GL-II, PostScript | Drawings | Drawings only |

<!-- rule: RLS-06 -->
### Intellectual Property in Intelligent Files
- **Action**: Decide for each receiver whether it gets ODB++, IPC-2581 or the native database, and record the decision.
- **Conditions**: These files hold parts, pins and connections, which software can turn back into a CAD database.
- **Exceptions / Trade-offs**: Benefits: fab and assembler can compare their work with your intent and sort out part rotation, and inspection systems load part positions and packages. An archived neutral copy survives a change of layout tool. If you hold them back, netlist, placement file and complete drawings must carry this information.
- **How to Check**: The project file names each receiver, what it got, and who approved it. The README says what is confidential.

<!-- rule: RLS-07 -->
### Planes and Pours in Gerber Files
- **Action**: Export planes and pours as areas defined by their outline, not filled with overlapping drawn lines. Set the export so that cutouts do not produce self-intersecting polygons.
- **Conditions**: A drawn fill only approximates the shape and makes large files. RS-274X cannot directly describe a hole inside an area. One path from the outline around the hole and back makes a polygon whose edges touch. CAM may refuse it, and resizing and copper area become unreliable.
- **Exceptions / Trade-offs**:
  - Two clean methods: copper areas with positive polarity and holes drawn over them with negative polarity, or the plane split into positive pieces that leave the holes open.
  - One source lists positive planes among the causes of trouble at the fab, without a reason. Another finds them easier to read. Default: planes as positive layers, as in [layout-setup-and-routing-strategy.md](./layout-setup-and-routing-strategy.md), unless the fab asks for negatives. State the polarity of each plane file.
- **How to Check**: Load each plane file in a viewer from another maker: no self-intersecting polygon, every antipad open, and no pattern of drawn lines in a pour.

<!-- rule: RLS-08 -->
### Units, Number Format and Special Shapes
- **Action**: State the unit (inch or mm) and the position of the decimal point for every drill file, and for any other file that does not carry them. Define every special pad shape completely, above all thermal reliefs.
- **Conditions**: Excellon and similar machine files can hold plain digits without unit or scale. RS-274X files state their coordinate format themselves. If CAM must rebuild a complex pad from a vague description, small errors may surface only at your customer.
- **Exceptions / Trade-offs**: The definition may be a text file or stand at the start of its file. If RS-274-D cannot be avoided, send the exact aperture table.
- **How to Check**: Import the drill file as stated and overlay it on the copper: every plated hole lies in its pad, and the pattern has the right size. A viewer shows opening and spokes of each thermal relief as drawn.

<!-- rule: RLS-09 -->
### Drill and Tool Files
- **Action**: Supply drill files with position and tool number of every hole: plated, unplated, blind, buried and laser. Add a tool list with diameter and basis (RLS-11), plated or not, number format, file name and, for blind and buried vias, the first and last layer.
- **Conditions**: Laser vias also need the stackup, because the laser settings depend on copper thickness, glass style and resin.
- **Exceptions / Trade-offs**:
  - Plated and unplated holes may share a file if the tool list separates them clearly. One sample set keeps them in two files.
  - Backdrilled holes need their own list with side, must-cut layer and must-not-cut layer: [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).
  - Say so if a slot is not in the drill data, or if holes at its ends are there for reference only. Slots: [panelization-and-board-outline.md](./panelization-and-board-outline.md).
- **How to Check**: Use a separate file or section per span. Within each span and plating group, map each actual hole (exclude reference marks) by coordinate to one symbol and one file/tool number. Reconcile counts both ways (RLS-10).

<!-- rule: RLS-10 -->
### Hole Table on the Drawing
- **Action**: Tabulate drill symbol, count, size, plating, tolerance and use. Give distinct requirements (including treatments) separate symbols, adding columns or keyed notes as needed. Give each blind or buried span its own table. Label dedicated press-fit rows “press-fit” and list permitted finishes per [connectors-press-fit-and-hardware.md](./connectors-press-fit-and-hardware.md).
- **Limit / Target** (format example, not a recommendation): See the table. Size tolerances: [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).
- **Conditions**: The fab checks drill positions, tool numbers and embedded or separate tool definitions against this table. Include countersinks. Show datum and axis directions.
- **Exceptions / Trade-offs**:
  - Exclude cutouts too large to drill per [panelization-and-board-outline.md](./panelization-and-board-outline.md).
  - Some sources want a symbol plot for inspection, others find layer 1 sufficient. Default to the plot if generated, otherwise show layer 1.
- **How to Check**: Sum mapped hits across tools for each symbol and across symbols for each tool. Match row counts, tool counts, span totals and overall total without duplicates. Keep distinct uses and tolerances separate even for a shared tool. If locations cannot be assigned, request a map and leave `unverified`.

| Symbol | Quantity | Finished size | Plated | Tolerance |
| :--- | :--- | :--- | :--- | :--- |
| A | 262 | 0.254 mm (10 mil) | Yes | +3/−10 mil |
| B | 20 | 0.813 mm (32 mil) | Yes | ±3 mil |
| C | 6 | 0.737 mm (29 mil) | Yes | ±3 mil |
| D | 4 | 2.720 mm (107 mil) | No | ±3.15 mil |
| E | 2 | 2.600 mm (102 mil) | Yes | ±3 mil |

<!-- rule: RLS-11 -->
### Finished, Drilled or As-Formed Size
- **Action**: State whether hole sizes are finished, drilled, or as-formed before plating. Use finished sizes for through holes (letting the fab choose the drill) unless pad stacks depend on a specific drill; specify microvia diameters as formed before plating (at the target pad): [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md) (HDI-10).
- **Conditions**: Plating narrows plated through holes, so the fab drills larger. Reading a drilled size as finished yields oversized holes and undersized rings; the reverse stops leads fitting.
- **Exceptions / Trade-offs**: One dense-board sample gives drilled sizes matching its pad stacks and forbids changing them (suits vias in tight pads). Mark such rows "drilled, do not change", mark microvia tables "formed (before plating)", and never mix kinds unmarked in one column.
- **How to Check**: "finished", "drilled", or "formed (before plating)" appears in the header or every row. Lead holes fit lead data. Returned via drills keep the ring of [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).

Sample note: "Hole sizes are finished sizes including plating and surface finish unless marked drilled or formed (before plating). Combine drills only if every finished size and tolerance is met. Never change fixed drills. Preserve symbol mappings."

<!-- rule: RLS-12 -->
### Netlist With Every Release
- **Action**: Supply CAD nets with every release. Send IPC-D-356 (IPC-356) alongside Gerber and drills, or supply verified embedded nets in an accepted intelligent format.
- **Conditions**: Layer images and drills lack independent design intent. Net names and X-Y connection points support CAM checks, bare-board test and assembled-board test.
- **Exceptions / Trade-offs**:
  - One list calls the netlist important but not essential. Treat it as required, or the fab tests against its own reading of your artwork.
  - For boards with buried passive parts IPC-D-356A is better, if the fab can read it. On other boards the netlist compare generally does not need its extra data, but the bare-board test may: ask the fab.
  - With ODB++ or IPC-2581 accepted for CAM and test, no separate file is needed if CAD nets survive import and agree with the released design (RLS-13). Confirm other CAD netlist formats first.
- **How to Check**: Identify the netlist file (or container and net section) and revision in inventory, drawing and test notes. For IPC-D-356 check text records ≤80 characters per line, 317 drilled points, 327 surface pads, N/C unconnected pads.

<!-- rule: RLS-13 -->
### Netlist Compare Before the Build
- **Action**: Require independent comparison by the fab before building. Compare before release yourself where possible. In both paths extract connectivity from actual copper and drills, ignoring net labels.
- **Conditions**: Especially important on complex boards. Artwork-derived tests alone miss artwork errors: [dft-and-bringup.md](./dft-and-bringup.md).
- **Exceptions / Trade-offs**: Accept only documented ties (RLS-14). Missing independent design nets or extraction evidence leaves comparison `unverified`.
- **How to Check**: Confirm each reference against the released schematic/CAD nets independently of the manufacturing geometry. Require a written fab report naming both inputs, revisions and your decision on every difference. No unexplained differences remain. Fab DRC also covers clearances, pad diameters and registration.

Sample note: "Compare Gerber/drill extraction to supplied CAD IPC-D-356, or intelligent package extraction to embedded design nets independently checked against the same revision’s schematic/CAD netlist. Report differences. Hold until resolved. See intended shorts [table]."

<!-- rule: RLS-14 -->
### Table of Intended Shorts
- **Action**: Where two nets are joined on purpose, use a net-tie part and list each one on the fabrication drawing.
- **Conditions**: The part satisfies your DRC, but the fab's netlist compare sees a short and nearly always stops the job. Whether to join analog and digital ground at one point at all: [grounding-and-return-paths.md](./grounding-and-return-paths.md).
- **Exceptions / Trade-offs**: A net tie is a DC connection. It must never join two sides of an isolation barrier: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **How to Check**: Match each schematic tie to one row and the extracted connection by nets, layer and location. Verify ties merged by the tool against copper. Resolve missing or extra connections.

| Reference | X | Y | Layer | Nets joined |
| :--- | :--- | :--- | :--- | :--- |
| BND1 | 4.400 | 0.200 | 1 | 3V3OUT, +3.3V |

<!-- rule: RLS-15 -->
### Contents of the Fabrication Drawing
- **Action**: Draw the finished bare board and everything that becomes part of it, with tolerances and each table line that applies. The drawing also serves inspection.
- **Conditions**: CAD data give only nominal geometry, without tolerances, finish, colors and material class.
- **Exceptions / Trade-offs**:
  - Show V-scores and enlarged breakaway tabs only if you design the assembly panel, on its own drawing. Otherwise fab and assembler add them: [panelization-and-board-outline.md](./panelization-and-board-outline.md).
  - IPC-2221 and IPC-2222 name the least documentation a design should have.
- **How to Check**: Every feature that matters to an inspector has a size with tolerance or a pass criterion.

| Element | Contents |
| :--- | :--- |
| Title block | Part number, revision, release date, sheet count |
| Picture | Primary side with outline, holes or layer 1, marked areas |
| Datums and dimensions | Origin, outline, cutouts, slots, mounting holes: [panelization-and-board-outline.md](./panelization-and-board-outline.md) |
| Hole table | RLS-10, RLS-11 |
| Stackup | RLS-16 |
| Impedance table | [impedance-control.md](./impedance-control.md) |
| Notes | RLS-18 to RLS-25 |
| Table of intended shorts | RLS-14 |
| File list | Design files by layer, drills and netlist revision with standalone file or container and verified net section (RLS-12) |
| Marking areas | Place and size for the marks of the fab |
| Enlarged details | Plugged vias, edge contacts, anything the data do not define |
| Bend data | Flex only, RLS-27 |

<!-- rule: RLS-16 -->
### Stackup on the Drawing
- **Action**: Put a stackup on the drawing of every board, even a single-sided one. List the layers from primary to secondary side with the items of the table. In the picture a long bar is a plane, a short bar a signal layer. Mark each value as fixed or as reference that the fab may adjust.
- **Conditions**: It also gives a basis for the price. How much to fix: [stackup-and-materials.md](./stackup-and-materials.md). What may move for impedance: [impedance-control.md](./impedance-control.md). Have the fab review the stackup before layout, not at release.
- **Exceptions / Trade-offs**:
  - Dielectrics that set no controlled impedance and are not otherwise critical may be left to the fab, also on a board with controlled layers: write "thickness: fab to determine". Never do this between layers at very different voltages: state minimum thickness and plies, see [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
  - State foil or clad outer layers and the resin system, or that the fab may choose. Construction types: [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md).
- **How to Check**: Unless one is left to the fab, the thicknesses add up within the overall tolerance. Every copper layer has foil weight and finished thickness, every controlled layer its reference planes. Every dielectric is marked fixed, reference (REF) or left to the fab, and each one between layers at very different voltages has a minimum.

| Item | State |
| :--- | :--- |
| Each copper layer | Number, name, function (signal or plane), foil weight, finished copper; foil profile class, or product and roughness, where loss, fine lines or impedance depend on it |
| Each dielectric | Core or prepreg, pressed thickness with tolerance, dielectric constant or material; glass style and resin content if you fix them |
| Dielectric between layers at very different voltages | Minimum pressed thickness between the copper peaks that reach furthest into it; number of plies |
| Plating | Thickness on outer layers |
| Solder mask | Assumed thickness and dielectric constant |
| Whole board | Thickness with tolerance, and the surfaces it is measured between |
| Controlled traces | Width, target in ohms, tolerance, structure, reference layers |
| Registration | Limit between layers, if tighter than the fab's standard |

<!-- rule: RLS-17 -->
### Layer Names Tie Files to the Stackup
- **Action**: Use exactly the same layer names in the CAD tool, file names, stackup drawing and a table that ties each layer to its file.
- **Conditions**: Mismatched names are a common fault and can get layers stacked in the wrong order, which Gerber files do not define.
- **Exceptions / Trade-offs**: On high-speed multilayer boards copper stripes on all layers at one board edge, each longer than the one above, show the order on the finished board: [stackup-and-materials.md](./stackup-and-materials.md).
- **How to Check**: Table against stackup, top to bottom: each name, number and function agrees, and each file exists. No name, such as SIGNAL6, occurs twice.

| Order | Name | Function | Layer | File or sheet |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Mask top | Solder mask | - | SH 14 |
| 2 | Component | Signal | L1 | SH 1 |
| 3 | Ground | Plane | L2 | SH 2 |
| 4 | Power | Plane | L3 | SH 3 |
| … | … | … | … | … |
| 14 | Mask bottom | Solder mask | - | SH 13 |

<!-- rule: RLS-18 -->
### How to Write the Fabrication Notes
- **Action**: Write one numbered note per requirement: what, value with unit, tolerance, standard, and which nets, holes or areas it covers. State every special requirement that no other file defines. Have the fab read the notes back to you.
- **Conditions**: Use RLS-19 to RLS-23 as a list and strike what does not apply. The same words can mean different things to the fab.
- **Exceptions / Trade-offs**: Not every subject needs a note; many fabs already follow some. A company specification can replace repeated notes if the fab has it and the drawing names it with revision.
- **How to Check**: Each note can be passed or failed by a measurement or a look. No two notes cover the same feature with different limits. Every value traces to a requirement of this design, not to a sample (RLS-36). The fab has confirmed the notes in writing.

<!-- rule: RLS-19 -->
### Notes on Standards, Units and Material
- **Action**: Open notes with view side, units, standards and precedence, then material and thickness.
- **Conditions**: If lacking the named laminate, the fab may substitute one with similar electrical properties but lower Tg; state a required high Tg in words even when naming a product.
- **Exceptions / Trade-offs**: IPC-6011 with IPC-6012 covers rigid boards; IPC-6011 with IPC-6013 covers flex (sources name IPC-6013 for flex only; confirm whether the current revision covers rigid-flex, QLT-05). HDI layers also name IPC-6016. Class: [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md). Confirm current revisions.
- **How to Check**: Material, Tg, thickness and class match stackup and purchase order. Every dimension uses the stated unit or carries its own.

| Subject | Sample wording | Value from |
| :--- | :--- | :--- |
| View | "Primary side shown; all layers viewed from primary side, not mirrored." | - |
| Units | "Dimensions in [mm]. General tolerances: linear ±[value], angular ±[value]." | Mechanical engineer |
| Standards | "Fabricate per IPC-6011 and IPC-6012 [or IPC-6013 for flex] Class [n], revision [letter]. [HDI layers: also IPC-6016, revision [letter].] Accept per IPC-A-600 Class [n], revision [letter]." | [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md) (QLT-02, QLT-05) |
| Precedence | "If documents disagree, precedence: [list]." | Purchasing |
| Laminate | "[Material] or equivalent per IPC-4101 [sheet], Tg ≥ [value] by [method], Td ≥ [value] by [method, weight loss]. [High Tg required, no lower-Tg substitute.] [Lead-free assembly: cure system [type], peak [value] °C, [n] thermal cycles.] [Halogen-free: bromine and chlorine ≤ [value] ppm each, sum ≤ [value] ppm, by [method].] [RoHS compliant.]" | [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md), [laminate-selection.md](./laminate-selection.md) |
| Low-loss layers | "[Material] per IPC-4103 [sheet] or [product], Df ≤ [value] at [frequency] by [method], at [resin content]. Foil [class or roughness]. Inner copper treatment [name], no unapproved change." | [high-speed-materials-and-loss.md](./high-speed-materials-and-loss.md) |
| Insulation | "Dielectric between layers [x] and [y]: ≥ [value] pressed (between copper peaks), ≥ [n] plies." | [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md), [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md) |
| Copper/dielectrics | "Foil weights, finished copper and base thickness per stackup table." | [stackup-and-materials.md](./stackup-and-materials.md) |
| Thickness | "Overall thickness [value] ±[tolerance], measured [between surfaces]." | [stackup-and-materials.md](./stackup-and-materials.md) |
| Single ply | "One-ply dielectrics only if shown in an approved stackup." | [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md) |
| Flammability | "Finished board UL 94 [V-0]. Supplier certifies rating." | Product standard; rigid: [laminate-selection.md](./laminate-selection.md) (LAM-23); flex: [flex-materials-and-coverlay.md](./flex-materials-and-coverlay.md) (FLM-15) |

<!-- rule: RLS-20 -->
### Notes on Copper, Holes and Impedance
- **Action**: State finished widths, width tolerance, registration, hole copper, annular ring, unused pads, teardrops and thieving. Point to the impedance table.
- **Conditions**: Take each value from the linked file and confirm it with your fab.
- **Exceptions / Trade-offs**: Give controlled and other traces separate tolerances and say which nets each covers. Some products allow no thieving: write that. Elsewhere exclude isolation gaps by a marked area.
- **How to Check**: Repeat impedance calculation at both narrowest and widest allowed widths, and current calculation at narrowest width minus the class's allowed local reduction: [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md). Every hole falls under exactly one plating note. The impedance table lists each controlled net.

| Subject | Sample wording | Value from |
| :--- | :--- | :--- |
| Widths | "Widths in the data are finished widths. Before building, compare them with the widths in the tables on this drawing and resolve differences. Tolerance: [nets] ±[value], all others ±[value], as [minimum or overall] conductor width." | [dfm-and-fabrication.md](./dfm-and-fabrication.md) |
| Registration | "Layer to layer within ±[value]." | [dfm-and-fabrication.md](./dfm-and-fabrication.md) |
| Thieving | "Allowed on outer layers only, at least [value] from copper, [value] from fiducials and unplated holes, [value] from mounting holes and their hardware, [value] from board edges and cut lines. None over traces of the next inner layer. None in areas marked [X]." | [dfm-and-fabrication.md](./dfm-and-fabrication.md) |
| Hole copper | "Finished copper in plated holes, measured after all fab steps including the surface finish: average [value], minimum [value]." | [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md) |
| Annular ring | "At least [value] on outer layers, measured from the inside of the hole plating, and [value] on inner layers, measured from the drilled wall. No breakout where a trace enters a pad." | [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md) |
| Unused pads | "Keep both end pads of each plated span and all connected pads. [Remove unused intermediate pads / keep all pads.] Microsection coupons need pads on all layers and ≥3 of the smallest holes in line. Life coupons match product pad stacks." | [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md) (VIA-25), [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md) (QLT-12) |
| Teardrops | "Allowed on pads of [size] and smaller where the trace enters." | [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md) |
| Fine-pitch pads | "Finished width of pads at [pitch] at least [value]." | Land pattern of the part, less the width tolerance in [dfm-and-fabrication.md](./dfm-and-fabrication.md) |
| Impedance | "Controlled impedance per table [n]. Report deviations before building. Measurement report required." | [impedance-control.md](./impedance-control.md) |
| Insertion loss | "Layer [n]: at most [value] at [frequency], method [name], on coupon." | [high-speed-materials-and-loss.md](./high-speed-materials-and-loss.md) |
| Stacking stripes | "Do not remove or change the copper stripes at the edge marked [X]." | [stackup-and-materials.md](./stackup-and-materials.md) |

<!-- rule: RLS-21 -->
### Notes on Finish, Solder Mask, Silkscreen and Marks
- **Action**: Name one finish for all exposed copper and any second finish with its area. State mask standard, class, type, color, sides, thickness and registration. Specify nonconductive silkscreen ink and the place for the fab's marks.
- **Conditions**: The layer files show where mask is, not what it is. Another finish needs your written approval in advance.
- **Exceptions / Trade-offs**:
  - Give contact gold and its nickel in µin and check the unit. A template that prints 30 and 80 µm asks for about 40 times too much.
  - Solder mask classes are T (telecommunication) and H (high reliability). One template has "Type A, Class 2", as in old revisions. Use T or H and confirm with the current IPC-SM-840.
  - List mask-defined pads as the exception to "no mask on pads", or the fab may open them.
  - The UL mark is the code of a UL-recognized fab. Ask for the recognition before you order.
- **How to Check**: The finish note has type, area, and specification or thickness. Marks have a side and a free area on the drawing. Contact gold and its nickel stand in µin with a matching µm value (40 µin is about 1 µm).

| Subject | Sample wording | Value from |
| :--- | :--- | :--- |
| Finish | "All exposed copper: [finish and type: ENIG, electroplated nickel/gold, lead-free HASL with alloy, high-temperature OSP or other] per [specification, revision; or thickness of each layer, minimum to maximum, where no specification exists], coating durability category [n]. Area [X]: [second finish]." | [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md) |
| Edge contacts | "Fingers: hard gold, type [n], at least [value] µin over nickel at least [value] µin, bevel per detail [n]." | [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md) |
| Solder mask | "Liquid photoimageable mask per IPC-SM-840 Class [T or H], [color], [gloss], over bare copper, [both] sides, [minimum] to [maximum] thick, [halogen limits [value] ppm by [method], on cured mask]." | [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md) |
| Mask position | "Within ±[value] of the copper. No mask on pads except mask-defined pads [list], none on fiducials and edge contacts." | [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md) |
| Mask webs | "Keep the webs between surface-mount pads. Mask clearance may change by up to [value], without baring other copper." | [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md) |
| Silkscreen | "Nonconductive [white] ink on [sides] per artwork. No ink on pads." | [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md) |
| Fab marks | "In area [X] on the secondary side: supplier name or logo, date code, UL mark, [revision], [country of origin], [ESD mark], in copper, or in silkscreen ink if copper does not fit." | [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md) |
| Cleanliness | "Test [method], at most [value], [before mask, finished]." | [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md) |
| Test stamp | "Stamp boards that pass the electrical test in area [X]." | - |

<!-- rule: RLS-22 -->
### Notes on Via Features
- **Action**: Assign each via a treatment or “none” by hole symbol, diameter with basis (RLS-11) and layer span. For different treatments on identical geometry, use distinct symbols tied to locations by plot, coordinates, feature IDs or treatment layer.
- **Conditions**: Record via-in-pad location, blind/buried span and backdrill separately: [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md). Specify protection per [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md) (VFP-23), including tent, plug or fill, material (conductive or nonconductive), side and cap as applicable.
- **Exceptions / Trade-offs**: Distinguish tents from plugs. For protected through vias specify both sides. For VFP-08 exceptions check trapped chemistry and corrosion with the fab. Specify which masked holes must stay unfilled. Order copper fill for blind vias in pads to prevent solder voids (VFP-22).
- **How to Check**: Overlay groups on drills and mask. Each via belongs to exactly one group, each fill states cap or no cap and tents have no mask opening on specified sides.

Sample note: "Vias [symbol, span, group]: IPC-4761 Type [applicable I–VII], [if filled: material and, per type, no cap or flat flush plated cap with wrap copper ≥ [value] thick and ≥ [value] long]. Blind vias [symbol, span, group]: [copper-filled with cap status / unfilled]. Vias [symbol, span, group]: tent both sides without plugging. Other holes free of solder mask."

<!-- rule: RLS-23 -->
### Notes on Edges, Flatness, Clearance and Test
- **Action**: Specify outline and corner tolerances, edge condition, flatness, minimum electrical clearance, electrical test and panel policy for rejected boards.
- **Conditions**: Check hole-to-plane gaps, metallic inclusions, crazing and haloing against stated clearance. Opens/shorts testing cannot prove high-voltage insulation. Mark distinct clearance areas such as isolation barriers.
- **Exceptions / Trade-offs**:
  - One sample note limits warp and twist to 10 mil per inch (1 percent), looser than usual for boards with surface-mount parts. Use the limit in the linked file.
  - It also holds board dimensions to 5 mil (0.13 mm) but gives 10 mil (0.25 mm) as general tolerance. Say which features the tighter one covers.
- **How to Check**: Check tolerances for every edge, cutout and slot, clearance for each conductor pair and test note naming the revision and standalone netlist file or container and verified net section (RLS-12).

| Subject | Sample wording | Value from |
| :--- | :--- | :--- |
| Outline | "Outline data are finished dimensions. Edges and cutouts within [value] [plus/minus, or total zone]. Where no dimension is given, the outline file applies." | [panelization-and-board-outline.md](./panelization-and-board-outline.md) |
| Inside corners | "Radius [value] maximum." | [panelization-and-board-outline.md](./panelization-and-board-outline.md) |
| Edge condition | "Free of burrs, sharp edges and corners broken. No chipped mask and no exposed copper at the edge, except [contacts, stripes]." | - |
| Flatness | "Bow and twist at most [percent] per IPC-TM-650 method 2.4.22." | [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md) |
| Clearance | "Minimum electrical clearance [value]. In area [X]: [value], with no added copper, thieving or etched marks on any layer." | [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md) |
| Test | "Test 100% for opens and shorts to CAD nets [revision, standalone file or container and verified net section], at [value] V, at least [value] MΩ between nets. At most [value] V on nets with embedded capacitors." | [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md) |
| Withstand test, if the board has a barrier or layers at very different voltages | "Test [board or coupon]: [value] V [AC or DC] between [nets or layers], [value] s, no flashover or breakdown." | [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md) |
| Tighter acceptance, where needed | "High-voltage board: no measles. Haloing and edge delamination at most [value] in area [X]. No reduction below the minimum width on [nets]." | [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md) |
| Assembly panel | "Panels with rejected boards [are, are not] accepted. Coupons stay [with the panel, with us]." | Assembler |

<!-- rule: RLS-24 -->
### Tolerance on Hole Position
- **Action**: Give drilled holes without dimensions a position tolerance, and say whether the number is the diameter of the zone or the distance from nominal.
- **Limit / Target** (examples from three note sets, confirm with your fab): See the table. On the diameter they range from about 6 mil (0.15 mm) to 10 mil (0.25 mm) if the unclear ones mean distance.
- **Conditions**: Drill data hold only nominal positions. The note covers vias and component holes. Mounting and tooling holes are dimensioned from the datum with their own tolerances.
- **Exceptions / Trade-offs**: These values cover hole position only, not the shift of inner layers. Pads and antipads need the larger total in [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md). Routed holes take the tolerance of the outline.
- **How to Check**: Convert the note to distance from nominal (half the zone diameter). If it exceeds the hole position error assumed when you sized the pads, tighten the note or enlarge the pads.

| Example | Meaning |
| :--- | :--- |
| "Within 0.008 in (0.20 mm) diametric true position" | Up to 4 mil (0.10 mm) in any direction |
| "Within 75 µm (3 mil) of true position" | Not said; read as distance it is 6 mil on the diameter |
| "True position relative to CAD data not to exceed 0.005 in (0.13 mm)" | Not said; read as distance it is 10 mil on the diameter |

<!-- rule: RLS-25 -->
### What the Fab May Change
- **Action**: List each change, disposition and authorized customer approver in release notes. Forbid unlisted changes until a revised release assigns a disposition.
- **Conditions**: Sources differ on minor artwork repairs. Use explicit permissions. “Allowed” means proceed within limits. “Report” means send details to the named customer contact before proceeding. After reporting, await written approval unless expressly authorized to proceed.
- **Exceptions / Trade-offs**: “Written approval” requires the named approver’s prior written consent. Require at least this for high-voltage or isolation corrections since added or exposed copper can reduce spacing. “New release” overrides approval. Await revised data.
- **How to Check**: Match returned CAM changes to permissions, prior reports and approvals. Update CAD for design changes. Record process compensation separately: [design-reviews-and-checklists.md](./design-reviews-and-checklists.md) (RVW-28).

| Change | Default |
| :--- | :--- |
| Drill choice or combination within RLS-11 | Allowed |
| Working-film width allowance to reach finished width | Allowed |
| Unused intermediate pad removal (VIA-25), teardrops and thieving | Allowed only per RLS-20 notes |
| Acute gaps at pads/pours (acid traps; not 90° corners), pinholes, copper slivers, cut-off thermal reliefs, mask slivers/coverage, silkscreen on pads | Outside marked areas only: Report and repeat net comparison. Within: Written approval |
| Mask clearance within stated amount | Allowed; other copper stays covered |
| Width, spacing or dielectric adjusted for impedance (where marked adjustable) | Report before build: [impedance-control.md](./impedance-control.md) |
| Substitute laminate meeting full callout (sheet, Tg, Td, cure system, halogen limits, UL class), where not fixed by impedance, reflow, or CAF qualification | Report before build: [stackup-and-materials.md](./stackup-and-materials.md) (STK-25) |
| Material outside callout, any fixed material or reflow-/CAF-qualified resin, finish, layer order, single-ply dielectric, other changes listed for written approval | Written approval (with new test data for qualified resin: [laminate-selection.md](./laminate-selection.md) LAM-29, [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md) QLT-08) |
| Sizes marked "drilled, do not change" (RLS-11), finished copper thickness, stacking stripes, nets | New release |

<!-- rule: RLS-26 -->
### Proof of What Was Built
- **Action**: Order the reports of the table with the boards, and name them in the notes.
- **Exceptions / Trade-offs**: Keep lot tests apart from one-time qualification tests: [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md).
- **How to Check**: Every report ordered arrives with the boards. Stackup sheet and drawing agree line by line.

| Report | When |
| :--- | :--- |
| Confirmation of the electrical test to your netlist | Always |
| First article report | First delivery |
| Stackup sheet used to choose the laminates | First delivery, high layer count or controlled impedance |
| Microsection with hole copper readings, from coupons | When the notes set hole copper limits: [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md), [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md) |
| Finish thickness by X-ray fluorescence (OSP: on a coupon), with mean and standard deviation; for ENIG also the nickel corrosion check | When the notes set a finish specification or thickness: [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md) |
| Results for cleanliness, insertion loss, withstand voltage | Where the notes ask for the test |
| Impedance measurement | Every controlled board: [impedance-control.md](./impedance-control.md) |
| Dielectric and copper thickness, measured on the stacking stripes of one board per lot | Boards with stripes |
| Copies of the working films, or the fab's edited data | First delivery, high layer count |

<!-- rule: RLS-27 -->
### Extra Data on a Flex Master Drawing
- **Action**: For flex and rigid-flex define base materials and foil type, every bend, each stiffener or rigid-part edge where flex leaves it, electrical test and markings on the master drawing.
- **Conditions**: Inspection checks a stiffener or rigid-part transition edge only if called out (FLX-32). Time domain reflectometer (TDR) testing is not standard acceptance, so put it in the contract.
- **Exceptions / Trade-offs**: Sources give no test voltage or resistance: agree with the fab. Bare-board values: [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md). Bend radius, life, foil, stiffeners and transitions: [flex-and-rigid-flex.md](./flex-and-rigid-flex.md) (FLX-11, FLX-22, FLX-32).
- **How to Check**: Base film grade, laminate construction and foil type (not weight alone) are stated. Each bend has five values. Each stiffener/rigid-part transition edge states "fillet", "break edge" or "none". Voltage and minimum resistance have numbers.

| Subject | State |
| :--- | :--- |
| Base film, laminate and foil | Base film material, grade (not just "polyimide") and thickness (IPC-4202); adhesive or adhesiveless laminate (IPC-4204) and bonding sheets (IPC-4203); copper foil type (RA grade 7 for moving flex, ED, HD-ED, or HTE) and thickness (IPC-4562): [flex-materials-and-coverlay.md](./flex-materials-and-coverlay.md) (FLM-01, FLM-05, FLM-16, FLM-18), [flex-and-rigid-flex.md](./flex-and-rigid-flex.md) (FLX-11) |
| Bend | Location, radius, angle, direction, cycles |
| Moving flex | Endurance test: fatigue tester (minutes to hours) or simulated use (weeks to months) |
| Stiffener and rigid transition | Stiffener side (FLX-22), outline, material, thickness, adhesive; fillet or edge break on each stiffener/rigid-part edge where flex leaves it (FLX-32) |
| Coverlay | Type, film/adhesive thickness, opening pattern/data, fault limits (FLM-22, FLM-30): [flex-materials-and-coverlay.md](./flex-materials-and-coverlay.md). No rigid solder mask on flex areas |
| Dynamic flexing area | Mark moving flex area: on double-sided flex, eliminate opposite-side coverlay (for symmetry where only one conductor layer runs) and omit through-hole copper plating via plating mask / button plating (FLX-09, FLX-10) |
| Electrical test | Voltage, minimum resistance between conductors |
| Controlled impedance | TDR testing (in contract provisions) |
| Marking | Component marks; serial numbers if used |

<!-- rule: RLS-28 -->
### Contents of the Parts List
- **Action**: Export the complete assembly parts list (BOM) from the released schematic. Include unsoldered items. Give manufacturer and manufacturer part number.
- **Conditions**: Include the bare board, screws and other hardware, heat sinks, thermal compound, adhesives, coatings, wire and jumpers. A distributor number ties you to one source, and an internal number cannot be ordered.
- **Exceptions / Trade-offs**: Distributor number, link, unit cost, subtotal and footprint are useful extras. Distributor uploads require at least manufacturer, part number and quantity. IPC-2618 covers parts lists (RLS-35), but most follow no common standard: ask the assembler for its form.
- **How to Check**: Match quantities to designator counts. Account for each layout designator once, including DNP (RLS-29). Check manufacturer part numbers for purchases, every drawing item and all applicable columns.

| Column | Need |
| :--- | :--- |
| Reference designators, quantity, manufacturer, manufacturer part number | Required |
| Description, package | Advised |
| Fitted or DNP | Required if any footprint stays empty |
| Internal part number | If used, with AVL unless consigned (RLS-29) |
| Terminal finish or ball alloy, moisture sensitivity level, rated peak temperature and time | For the soldering plan: [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md), [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md) |
| "No substitute without approval" | Parts in RF paths ([impedance-control.md](./impedance-control.md)) and other critical parts |
| Packaging, washable or not, contact plating, gold leads to pre-tin, resistors to trim | Gold: [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md) (SJT-16). Where applicable: [dfa-and-assembly.md](./dfa-and-assembly.md), [connectors-press-fit-and-hardware.md](./connectors-press-fit-and-hardware.md), [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md) |

<!-- rule: RLS-29 -->
### Unfitted Parts, Variants and Approved Vendors
- **Action**: Send the variant parts list showing fitted designators and the AVL of orderable manufacturer parts for assembler purchases. Send unfitted designators to inspection and test.
- **Conditions**: Almost every design has footprints that stay empty in some variant. Without the list, inspection reports them as missing. One layout for several versions: [placement-and-floorplanning.md](./placement-and-floorplanning.md).
- **Exceptions / Trade-offs**: If you supply the parts yourself (consignment), no AVL is needed. Several vendors per part lengthen inspection programs: [dfa-and-assembly.md](./dfa-and-assembly.md).
- **How to Check**: Match variant across order, BOM, drawing and any placement file. Fitted plus DNP covers layout exactly once. For each internal number bought by the assembler verify an orderable AVL entry. Match consigned parts to BOM manufacturer, part number, quantity and designators using supply records.

<!-- rule: RLS-30 -->
### Parts List for Embedded Components
- **Action**: Divide the parts list by the layer on which each part is mounted or formed, and use designators in the schematic that show this layer.
- **Conditions**: Write each section for whoever uses it: your own shop, several partners, or one supplier.
- **How to Check**: Any embedded designator tells the layer, and the part stands in the section of that layer. Design of these parts: [hdi-fanout-and-embedded-passives.md](./hdi-fanout-and-embedded-passives.md).

<!-- rule: RLS-31 -->
### Placement File
- **Action**: Send a text file with reference designator, board side, X and Y position and rotation of each placed part. State unit, number format and origin, and ask the assembler for the column order it wants.
- **Conditions**: Supply machine coordinates and rotations unless the assembler has intelligent CAD data and declines the file.
- **Exceptions / Trade-offs**: Example assumes inches and six implied decimals for X,Y only. “5065000 880000 90” gives 5.065 in (128.651 mm), 0.88 in (22.352 mm), 90°. The original omits units. Confirm before use. Optional columns: package, part number, process. Check footprint origins: [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md).
- **How to Check**: One row per machine-placed part. Omit or mark DNP. Overlay both sides on the assembly drawing. Check one rotation per package.

<!-- rule: RLS-32 -->
### Assembly Drawing
- **Action**: On a view of each side with parts, show the outline of every part with its designator inside, orientation and polarity. Add notes (RLS-33).
- **Limit / Target** (rule of thumb): Scale 1:1 for large assemblies with large parts; 2:1, 4:1 or more for small, dense boards.
- **Conditions**: It is the reference for placement and inspection and must carry the designators that do not fit on the board. Primary side as on the fabrication drawing.
- **Exceptions / Trade-offs**: Add details where the main view cannot show enough: dense groups, glue, coating limits. Draw each screw joint with its order of parts and its torque: [connectors-press-fit-and-hardware.md](./connectors-press-fit-and-hardware.md).
- **How to Check**: Print it at the size people will use: every designator is readable. For ten polarized parts, pin 1 or polarity is clear without the CAD file. Every designator of the parts list is on the drawing, and the reverse, except those marked DNP.

<!-- rule: RLS-33 -->
### Assembly Notes
- **Action**: Write notes for standards, minimum electrical clearance, drying/bake, solder, vias in pads, flux, coating, hardware and marking. List and mark every uncoated area and part on the drawing.
- **Conditions**: Operators may miss unstated sensor keepouts.
- **Exceptions / Trade-offs**: Say "soldered" and leave the method to the assembler unless the part demands one. Never write only "coat the entire board". Confirm standards are current. Keepouts: [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md).
- **How to Check**: Select leaded or lead-free and wash or no-clean once. Match both to the BOM. Verify coating adhesion and cure with actual residues and cleaning process. Clearances and marked areas match fabrication drawing. Both-sides coating view marks or clears every connector, test point, mounting hole, socket, sensor, card edge, BGA edge, adjustable and optical part.

| Subject | Sample wording | Details in |
| :--- | :--- | :--- |
| Side/references | "Primary side shown. Designators refer to parts list and may not appear on board." | - |
| Workmanship | "Mounting per IPC-CM-770. Acceptance per IPC-A-610 Class [n], revision [letter]." | [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md) |
| Clearance | "Minimum electrical clearance [value]. Area [X] (both views): [value]; no hardware, lead end or solder residue." | [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md) |
| Drying / bake | "Store dry. For PI flex, polyimide, absorption above 0.2% by volume, humid or uncontrolled storage, or a triggered drying screen (default near/above 0.2% by weight or uncertain basis), bake [temp] for [time] (supplier-confirmed). Solder within [max wait]." | [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md) (SOL-16), [laminate-selection.md](./laminate-selection.md) (LAM-19, LAM-21), [flex-materials-and-coverlay.md](./flex-materials-and-coverlay.md) (FLM-09) |
| Soldering | "Solder per J-STD-001 Class [n], revision [letter]. Solderability: parts J-STD-002, bare boards J-STD-003. [Lead-free, alloy; or leaded.] Mark solder category per IPC-1066." | [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md) (QLT-02, QLT-06), [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md) |
| Solder fill | "Where above class minimum: vertical fill ≥ [percent] at [designators]." | [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md) |
| Vias in pads | "Parts with vias in pads: [designators]. Agreed chip/MELF via-in-pad fillet criteria: [criterion]." | [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md) (VFP-27, VFP-28) |
| Cleaning | "Use [approved wash or qualified unwashed no-clean process]. Before coating, wash by default. To coat over residue, qualify the exact flux/coating pair for adhesion and cure on fully processed assemblies." | [dfa-and-assembly.md](./dfa-and-assembly.md) (DFA-25, DFA-39) |
| Windowed pads | "Paste openings at [designators] already reduced; do not reduce again." | [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md) |
| Coating | "Coat with [material], [thickness], both sides, except areas [X] and parts [list]; mask first. [Coating required for insulation in area [Y]: no gaps.]" | [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md) |
| Hardware | "Tighten [screw] to [torque], parts per detail [n]." | [connectors-press-fit-and-hardware.md](./connectors-press-fit-and-hardware.md) |
| Marking | "Serial number/bar code in area [X], [method]; legible after cleaning and test." | [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md) |
| Unfitted parts | "Do not fit: [list], variant [name]." | RLS-29 |

<!-- rule: RLS-34 -->
### Work Instructions for Manual Assembly
- **Action**: For cables, housings and other hand work, write step-by-step instructions with many pictures and a check after each step.
- **Conditions**: Give for each step the tools (and which to calibrate first), part numbers, tolerances, torque, and the lowest and highest acceptable value. For wires give color, gauge, solid or stranded core and type of termination (heat shrink, crimp, solder). Show place and size of cable ties or lacing.
- **Exceptions / Trade-offs**: Update the document when a step proves unclear or the product changes.
- **How to Check**: Someone new to the product completes one unit from the document without asking.

<!-- rule: RLS-35 -->
### Standards for the Documents Themselves
- **Action**: Use the IPC-2610 series as the measure of a complete documentation set, and cite the data transfer standard you used. Confirm the current revision or successor of each.
- **Limit / Target** (standard values, as listed in the sources): See the table.
- **Conditions**: Standards for boards, materials and workmanship: [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md).
- **Exceptions / Trade-offs**: One sample note cites DOD-STD-100 for reading drawings: check whether it is still current.
- **How to Check**: Compare your drawings with IPC-2614 (board) and IPC-2613 (assembly). The present status of each cited standard has been looked up.

| Standard | Covers |
| :--- | :--- |
| IPC-2611 | General requirements for product documentation |
| IPC-2612 | Schematic and logic diagrams |
| IPC-2613 | Assembly documentation |
| IPC-2614 | Board fabrication documentation, embedded passives included |
| IPC-2615 | Dimensions and tolerances |
| IPC-2616 | Electrical and mechanical part descriptions |
| IPC-2617 | Discrete wiring |
| IPC-2618 | Parts lists |
| IPC-2581, IPC-2584 | Data transfer in one file, and the part of it needed for bare boards |
| IPC-2511 to IPC-2518 | GenCAM: general, administration, drawing, board, bare-board test, assembly, assembly test, parts list |
| IPC-D-356 | Netlist for test and CAM check |
| EIA-274-D | Data format for numerically controlled machines |

## Common Pitfalls, Myths & Trade-offs

<!-- rule: RLS-36 -->
### Copying a Sample Note Set
- **Action**: Take subjects and wording from samples, never values. Use only numbers that your design needs and your fab confirms.
- **Conditions**: Published samples were written for one board, often dense or old, and contain errors.
- **Exceptions / Trade-offs**: Traps found:
  - Contact gold printed in µm instead of µin (RLS-21).
  - Two width tolerances for the same traces, or two for the outline, without saying which governs.
  - "All dimensions in mils", followed by values in inches and µm.
  - Standards cited under wrong numbers: IPC-ML-6012B and IPC-600 instead of IPC-6012 and IPC-A-600.
  - A stackup report exported with a copper thickness of 0 on every layer.
  - Limits on glass styles, resin content and plies that rule out ordinary laminates, and an overall thickness of 0.110 in (2.8 mm).
  - A millimeter value in brackets that does not match its inch value.
- **How to Check**: Write the source next to each number: a calculation, a data sheet, a linked rule or a reply from the fab. A number from a "sample" is not released. Recalculate every pair of units.

<!-- rule: RLS-37 -->
### Myth: The Data Files Say It All
- **Action**: Send a drawing with notes and tolerances even with a complete data set.
- **Conditions**: Every process has a spread, but the files hold nominal values only, without tolerance, finish, mask color or temperature class. Gerber files also lack layer order, drill spans and part outlines.
- **How to Check**: For every feature that mates, carries a controlled value or can be inspected, find its written tolerance or criterion. If there is only the Gerber file, add a note or dimension.

## Related Topics

- [design-reviews-and-checklists.md](./design-reviews-and-checklists.md), [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md): reviews, file checks, revisions, classes, standards, acceptance limits
- [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md), [panelization-and-board-outline.md](./panelization-and-board-outline.md): clearance, isolation barriers, layer insulation, withstand test, outline, panel
- [stackup-and-materials.md](./stackup-and-materials.md), [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md), [impedance-control.md](./impedance-control.md): fixed stackup, material callout, impedance table/notes
- [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md), [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md): holes, ring, plating, backdrill, via treatments
- [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md), [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md), [dfm-and-fabrication.md](./dfm-and-fabrication.md): finish, contact gold, mask, silkscreen, fab marks, width tolerance, registration, thieving

## Not Covered Here

- Gerber X2 and X3: use the Ucamco Gerber format specification.
- UL maximum operating temperature of the board and UL 796 limits: take them from the fab's UL file.
- Zero position and direction of rotation in placement files: ask the assembler.

## Quick Review Checklist

- [ ] Each receiver gets every applicable table item from one revision (RLS-01)
- [ ] File names show board, revision, content; contents list, README and contact included (RLS-02)
- [ ] Separate artwork has one file per copper layer and drill data include coordinates (RLS-03)
- [ ] Outline is closed with defined finished edge; no unneeded mechanical layers sent (RLS-04)
- [ ] Receiver supports selected format, including default RS-274X, Excellon and IPC-D-356 where used (RLS-05)
- [ ] Intelligent or native files approved per receiver (RLS-06)
- [ ] Plane files state polarity with no self-intersecting polygons (RLS-07)
- [ ] Drill files state unit and number format; plated holes overlay pads (RLS-08)
- [ ] Every hole marked plated or unplated; each blind/buried span has own file or section (RLS-09)
- [ ] Symbol and tool counts reconcile by span and plating. Press-fit holes have separate rows (RLS-10)
- [ ] Hole sizes marked finished, drilled, or (microvias) formed before plating (RLS-11)
- [ ] Supply standalone or verified embedded CAD nets. Require written fab comparison and resolve differences before build (RLS-12, RLS-13)
- [ ] Every net tie listed in intended-shorts table; none crosses an isolation barrier (RLS-14)
- [ ] Fabrication drawing includes every applicable table element (RLS-15)
- [ ] Stackup adds up unless a dielectric is fab-determined; each marked fixed, reference or fab-determined, with minimum thickness between layers at very different voltages (RLS-16)
- [ ] Layer names match across CAD, files, stackup and layer table (RLS-17)
- [ ] Each note is pass/fail, consistent, and fab-confirmed (RLS-18)
- [ ] Standards, class, revision, precedence, laminate, thickness, Tg with method, and lead-free Td, cure system, peak temperature and cycles stated (RLS-19)
- [ ] Width tolerance, hole copper, ring, unused pads, thieving and impedance covered (RLS-20)
- [ ] Finish, mask, silkscreen and marks covered; contact gold in µin; mask-defined pads listed (RLS-21)
- [ ] Each via maps to one treatment or “none”, with cap status for fills (RLS-22)
- [ ] Edge tolerance, flatness, electrical clearance, 100% electrical test and applicable withstand test stated (RLS-23)
- [ ] Hole position note specifies diameter or distance and fits pad calculation (RLS-24)
- [ ] List permissions, reporting deadlines and approver. After reporting await written consent unless expressly authorized to proceed. High-voltage/isolation corrections always need prior written approval at minimum. Await any required new release (RLS-25)
- [ ] Applicable proof-of-build reports ordered (RLS-26)
- [ ] Flex: base film grade, laminate, foil type, bends, coverlay, stiffeners (side), stiffener/rigid-part transition edges, dynamic flexing area, test voltage and resistance on drawing; TDR test in contract (RLS-27)
- [ ] Parts list covers unsoldered items, bare board, manufacturer part numbers of bought parts, and applicable soldering, wash and critical-part columns (RLS-28)
- [ ] Variant list reconciled and sent to inspection and test. AVL or consignment evidence checked (RLS-29)
- [ ] Embedded parts listed by layer (RLS-30)
- [ ] Supply placement file unless assembler declines with intelligent CAD data available. State unit, number format and origin. Check fitted/DNP status, sides, positions and one rotation per package against drawing (RLS-01, RLS-31)
- [ ] Every designator and polarity readable on assembly drawing (RLS-32)
- [ ] Assembly notes cover minimum electrical clearance, drying/bake, workmanship and soldering class, vias in pads, coating keepouts, compatible flux and cleaning, and hardware (RLS-33)
- [ ] No note value copied from a sample (RLS-36)
