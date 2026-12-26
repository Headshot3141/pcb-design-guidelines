# High-Speed Materials and Trace Loss

## When to Read This

- Check Dk or Df for impedance, delay or loss.
- Budget loss on long or fast links.
- Select laminate, foil or glass.
- Avoid weave skew on fast pairs.
- Combine low-loss material with FR-4.

Where to start:
- Loss assessment and budget: HSL-01 to HSL-07.
- Field solver or delay inputs: HSL-12 to HSL-16, HSL-29.
- Choosing laminate, glass and foil: HSL-08 to HSL-11, HSL-17, then HSL-22 to HSL-25.
- Fast pairs over glass: HSL-20, HSL-21.
- Hybrid stackup or separate board: HSL-18, HSL-19.

Terms: Dk (also εr) = relative dielectric constant. Df (also loss tangent, tan δ) = dissipation factor. RT = 10 to 90 percent rise time. Skew = differential pair arrival time difference. RTF, VLP, EVLP = reverse treated, very low and extremely low profile copper foil. Budget losses are positive dB values. 1 dB/in = 0.39 dB/cm = 39 dB/m.

## Core Rules & Quantitative Guidelines

<!-- rule: HSL-01 -->
### When Trace Loss Needs Design
- **Action**: Budget trace loss per HSL-02 for nets meeting either trigger below or a project budget requirement. Otherwise omit it by default. HSL-23 guides foil choice independently.
- **Limit / Target** (rule of thumb): Budget the loss when either limit is passed.
  - Length in inches > 100 × RT in ns (length in mm > 2540 × RT in ns). Example: RT = 0.1 ns gives 10 in (254 mm), RT = 0.05 ns gives 5 in (127 mm).
  - Data rate above 1 Gbps, or signal above 1 GHz, on a path longer than about 10 in (254 mm). Loss is then the leading signal integrity concern.
- **Conditions**: Use the whole path, with daughter cards and backplane. Loss removes the high frequencies first, so the edge gets slower and lower. When the slowed edge is about as long as a bit, each bit disturbs the next one (inter-symbol interference).
- **Exceptions / Trade-offs**: Resistive effects can be seen from roughly 300 MHz. Below the limits above they seldom decide anything. The DC resistance of traces on terminated nets is a separate check: [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md).
- **How to Check**: Export routed length, data rate and fastest edge per net. Every net beyond one of the two limits has a loss budget.

<!-- rule: HSL-02 -->
### Loss Budget of a Serial Link
- **Action**: Write one line in dB for every major element of the link: packages, vias, connectors, and the traces of each board. Add them up at one frequency and compare the sum with what transmitter and receiver allow.
- **Limit / Target** (typical values): 10 to 15 dB from end to end for a multi-gigabit link, before pre-emphasis or equalization. A value given by the part maker or interface specification counts first. Otherwise calculate it: budget = 20 × log10(V_TX / V_RX), with V_TX = smallest transmitter output and V_RX = smallest receiver input, in the same unit. Example: 400 mV sent and 200 mV needed allow 6 dB.
- **Conditions**: Use the interface or part's specified budget frequency. Document any conflict and leave the comparison unverified until resolved. Without a specified frequency, default to 0.35 / RT in GHz for 10–90% RT in ns ([critical-length-reflections-and-noise.md](./critical-length-reflections-and-noise.md)). Rough estimates guide priorities. Reserve separate crosstalk and reflection margins.
- **Exceptions / Trade-offs**: Keep the ratio of inductance to capacitance, and so the impedance, the same through every transition: [impedance-control.md](./impedance-control.md).
- **How to Check**: The table has an entry for every package, via, connector and trace section, and the sum is within the budget. Repeat the example at 3 GHz: two packages 1.6 dB, one connector 3 dB, four good vias 1.0 dB, together 5.6 dB. Of 10 dB, 4.4 dB is left for traces. Scale the 4 GHz table of HSL-06 to 3 GHz: conductor loss × √(3/4), dielectric loss × 3/4. The FR-4 case then has 0.47 dB/in, which allows 9.4 in (240 mm), and the low-loss case 0.34 dB/in, which allows 12.9 in (330 mm).

| Element | Loss to enter |
| :--- | :--- |
| BGA package, each end | Up to 0.5 dB below 2 GHz, 0.8 dB at 3 GHz; above that ask the maker |
| Connector with 85 to 100 Ω differential impedance | Well under 3 dB; enter the maker's value, or 3 dB for a first estimate |
| Via, poorly designed | 0.5 to 1.0 dB each |
| Via, well designed: [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md) | Less than 0.25 dB each |
| Traces on each board | Length × loss per inch (HSL-04 to HSL-07) |

<!-- rule: HSL-03 -->
### Pre-Emphasis and Equalization
- **Action**: If the budget does not close, check whether the transmitter offers pre-emphasis and the receiver offers equalization before you pay for better laminate. Prove the result with a simulation that includes crosstalk and reflections.
- **Limit / Target** (rule of thumb): 12 to 18 dB of channel loss is practical with both functions, with margin left for crosstalk and reflections.
- **Conditions**: Pre-emphasis raises the amplitude only when a bit differs from the one before. Equalization amplifies the high frequencies at the receiver. Both answer the fact that bits that switch often lose more than bits that repeat.
- **Exceptions / Trade-offs**: Without both functions use the range of HSL-02.
- **How to Check**: The data sheets of both parts name the function and its range. A link above 15 dB has both, or a loss limit from the part maker that covers it. One above 18 dB always needs that limit. Each such link has a simulated eye that meets the receiver's mask with the neighboring nets active.

<!-- rule: HSL-04 -->
### Dielectric Loss Estimate
- **Action**: Estimate dielectric loss from frequency, Df and Dk before you choose a laminate. A loss tangent table ranks materials, but does not tell which is good enough for your length.
- **Limit / Target** (physical limit, approximate): Loss = 2.3 × f × Df × √Dk in dB per inch, with f in GHz (use 0.91 instead of 2.3 for dB per cm).
- **Conditions**: Use Dk and Df at the frequency f. The formula holds for traces with dielectric all around. It leaves out the copper, so add the conductor loss (HSL-05). Dielectric loss grows in a straight line with frequency and with length.
- **Exceptions / Trade-offs**: The source prints the formula without a length unit. "Per inch" fits the examples in the table to within about a fifth. Use a field solver or channel simulator for the final budget.
- **How to Check**: Repeat the first row: 2.3 × 4 × 0.020 × √3.9 = 0.36 dB/in, and 17 in give 6.2 dB.

| Case | Formula (dB) | Simulated or read from a chart (dB) |
| :--- | :--- | :--- |
| 17 in (432 mm), 4 GHz, Df 0.020, Dk 3.9 | 6.2 | 6.0 |
| 12 in (305 mm), 4 GHz, Df 0.009, Dk 3.75 | 1.9 | 2.1 |
| 33 in (838 mm), 10 GHz, Df 0.009, Dk 3.5 | 12.8 | about 12.5 |
| 33 in, 10 GHz, Df 0.014, Dk 3.7 assumed | 20.4 | about 19.5 |
| 33 in, 10 GHz, Df 0.020, Dk 3.7 | 29 | about 25 |

<!-- rule: HSL-05 -->
### Conductor Loss and Skin Effect
- **Action**: For nets beyond the limits of HSL-01, calculate conductor loss with a tool that knows trace width, copper, roughness, length and the signal. Do not judge signal erosion at the receiver from DC resistance.
- **Limit / Target** (physical limit): Skin depth in copper is about 2.1 / √f in µm, with f in GHz: 6.6 µm at 0.1 GHz, 2.1 µm at 1 GHz and 0.7 µm at 10 GHz (0.26, 0.08 and 0.03 mil). The constant is fitted to a chart.
- **Conditions**: High-frequency current flows only in this outer skin, so the effective resistance rises with frequency. The parts of a logic signal's wide band lose different amounts, so look at the result in the time domain.
- **Exceptions / Trade-offs**: A lower characteristic impedance raises conductor loss. In flexible cable a higher one raises dielectric loss. Do not count on that in a stripline: the estimate in HSL-04 does not contain the impedance.
- **How to Check**: The report lists conductor and dielectric loss separately at the budget frequency, and shows the waveform or eye at the receiver. The tool input contains the foil type (HSL-22).

<!-- rule: HSL-06 -->
### Crossover Frequency: Which Lever First
- **Action**: Find the frequency at which dielectric loss overtakes conductor loss. If your budget frequency is lower, widen the trace first. If it is higher, look at a lower Df first. Shortening the line cuts both losses, so try that before either.
- **Limit / Target** (physical limit, estimate): f_x = f × (R / D)², with R and D = conductor and dielectric loss of the same line at frequency f. It follows from conductor loss growing with √f and dielectric loss with f, and leaves out roughness.
- **Conditions**: A higher Df moves the crossover down. In the example it is about 75 percent lower for FR-4.
- **Exceptions / Trade-offs**: The two examples also differ in length and slightly in stackup, so the 5 dB between them is not due to the laminate alone. For the low-loss case the source gives 7.86 GHz in the text and draws about 6.6 GHz (read from a chart). Treat the result as a range, not a sharp point.
- **How to Check**: Repeat the FR-4 column: 4 × (4.0 / 6.0)² = 1.8 GHz. In your budget the first measure taken agrees with the side of f_x on which the budget frequency lies, or a note says why not (for example no room for wider traces).

Simulated differential stripline, trace width 4.5 mil (0.11 mm), without vias and BGA breakout, at 4 GHz:

| | Low-loss laminate | FR-4 |
| :--- | :--- | :--- |
| Dk / Df | 3.75 / 0.009 | 3.9 / 0.020 |
| Length | 12 in (305 mm) | 17 in (432 mm) |
| Conductor loss | 2.9 dB | 4.0 dB |
| Dielectric loss | 2.1 dB | 6.0 dB |
| Total (per inch) | 5.0 dB (0.42 dB/in) | 10.0 dB (0.59 dB/in) |
| Crossover by formula / by the source | 7.6 / 7.86 GHz | 1.8 / 1.78 GHz |

<!-- rule: HSL-07 -->
### Trace Width Against Laminate Loss
- **Action**: To meet a loss budget, compare a wider trace with a better laminate, and pick the one cheaper in routing space and money. Set the width of these nets yourself, and let the fab change it only after a new loss calculation.
- **Limit / Target** (example, read from charts; the second table is simulated): For ≤15 dB/m (≈0.38 dB/in), low-loss laminate A needs a trace of about 8 mil (0.20 mm), the better low-loss laminate B about 5 mil (0.13 mm), right at the boundary.
- **Conditions**: Laminates A and B are both low-Dk/Df materials, so do not read their values as standard FR-4. Neither table states a frequency: use them for the trend only. Recalculate the dielectric height when the width changes, or the impedance is lost: [impedance-control.md](./impedance-control.md).
- **Exceptions / Trade-offs**: Wider traces cost routing density. In the second table about 0.2 dB/in would stay at Df 0, presumably in the copper. So each further halving of Df saves a smaller part of the total.
- **How to Check**: The loss budget shows at least two calculated options (width and laminate) for the critical nets, both at the target impedance.

| Trace width | Laminate A (dB/m) | Laminate B (dB/m) |
| :--- | :--- | :--- |
| 3 mil (0.076 mm) | 20.4 | 18.6 |
| 5 mil (0.13 mm) | 16.7 | 15 |
| 8 mil (0.20 mm) | 14.5 | 12.5 |
| 10 mil (0.25 mm) | 13.3 | 11.5 |

Total loss of a 5 mil (0.13 mm) line against Df:

| Df | 0.025 | 0.020 | 0.014 | 0.010 | 0.008 | 0.005 | 0.002 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| dB/m | 30 | 25.5 | 20 | 16.7 | 14.8 | 12.2 | 9.7 |
| dB/in | 0.76 | 0.65 | 0.51 | 0.42 | 0.38 | 0.31 | 0.25 |

<!-- rule: HSL-08 -->
### When to Leave Standard FR-4
- **Action**: Start with the fab's standard FR-4 stackup. Move to a low-loss laminate only if the loss budget fails on FR-4. If FR-4 makes the lines impractically wide, look for a laminate with a higher Dk; if it makes them impractically thin, for one with a lower Dk. Another dielectric thickness can also help: [impedance-control.md](./impedance-control.md).
- **Limit / Target** (rule of thumb): FR-4 serves most designs from low to moderately high frequency. RF boards at 1 to 2 GHz can be built on it if they are analyzed and simulated. Laminates are sold with Dk from about 2 to 10.
- **Conditions**: Ask which laminates the fab stocks, and announce any other one early, because it adds lead time.
- **Exceptions / Trade-offs**:
  - A higher Dk also raises the loss (HSL-04).
  - Long multi-gigabit lines can fail on FR-4. In a simulation at 5 Gbps (5 mil trace, 50 Ω, 35 ps edges, line length probably 1 m) the eye was almost closed. At 10 Gbps over 40 in (1 m) the amplitude dropped clearly, while a low-loss laminate stayed close to the source.
  - For RF, Rogers 4350B and 4003C are usual starting points. Rogers 4835 costs about the same and oxidizes more slowly, which matters for products used for many years.
- **How to Check**: The design file holds the FR-4 loss budget, or the FR-4 line widths, that failed. Without either, or a written thermal or other need, the laminate is FR-4.

<!-- rule: HSL-09 -->
### Choosing the Laminate Class
- **Action**: Calculate the Df you need from the budget (HSL-04), then take the cheapest class in the table that meets it and that your fab can process.
- **Limit / Target** (typical values): See the table; PPE and PTFE are partly read from a chart.
- **Conditions**: Dk and Df should also stay steady over the frequency, temperature and humidity range of use. For high frequencies also ask for a tighter dielectric thickness tolerance. For lead-free soldering the thermal data count as much as the loss (HSL-11).
- **Exceptions / Trade-offs**: Lower loss costs more and is often harder to process. Many low-loss resins come from a single supplier. Without woven glass the material suits RF boards and selected layers only: [laminate-selection.md](./laminate-selection.md).
- **How to Check**: From HSL-04: Df = allowed dielectric loss per inch / (2.3 × f × √Dk). Example: 0.15 dB/in at 4 GHz and Dk 3.7 needs Df 0.0085 or less, so low-loss epoxy blend. The chosen product's Df is not above your result, and the next cheaper class fails it or is ruled out in writing (thermal data, fab's process).

| Class | Df, 2 to 10 GHz unless noted | Use and cost |
| :--- | :--- | :--- |
| FR-4, all kinds | 0.015 to 0.027, up to 0.029 for phenolic cores with 65 percent resin | Default |
| Mid-loss epoxy, and lead-free grades with neither dicy nor phenolic cure | 0.010 to 0.015 | Lead-free boards that need less loss than phenolic FR-4 |
| Epoxy blends (for example with SMA or PPO), BT/epoxy | 0.006 to 0.011 | Servers, storage, communications; middle price; BT/epoxy costs more, rising with BT content. Can slow lamination and drilling, may need special hole cleaning |
| PPE | about 0.004 to 0.007 (1 MHz to 1 GHz) | RF, wireless, high-speed computing; newer versions run in ordinary processes |
| Very low and ultra low loss | 0.002 to 0.004 | Very high frequencies |
| PTFE on glass | about 0.001 to 0.004 (1 MHz to 1 GHz) | RF and microwave; expensive and often needs very special processing. Use it only on layers that need it (HSL-18) |

Products of about 2003 (order only, read from a chart), loss from low to high: Nelco 6000-21 SI and Rogers 4350, Isola IS630, Megtron V, IS620, 6000-21, 4000-13 SI, 4000-13, Megtron and FR408, FR406 (a high-Tg FR-4), MEM 170, IS410. Cost runs roughly the other way, from 6000-21 SI down to FR406 and MEM 170. Megtron V and IS620 cost less than others of similar loss.

<!-- rule: HSL-10 -->
### Naming the Loss Class
- **Action**: In the material note, state a Df range with frequency, resin content or construction, and test method. Do not write only "low loss" or "mid loss".
- **Limit / Target** (example values of two equipment makers): See the table; ranges overlap within each list. No frequency is given for them: set it yourself before you copy a range into a note.
- **Conditions**: Applies where a loss budget or a loss class sets the laminate. Laminates specified to IPC-4103 usually have Df below 0.005. Callout: [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md).
- **How to Check**: The note contains Df range, frequency, resin content or construction, test method. The same class name in a supplier's offer is backed by a Df in that range.

| Class name | Maker A, coupons with TDR/TDT | Maker B, S-parameters |
| :--- | :--- | :--- |
| High loss | - | above 0.020 |
| Standard loss | 0.020 to 0.023 | 0.014 to 0.020 |
| Mid loss | 0.014 to 0.020 | 0.010 to 0.015 |
| Low loss | 0.008 to 0.015 | 0.005 to 0.010 |
| Very low loss | 0.004 to 0.008 | - |
| Ultra low loss | below 0.004 | below 0.005 |

<!-- rule: HSL-11 -->
### Loss of Lead-Free FR-4
- **Action**: Check the loss budget again when a board moves from dicy-cured to phenolic (novolac-cured) FR-4. If the loss is too high, use a lead-free laminate that is neither dicy nor phenolic.
- **Limit / Target** (measured example, one test system, same resin content in all rows, amount not stated): See the table. Compare the rows; do not use them as design values.
- **Conditions**: Phenolic FR-4 differs widely between products. In a second test (read from a chart) three of them had Df 0.017, 0.020 and 0.024 at 2 GHz, against 0.016 for a high-Tg dicy FR-4 and 0.0135 for the grade that is neither.
- **Exceptions / Trade-offs**: For most boards at lower frequency the difference does not matter. Three lead-free low-loss laminates have Df of about 0.013, 0.008 and 0.0036 and Dk of about 3.7, 3.65 and 3.6 (2 to 10 GHz, read from charts). Only the last two clearly beat the last row of the table. Thermal suitability is in [laminate-selection.md](./laminate-selection.md).
- **How to Check**: The budget uses the Df of the laminate named on the drawing, and that laminate also passes the lead-free checks. A budget made with dicy data does not cover a phenolic board.

| Laminate | Tg (°C) | Dk 2 / 5 GHz | Df 2 / 5 GHz |
| :--- | :--- | :--- | :--- |
| Dicy FR-4 | 140 | 3.9 / 3.8 | 0.021 / 0.022 |
| Phenolic FR-4, mid Tg | 150 | 4.0 / 3.9 | 0.026 / 0.027 |
| Dicy FR-4, high Tg | 175 | 3.8 / 3.7 | 0.020 / 0.021 |
| Phenolic FR-4, high Tg | 175 | 3.9 / 3.8 | 0.026 / 0.026 |
| Neither dicy nor phenolic | 200 | 3.7 / 3.7 | 0.013 / 0.014 |

<!-- rule: HSL-12 -->
### Dk and Df by Laminate Family
- **Action**: Use these tables only to compare families and for first estimates. Take design values from the supplier for the real construction and frequency (HSL-13, HSL-16).
- **Limit / Target** (typical values): Default for FR-4 without other data: Dk 4, and Df 0.022 for dicy cure or 0.027 for phenolic or unknown cure (0.029 at 65 percent resin).
- **Conditions**: Woven E-glass at about 50 percent resin unless the row says otherwise. "-" means not given.
- **Exceptions / Trade-offs**:
  - Common multilayer laminates differ little in Dk, because all contain glass. At 55 percent resin a second source measured 4.0 to 4.1 for FR-4, 4.1 for polyimide, 4.0 to 4.1 for BT and 3.7 to 4.0 for cyanate ester (two tables). PTFE on glass is the exception with 2.2.
  - For the same family the tables and sources disagree widely. FR-4 at 1 GHz is 3.9 in one table and up to 4.4 in the other. BT is given Df 0.009 and 0.023, high-Tg FR-4 0.012 to 0.026. Resin content, product and test method explain such gaps: never mix sources in one comparison.
- **How to Check**: The calculation cites a supplier value with frequency, resin content and method. If it lies outside its family's range here, ask the supplier why before use.

| Laminate | Dk 1 MHz | Dk 1 GHz | Dk 2 GHz | Dk 5 GHz | Dk 10 GHz | Df 1 MHz | Df 1 GHz | Df 2 GHz | Df 5 GHz | Df 10 GHz |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Standard-Tg FR-4 | 4.60 | 4.40 | 4.35 | - | - | 0.015 | 0.016 | 0.017 | - | - |
| Filled mid-Tg FR-4 | 4.25 | 3.95 | 3.90 | - | - | 0.020 | 0.022 | 0.023 | - | - |
| Halogen-free filled mid-Tg FR-4 | 4.10 | 4.01 | 4.00 | 3.97 | 3.97 | 0.013 | 0.016 | 0.0167 | 0.0172 | 0.0172 |
| High-Tg FR-4 | 4.10 | 3.95 | 3.93 | 3.92 | 3.92 | 0.013 | 0.0161 | 0.0167 | 0.0172 | 0.0172 |
| High-Tg/Td FR-4 | 4.20 | 4.15 | 4.10 | 4.00 | 3.90 | 0.0195 | 0.021 | 0.022 | 0.024 | 0.0245 |
| Filled high-Tg/Td FR-4 | 4.24 | 4.17 | 4.04 | 3.92 | 3.92 | 0.0180 | 0.0195 | 0.021 | 0.0225 | 0.0235 |
| Halogen-free high-Tg/Td FR-4 | 4.23 | 4.18 | 4.16 | 4.14 | 4.14 | 0.0120 | 0.0148 | 0.0154 | 0.0160 | 0.0165 |
| Mid-loss epoxy | 3.75 | 3.71 | 3.70 | 3.70 | 3.70 | 0.0107 | 0.0120 | 0.0125 | 0.0127 | 0.0130 |
| BT/epoxy | - | 3.7 | 3.7 | 3.6 | 3.6 | - | 0.0090 | 0.0095 | 0.0100 | 0.0105 |
| BT/epoxy, low-Dk glass | - | 3.4 | 3.3 | 3.2 | 3.2 | - | 0.0080 | 0.0085 | 0.0090 | 0.0095 |
| Low-loss epoxy blend | 3.70 | 3.65 | 3.64 | 3.63 | 3.63 | 0.0050 | 0.0058 | 0.0060 | 0.0067 | 0.0071 |
| Low-loss epoxy blend, low-Dk glass | - | - | 3.30 | 3.28 | 3.27 | - | - | 0.0064 | 0.0066 | 0.0064 |
| Very low loss | - | - | 3.45 | 3.45 | 3.45 | - | - | 0.0031 | 0.0031 | 0.0031 |
| Halogen-free very low loss | - | - | 3.44 | 3.44 | 3.44 | - | - | 0.0039 | 0.0039 | 0.0039 |
| Ultra low loss | - | - | 3.04 | 3.02 | 3.02 | - | - | 0.0021 | 0.0021 | 0.0021 |
| Polyimide | 4.3 | 4.0 | 3.76 | 3.74 | 3.74 | 0.0180 | 0.0180 | 0.0170 | 0.0190 | 0.0210 |

Another table of the same source:

| Resin / reinforcement | Dk 1 MHz | Dk 1 GHz | Df 1 MHz | Df 1 GHz |
| :--- | :--- | :--- | :--- | :--- |
| Epoxy / E-glass | 4.4 | 3.9 | 0.020 | 0.018 |
| Epoxy / aramid fiber | 3.9 | 3.8 | 0.024 | 0.020 |
| Halogen-free epoxy / E-glass | 4.3 | 4.0 | 0.015 | 0.013 |
| Epoxy-PPO / E-glass | 3.9 | 3.9 | 0.011 | 0.010 |
| Modified epoxy / E-glass | 3.9 | 3.7 | 0.012 | 0.012 |
| Epoxy blend / E-glass | 3.9 | 3.7 | 0.009 | 0.009 |
| Epoxy blend / SI-glass | 3.6 | 3.4 | 0.008 | 0.008 |
| Low-loss blend / E-glass | 3.8 | 3.7 | 0.006 | 0.007 |
| Very-low-loss blend / E-glass | 3.5 | 3.4 | 0.003 | 0.0036 |
| Cyanate ester / E-glass | 3.8 | 3.7 | 0.008 | 0.011 |
| Polyimide / E-glass | 4.3 | 3.9 | 0.014 | 0.015 |
| APPE / E-glass | 3.7 | 3.4 | 0.005 | 0.007 |
| PTFE / E-glass | 2.3 | 2.3 | 0.0013 | 0.0009 |
| Hydrocarbon / E-glass and ceramic | 3.4 | 3.3 | 0.0025 | 0.0024 |

Build-up films and resin-coated foil (RCF) at 1 MHz, read from a chart. Do not use at GHz frequencies:

| Material | Dk | Df |
| :--- | :--- | :--- |
| Film for flip-chip HDI | 2.7 to 3.3 | 0.0095 to 0.0115 |
| RCF, epoxy | 2.9 to 3.3 | 0.016 to 0.0185 |
| RCF, grade marked HF (halogen-free or high-frequency, not stated) | 2.9 to 3.3 | 0.011 to 0.0145 |
| RCF with reinforcement | 3.2 to 3.5 | 0.018 to 0.020 |

<!-- rule: HSL-13 -->
### FR-4 Dk by Thickness and Glass Construction
- **Action**: Give every dielectric opening in the stackup its own Dk, taken from its thickness, glass construction and resin content. Do not use one FR-4 number for the whole board.
- **Limit / Target** (typical values of one supplier): See the table. The 4 mil (0.10 mm) laminate alone runs from 3.91 to 4.37 at 1 GHz.
- **Conditions**: The same table is published for standard and for high-Tg FR-4. The thickness unit is inferred from the text of the source.
- **Exceptions / Trade-offs**: A stackup in which the fab chooses the construction has no fixed Dk. Fix glass style and resin content where impedance, delay or loss must repeat between fabs: [stackup-and-materials.md](./stackup-and-materials.md).
- **How to Check**: The stackup sheet shows construction, resin content and Dk with its frequency for each opening. Look up two openings here; a clear difference has an explanation, such as another resin.

| Thickness (mil / mm) | Construction (plies x glass style) | Resin (%) | Dk 1 MHz | Dk 1 GHz |
| :--- | :--- | :--- | :--- | :--- |
| 2 / 0.05 | 1 x 106 | 69.0 | 3.84 | 3.63 |
| 3 / 0.08 | 1 x 1080 | 62.0 | 4.00 | 3.80 |
| 4 / 0.10 | 1 x 106 + 1 x 1080 | 57.7 | 4.11 | 3.91 |
| 4 / 0.10 | 1 x 2113 | 54.4 | 4.19 | 4.00 |
| 4 / 0.10 | 1 x 2116 | 43.0 | 4.54 | 4.37 |
| 5 / 0.13 | 1 x 106 + 1 x 2113 | 52.8 | 4.24 | 4.05 |
| 5 / 0.13 | 1 x 2116 | 51.8 | 4.26 | 4.08 |
| 6 / 0.15 | 1 x 1080 + 1 x 2113 | 52.2 | 4.25 | 4.06 |
| 6 / 0.15 | 1 x 106 + 1 x 2116 | 50.8 | 4.29 | 4.11 |
| 6 / 0.15 | 2 x 2113 | 43.5 | 4.52 | 4.35 |
| 7 / 0.18 | 2 x 2113 | 49.6 | 4.33 | 4.14 |
| 8 / 0.20 | 1 x 7628 | 44.4 | 4.49 | 4.32 |
| 10 / 0.25 | 2 x 2116 | 51.8 | 4.26 | 4.08 |
| 14 / 0.36 | 2 x 7628 | 38.8 | 4.69 | 4.53 |

<!-- rule: HSL-14 -->
### Effect of Resin Content
- **Action**: Read Dk and Df at the resin content of the chosen core or prepreg. Choose high resin content only for a reason: prepreg must fill the copper beside it (this comes first), you need the lower Dk, or drilling must damage the hole walls less: [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md).
- **Limit / Target** (typical values): More resin lowers Dk and often raises Df. In the FR-4 of HSL-13 each 10 points of resin lower Dk at 1 GHz by about 0.3. The table shows cores of three lead-free laminates.
- **Conditions**: Resin content follows from glass style and thickness. Thin glass (106, 1080) carries about 53 to 75 percent resin, heavy glass (2116, 1652, 7628) mostly 40 to 55 percent, depending on the maker.
- **Exceptions / Trade-offs**:
  - Less resin gives a Dk that changes less with frequency on E-glass, less z expansion and better thickness control. Too little resin leaves voids.
  - In the low-loss laminate Df hardly depends on resin: 0.0058 to 0.0061 at 2 GHz and 0.0070 to 0.0072 at 10 GHz for all its cores.
  - Low-skew laminates have the same Dk at any resin content (HSL-21).
- **How to Check**: For each opening compare the resin content on the fab's sheet with the one behind the Dk and Df in your solver. They are the same number.

| Resin (%) | Phenolic FR-4: Dk 2 / 5 GHz | Phenolic FR-4: Df 2 GHz | Neither dicy nor phenolic: Dk 2 / 10 GHz | Neither dicy nor phenolic: Df 2 / 10 GHz | Low-loss: Dk 2 / 10 GHz |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 40 to 41 | 4.12 / 4.07 | 0.020 | 4.12 / 4.09 | 0.0104 to 0.0114 / 0.0119 | - |
| 42 | 4.10 / 4.04 | 0.020 | 4.06 / 4.03 | 0.0110 to 0.0111 / 0.0120 to 0.0122 | - |
| 44 to 45 | 4.04 to 4.02 / 3.98 to 3.96 | 0.021 | 3.97 / 3.95 | 0.0121 to 0.0123 / 0.0125 | - |
| 47 | 3.97 / 3.91 | 0.022 | 3.92 / 3.90 | 0.0125 / 0.0127 | - |
| 49 | - | - | 3.87 / 3.85 | 0.0122 / 0.0130 | 3.78 / 3.75 |
| 51 to 52 | 3.87 to 3.85 / 3.81 to 3.78 | 0.023 to 0.024 | 3.82 / 3.80 | 0.0130 / 0.0132 | 3.73 to 3.70 / 3.70 to 3.67 |
| 53 to 55 | 3.83 / 3.76 | 0.024 | 3.77 / 3.75 | 0.0132 / 0.0134 | 3.65 to 3.63 / 3.62 to 3.59 |
| 57 to 60 | 3.72 / 3.65 | 0.026 | 3.67 / 3.65 | 0.0136 / 0.0139 | 3.51 / 3.47 |
| 62 to 63 | - | - | 3.54 / 3.52 | 0.0143 / 0.0146 | 3.46 to 3.44 / 3.42 to 3.40 |
| 65 | 3.58 / 3.50 | 0.028 | 3.50 / 3.48 | 0.0145 / 0.0148 | - |
| 70 | - | - | 3.40 / 3.37 | 0.0151 / 0.0154 | 3.28 / 3.24 |

Df of the phenolic FR-4 at 5 GHz is about 0.001 higher than at 2 GHz.

<!-- rule: HSL-15 -->
### Dk and Df Over Frequency, Moisture and Temperature
- **Action**: Use Dk and Df at the evaluation frequency. Request temperature and humidity data for sensitive designs.
- **Limit / Target** (typical values, read from a chart): See the table.
- **Conditions**: With rising frequency Dk usually falls and Df usually rises. Moisture typically raises both. Temperature effects depend on material. TCDk is the temperature coefficient of Dk.
- **Exceptions / Trade-offs**:
  - Some materials have a Df peak, and some a lower Df at 1 GHz than at 1 MHz.
  - A Dk given only at 1 GHz is probably about right at 2 GHz too.
  - Frequency dependence varies by resin. Different propagation and attenuation across the spectrum can complicate wideband links.
- **How to Check**: Record frequency with Dk and Df from datasheet curves. For loss follow HSL-02. Separately estimate digital bandwidth as 0.35 / RT in GHz for 10–90% RT in ns. For RF use operating frequency.

| Laminate with this resin (resin content not stated) | Dk 1 MHz | Dk 2 GHz | Dk 5 GHz | Dk 10 GHz |
| :--- | :--- | :--- | :--- | :--- |
| Epoxy | 4.7 | 4.3 | 4.05 | 3.8 |
| Epoxy blend | 3.9 | 3.8 | 3.8 | 3.9 |
| Low-Dk/Df resin | 3.4 | 3.35 | 3.3 | 3.3 |

<!-- rule: HSL-16 -->
### Comparing Dk and Df Between Suppliers
- **Action**: Compare two laminates only with values from the same test method, frequency and resin content. For impedance take the design Dk, not the process Dk.
- **Limit / Target** (measured example): One material tested by four methods gave Df from 0.002 to 0.008.
- **Conditions**:
  - Process Dk is measured on raw material for batch control. Design Dk is measured with a stripline and is closer to what the circuit sees.
  - Many data sheets use a split post resonator (SPDR), which tests bare dielectric, or parallel plates (IPC-TM-650 2.5.5.9). Such values often do not match the effective Dk and Df of the finished board.
  - IPC has more than a dozen Dk methods. Direction in the material and weave position also change the result.
- **Exceptions / Trade-offs**: Above 10 GHz, or where loss is critical, use tests on real multilayer structures (HSL-27). Rough copper can change the signal velocity above about 20 GHz.
- **How to Check**: Put method, frequency and resin content of both candidates in one table. If one differs, the comparison is void until the supplier gives matching data.

<!-- rule: HSL-17 -->
### Glass and Filler as Material Choices
- **Action**: Look at the glass as well as the resin when you compare low-loss laminates. Keep E-glass by default. Ask for low-Dk glass (NE or L) when a lower Dk or Df, or less skew, is worth its higher price.
- **Limit / Target** (typical values of the glass alone, not of a laminate): See the table.
- **Conditions**: The glass values come from different data sheets and methods: compare NE and L with E, not NE with L.
- **Exceptions / Trade-offs**: Mineral filler lowers thermal expansion but usually raises Dk and Df. Weigh that on fast boards. Aramid fiber is lossier than glass, quartz is the least lossy.
- **How to Check**: The material offer names glass type and filler. Compare the Dk and Df of the filled and unfilled, or E-glass and low-Dk glass, version of the same resin in the loss budget.

| Property | E-glass | NE-glass | L-glass |
| :--- | :--- | :--- | :--- |
| Dk 1 / 10 GHz | 6.8 / 6.6 | 4.8 / 4.8 | 4.8 / 4.8 |
| Df 1 / 10 GHz | 0.004 / 0.0066 | 0.0015 / 0.0035 | 0.001 / 0.003 |
| CTE (ppm/°C) | 5.5 | 3.4 | 3.9 |

Resins and fibers alone at 1 MHz, read from a chart, for ranking only:

| Material | Dk | Df |
| :--- | :--- | :--- |
| Epoxy | 3.9 | 0.012 |
| BMI polyimide | 3.6 | 0.008 |
| PES | 3.4 | 0.004 |
| Cyanate ester | 3.1 | 0.004 |
| Polyallylate | 3.0 | 0.016 |
| Sycar | 2.8 | 0.0005 |
| BT, low-Dk type | 2.7 | 0.002 |
| PPE | 2.5 | 0.001 |
| PE | 2.3 | 0.0004 |
| PTFE (resin or fiber) | 2.1 | 0.0002 |
| Aramid fiber | 3.6 | 0.02 |
| Quartz fiber | 3.5 | 0.0001 |

<!-- rule: HSL-18 -->
### Hybrid Stackups
- **Action**: Where permitted by STK-25, confine expensive low-loss dielectrics to the paths between critical traces and their planes. Use FR-4 elsewhere. Have the fab review the mix before layout.
- **Limit / Target** (example values): Ten layers, 66 mil (1.68 mm). RO4350B core and matching prepreg span L1–L3, with FR-4 type below. The fab lists L3 for the L1 coplanar line and L1/L3 for the L2 stripline. It shows no local copper artwork to establish those returns. This illustrates material coverage only. Two outer routing layers with controlled impedance on L1 violate STK-11.
- **Conditions**: Different laminates can expand differently in x and y even with equal glass and resin content. Have any mix of base materials analyzed for that, above all for lead-free soldering, because stress can separate the layers. It is not usually a problem, but the sources give no safe limit. CTE values are in [laminate-selection.md](./laminate-selection.md).
- **Exceptions / Trade-offs**:
  - The mix does not always save money. That depends on quantity and laminate price, so ask for a quote of the hybrid and of the board made wholly from the better laminate.
  - Low-loss material on one side only, as in the example, makes the board unsymmetrical. Keep thicknesses and copper mirrored and ask the fab for the expected warpage: [stackup-and-materials.md](./stackup-and-materials.md).
  - A low-loss core between L1 and L2 puts a core on the outside, which adds cost and a yield risk: [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md).
- **How to Check**: Mark critical lines, verify local return copper and low-loss coverage to each reference. Check STK-10 and STK-11 separately. Record adjacent materials' x/y CTE and written fab confirmation including warpage for asymmetric builds.

<!-- rule: HSL-19 -->
### Separate Board for the Expensive Circuit
- **Action**: If only one part of a large design needs special laminate, compare the hybrid with a small separate board for that circuit, joined to a main board of ordinary material.
- **Limit / Target** (rule of thumb): Use a connector for signals between the boards. A module soldered on by its plated edge (castellated) is an option only if the signals between the boards are low-speed.
- **Conditions**: Mostly RF designs, where Dk and Df must have set values. For small designs it may not be cheaper.
- **How to Check**: Quote single-material, hybrid and two-board options including connector and assembly. For castellations verify low speed for every crossing from interface requirements and edge data. No cutoff is given. Missing speed evidence leaves eligibility unverified even without a loss budget.

<!-- rule: HSL-20 -->
### When Glass Weave Skew Matters
- **Action**: Do not route long, very fast differential pairs in a straight line parallel to the glass yarns. One trace can lie over glass and the other over resin, and then they run at different speeds.
- **Limit / Target** (rule of thumb): Take action above about 5 GT/s when a pair runs straight for more than 4 in (102 mm).
- **Conditions**: The yarns run along the length and width of the laminate, so traces at 0 and 90 degrees are exposed. The risk is highest when resin and glass differ strongly in Dk and the glass has open windows between the yarns, as styles 106 and 1080 have. The worst case is one trace centered over resin and the other over a yarn.
- **Exceptions / Trade-offs**:
  - Estimate: skew in ps = 85 × length in inches × (√Dk1 − √Dk2), with Dk1 and Dk2 seen by the two traces. Assumed example: 3.8 against 3.7 over 10 in (254 mm) gives 22 ps. The sources give no measured local Dk or skew per length.
  - Slower pairs are not immune if they are long: a simulated 2.5 Gb/s eye was already smaller at 40 ps skew, and smaller still at 80 ps. Weave skew and length mismatch share one allowance: [crosstalk-differential-and-routing.md](./crosstalk-differential-and-routing.md).
- **How to Check**: List pairs above 5 GT/s with their longest straight segment in the direction of the yarns, which is 0 or 90 degrees to the panel edge. Each one above 4 in has a measure from HSL-21.

<!-- rule: HSL-21 -->
### Measures Against Weave Skew
- **Action**: Start with the measure that costs only layout time, the zigzag. Add a material measure if the skew budget is still too small.
- **Limit / Target** (rule of thumb): The sources give no zigzag angle or pitch and no skew reduction in ps for any measure. Ask the laminate maker for skew data if the skew budget is tight.
- **Conditions**: The measures in the table can be combined.
- **How to Check**: For the zigzag, no pair segment above the limit of HSL-20 runs straight at 0 or 90 degrees to the panel edge. For a rotated image, the panel drawing shows the angle and the fab has confirmed the number of boards per panel. For a material measure, the drawing names glass style or laminate for the layers above and below the pair.

| Measure | How it helps | Price |
| :--- | :--- | :--- |
| Route the pair in a shallow zigzag to the weave | Both traces cross glass and resin equally | Routing effort only |
| Rotate the board on the panel | No trace runs in line with the yarns | Very high if fewer boards fit on the panel or a larger panel is needed |
| Spread or expanded glass, for example 1067 where 106 is used, 1086 where 1080 is used | Smaller windows, resin and glass more even; helps only partly | More than ordinary glass |
| Low-Dk glass | Smaller Dk step between resin and glass | More than E-glass |
| Low-skew laminate, resin and glass with nearly equal Dk | Dk 4.12 to 4.13 from 56 to 75 percent resin and from 2 to 10 GHz; Df 0.0053 to 0.0054 at 2 GHz, 0.0066 to 0.0070 at 10 GHz | Special laminate; frees the choice of core and prepreg |

- A balanced weave has equal yarn counts in both directions, for example 1067 (70 x 70) and 1086 (60 x 60) against 1080 (60 x 47).
- Avoid spread or expanded glass in multi-ply prepreg openings where resin must flow through the cloth to fill inner copper: [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md).

<!-- rule: HSL-22 -->
### Specifying Foil Roughness
- **Action**: Specify profile class where loss, fine lines, impedance or thin cores depend on it. For smoother than V also name the product or specify average roughness.
- **Limit / Target** (standard value, IPC-4562, confirm against the current revision): See the table. The classes do not separate the newer smooth foils, which all lie below the V limit.
- **Conditions**: For class limits obtain maximum profile per current IPC-4562, including its measurement method and face. Profile S means standard. [LPC-09](./laminate-callouts-and-construction.md) type S means reverse-treated HTE. VLP-2 denotes a supplier average of 2 µm (0.08 mil), with no averaging method stated.
- **Exceptions / Trade-offs**: Rough foil bonds better. It also needs longer etching, which makes traces more trapezoidal and shifts their impedance. BT, polyimide, cyanate ester and some filled high-Tg epoxies may need rougher or specially treated foil.
- **How to Check**: Identify metric, method, face and treatment for each value. Confirm peel on the actual resin and roughness on the bonded face (normally matte, shiny for RTF). Check subsequent treatment separately (HSL-25). Never substitute averages or Rz for a class maximum without method confirmation.

| IPC class | Maximum foil profile |
| :--- | :--- |
| S, standard | No limit stated |
| L, low profile | 10.2 µm (400 µin, 0.40 mil) |
| V, very low profile | 5.1 µm (200 µin, 0.20 mil) |
| X, no treatment or roughness | No limit stated |

<!-- rule: HSL-23 -->
### Foil Choice by Frequency
- **Action**: For loss alone keep standard foil below about 1 GHz. Above 1 GHz compare RTF or VLP. Consider the smoothest foils above 10 GHz. Frequency alone does not trigger a budget.
- **Limit / Target** (measured example, read from charts): See the table.
- **Conditions**: Skin depth reaches typical 0.5 oz average roughness Ra of about 1.2 µm (0.05 mil) near 3 GHz (HSL-05). The loss table uses Rz and tracks roughness except for TCR. Neither chart fully specifies measurement face and method. Use trends only without matching evidence (HSL-22).
- **Exceptions / Trade-offs**: Fine lines, controlled impedance and very thin cores call for low-profile foil at any frequency (HSL-22). On a very thin core the teeth of standard foil can cause an electrical failure through the dielectric: [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md). The smoothest foils cost more than RTF or VLP, and no industry class covered them when the sources were written. Ask for loss data of the exact product, and check the latest foil standard.
- **How to Check**: Record highest signal frequency and foil. For any loss calculation above 1 GHz include actual foil roughness.

Loss of 5 in (127 mm) traces on 0.5 oz foils; laminate and trace width are not stated:

| Foil (trade name) | Rz (µm / mil) | 10 GHz (dB/in) | 20 GHz (dB/in) |
| :--- | :--- | :--- | :--- |
| Rolled | 3.2 / 0.13 | 0.55 | 0.95 |
| RTC | 3.6 / 0.14 | 0.6 | 1.05 |
| AMFN | 3.8 / 0.15 | 0.6 | 1.1 |
| TCR | 4.5 / 0.18 | 0.6 | 1.0 |
| RTCHP | 5.1 / 0.20 | 0.75 | 1.3 |
| JTCSHP | 6.4 / 0.25 | 0.9 | 1.55 |

<!-- rule: HSL-24 -->
### Foil, Resin and Width Compared
- **Action**: Before you pay for one improvement, compare smoother foil, better resin and wider trace at your frequency. Use the table only for a first idea.
- **Limit / Target** (modeled example from a simulation): Single-ended stripline, 0.5 oz copper, 20 in (508 mm) long. Loss in dB/in. A, B and C are three resin systems, from highest to lowest loss, which the source does not name.
- **Conditions**: Compared with a 4 mil trace with standard foil and resin A, at 4 / 8 / 12 GHz: the smoothest foil saves 22 / 19 / 18 percent, resin C 18 / 22 / 26 percent, and a 6 mil trace 19 / 16 / 15 percent. All three together save about 56 percent.
- **Exceptions / Trade-offs**: Absolute values hold for the simulated lines only. Their dielectric thickness, impedance, Dk, Df and foil roughness are not stated, so do not calibrate a tool with the table.
- **How to Check**: Simulate your own stackup as planned and once with each of the three measures. Compare loss and extra cost in a table. For dB multiply by the length: 0.913 dB/in over 20 in is 18 dB.

| Trace | Foil | 4 GHz: A / B / C | 8 GHz: A / B / C | 12 GHz: A / B / C |
| :--- | :--- | :--- | :--- | :--- |
| 4 mil (0.10 mm) | Standard | 0.588 / 0.533 / 0.484 | 0.913 / 0.811 / 0.712 | 1.223 / 1.069 / 0.908 |
| 4 mil | RTF | 0.532 / 0.477 / 0.426 | 0.839 / 0.732 / 0.630 | 1.126 / 0.972 / 0.807 |
| 4 mil | VLP | 0.491 / 0.436 / 0.384 | 0.781 / 0.675 / 0.570 | 1.055 / 0.901 / 0.734 |
| 4 mil | EVLP | 0.459 / 0.404 / 0.351 | 0.737 / 0.631 / 0.524 | 1.001 / 0.846 / 0.678 |
| 6 mil (0.15 mm) | Standard | 0.479 / 0.424 / 0.359 | 0.765 / 0.658 / 0.536 | 1.035 / 0.880 / 0.691 |
| 6 mil | RTF | 0.437 / 0.382 / 0.318 | 0.707 / 0.601 / 0.477 | 0.964 / 0.809 / - |
| 6 mil | VLP | 0.407 / 0.352 / 0.288 | 0.665 / 0.559 / 0.435 | 0.912 / 0.757 / 0.568 |
| 6 mil | EVLP | 0.384 / 0.329 / 0.265 | 0.632 / 0.526 / 0.403 | 0.872 / 0.718 / 0.528 |

<!-- rule: HSL-25 -->
### Fab Steps That Change Loss
- **Action**: Ask the fab which oxide or oxide-alternative treatment it puts on inner copper, and agree on a smooth one for low-loss layers. A rough treatment can undo a smooth foil.
- **Limit / Target** (measured example): Same foil and FR-4 resin, effective Df at 1 GHz: 0.021 with the smoother treatment, 0.026 with the rougher one.
- **Conditions**: Ask about lamination too. Resin that is not fully cured has another Dk and Df, and moisture disturbs the cure of some high-performance resins. Inner layers should be dried before lay-up and prepreg stored properly. Etching control of width and shape changes impedance and loss.
- **Exceptions / Trade-offs**: On layers without a loss budget the fab's normal treatment is fine. The treatment also holds the resin to the inner copper. Accept a smoother one only if the fab shows that boards made with it pass reflow simulation at the real peak and cycle count: [laminate-selection.md](./laminate-selection.md).
- **How to Check**: The fab's answer names the treatment and its roughness for the low-loss layers, with the reflow result if it is smoother than normal. A loss coupon from its own process (HSL-27) confirms the budget.

<!-- rule: HSL-26 -->
### Nickel Finish on Fast Outer Traces
- **Action**: Check the loss of the surface finish before you use a finish with nickel (ENIG, ENEPIG) on open copper of fast or RF outer-layer traces, above all on differential pairs. Consider a nickel-free finish there, or cover the trace with solder mask before the finish is applied: [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md).
- **Limit / Target** (measured example): See the table. On single microstrip lines ENIG costs little. On differential pairs the same data show 3.10 dB/in for ENIG against 1.25 dB/in for OSP at 10 GHz.
- **Conditions**: ENIG and ENEPIG go on after the solder mask, so covered traces stay copper. Electroplated nickel/gold over the whole outer layer also covers the traces, masked or not. Board, trace size and finish thickness of the test are not stated. The pair values are far above the single-line values without any explanation, so treat them as a warning and test your own case.
- **Exceptions / Trade-offs**: Thin nickel hurts less than thick nickel. Finish choice and thickness are in [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md).
- **How to Check**: List fast outer nets whose traces receive the finish. With a nickel finish, each has a measured or simulated loss with that finish in its budget.

| Frequency | Bare copper (dB/in) | OSP (dB/in) | Tin-lead HASL (dB/in) | ENIG (dB/in) |
| :--- | :--- | :--- | :--- | :--- |
| 1 GHz | 0.09 | 0.10 | 0.10 | 0.10 |
| 5 GHz | 0.40 | 0.40 | 0.40 | 0.48 |
| 10 GHz | 0.80 | 0.85 | 0.89 | 0.90 |

<!-- rule: HSL-27 -->
### Insertion Loss Coupons
- **Action**: For required loss tests reserve coupon space. Specify method, layer, stimulus or frequency range, acceptance quantity, units, limit and comparison direction.
- **Limit / Target** (standard value, IPC-TM-650 2.5.5.12, confirm against the current revision): See the table.
- **Conditions**: Tests include finished copper. SET2DIL is simple and inexpensive for production stripline and microstrip, usually at 4 and 8 GHz. SPP commonly compares high and low resin builds. Impedance coupons follow [impedance-control.md](./impedance-control.md).
- **How to Check**: On the drawing specify the result and length basis. Check coupon lengths, critical width and foil. Confirm normalization, slope units, sign convention and fitting or averaging rules from the agreed procedure. Leave missing criteria unverified. Do not assume physical length is the divisor.

| Method | Coupon length | Instrument and stimulus | Quantity to specify and check | Use |
| :--- | :--- | :--- | :--- | :--- |
| EBW | over 5 cm (2 in) | TDR, spectrum chosen for the purpose | Maximum slope for this coupon and stimulus | Board fabrication test |
| RIE | 1.25 and 20.32 cm (0.5 and 8 in), or as specified | TDR or VNA, 250 ps or as specified | Averaged loss in dB from the specified pair | Board fabrication test |
| SPP | 3.0 and 10.0 cm (1.2 and 3.9 in) | Screen each trace by forward and backward TDR. Only if similar, proceed to TDT at 11 to 35 ps | Insertion loss versus frequency from the ratio of long and short trace TDT responses (7 cm or 2.76 in difference). Also Dk, Df and impedance | Material qualification, models |
| SET2DIL | 4 in (10.2 cm), effective 8 in (20.32 cm) | TDR/TDT, 11 to 35 ps | Differential insertion loss from SDD21 versus frequency. Specify loss over the effective path or the method's normalized result | Fabrication qualification and test |
| FD | 20.32 cm (8 in) or as specified | VNA or TDT, 300 kHz to 10 GHz or as specified | Loss fit and slope over specified band for stated path or normalization | Fabrication test, design guides |

<!-- rule: HSL-28 -->
### Reading an Eye Diagram Back to the Material
- **Action**: When a simulated or measured eye is poor, find its symptom in the table and check that cause first.
- **Conditions**: Height of the opening, thickness of the crossing lines and slope of the edges point to different causes.
- **Exceptions / Trade-offs**: Jitter has several causes, and the material is only one of them. Noise closes the eye as well: [critical-length-reflections-and-noise.md](./critical-length-reflections-and-noise.md).
- **How to Check**: Change only the suspected input in the simulation (Df, length, skew). If the eye does not open, the cause lies elsewhere.

| Symptom | Likely material cause | Go to |
| :--- | :--- | :--- |
| Opening too low, amplitude lost | Attenuation: Df, frequency, length, copper | HSL-04 to HSL-07 |
| Slow edges | Loss of the high frequencies | HSL-04, HSL-23 |
| Wide crossing (jitter) | Small areas of different Dk along the line, as from the glass weave | HSL-20 |
| The halves of a pair are no longer equal and opposite | Skew | HSL-20, HSL-21 |

## Common Pitfalls, Myths & Trade-offs

<!-- rule: HSL-29 -->
### Myth: The Dk of FR-4 Is 4.7
- **Action**: Do not use 4.7 for impedance or delay. Use the Dk of the real construction at the signal's frequency, or about 4 for a first estimate.
- **Limit / Target** (typical values): The 4.7 belongs to thick laminate with 38.8 percent resin at 1 MHz. Multilayer boards have about 55 percent resin, and at 1 GHz and above their Dk is about 4. PCB materials typically lie between 3.5 and 4.3, more expensive ones go lower (HSL-12).
- **Conditions**: Calculate ordinary logic at 1 to 2 GHz, very fast data paths higher.
- **Exceptions / Trade-offs**: One source uses 3.7 for the velocity in most high-Tg FR-4 multilayers, and 3.5 for a low-loss grade, but about 4 elsewhere. Thin, resin-rich openings really are that low (HSL-13). Do not design with older curves that show 4.2 to 4.6 at 500 MHz without resin content (read from a chart).
- **How to Check**: Search solver files, calculators and the CAD stackup for 4.7 and for other values without a frequency. Replace them with values from HSL-13 or the supplier.

<!-- rule: HSL-30 -->
### Myth: The Lowest Df Is the Best Material
- **Action**: Choose the laminate that meets the budget with margin, not the one with the lowest Dk or Df.
- **Conditions**: Price and processing trouble rise as Df falls. The copper loss stays, so on narrow traces the total falls by much less than Df: in the 5 mil (0.13 mm) line of HSL-07 (chart), Df 0.002 instead of 0.005 saves only about 20 percent.
- **Exceptions / Trade-offs**: A lower Dk does not cure crosstalk by itself: [crosstalk-differential-and-routing.md](./crosstalk-differential-and-routing.md). It helps loss only with its square root (HSL-04). Dk 3.4 instead of 4.0 saves about 8 percent of the dielectric loss at equal Df.
- **How to Check**: Put the next cheaper class into the loss budget. If the budget still closes, the more expensive laminate needs another reason in writing.

<!-- rule: HSL-31 -->
### Myth: Loss and Weave Concern Only RF Boards
- **Action**: Choose laminate, foil and glass for fast digital boards as carefully as an RF designer does. Put copper loss, dielectric loss and weave on the stackup review list of every board that passes a limit in HSL-01 or HSL-20.
- **Conditions**: None of the three mattered for digital products around the year 2000. By 2014 routers were in development with signals up to 32 Gb/s. For very fast backplanes, up to 28 Gb/s, control weave and foil roughness as well as the holes.
- **How to Check**: The stackup review of such a board has a written answer for each of the three: Df and class, foil and treatment, glass style and pair direction.

## Related Topics

- [laminate-selection.md](./laminate-selection.md): lead-free suitability, moisture, CTE.
- [laminate-callouts-and-construction.md](./laminate-callouts-and-construction.md): callout, glass styles, resin content, foil types.
- [stackup-and-materials.md](./stackup-and-materials.md): layer order, what the fab may choose.
- [hdi-build-up-materials-and-via-formation.md](./hdi-build-up-materials-and-via-formation.md): build-up films, resin-coated foil.
- [flex-materials-and-coverlay.md](./flex-materials-and-coverlay.md): Dk and Df of flex films, adhesives and coverlay.
- [impedance-control.md](./impedance-control.md): trace width, impedance coupons.
- [critical-length-reflections-and-noise.md](./critical-length-reflections-and-noise.md): rise time, delay, noise budget.
- [crosstalk-differential-and-routing.md](./crosstalk-differential-and-routing.md): pair spacing, symmetry, mismatch limit.
- [vias-padstacks-and-hdi.md](./vias-padstacks-and-hdi.md): low-loss vias, stubs, backdrilling.
- [surface-finish-and-solder-mask.md](./surface-finish-and-solder-mask.md): finish choice, nickel thickness.
- [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md): DC resistance.

## Not Covered Here

- USB 3.x and SuperSpeed: the sources give nothing. Use the interface specification and the IC vendor's hardware design guide.
- For PCI Express, use the general loss budget above and pair methods in [crosstalk-differential-and-routing.md](./crosstalk-differential-and-routing.md). Get generation-specific limits, lane skew, AC capacitor position, reference clock and length from the interface specification and IC vendor’s guide.
- Millimeter-wave boards (24/77 GHz): the sources only name RF laminates to start from (HSL-08) and say that some antennas, such as for 77 GHz radar, need a plane under them ([placement-and-floorplanning.md](./placement-and-floorplanning.md)). Loss, launch, via and tolerance data are missing. Use the radar or radio IC's hardware design guide and the laminate maker's design data.
- No numbers in the sources: budget frequency from a data rate, skew per length for a glass style, zigzag angle or pitch, Dk and Df shifts of rigid laminates with moisture and temperature. For polyimide flex film see [flex-materials-and-coverlay.md](./flex-materials-and-coverlay.md). Use the interface specification and the laminate maker's data.

## Quick Review Checklist

- [ ] Budget whole paths including daughter cards and backplane when required by the project, when length in inches > 100 × RT in ns, or when length exceeds about 10 in (254 mm) and either rate > 1 Gbps or frequency > 1 GHz (HSL-01)
- [ ] Sum packages, vias, connectors and traces within allowance at the specified frequency. Frequency conflicts leave compliance unverified. Only if no frequency is specified use 0.35 / RT in GHz with 10–90% RT in ns (HSL-02)
- [ ] Links above 15 dB have pre-emphasis and equalization, or a part maker's loss limit that covers them; above 18 dB always that limit; each has a simulation with crosstalk and reflections (HSL-03)
- [ ] Dielectric and conductor loss are calculated separately, with Dk and Df at the budget frequency (HSL-04, HSL-05)
- [ ] The first loss measure fits its side of the crossover frequency, or a note says why not (HSL-06)
- [ ] A laminate other than FR-4 is backed by an FR-4 loss budget or line width that failed, or by a written thermal or other need (HSL-08)
- [ ] Where a loss budget or a loss class sets the laminate, the material note gives Df range, frequency, resin content or construction, and test method (HSL-10)
- [ ] The loss budget uses data of the laminate on the drawing; dicy data are not used for phenolic FR-4 (HSL-11)
- [ ] Each dielectric opening has its own Dk for its construction and resin content (HSL-13, HSL-14)
- [ ] Laminates are compared at the same test method, frequency and resin content, and impedance uses the design Dk (HSL-16)
- [ ] In a hybrid stackup, every dielectric between a low-loss line and its reference planes is the low-loss type, the x/y CTE of the mix was analyzed, and the fab has confirmed the mix in writing, with the expected warpage of an unsymmetrical build (HSL-18)
- [ ] No pair above about 5 GT/s runs straight along the weave for more than 4 in (102 mm) without a measure against skew (HSL-20, HSL-21)
- [ ] Where loss, fine lines, impedance or thin cores depend on profile, specify class and verify metric, measurement method, face and treatment. For smoother than V give average roughness or product name. Never substitute averages or Rz for maxima without method confirmation (HSL-22)
- [ ] Loss calculations above 1 GHz include chosen foil roughness (HSL-23)
- [ ] The fab has named its inner copper treatment for the low-loss layers, and a smoother one than normal has passed reflow simulation (HSL-25)
- [ ] Fast outer traces with a nickel finish on their copper have a loss figure for that finish (HSL-26)
- [ ] For required loss tests verify coupon, method, layer, stimulus or frequency range, quantity, units, limit, comparison direction and length basis. Confirm sign, normalization and applicable fitting or averaging rules. Leave missing criteria unverified (HSL-27)
- [ ] No calculation uses Dk 4.7 for FR-4, or a Dk without a frequency (HSL-29)
