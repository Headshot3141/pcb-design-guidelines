# Critical Length, Reflections and Noise Budget

## When to Read This

- You must decide which nets need transmission line rules.
- You see ringing, overshoot or false clocking, or want to predict it.
- You need a noise budget that sets limits for crosstalk, reflections and ripple.
- You choose an IC for a wide bus, or a quiet output glitches when others switch.

Where to start:
- Which nets are long: CRL-01, CRL-04, CRL-05, then CRL-08.
- Ringing on a prototype or in simulation: CRL-12 to CRL-15.
- Noise budget for a logic family: CRL-16 to CRL-20.
- Wide buses, ground bounce, package choice: CRL-22 to CRL-28.

Terms: RT = rise or fall time, whichever is shorter (ns). TD = one-way delay from transmitter pin to receiver pin (ns). Edge length = RT × signal speed, the length of board the edge occupies; also called transition electrical length (TEL). Electrically long = the line must be treated as a transmission line. Critical length = the length above which a net is electrically long; in crosstalk work it means something else (CRL-07). Z0 = characteristic impedance (Ω). SSN = simultaneous switching noise: ground and Vcc bounce.

## Core Rules & Quantitative Guidelines

<!-- rule: CRL-01 -->
### Fastest Edge of Every Net
- **Action**: Find every driver's fastest data sheet edge before planning routing, including clocks, data and resets. Ignore clock frequency.
- **Limit / Target** (rule of thumb): Only digital board traces near 6 in/ns with edges ≥5 ns and lengths ≤5 in (127 mm) can skip the electrical length check. Otherwise use CRL-04 for digital board traces and CRL-07 for cables or RF.
- **Conditions**: Record the thresholds. ECL and GaAs often specify 20–80% instead of 10–90%. Keep the stated definition for edge screening. Bandwidth needs 10–90% (CRL-02).
- **Exceptions / Trade-offs**:
  - Take the fastest edge the part can produce, not that of one measured sample. The falling edge is usually the faster one.
  - Compare logic families by slew rate (V/ns): 1 ns for a 5 V swing is much faster than 1 ns for 1 V.
  - Parasitic inductance and capacitance of packages, traces, vias and connectors hardly show at 10 ns. They matter much more below 2 ns. Many parts now switch in less than 0.1 ns.
  - Most noise grows in proportion to length and to 1 / rise time, so a harmless connection can fail with a faster part.
- **How to Check**: Each net or class lists fastest edge, definition and source.

<!-- rule: CRL-02 -->
### Signal Bandwidth From Rise Time
- **Action**: Estimate bandwidth for material data, plane resonance or wavelength. With only 20–80%, request 10–90% timing or derive it from the fastest applicable waveform. Without either, mark bandwidth `unverified`. No fixed conversion is given.
- **Limit / Target** (rule of thumb): BW = 0.35 / RT. BW is the highest significant sine wave frequency (GHz), RT the 10 to 90 percent rise time (ns). Examples: 10 ns gives 35 MHz, 1 ns 350 MHz, 0.35 ns 1 GHz.
- **Conditions**: Above roughly 300 MHz, an edge of about 1.2 ns, trace loss can be seen. Budget loss when the project requires it or either HSL-01 trigger applies in [high-speed-materials-and-loss.md](./high-speed-materials-and-loss.md).
- **How to Check**: Record the bandwidth estimate separately from the specified loss test frequency. For a loss budget follow HSL-02.

<!-- rule: CRL-03 -->
### Propagation Delay and Speed
- **Action**: Convert between length and delay with the speed in the board's dielectric, not in air. Use 6 in/ns (152 mm/ns) for a quick estimate and the formula with the real Dk for a delay budget.
- **Limit / Target** (physical limit): v = c / √Dk and t_pd = 85 × √Dk. v = signal speed (in/ns), c = 11.8 in/ns (300 mm/ns), t_pd = delay per length (ps/in; use 33.4 instead of 85 for ps/cm), Dk = relative dielectric constant. Dk 4 gives 5.9 in/ns and 170 ps/in (67 ps/cm).
- **Conditions**: For stripline, and for traces buried at least 5 mil (0.13 mm) below the surface, use the Dk of the board material. For surface microstrip use the lower effective Dk, because part of the field is in air. Dk values by material are in [high-speed-materials-and-loss.md](./high-speed-materials-and-loss.md).
- **Exceptions / Trade-offs**:
  - The formula ignores loads. It holds only while the line's own capacitance is greater than that of the loads on it. Otherwise take t_pd = √(L × C) with the load capacitance added to C (L and C per unit length). Example: a 50 Ω line with 3.5 pF/in (1.4 pF/cm) slows from about 175 to about 270 ps/in with one 5 pF input per inch.
  - Estimates of 150 ps/in (59 ps/cm) and 6 in/ns (167 ps/in) are both in use. The first fits surface microstrip only.
- **How to Check**: Example: 10 in (254 mm) of stripline at Dk 4 has 1.7 ns of delay. A tool or spreadsheet that gives about 0.85 ns uses the speed in air.

Measured on one eight-layer FR-4 board:

| Layer type | Delay | Effective Dk |
| :--- | :--- | :--- |
| Surface microstrip | 154 ps/in (61 ps/cm) | 3.33 |
| Buried microstrip | 167 ps/in (66 ps/cm) | 3.87 |
| Stripline | 171 ps/in (67 ps/cm) | 4.05 |

<!-- rule: CRL-04 -->
### Critical Length: 1 to 1.5 Inches per Nanosecond
- **Action**: Compare routed length with the fastest edge. Between the short and long ranges, including the upper boundary, treat as long or simulate with a transmission line model.
- **Limit / Target** (rule of thumb): Short: length ≤ 1 in/ns × RT (25.4 mm/ns × RT). Long: length > 1.5 in/ns × RT (38.1 mm/ns × RT). The upper limit is the same as RT < 4 × TD, or a length above a quarter of the edge length.
- **Conditions**: Distances assume FR-4 or similar near 6 in/ns. At other board speeds use 1/6 and 1/4 of actual edge length (speed × RT), with ECL long above 1/6. For cables use CRL-07. The limit is about reflections only. Noise from inductance has its own limit (CRL-06), and so has emission ([emc-emi-and-esd.md](./emc-emi-and-esd.md)).
- **Exceptions / Trade-offs**:
  - Three sources agree on the upper limit: a delay of a quarter of the rise time, which is a quarter of the edge length. A tenth of the wavelength at 0.35 / RT gives nearly the same (1.7 in/ns). A fourth source sets 1 in per ns as the longest unterminated line, and published fractions run from 1/3 to 1/10 of the edge. It is a transition, not a hard limit, hence the range.
  - A quarter of the edge length was tested on 5 V CMOS. Its author says it does not hold for ECL. Default for ECL: long above 1 in per ns.
  - Short does not mean clean. A simulated 1 in (25 mm) line with a 1 ns, 3.3 V driver still rang to about 0.95 V below ground (CRL-12). For strong drivers and clock, strobe or reset inputs, check the overshoot against CRL-14 even below the limit.
- **How to Check**: Report net length and fastest edge. Example: 1 ns and 3 in (76 mm) gives TD = 0.5 ns and 4 × TD = 2 ns, more than 1 ns, so the net is long.

Use your part's data sheet. These are older typical or fastest values. For ECL use the short column as the long threshold.

| Fastest edge | Families in this range | Edge length (TEL) | Short up to (1/6 TEL) | Long above (1/4 TEL) |
| :--- | :--- | :--- | :--- | :--- |
| 10 ns | - | 60 in (1.5 m) | 10 in (254 mm) | 15 in (381 mm) |
| 5 ns | Standard TTL | 30 in (762 mm) | 5 in (127 mm) | 7.5 in (191 mm) |
| 2 ns | 5 V CMOS | 12 in (305 mm) | 2 in (51 mm) | 3 in (76 mm) |
| 1 ns | FTTL (1.2), HSTL (class I 1.5, II 1.3, III 1.0) | 6 in (152 mm) | 1 in (25 mm) | 1.5 in (38 mm) |
| 0.5 ns | 3.3 V CMOS, BTL, 100K ECL, HSTL class IV (0.6) | 3 in (76 mm) | 0.5 in (13 mm) | 0.75 in (19 mm) |
| 0.3 ns | LVDS, PECL, GaAs; 10K ECL (listed as 0.3 and as 2.5) | 1.8 in (46 mm) | 0.3 in (7.6 mm) | 0.45 in (11 mm) |
| 0.2 ns | 2.5 V and 1.8 V CMOS, GTL, LVPECL, OC-48 parts; GTL+ (listed as 0.2 and as 0.3) | 1.2 in (30 mm) | 0.2 in (5 mm) | 0.3 in (7.6 mm) |
| 0.05 ns | OC-192 parts, PCI Express (0.06) | 0.3 in (7.6 mm) | 50 mil (1.3 mm) | 75 mil (1.9 mm) |

At 0.05 ns everything in the path is long, including the package wires from die to pin.

<!-- rule: CRL-05 -->
### Three Regimes of an Interconnect
- **Action**: Classify electrical length first (CRL-04). Only short nets can qualify as transparent. Treat reflection ringing as long (CRL-08).
- **Limit / Target** (rule of thumb): See the table.
- **Conditions**: For FR-4 at 6 in/ns (152 mm/ns). Rescale only the inductive boundary with CRL-06 for conditions other than simple wires without a plane, 50 mA step and 50 mV allowance.
- **Exceptions / Trade-offs**: Short nets permit lumped R, L and C models but can generate switching noise. Long nets need transmission line models and may need termination (CRL-08).
- **How to Check**: Record each class's regime and each long line's structure and termination decision. At 1 ns, 1.25 in (31.75 mm) falls in the transition interval. Treat it as long or simulate it. For ECL treat it as long.

| Regime | Length | What layout must do |
| :--- | :--- | :--- |
| Transparent | Electrically short and below the CRL-06 boundary (normally 50 mil/ns × RT or 1.27 mm/ns × RT) | Connectivity suffices for this check |
| Short, but not transparent | Electrically short and at or above that boundary, up to 1 in/ns × RT (25.4 mm/ns × RT) | Minimize inductance with short paths and continuous returns |
| Transition between short and long (non-ECL only) | Above 1 through 1.5 in/ns × RT (25.4 to 38.1 mm/ns × RT) | Treat as long or simulate with a transmission line model (CRL-04) |
| Long | Above 1.5 in/ns × RT, or above 1 in/ns × RT for ECL | Uniform impedance, planned topology, termination or proof none is needed |

<!-- rule: CRL-06 -->
### Length Limit From Inductive Switching Noise
- **Action**: For a wire, lead or trace without an adjacent wide plane, calculate inductive noise and the length boundary.
- **Limit / Target** (physical limit for the formula, rule of thumb for the constant): ΔV = L_len × Len × ΔI / RT, so Len < (ΔV_max / ΔI) × RT / L_len. With 20 nH/in, 50 mA and 50 mV: Len (in) < 0.05 × RT (ns).
- **Conditions**: ΔV = noise and ΔV_max = allowed noise (mV). L_len = inductance per length (nH/in): about 20 (0.8 nH/mm) for simple wires, about 10 (0.4 nH/mm) for a 50 Ω line. Len = length (in). ΔI = current step (mA). If several signals share the conductor, for example as their return, ΔI is the sum of all that switch together. RT = time of the current change (ns).
- **Exceptions / Trade-offs**: This is an inductance limit. Do not mix it with the delay limit in CRL-04. The standard constant is conservative. Noise that arrives when the circuit is not sensitive may also be harmless.
- **How to Check**: Stay strictly below these 50 mV boundaries. At 200 ns, 10 in (254 mm) for 50 mA or 1 in (25.4 mm) for 500 mA. At 100 ns and 50 mA, 5 in (127 mm).

<!-- rule: CRL-07 -->
### Other Length Limits and When They Apply
- **Action**: Use CRL-04 for digital nets on a board. Use another published limit only in the case the table names, and convert any rule given in inches or megahertz back to a rise time first.
- **Limit / Target** (rule of thumb): See the table.
- **Conditions**: Wavelength in the board: λ (mm) = 300 / (f × √Dk), with f in GHz. At Dk 4, 1 GHz gives 150 mm (5.9 in).
- **Exceptions / Trade-offs**: For RF lines between λ/10 and λ/5 the sources do not agree. Default: match the line.
- **How to Check**: Each length limit in the design rules names its case from the table and the rise time or frequency behind it. A bare "keep under 1 ft" fails.

| Case | Limit | Remark |
| :--- | :--- | :--- |
| RF line, one frequency | Electrically short below λ/10. Match above λ/5: 30 mm (1.2 in) at 1 GHz in FR-4 | Match by trace dimensions, no resistor |
| Cable or wire | Transmission line above 1/10 of the edge length in its insulation. Example: 1 ns in PVC (Dk 3) has an edge length of 6.8 in, limit 0.68 in (17 mm) | Stricter than for traces, because cables act as antennas |
| Candidates for a termination review | Edge faster than about 5 ns and longer than 1 in (25 mm) | Screening only. For edges below 1 ns use CRL-04, which is stricter |
| Parallel run at which backward crosstalk stops growing | About half the edge length, 3 in (76 mm) per ns | Also called "critical length". A second value and the use are in [crosstalk-differential-and-routing.md](./crosstalk-differential-and-routing.md) |
| General rule "terminate above 1 ft (305 mm)" | Fits only edges of about 8 ns or slower | Superseded by CRL-04 |
| "Above 25 MHz" for boards, "above 50 MHz" for flex | None | A clock frequency says nothing about the edge |

<!-- rule: CRL-08 -->
### What a Long Net Needs
- **Action**: Give every electrically long net controlled impedance, planned topology and termination. Omit termination only if simulation with the real driver and topology plus a complete noise budget show that reflections fit and receiver peaks meet CRL-14. Investigate short nets that ring (CRL-13). If reflections cause the ringing, treat the net as long (TLN-01).
- **Limit / Target** (rule of thumb): Ringing may be insignificant if one of these holds: the driver's output impedance is close to Z0; RT is 6 × TD or longer (default; 4 × TD only if a simulation of the net confirms it, see CRL-04); or the ringing falls where no receiver looks at the input.
- **Conditions**: The third case is not for clocks, strobes, resets and other inputs that act on an edge. No case excuses overshoot beyond CRL-14. Check this even at 6 × TD: the simulated 1 ns, 1 in (25 mm) line of CRL-04 is at that limit and still rang to about 0.95 V below ground. Also terminate any digital signal that goes to a cable leaving the shielded enclosure, whatever its length on the board.
- **Exceptions / Trade-offs**:
  - Most small microcontroller boards need no controlled impedance, no termination and no special routing against reflections. The return path still counts (CRL-05). Do not make every trace 50 Ω by habit.
  - Ringing depends on more than length: rise time, driver impedance, Z0 and its uniformity, topology, receiver impedance and noise margin. It appears when short edge, long line, low driver impedance and high receiver impedance come together.
  - A length limit of 0.5 in (13 mm) also cuts the ringing of 1 ns drivers (CRL-12), but is practical only for a few planned nets.
- **How to Check**: Every digital net that CRL-04 calls long has a termination or a filed simulation, and every digital signal to a cable leaving the shielded enclosure has a termination. RF lines are matched by their dimensions instead (CRL-07). Types and values: [transmission-lines-and-terminations.md](./transmission-lines-and-terminations.md). Widths: [impedance-control.md](./impedance-control.md).

<!-- rule: CRL-09 -->
### Longest Line From the Delay Budget
- **Action**: Set the longest line from the total delay the timing allows, minus the logic delay. Keep fast chip-to-chip lines short.
- **Limit / Target** (physical limit): Len_max = (T_total − T_logic) / t_pd, with T_total = allowed total delay, T_logic = delay of the circuits, and t_pd from CRL-03, all in the same time unit. Example: 3.0 ns total and 2.0 ns logic leave 1.0 ns, which at 0.17 ns/in is 5.9 in (149 mm).
- **Conditions**: Line delay can be as large as circuit delay, so count both. Use the slowest layer the net may take.
- **Exceptions / Trade-offs**: A trace on an inner layer is slower than on the surface. One source shortens a critical length by 22 percent (factor 0.78) for a microstrip that becomes embedded. The measured delays in CRL-03 give only 8 to 10 percent. Default: calculate with the delay of the real layer. If the layer is not known yet, use the stripline delay.
- **How to Check**: Compare the routed length of each timing-critical net with Len_max. Length matching and detours: [crosstalk-differential-and-routing.md](./crosstalk-differential-and-routing.md).

<!-- rule: CRL-10 -->
### Size and Sign of a Reflection
- **Action**: Calculate the reflection at each impedance change. Where a mismatch cannot be avoided but can be steered, make the downstream impedance equal to or higher than the upstream one.
- **Limit / Target** (physical limit): Reflection in percent of the arriving voltage = 100 × (Z2 − Z1) / (Z2 + Z1). Z1 is the impedance the wave leaves, Z2 the one it enters (Ω).
- **Conditions**: The signal that continues is changed by the reflected part. At an open end, such as a high-impedance input, all of it reflects and the voltage doubles. At a short circuit it reflects inverted and the voltage is zero. At the driver a returning wave usually reflects inverted, because the driver impedance is below Z0.
- **Exceptions / Trade-offs**:
  - A positive reflection (Z2 higher, called overshoot here) adds to the edge and leaves the logic level intact. It is usually harmless, but not if the total exceeds the input rating (CRL-14).
  - A negative reflection (undershoot, also called ring-back) takes away from the level, on rising and falling edges alike. It always costs noise margin.
- **How to Check**: Examples: 50 Ω into 70 Ω gives +17 percent, 50 into 30 Ω −25 percent, 50 into 55 Ω +5 percent. Keep the sign for waveforms. Multiply the fraction by incident voltage for the local reflection. Budget the combined unwanted receiver error once (CRL-18).

<!-- rule: CRL-11 -->
### Voltage Launched Into a Line
- **Action**: Calculate the first voltage step from the driver and the line, then double it for an unterminated end. If the result exceeds the input limits, change the termination or the driver.
- **Limit / Target** (physical limit): V_launch = V × Z0 / (Z_out + Z0). V = open-circuit voltage of the driver, Z_out = its output impedance (Ω). Peak at an open end = 2 × V_launch.
- **Conditions**: The load has no influence on the first step. The driver sees only the line until the reflection returns, one round trip later. The peak is reached in full on a line as long as the edge, in one example already at half the edge length (CRL-12).
- **Exceptions / Trade-offs**: The lower Z_out is against Z0, the higher the peak. Older typical values: HSTL 20, 11, 9 and 7.7 Ω (classes I to IV); ECL, PECL and LVPECL 4 Ω; GTL and GTLP 16 Ω; LVTTL 90 and 36 Ω; PCI 22 Ω; SSTL_2 96 Ω (class 1) and 32 Ω (class 2); CMOS about 20 Ω; LVDS high. Take the real value from the data sheet or driver model.
- **How to Check**: Example: 5 V CMOS with 25 Ω into 50 Ω launches 3.3 V and shows about 6.7 V at an open end, above the limit of 5.7 V in CRL-14.

<!-- rule: CRL-12 -->
### How Much a Line Rings
- **Action**: Use the table to judge how strongly an unterminated net will ring before you simulate it. Slow the edge or shorten the net if the overshoot is too large. Terminate the nets that can be neither slower nor shorter.
- **Limit / Target** (measured and simulated examples, read from charts, approximate): See the table.
- **Conditions**: Point-to-point nets with a high-impedance receiver, no termination, and a driver whose output impedance is well below the line impedance: 10 Ω in the 2 V set, about 25 Ω in the 5 V set, not stated for the 3.3 V sets. A driver close to the line impedance rings much less.
- **Exceptions / Trade-offs**:
  - In the 5 V example, shortening the line from 1.3 edge lengths to half of one changed nothing: the voltage still had time to double. In the 2 V simulation, half an edge length already lowered the peak from 3.3 V to 2.8 V. Count on a clear gain only near a quarter of the edge length.
  - Length divided by rise time does not settle it alone. At 1 in per ns the 5 ns driver was clean and the 1 ns driver was not. The output impedance of the driver counts too: the lower it is against Z0, the stronger the ringing.
  - In a measurement with a microcontroller output, ringing grew as the wire went from 4 to 11 to 18 in (102, 279, 457 mm).
- **How to Check**: Simulate the worst net of each class. If the overshoot is far below the table row with the same length per rise time, check the driver's output impedance first. If that does not explain it, suspect a driver model that is too slow or an input model that clamps (CRL-15).

| Case | Length per rise time | Peak at the receiver |
| :--- | :--- | :--- |
| 2 V step, 10 Ω source, RT = TD | about 6 in/ns | 3.3 V |
| Same, RT = 2 × TD | about 3 in/ns | 2.8 V |
| Same, RT = 4 × TD | about 1.5 in/ns | 2.05 V, almost no overshoot |
| 5 V CMOS, 1.5 ns falling edge, 50 Ω, 12 in (305 mm) | 8 in/ns | −2.4 V |
| Same, 4.5 in (114 mm) | 3 in/ns | −2.4 V |
| Same, 2.25 in (57 mm) | 1.5 in/ns | −1.4 V |
| 3.3 V falling edge, 1 ns, 5 in (127 mm) | 5 in/ns | −2.1 V |
| Same, 1 in (25 mm) | 1 in/ns | −0.95 V |
| Same, 0.5 in (13 mm) | 0.5 in/ns | −0.55 V |
| 3.3 V falling edge, 2.5 ns, 5 in (127 mm) | 2 in/ns | −1.3 V |
| Same, 5 ns and 10 ns | 1 and 0.5 in/ns | clean |

<!-- rule: CRL-13 -->
### Finding the Cause of Ringing
- **Action**: Before you add a termination to cure ringing, compare the ringing period with the delay of the line. If they do not fit, do not decide by the period alone: simulate the net, or slow the edge or add a series resistor as a test. Look for another source, such as crosstalk, if this shows that reflections are not the cause.
- **Limit / Target** (physical limit): Period of reflection ringing = 4 × TD. Example: a 6 in (152 mm) trace has TD of 1 ns and rings with a period of 4 ns (250 MHz).
- **Conditions**: Low-impedance transmitter and high-impedance receiver. The noise looks like a damped sine wave. With a typical CMOS output of about 20 Ω it lasts 1 to 3 cycles.
- **Exceptions / Trade-offs**:
  - Crosstalk, including within an IC or module, can resemble ringing. One source calls for termination whenever ringing appears. When the period fits or a simulation or test confirms reflections, apply CRL-08, including its default to terminate.
  - A longer period does not rule out reflections. In one simulation with a 1 ns driver (read from chart, approximate) a 5 in (127 mm) line rang at about 5 ns instead of 3.3 ns, and a 1 in (25 mm) line at about 2.2 ns instead of 0.67 ns.
  - One source says that an electrically short line shows no ringing from reflections. That 1 in line did, although CRL-04 calls it short. So a short line is only a hint to look for other sources as well.
- **How to Check**: Measure the period at the receiver pin, divide by 4 and by the delay per length. A result close to the length of the line fits reflections. Any other result leaves the cause open, and the simulation or test is then on file. On a short line the result comes out too long even with reflections: about 3 in (76 mm) for the 1 in line.

<!-- rule: CRL-14 -->
### Input Voltage Limits
- **Action**: Keep the sum of signal, reflections, crosstalk, bounce and other noise at every input within the range in which its diodes stay off. Do not count on the input diodes as clamps.
- **Limit / Target** (physical limit): At most Vdd + 0.3 V and at least Vss − 0.3 V for inputs with Schottky protection diodes. 0.7 V instead of 0.3 V only if the part has nothing but its parasitic silicon junctions, for example 5 V CMOS: +5.7 V and −0.7 V. Default if the type is unknown: 0.3 V. A tighter input rating in the data sheet applies first.
- **Conditions**: One edge is enough. The failure does not depend on the clock rate and can hit a net that switches once a day.
- **Exceptions / Trade-offs**:
  - A conducting junction injects current into the substrate. It can disturb a neighboring input or another logic state, or fire a parasitic four-layer switch that shorts the supply and destroys the part.
  - One source accepts −1.4 V on "most CMOS" at a quarter of the edge length. This is beyond both limits, so do not use it as one.
  - Some fast buses require parts with input protection diodes: [transmission-lines-and-terminations.md](./transmission-lines-and-terminations.md). That is a part requirement. It does not raise the limit.
- **How to Check**: In simulation, or with a probe at the receiver pin, the highest and lowest voltage over all edges stay inside the limits.

<!-- rule: CRL-15 -->
### Judging a Waveform
- **Action**: Judge a net at the receiver pin, not at the driver. In a transient simulation of reflections, replace each receiver by its input capacitance, so that its diodes cannot hide the overshoot.
- **Limit / Target** (physical limit): After the first crossing the signal must not return into the region between VIL and VIH. Above VIH a high is guaranteed, below VIL a low, and between them the state is undefined.
- **Conditions**: Look for false crossings, overshoot, undershoot, ringing, delay error and crosstalk. A signal that moves back across the threshold can clock twice.
- **Exceptions / Trade-offs**: The waveform at the driver often looks bad on a net that works well. Example of a hidden problem: a 5 V clock net with stubs showed peaks of about 6 to 7 V with gate models (read from chart), but +10 V and −7 V with plain capacitances.
- **How to Check**: Plot the receiver waveform with VIL, VIH and the limits of CRL-14 drawn in. The setup lists the receiver as a capacitance or states why not.

<!-- rule: CRL-16 -->
### Voltage and Timing Window per Logic Family
- **Action**: Before layout, write down for each logic family and type of path which voltages and arrival times the input accepts, plus the rise and fall times. Divide the voltage window among the noise sources and the time window among the delays. Derive spacing, length, impedance and ripple rules from these shares.
- **Conditions**: Voltage window: reflections, crosstalk, Vcc and ground bounce, supply ripple. Time window: trace delay and the spread of delay in the ICs. The ends of the voltage window are the limits in CRL-14.
- **Exceptions / Trade-offs**:
  - Example for 5 V CMOS: highest input +5.7 V, lowest logic 1 +4.2 V, highest logic 0 +0.8 V, lowest input −0.7 V. This is one source's example. Input thresholds of other parts differ (CRL-17), so take them from the data sheet.
  - Digital, RF and analog lines follow the same rules for reflections, loss and outside noise. Only the tolerance differs. Digital drivers send more than the receiver needs, so much noise is tolerable. RF receivers see very small signals and need protection from noise sources, and wide bands need even gain and speed. Analog and video carry the information in the waveform itself, so keep distortion low.
- **How to Check**: Each net class has a table with voltage window, time window and the share of every source. A limit such as "crosstalk under 10 percent" points to a line in it.

<!-- rule: CRL-17 -->
### Noise Margin From Data Sheet Levels
- **Action**: Calculate the noise margin of each logic family from the levels in its data sheet and use the smaller of the two values. Use the largest swing for crosstalk and to determine the worst incident voltage from the actual launch and path (CRL-10).
- **Limit / Target** (physical limit): Logic 1 margin = VOHmin − VIHmin. Logic 0 margin = VILmax − VOLmax. Largest swing = VOHmax − VOLmin.
- **Conditions**: VOHmin and VOLmax are the driver's worst levels at rated load. VIHmin and VILmax are the input levels that are always recognized. VOHmax and VOLmin are the driver's best levels. Example, 10K ECL: −0.96 − (−1.105) = 0.145 V for logic 1; −1.475 − (−1.65) = 0.175 V for logic 0; swing −0.81 − (−1.85) = 1.04 V. The margin is 145 mV.
- **Exceptions / Trade-offs**:
  - All else equal, choose a family whose output levels are far from its input thresholds.
  - Two older data sets disagree. In the second, the 5 V CMOS inputs switch at TTL thresholds (2.0 V and 0.8 V), which cuts the margin from 0.94 V to 0.3 V. Such a mix of CMOS outputs and TTL-level inputs is what to look for in your data sheets. Default without a data sheet: the smaller value.
  - Low-voltage families have less margin in volts. Noise that a 5 V input ignores can switch a 2.4 V input.
- **How to Check**: The budget sheet quotes the levels with data sheet and test load. A margin taken from the table below is marked as an estimate until the data sheet is there.

| Family (typical, older data) | VOH / VIH / VIL / VOL (V) | Margin 1 / 0 (V) | Margin in the second data set (V) |
| :--- | :--- | :--- | :--- |
| 5 V CMOS | 4.44 / 3.5 / 1.5 / 0.5 | 0.94 / 1.0 | 0.3 |
| 5 V TTL, LVTTL | 2.4 / 2.0 / 0.8 / 0.4 | 0.4 / 0.4 | 0.4 |
| ETL | 2.4 / 1.6 / 1.4 / 0.4 | 0.8 / 1.0 | - |
| 3.3 V CMOS | - | - | 0 at rated load |
| 2.5 V CMOS | 2.3 / 1.7 / 0.7 / 0.2 | 0.6 / 0.5 | 0.1 |
| 1.8 V CMOS | - | - | 0.43 |
| BTL | 2.1 / 1.62 / 1.47 / 1.1 | 0.48 / 0.37 | - |
| GTL | 1.2 / 0.85 / 0.75 / 0.4 | 0.35 / 0.35 | 0.15 (GTLP 0.1) |
| PECL, LVPECL | - | - | 0.15, 0.09 |
| SSTL_2 class 1, class 2 | - | - | 0.22, 0.4 |
| PCI at 3.3 V, at 5 V | - | - | 0.66, 0.25 |
| LVDS, PCI Express | - | - | 0.15, 0.338 |

<!-- rule: CRL-18 -->
### Noise Budget: Add All Sources Directly
- **Action**: For each rule set and logic family, sum worst-case noise magnitudes directly before schematic design or at latest before routing. Never cancel opposite signs.
- **Limit / Target** (rule of thumb): Total noise ≤ noise margin (CRL-17) for every family.
- **Conditions**: Do not use an average or an RMS sum. The sources rarely peak together, but when they do they form one spike that causes a failure. Such coincidences are behind most systems that fail now and then.
- **Exceptions / Trade-offs**: Not every family has every source; only ECL has all ten. For single-ended signals any voltage in the ground path between driver and receiver counts, because both use it as reference.
- **How to Check**: Show ten calculations per family, justifying zeros. Report excess per CRL-20.

The last column gives the allowances of two worked budgets as examples. They are not limits.

| Source | How to get the value | 5 V CMOS / GTL |
| :--- | :--- | :--- |
| Reflections | Peak unwanted receiver error including fab tolerance ([IMP-16](./impedance-control.md)). For a single full-swing incident step, screen with largest swing × absolute reflection fraction (CRL-10) | see CRL-19 |
| Crosstalk | Largest swing × coupling: [crosstalk-differential-and-routing.md](./crosstalk-differential-and-routing.md). The allowed share comes from this budget; 12 percent is already likely to fail in some systems | see CRL-19 |
| Vcc and ground bounce | CRL-23 or evidence per CRL-25 | 100 / 100 mV |
| Supply ripple and variation | Full ripple for CMOS and any output tied to the rail: [power-integrity-and-pdn.md](./power-integrity-and-pdn.md). None for GTL and BTL, which are pulled up to a separate voltage | 25 / 0 mV |
| DC drop in package supply leads | Resistance of the package power path × quiescent current; matters for high-power ICs | 10 / 10 mV |
| Ground and supply offset between two ICs | DC drop in planes and connectors using end-of-life contact resistance. See [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md). TTL with 400 mV of margin tolerated 15 mV | 2 / 2 mV |
| DC drop in the trace | Only with parallel termination: [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md) | 0 / 2 mV |
| Terminator noise | Coupling through shared connections, including common-pin resistor packs and common termination rails such as DDR Vdd/2. See [transmission-lines-and-terminations.md](./transmission-lines-and-terminations.md) | 0 / 10 mV |
| Reference accuracy | Families with an internal reference (ECL, GTL, BTL, LVDS); large only in ECL, which drifts with supply and temperature | 0 / 3 mV |
| Thermal shift of levels | Significant only in ECL | 0 / 0 mV |

<!-- rule: CRL-19 -->
### Balancing a Budget That Fails
- **Action**: If the total exceeds the margin, change the rules that cost nothing first. Move the signal layers closer to their planes, then widen the trace spacing. Recalculate after each step. Change the package if bounce is still too large.
- **Limit / Target** (worked example, not a limit): See the table. Six layers, 5 mil (0.13 mm) traces. The reflection values are screened with CRL-10 assuming full-swing incidence.
- **Conditions**: A lower trace height cuts crosstalk and impedance mismatch together. In the first stackup crosstalk was up to 34 percent on the outer and 25 percent on the inner layers. The noise of the fab's impedance tolerance remains: reducing it further costs money ([impedance-control.md](./impedance-control.md)).
- **Exceptions / Trade-offs**:
  - Moving the signal layers to the planes can pull the power and ground planes apart, as it did in the example. That lowers the capacitance between the planes and raises their inductance. Restore the plane capacitance in the same stackup change: [power-integrity-and-pdn.md](./power-integrity-and-pdn.md).
  - A logic family with more noise margin for its swing is easier to balance. The GTL budget balances with the 370 mV margin of the example, and only just with the 350 mV of the first data set in CRL-17. With the 150 mV of the second data set it would miss by about 200 mV. So settle the margin first.
  - For the outer layers of the first stackup the source prints 107 Ω in its table, but 102 Ω in its text and stackup figure. With 102 Ω the reflections are 874 mV, and the budget still fails by far.
- **How to Check**: For 107 to 70 Ω, 4700 × (−37/177) ≈ −982 mV on a rising step. Enter 982 mV. For 50 to 62 Ω, 4700 × 12/112 ≈ 504 mV. Crosstalk at 17 percent gives 799 mV.

| Item (mV) | 5 V CMOS, traces far from the planes, 5 mil spaces | Closer to the planes, 5 mil spaces | Closer, 8 mil (0.2 mm) spaces | GTL, closer, 5 mil spaces |
| :--- | :--- | :--- | :--- | :--- |
| Largest swing | 4700 | 4700 | 4700 | 800 |
| Reflections | 982 (107 to 70 Ω) | 504 (50 to 62 Ω) | 504 | 86 |
| Crosstalk, outer layers | 1598 (34%) | 799 (17%) | 470 (10%) | 136 (17%) |
| All other sources (CRL-18) | 137 | 137 | 137 | 127 |
| Total | 2717 | 1440 | 1111 | 349 |
| Noise margin | 1000 | 1000 | 1000 | 370 |
| Result | 1717 over | 440 over | 111 over | 21 spare |

<!-- rule: CRL-20 -->
### Accepting a Small Excess
- **Action**: Consider a written waiver only after all no-cost changes, weighing system complexity and failure consequences.
- **Limit / Target** (example, not a limit): One source considered about 20 percent excess tolerable for a simple Ethernet hub, using the original figures before CRL-19 corrections.
- **Conditions**: The more complex the system, the more likely all sources peak together. In a video game a rare failure only annoys the player. In a large network router it causes major damage.
- **Exceptions / Trade-offs**: Report `fail` against CRL-18 even with a waiver. The margin stays unchanged.
- **How to Check**: Record any waiver separately with excess in mV and percent, changes made, failure consequences and decision maker.

<!-- rule: CRL-21 -->
### Signal Left at a Differential Receiver
- **Action**: For differential links, check that reflections, crosstalk and line loss together leave the difference voltage the receiver needs.
- **Limit / Target** (typical values): LVDS sends about 400 mV and a CMOS receiver needs about 200 mV, so half may be lost. ECL sends about 1000 mV and needs about 15 mV.
- **Conditions**: The receiver must steer its current completely to one side. With less voltage the logic state is uncertain.
- **How to Check**: Driver amplitude minus all losses is at or above the smallest input difference in the receiver's data sheet. When line loss needs a budget, and how to calculate it: [high-speed-materials-and-loss.md](./high-speed-materials-and-loss.md).

<!-- rule: CRL-22 -->
### Where Simultaneous Switching Noise Appears
- **Action**: Treat every single-ended bus driver as a noise source for all pins of the same IC. Check quiet outputs, resets and slow serial lines on that IC against the threshold of their receivers while the other outputs switch.
- **Limit / Target** (measured examples): 500 mV on a LOW output of a microcontroller while other pins switched. About 500 mV on the reset line of an IC with a 64-bit, 2.5 V bus: the system reset itself each time all bits rose, and the product could not be shipped.
- **Conditions**: When outputs go from 0 to 1, the die's supply dips below the board's supply (Vcc bounce). From 1 to 0, the die's ground rises above the board's ground (ground bounce). Both appear on all pins of the IC. The cause is the switching current through the inductance of the package leads and the vias to the planes.
- **Exceptions / Trade-offs**:
  - 500 mV may be harmless for a 5 V receiver. A receiver at 2.4 V may switch falsely above 0.4 V.
  - On SPI and I2C lines the noise can arrive while the bit is read. The fault depends on the data pattern and is hard to find.
  - Ground bounce also arises on the board, in connectors, cables and return paths that are not a wide plane. That part is a layout fault: [grounding-and-return-paths.md](./grounding-and-return-paths.md). Supply dips through long supply leads: [decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md).
- **How to Check**: Hold one output low and one high, switch all others together, and probe the two quiet pins at their receivers. The spike plus the other noise of CRL-18 stays below the noise margin.

<!-- rule: CRL-23 -->
### Estimating Vcc and Ground Bounce
- **Action**: Estimate bounce from the total inductance of the package's power path and the peak current of all outputs that can switch at once. Use the fastest edge the part can produce.
- **Limit / Target** (physical limit): ΔV = L × N × ΔI / RT. ΔV = bounce (mV), L = total inductance of the supply or ground path including vias (nH), N = number of outputs switching together, ΔI = current step per output (mA), RT = time of the current change (ns).
- **Conditions**: For a matched, series-terminated 50 Ω line ΔI = Vdd / 100 Ω, or 25 mA at 2.5 V. Use peak current here, not the power figures for supply or thermal design. Bounce doubles when the inductance or the bit count doubles, or when the edge time halves.
- **Exceptions / Trade-offs**:
  - Measured inductance: L = ΔV × RT / (N × ΔI). The 64-bit bus of CRL-22 with 0.5 V, 2 ns and 1.6 A gives 0.625 nH. Equal Vcc and ground spikes mean about equal inductances.
  - An 80-bit, 2.5 V DDR bus showed 216 mV at about 1.15 ns. The same part can switch in under 0.5 ns, which would give about 500 mV or more.
- **How to Check**: Solve for L at the bounce share of your budget. Example: 100 mV with 64 bits of 25 mA allows 0.125 nH at 2 ns and about 0.03 nH at 0.5 ns. Compare with the vendor's figure.

Bounce for 2.5 V CMOS, 0.5 ns edges and 0.1 nH in total. Values scale in proportion to the inductance: 0.5 nH gives five times as much.

| Bits switching | 16 | 32 | 64 | 128 | 256 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Peak current (A) | 0.4 | 0.8 | 1.6 | 3.2 | 6.4 |
| Bounce (mV) | 80 | 160 | 320 | 640 | 1280 |

A 5 V part in a 20-pin DIP with 13.7 nH in its corner power pin and 50 mA per output at 2 ns gives 342 mV for one output and 2.74 V for eight. At 1 ns eight outputs give 5.48 V.

<!-- rule: CRL-24 -->
### Package for a Bus Driver
- **Action**: Choose packages with low and equal inductance in the supply and ground paths for ICs with fast or wide single-ended outputs. Avoid QFP for wide single-ended buses in new designs. Look for power and ground pins close together.
- **Limit / Target** (typical values): See the table. Use the inductance of the power pins themselves: the spread within one package is wide, and corner pins of a DIP are the worst.
- **Conditions**: QFP inductance is lower than that of a DIP, but the buses are much wider than 8 bits. Equal inductance in both paths matters most for CMOS.
- **Exceptions / Trade-offs**:
  - A BGA is better in general, not always. In two two-layer BGAs the ground contacts went straight down to the balls, while the supply ran in traces from the die edge to the package edge, with far too much inductance.
  - A 2.5 Gb/s part in a 208-pin QFP must draw its supply through about 9 nH, which is 57 Ω at 1 GHz. A 249-pin BGA lead of 0.2 nH is 1.3 Ω. Do not expect gigabit parts to work in high-inductance packages.
  - On chips and pinouts you define yourself, plan about 20 to 30 percent of the terminals for power and ground, up to 50 percent where fast signals must be isolated.
- **How to Check**: Calculate the bounce with the power pin inductance (CRL-23). For a new BGA ask the vendor for the substrate layout or the inductance of both paths.

| Package | Lead inductance (nH) |
| :--- | :--- |
| DIP, 14 / 20 / 40 pins | 3.2-10.2 / 3.4-13.7 / 4.4-21.7 |
| SOIC, 14 / 20 pins | 2.6-3.6 / 4.9-8.5 |
| TAB, 40 pins | 1.2-2.5 |
| PLCC, 20 / 28 / 44 / 68 pins | 3.5-6.3 / 3.7-7.8 / 4.3-6.1 / 5.3-8.9 |
| QFP, 44 / 100 / 208 pins | 6.07-7.06 / 6.69-7.96 / 5.31-8.74 |
| Plastic BGA, 119 / 249 / 456 balls | 0.15-5.7 / 0.13-5.1 / 0.2-5.8 |
| Ceramic BGA, 624 balls | 0.5-4.75 |

<!-- rule: CRL-25 -->
### Bounce Data From the Vendor or a Test
- **Action**: Before choosing a wide single-ended bus driver, seek vendor Vcc and ground bounce measurements. The source advises against parts without a vendor demonstration. If unavailable, this guide accepts equivalent independent tests under the conditions below. Without suitable measurements leave packaged-part bounce `unverified` and defer selection.
- **Conditions**: Load each output of the widest bus with a 50 Ω line. Switch all together, rising for Vcc bounce and falling for ground bounce. Probe a quiet output sharing the die supply and ground. Prevent sag with a plane pair and decoupling.
- **Exceptions / Trade-offs**:
  - A lumped load such as 60 pF is not realistic. It slows the edges and draws a much larger current spike than in use.
  - Worst-case bounce occurs when all bits switch together in one direction. Its frequency depends on traffic. A short functional test may miss it, so deliberately exercise both directions.
  - Only before packaging, when measurement is impossible, use a prediction for preliminary selection. Simulate the driver with predicted supply and ground inductances, correct line impedances and fastest expected edges. Verify the packaged part by measurement.
- **How to Check**: Record evidence type, load, bit count, edge time and quiet-pin peak. Scale to the fastest edge. Reject the part if either peak exceeds its budget.

<!-- rule: CRL-26 -->
### Options When the Package Is Fixed
- **Action**: Reduce how much switches at once: stagger the output clocks (multiphase clock), spread the outputs over several supply and ground rails, or slow the edges.
- **Conditions**: Several rails are possible on some FPGAs. Keep the via inductance to the planes low as well, since it is part of the total: [decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md).
- **Exceptions / Trade-offs**: If this is not enough, bounce may take most of the noise budget and leave little for crosstalk and reflections. Do not keep widening a fast single-ended bus to gain bandwidth: more bits make more noise. Backplane buses in BTL reached their limit at 256 single-ended bits. A fast wide bus then has to become differential (CRL-27).
- **How to Check**: Recalculate CRL-23 with the number of outputs that really switch at the same moment on one rail, and with the slower edge. Then recheck the timing.

<!-- rule: CRL-27 -->
### Differential Signaling Against Switching Noise
- **Action**: Consider terminated differential signaling such as LVDS for fast backplane and memory links where bounce, decoupling demand or ground transients limit a single-ended bus.
- **Limit / Target** (physical limit for the formula): SSN falls to nearly zero. Supply power P = N_s × Vddq × I_s, where N_s = number of differential signals, Vddq = I/O supply (V), I_s = DC current per signal (A). Example: 21 signals (16 data, 4 control, 1 clock) at 1.8 V and 4 mA take 151 mW, whatever the data rate or line length.
- **Conditions**: The driver steers a constant current from one side to the other, so the current in the package leads does not change. The transients on the two wires are equal and opposite and cancel in the supply, the package and the board ground. 400 mV across 100 Ω gives the 4 mA. Pair routing is in [crosstalk-differential-and-routing.md](./crosstalk-differential-and-routing.md).
- **How to Check**: Calculate P for each link. The figure in the power budget equals it and does not scale with the data rate. The bounce line of these outputs in the noise budget is close to zero.

## Common Pitfalls, Myths & Trade-offs

<!-- rule: CRL-28 -->
### Package Bounce Cannot Be Cured by Layout
- **Action**: Do not try to cure bounce from package inductance with more decoupling or a new layout. Change to a package with lower supply and ground inductance, or reduce the switching (CRL-26).
- **Conditions**: The voltage develops inside the package. Very little bounce arises in the planes of the board. Only the via share of the inductance is in the hands of the layout.
- **Exceptions / Trade-offs**: Decoupling does cure a sagging rail on the board, which is a separate problem: [decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md).
- **How to Check**: Probe the board's supply plane and a quiet output of the IC at the same time. A spike on the quiet pin with a calm plane is package bounce.

<!-- rule: CRL-29 -->
### Myth: A Slow Clock Means a Low-Speed Design
- **Action**: Do not sort nets into critical ones that get rules and non-critical ones that get none. Decide by edge and length (CRL-04), also on boards with a low clock rate.
- **Conditions**: Clock frequency matters only for timing, when an operation takes longer than a clock cycle. The three causes of signal integrity trouble are fast edges, connections that are long for the edge, and impedance changes.
- **Exceptions / Trade-offs**: A ranking by function (clocks, then timing-critical buses, then the rest) is useful for the order of work. It does not exempt a net: a reset line with a fast edge can fail too.
- **How to Check**: Pick a few low-frequency nets, such as a reset and a 10 kHz clock. Their fastest edge and length were checked like those of the clocks.

<!-- rule: CRL-30 -->
### Waiting Until the Trace Is as Long as the Edge
- **Action**: Do not use the full edge length (6 in per ns, 152 mm per ns) as the limit below which reflections can be ignored. Use CRL-04.
- **Conditions**: At a full edge length failure without impedance control is likely, and at half of it the voltage can still double. The full length is a picture of the edge on the board, about four times too loose as a limit.
- **How to Check**: Near 6 in/ns divide board trace length by fastest edge time. Above 1 in/ns (25.4 mm/ns), apply the transition or long-line checks in CRL-04. Above 1.5 in/ns (38.1 mm/ns), or above 1 in/ns for ECL, simulation can justify omitting termination but impedance control remains (CRL-08).

<!-- rule: CRL-31 -->
### Faster Replacement Parts in an Old Design
- **Action**: When slow logic in an older design is replaced by newer, cheaper equivalents, check its nets again for reflections and crosstalk. If they fail, change the stackup first, then consider a redesign.
- **Conditions**: The new parts have much faster edges than the slow TTL the board was made for.
- **Exceptions / Trade-offs**: A new layer order and spacing often extends the life of the design without a full redesign. If it moves the power and ground planes apart, the plane capacitance falls and the supply inductance rises, just when the faster edges need more capacitance. Restore it in the new stackup: [stackup-and-materials.md](./stackup-and-materials.md), [power-integrity-and-pdn.md](./power-integrity-and-pdn.md).
- **How to Check**: Every part substitution compares the old and new rise time. If the new edge is faster, CRL-04 and the crosstalk check were repeated for the nets of that part. If the stackup was changed, the plane capacitance was calculated again.

<!-- rule: CRL-32 -->
### Noise Budget Only After the Prototype Fails
- **Action**: Do the noise budget before you commit to parts and packages. Do not leave it as a tool for troubleshooting.
- **Conditions**: Example: an ECL supercomputer was analyzed only after it proved unstable. Its budget was 125 mV. The sources were switching noise 80 mV, crosstalk 40, impedance mismatch 40, a 2 percent supply change 21, DC drop in IC ground leads 20, in signal traces 18 and in signal leads 12, and junction temperature 12. They add up to 243 mV.
- **Exceptions / Trade-offs**: The largest source was the package, so the only remedy was to start again with other packages. An early budget would have shown it in time.
- **How to Check**: The budget is dated before the parts of the wide buses were released.

## Related Topics

- [impedance-control.md](./impedance-control.md): width, tolerance, discontinuities.
- [stackup-and-materials.md](./stackup-and-materials.md): layer order, distance to the planes.
- [transmission-lines-and-terminations.md](./transmission-lines-and-terminations.md): termination type and value, topology, stubs, driver strength.
- [crosstalk-differential-and-routing.md](./crosstalk-differential-and-routing.md): spacing and coupling, differential pairs, length matching.
- [power-integrity-and-pdn.md](./power-integrity-and-pdn.md): ripple share, plane capacitance, peak bus current.
- [decoupling-and-loop-inductance.md](./decoupling-and-loop-inductance.md): decoupling capacitors, supply dips, mounting and via inductance.
- [grounding-and-return-paths.md](./grounding-and-return-paths.md): return paths, board ground bounce.
- [trace-sizing-and-current-capacity.md](./trace-sizing-and-current-capacity.md): DC drop.
- [high-speed-materials-and-loss.md](./high-speed-materials-and-loss.md): Dk values, loss budget.
- [emc-emi-and-esd.md](./emc-emi-and-esd.md): length limits for emissions, cables, filters.

## Not Covered Here

- Universal bounce limit. The two 100 mV examples are illustrative. Use your budget (CRL-18) and part evidence (CRL-25).
- Levels, timing and noise budgets of DDR3, DDR4, DDR5 and LPDDR: use the JEDEC specification and the layout guides of the controller and memory vendors.
- Eye mask, jitter and noise limits of gigabit serial links: use the interface specification and the IC vendor's hardware design guide. Loss: [high-speed-materials-and-loss.md](./high-speed-materials-and-loss.md).

## Quick Review Checklist

- [ ] Every net or class lists fastest edge, definition and source. Only digital board traces near 6 in/ns with edges ≥5 ns and lengths ≤5 in (127 mm) skip electrical length screening (CRL-01)
- [ ] Estimate digital bandwidth as 0.35 / (10–90% rise time). Check project loss requirements and HSL-01 triggers. Use HSL-02 for budget frequency (CRL-02)
- [ ] Delays use the Dk of the layer, and loads are included where their capacitance is at least as large as the line's (CRL-03)
- [ ] For digital board traces near 6 in/ns treat >1 in/ns (25.4 mm/ns) as long or, only for non-ECL through 1.5 in/ns (38.1 mm/ns), simulate as a transmission line. At other speeds use actual edge length. Only short traces qualify for transparency. Use CRL-07 for cables (CRL-03, CRL-04, CRL-05, CRL-07)
- [ ] Wires, leads and traces without a wide plane beside them were checked for inductive noise with their total switched current, even at edges of 100 ns or more (CRL-06)
- [ ] Every other length limit in the rules names its case and rise time or frequency (CRL-07)
- [ ] Every long digital net, including short nets ringing from reflections, has controlled impedance. Terminate it unless simulation and the budget show this is unnecessary. Terminate every digital signal on a cable leaving the shielded enclosure. Match RF by dimensions (CRL-08)
- [ ] Timing-critical nets are within the length left by the delay budget (CRL-09)
- [ ] The peak at each unterminated receiver was estimated from driver and line impedance (CRL-11)
- [ ] Ringing was traced to reflections by its period, or by a simulation or test where the period does not fit, before a termination was added (CRL-13)
- [ ] Inputs stay within 0.3 V beyond the rails, or 0.7 V if only silicon junctions are present, or the tighter data sheet rating (CRL-14)
- [ ] Waveforms are judged at the receiver, with receivers modeled as capacitances for the overshoot check (CRL-15)
- [ ] The noise margin is the smaller of the two values from data sheet levels (CRL-17)
- [ ] Each family's budget adds all ten noise magnitudes directly, including shared termination noise, end-of-life connector drops and combined reflection error once (CRL-18)
- [ ] Total ≤ margin. Excess remains `fail` with any waiver recorded separately (CRL-18, CRL-20)
- [ ] Differential receivers keep the input voltage they need after all losses (CRL-21)
- [ ] Quiet outputs, resets and serial lines on bus driver ICs were checked for bounce (CRL-22)
- [ ] Bounce was calculated with peak current and the fastest edge the part can produce (CRL-23)
- [ ] No QFP drives a wide single-ended bus in a new design (CRL-24)
- [ ] Each wide single-ended bus driver's worst-case bounce fits its budget by vendor or equivalent independent measurement. Simulation is preliminary only before packaging (CRL-25)
- [ ] Part substitutions were checked for faster edges, and the nets of each faster part again for length (CRL-04) and crosstalk; after a stackup change the plane capacitance was calculated again (CRL-31)
