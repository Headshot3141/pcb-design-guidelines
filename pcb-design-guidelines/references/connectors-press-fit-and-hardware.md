# Connectors, Press-Fit and Hardware

## When to Read This

- You choose a connector, or decide whether a soldered cable or a card edge can replace it.
- You lay out pads for hot-bar or laser soldering.
- The board has press-fit pins: hole callout, keepouts, room for the press and for repair.
- A processor or other IC sits in a solderless LGA socket with a bolster plate.
- You place screws, washers, soldered terminals, wired posts or wire-wrap posts.

Where to start:
- Choosing a connector: CON-01 to CON-07, contact metals CON-32. Flat flex cable: CON-08. RF: CON-09, CON-33. Hot-bar or laser pads: CON-10, CON-11.
- Layout of a press-fit connector: CON-12 to CON-18.
- Layout under an LGA socket: CON-23 to CON-25.
- Screws, terminals and wire-wrap posts: CON-27 to CON-31.

Terms used here: LGA = land grid array, a package with flat contact lands. In this file it means the type that is pressed onto a socket, not the leadless package of the same name that is soldered. FFC = flat flex cable. A compliant pin is a press-fit pin with a springy section that deforms in the hole. Bolster plate = the stiff plate under the board that takes the clamping force of a socket. Classes 1 to 3 are the IPC product classes, see [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md).

## Core Rules & Quantitative Guidelines

<!-- rule: CON-01 -->
### Connector, Soldered Cable or Card Edge
- **Action**: Use as few connectors as the product allows. For each connection, go down the table and take the first row that fits.
- **Conditions**: Connectors and cables add cost and can cause EMI. Soldered cables make repair harder, can reduce reliability, and in some products cost more than the connector they replace. Weigh volume, repair and labor cost.
- **Exceptions / Trade-offs**: The sources pull both ways: one passage says to avoid connectors, another prefers a crimped connector to soldered wires, because soldered strands break under repeated strain or movement. Default of this file: movement decides. A cable that lies still inside the product may be soldered; one that moves or is unplugged gets a connector (CON-34). Never merge connectors across an isolation barrier to save one (CON-04).
- **How to Check**: The list of connections names the row used for each. No soldered cable is bent, strained or unplugged in use, and no fast or RF signal runs over a hot-bar joint or an ordinary card edge.

| Connection | Use |
| :--- | :--- |
| High-speed or RF signal | A cable and connector rated for it. A card edge only if the connector is made for it, as SFP and PCIe connectors are |
| Cable that is bent, strained or often unplugged | Crimped connector (CON-34) |
| Two boards that plug together, with power, ground or slow signals | Card edge: one connector instead of two and a cable. The connector may need a certain board thickness, tolerance and beveled edge, so check its drawing first. Plating is in [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md) |
| Ribbon or flex cable that stays in place, large volume | Row of pads for hot-bar soldering (CON-10) |
| Wires that stay in place, where hand labor is acceptable | Pads for wires soldered by hand |
| Anything else | Connector |

<!-- rule: CON-02 -->
### Connector Ratings Before Size
- **Action**: Choose connector and cable by voltage, current, temperature and environment first. Then design them into the enclosure. Do not pick a part because it fits the space.
- **Conditions**: The temperature rating covers the hottest of three cases: reflow, if the part goes through it, testing, and normal use. A high-voltage or high-current part certified for safety differs from a standard part mostly in the amount and type of its insulation.
- **Exceptions / Trade-offs**:
  - A plastic body can survive reflow and still lose contact force. Compare the contact gaps before and after reflow with the maker's limits. Pin-in-paste parts are in [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md).
  - Outdoors, a cable or connector not rated for sun, water or cold can short or open.
  - Edge-mount connectors are made for a few board thicknesses only, see [stackup-and-materials.md](./stackup-and-materials.md).
- **How to Check**: Put voltage, current, highest temperature and environment of each connection next to the data sheet values of connector and cable. Every rating is above the need. Parts that are reflowed have a reflow rating for your profile.

<!-- rule: CON-03 -->
### Number of Supply Pins
- **Action**: Calculate how many pins each supply net needs. To use a smaller connector, spread one supply net over several pins.
- **Limit / Target** (rule of thumb): Load each contact to at most 50 percent of its advertised maximum current. Pins = net current / (0.5 × advertised current of one contact), rounded up. Example: 6 A over contacts advertised at 3 A needs 6 / 1.5 = 4 pins.
- **Conditions**: The 50 percent is a NASA derating value. Using less of the rating than that is fine. Derating of other parts is in [reliability-and-dfr.md](./reliability-and-dfr.md).
- **Exceptions / Trade-offs**: This count covers current only. The voltage drop at end-of-life contact resistance can ask for more pins, see [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md). Ground pins for return current and EMC are a separate count, see [emc-emi-and-esd.md](./emc-emi-and-esd.md).
- **How to Check**: A table with net, highest current, advertised current per contact, and pins needed and used. For each supply net, used is at least needed, for current and for voltage drop.

<!-- rule: CON-04 -->
### Contacts for High Voltage and High Current
- **Action**: Use recessed contacts on every high-voltage or high-current connection. No live pin may be open to a finger or to loose metal. Choose connectors whose ground contact mates first and separates last.
- **Conditions**: Rings, necklaces, keys and coins short exposed pins. In a ground-first connector the ground contact is longer than the others. Ground first, last to break applies to all connectors, and matters most at high voltage.
- **Exceptions / Trade-offs**:
  - Most connectors made for high voltage have recessed contacts already, above all with UL or IEC certification.
  - Recessed contacts do not replace the required distances. These, and the voltage from which a circuit counts as hazardous, come from the safety standard of the product. Which standard to open: CLR-04 in [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
  - Do not put circuits from both sides of an isolation barrier into one connector or cable: give each side its own. Only the mains inlet or terminal that brings in protective earth is excepted, see CLR-07 in [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **How to Check**: On samples, look at both halves unmated. On each half that can be live, a finger or a coin cannot touch a contact. In the connector drawing, the ground contact is the longest. If the product has an isolation barrier, write the circuit side next to each pin: apart from that mains inlet or terminal, no connector has both sides.

<!-- rule: CON-05 -->
### Keying, Retention and Polarity
- **Action**: Use connectors that are keyed and that click or latch when fully mated. Add reverse-polarity protection for the whole product, electronic or mechanical.
- **Conditions**: Reverse-polarity protection is essential where the user installs batteries. A click tells user and assembler that the parts are mated (connector position assurance, CPA). For connectors placed by hand, keying and retention reduce assembly defects.
- **Exceptions / Trade-offs**:
  - A keyed connector can sometimes still go in partway the wrong way round, and short or arc. The data sheet does not show this.
  - Where assembly cost counts, one manufacturer ranks connectors, best first: placed by machine with keying and retention; placed by hand with both; by hand with retention only; by hand with neither. Only for this cost ranking, a packaged, machine-placeable surface-mount connector counts as keyed with retention. Packaging proves neither safeguard.
- **How to Check**: On samples, verify physical keying and retention and check for a click or latch at full engagement. Try to mate them wrongly: reversed, shifted and tilted. Nothing makes contact. Lay the real part on a 1:1 print of the layout and compare direction, pin 1 and gender, see [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md).

<!-- rule: CON-06 -->
### Both Connector Halves From One Manufacturer
- **Action**: Specify plug and receptacle from the same manufacturer, as a pair that its data sheet lists as mating. Test-fit samples even then.
- **Conditions**: Tolerances are designed for the maker's own mate. Mixed pairs may mate, but they tend to weak and intermittent contact and probably meet neither data sheet.
- **Exceptions / Trade-offs**: One brand is no proof of fit. Product lines from an acquired company, or variants within one family, may not fit well.
- **How to Check**: The parts list, including the cable, names maker and part number of both halves. The data sheet of one half lists the other. Samples have been mated.

<!-- rule: CON-07 -->
### Through-Hole Anchors for Connectors That Take Force
- **Action**: For a connector that is plugged and unplugged, choose a surface-mount type with through-hole anchors for strength and surface-mount leads for the signals, or a through-hole type.
- **Conditions**: Only the bond between copper and laminate holds a pure surface-mount part, so force on the part can pull its pads off. This holds for any part under mechanical stress, not only for connectors. Pin-in-paste or hand soldering can make the anchor joints without a wave.
- **Exceptions / Trade-offs**:
  - Without mechanical stress, all parts surface-mount is easier to assemble, buy and stock.
  - "50 mil" (1.27 mm) through-hole connectors in a multilayer board with wide 7628 glass are a known risk. The source does not say whether 50 mil is the pin pitch. See [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md).
- **How to Check**: List all parts that a user or cable pushes or pulls. Each connector on the list has at least one through-hole joint that takes the load. For any other part on it, such as a switch, a pure surface-mount type has a recorded reason.

<!-- rule: CON-08 -->
### Flat Flex Cable Orientation
- **Action**: For a board-to-board FFC, use a cable with conductors on one side only and receptacles with contacts on both sides. Fix the pinout only after you know on which side the conductors are exposed at each end.
- **Conditions**: Ready-made FFCs have the two exposed ends either on the same side or on opposite sides of the cable. The wrong type mirrors the pinout.
- **Exceptions / Trade-offs**: With double-sided contacts, each receptacle can go on the top or bottom of its board, and the cable can be folded without moving a receptacle to the other side.
- **How to Check**: Fold a paper strip, or a sample cable, the way it will run. Mark conductor 1 at both ends and compare with pin 1 of both receptacles. The part number of the cable states same-side or opposite-side contacts.

<!-- rule: CON-09 -->
### RF Connector Style, Gender and Environment
- **Action**: Prefer RF connectors that screw together to those that snap. Before you choose the gender for the board, check price and stock of both halves. Take a type rated for the environment.
- **Conditions**: Screw types are more reliable and can be tightened with a torque wrench. Most products put female connectors on both boards and use a cable with a male connector at each end.
- **Exceptions / Trade-offs**: Gender can decide the cost: in one example the surface-mount male MCX was very hard to find and cost about 10 times as much as the female. Outdoors, an N-type is a better choice than SMA.
- **How to Check**: The parts list shows stock and price for the board connector and for its mate on the cable. The highest signal frequency is below the limit in [impedance-control.md](./impedance-control.md). The series passes CON-33.

<!-- rule: CON-10 -->
### Hot-Bar Soldering of Cables and Leads
- **Action**: For a hot-bar joint, lay the pads under each bar in one straight row on a flat part of the board. Boards with low thermal mass and parts on one side suit the method best; for any other board, have the assembler confirm it. Specify solid solder on the pads: hot-air leveled, plated, or printed and reflowed beforehand. Do not use fresh paste. Give a flex or ribbon cable strain relief beside the joint.
- **Limit / Target** (measured example): One special molybdenum blade was stable and evenly hot over more than 76 mm (3 in). An ordinary bar may not be.
- **Conditions**: One heated bar melts all joints of the row at once. It serves cables as well as parts with leads. The longer the bar, the less even its temperature. The bar must lie flat on the lead feet, clear of the bend in the lead, and hardly overhang the toe.
- **Exceptions / Trade-offs**:
  - Molten solder is squeezed sideways and bridges easily. Control the solder volume on fine-pitch pads.
  - Fresh paste spatters into solder balls, because the bar heats very fast.
  - A very long row may need a short bar moved along in steps, which can shift the leads, or several bars side by side.
  - A local high or low spot leaves open joints, even with a self-leveling head.
  - The bar runs well above the melting point of the solder. The local heat can loosen pads from the laminate, and without careful control of time and temperature the thin joints can turn brittle.
  - Every part type needs its own bonding head, which can be expensive. The sources name both large runs of cables and small runs of fine-pitch parts as suitable, so ask for a price per product.
  - Not for high-speed or RF signals (CON-01).
- **How to Check**: Ask the assembler to approve row length, solder volume and finish for their bar, and the method itself unless the board has low thermal mass and parts on one side. Read the finish note: solid solder on these pads. On first boards, look for bridges and test every joint. Have the assembler check on samples that the pads still hold to the laminate, with a destructive pull or peel test, a cross-section, or both.

<!-- rule: CON-11 -->
### Laser Soldering Access and Pads
- **Action**: For laser soldering, leave a direct line of sight to every lead and room for the tool that holds the leads on the pads. Extend the pad beyond the lead if the leads reflect strongly, such as gold-plated flex leads, and let the beam heat the pad. Use pads with solder already on them, not paste.
- **Conditions**: Works for parts with leads at the edges, at any pitch, whatever the board thickness, part density or heat sinks. Mostly used for low volume. An extended pad is tin-plated or solder-coated, and fluxed.
- **Exceptions / Trade-offs**: Parts may stand closer than other soldering methods allow, because the neighbors stay near the preheat temperature. Stepping a beam from lead to lead cannot solder BGAs, since their inner balls are out of reach. Rework machines that scan the beam over the whole package can remove and attach them.
- **How to Check**: In the 3D model, no neighboring part blocks the view of a lead from the beam direction the assembler states. Pads for gold-plated leads extend past the lead end by the length the assembler asks for.

<!-- rule: CON-12 -->
### When to Use Press-Fit Connectors
- **Action**: Consider press-fit connectors on boards that are too thick to wave solder, or that are dense or complex.
- **Limit / Target** (typical values): Pin pitch down to 1 mm (39 mil), thousands of pins per connector, first-pass yield near 100 percent.
- **Conditions**: The parts can go on one or both sides, can be replaced (CON-21), and spare the assembly a soldering step. Without a wave, more parts fit on the bottom side. A backplane that sees no soldering heat can be much thicker, see [stackup-and-materials.md](./stackup-and-materials.md).
- **Exceptions / Trade-offs**:
  - The high yield holds only if holes, pins and press settings are right. Small deviations upset it.
  - The large holes disturb fast signals: at 2.4 Gb/s and above, their reflections add jitter in thick backplanes. On very fast backplanes plan to backdrill these holes, see [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).
  - A backplane must be stiff enough that plugging boards in does not harm its performance or reliability. The sources give no thickness or deflection limit. Stiffeners are in [placement-and-floorplanning.md](./placement-and-floorplanning.md).
  - Press-fit is not usual in flex, see [flex-fabrication-and-terminations.md](./flex-fabrication-and-terminations.md).
- **How to Check**: The assembler confirms a suitable press (CON-19). For planning, list each net at 2.4 Gb/s or more through press-fit holes for simulation. For completed review, check results for those holes and nets on this revision. A plan alone leaves simulation unverified. For a backplane, the mechanical engineer has confirmed by analysis or test that it stands the force of plugging in its boards.

<!-- rule: CON-13 -->
### Press-Fit Pin Style and Length
- **Action**: Choose a compliant pin, normally the eye-of-the-needle type. Where the maker offers several lengths, take one slightly longer than the board is thick, so that the pin tips show on the far side.
- **Conditions**: Visible tips ease inspection. A missing expected tip indicates a folded, buckled or damaged pin.
- **Exceptions / Trade-offs**: The tips are bare conductors. They need free space below the board, in the product and in the press support (CON-17), and in the product also the electrical clearance to chassis, hardware and neighboring parts, see CLR-21 and CLR-22 in [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **How to Check**: The pin length in the data sheet is greater than the largest board thickness, tolerance included. Only if no such length exists and the design specifies nonprotruding pins, plan an electrical test of every pin in place of tip inspection. In the 3D model of the product, the tips keep that clearance.

| Pin style | How it holds |
| :--- | :--- |
| Eye of the needle | The compliant section folds in on itself in the hole. Most common |
| Action pin | Two blades slide past each other and spring against the wall |
| H-section | Pin and barrel both deform, little compliance |
| Square or rectangular pin, tapered | Deforms the hole slightly. Oldest type, largely replaced by compliant pins |

<!-- rule: CON-14 -->
### Press-Fit Hole Size and Callout
- **Action**: Copy finished hole size, tolerance and permitted finishes from the connector maker's specification into the drill table. Mark these holes as press-fit for the fab, whatever the finish.
- **Limit / Target** (project target, dated 2002, revised 2003): One backplane connector needed a finished hole of 22 ±2 mil (0.56 ±0.05 mm), drilled at 26 mil (0.66 mm) through a 250 mil (6.35 mm) board. Do not use these figures for another connector.
- **Conditions**: A pin works only in a tight range of plated diameters. The mark makes the fab watch finished size, hole profile and finish. For finishes with high friction, such as tin and copper, you may ask for a hole in the upper part of the maker's range. Friction of each finish is in [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md).
- **Exceptions / Trade-offs**:
  - Too large: the gas-tight contact may not form, and the joint is unreliable over time.
  - Too small: the pin crushes or buckles, and the seal fails as well. A tighter hole is not a better one.
  - The example hole has an aspect ratio of 9.6:1. Ask for proof at such ratios (CON-15). Limits are in [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md).
- **How to Check**: Drill table against connector drawing: size, both tolerances and finish agree, and the size is the finished one. The holes have their own entry with the word "press-fit". The fab confirms the tolerance in writing for your board thickness.

<!-- rule: CON-15 -->
### Even Barrel in Press-Fit Holes
- **Action**: Require plating of even thickness over the whole depth of a press-fit hole, within the connector maker's limits. Before the first use of a fab, have sample boards (its mechanical scrap will do) cut through the holes and measured.
- **Conditions**: Most important at high aspect ratio, where copper gets thin in the middle and thick at the openings. Holes that stand alone in an empty area plate differently too, see [dfm-and-fabrication.md](./dfm-and-fabrication.md).
- **Exceptions / Trade-offs**:
  - Thin barrel or wrong size: the pin can pierce the wall or tear off inner layers. Do not accept it.
  - Excess metal at the entrance or on the annular ring: it crushes the pin early, which then has little or no contact further down. In one case, thick nickel also shaved metal off the pin and lifted the annular ring.
  - HASL or thick electroplating can narrow the hole. HASL solder can also flow in reflow and form a bulge inside. OSP and immersion finishes add almost nothing and change only the friction.
- **How to Check**: On cross-sections, compare wall thickness and diameter at both openings and at mid-depth with the connector specification. With HASL, repeat this on boards that have been through reflow.

<!-- rule: CON-16 -->
### Copper Keepout Under Press-Fit Stand-Offs
- **Action**: Draw a keepout under every molded stand-off of a press-fit housing. Route no traces and place no plane copper there, on the surface or on the layers close to it.
- **Conditions**: The stand-offs press on the board and can crush the copper below. In one case a connector tilted during pressing and thinned a trace under the surface until it overheated.
- **Exceptions / Trade-offs**: The sources give neither a margin around the stand-off nor the number of layers. Ask the connector maker for both.
- **How to Check**: Place the stand-off outlines from the connector drawing on a mechanical layer, with the margin. No copper lies inside them on the outer layer and on the layers the maker names. Without an answer from the maker the point stays open.

<!-- rule: CON-17 -->
### Room for Press Tool, Support and Repair
- **Action**: Settle with the assembler how the connector is pressed in and how it is replaced before you place parts around it. Then keep three areas clear: the pressing tool on the connector side, the board support on the opposite side, and the repair tool around and between connectors.
- **Conditions**: The support touches the board directly around the pin field. Each connector has its own repair method and tools: some take out single pins or wafers, others the whole connector.
- **Exceptions / Trade-offs**: Parts soldered on the support side are possible outside the contact area, if the support gets pockets for them. The sources give no distances.
- **How to Check**: Tool, support and repair outlines from connector maker and assembler are drawn on both sides. No part stands inside them, except parts for which the support drawing shows a pocket.

<!-- rule: CON-18 -->
### Order of Assembly and Clean Press-Fit Holes
- **Action**: Press the connectors in after all reflow and wave soldering. Until then, protect the holes from solder, flux, adhesive and spot mask with a wave pallet or high-temperature tape.
- **Conditions**: Connector bodies may not survive soldering heat. Foreign material fouls the hole.
- **Exceptions / Trade-offs**: Use polyimide tape with acrylic adhesive, which leaves little or no residue. An LGA socket goes on even later (CON-26). Paste apertures and pallet openings are in [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md).
- **How to Check**: The assembly plan lists pressing after the last soldering step, and says how the holes are covered in each earlier step. The first boards are inspected for residue in the holes.

<!-- rule: CON-19 -->
### Press Support and Press Control
- **Action**: Support the board rigidly right under the connector for every press stroke. Get per-pin loads and required connector insertion and seating forces from the maker. Select a press that covers the full required force through seating. Prefer an electromechanical press that measures force and travel.
- **Limit / Target** (rule of thumb): Typical loads range from tens of gf to several kgf per pin. Estimate insertion force as average force per pin × pin count. This is a starting point for trials.
- **Conditions**: Force depends on pin design, material, size and plating, and on hole finish, plating thickness and finished size. Bending cracks solder joints, breaks traces and delaminates the board. The stiff joints of BGAs and column grid arrays are most at risk.
- **Exceptions / Trade-offs**:
  - A hand (arbor) press is discouraged. It may do for connectors with few pins and coarse pitch on noncritical boards. It needs the support as well.
  - Too much friction pushes the barrel out, buckles pins, distorts them until the seal fails, or shifts contacts in the housing. Try pressing on sample boards before production.
- **How to Check**: The support drawing shows contact around the pin field, relief for pin tips and bottom parts, and locating pins that are short and round-topped. Pressing tools are hardened steel; the support may be aluminum. Compare press capacity with the maker’s required peak through seating. Do not add seating force to the pin estimate unless the maker specifies an additional simultaneous load. If unclear, request the force profile and leave capacity unverified. Qualify settings against the maker’s instructions, pin force tolerances and trials passing CON-20.

| The press stops at | Needs | Weakness |
| :--- | :--- | :--- |
| A set height above the board | Even board thickness | Housing variation and molding flash reduce accuracy |
| A set force | Even pins and hole sizes | Reacts strongly to pin condition and hole diameter |
| A steep rise of force over travel, usually set at 75 percent or more (ask the press maker what the percentage refers to) | A press with live measurement | Set by trials. Tolerates variation of pin, hole, board and connector |

<!-- rule: CON-20 -->
### Inspection After Pressing
- **Action**: Press samples first. On samples and on production boards, check the points of the table. As part of the first article inspection, also test the boards in circuit and in function.
- **Limit / Target** (standard value, confirm against the current IPC-A-610): See the table.
- **Conditions**: The electrical test matters most with high-friction finishes such as OSP copper or tin, because high force can damage barrels and traces nearby. Look for slivers above all with a new process, a new lot of boards or connectors, or another connector maker.
- **Exceptions / Trade-offs**: Tin-lead in the hole eases pressing, but if it is thick, the pin can shave off a sliver and push it out below. Slivers break loose and cause shorts. Remove them with a soft ESD-safe brush and filtered ionized air. Have the board shop cross-section affected holes to check finished size and plating uniformity. Gauge the connector pins against specification.
- **How to Check**: The inspection plan contains every row, with the product class. Only for the intentional nonprotruding design of CON-13, test every pin electrically instead of the first row. If an expected tip is missing, fail the tip check and investigate damage even if the pin passes electrically.

| Point | Accept |
| :--- | :--- |
| Pin tips below the board | All present, protrusion even |
| Pin straightness | Within 50 percent of the pin thickness from perpendicular, not twisted or damaged |
| Pin height | Within the tolerance on the drawing |
| Lifted land, Classes 1 and 2 | Lifted over at most 75 percent of the annular ring width, not fractured |
| Lifted land, Class 3 | None lifted, none fractured |
| Housing | Seated at the specified height, undamaged, contacts and shields not shifted |
| Slivers on the bottom side | None |

<!-- rule: CON-21 -->
### Replacing a Press-Fit Connector
- **Action**: Plan for at most two replacements in the same holes. Scrap every connector that has been removed. Support the board so that it cannot bend, and test the circuit before and after the repair.
- **Limit / Target** (standard value): At most two replacement cycles, subject to the maker’s hole size, compliant pin contact force and barrel condition. This is a general design goal of the industry for compliant pins; the source names no standard document.
- **Conditions**: Each insertion deforms the barrel further. After two replacements it may be thin or damaged. Used pins are permanently deformed. Joints cracked by bending cannot be seen.
- **Exceptions / Trade-offs**:
  - For protruding pins, a flat tool pressed on the tips loosens the pins, but only until the tips are flush with the board. Then pull the connector or its pins out by hand or with the maker's tool. Never push pins out with a tool that enters the barrel: it can scrape or eject the barrel or break inner connections.
  - If a pin missed its hole and folded, look at the surface and the traces under it before fitting a new connector. Prevent it by checking pin straightness first. For fine pitch (1 mm, 39 mil), many pins or costly connectors, an ESD-safe go/no-go gauge is better than looking alone. Its clearance holes must not compress the compliant section or damage the coating.
- **How to Check**: The repair instruction counts replacements per connector position and stops after the second. Verify access for the repair tool and any protruding tips (CON-17). For flush or recessed pins, verify the maker’s removal method.

<!-- rule: CON-22 -->
### When to Use a Solderless LGA Socket
- **Action**: Consider an LGA socket if a processor or other IC must be exchanged or upgraded without soldering. Ask the socket maker how many times the socket may be reused.
- **Limit / Target** (typical values): Some sockets are specified for as many as 20 replacement cycles. The package, board, bolster plate, heat sink and pressure plate usually have no such limit.
- **Conditions**: Exchange without solder avoids the loss of reliability that repeated soldering can cause.
- **Exceptions / Trade-offs**: The stack takes board area on both sides (CON-24) and needs clean gold lands (CON-26). Socket contacts, above all metal-filled polymer and wire-bundle ("fuzz button") types, can stick to the soft gold and be pulled out or bent.
- **How to Check**: The planned number of exchanges over product life is below the socket maker's limit. The service instruction asks for inspection of contacts, plating and fasteners after each disassembly.

<!-- rule: CON-23 -->
### LGA Land Pattern and Locating Holes
- **Action**: Draw the lands to the size and shape the socket maker specifies, with position and pitch equal to those of the socket contacts and the package lands. Provide two sets of holes: one to fasten the bolster plate, one closely toleranced to locate the socket posts.
- **Conditions**: Most sockets have two posts of different size. Drill the two locating holes in different sizes to match, so the socket cannot go on the wrong way round. If socket and package lack a corner contact, leave out that land too.
- **Exceptions / Trade-offs**: Finish of the lands is in [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md). A soldered LGA package is another case: take its land pattern from the datasheet and compare it with the IPC land pattern standard, as for any part, see [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md).
- **How to Check**: Lay the socket drawing and the package drawing over the footprint: every land lies under its contact, and the missing corner agrees. The drill table lists both locating holes with their own size and the socket maker's tolerance.

<!-- rule: CON-24 -->
### Keepouts Around an LGA Stack
- **Action**: Reserve the outlines of socket, pressure plate or heat sink, and bolster plate before placing other parts. Apply the table.
- **Conditions**: The heat sink or pressure plate usually overhangs the package. The bolster plate spreads its force. The narrow socket frame concentrates it and does more damage to traces.
- **Exceptions / Trade-offs**: If parts must sit under the bolster plate, the plate needs a relief that clears them, and it may have to be thicker to stay stiff. Without relief the parts are crushed and the plate does not lie flat. A plate cut to shape can also open access to test points, see [dft-and-bringup.md](./dft-and-bringup.md).
- **How to Check**: All outlines are on mechanical layers of the correct side. DRC finds no surface trace under frame or plate. Every part inside the heat sink or bolster outline is below the free height shown in the drawing of the stack, and its bare leads keep the electrical clearance to the metal of sink or plate, see CLR-21 in [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).

| Area | Keep out |
| :--- | :--- |
| Top, under the socket frame | Surface traces. Nets leaving the land field cross here on inner layers |
| Top, near the socket | Components; take the distance from the socket and tool drawings |
| Top, under the overhang of heat sink or pressure plate | Tall components |
| Bottom, under the bolster plate | Components and surface traces |
| Both sides | Test points that the finished stack would cover |

<!-- rule: CON-25 -->
### Bolster Plate, Insulator and Clamping Force
- **Action**: Clamp an LGA socket between a pressure plate and a bolster plate stiff enough to flatten bow and warp of the board in the contact area. Put an ESD-safe insulator between a metal bolster plate and the board. Design plates and fasteners to the clamping force that both package maker and socket maker allow.
- **Conditions**: Bolster plates are typically stainless steel or thick aluminum. The insulator, for example a mylar film, keeps the plate from shorting vias and test pads on the bottom side. Contact must last over time and in all environments.
- **Exceptions / Trade-offs**:
  - Too much or uneven force damages package, socket or board. Metal-filled polymer contacts flow under too much pressure, lose force and open.
  - The heat sink can serve as the pressure plate if it is built for it, with a thin interface material such as graphite foil on the package. Cooling is in [thermal-management.md](./thermal-management.md).
  - Metal posts and screws through the board need clearance to inner planes and to traces, see [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **How to Check**: The stack drawing shows the insulator over the whole plate, except where its posts pass through. The calculated force at both tolerance limits lies inside the ranges of both makers. The assembly instruction tightens slowly and evenly: four screws crosswise, each by the same number of turns or part turns.

<!-- rule: CON-26 -->
### LGA Assembly Order and Clean Lands
- **Action**: Fit the LGA stack after all soldering, press-fit and other mechanical steps. Cover the gold lands during soldering, for example with polyimide tape with acrylic adhesive. Clean and inspect the lands before the socket goes on, even if they were taped.
- **Conditions**: Sockets are not rated for soldering heat, and later steps can disturb the pressure contacts. The tape must withstand several reflow cycles and be tested for residue.
- **Exceptions / Trade-offs**:
  - Do not use tape with silicone adhesive: it leaves deposits that spoil the contact and that most solvents do not remove.
  - Do solder repairs before the stack goes on, or remove the stack and shield the lands. If you must solder near a fitted stack, first try it on a thermal profile board and measure the socket. Package and socket stay within their makers' limits, and no flux or cleaner may run under the socket.
- **How to Check**: The assembly plan shows the stack as the last step and names the tape. A fixture plate with supports holds the board while the stack is fastened, so that it does not bend.

<!-- rule: CON-27 -->
### Screws, Washers and Torque
- **Action**: Draw the stack of every screw joint in the assembly drawing (screw, washers, board, nut or standoff) and state the torque. Never use star washers on a board. Use a split lock washer instead.
- **Conditions**: Star washers deform the laminate, stop pressing, and the screw backs out over time. Over bare laminate, put a flat washer between the lock washer and the board. A lock washer may bear directly on metal that is not a conductor pattern or foil.
- **Exceptions / Trade-offs**:
  - The sources give no torque values. If a joint has none, the assembler works from a general torque table, so agree which one.
  - If the screw also grounds the board, mechanical hold and electrical contact must both last over product life, see [grounding-and-return-paths.md](./grounding-and-return-paths.md).
  - Distance from screw head, washer and nut to copper and parts is in [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md). Position of the holes is in [placement-and-floorplanning.md](./placement-and-floorplanning.md).
  - No screw, standoff, bolster plate, heat sink or connector shell may reach into the gap of an isolation barrier, or connect its two sides, directly or through the chassis: CLR-07 and CLR-08 in [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **How to Check**: Every screw in the parts list appears in a stack-up drawing with a torque or a named table. No star washer is in the parts list or in the mechanical drawings. No lock washer sits directly on laminate or foil. At an isolation barrier, no hardware is in the gap in the 3D model, and the list of chassis bonds passes the check of CLR-08.

<!-- rule: CON-28 -->
### Thread and Roll Pin Protrusion
- **Action**: Choose screw lengths so that the thread extends beyond the nut within the limits of the table. Keep roll pins in ejectors, handles and connectors nearly flush.
- **Limit / Target** (standard value for threads, rule of thumb for roll pins): See the table. Confirm against the current IPC-A-610.
- **Exceptions / Trade-offs**: A shorter thread is allowed only where the minimum could make the hardware interfere with other components.
- **How to Check**: Select the row by the screw or bolt length on its drawing, in mm. The source does not define the length datum. Confirm it against the governing specification or leave row selection unverified if it could change the result. Subtract board, washers and nut from usable length at both tolerance extremes and check the projection. In the 3D model of the product, no screw end or roll pin touches a neighboring part or board, or comes closer to a conductor there than the clearance in [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md) (CLR-21). No crack starts at a roll pin or rivet.

| Item | Protrusion |
| :--- | :--- |
| Thread, minimum | 1½ threads beyond nut or threaded hardware |
| Thread, maximum, fastener length ≤ 25 mm (about 0.98 in) | 3 mm plus 1½ threads |
| Thread, maximum, fastener length > 25 mm (includes 1 in = 25.4 mm) | 6.3 mm plus 1½ threads |
| Roll pin, maximum | 15 mil (0.381 mm) from the surface of ejector, handle or connector |

<!-- rule: CON-29 -->
### Soldered Terminals and Swaged Hardware
- **Action**: Specify terminals and flared rivets so that the shank extends beyond the land and can be flared to an even cone, concentric with the hole. A terminal that will be soldered to its land must not move up and down.
- **Limit / Target** (standard value, confirm against the current IPC-A-610): After swaging, no crack around the circumference. At most three radial splits, at least 90 degrees apart, none reaching into the barrel.
- **Conditions**: Splits weaken the flange and trap contamination.
- **Exceptions / Trade-offs**:
  - A soldered terminal may turn by hand before soldering, as long as it is stable along its axis.
  - A bent terminal passes if its top edge stays inside its base and terminal and joint are otherwise undamaged.
  - A forked (bifurcated) terminal with one broken post passes only in Class 1, if enough is left for the specified wires. With both posts broken it is rejected.
- **How to Check**: The shank length in the drawing exceeds the largest board thickness plus lands. Inspect flanges under magnification against the limits.

<!-- rule: CON-30 -->
### Wires on Terminals and Solder Cups
- **Action**: Leave room around each terminal to wrap the wire by the angle in the table. Keep the bare wire between insulation and joint so short that it cannot touch another net.
- **Limit / Target** (standard value, confirm against the current IPC-A-610): See the table.
- **Conditions**: Bare wire counts as a conductor in the clearance check, see [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **Exceptions / Trade-offs**: The insulation may end almost at the joint and may be slightly melted, but it must not have melted into the joint.
- **How to Check**: For each terminal, assume that the bare length moves toward the nearest conductor of another net: it neither touches it nor breaks the required clearance. Measure the wrap angle on samples.

| Terminal | Requirement |
| :--- | :--- |
| Round post, Class 3 | Wire in contact over at least 180 degrees |
| Round post, Classes 1 and 2 | At least 90 degrees |
| Most other types, such as pierced | At least 90 degrees |
| Solder cup | Wire inserted to the bottom, solder fill over 75 percent of the milled edge |

<!-- rule: CON-31 -->
### Wire-Wrap Posts
- **Action**: Choose the post length so that all wraps fit within its working length. Allow for wraps and projecting ends when spacing posts.
- **Limit / Target** (standard value, confirm against the current IPC-A-610): Typically at most three wires per post. Minimum turns of bare wire and other limits are in the tables.
- **Conditions**: Turns count from the first to the last contact of the wire with a corner of the post. The largest number of turns depends on the tool and on the space on the post.
- **Exceptions / Trade-offs**: The electrical clearance always wins over the permitted length of a wire end, see [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **How to Check**: Check all wraps against working length. Require a visible gap between successive wires except at the Class 3 overlap below. Measure the smallest gap between neighboring posts, including both wraps and projecting ends. It must meet the specified electrical clearance.

| Wire gauge | 30 | 28 | 26 | 24 | 22 | 20 | 18 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Minimum turns of bare wire | 7 | 7 | 6 | 5 | 5 | 4 | 4 |

| Feature | Limit |
| :--- | :--- |
| Wire end away from the post | At most 0.12 in (3.048 mm) for Classes 1 and 2, one wire diameter for Class 3 |
| Turns within one wire wrap | No overlap in any class |
| Gap in the first and last half turn | Up to one wire diameter |
| Gap elsewhere | One only, up to half the bare wire diameter |
| Insulated first turn of an upper wrap over the last bare turn of the lower one | Exception between wraps only. Class 3 permits up to one turn of overlap. No such exception is given for Classes 1 and 2, so keep a visible gap |
| Post | Not bent or twisted; within about one post diameter or thickness of perpendicular |

## Common Pitfalls, Myths & Trade-offs

<!-- rule: CON-32 -->
### Gold Contacts Mated With Tin
- **Action**: Give both halves of a connection the same contact metal: gold with gold, tin with tin, palladium-nickel with palladium-nickel. Never mate gold with tin. Prefer gold or palladium-nickel.
- **Conditions**: Gold against tin is known to corrode and fail. This also covers board contacts, such as a card edge in its connector.
- **Exceptions / Trade-offs**: Tin with tin saves cost, but tin can corrode, has higher resistance and can grow whiskers. Do thermal and vibration tests before you use it.
- **How to Check**: The parts list shows the contact plating of both halves of each pair, including cable terminals and card edges, and the two agree. Tin pairs have a test report.

<!-- rule: CON-33 -->
### RF Connectors That Look Alike
- **Action**: Before you commit a footprint, compare the exact series name of the board connector with the mating list of the cable connector. Do not go by looks or by a family name.
- **Conditions**: An SMA screwed onto an RP-SMA feels right but leaves an open circuit. The reflection is large and can destroy components.
- **Exceptions / Trade-offs**: Both halves from one maker, with a data sheet that lists the mate, remove most of the risk (CON-06).
- **How to Check**: Mate samples of the exact part numbers and measure continuity of the center contact through the pair.

| Pair | Mates? |
| :--- | :--- |
| MCX and MMCX | No. MMCX looks like a smaller MCX |
| SMA and RP-SMA (reverse polarity) | Screws together without contact: two pins or two sockets face each other |
| U.FL and types sold as IPEX, IPAX, IPX, AMC, MHF or UMCC | Listed as mating, but confirm the exact type. Several numbered MHF types exist with different frequency limits, so the name alone is not enough |
| U.FL and other tiny look-alikes, or size variants such as E.FL and W.FL | Do not assume it. Check the data sheet |

<!-- rule: CON-34 -->
### Soldered Wires That Move
- **Action**: Use crimped connectors, not wires soldered to pads, where wires are bent, strained or often disconnected. For a cable that leaves the product, consider strain relief in the enclosure.
- **Conditions**: Solder creeps up a stranded wire under its insulation. The strands break where the stiff part ends. Solid wire has the same weakness to a lesser degree. A correct crimp lasts much longer.
- **Exceptions / Trade-offs**: Wires or flex that stay still inside the product may be soldered (CON-01). Flex soldered to a rigid board still needs strain relief at the joint, see [flex-fabrication-and-terminations.md](./flex-fabrication-and-terminations.md). How much relief an external cable needs depends on its width, length, position, wire gauge and assembly.
- **How to Check**: List all soldered wires. None moves in use, in service or when the enclosure is opened. Pull on each external cable of a sample: the enclosure takes the force, not the connector or the joints. If the enclosure has no strain relief, the reason is written down.

<!-- rule: CON-35 -->
### Soldering Press-Fit Pins to Be Safe
- **Action**: Do not solder press-fit pins, neither as an extra measure nor as a repair.
- **Conditions**: With the right hole size and finish, a press-fit joint is at least as reliable as a soldered one. The metals touch gas-tight, which keeps out oxygen, sulfur, chlorine and water vapor, and no solder joint can crack. Fretting corrosion is not a factor.
- **Exceptions / Trade-offs**: This holds only for a joint that meets CON-14 and CON-15. A bad one is not cured by solder: a soldered press-fit connector is hard or impossible to replace, and its body may not stand the heat. Replace the connector instead (CON-21).
- **How to Check**: Press-fit holes have no paste aperture and no solder symbol in the drawing, and they are masked or covered by the pallet at the wave.

## Related Topics

- [placement-and-floorplanning.md](./placement-and-floorplanning.md): where connectors and mounting holes go, room for mating cables, board support, stiffeners
- [emc-emi-and-esd.md](./emc-emi-and-esd.md): ground pins per connector, what stays away from connectors, cable shields, ESD parts
- [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md): which safety standard to open, isolation barriers, clearance around hardware and bare leads
- [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md): finish in press-fit holes, on card edges and on LGA lands
- [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md): aspect ratio, hole plating, backdrilling
- [dfm-and-fabrication.md](./dfm-and-fabrication.md): plating of isolated holes, thieving
- [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md): voltage drop in connector pins
- [impedance-control.md](./impedance-control.md): frequency limits of RF connectors
- [thermal-management.md](./thermal-management.md): heat sinks and their clamping
- [grounding-and-return-paths.md](./grounding-and-return-paths.md): screws that bond the board to the chassis
- [stackup-and-materials.md](./stackup-and-materials.md): board thickness for edge connectors and backplanes
- [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md): pin-in-paste, wave pallets
- [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md): board strain near BGAs during pressing and clamping
- [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md): land patterns, pin 1, 1:1 print
- [flex-fabrication-and-terminations.md](./flex-fabrication-and-terminations.md): connecting flex circuits
- [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md): glass style and shorts at fine through-hole connectors
- [reliability-and-dfr.md](./reliability-and-dfr.md): derating of other parts
- [dft-and-bringup.md](./dft-and-bringup.md): test access
- [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md): product classes and accept limits

## Not Covered Here

- USB-C connectors (CC, VBUS, orientation): the sources do not treat them. Use the interface specification, the IC vendor's hardware design guide and the connector datasheet.
- Heat sinks: the sources say little about their mechanical attachment. Use the heat sink and package maker's mechanical data and the thermal design guide of the IC. What there is stands in [thermal-management.md](./thermal-management.md).
- Numbers the sources do not give, to be taken from the maker's drawing or the assembler: mating cycles of connectors; pad length, width and solder volume for hot-bar and laser joints; distances for press tool, press support and repair; margin around press-fit stand-offs; hole sizes, keepouts, flatness and force of LGA sockets; screw torque.
- Thickness or largest deflection of a backplane while boards are plugged in: the sources only ask that it is stiff enough. Use the connector maker's data and a mechanical analysis.

## Quick Review Checklist

- [ ] Each connection has a reason for connector, card edge or soldered cable; fast and RF signals use rated parts (CON-01)
- [ ] Voltage, current, highest temperature (reflow included) and environment are inside the ratings of connector and cable (CON-02)
- [ ] Each supply net has enough pins at 50 percent of the advertised contact current, and for the voltage drop (CON-03)
- [ ] High-voltage and high-current contacts are recessed, and the ground contact mates first (CON-04)
- [ ] No connector or cable (ribbon or flex, soldered ones included) carries circuits from both sides of an isolation barrier, except the mains inlet or terminal with protective earth, and no hardware bridges one or reaches into its gap (CON-04, CON-27)
- [ ] Samples confirm keying, retention and a latch or click at full engagement. Reversed, shifted and tilted attempts make no contact. The product has reverse-polarity protection (CON-05)
- [ ] Both halves come from one manufacturer, are listed as mates and were test-fitted (CON-06)
- [ ] Every connector that is plugged and unplugged has a through-hole joint for the load; other stressed parts have one too, or a recorded reason (CON-07)
- [ ] FFC type (same side or opposite side) matches the pinout at both ends (CON-08)
- [ ] RF connector: price and stock of both halves, environment and frequency are checked (CON-09)
- [ ] Hot-bar pads carry solid solder, no fresh paste, and lie on a flat part of the board; the assembler has approved the row length, and also the method unless the board has low thermal mass and parts on one side; the cable has strain relief (CON-10)
- [ ] Laser-soldered leads are in direct view, and their pads carry solder already (CON-11)
- [ ] At planning, list each press-fit net at ≥2.4 Gb/s for simulation. At completed review, verify results for those nets and holes on this revision. Confirm backplane stiffness for plugging in boards (CON-12)
- [ ] Press-fit pins project beyond the thickest board or, where no longer pin exists, the nonprotruding design calls for electrical testing of every pin; the tips keep the clearance to chassis, hardware and parts (CON-13)
- [ ] Press-fit holes: finished size, tolerance and finish as the connector maker states, marked "press-fit", confirmed by the fab (CON-14)
- [ ] Cross-sections from this fab show an even barrel within the connector specification (CON-15)
- [ ] No copper under press-fit stand-offs on the surface and the layers close to it (CON-16)
- [ ] Areas for press tool, support and repair tool are clear, except parts with a pocket in the support (CON-17)
- [ ] Pressing comes after all soldering, and the holes are protected until then (CON-18)
- [ ] The support drawing exists, the press covers insertion through seating and trials confirm settings against maker limits (CON-19)
- [ ] Check all expected tips for even projection. Fail any missing expected tip despite continuity. Substitute electrical testing of every pin only for intentional CON-13 nonprotrusion. Check straightness, height, lands by class, housing and slivers. Include first-article in-circuit and functional tests (CON-20)
- [ ] For compliant pins in correctly sized holes, limit repairs to at most two replacements per position, subject to contact force and barrel condition. Require the maker’s removal method for flush or recessed pins. Never reuse removed connectors (CON-21)
- [ ] Planned LGA exchanges are below the socket maker's limit (CON-22)
- [ ] LGA lands match socket and package, and the two locating holes match the two post sizes (CON-23)
- [ ] No surface traces under socket frame or bolster plate, and no parts under the bolster plate unless it is relieved for them; bare leads near a metal heat sink or plate keep the clearance (CON-24)
- [ ] Parts near the socket keep the distance from the socket and tool drawings, no tall part stands under the overhang of heat sink or pressure plate, and the finished stack covers no test point (CON-24)
- [ ] An insulator lies between a metal bolster plate and the board, and the force suits package and socket (CON-25)
- [ ] The LGA stack goes on last, on clean lands that were covered without silicone adhesive (CON-26)
- [ ] Every screw joint has a drawn stack and a torque or a named torque table; no star washers (CON-27)
- [ ] Thread ends extend 1½ threads or more (less only to avoid interference) and do not exceed the maximum; roll pins protrude at most 15 mil (0.381 mm); both keep the clearance to neighboring parts and boards (CON-28)
- [ ] Terminals are stable along their axis, and flared flanges meet the split limits (CON-29)
- [ ] Wires soldered to terminals go around the post by the angle for its type and class, or reach the bottom of the solder cup; the bare wire, even if it moves, keeps the required clearance to other nets (CON-30)
- [ ] Wire-wrap posts hold all planned wraps with gaps between wires except the Class 3 allowance. Wraps and projecting ends on both posts preserve clearance (CON-31)
- [ ] Contact metals of each pair are the same; tin pairs have been tested (CON-32)
- [ ] The exact RF series is confirmed as mating, with a continuity test (CON-33)
- [ ] No soldered wire moves in use or service (CON-34)
- [ ] Press-fit holes have no paste and are covered at the wave (CON-35)
