# Reliability and Design for Reliability

## When to Read This

- You write or check requirements for environment, service life or failure risk.
- You choose voltage, current, power or temperature ratings of components.
- You prepare or review an FMEA.
- You plan qualification tests for boards or solder joints, or judge a test report.
- You need a first estimate of solder joint life, or board CTE and modulus for one.

Where to start:
- New product, before layout: REL-01, REL-02, REL-05, REL-08
- Parts list and schematic review: REL-12 to REL-15
- Large BGA, ceramic or leadless part: REL-23, REL-24, REL-26
- Judging a test report: REL-19, REL-30, REL-31, REL-34, REL-37

## Core Rules & Quantitative Guidelines

<!-- rule: REL-01 -->
### Environment and Tests Fixed Before Layout
- **Action**: Before layout, list every stress the product must survive from the end of the assembly line to the end of its life, with limits, and how each will be tested. Set the board rules from that list.
- **Limit / Target** (rule of thumb): A commonly specified range is about −20 to 85°C. Under the hood of a vehicle expect −55°C to well over 95°C and up to 100 percent humidity, changing within minutes. On-engine assemblies can reach 150 to 175°C.
- **Conditions**: Include transport, storage, handling and misuse. Include cycles on top of each other, for example daily outdoor changes plus heat from an engine.
- **Exceptions / Trade-offs**:
  - Use only stresses that matter for the product.
  - Combined thermal cycling, humidity, shock and vibration under the hood is the main reason for full potting there, see [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md).
- **How to Check**: Each row below is either filled in with minimum, maximum, duration or count and a test, or marked "not relevant" with a reason.

| Group | Stresses to decide on |
| :--- | :--- |
| Thermal | Minimum, maximum, ramp, dwell, number of cycles, power cycling |
| Climate | Humidity (condensing or not), corrosion, atmosphere, ingress protection, highest operating altitude or lowest air pressure (affects spacing, see [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md), and cooling, see [thermal-management.md](./thermal-management.md)) |
| Mechanical | Strain, shock, drop, random and harmonic vibration |
| Electrical | Supply voltage and current, EMI/EMC, ESD |
| Tests planned | Temperature, shock and vibration, EMI, HAST (highly accelerated stress test), others |

<!-- rule: REL-02 -->
### Use Environment by Product Category
- **Action**: Take temperature range, yearly cycles, service life and acceptable failure risk from the product's category as the starting target. Use the swing ΔT for cycle counts, not maximum minus minimum.
- **Limit / Target** (standard values, IPC worst-case categories, confirm against the current IPC standard): See the table. "+" means these cycles come in addition, in the same year.
- **Conditions**: ΔT is the largest swing of one cycle, without the heating by the part's own power; add that separately. Dwell is the time at the operating temperature. Failure risk is cumulative over the service life.
- **Exceptions / Trade-offs**:
  - The sources print several versions of this table. For military ground and ship, service is 5 or 10 years. For space, one version gives −40 to +85°C with ΔT 35°C and 5 to 20 years, the other −55 to +95°C, ΔT 3 to 100°C and 5 to 30 years. The table gives the wider range and the longer life as the default.
  - Military avionics has three sub-cases, 40, 60 and 80°C, read here as alternatives. Default: 80°C.
  - Some standards are old and not checked against today's use. They can overestimate or underestimate life by an unknown margin, so prefer REL-03.
- **How to Check**: The requirement names one category. Multiply cycles per year by years for each ΔT. Example: computers, 1460 × 5 = 7300 cycles of 20°C.

| Category | Range (°C) | ΔT (°C) / dwell (h) / cycles per year | Years | Failure risk |
| :--- | :--- | :--- | :--- | :--- |
| Consumer | 0 to +60 | 35 / 12 / 365 | 1 to 3 | 1% |
| Computers | +15 to +60 | 20 / 2 / 1460 | 5 | 0.1% |
| Telecom | −40 to +85 | 35 / 12 / 365 | 7 to 20 | 0.01% |
| Commercial aircraft | −55 to +95 | 20 / 12 / 365 | 20 | 0.001% |
| Industrial, car passenger compartment | −55 to +95 | 20 / 12 / 185 + 40 / 12 / 100 + 60 / 12 / 60 + 80 / 12 / 20 | 10 | 0.1% |
| Military ground and ship | −55 to +95 | 40 / 12 / 100 + 60 / 12 / 265 | 10 | 0.1% |
| Space, low earth orbit | −55 to +95 | 3 to 100 / 1 / 8760 | 5 to 30 | 0.001% |
| Space, geostationary orbit | −55 to +95 | 3 to 100 / 12 / 365 | 5 to 30 | 0.001% |
| Military avionics | −55 to +95 | 40, 60 or 80 / 2 / 365 + 20 / 1 / 365 | 10 | 0.01% |
| Automotive under hood | −55 to +125 | 60 / 1 / 1000 + 100 / 1 / 300 + 140 / 2 / 40 | 5 | 0.1% |

<!-- rule: REL-03 -->
### Measured Environment Instead of Table Values
- **Action**: Where a similar product exists, measure its environment with thermocouples, humidity sensors and accelerometers fitted in the product in the field. Use the category table only until that data is there.
- **Conditions**: Cover manufacturing, transport, storage and field use, over time and in different field conditions. Take both the average and a realistic worst case from the data.
- **How to Check**: Each number in the environment list has a source: measured (product, place, period) or category table. Temperatures were taken at the part or joint, not only in the room.

<!-- rule: REL-04 -->
### Shock and Shipping Loads
- **Action**: Set the shock requirement by end use and include drops, handling and transport. For many boards shipping or a drop is the worst exposure of their life.
- **Limit / Target** (typical values; the end user sets the real conditions): See the table.
- **Conditions**: Air cargo holds are typically pressurized to 8,000 to 10,000 ft (2,400 to 3,000 m), reached at about 1,000 ft/min (300 m/min), at 49 to 79°F (9 to 26°C). Condensation and vibration can occur together.
- **Exceptions / Trade-offs**:
  - For network and server products one source gives both 100 to 400 G and about 500 G. Default until the end user decides: 500 G.
  - Shipping loads can be left to the packaging, if the packaging is then tested.
  - A shock indicator in the product, changing color above a set level, helps to explain failures after shipping.
- **How to Check**: The requirement states peak G, pulse duration and who absorbs shipping loads, product or packaging. Placement and support against shock: [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md).

| Product | Peak acceleration (G) | Pulse (ms) |
| :--- | :--- | :--- |
| Handheld | 1500 to 2900 | 0.3 to 0.5 |
| Network, server | 100 to 400, elsewhere about 500 | 1.2 to 2 |

<!-- rule: REL-05 -->
### Reliability Goal in Three Parts
- **Action**: Write the goal as use conditions, design life and acceptable cumulative failures at the end of that life. Agree it with the supply chain, and check the design against it before the first assembly.
- **Limit / Target** (examples from the sources, not requirements): See the table. 1 FIT = 1 failure in 10⁹ device hours.
- **Conditions**: Joints should outlast components and system. Use warranty or customer expectation for design life. Default to the longer life if REL-02 differs.
- **Exceptions / Trade-offs**: Design for fabrication, assembly and test gives a well-made product, not one that survives its environment.
- **How to Check**: Quantify all three. "High reliability" or "Class 3" alone fails (REL-33). For zero failures specify a demonstration plan (REL-31, REL-34).

| Product | Design life | Acceptable failures |
| :--- | :--- | :--- |
| Laptop or desktop computer | 3 to 5 years | - |
| Automobile | 10 years or 100,000 miles (160,000 km) | - |
| Telecommunication network | 15 to 20 years | under 0.01 percent |
| Some aerospace, medical, solar panel uses | 40 years | none |

<!-- rule: REL-06 -->
### Failure Modes and the Stress That Drives Them
- **Action**: For each environment in REL-01, list the failure modes it accelerates, and assign each one a design rule and a test.
- **Conditions**: Solder joints are the most common failure site of an assembly, above all under shock or vibration.
- **How to Check**: Every stress in the requirement appears in the table with at least one failure mode, one design measure and one test.

| Failure mode | Driven by | Design rules |
| :--- | :--- | :--- |
| Fatigue of solder joints | Thermal cycling, thermal shock | REL-23 to REL-26 |
| Fatigue of plated holes and microvias | Thermal cycling, thermal shock | [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md) |
| Broken joints from high stress | Vibration, drop and other high-G shock | [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md) |
| Opens or shorts by corrosion | Voltage, humidity, temperature | [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md) |
| Wear-out of active devices | Voltage, current, temperature | REL-12 to REL-15 |

<!-- rule: REL-07 -->
### MTBF Only for the Steady Phase of Life
- **Action**: Use a constant failure rate or MTBF only for random failures between early life and wear-out. Do not use it for solder joints, plated holes or microvias, whose wear-out can cover most of the product life. For those use REL-29 to REL-31.
- **Limit / Target** (physical limit): r = (N_t / N_0) / Δt, R(t) = e^(−r × t), MTBF = 1 / r. N_t is the number of failures in the interval Δt, N_0 the number of samples at its start, r the failure rate, R(t) the fraction still working at time t.
- **Conditions**: Count time in the unit that fits the failure: hours, on/off cycles, thermal cycles or vibration cycles.
- **Exceptions / Trade-offs**: Early failures come from manufacturing defects. Burn-in can remove those units before shipment.
- **How to Check**: Search the reliability report for MTBF and FIT figures. None of them stands for solder joints or holes, and each states its time unit.

<!-- rule: REL-08 -->
### Design FMEA: When, Who, With What
- **Action**: Start the failure modes and effects analysis (FMEA) with the first design information, update it as the design changes, and finish it before the design freeze. Analyze each design alternative separately and choose by the result.
- **Conditions**:
  - Team: hardware, software, systems, customer service and manufacturing.
  - Inputs: schematics and block diagrams of every level, part lists and component specifications, functional specifications, manufacturing processes, stress analysis and derating (REL-12), reliability predictions, test results, safety and regulatory needs.
  - Draw a functional block diagram and a reliability block diagram (series or redundant strings) first.
- **Exceptions / Trade-offs**:
  - Use real component failure modes, such as "resistor open", at the lowest level. Use functional failures, such as "no feedback", where the design detail does not exist yet.
  - Keep one viewpoint through the whole analysis, and put the customer's first. Others are safety, detectability, repair cost and availability.
  - With redundancy, evaluate each failure twice: redundant part working and not working.
- **How to Check**: The FMEA has a date before the design freeze, covers all operating modes, records symptom and cause in separate columns, and has two entries for each redundant block.

<!-- rule: REL-09 -->
### FMEA Procedure
- **Action**: Use one form. Repeat on the worst mode before advancing.
- **Limit / Target** (rule of thumb): Target elimination of at least the top 50% by initial RPN. Round up by default.
- **Conditions**: Record assembly, block, mode, cause, system effect, F, C, D, RPN and action. Rescore surviving modes after each action (REL-10).
- **How to Check**: Check each block against the prompts. Close an action on evidence of elimination or demonstrated risk reduction with a new score. Track remaining risks separately. Count only eliminations toward the target and report any shortfall.

1. Define the functions and operating modes of the system, most important first.
2. Draw the two block diagrams and state what each block needs to work.
3. List the potential failure modes of each block, using the prompts below.
4. Find all causes, down to the component where possible, and all effects on the higher assemblies.
5. Assign F, C and D, multiply them, and sort by RPN.
6. Decide actions, update the design, and summarize by falling RPN.

| Prompt group | Look for |
| :--- | :--- |
| Environment | Sealing, temperature, humidity, shock, vibration, radiation, transients, ESD |
| Electrical | Input and output sensitivity, timing, analog and digital separation, duty cycle, load, feedback stability, noise, overshoot, power, cooling, ratings, derating, tolerances |
| Parts | Complexity, technology, package, history (new or proven), pins, material, failure rate, burn-in, wear and limited life, interchangeability, vendors |
| Test and protection | Test points, diagnostics, identification and repeatability, protection methods, error correction, software functions, fault tolerance, fail-safe or foolproof design, adjustments, redundancy |
| Use and support | Ergonomics, service, documentation, regulatory agencies |

<!-- rule: REL-10 -->
### Risk Priority Number Scales
- **Action**: Score each failure mode from 1 to 5 for frequency F, criticality C and detection D, and rank by RPN = F × C × D. A high D means the defect is likely to be shipped unnoticed.
- **Limit / Target** (rule of thumb): See table. Maximum RPN 125. Designate nonregulated parts with C ≥ 4 and F > 1 as control items.
- **Conditions**: Sigma measures standard deviations from mean to specification limit. Default for controlled processes: use F5 first if failure is almost certain, otherwise the bands below. The source overlaps at 2.5 (F3 and F4) and leaves gaps. Its 99.38% at 2.5 and 99.87% at 3 are one-sided normal values, not whole-band yields. For overlapping D descriptions default to the highest applicable D.
- **Exceptions / Trade-offs**: Detection can dominate. An RF trimmer drift scored 2 × 3 × 5 = 30, highest RPN, prompting epoxy sealing. A stopped oscillator scored 2 × 4 × 1 = 8. Review every C5 separately (REL-11).
- **How to Check**: Recalculate scores and compare qualifying modes with the control list.

| Score | Frequency F | Criticality C | Detection D |
| :--- | :--- | :--- | :--- |
| 1 | Remote: ≥ 4 sigma | Minor: no noticeable effect | Obvious, found by later factory tests |
| 2 | Low: ≥ 3 to < 4 sigma | Low: slight annoyance | Visible, or 100% automatic check |
| 3 | Moderate: > 2.5 to < 3 sigma | Moderate: some dissatisfaction, degraded performance | Found by automatic inspection or functional check |
| 4 | High: ≤ 2.5 sigma, frequent failures | High: subsystem or system does not work | Subtle defect |
| 5 | Very high: failure almost certain | Very high: possible safety problem or breach of federal regulations | Not found before shipping, check impossible or defect latent |

<!-- rule: REL-11 -->
### Acting on the FMEA
- **Action**: Turn the ranked failure modes into design features: fail-safe behavior, test points, built-in tests, monitored voltages and troubleshooting steps. Look for minor failures that cause serious secondary damage.
- **Conditions**:
  - Add a fault tree analysis (top down, one tree per system failure) for the most serious failures, such as safety or permanent damage. It works best once the system is well defined.
  - Tell production about every assembly concern you know of. A process FMEA uses the same scales and the same 50 percent target, on process steps, from the launch stage on.
- **Exceptions / Trade-offs**: If the product must predict its own failure, start from the FMEA too. Options are expendable devices such as fuses, stress and damage models, and monitoring of parameters that shift before failure.
- **How to Check**: Each open mode in the upper half of the RPN list names a feature on the schematic or board, a test, or a process step. Each mode with C 5 has a fault tree or a written reason why not.

<!-- rule: REL-12 -->
### Derating of Passive Parts
- **Action**: Keep worst-case stress including transients and tolerance within the table limits.
- **Limit / Target** (project target, NASA values as given in MIL-STD-975, confirm against its current status): See the table.
- **Conditions**: Conservative spacecraft targets. Read percentages as usable shares of ratings following the resistor and inductor guidance. For inductor temperature request the derating specification. Without a defined quantity (temperature or rise) and scale, leave 60% unverified.
- **Exceptions / Trade-offs**:
  - For non-spacecraft products record each exceedance and its reason. Allow no tantalum exceptions (REL-13).
  - Separate from NASA, supply capacitors need twice the DC rail voltage per [decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md). Class II ceramics lose capacitance with voltage.
  - Connector current is in [connectors-press-fit-and-hardware.md](./connectors-press-fit-and-hardware.md), ferrite beads in [power-integrity-and-pdn.md](./power-integrity-and-pdn.md), fuses in [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md).
- **How to Check**: Tabulate peak stress, rating, actual and allowed ratios and maximum ambient per part. A 12 V off-rail ceramic with 15 V spikes needs 15 / 0.6 = 25 V.

| Part | Quantity | Use at most | Maximum ambient |
| :--- | :--- | :--- | :--- |
| Ceramic, plastic film capacitor | Voltage | 60%; on supply rails also 50% at the DC rail voltage | Ceramic 110°C, film 85°C |
| Tantalum capacitor (REL-13) | Voltage | 50% | 70°C |
| Resistor | Power | 60% | not given |
| Inductor | Voltage | 50% | not given |
| Inductor | Rated temperature | 60% (basis unspecified) | not given |

<!-- rule: REL-13 -->
### Tantalum Capacitors at Half Their Voltage
- **Action**: Run tantalum capacitors at no more than half of their rated voltage, transients included, and at no more than 70°C ambient. Use tantalum with caution, and then a polymer or other organic type, not manganese dioxide. Where tantalum fits at all (low-voltage bulk), and which types can replace it: [decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md).
- **Limit / Target** (standard value, NASA; a second source gives the same half): Rated voltage at least 2 × the highest voltage. 5 V needs 10 V, 10 V needs 20 V.
- **Conditions**: A tantalum oxide part can fail as a dead short, catch fire and burn itself off the board. Organic types have a self-healing failure mechanism.
- **Exceptions / Trade-offs**:
  - One source illustrates the 50 percent with a 15 V part for 10 V. That is only 50 percent above the need and uses 67 percent of the rating. Do not follow it.
  - The same source says polymer tantalum may be derated less, by about 20 percent. Polymer parts still fail on overvoltage but do not explode. Default: half for these too.
  - Where a shorted capacitor would damage the rest of the circuit, consider a fused tantalum that fails open, and allow for its higher ESR.
- **How to Check**: List every tantalum part with net, highest voltage including turn-on and spikes, rating and ambient. The ratio is 0.5 or less. Check polarity too: [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md).

<!-- rule: REL-14 -->
### Derating of Integrated Circuits
- **Action**: Keep microcontrollers and other ICs below their maximum ratings by the shares in the table, junction temperature and power included.
- **Limit / Target** (project target, NASA values): See the table.
- **Conditions**: Conservative guidelines for spacecraft. The sources do not say how a percentage applies to a temperature. Taken on the Celsius scale, 80 percent of 125°C is 100°C.
- **Exceptions / Trade-offs**: For other products treat a value above the target as a decision to record, not as an error. Never exceed the datasheet maximum.
- **How to Check**: One row per IC with worst-case supply voltage, power, junction temperature, output current and clock against the derated values. Take the junction temperature from a board model: [thermal-management.md](./thermal-management.md).

| Quantity, share of the maximum | Digital IC | Linear IC |
| :--- | :--- | :--- |
| Supply or input voltage | 90% | 80% |
| Power dissipation | 80% | 75% |
| Junction temperature | 80% | 75% |
| Output current | 80% | 80% |
| Clock frequency | 80% | 80% |

<!-- rule: REL-15 -->
### Derating of MOSFETs
- **Action**: Derate each MOSFET. Check both terminal pairs separately.
- **Limit / Target** (project target, NASA values, share of the maximum): Power 60%, current 75%, source-to-drain voltage 75%, gate-to-source voltage 60%, junction temperature 80%.
- **Conditions**: The additional “voltage 75%” names no terminals. Count it once with source-to-drain by default. Include spikes, check datasheet polarity and use hot-junction on-resistance. See REL-14 for temperature scale and records.
- **How to Check**: Per device, 24 V across drain and source peaking at 40 V needs the next rating above 40 / 0.75 ≈ 53.3 V. Gate drive 12 V needs 20 V. Loss and runaway: [thermal-management.md](./thermal-management.md).

<!-- rule: REL-16 -->
### Board Qualification on Boards Like the Product
- **Action**: Qualify laminate and construction on finished multilayer boards with the layer count, thickness, hole size and hole pitch of the product. Run them several times through the real reflow profile, then inspect and cross-section them.
- **Limit / Target** (rule of thumb): Precondition with the number of soldering cycles expected in assembly plus rework. Default: three cycles per replaced part (removal, site cleaning, new part). HASL on the product is one more solder shock (FIN-39 in [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md)): give the test boards HASL too, or as a default add one cycle.
- **Conditions**: Inspect after different numbers of cycles, as made and also after humidity conditioning. Look for blisters on the surface, and in cross-sections of dense and sparse hole areas for delamination, cracks, voids and hole wall separation. If thermal cycling life tests follow, the OEM usually sets their temperature range and required number of cycles to failure.
- **Exceptions / Trade-offs**:
  - A test board much harder than the product leads to an overspecified, expensive laminate. Define qualification levels if products differ widely.
  - One passage counts only two cycles per rework, without site cleaning. Three is safer.
  - Laminate data and a clean surface prove nothing about damage inside. Laminate choice: [laminate-selection.md](./laminate-selection.md).
- **How to Check**: Compare test board and product in the four properties above. If the product gets HASL, it is on the test board or in the cycle count. The report states profile, number of cycles and cross-section results of both hole areas, and separates qualification tests from tests on every lot, see [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md).

<!-- rule: REL-17 -->
### Reflow Cycling Plus Solder Float
- **Action**: For lead-free qualification of a multilayer board use both tests, not one: repeated reflow and repeated solder float.
- **Limit / Target** (rule of thumb): 6 reflow cycles at 260°C and 6 solder float cycles (thermal stress) at 288°C. Default: more reflow cycles if the count of REL-16 is higher.
- **Conditions**: The solder float was the more severe test in most cases, but hole wall separation showed up much more often after reflow, probably because of the longer time at temperature.
- **Exceptions / Trade-offs**: For a complex board, for example 20 layers, 0.115 in (2.92 mm) thick, aspect ratio 11.5:1, six solder floats are very demanding. Solder float is quick, runs at the fab, and also serves as a first-article or production check. Life tests for holes are in [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md).
- **How to Check**: The plan lists both tests with temperature and count, each followed by cross-sections.

<!-- rule: REL-18 -->
### Building an Accelerated Test
- **Action**: Build an accelerated test around the failure mode you expect, in the seven steps below. Accept its result only if the failures found are the ones predicted.
- **Conditions**: For new technology run a second, milder test in parallel for comparison.
- **Exceptions / Trade-offs**: If other failures appear, the test was too severe, the main mode was misjudged, or there are several modes to treat separately.
- **How to Check**: The test plan has an entry for each step, and the report shows failure analysis pictures of the expected mode.

1. State the service environment and the failure rate allowed over the service life.
2. Translate it into what the board sees: own power, cooling, shock absorption, resonance.
3. Name the likely failure modes.
4. Choose an acceleration model for each mode before the test.
5. Set conditions, time and a sample size large enough to decide whether the goal is met.
6. Analyze the failures.
7. Fit a life distribution (REL-31) and convert its time axis to service life.

<!-- rule: REL-19 -->
### Test Boards for Solder Joint Qualification
- **Action**: Match product layer count and pad construction (including open or filled vias) at every thickness. Include product thickness by default. Daisy-chain internal bumps or wire bonds too.
- **Limit / Target** (standard value, IPC-9701, confirm the current revision): Test at least two distinct thicknesses for range data or products thicker than usual test boards.
- **Conditions**: Thickness and layer count affect stiffness and joint life. Published tests often use thinner, cheaper boards. Open microvias can shorten lead-free BGA joint life (VFP-30 in [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md)).
- **Exceptions / Trade-offs**:
  - Restraining board shrinkage after reflow can crack dies or delaminate qualified packages, especially with lead-free solder.
  - Earlier intermetallic failure masks solder fatigue. Use a finish avoiding that failure and also test the product finish if different (FIN-10 in [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md)).
- **How to Check**: Compare stackups, pad details, finishes and chain schematic. If product thickness is absent, request evidence that results at two or more distinct thicknesses apply to the product. Otherwise leave that extrapolation unverified.

<!-- rule: REL-20 -->
### Thermal Cycle for Solder Joint Tests
- **Action**: Specify and compare solder joint cycling with maximum and minimum temperature, ramp rate and dwell. Use an IPC-9701 condition unless the product needs another one.
- **Limit / Target** (standard values, confirm against the current IPC-9701): See the table.
- **Conditions**: Keep the hot end below the board's Tg, or the result is hard or impossible to interpret. TC4 therefore needs a board with Tg above 125°C. Use a single-chamber oven; dual-chamber ovens do not control the profile during the transfer.
- **Exceptions / Trade-offs**: IPC-9701 defines five conditions, only two of which the sources quote. The older guideline IPC-SM-785 is still valid. Tests for holes and microvias have their own temperatures, partly above Tg on purpose: [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md). Standards for drop, bend and vibration tests: [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md).
- **How to Check**: The report gives all four profile values and the failure distribution. The hot end is below the Tg of the board tested.

| Item | Value |
| :--- | :--- |
| Reference condition TC1 | 0 to 100°C |
| Severe military condition TC4 | −55 to 125°C |
| Typical ramp, both directions | 10°C/min |
| Typical dwell at each end | 10 min (lead-free: REL-21) |
| Another profile in use | −40 to 100°C, one cycle per 60 min |
| Number of cycles | 200 minimum to 6000 reference |

<!-- rule: REL-21 -->
### Dwell Time and Schedule for Lead-Free Cycling
- **Action**: Use a 10 min dwell for lead-free joint cycling as the default. Go to 30 min or more only if the customer, the standard called out, or a model calibration needs it. Never compare cycle counts taken at different dwells without correction.
- **Limit / Target** (standard value, IPC-9701A, confirm the current revision): 10 min, and 30 min or more where possible. Plan 3 to 6 months or more for a test. Dwells of 30 or 60 min make it about 1.5 to 2.5 times longer. For tin-lead one source gives about 15 min.
- **Conditions**: Most damage is done in the hot dwell, so a longer one gives fewer cycles to failure. Creep is fastest at its start, so short dwells do more damage per hour of test. Life also depends on ramp rate, most for ceramic BGAs.
- **Exceptions / Trade-offs**: The sources disagree. The standard offers 30 min or more because lead-free solder creeps slowly. An industry group and later measurements found the same failure modes and well correlated results with 10 min, which decides the default.
- **How to Check**: Read the dwell in both reports before comparing them. For a rough correction, life is proportional to dwell^−0.22 (SAC305) or dwell^−0.18 (SAC105): three times the dwell leaves about 79 or 82 percent of the cycles. The exponents are fitted only to the test below. For another package, cycle or dwell range they are just an indication: in some studies a longer dwell cost little life.

Measured example, 680-ball plastic BGA, 0 to 100°C, equal hot and cold dwell, read from charts:

| Dwell | SAC305: cycles / months to 63.2% failed | SAC105: cycles / months to 63.2% failed |
| :--- | :--- | :--- |
| 10 min | 7600 / 7 | 4800 / 4.5 |
| 30 min | 5800 / 10.5 | 4200 / 7.5 |
| 60 min | 5150 / 16.5 | 3450 / 11 |

<!-- rule: REL-22 -->
### Heat Sink Load Tests
- **Action**: Test joints under a heat sink in two ways: temperature cycling against samples without the load, and a long static dwell at high temperature under load.
- **Conditions**: Cyclic load causes fatigue opens. Static compression slowly flattens the solder until balls bridge. Cycling accelerates only the first.
- **Exceptions / Trade-offs**: The heat sink cools the package in the chamber and makes the result look too good. Shield the fins or adjust the chamber so that the joints reach the same temperatures as the control samples. Pressure-indicating film gives only a first estimate of the load.
- **How to Check**: The report shows joint temperatures of loaded and control samples side by side, and results of both tests. The load stays within the limit given by the package maker. Attachments that help to keep to it: [thermal-management.md](./thermal-management.md).

<!-- rule: REL-23 -->
### Shear Strain Check of the Corner Joint
- **Action**: Early in placement, calculate the cyclic shear strain of the outermost joint of each large, ceramic or leadless part. Investigate further at about 1 percent and above.
- **Limit / Target** (physical limit for the formula, rule of thumb for 1 percent): Δγ = L × |α_B − α_C| × ΔT / h_S. To a first approximation cycles to failure ∝ 1 / Δγ^m with m of about 1 to 2, so half the strain gives about 2 to 4 times the life.
- **Conditions**: L is the distance from the package center to its farthest joint, h_S the joint height between the pads (same unit as L), α_B and α_C the in-plane CTE of board and component side, ΔT the temperature swing. The formula assumes stiff parts or full stress relaxation, so it gives the maximum. It holds for any solder alloy.
- **Exceptions / Trade-offs**: 1 percent is high for long-term use but not a threshold. A joint with a large enough pad area may live with it. Mismatch alone does not decide the life (REL-25).
- **How to Check**: Calculation. Example: 20 × 20 ceramic BGA, 1 mm pitch, L = 14.1 mm (10 pitches each way, slightly more than the exact 9.5), joint height 20 mil (0.508 mm), 18 against 6 ppm/°C, ΔT 30°C: 14.1 × 12 × 10⁻⁶ × 30 / 0.508 = 0.010, or 1 percent. With a board of 12 or 22 ppm/°C it would be 0.5 or 1.3 percent, so use the CTE of the real board (REL-26).

<!-- rule: REL-24 -->
### Reducing Thermal Strain in Joints
- **Action**: To lengthen joint life under thermal or power cycling, work on these four: smaller temperature swing, smaller package or die, smaller CTE mismatch, taller joint. For lead-free joints lower the maximum and the average temperature as well.
- **Limit / Target** (measured example): The same ceramic BGA lasted 2.9 to 3.6 times as many cycles at 20 to 80°C as at 0 to 100°C. The formula of REL-27 predicts 3.2.
- **Conditions**: Failure rate rises roughly with the square of the swing. Every small change counts, on/off cycles and load changes alike, because the strain adds up until a crack opens the joint. The cooling must keep its performance over the years, or the swing grows.
- **How to Check**: Compare hot and cold temperature of the part between idle and full load, not only the maximum. Which layout and package choices help is in [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md).

<!-- rule: REL-25 -->
### Assembly Stiffness and Strain Energy
- **Action**: Compare design options by the strain energy per cycle in the critical joint, and choose the lowest. If the joint area differs between options, choose the highest A / ΔW. This works even for an alloy without a life model.
- **Limit / Target** (physical limit): N_f / A = C / ΔW, with ΔW_max = κ × g_0² × ΔT², κ = K × h_S / A, g_0 = L × |α_B − α_C| / h_S. For a leadless part on one side of the board 1/K = 1/K_1 + 1/K_2 + 1/K_3, with the terms in the table.
- **Conditions**: The first relation was found to hold for tin-lead and SAC387/396. ΔW_max assumes complete stress relaxation.
- **Exceptions / Trade-offs**:
  - A softer assembly (lower K) gives longer joint life under thermal cycling. The opposite can hold under mechanical load, see [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md).
  - For leaded packages K is the bending stiffness of the lead in the diagonal direction of the package. Parts mirrored on both sides need another formula.
  - For packages with a substrate, die attach and mold cap, thickness, CTE and moduli of each layer matter too, as do pad and terminal finish. For tin-silver-copper joints, thermal cycling data showed no clear effect of the board finish: FIN-38 in [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md).
- **How to Check**: Calculate κ × g_0² × ΔT² for each option with the same units. The input list is complete: board and component CTE (board in x and y), tension and flexure moduli and Poisson's ratios, thicknesses, joint height and area, pitch, L.

| Term | Meaning | Formula |
| :--- | :--- | :--- |
| K_1 | Component stretching | E_Ct × h_C × P / (L × (1 − ν_C)) |
| K_2 | Board stretching | 2 × E_Bt × h_B × P / (L × (1 − ν_B²)) |
| K_3 | Assembly bending | (D_C + D_B) × P / (L × H²), H = h_C/2 + h_S + h_B/2 |
| D_C | Component flexure | E_Cf × h_C³ / (12 × (1 − ν_C)) |
| D_B | Board flexure | E_Bf × h_B³ / (6 × (1 − ν_B²)) |

N_f cycles to failure; A joint crack area, usually the pad area on the component side; C fatigue constant of the solder; ΔW strain energy density per cycle; κ stiffness parameter; K assembly stiffness; g_0 shear strain per degree; h thickness (S joint height); E_t and E_f Young's modulus in tension and flexure; ν Poisson's ratio; P pitch; L, α and ΔT as in REL-23; index C component, B board.

<!-- rule: REL-26 -->
### CTE and Modulus of the Real Board
- **Action**: For joint life calculations use in-plane CTE and Young's modulus of the actual board construction, measured or modeled. Do not use laminate data sheets, prepreg data or handbook values.
- **Limit / Target** (measured examples): FR-4 boards ranged from 12 to 22 ppm/°C in-plane, in one survey up to about 25, and from 10 to 30 GPa. Under a large BGA the CTE can be 1 to 2 ppm/°C higher than in a bare area.
- **Conditions**: Glass style, resin content, stackup, copper on each layer, solder mask, and filled or open vias all change the value. Measure at room temperature as a minimum.
- **Exceptions / Trade-offs**: For a quick estimate of a rigid multilayer board of glass and epoxy, use the rule of mixtures: E_B = Σ(E_i × h_i) / h_B and CTE_B = Σ(E_i × α_i × h_i) / (E_B × h_B), with modulus E_i, CTE α_i and thickness h_i of each layer i and board thickness h_B. It needs a symmetrical stackup without soft layers. Take a finer laminate model for a refined prediction.
- **How to Check**: The calculation names the source of both values: coupon or stackup model. For a large BGA the coupon has the same pads, vias and planes as the component area. Measurements call out the methods below.

| Property | Technique | Standard (confirm revision) |
| :--- | :--- | :--- |
| In-plane CTE | Strain gauges, thermomechanical analysis, laser moiré interferometry | IPC-TM-650 2.4.41 |
| Modulus | Dynamic mechanical analysis, tensile or bend specimen | ASTM D3039 (tensile), D790 (flexural), D6272 (four-point bend) |
| Tg | not given | IPC-TM-650 2.4.24 |

<!-- rule: REL-27 -->
### Acceleration Factor for Tin-Lead Joints
- **Action**: For tin-lead joints convert laboratory cycles to field cycles with the factor below: field cycles to failure = AF × laboratory cycles to failure.
- **Limit / Target** (physical limit, fitted to tin-lead data): AF = (ΔT_L / ΔT_F)^1.9 × (f_F / f_L)^(1/3) × exp[1414 × (1/T_F − 1/T_L)].
- **Conditions**: ΔT is maximum minus minimum temperature of the cycle, T the maximum temperature in kelvin, f the cycle frequency; index L is laboratory, F field. The form holds only if package, geometry and materials are the same in laboratory and field. If they differ, use the ratio of plastic strains per cycle, ε_L / ε_F, instead of ΔT_L / ΔT_F. The frequency and temperature terms are there because solder creeps when it runs above half its melting temperature (absolute scale).
- **Exceptions / Trade-offs**:
  - f comes from the duration of one cycle, not from how often it happens. A 30 min power cycle once per month is 2 cycles/h.
  - The formula is too pessimistic, on the safe side, where the field swing is much smaller than the laboratory swing.
  - For lead-free joints see REL-28.
- **How to Check**: Recalculate. Example: laboratory 0 to 100°C at 1 cycle/h, field 25 to 65°C for 30 min: (100/40)^1.9 × 2^(1/3) × exp[1414 × (1/338 − 1/373)] = 10.6. AF above 1 means the field cycle is milder.

<!-- rule: REL-28 -->
### Lead-Free Joints Have No Accepted Transform
- **Action**: Treat every field life calculated for lead-free joints as a first-order estimate. Do not apply the tin-lead factor (REL-27) or tin-lead field experience as if proven. Base a decision on test data of the same package, alloy and similar conditions.
- **Limit / Target** (trends): Life falls with a larger swing, a longer hot dwell (in some studies only a little), and a higher maximum and average temperature. It also depends on the ramp rate, most for packages with a large CTE mismatch such as ceramic BGAs.
- **Conditions**: One proposed lead-free transform, with hot dwell time in place of frequency, was fitted to selected packages. It predicts well from 0 to 100°C, less accurately outside. Its printed formula contradicts the source's text on dwell, so it is left out.
- **Exceptions / Trade-offs**: Use a published transform only from its original paper, within the range given there. The appendix of IPC-9701A lists prediction studies. Not in the models: tin grains make strength vary from ball to ball, and lead-free solder tends to lose ductility with age, while tin-lead gains it.
- **How to Check**: The report names the transform, its paper and the packages it was fitted to. Recalculate with a longer field dwell alone: the predicted cycles to failure must fall.

<!-- rule: REL-29 -->
### Adding Power Cycles and Minicycles
- **Action**: Count the small temperature changes during use (minicycles) as well as full power cycles, and add the damage of all kinds of cycle.
- **Limit / Target** (physical limit): Failure is expected when Σ(N_ai / N_oi) = 1. N_ai is the number of cycles of kind i that occur, N_oi the number to failure if only that kind occurred. With K minicycles per power cycle: N_p = 1 / (1/N_po + K/N_mo). N_p is power cycles to failure, N_po and N_mo the life with only power cycles or only minicycles.
- **Conditions**: Include transport and storage cycles as kinds of their own. Take each N_oi from the transform (REL-27, REL-28).
- **Exceptions / Trade-offs**: A server switched off once a month may still change temperature several times a day. In the example of REL-30 the minicycles do about 97 percent of the damage. Plated holes use the same sum with another constant: [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md).
- **How to Check**: The life calculation has one row per kind of cycle with swing, duration, number per year and share of damage. A calculation with power cycles alone fails.

<!-- rule: REL-30 -->
### Field Life of a Package From Test Data
- **Action**: Get IPC-9701 cycling data from the package supplier and convert it to the product's use in the steps below. Transform directly only if the tested package is identical. If it is only similar, correct for the differences first by finite element analysis (FEA).
- **Limit / Target** (rule of thumb): Divide the calculated life by a safety factor of 2.
- **Conditions**: Needed from the supplier: maximum and minimum temperature, cycle frequency, dwell, ramp, failure distribution, board thickness and layer count, and whether the board pads had vias, open or filled. Do not use data from plain pads unchanged for open microvias in the pads: VFP-30 in [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md). FEA covers only small differences in geometry or use. For lead-free joints the result is a first-order estimate only (REL-28).
- **Exceptions / Trade-offs**: The example uses tin-lead constants and starts from median N_50. For a positive allowed failure fraction convert to that fraction first (REL-31), then divide by 2 by default. For zero failures use the separate demonstration plan in REL-05.
- **How to Check**: Recalculate the table. Verify matching pad and via construction or documented correction. Compare the final life at the allowed failure fraction with REL-05 using REL-31, including any strict inequality.

1. Calculate AF from the laboratory cycle to each kind of field cycle.
2. Multiply the laboratory life by each AF.
3. Combine the kinds of cycle (REL-29).
4. For a positive allowed failure fraction convert to that fraction (REL-31), then to years.
5. Divide by the safety factor.

Example, laboratory 0 to 100°C, 1 cycle/h, N_50 = 3575:

| Item | Power cycle | Minicycle |
| :--- | :--- | :--- |
| Range | 25 to 65°C | 65 to 80°C |
| How often | once per 30 days | 4 per day, so K = 120 |
| Duration, f in the formula | 30 min, 2 cycles/h | 60 min, 1 cycle/h |
| AF | 10.6 | 45.6 |
| Life if alone (cycles) | 37,895 | 163,020 |

Together 1311 power cycles or 108 years to 50 percent failed. With a Weibull slope of 2 to 4 that is only 1.3 to 12 years to 0.01 percent failed, and half of that after the safety factor.

<!-- rule: REL-31 -->
### From Median Life to an Allowed Failure Fraction
- **Action**: For a two-parameter Weibull fit use median or characteristic life and fitted slope. A mean alone leaves life unverified. Request the fit.
- **Limit / Target** (physical limit; slope: typical values): t_x = t_50 × [ln(1 − x/100) / ln 0.5]^(1/β). For 0 < x < 100, t_x is time to x percent failed. Weibull slope β is typically 2 to 4 for joints.
- **Conditions**: From characteristic life (63.2% failed), median t_50 = t_63.2 × 0.693^(1/β). Weibull suits joint and hole fatigue. Log-normal often fits electrochemical failures and wear-out.
- **Exceptions / Trade-offs**: Select by regression. Two parameters generally give more conservative results than three (time shift). Small fractions are extrapolations. Zero failures cannot be demonstrated by entering x = 0. Check agreed samples, duration and observed failures separately (REL-34). Leave population life at zero failures unverified.
- **How to Check**: Calculate or multiply median by table factor. Apply REL-30 where relevant and compare with the agreed REL-05 life and failure limit. For a strict upper bound on failures, the corresponding time must exceed design life.

| Allowed failures | β = 2 | β = 3 | β = 4 |
| :--- | :--- | :--- | :--- |
| 1% | 0.12 | 0.24 | 0.35 |
| 0.1% | 0.038 | 0.11 | 0.19 |
| 0.01% | 0.012 | 0.052 | 0.11 |

<!-- rule: REL-32 -->
### Finite Element Analysis for Joint Life
- **Action**: Use FEA to rank packages, board materials and layouts, not to replace thermal cycling of the real package. Run several life models, and calibrate them on test data before predicting an untested package.
- **Conditions**:
  - Use the solder material model from which the constants of the life model were derived.
  - Use three-dimensional models for stress. Two-dimensional models only allow qualitative comparison, and strip models miss the higher stress at package corners.
  - Compare the calculated warpage with a measurement, for example shadow moiré.
  - In vibration, add vibration strain to thermal strain.
- **Exceptions / Trade-offs**:
  - The common Anand creep model can predict laboratory life well but may be wrong for field use, because it mainly covers steady creep and not the first phase. Published constants for one alloy (95.5Sn3.8Ag0.7Cu) differ enormously: the rate constant A is 500, 9450.6 or 8.75 million per second.
  - Base package life on the most stressed joint, then account for the others, equally or weighted by their displacement: any single critical open can fail the part. In high-tin lead-free solder the first failure need not be at the most stressed joint, because of the tin grains. Monitor all joints, not only the corners.
- **How to Check**: The report names material model, life model, its test basis (table) and the calibration data. A life figure without calibration is accepted only as a ranking.

| Lead-free life model, N_f cycles to failure | Constants | Fitted to |
| :--- | :--- | :--- |
| N_f = C1 × ε^C2, ε = average equivalent creep strain per cycle | 4.5; −1.295 | Flip-chip bumps, wire-bonded plastic BGAs |
| Same | 0.0468; −1 | Several BGA packages, double power law creep |
| N_f = C1 × W^C2, W = average viscoplastic strain energy density per cycle | C2 = −1.02 or −1 | Same two test groups |
| 1/N_f = 1/N_plastic + 1/N_creep | Units for plastic and creep work densities unspecified | Solder samples on copper, one-dimensional model |

The table omits the energy model’s C1 values and the combined model’s coefficients because the source gives no work-density units. Obtain constants with units and calibrate against representative tests before predicting life.

## Common Pitfalls, Myths & Trade-offs

<!-- rule: REL-33 -->
### Myth: Class 3 Workmanship Means Long Life
- **Action**: Do not accept IPC Class 3 or J-STD-001 compliance as proof of field reliability. Do the design work of this file as well, and ask for tighter workmanship where the application needs it.
- **Conditions**: Workmanship classes describe soldering quality and are not based on reliability test data. Products that met the strictest class have failed in the field.
- **How to Check**: The reliability section of the design file refers to REL-05 and to test data, not only to a class.

<!-- rule: REL-34 -->
### Myth: It Passed Qualification, So It Will Last
- **Action**: Do not read a qualification pass or a supplier's cycling plot as a life figure. Convert the test to field life (REL-30), and review old tests when geometry or technology is new.
- **Conditions**: With no or few failures a test says almost nothing about the life distribution.
- **Exceptions / Trade-offs**:
  - A pass is good evidence where the life distribution of similar designs is already known.
  - Thermal shock takes days instead of months, but tends to cause failures never seen in the field. Use it only to compare parts whose failure modes match under the same shock, such as a proven part against a new one.
  - Packages cycled under identical conditions give a ranking, not a lifetime.
- **How to Check**: For each "passed" in the file ask for number of samples, failures, distribution and conversion. A life claim based on thermal shock fails.

<!-- rule: REL-35 -->
### Myth: A Joint That Measures Good Is Sound
- **Action**: Monitor resistance or short opens of cycled joints continuously through the temperature extremes. Do not judge by a measurement at room temperature.
- **Conditions**: Mismatch pulls a crack open at the extremes. Near room temperature the cracked faces can touch and still conduct, so in some cases an open is seen there only at a much higher cycle count.
- **How to Check**: The report names the event detector or logger, and counts cycles to the first open at any temperature.

<!-- rule: REL-36 -->
### Myth: Mild Use Means No Fatigue
- **Action**: Assess large packages in climate-controlled rooms, and small parts in constant-temperature use, like any other. Count their power cycles, minicycles, shipping and storage.
- **Conditions**: Very large packages in servers, switches and routers are as demanding as automotive use, only in another way.
- **Exceptions / Trade-offs**: Small leadless ceramic parts in medical implants failed despite a constant 37°C in use and joints that met workmanship standards. Daily and seasonal cycles in the delivery vehicles had done the damage.
- **How to Check**: The life calculation has rows for transport and storage, and for load changes of each large package (REL-29).

<!-- rule: REL-37 -->
### Pitfall: Comparing Reliability Data That Do Not Match
- **Action**: Before using or comparing package data, bring them to the same cycle, board, joint level and failure fraction. Use data only from packages with similar construction and CTE mismatch.
- **Limit / Target** (example): Package A failed at 2291 cycles between −10 and 110°C, package B at 3575 between 0 and 100°C (both median, 1 cycle/h). AF from A's cycle to B's is 1.56, so A would reach about 3570 under B's cycle. By median life the packages look comparable.
- **Conditions**:
  - Joint level: first is die to package, second package to board or module substrate, third module to main board.
  - Factors from a ceramic flip-chip BGA may not hold for a thin small-outline package.
- **Exceptions / Trade-offs**: Equal characteristic life does not mean equal reliability. In one chart example two data sets crossed near 3,500, but the lower 90 percent confidence bound (two-sided) at 1 percent failed was about 400 for the shallow slope and about 2,600 for the steep one. Compare low failure fractions with such bounds, which also allow for different sample numbers.
- **How to Check**: Tabulate cycle, dwell, board thickness, layer count, vias in the pads, joint level, slope, sample number and failure mode of both packages. Correct or reject every row that differs. The conversion with REL-27 is for tin-lead only.

<!-- rule: REL-38 -->
### Pitfall: Wrong Law for Scaling Test Time
- **Action**: Use an Arrhenius time scale only where the step that controls the failure rate follows an Arrhenius law, for example diffusion. Scale thermal cycling with the temperature swing (REL-24, REL-27). Do not extrapolate across the laminate's Tg.
- **Limit / Target** (physical limit): t_2 = t_1 × exp[−(E_a / k) × (1/T_1 − 1/T_2)]. t_1 and t_2 are equivalent times at T_1 and T_2 (kelvin), E_a the activation energy, k Boltzmann's constant.
- **Conditions**: Above Tg the board expands much more in thickness and becomes softer. That can relieve solder joints but break plated holes, so the test no longer stands for the service.
- **How to Check**: Each scaling in the report names the failure mechanism and the step that controls its rate. With T_1 as the hotter test temperature, t_2 must come out longer than t_1. Test and field temperatures lie on the same side of Tg.

## Related Topics

- [solder-joint-and-mechanical-reliability.md](./solder-joint-and-mechanical-reliability.md): layout effects on joint life, shock, vibration, bending
- [plated-hole-and-microvia-reliability.md](./plated-hole-and-microvia-reliability.md): life and tests of holes
- [caf-corrosion-and-coating.md](./caf-corrosion-and-coating.md): corrosion, coating, potting
- [laminate-selection.md](./laminate-selection.md): laminate choice
- [thermal-management.md](./thermal-management.md): junction temperature, heat sinks, MOSFET loss
- [decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md): rail capacitors
- [connectors-press-fit-and-hardware.md](./connectors-press-fit-and-hardware.md): connector current derating
- [power-integrity-and-pdn.md](./power-integrity-and-pdn.md): ferrite bead current
- [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md): fuse rating
- [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md): finish choice, HASL
- [via-fill-and-via-in-pad.md](./via-fill-and-via-in-pad.md): vias in pads
- [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md): spacing at altitude
- [quality-standards-and-acceptance.md](./quality-standards-and-acceptance.md): test standards, IPC classes, lot acceptance
- [footprints-mask-openings-and-silkscreen.md](./footprints-mask-openings-and-silkscreen.md): polarity marking

## Not Covered Here

- Known limit: the NASA derating tables are for spacecraft, so conservative, and do not say outright that a percentage is the share of the maximum rating.
- No values: derating of aluminum electrolytic capacitors away from supply rails (on rails twice the DC rail voltage, REL-12), their maximum ambient, and derating of diodes and bipolar transistors. The NASA values for the other parts are from MIL-STD-975.
- An accepted life formula for lead-free joints: none given. Start from the appendix of IPC-9701A (REL-28).

## Quick Review Checklist

- [ ] Every stress, shipping and storage included, has a limit and a test, or a reason why it does not matter (REL-01)
- [ ] The product category is named, and cycle counts use ΔT per cycle, not the full range (REL-02)
- [ ] Shock is stated as peak G and duration, and product or packaging is assigned the shipping loads (REL-04)
- [ ] The goal states use conditions, years and cumulative failure percentage as numbers (REL-05)
- [ ] No MTBF or FIT figure stands for solder joints or holes (REL-07)
- [ ] Complete FMEA before design freeze. Check elimination of at least the top 50% by initial RPN. Report mitigations separately (REL-08, REL-09)
- [ ] Nonregulated parts with a failure mode of criticality 4 or 5 and frequency above 1 are control items (REL-10)
- [ ] At peak stress including transients and tolerance check ceramic and film capacitors at 60% voltage (ambient ≤110°C and ≤85°C respectively), resistors at 60% power and inductors at 50% voltage. Leave inductor temperature derating unverified without a defined quantity and scale. Allow exceptions only for non-spacecraft products. Record each target exceedance and its reason (REL-12)
- [ ] Capacitors on supply rails are also rated for at least twice the DC rail voltage (REL-12)
- [ ] Every tantalum capacitor runs at half its rated voltage or less, spikes included, and at 70°C ambient or less (REL-13)
- [ ] Compare worst-case IC supply/input voltage, output current, power, junction temperature and clock with derated limits. Check MOSFET peak drain-source and gate-source voltages separately, plus current, power and junction temperature, against derated limits. Record non-spacecraft exceptions and stay within datasheet maxima (REL-14, REL-15)
- [ ] Qualification boards match the product in layer count, thickness, hole size and pitch, were cross-sectioned after reflow cycling, and HASL on the product is on them or in the cycle count (REL-16)
- [ ] Lead-free multilayer boards were qualified with both reflow cycling and solder float (REL-17)
- [ ] Joint tests match layer count and pads, include product finish and cover product thickness. Check the second thickness where applicable (REL-19)
- [ ] Cycling reports state both temperatures, ramp and dwell, and the hot end is below the board's Tg (REL-20)
- [ ] Cycle counts at different dwell times are corrected before comparison (REL-21)
- [ ] Corner joint strain of large, ceramic and leadless parts is calculated, and about 1 percent or more is investigated (REL-23)
- [ ] Board CTE and modulus in life calculations come from the real construction, not a data sheet (REL-26)
- [ ] The tin-lead acceleration factor is not used as proven for lead-free joints (REL-27, REL-28)
- [ ] The life calculation adds power cycles, minicycles, transport and storage (REL-29, REL-36)
- [ ] Life at the agreed failure fraction includes the factor of 2. Review zero-failure demonstrations separately (REL-30, REL-31)
- [ ] Supplier life data come from boards with the same kind of pads, vias included, or were corrected (REL-30, REL-37)
- [ ] FEA life figures without calibration are used only for ranking (REL-32)
- [ ] No life claim is based on thermal shock, and none rests only on a pass or a workmanship class (REL-33, REL-34)
