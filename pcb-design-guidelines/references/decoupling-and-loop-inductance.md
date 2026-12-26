# Decoupling and Loop Inductance

## When to Read This

- Type, value, voltage rating or number of capacitors.
- Capacitor placement, copper and vias at an IC.
- Inductance of a mounted capacitor, power trace, via or plane pair.
- A rail dips, rings, or has an impedance peak.

Where to start:
- Placement and return loop: DCP-10, DCP-12, DCP-13. For via footprint options, see DCP-14.
- Small board, no impedance target: DCP-01, DCP-04, DCP-06, DCP-07, DCP-10, DCP-12, DCP-13.
- Capacitor footprint: DCP-14 to DCP-17.
- Rail with a target impedance: DCP-05, DCP-08, DCP-22 to DCP-25.
- Noise on a rail with capacitors: DCP-21, DCP-27, DCP-32.

Terms: **ESL**, **ESR** = series inductance and series resistance of a capacitor. **Mounted ESL** also contains pads and vias down to the planes. **MLCC** = multilayer ceramic chip capacitor. **Puddle** = small, wide copper area that joins pads.

## Core Rules & Quantitative Guidelines

<!-- rule: DCP-01 -->
### Order of Work for Decoupling
- **Action**: Choose type, value and rating (DCP-02 to DCP-06) before the layout. Then design first the loop from the IC supply pins through the capacitor back to the IC ground pins. Follow the list below for each supply pin, right after component placement.
- **Limit / Target** (rule of thumb): The capacitors supply all current at and above the oscillator frequency. The routing from the regulator only recharges them.
- **Conditions**: Once the minimum capacitance is met, size, package, material and mounting decide more than the value.
- **Exceptions / Trade-offs**: If the loop to the capacitor has too much inductance, the current comes through the supply wiring instead.
- **How to Check**: Each pin has a named capacitor or a DCP-07 rail allocation. Check the loop before routing the regulator.

1. Place digital ICs over ground and, where present, their own supply plane. Place capacitors per DCP-10 and DCP-11.
2. Join capacitor and supply pins with short, wide copper (DCP-12), or through planes where DCP-10 allows.
3. Place the ground vias of capacitor and IC (DCP-13, DCP-14).
4. Add parallel capacitors where there is room (DCP-07).
5. Route regulator to capacitor last. This path may be long. See [trace sizing](./trace-sizing-and-current-capacity.md) and [routing strategy](./layout-setup-and-routing-strategy.md).

<!-- rule: DCP-02 -->
### Capacitor Type by Role
- **Action**: Choose the type by voltage and frequency range from the table. Use ceramic capacitors at the IC pins.
- **Conditions**: Large capacitance generally means a large part and more inductance. Ceramic capacitors reach about 100 V and about 50 µF. Above 100 V use electrolytic types, or film for high-voltage surges; above 50 µF use the bulk types in the table.
- **Exceptions / Trade-offs**:
  - Avoid aluminum electrolytics on hot boards: they dry out. Correctly stored they keep only about two to three years; check the maker's figure.
  - Use tantalum with caution, preferably polymer, not manganese dioxide. Polymer types still fail under overvoltage but do not explode.
  - Where a shorted capacitor would damage the rest, consider a fused (fail-open) tantalum. The fuse adds ESR.
  - Some linear regulators need more output ESR than ceramics have, see [power-integrity-and-pdn.md](./power-integrity-and-pdn.md).
  - Ceramics crack when the board bends, see [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md). Height and area of bulk parts: [placement-and-floorplanning.md](./placement-and-floorplanning.md).
- **How to Check**: In the parts list, each electrolytic or tantalum part has a bulk or high-voltage role, and its polarity is marked, see [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md).

| Type | Properties | Use |
| :--- | :--- | :--- |
| Aluminum electrolytic | Large value, high voltage, large body; loses capacitance with age | High-voltage points such as 48 V converter inputs |
| Tantalum oxide (manganese dioxide) | 1 to 1000 µF, low voltage, low ESR; can fail as a short and burn | Low-voltage bulk, only with the rating of DCP-04 |
| Tantalum polymer (organic) | 1 to 1000 µF, same size, very low ESR; self-healing according to one source | Preferred low-voltage bulk |
| Ceramic (MLCC) | Smallest body, very low ESR, lowest cost, highest reliability | Decoupling at every IC, high frequency |
| Ceramic array | Several contacts, very low ESL, high cost | Rarely worth it (DCP-29) |

<!-- rule: DCP-03 -->
### Ceramic Dielectric and DC Bias
- **Action**: Read the capacitance at the working voltage from the maker's curve, and use that value in every calculation. If it is too low, take a physically larger part or one with a higher voltage rating.
- **Limit / Target** (typical values, read from chart): See the table, for comparison only; use your own part's data sheet. A 10 µF, 10 V part may give only about 4 µF at 10 V.
- **Conditions**: Class II dielectrics (X5R, X7R). Avoid Y5V: its capacitance is unstable with voltage and temperature. Its higher ESR does not make up for this; for damping see DCP-23.
- **Exceptions / Trade-offs**: Even X7R can lose over half its capacitance under DC bias. Check the part’s curve. A small body loses capacitance faster (0402 more than 1206) but has less inductance (DCP-16). Take the smallest body that still holds the needed capacitance at the working voltage.
- **How to Check**: The parts list shows dielectric, body size, rated voltage and capacitance at the rail voltage. No Y5V part is used for decoupling.

| Capacitance in µF, about 4.75 at 0 V | 5 V | 10 V | 15 V |
| :--- | :--- | :--- | :--- |
| X5R 0603 | 2.0 | - | - |
| X5R 0805 | 2.5 | 1.25 | 0.75 |
| X7R 0805 | 3.4 | 1.8 | 1.2 |
| X5R 1206 | 4.0 | 2.5 | 1.6 |
| X7R 1206 | 4.4 | 3.75 | 2.9 |

<!-- rule: DCP-04 -->
### Voltage Rating of Rail Capacitors
- **Action**: Rate every decoupling, bulk and regulator filter capacitor for at least twice the DC voltage of the rail it sits on. For tantalum, count turn-on overshoot and spikes as part of that voltage.
- **Limit / Target** (rule of thumb): Rated voltage ≥ 2 × rail voltage. A 5 V rail needs at least 10 V, a 48 V input at least 96 V, in practice 100 V. For tantalum, a 12 V rail with spikes to 15 V needs at least 30 V.
- **Conditions**: All types. For tantalum oxide parts this is a firm limit: they must not run above half of their rating, because they can short and catch fire. Keep every tantalum type at 70°C ambient or less. Use the voltage on the capacitor's own side of a regulator.
- **Exceptions / Trade-offs**: One source derates polymer tantalum by only about 20 percent. Default: 2 × for these too. For other types, compare spikes and ambient with the derating in [reliability-and-dfr.md](./reliability-and-dfr.md). Also check the bias curve (DCP-03).
- **How to Check**: List each capacitor with its net, its rating and the highest DC voltage of that net. For tantalum, list the highest voltage with turn-on and spikes, and the ambient. The ratio is 2 or more.

<!-- rule: DCP-05 -->
### Minimum Capacitance From the Current Transient
- **Action**: Size capacitance for the full transient within the allowed droop. Otherwise start with 10 to 22 µF ceramic per supply pin (DCP-07 exceptions).
- **Limit / Target** (physical limit for the formula, rule of thumb for the default): C = I × Δt / ΔV, with C in F, I = current change (A), Δt = its duration (s), ΔV = allowed droop (V).
- **Conditions**: Use working-voltage capacitance (DCP-03) for the longest transient. Set ΔV from the lowest expected starting voltage to the allowed floor within the final [power-integrity-and-pdn.md](./power-integrity-and-pdn.md) ripple window. A centered start allows half the peak-to-peak span. Only a start at its top allows all of it.
- **Exceptions / Trade-offs**: An IC with little change in current needs little capacitance. More than the minimum covers the regulator's slow droop for longer, but does not lower switching noise (DCP-27).
- **How to Check**: Assume a 3.3 V start and a one-way allowance of 160 mV (about 5%, exactly 5% is 165 mV). At 100 mA for 10 µs use ≥6.25 µF for that assumed allowance. Allowing 66 mV downward (2%) needs about 15.15 µF. A 10 A LED strobe for 1 µs drops 100 µF by 0.1 V.

<!-- rule: DCP-06 -->
### One Value or Several Values
- **Action**: For surface-mount ceramics at an IC pin, use one value: the largest that comes in the small body size you assemble and keeps enough capacitance under bias. Mix values only in the cases of the table.
- **Limit / Target** (rule of thumb): 10 to 22 µF MLCC, all alike.
- **Conditions**: Ceramics with equal body and mounting have nearly the same ESL, so a 10 µF part is as good at high frequency as a 0.01 µF part. Small values then bring only less total capacitance and impedance peaks (DCP-24).
- **Exceptions / Trade-offs**:
  - The sources disagree. One wants different values in parallel at every IC, another a mix on every supply rail, each value for its own frequency range. That holds if the smaller value also has lower inductance, as with leaded parts 50 years ago. For equal bodies it is a myth.
  - Measured 0603 parts do show slightly lower ESL and higher ESR at smaller values (DCP-22). With a close plane pair, many small-value parts therefore give low inductance and still damp the peak with the planes (DCP-23), which can justify a mix if a model shows it.
  - 10 µF and 1 µF in parallel beat one 11 µF part, because two inductances are in parallel. Two equal parts gain the same without the peak.
  - Bead filters use other values, see [power-integrity-and-pdn.md](./power-integrity-and-pdn.md).
- **How to Check**: List the capacitors of each supply pin by value and body. Different values in the same body need a reason from the table.

| Case | Values |
| :--- | :--- |
| SMD ceramics, no impedance target | One value, one or more in parallel |
| Through-hole capacitors | 10 µF, 1 µF and 0.1 µF per pin. The bodies differ in ESL (about 25 nH down to 7 nH), and the high ESR damps the peaks |
| Rail with a target impedance and a power plane pair | One value or a mix, chosen with a model of all capacitors and the planes (DCP-25) |
| The IC data sheet demands a specific set | Follow it for that pin, then check the peaks (DCP-24, DCP-26) |

<!-- rule: DCP-07 -->
### Number of Decoupling Capacitors
- **Action**: Default to a separate capacitor per IC supply pin, even on shared rails. Follow any specified set (DCP-06). Add equal parts in parallel where space permits.
- **Limit / Target** (rule of thumb): 1 to 3 MLCCs of 10 to 22 µF per supply pin. One source asks for at least one of 22 µF per pin, better two.
- **Conditions**: n equal capacitors with equal, separate connections have 1/n of the ESL and ESR and n times the capacitance. VDD, VIO, AVCC and AVref pins differ in current and sensitivity, so one capacitor must not serve them all.
- **Exceptions / Trade-offs**:
  - Use rail impedance sizing in place of the per-pin default only for a BGA with many supply pins and a power plane. Minimum n ≥ 2π × f × ESL / Z before checking peaks (DCP-23). Use highest frequency f the capacitors must cover (Hz), mounted ESL per part (H) and target Z (Ω).
  - Count by actual rail connection. A 48-part ring gives 12 per plane only if split equally across four planes.
  - Memory modules carry their own high-frequency capacitors and a plane pair; count these near the sockets.
- **How to Check**: List pins, parts and values by rail. Check per-pin coverage or the specified set. For the BGA exception verify each rail separately. At 0.58 nH, 11.1 mΩ and 100 MHz use at least 33.

<!-- rule: DCP-08 -->
### Bulk Capacitance Below the Range of the Small Capacitors
- **Action**: Add bulk capacitors that hold the rail impedance down from the frequency where the converter stops responding to the range of the ceramics.
- **Limit / Target** (rule of thumb for the estimate): The converter covers the target Z up to about f = Z / (2π × L), with L its effective output inductance. From there the bulk capacitance must be at least C = 1 / (2π × f × Z), with a total parallel ESR below Z. Use more than this minimum, because L and C resonate there.
- **Conditions**: Rails with a target impedance or large load steps. High-frequency capacitors alone do not cover this range.
- **Exceptions / Trade-offs**: The corner differs between converters, so measure it or ask the maker.
- **How to Check**: Calculation with phase (DCP-25), then a load step on the built board. Example: converter assumed at 70 nH, target 11.1 mΩ, 330 µF parts with 23 mΩ and 3 nH each: f = 25 kHz, C ≥ 570 µF. Two parts have enough capacitance, but their parallel ESR of 11.5 mΩ misses the target. Three have 7.7 mΩ, yet the calculated resonance with the converter peaks at about 12.5 mΩ near 21 kHz. Five just meet the target.

| Measured example (impedances read from chart) | Result |
| :--- | :--- |
| 1.5 V, 30 A brick converter, 10 A step with 50 ns rise time | Spike of −105 mV, −26 mV left after 100 µs, full recovery after about 200 µs |
| Same rail, only 42 µF of ceramics | Impedance rises to about 70 mΩ near 80 kHz |
| Same rail with six 330 µF polymer tantalums | About 10 mΩ at 3 to 4 kHz, about 3 mΩ near 80 kHz |

Measured range of each value on a 10.3 in × 4.0 in (262 × 102 mm) board with a close plane pair:

| Value (number in one set) | Range |
| :--- | :--- |
| 330 µF polymer tantalum (1) | 10 kHz to 3 MHz |
| 1.0 µF 0603 (1) | 3 to 10 MHz |
| 0.1 µF 0603 (2) | 10 to 30 MHz |
| 0.01 µF 0603 (6) | 30 to 200 MHz |

One set kept the impedance at or below about 100 mΩ from 10 kHz to 100 MHz, two sets about 50 mΩ (read from chart). For design, let discrete capacitors end at the frequency in [power-integrity-and-pdn.md](./power-integrity-and-pdn.md).

<!-- rule: DCP-09 -->
### Total Rail Capacitance and Inrush Current
- **Action**: Add up all capacitance on each rail that is switched on or plugged in, and estimate the inrush current. If the source cannot supply it, reduce the capacitance or add a soft-start circuit.
- **Limit / Target** (physical limit for the estimate): Peak ≈ V / R, lasting about one time constant R × C. V is the supply voltage, R the source resistance (Ω), C the total rail capacitance (F). Compare the peak with what the source can supply.
- **Conditions**: Above all boards powered from USB, where inrush can pull the hub's voltage low enough to cause a fault. The pulse is probably too short to trip a fuse but may raise an error.
- **Exceptions / Trade-offs**: A soft-start circuit is a series MOSFET whose resistance falls as the rail charges. A high capacitance at a regulator output can also stop the regulator from starting, see [power-integrity-and-pdn.md](./power-integrity-and-pdn.md).
- **How to Check**: Calculation, then a current measurement at power-up. Example: 5 V with 0.5 Ω gives up to 10 A; with 1000 µF it lasts about 500 µs. Measured on boards with about 200 µF on USB: 3 A for about 0.25 ms in one case, 2 A through a 0.5 Ω sense resistor in another.

<!-- rule: DCP-10 -->
### Distance Between Capacitor and IC
- **Action**: Unless the close-pair exception applies, place each capacitor directly beside its supply pin with nothing between. Put lowest mounted ESL nearest, bulk farther out.
- **Limit / Target** (rule of thumb): With power and ground planes use separate vias at both parts beyond 0.100 in (2.54 mm). The source gives no endpoints. For screening measure straight between IC and capacitor supply pad centers in plan view. If endpoint choice could change the result, leave it unverified pending a project convention.
- **Conditions**: Minimize distance without a close pair, including on two layers or four with two ground planes.
- **Exceptions / Trade-offs**:
  - The sources disagree. Most ask for the shortest distance. One measured that position makes little difference: a 0.1 µF 0603 part moved in steps of about 2.5 in (64 mm) along a 10.3 in (262 mm) board shifted its series resonance by only 8% and the parallel resonance hardly at all.
  - That test used 15.8 nF on 41 in², about 380 pF/in² (59 pF/cm²). With a comparable close pair near the IC side, favor short vias and convenient routing and assembly (DCP-11, DCP-17).
  - "Smallest value nearest" matters only if the smaller value has less inductance.
  - If wave soldering needs more clearance around the pins, move the capacitor to the other side and reflow it, or use selective soldering, see [reflow-and-wave-soldering.md](./reflow-and-wave-soldering.md).
- **How to Check**: Without the exception, inspect for a shorter feasible loop at each pin. With it, verify the stackup and short independent vias at both parts. Check the distance rule in either case.

Measured on a 3.3 V rail while three I/Os switched together, only the capacitor position changed (read from chart, distances not given):

| Position | Lowest rail voltage |
| :--- | :--- |
| Closest | about 2.9 V |
| Farther away | about 2.6 V |
| Far away | about 2.1 V |

<!-- rule: DCP-11 -->
### Board Side and Plane Pair for Capacitors
- **Action**: Mount high-frequency capacitors on the IC side and connect them to the nearest power/ground plane pair.
- **Limit / Target** (calculated example, formula checked by measurement): Twelve 0603 capacitors, four vias each, plane pair near the IC side, excluding plane inductance: same side 0.58 nH each (48 pH together); opposite side 1.15 nH each (95 pH together, about double).
- **Conditions**: Boards with power planes. Via length from pads to plane pair counts for both capacitor and IC.
- **Exceptions / Trade-offs**:
  - No room beside the IC: with a close plane pair near the IC side, go farther out on the same side first (DCP-10). Otherwise use the far side, calculate with longer vias (DCP-17), and add parts if needed.
  - An older two-layer guide puts the capacitor on the bottom, centered under the IC, to fold the loop. Use this only without a continuous bottom ground plane ([grounding-and-return-paths.md](./grounding-and-return-paths.md)) and if that side is assembled anyway ([dfa-and-assembly.md](./dfa-and-assembly.md)); otherwise keep it on top.
- **How to Check**: Read each capacitor's plane-pair depth from the stackup: no other pair of that rail is nearer. Far-side capacitors had no usable IC-side spot and are calculated with real via length.

<!-- rule: DCP-12 -->
### Copper Shapes Between Capacitor and IC
- **Action**: Join the supply pads of the IC and its capacitors with one short, wide copper shape that contains the pads (power puddle). Do the same on the ground side, with short, wide connections to the ground vias. Do not string a row of distant capacitors on a long, narrow trace.
- **Limit / Target** (rule of thumb): Any trace in this loop is at most about three times as long as wide, see [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md).
- **Conditions**: Applies to surface connections. A capacitor joined through planes (DCP-10) needs only a short link from each pad to its own via. Power and ground sides count equally. Run the power copper over the ground plane.
- **Exceptions / Trade-offs**:
  - Give pads in a puddle a thermal relief by default, except on the heat path of a hot part, see [thermal-management.md](./thermal-management.md).
  - The space under the IC can hold a ground puddle: copper with tented vias (DCP-13) to the ground plane and wide connections to the ground pads.
  - Without a ground plane, extend the microcontroller's ground area to the capacitors instead of running a trace. Run an unavoidable trace back over or under another part of the same loop.
  - Do not pour power over whole signal layers for this, see [power-integrity-and-pdn.md](./power-integrity-and-pdn.md).
- **How to Check**: At each IC follow supply pad, capacitor, ground via and ground pad. Apart from relief spokes, the copper is as wide as the pads or wider where space allows, and no segment exceeds the ratio above.

<!-- rule: DCP-13 -->
### Own Vias for Every Capacitor and Ground Pin
- **Action**: Give every capacitor pad that goes to a plane, and every IC ground pad, its own via or vias. Never let several capacitors, pins or signals share a ground via.
- **Limit / Target** (rule of thumb): At least one via per pad, more where they fit (DCP-14).
- **Conditions**: Place the via as close to its pad as the process allows, without an avoidable trace. IC ground vias may lie under the package if that is shorter; this also keeps routing channels free. Tent vias under the package or close to IC pads, except thermal vias in an exposed pad, see [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md).
- **Exceptions / Trade-offs**: A shared via adds inductance common to all its users, which weakens the capacitors and raises SSN (ground bounce). Extra vias cost almost nothing. A ground puddle with at least as many vias as pads is not sharing.
- **How to Check**: Highlight the ground net around each IC. There are at least as many vias as pads, and no single via is the only path of two pads. No via under an IC body has a mask opening, except in an exposed pad.

<!-- rule: DCP-14 -->
### Via Position at Capacitor Pads
- **Action**: Place the two vias of a low-voltage capacitor, power and ground, as close to each other as hole spacing allows: between the pads if they fit, otherwise at the long side of the part, beside the pads. Avoid a trace between pad and via. Use two vias per pad where space and cost allow.
- **Limit / Target** (footprint examples): The two end-via cases were measured on the V1/GND plane pair.
- **Conditions**: On 0603 and smaller there is no room between the pads, so use the sides. For capacitors on high-voltage nets use DCP-15.
- **Exceptions / Trade-offs**:
  - Two side vias give most of the gain without the extra drilling.
  - Large tantalum parts: three vias per pad on the inner edges. Six vias can halve ESL and ESR against two, which matters for parts with ESR as low as 15 mΩ.
  - Solder can drain into a via that touches a pad. It needs a solder mask web or a plugged via, see [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md).
  - For that reason one source asks for at least 20 mil (0.5 mm) of trace between pad and via, which costs 0.2 to 0.3 nH per side at 10 to 15 nH/in. Default: vias at the pad with a mask web if the fab can hold it, else plugged vias at the pad, else the shortest trace the via file allows.
  - For critical high-speed parts a via in the pad is shortest of all. It must be blind, or filled and plated over. Ask the fab first, and agree the solder fillet criteria with the assembler (same file).
  - Use thermal relief at the plane for vias in or touching a solder pad or connected by a trace that fails the relief conditions in [thermal-management.md](./thermal-management.md) (THM-15).
  - For long service life, check DC-biased hole pairs by [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md) (CAF-02). At 39 mil (0.9906 mm) pitch with 13 mil (0.3302 mm) drills, only 26 mil (0.6604 mm) remains wall to wall before allowances. A shortfall after allowances fails the distance target even with mitigation. This is no voltage spacing.
- **How to Check**: Check ranks 1 to 3 or blind or filled and plated-over via-in-pad. Rank 4 requires the soldering reason and shortest trace. Reject rank 5. Check relief including traces shorter than the THM-15 minimum length. Report CAF distance separately from mitigation and laminate tests matching spacing and bias (CAF-08).

| Rank | Position |
| :--- | :--- |
| 1 | Between the pads, each via at its own pad |
| 2 | At the sides of the pads. With two vias, both on the same long side |
| 3 | Touching the outer ends of the pads |
| 4 | Beyond the ends, on short traces |
| 5 | Beyond the ends, on long or bent traces |

| Part | Vias | Distance between power and ground vias | Mounted ESL |
| :--- | :--- | :--- | :--- |
| 1206 | 2, beyond the ends | 250 mil (6.35 mm) | 1.87 nH |
| 1206 | 4, between the pads | 50 mil (1.27 mm) | 0.87 nH |
| 1206 | 4, at the sides | 100 mil (2.54 mm) | 0.94 nH |
| 0603 | 2, beyond the ends | 150 mil (3.81 mm) | 1.19 nH |
| 0603 | 2, at the sides | 50 mil (1.27 mm) | 0.78 nH |
| 0603 | 4, at the sides | 50 mil (1.27 mm) | 0.58 nH |
| 0402 | 4, at the sides | 39 mil (1.0 mm) | 0.45 nH |
| Tantalum, D case | 6, inner pad edges | 100 mil (2.5 mm) | 2.9 nH |

The 0603 pattern with 50 mil fits the channels of a 50 mil pitch BGA, the 0402 pattern those of a 1.0 mm pitch.

<!-- rule: DCP-15 -->
### Via Position at High-Voltage Capacitors
- **Action**: On capacitors at high voltage, such as the 48 V input of a DC/DC converter, place no via and no surface copper between the pads. Put the vias beside the side edges of the pads, two per pad.
- **Limit / Target** (footprint example): 1206 with four side vias: 0.94 nH, only slightly more than 0.87 nH with vias between the pads. The 0.100 in (2.54 mm) between side-via centers describes the footprint only. Determine voltage spacing separately.
- **Conditions**: The sources name 48 V inputs as an example and give no threshold and no distance. Default: apply this rule from 48 V up. Take the spacing between copper of the two nets, via pads included, from [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md), and the voltage from the highest value the net can reach.
- **Exceptions / Trade-offs**: Below 48 V, vias between the pads are allowed only if they also keep that spacing. Capacitors that would join two sides of an isolation barrier are not decoupling capacitors; the same file says what may bridge a barrier.
- **How to Check**: Check high-voltage capacitors for two side vias per pad and no via or surface copper between pads. At every voltage run spacing DRC on pads, vias and traces of both nets.

<!-- rule: DCP-16 -->
### Case Size
- **Action**: Use the smallest ceramic body that holds the needed capacitance and voltage rating and that your assembler places well. Do not use a smaller body only to save inductance on a large board.
- **Limit / Target** (typical values): See the table. ESL depends on body size, hardly on capacitance.
- **Conditions**: The columns come from different sources and do not agree. Use them to rank sizes. For design use mounted values (DCP-14, DCP-17).
- **Exceptions / Trade-offs**:
  - The step from 0603 to 0402 gained only 0.13 nH (0.58 to 0.45 nH), by one source not worth the assembly trouble on a large board (experience from about 2003). If your assembler places 0402 routinely, take the gain.
  - Parts of the same size from different makers differ: one 0603 series had 0.12 nH more than another on the same footprint, in several batches.
  - The low value for 1210 breaks the order of its column; do not rely on it.
- **How to Check**: Ask the assembler for the smallest body it places at normal yield. High-frequency capacitors on the parts list are no larger than capacitance and rating demand. If the supplier changes on a calculated rail, check the ESL again.

| Body | Ceramic, source 1 (nH) | Ceramic, source 2 (nH) | Tantalum (nH) |
| :--- | :--- | :--- | :--- |
| 0402 | - | 0.35 | - |
| 0603 | 0.85 | 0.63 | - |
| 0805 | 1.05 | 0.85 | 1.6 |
| 1206 | 1.25 | 1.5 | 2.2 |
| 1210 | 1.02 | - | 2.25 |
| 2312 | - | - | 2.8 |

<!-- rule: DCP-17 -->
### Mounted Inductance of a Capacitor
- **Action**: Shorten breakout traces and vias. Use mounted ESL (part, footprint and vias to the plane pair) for resonance and noise calculations.
- **Limit / Target** (measured fit): ESL = C0 + LV × LF / NV. C0 = part with footprint (pH), LV = via length from pad to plane pair (mil), LF = 35.5 pH/mil (1.4 nH/mm) for 0603, NV = total number of vias. The fit is within a few pH of measurements on a 100 mil (2.54 mm) board.
- **Conditions**: Thin plane dielectric, 0603 with two vias 150 mil (3.81 mm) apart beyond pad ends or four 50 mil (1.27 mm) apart at pad sides. Otherwise use measured mounted ESL (DCP-14) or sum part (DCP-16), breakout traces and capacitor vias.
- **Exceptions / Trade-offs**: For the full loop add plane spreading once (DCP-19), IC vias and package (DCP-20). A generic 2 nH mounting estimate for 1206 fits only a poor footprint (DCP-14).
- **How to Check**: Calculation. Example: 0603, four vias, 13.5 mil deep: 460 + 13.5 × 35.5 / 4 = 580 pH. The same part on a pair 77.5 mil deep: 1150 pH.

| Part (ESL in nH by via length) | Vias | C0 (pH) | 13.5 mil (0.34 mm) | 28.8 mil (0.73 mm) | 62.5 mil (1.59 mm) | 77.5 mil (1.97 mm) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 0603, maker A | 2 | 950 | 1.19 | 1.46 | 2.06 | 2.33 |
| 0603, maker A | 4 | 460 | 0.58 | 0.72 | 1.01 | 1.15 |
| 0603, maker B | 4 | 580 | 0.70 | 0.84 | 1.13 | 1.27 |
| Array, LF 44.4 pH/mil | 8 | 151 | 0.23 | 0.31 | 0.50 | 0.58 |

| Loop element | Order of magnitude |
| :--- | :--- |
| Surface traces | 10 to 15 nH/in (0.4 to 0.6 nH/mm) |
| Vias from capacitor to planes | 0.2 to 0.5 nH each, 0.4 to 1 nH for the pair |
| Plane spreading, separate from mounted ESL | 0.1 nH fallback only |

<!-- rule: DCP-18 -->
### Inductance of Power Traces and Wires
- **Action**: Estimate power-path loop inductance from the matching geometry row, counting both power and return paths. To cut it, shorten first, then bring power closer to ground, then widen.
- **Limit / Target** (physical limit for formulas, typical values for the rest): See tables.
- **Conditions**: L = loop inductance, h = trace-to-plane dielectric, w = trace width, Len = length, D = loop diameter, d = wire diameter. Wide-trace formula holds only for w much larger than h.
- **Exceptions / Trade-offs**:
  - At w = h, the wide-trace formula gives 32 nH/in, above a real 6 mil trace; use narrow-trace values or a calculator.
  - Widening a narrow trace from 6 to 12 mil cuts inductance only 12%; halving length halves it.
  - Loop inductance scales about as D × ln(D), not with area.
  - Package lead values below are single examples from wide ranges; two-layer BGAs can have much higher supply-lead than ground-lead inductance. Use full ranges and power-pin data in [critical-length-reflections-and-noise.md](./critical-length-reflections-and-noise.md) (CRL-24).
  - Current-capacity trace width: [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md).
- **How to Check**: Calculate each capacitor-to-IC loop. Examples: 0.25 in of 100 mil copper, 10 mil over ground: 32 × 10 × 250 / 100 = 800 pH. 1 in loop of 20 mil wire: 32 × 0.5 × (ln(8 / 0.02) − 2) = 64 nH, about 20 nH/in over 3.1 in circumference.

| Geometry | Loop inductance |
| :--- | :--- |
| Wide trace or puddle over a plane | L = 32 pH/mil × h × Len / w (1.26 pH/µm × h × Len / w) |
| Trace 60 mil (1.5 mm) over plane, 6 mil wide | about 20 nH/in of trace (0.79 nH/mm) |
| Same, 12 mil wide | about 17.6 nH/in (0.69 nH/mm) |
| Two 6 mil traces side by side, 50 mil centers, no plane | about 28 nH/in (1.1 nH/mm) |
| 50 Ω line | about 10 nH/in (0.4 nH/mm) |
| Round wire loop | L = 32 nH/in × (D / 2) × (ln(8D / d) − 2), D and d in inches |
| Loose wires, rule of thumb | 20 nH/in of loop circumference (0.8 nH/mm) |

| Single part in path | Typical inductance |
| :--- | :--- |
| Via, 100 mil (2.54 mm) tall | 1 nH |
| 249-pin BGA supply lead | 0.2 nH (example; plastic BGA range 0.13–5.1 nH, CRL-24) |
| 208-pin QFP supply lead | 9 nH (example; range 5.31–8.74 nH, CRL-24) |
| 20-pin DIP supply lead | 13 nH (example; range 3.4–13.7 nH, corner power pin 13.7 nH, CRL-24) |
| Jumper on 100 mil header pins | about 10 nH |

<!-- rule: DCP-19 -->
### Inductance of a Plane Pair Between Capacitor and IC
- **Action**: Replace the DCP-17 plane fallback with calculated spreading inductance. Compare with parallel mounted ESL and improve the larger first, usually mounting.
- **Limit / Target** (physical limit): Per square, Lsq = 32 pH/mil × h (1.26 pH/µm × h), with h the dielectric of the pair. For one power plane between two ground planes use h = T1 × T2 / (T1 + T2). From a ring of capacitors to the chip: L = Lsq / (2π) × ln(R2 / R1), R1 = center to chip edge, R2 = center to capacitors.
- **Conditions**: Solid adjacent planes. Any square has the same value.
- **Exceptions / Trade-offs**: The capacitance route gives the same result: Z0 = (√εr / 3) × (100 / C) and L = Z0² × C, with C in pF per cm of a 1 cm wide strip, Z0 in Ω, L in pH/cm. Planes far apart have proportionally more inductance, and then distance matters again (DCP-10).
- **How to Check**: Calculation. Example: T1 = 3 mil, T2 = 9 mil give h = 2.25 mil and Lsq = 72 pH. Check with εr = 4: C = 400 pF/in² = 62 pF/cm², Z0 = 1.07 Ω, L = 71.6 pH. Chip 0.8 in square (R1 = 0.4 in), capacitors at R2 = 1.0 in: L = 10.4 pH, against 48 pH for twelve capacitors of 580 pH.

<!-- rule: DCP-20 -->
### Supply Vias on the IC Side
- **Action**: Include the IC side in the loop. Keep the vias from the IC's supply and ground pads to the planes short, place supply and ground vias next to each other, and use many in parallel.
- **Conditions**: Boards where IC and capacitor meet through planes. The inductance of a supply via depends on its length and on the distance to the nearest ground via.
- **Exceptions / Trade-offs**: Via length inside the board is fixed by the plane position, so choose the pair near the IC (DCP-11). Package leads can outweigh everything on the board (DCP-18, DCP-32). In products with a long service life, the hole wall distance of DCP-14 applies here too.
- **How to Check**: Every supply pad of the IC has its own via or a puddle with several, and a ground via lies beside it. On a BGA compare the number of supply vias with the number of supply balls.

<!-- rule: DCP-21 -->
### Rail Noise From Loop Inductance
- **Action**: Estimate IC dip from loop inductance and current slope. If over the downward allowance (DCP-05), reduce inductance. The load sets the transient, usually leaving little scope to reduce it.
- **Limit / Target** (physical limit): V = L × dI/dt, with V in volts, L in nH and dI/dt in A/ns. The allowed ripple is in [power-integrity-and-pdn.md](./power-integrity-and-pdn.md).
- **Conditions**: L covers the capacitor, its mounting, the copper or planes to the IC, and the IC's own vias and leads. Constant current causes no such noise.
- **Exceptions / Trade-offs**: A working board can fail with a newer part that switches faster or draws more current. The dip can also start ringing.
- **How to Check**: Five outputs at 30 mA/ns each give 0.18 V across 1.19 nH or 0.09 V across 0.58 nH. These are mounted capacitor contributions only (DCP-14). Calculate the full loop and measure at the IC pins.

| Measured | Result |
| :--- | :--- |
| Same 5 V circuit, rise time 0.5 µs | 0.1 V dip (2%) |
| Same circuit, rise time 0.05 µs | 0.7 V dip (14%) |
| 400 mA switched on a breadboard, 5 V rail, long supply wire | 2 V dip |
| Same, short supply wire | 0.5 V dip |

<!-- rule: DCP-22 -->
### Capacitor Model and Series Resonance
- **Action**: Model every real capacitor as ESR, ESL and C in series, with mounted ESL and capacitance at the working voltage. Judge it by its impedance at the frequency you need.
- **Limit / Target** (physical limit): |Z| = √(ESR² + (XL − XC)²). XL = 6.28 mΩ × f × L, with f in MHz and L in nH. XC = 159 mΩ / (f × C), with C in µF. Series resonance: f = 159 MHz / √(L × C), with L in nH and C in nF. There |Z| = ESR, the minimum.
- **Conditions**: The impedance falls by 20 dB per decade below resonance and rises as fast above it, where it depends only on ESL.
- **Exceptions / Trade-offs**:
  - Some sources call a capacitor useless above its resonance. That holds for parts that must act as a capacitor: use those below it. A decoupling capacitor still helps while 2π × f × ESL is below the target, so a 10 µF part is no worse at 100 MHz than a 0.1 µF part with the same ESL.
  - Data sheets usually give C and ESR at 1 kHz and no ESL. All three change with frequency. Measure mounted parts for a critical rail.
- **How to Check**: Calculation, then an impedance sweep ([power-integrity-and-pdn.md](./power-integrity-and-pdn.md)). Example: 1 µF, 2 nH, 15 mΩ has its resonance at 3.6 MHz with 15 mΩ, and 1.26 Ω at 100 MHz.

Measured on a test board with vias 11 mil (0.28 mm) long from capacitor pad to plane:

| Part | C at 1 kHz | C at 1 MHz | ESR (mΩ) | ESL (nH) | Series resonance (MHz) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 330 µF, 6.3 V polymer tantalum | 343 µF | - | 23 | 3.1 | 0.25 |
| 1.0 µF, 10 V 0603 | 1.13 µF | 650 nF | 20 | 0.7 | 6 |
| 0.1 µF, 10 V 0603 | 94.5 nF | 81 nF | 40 | 0.6 | 18 |
| 0.01 µF, 10 V 0603 | 9.5 nF | 9 nF | 60 | 0.5 | 50 |
| 0.1 µF, 16 V 0612 | 95 nF | 92 nF | 14 | 0.38 | 23 |
| 0.1 µF, 16 V array | 97 nF | 82 nF | 27 | 0.25 | 35 |

For first estimates only: C at 1 MHz and ESL of the 0.01 µF part would resonate at 75 MHz, not 50.

<!-- rule: DCP-23 -->
### Peak Between Capacitors and Plane Capacitance
- **Action**: On boards with a power plane pair, calculate the parallel resonance between mounted capacitors and plane capacitance. Keep it away from the clock and harmonics of clock and data, and keep enough ESR to limit it.
- **Limit / Target** (physical limit): f = 159 MHz / √(L × Cp), with L = ESL of all high-frequency capacitors in parallel (nH) and Cp = plane capacitance (nF). Peak ≈ ESL / (ESR × Cp), with ESL and ESR of one part in H and Ω, Cp in F.
- **Conditions**: Several hundred MHz is typical with many capacitors. The peak is always higher than the impedance of the planes alone. The peak formula is rough: a little low at high ESR, about five times too high in the measured case below.
- **Exceptions / Trade-offs**:
  - n equal capacitors raise the peak's frequency by √n, but by the formula do not lower it, because ESL and ESR fall together. More plane capacitance or more ESR lowers it.
  - "The lowest ESR is always best" is a myth. ESR must be low enough for the target at low frequency and high enough to damp the peak. Where a peak misses the target, add some capacitors with controlled, higher ESR; the impedance then rises at some other frequencies. In a simulation (read from chart) 0.05 Ω parts alone peaked at about −13 dB near 5 MHz and 0 dB near 19 MHz; mixed with 0.75 Ω parts the network stayed near −10 dB from 15 to 25 MHz. The sharp peak near 200 MHz stayed high (about 25 dB mixed, above 30 dB alone), so check it separately.
  - Resonances of the planes themselves: [power-integrity-and-pdn.md](./power-integrity-and-pdn.md).
- **How to Check**: For each rail, compare calculated f and peak with clock, harmonics and target impedance. Confirm by impedance sweep.

| Case | Frequency | Peak ("about" = read from chart) |
| :--- | :--- | :--- |
| 1 µF, 2 nH, planes 10 nF, ESR 20 mΩ | 35.6 MHz | 9.5 Ω (formula 10 Ω) |
| Same, ESR 100 mΩ | same | about 2 Ω (formula 2 Ω) |
| Same, ESR 400 mΩ | slightly lower | about 0.7 Ω (formula 0.5 Ω) |
| Measured: 0.1 µF 0603, 1.09 nH, 45 mΩ, planes 1.11 nF; series resonance at 16.8 MHz | 145 MHz | about 4 Ω (formula 22 Ω) |

<!-- rule: DCP-24 -->
### Peak Between Different Capacitor Values
- **Action**: Before mixing capacitor values on a rail, find the impedance peak between each pair of neighboring values, and check that no harmonic of a switching frequency falls on it.
- **Limit / Target** (physical limit, approximation): Between the two series resonances the larger value acts as an inductor and the smaller as a capacitor. The peak lies near f = 159 MHz / √((L1 + L2) × C2). L1 and C1 are ESL (nH) and capacitance (nF) of all larger-value parts in parallel, L2 and C2 the same for the smaller value. If C1 is below about 10 × C2, replace C2 by C1 × C2 / (C1 + C2).
- **Conditions**: Low-ESR ceramics of different value. Equal parts have no peak between them.
- **Exceptions / Trade-offs**: Rail noise follows the peaks, so extra dips bring no gain. A harmonic on a peak can cause a serious emission problem. Higher ESR lowers the peak.
- **How to Check**: Calculation or simulation with mounted ESL. Example: 100 nF (resonance 16 MHz, so 0.99 nH) with 1 nF (170 MHz, so 0.88 nH) gives 116 MHz. The source shows 120 MHz and about 0.5 Ω against a target of about 0.06 Ω (read from chart). A clock of 10, 20, 30, 40 or 60 MHz has a harmonic at 120 MHz.

| Simulated set of three MLCCs (read from chart) | Result |
| :--- | :--- |
| Three different values | Peaks of about 0.04 Ω near 4 MHz and 0.09 Ω near 13 MHz |
| Three equal values | No peaks, lower impedance at low frequency, same at high frequency |

<!-- rule: DCP-25 -->
### Checking a Capacitor Set Against the Target Impedance
- **Action**: Sweep the rail's target band with phase. For the lumped model at frequency f let s = j2πf (j² = −1). Each capacitor branch has Z = ESR + s × ESL + 1/(s × C). Include the converter (R + s × L) and ideal plane capacitance (1/(s × C_plane)) as separate branches. For branches across the same two AC nodes, Z_rail = 1 / Σ(1/Z). Count each part once. R and L are converter resistance and inductance. Compare the magnitude of Z_rail with the target. Adjust count, ESL and ESR.
- **Limit / Target** (project target): AC target and its frequency range: [power-integrity-and-pdn.md](./power-integrity-and-pdn.md).
- **Conditions**: In the 2.5 V DDR1 example (PDN-19), half the Vtt capacitors return to ground and half to 2.5 V. The calculated Vtt peak assumes the 2.5 V rail is AC ground. For that design, model both rails and actual returns. Predictions to 1 GHz need plane models. A 3D model also shows pulse-induced ripple.
- **Exceptions / Trade-offs**:
  - Published sets are starting points, not proof. The four below are one design example on an 8 in × 10 in (203 × 254 mm) board. Its plots ignore phase, yet three exceed the target near 200 MHz. With phase, all four miss it by far.
  - Use more small-value than large-value parts. Their higher ESR allows a low total ESL without a very low total ESR.
- **How to Check**: With all branches below and a lumped 32 nF plane, the 2.5 V set peaks near 0.29 Ω at 186 MHz. About 13 mΩ suggests lost phase. Distributed planes and part positions change the peak. Plot your rail against target.

| Rail | 330 µF / 1.0 µF / 0.1 µF / 0.01 µF | Plane capacitance (nF) | AC target (mΩ) | Peak near 200 MHz, magnitudes only (mΩ, read from chart) | Peak with phase (mΩ, calculated) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 2.5 V | 3 / 3 / 6 / 12 | 32 | 11.1 | 13 to 14 | 290 at 186 MHz |
| 1.8 V | 2 / 2 / 4 / 8 | 32 | 22.5 | 16 | 270 at 156 MHz |
| 1.25 V DDR1 Vtt | 2 / 2 / 4 / 12 | 15.6 (the source's table prints 32) | 19.2 | 20 to 21 | 590 at 243 MHz |
| 1.3 V core | 3 / 3 / 6 / 12 | 28.6 with die | 9.0 | 14 to 15 | 330 at 195 MHz |

ESR (mΩ) / ESL (nH) per part in this example: 330 µF 23 / 3; 1.0 µF 20 / 0.7; 0.1 µF 40 / 0.6; 0.01 µF 60 / 0.5; converter 0.1 / 70. The 2.5 V ceramics in parallel have 6.7, 6.7 and 5.0 mΩ, and 0.233, 0.100 and 0.042 nH.

## Common Pitfalls, Myths & Trade-offs

<!-- rule: DCP-26 -->
### Copying Data Sheet or Reference Design Decoupling
- **Action**: Use the number, value, position, body size and ESR of capacitors in the IC's data sheet as a starting point. Then check loop inductance, bias loss and rating yourself.
- **Conditions**: The recommendation usually makes the circuit work, but does not prove that the board passes emission tests. Reference designs often carry over arbitrary choices, such as three values per pin or one 0.1 µF.
- **Exceptions / Trade-offs**: For a small low-power microcontroller the data sheet network is enough for function. DCP-25 is for processors, FPGAs and wide fast buses. Default: keep at least its capacitor count and total capacitance, and any type or ESR it demands.
- **How to Check**: For each IC, compare the parts list with the data sheet. Each difference has a written reason, and so does each value copied from a reference design.

<!-- rule: DCP-27 -->
### Larger Capacitance Against Switching Noise
- **Action**: Do not raise the capacitance to cure fast switching noise once the minimum of DCP-05 is met. Shorten and widen the loop to the capacitor, or add equal capacitors in parallel.
- **Limit / Target** (measured example): 1 µF and 1000 µF in the same position gave the same switching noise.
- **Conditions**: Noise during the current edge comes from inductance. A slow droop after the edge comes from missing capacitance or a slow regulator.
- **Exceptions / Trade-offs**: A larger value does no harm if it adds no inductance and passes DCP-09.
- **How to Check**: Measure the rail at the IC pins. A spike during the edge points to inductance (DCP-21), a sag that lasts longer to capacitance (DCP-05, DCP-08).

<!-- rule: DCP-28 -->
### Very Small Capacitor Values
- **Action**: Do not add 100 pF or 470 pF capacitors to a rail to improve high-frequency impedance. Use plane capacitance there.
- **Limit / Target** (measured example): On an 8 in × 8 in (203 × 203 mm) line card with 44 nF of plane capacitance and 140 other capacitors, 50 parts of 470 pF and 50 of 100 pF had little effect. The rail stayed near 20 mΩ up to several MHz, with peaks of about 20 mΩ (25 MHz) and 30 mΩ (110 MHz) between the dips of the larger values, and showed plane resonances above about 300 MHz (read from chart).
- **Conditions**: Rails with power planes. Mounted inductance limits the frequency range of small discrete capacitors too, see [power-integrity-and-pdn.md](./power-integrity-and-pdn.md).
- **Exceptions / Trade-offs**: Without a power plane, lower the loop inductance instead. Small values in bead filters or between grounds have another purpose.
- **How to Check**: Search the parts list for values of 470 pF and below between a supply and ground. Each has a purpose other than rail impedance.

<!-- rule: DCP-29 -->
### Low-Inductance Arrays and 0612 Parts
- **Action**: Use two standard 0603 capacitors in parallel instead of one array or 0612 capacitor.
- **Limit / Target** (measured example, nominal 100 nF, vias 30 mil (0.76 mm) long, prices of about 2003): See the table.
- **Conditions**: The mounting inductance dominates, so two 0603 parts come close to the array (0.41 against 0.315 nH) and beat the 0612 (0.52 nH).
- **Exceptions / Trade-offs**: Special parts come from few makers. The 0612 is used on some IC packages.
- **How to Check**: For each array or 0612 on the parts list, the notes show why two standard parts do not fit.

| Part | Vias | C (nF) | ESR (mΩ) | ESL (nH) | Cost (cents) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| One 0603 | 4 | 84 | 25 | 0.84 | 1 |
| Two 0603 | 4 each | 168 | 14 | 0.41 | 2 |
| 0612 | 6 | 92 | 14 | 0.52 | 15 |
| Array | 8 | 90 | 27 | 0.315 | 40 |

<!-- rule: DCP-30 -->
### Leaded Capacitors for Decoupling
- **Action**: Do not use leaded capacitors for decoupling on a PCB. Use small surface-mount ceramics, above all on two-layer boards.
- **Limit / Target** (typical values): Leaded parts have about 25 nH (electrolytic) down to 7 nH (0.01 µF ceramic disc), about 10 times a well-mounted MLCC. One source puts their self-resonance at about 80 MHz; a 0.01 µF disc with 7 nH reaches only 19 MHz.
- **Conditions**: A solderless breadboard has the same limit: about 0.5 in (13 mm) of power and of ground path, about 20 nH at best. A PCB gains only with very short, wide connections over a ground plane.
- **Exceptions / Trade-offs**: Default: leaded bulk capacitors are acceptable with surface-mount ceramics placed per DCP-10. If only leaded parts are possible, mix the values (DCP-06) and question the design.
- **How to Check**: Search the parts list for leaded capacitors on supply nets. Each has a bulk or high-voltage role, and IC supply pins have ceramic SMD coverage per DCP-07, unless only leaded parts are possible.

<!-- rule: DCP-31 -->
### Series Parts Between an IC and Its Capacitor
- **Action**: Never put a jumper, switch or bead between an IC and its decoupling capacitors. Put it on the supply side of the capacitors.
- **Limit / Target** (typical value): A jumper on 100 mil header pins adds about 10 nH, more than the whole loop of a good layout.
- **Exceptions / Trade-offs**: None for the pin's own capacitor. Damping resistors in bead filters: [power-integrity-and-pdn.md](./power-integrity-and-pdn.md).
- **How to Check**: In the schematic, IC pin and capacitor share a net. On the layout, no part interrupts the copper between them.

<!-- rule: DCP-32 -->
### Decoupling Against Package Bounce
- **Action**: Do not expect more board capacitors to cure bounce from package supply and ground leads. Choose a lower-inductance package before layout starts.
- **Conditions**: Many outputs switching together. Package lead inductances: [critical-length-reflections-and-noise.md](./critical-length-reflections-and-noise.md) (CRL-24).
- **Exceptions / Trade-offs**: Still keep board vias short (DCP-20). Other measures: slower edges, staggered switching, and outputs spread over several rails ([critical-length-reflections-and-noise.md](./critical-length-reflections-and-noise.md)).
- **How to Check**: Calculate V = L × dI/dt using package supply or ground inductance alone (CRL-24 in [critical-length-reflections-and-noise.md](./critical-length-reflections-and-noise.md)) and the summed current step of all outputs switching together. If it exceeds the noise budget, change the package or switching, not the capacitors.

## Related Topics

- [Target impedance, ripple budget, plane capacitance, regulator capacitors, bead filters, impedance sweep](./power-integrity-and-pdn.md)
- [Ground plane, microcontroller ground, capacitors between planes](./grounding-and-return-paths.md)
- [Power trace width, length-to-width ratio](./trace-sizing-and-current-capacity.md)
- [Routing order](./layout-setup-and-routing-strategy.md)
- [Vias at and in pads, tenting](./via-fill-and-via-in-pad.md)
- [Hole distance](./caf-corrosion-and-coating.md)
- [High-voltage spacing, isolation barriers](./clearance-creepage-and-spacing.md)
- [Package lead inductances and package bounce](./critical-length-reflections-and-noise.md)
- [One board side or two](./dfa-and-assembly.md)
- [Derating](./reliability-and-dfr.md)
- [Ceramic cracking](./solder-joint-and-mechanical-reliability.md)
- [Bulk capacitors](./placement-and-floorplanning.md)
- [Thermal relief](./thermal-management.md)
- [Wave soldering](./reflow-and-wave-soldering.md)
- [Polarity marks](./footprints-mask-openings-and-silkscreen.md)

## Not Covered Here

The sources give little or nothing on:
- Decoupling by package type (QFP, QFN, BGA): IC datasheet and hardware design guide.
- Inrush, soft start and hot plug beyond DCP-09: hot-swap controller datasheet.
- Greatest capacitor-to-pin distance; voltage limit and spacing for vias between pads.

## Quick Review Checklist

- [ ] IC pins have ceramic capacitors; electrolytic and tantalum parts have a bulk or high-voltage role and marked polarity. (DCP-02)
- [ ] Capacitance at working voltage is listed; no Y5V part is used for decoupling. (DCP-03)
- [ ] Every rail capacitor is rated for at least twice its net's DC voltage; tantalum parts for twice the highest voltage with spikes, at 70°C ambient or less. (DCP-04)
- [ ] Capacitance is calculated from current step or target impedance, or follows the data sheet's set; otherwise each supply pin has at least 10 µF ceramic. (DCP-05, DCP-06, DCP-07)
- [ ] SMD capacitors at a pin have one value, or the mix has a reason from the table and checked peaks. (DCP-06, DCP-24)
- [ ] Each supply pin has its capacitor or specified set. Verified rail sizing replaces this default only for a BGA with many supply pins and a power plane. (DCP-07)
- [ ] On rails with an impedance target or large load steps, bulk capacitors cover the range between converter and ceramics; parallel ESR and calculated peak with the converter stay within any target impedance. (DCP-08)
- [ ] The source allows the estimated inrush current of each switched or plugged-in rail. (DCP-09)
- [ ] Minimize loops unless a comparable close plane pair near the IC side and short independent vias at both parts justify the exception. In either case, with power and ground planes require independent vias at both parts beyond 0.100 in (2.54 mm). Resolve endpoint-sensitive cases before passing. Bulk may sit farther away. (DCP-10)
- [ ] With power planes, high-frequency capacitors use the nearest plane pair of their rail and sit on the IC side; far-side parts had no usable spot there and are calculated with longer vias. (DCP-11, DCP-17)
- [ ] Surface copper between capacitor and IC (not plane connections, DCP-10) is short and wide on power and ground side, no segment longer than about three times its width. (DCP-12)
- [ ] No two capacitor, pin or signal pads depend on one shared ground via; vias under an IC body are tented, except in an exposed pad. (DCP-13)
- [ ] At low voltage use ranks 1–3 where they fit, side vias on 0603 and smaller, or approved via-in-pad (blind or filled and plated over). Rank 4 requires a soldering reason and shortest allowed trace. (DCP-14)
- [ ] Plane vias at or in solder pads or on traces failing THM-15 relief conditions have relief. Long-life biased pairs meet CAF-02 after allowances. Mitigation and matching test evidence are assessed separately. (DCP-14)
- [ ] At high voltage (default from 48 V maximum net voltage) use two side vias per pad and no vias or surface copper between pads. Check spacing on both nets at all voltages. (DCP-15)
- [ ] Full-loop L × dI/dt and, on hardware, measured dip at IC pins fit the available downward excursion. (DCP-21)
- [ ] With a power plane pair, the peak between capacitors and planes is calculated and clear of clock and harmonics. (DCP-23)
- [ ] Plot each targeted rail across the full band against its limit, with phase, converter, planes and actual returns. For 2.5 V DDR1 Vtt include both rails. (DCP-25)
- [ ] No capacitor of 470 pF or less serves only to lower rail impedance. (DCP-28)
- [ ] Use ceramic SMD pin decoupling per DCP-07 unless only leaded parts are possible. Then review the design and mix values per DCP-06. (DCP-30)
- [ ] No jumper, switch or bead between an IC pin and its capacitor. (DCP-31)
