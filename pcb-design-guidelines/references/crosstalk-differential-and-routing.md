# Crosstalk, Differential Pairs and Length Matching

## When to Read This

- You set trace, class or layer spacing against crosstalk.
- You judge a parallel run, a guard trace or a via fence.
- You route differential pairs: impedance, gap, symmetry, cable transition.
- You match lengths, limit mismatch or detours, or add length.

Where to start:
- Spacing rules for a new board: XTK-02 to XTK-05, XTK-09 to XTK-11.
- Two-layer or thick board: XTK-03, XTK-08, XTK-10.
- Differential pairs: XTK-17 to XTK-23.
- Length matching: XTK-23 to XTK-27.

Terms: aggressor = the driven line. Victim = the line that picks up noise. S = spacing, copper edge to copper edge. H = dielectric height from trace to its nearest plane. W = trace width. Dk = relative dielectric constant. Backward (near-end, NEXT) crosstalk travels back to the victim's end next to the aggressor's driver. Forward (far-end, FEXT) crosstalk travels with the signal. Critical length = parallel run at which backward crosstalk stops growing. Zdiff = impedance between the two traces of a pair. Spacing here is for noise only. For voltage use [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).

## Core Rules & Quantitative Guidelines

<!-- rule: XTK-01 -->
### Which Coupling Dominates and What to Change
- **Action**: Find the row of the table that fits the two conductors and change what it names. Look for victims above and below the aggressor as well as beside it.
- **Conditions**: Noise grows with parallel length (up to the critical length for backward crosstalk), edge speed or frequency, voltage swing of the aggressor and impedance of the victim. It falls with separation. Both kinds of coupling are always present. If the dominant one is within limits, the other one is too.
- **Exceptions / Trade-offs**:
  - The sources disagree on the main mechanism. One, on simple microcontroller boards, calls most crosstalk capacitive. Another finds side-by-side traces near a plane mainly magnetic, a third finds both of similar size over a wide plane. The measures in the table fit each case.
  - Noise through a shared or interrupted return path is often larger than all of these. Fix it first: [grounding-and-return-paths.md](./grounding-and-return-paths.md).
- **How to Check**: For each sensitive net list its neighbors on the same layer and on the layers above and below. Each neighbor has a row here and passes the check of the rule named in it.

| Geometry | Dominant coupling | What to change |
| :--- | :--- | :--- |
| Side by side on one layer, plane below | Magnetic (inductive) | Spacing, height to the plane (XTK-03, XTK-05) |
| One above the other on adjacent signal layers | Electric (capacitive) | Cross at right angles (XTK-09) |
| Two signal and return loops without a plane | Magnetic | Put a continuous plane under both. If that is not possible, bring signal and return of each loop together and move the loops apart (XTK-16) |
| Fast line near a high-impedance node | Electric | Distance, lower victim impedance (XTK-13) |

<!-- rule: XTK-02 -->
### From Noise Budget to Spacing Rule
- **Action**: Before routing, derive S and H per layer from the noise budget. Then check geometry against those rules.
- **Limit / Target** (rule of thumb): Use the allowance in [critical-length-reflections-and-noise.md](./critical-length-reflections-and-noise.md). No universal percentage applies. Even 12 percent of aggressor swing may cause logic failures.
- **Conditions**: Crosstalk shares the budget with reflections, supply noise and other sources. Use the largest swing of the driver.
- **Exceptions / Trade-offs**: Simulate small margins, wide buses and unlisted geometries. Tables assume one driven neighbor. In buses simulate aggressors on both sides.
- **How to Check**: Record allowance (mV), swing, percent, S and H per class. Check DRC and fab stackup against them. Without a limit or applicable coupling evidence, mark budget compliance `unverified` even if XTK-03 geometry passes.

1. Take the allowed crosstalk on the victim in mV.
2. Take the largest swing of the aggressor in mV.
3. Divide. Example: 165 mV on a 3.3 V swing is 5 percent.
4. Look up S and H in XTK-04. For 5 percent at H = 5 mil: 10 mil in stripline, 15 mil in buried microstrip.
5. Trade spacing, height, impedance and board thickness until the board can be routed and built. Repeat when you move to finer traces and spaces.

<!-- rule: XTK-03 -->
### Default Spacing as a Multiple of Dielectric Height
- **Action**: Without a calculated limit, check parallel spacing by this table. Spread traces further where possible, even over a plane.
- **Limit / Target** (rule of thumb, edge to edge): See the table. The percentages are the saturated values of XTK-04 at that spacing, for H = 5 / 10 / 15 mil (0.13 / 0.25 / 0.38 mm).
- **Conditions**: Traces that run side by side on one layer over a continuous plane. H counts to the nearest plane.
- **Exceptions / Trade-offs**:
  - The sources differ: 3 × H for any trace, 4 × H for microstrip and 2 × H for stripline, 3 × W, and 3 to 5 × W. The table takes the larger height rule as default.
  - Width rules (3 × W, or 3 to 5 × W for traces without controlled impedance) work only if W is about H or more, because crosstalk depends on H and hardly on W. Example: W = 5 mil over H = 10 mil, spaced 3 × W, still couples about 10 percent in microstrip.
  - On a two-layer board with 59 mil (1.5 mm) of dielectric, 3 × H is 177 mil (4.5 mm), rarely possible for all nets. Give it to aggressors and sensitive nets, and calculate the rest (XTK-08, XTK-10).
  - Around a controlled structure such as a coplanar waveguide keep the gap its calculation gives.
  - Lines of one bus that switch together may be closer after a check (XTK-12).
  - The fab minimum in [dfm-and-fabrication.md](./dfm-and-fabrication.md) always holds.
- **How to Check**: Run DRC with S derived from H per layer. Below reduced spacing require a calculation within budget. Check budget separately (XTK-02).

| Line type | Default S | Saturated crosstalk | Reduced S, tight areas | Saturated crosstalk |
| :--- | :--- | :--- | :--- | :--- |
| Microstrip | 4 × H | 2.7 / 2.5 / 2.7% | 3 × H | 3.7 / 3.9 / 4.0% |
| Stripline | 3 × H | 1.7 / 0.8 / 0.8% | 2 × H | 4.5 / 3.2 / 2.6% |

<!-- rule: XTK-04 -->
### Saturated Crosstalk by Spacing and Height
- **Action**: Pick spacing and height from these two tables when you set the rules of a class. Use separate values for microstrip and stripline.
- **Limit / Target** (physical limit, read from charts): Backward crosstalk in percent of the aggressor signal, for parallel runs longer than the critical length (XTK-10). It does not grow with more length.
- **Conditions**: One driven line. Stripline table: two 1 oz signal layers 5 mil (0.13 mm) apart between two planes. Microstrip table: drawn for traces buried under 5 mil of dielectric; the source uses it for surface microstrip too.
- **Exceptions / Trade-offs**:
  - Microstrip couples more than stripline at equal S and H, because it has only one plane. For the 4.5 percent of a stripline with S = 10 mil and H = 5 mil, buried microstrip needs about 14 mil (interpolated). This matters if a net class uses both ([impedance-control.md](./impedance-control.md)).
  - "No interaction at 50 mil" (1.27 mm) holds for stripline only. Microstrip at H = 15 mil still shows 3.3 percent there.
  - A 2D field solver is the precise tool.
- **How to Check**: Compare the solver result for your stackup with the nearest table entry. Look for an input error if they differ by more than chart reading and structure explain.

Stripline, two signal layers between planes, percent:

| S (mil / mm) | H = 5 mil (0.13 mm) | H = 10 mil (0.25 mm) | H = 15 mil (0.38 mm) |
| :--- | :--- | :--- | :--- |
| 5 / 0.13 | 11.3 | 18.7 | 23 |
| 10 / 0.25 | 4.5 | 10.6 | 15.2 |
| 15 / 0.38 | 1.7 | 5.9 | 10 |
| 20 / 0.51 | 0.6 | 3.2 | 6.7 |
| 25 / 0.64 | 0.3 | 1.7 | 4.3 |
| 30 / 0.76 | 0.1 | 0.8 | 2.6 |
| 40 / 1.02 | near 0 | 0.3 | 1.1 |
| 50 / 1.27 | near 0 | 0.1 | 0.5 |

Microstrip, percent:

| S (mil / mm) | H = 5 mil (0.13 mm) | H = 10 mil (0.25 mm) | H = 15 mil (0.38 mm) |
| :--- | :--- | :--- | :--- |
| 5 / 0.13 | 15.7 | 25 | 30 |
| 10 / 0.25 | 6.8 | 16 | 21.5 |
| 15 / 0.38 | 3.7 | 10.4 | 15.7 |
| 20 / 0.51 | 2.7 | 7.2 | 12 |
| 25 / 0.64 | 1.9 | 5.0 | 9.3 |
| 30 / 0.76 | 1.5 | 3.9 | 7.5 |
| 40 / 1.02 | 1.0 | 2.5 | 4.7 |
| 50 / 1.27 | 0.7 | 1.9 | 3.3 |
| 75 / 1.91 | 0.2 | 1.0 | 1.9 |
| 100 / 2.54 | 0.1 to 0.2 | 0.6 | 1.3 |

<!-- rule: XTK-05 -->
### Signal Layers Close to Their Plane
- **Action**: Lower crosstalk first by moving signal layers closer to their nearest plane, then by spacing. Settle this in the stackup, before routing.
- **Limit / Target** (calculated example and chart values, not limits): Restacking a six-layer board with 5 mil lines and spaces brought outer-layer crosstalk from 34 to 17 percent. Going from 5 to 8 mil (0.13 to 0.20 mm) spaces then brought it to 10 percent. Neither step added board cost. The table shows how much faster crosstalk grows than impedance when the planes move apart.
- **Conditions**: Most important where features are small. Height limits are in [stackup-and-materials.md](./stackup-and-materials.md).
- **Exceptions / Trade-offs**: A smaller height lowers the impedance. Narrow the trace to restore it (XTK-06). The restack in the example also pulled the power and ground planes apart. That lowers the plane capacitance, so restore it another way: [stackup-and-materials.md](./stackup-and-materials.md) (STK-07). Centered stripline, with one signal layer between two planes, is the most immune structure but costs a plane per signal layer.
- **How to Check**: For each signal layer, the crosstalk at the H of the stackup and the class spacing is within the budget of XTK-02.

Two signal layers between two planes a distance T apart, 7 mil (0.18 mm) traces, read from a chart of poor print quality:

| T (mil / mm) | Z0 (Ω) | S = 10 mil (0.25 mm) | S = 12 mil (0.30 mm) | S = 14 mil (0.36 mm) |
| :--- | :--- | :--- | :--- | :--- |
| 18.8 / 0.48 | 48 | 4.6% | 3.2% | 2.2% |
| 20.8 / 0.53 | 51 | 5.7% | 4.2% | 3.0% |
| 22.8 / 0.58 | 53.5 | 6.8% | 5.1% | 3.8% |
| 24.8 / 0.63 | 56 | 8.0% | 6.1% | 4.7% |
| 26.8 / 0.68 | 59 | 9.0% | 7.1% | 5.6% |
| 28.8 / 0.73 | 62 | 10% | 8% | 6.4% |
| 30.8 / 0.78 | 65 | 11% | 9% | 7.3% |
| 32.8 / 0.83 | 68 | 12% | 9.8% | 8.1% |

<!-- rule: XTK-06 -->
### Less Crosstalk in a Bus Without Making It Wider
- **Action**: Narrow traces, move the plane closer to maintain impedance and use the saved width for spacing. Here this beats spacing alone.
- **Limit / Target** (modeled example from a simulation): 200 mV maximum at the far end. Stripline victim between two aggressors, 590 ps edges, originally 12 in (305 mm) parallel.
- **Conditions**: Treat 12 mil as a separate spacing trial. The final change from 8 to 9 mil implies 8 mil immediately before it. Earlier dielectric trials leave S unstated. The 8 mil assumptions remain `unverified` without the original models. Thinner copper and lower Dk raised impedance to nearly 57 Ω. Lower H restored about 50 Ω.
- **Exceptions / Trade-offs**: Results and ranking apply only here. Check fab minima for W and H and higher loss on narrow traces ([high-speed-materials-and-loss.md](./high-speed-materials-and-loss.md)).
- **How to Check**: Compare copper spans for N traces using N × W + (N − 1) × S. Add outside clearances separately. Pitch stays 14 mil (0.356 mm), but three traces span 34 mil initially and 33 mil finally. Simulate both layouts for noise and impedance tolerance.

| W/S/H (mil, 1 mil = 0.0254 mm) | Copper (oz) | Dk | Far-end magnitudes +/− (mV) | Approx. reduction |
| :--- | :--- | :--- | :--- | :--- |
| 6/8/5 | 1 | 4.3 | 600/660 | - |
| 6/8/5 | 0.5 | 4.3 | negligible change | 0% |
| 6/12/5 | 0.5 | 4.3 | 400/400 | 33% |
| 6/8/5 (S assumed) | 0.5 | 3.8 | negligible change | 0% |
| 6/8/4.5 (S assumed) | 0.5 | 3.8 | 211/230 | 60% |
| 5/8/3.75 (S inferred) | 0.5 | 3.8 | about 200/200 | 65% |
| 5/9/3.75 | 0.5 | 3.8 | 160/170 | 75% |

<!-- rule: XTK-07 -->
### Backward and Forward Crosstalk at Both Ends of the Victim
- **Action**: Check the victim at both ends. In stripline design against backward crosstalk. In microstrip also calculate forward crosstalk (XTK-08) when parallel runs are long or edges are fast.
- **Limit / Target** (physical limit): See the table.
- **Conditions**: The noise seen also depends on the termination at all four line ends. Coupled lines often need more complex termination than single lines. The sources give no method, so simulate with all four terminations. Capacitive coupling generally ends at the adjacent conductor. Inductive coupling is generally not stopped by conductors and can reach past several, so the nearest line need not be the only aggressor.
- **Exceptions / Trade-offs**: One source gives design rules only for backward crosstalk, because forward crosstalk grows slowly with length. By XTK-08 this is not enough for fast edges on long microstrip runs. A pulse at the far end does not prove forward crosstalk: backward noise reflects at the victim's driver and then travels forward.
- **How to Check**: The simulation or measurement of each critical victim shows both ends, with the real driver and termination on the victim.

| | Backward (near end) | Forward (far end) |
| :--- | :--- | :--- |
| Growth with parallel length | Fast, then constant above the critical length | Slow, never stops |
| Growth with edge speed | Only below the critical length | Proportional to dV/dt |
| Polarity against the aggressor edge | Same | Opposite in microstrip |
| In one uniform dielectric | Present | Zero |

<!-- rule: XTK-08 -->
### Two-Layer and Other Thick Microstrip Boards
- **Action**: For microstrip over thick dielectric calculate backward and forward noise from the coefficients below. If backward noise is too high, increase S or move the ground plane closer. If forward noise is too high, shorten the parallel run first: over a thick dielectric more spacing or a closer plane may not lower it.
- **Limit / Target** (measured values, read from charts): KB = backward noise as a fraction of the aggressor swing. KF = size of the forward coefficient in ps per inch.
- **Conditions**: Fiberglass epoxy, 2 oz copper, W from 7.5 to 25 mil (0.19 to 0.64 mm), all line ends terminated in their impedance, delay 150 ps/in (59 ps/cm). KB is the saturated value (XTK-10).
- **Exceptions / Trade-offs**:
  - From S = 11 to 40 mil KF stays at 12 for H = 59.6 mil. More spacing works well only with a close plane (14 to 5 for H = 8.35 mil).
  - Below an S of about 35 mil (0.9 mm), going from 60 to 31 mil (1.5 to 0.8 mm) of dielectric raises KF. At about 10 mil (0.25 mm) even 8.35 mil does not lower it.
  - At H = 8.35 mil these KB values are only about half of those in XTK-04. Use XTK-04 up to H = 15 mil, and keep reserve with this table. The forward formula is an estimate for results that are a small part of the swing.
- **How to Check**: Work out both fractions for the longest parallel run of each critical net and compare with XTK-02. To measure KB on a test board, make the coupled run so long that twice its delay is well above the rise time.

```text
Backward noise = KB × swing
Forward noise  = KF × length / rise time × swing      (KF in ps/in, length in in, rise time in ps)
Example: H = 60 mil, S = 20 mil, 6 in parallel, 1000 ps edge, 3.3 V swing
  backward 0.19 × 3.3 V = 0.63 V (this run is above the critical length of 3 to 4 in)
  forward  12 × 6 / 1000 × 3.3 V = 0.24 V; with a 500 ps edge 0.48 V
```

| S (mil / mm) | H = 59.6 mil (1.51 mm): KB, KF | 44 mil (1.12 mm): KB, KF | 31 mil (0.79 mm): KB, KF | 8.35 mil (0.21 mm): KB, KF |
| :--- | :--- | :--- | :--- | :--- |
| 11 / 0.28 | 0.24, 12 | 0.22, 13 | 0.18, 15 | 0.05, 14 |
| 20 / 0.51 | 0.19, 12 | 0.16, 12.5 | 0.13, 13.5 | 0.03, 10 |
| 40 / 1.02 | 0.116, 12 | 0.092, 11.5 | 0.062, 11.5 | 0.010, 5 |
| 60 / 1.52 | 0.077, 11.5 | 0.056, 10.5 | 0.038, 9 | 0.006, 3.5 |
| 80 / 2.03 | 0.058, 10.5 | 0.039, 9 | 0.024, 7.5 | 0.004, 2.5 |
| 100 / 2.54 | 0.044, 9.5 | 0.029, 8 | 0.016, 6 | 0.003, 1 (at 97 mil) |
| 120 / 3.05 | 0.034, 8.5 | 0.023, 6.5 | 0.011, 5 | - |

<!-- rule: XTK-09 -->
### Adjacent Signal Layers Cross at Right Angles
- **Action**: Where two signal layers have no plane between them, route one in X and the other in Y. Never run a trace directly above or below another one along its length, not even for a short distance.
- **Limit / Target** (rule of thumb): Overlap length zero. No reliable method predicts a safe one, and a few picofarads are enough to exceed any noise budget with fast edges.
- **Conditions**: Every pair of neighboring signal layers, above all two layers between planes. A crossing at a right angle has no detectable coupling. Estimate for the plate part of the capacitance: C = Dk × W / (4.45 × gap) in pF per inch of overlap, with W of the upper trace and the vertical gap in the same unit.
- **Exceptions / Trade-offs**:
  - Example: a 5 mil trace over another with a 5 mil gap at Dk 4 gives 0.9 pF per inch (0.35 pF/cm). One crossing of two such traces gives about 0.005 pF. The real value is higher, because the formula leaves out the edge fields.
  - A plane between the layers removes the need, but alternating directions still use the area best. One net then needs one or two routing vias besides those at its ends.
  - On two routing layers free routing directions are common: [layout-setup-and-routing-strategy.md](./layout-setup-and-routing-strategy.md). Traces above each other still may not run in parallel.
  - A differential pair with one half above the other on purpose is one calculated structure and is not meant here.
- **How to Check**: Set the layer direction in the router. After routing, run the check for wrong-way segments and a layer-to-layer parallelism check, because routers break the rule now and then. Overlay the two layers at each critical net.

<!-- rule: XTK-10 -->
### Critical Length of a Parallel Run
- **Action**: Compare each parallel run with the critical length for the aggressor's rise time. At or above it, set spacing and height for the saturated value. Only below it does a shorter run lower backward crosstalk.
- **Limit / Target** (rule of thumb, FR-4): 3 to 4 in per ns of rise time (about 75 to 100 mm per ns). Use the lower value to decide whether a run counts as short.
- **Conditions**: Rise time of the aggressor's fastest edge. Current replacements of slow, old logic parts often switch much faster than the originals.
- **Exceptions / Trade-offs**:
  - The sources give two sets, shown in the table. Half the edge length at 6 in/ns gives 3 in per ns. A chart and its text give about 4 in per ns.
  - Estimate below the critical length, calculated for a straight edge: backward noise = saturated value × run / critical length. A 1 in run with 1 ns edges sees about a third.
  - Here "critical length" is a crosstalk term. It is not the length above which a net needs impedance control: [critical-length-reflections-and-noise.md](./critical-length-reflections-and-noise.md).
- **How to Check**: DRC for parallel segments with the length limit of the class, or a report of the longest parallel run per critical net. Runs at or above the lower table value meet the class spacing of XTK-02 or XTK-03.

| Rise time (ns) | Lower value (in / mm) | Upper value, partly read from chart (in / mm) |
| :--- | :--- | :--- |
| 0.2 | 0.6 / 15 | 0.8 / 20 |
| 0.3 | 0.9 / 23 | - |
| 0.5 | 1.5 / 38 | a little over 2 / 51 |
| 1.0 | 3 / 76 | 4.1 / 104 |
| 1.5 | 4.5 / 114 | 6 / 152 |
| 2.0 | 6 / 152 | 8.3 / 211 |
| 2.5 | 7.5 / 190 | - |
| 5 | 15 / 380 | - |

<!-- rule: XTK-11 -->
### Spacing Class for Clocks and Other Aggressors
- **Action**: Put clocks, strobes, power switching nodes and other noisy lines in a net class with wider spacing to all other nets. Do the same for sensitive victims. Pass the class from schematic to layout, so that DRC enforces it.
- **Limit / Target** (rule of thumb): One example uses 20 mil (0.51 mm) to other nets instead of a 5 mil (0.13 mm) default. That is 4 × H for H = 5 mil. Default: the larger of 20 mil and the default S of XTK-03. On thick two-layer boards the reduced S of XTK-03.
- **Conditions**: Clocks, strobes, power switching lines, and traces that carry RF noise out of a microcontroller.
- **Exceptions / Trade-offs**:
  - Where the class spacing does not fit, for example in a pin escape, keep the run short (XTK-10) and calculate it.
  - Group noisy traces together. Do not run them along the board edge: [emc-emi-and-esd.md](./emc-emi-and-esd.md).
  - Keep quiet traces away from connectors, oscillators, relays and relay drivers. What else stays away from connectors: [emc-emi-and-esd.md](./emc-emi-and-esd.md). Keep input lines away from output lines.
- **How to Check**: List the nets of the aggressor class. Every clock, strobe and switching node is in it. DRC of class to all others shows no violation, or only short, calculated ones.

<!-- rule: XTK-12 -->
### Spacing Inside a Bus
- **Action**: Route the lines of one bus as a group in one channel. Inside the group you may use a smaller spacing than to other nets, if the crosstalk with both neighbors switching fits the budget. Never mix unlike signals at minimum spacing in the same channel.
- **Limit / Target** (rule of thumb): At least 1 × W. Noise-sensitive buses also follow XTK-33, including its escape conditions.
- **Conditions**: Lines of the same kind, from one region to another, that switch at the same time.
- **Exceptions / Trade-offs**: The sources disagree. One sees little crosstalk concern inside such a bus. Another designs it for a fixed noise limit (XTK-06). For 5 mil lines and spaces at H = 5 mil XTK-04 gives 11 percent in stripline and 16 percent in microstrip from one driven neighbor. A line inside the bus has two: simulate both (XTK-02). Default: 1 × W only after this check. The clock or strobe of the bus gets the spacing of XTK-11.
- **How to Check**: The class table has a spacing in class of at least 1 × W, with a crosstalk figure for both neighbors switching, and a larger spacing to other classes.

<!-- rule: XTK-13 -->
### High-Impedance and Analog Victims
- **Action**: Keep digital and other fast lines away from analog lines, first from high-impedance ones. Keep high-impedance nodes short, and lower their impedance if the circuit allows it.
- **Limit / Target** (measured example): A 2 V peak-to-peak signal put 20 mV peak to peak (1 percent) on an open neighboring input of 1 MΩ. With 1 kΩ from that input to ground, nothing was measurable.
- **Conditions**: Coupled current becomes voltage across the victim's impedance. Most critical: inputs of fast or high-resolution converters. No distance is given, so use XTK-11 as a minimum and follow the layout section of the converter datasheet.
- **Exceptions / Trade-offs**: Separation by region comes first, see [placement-and-floorplanning.md](./placement-and-floorplanning.md). Do not split the ground plane for it: [grounding-and-return-paths.md](./grounding-and-return-paths.md). Keep the return plane under the victims.
- **How to Check**: Mark every high-impedance node and converter input in the schematic and on the plot. No digital trace runs beside it within the class spacing, or above or below it without a plane between.

<!-- rule: XTK-14 -->
### Reference Conductor for Low-Level Analog Signals
- **Action**: For small analog voltages that ground noise can disturb, route a separate reference conductor next to the signal. Connect it to the reference point where the signal is created, and measure the difference between the two at the receiver.
- **Conditions**: The reference conductor carries no return current. The return current uses the plane.
- **Exceptions / Trade-offs**: This is a differential pair for analog signals. It needs a differential input. A trace tied to the plane at both ends carries current and does not do this job.
- **How to Check**: In the layout, the reference conductor joins ground at one point only, at the source, and ends at the inverting or reference input of the receiver.

<!-- rule: XTK-15 -->
### Via Fence Between RF or Sensitive Lines
- **Action**: Where spacing cannot isolate RF or sensitive lines, add a row of vias between them tied to ground planes.
- **Limit / Target** (rule of thumb): Via pitch ≤ λ/20. Default to center-to-center distance and the shorter wavelength inside the board. The table uses Dk 4. Use actual propagation speed for the limit and round down to the routing grid.
- **Conditions**: λ = propagation speed / f. Nominal estimates use 11.8 / (f × √Dk) in inches or 300 / (f × √Dk) in mm. Use the highest relevant signal frequency f in GHz ([CRL-02](./critical-length-reflections-and-noise.md) for digital lines).
- **Exceptions / Trade-offs**: A fence takes via sites and routing channels. For ordinary digital nets use spacing. A ground trace without this via row is no substitute (XTK-28, XTK-29). Coplanar waveguides normally have fences already. No fence may enter or bridge an isolation barrier: [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **How to Check**: Maximum neighboring center distance along the entire parallel run ≤ λ/20.

| Frequency | Nominal λ/20 at Dk 4 (imperial estimates rounded down) |
| :--- | :--- |
| 1 GHz | 7.5 mm (295 mil) |
| 2.4 GHz | 3.125 mm (122.9 mil) |
| 5 GHz | 1.5 mm (59 mil) |
| 10 GHz | 0.75 mm (29.5 mil) |

<!-- rule: XTK-16 -->
### Estimating Coupling on Short Lines and Without a Plane
- **Action**: For lines that are short for their rise time, estimate noise from mutual inductance and coupling capacitance. Reduce it with smaller loops, farther apart.
- **Limit / Target** (physical limit): V = M × dI/dt and I = C × dV/dt. M = mutual inductance of the two signal and return loops, C = capacitance between the lines, dI/dt and dV/dt = aggressor edge. M = k × √(L1 × L2), with L1, L2 = loop inductances and k = coupling coefficient.
- **Conditions**: Length in inches below the rise time in ns. The noise is a pulse about as wide as the edge. The capacitive current becomes noise voltage across the victim's impedance to its return (V = I × impedance), so it matters mainly on high-impedance victims (XTK-13). The k table holds for a 10 mil (0.25 mm) trace above its own return of equal width at distance h, not for traces over a plane.
- **Exceptions / Trade-offs**: Start with k = 0.1 when the gap between the loops equals the distance between signal and return in each loop. A shared return couples far more: [grounding-and-return-paths.md](./grounding-and-return-paths.md).
- **How to Check**: Repeat the example: M = 5 nH and 20 mA in 5 ns give 20 mV. Then calculate your case and compare with the budget of XTK-02.

Coupling coefficient k, read from a chart:

| Gap between loops (mil / mm) | h = 5 mil (0.13 mm) | h = 10 mil (0.25 mm) | h = 15 mil (0.38 mm) |
| :--- | :--- | :--- | :--- |
| 10 / 0.25 | 0.04 | 0.1 | 0.15 |
| 20 / 0.51 | 0.015 | 0.04 | 0.07 |
| 50 / 1.27 | 0.0035 | 0.01 | 0.017 |
| 100 / 2.54 | 0.001 | 0.0027 | 0.005 |

Typical capacitance between parallel lines 62 mil (1.57 mm) apart on 62 mil material: 0.5 pF/in (0.2 pF/cm) on epoxy glass with Dk 5, 0.3 pF/in (0.12 pF/cm) on Teflon laminate.

<!-- rule: XTK-17 -->
### When a Path Should Be Differential
- **Action**: Use differential signaling where the two ends of a path have a ground or supply offset larger than the noise margin of the logic. Use it also where a wide, fast single-ended bus makes too much SSN (simultaneous switching noise): [critical-length-reflections-and-noise.md](./critical-length-reflections-and-noise.md). Otherwise stay single-ended.
- **Limit / Target** (typical value): An ECL receiver follows an offset over a window of about 1.5 V. For LVDS and others take the common-mode range from the datasheet.
- **Conditions**: Typical cases are box-to-box links, Ethernet, RS-422, a display behind a hinge without a proper ground, clock trees and serial backplane links. The driver draws nearly constant current, so its SSN is close to zero.
- **Exceptions / Trade-offs**: It costs two traces, two pins, two drivers and two receivers per signal. Do not choose it in the hope that running two traces side by side rejects crosstalk (XTK-31). A differential link still needs ground conductors in its cable and connector. Their number, and which ground an isolated interface uses: [emc-emi-and-esd.md](./emc-emi-and-esd.md). The other cure for an offset is less current or more copper in the supply path. If the two ends must be isolated for safety, see [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md).
- **How to Check**: For each path between boards or supply areas, compare the worst ground offset with the noise margin. Every path above the margin is differential, and its offset lies within the receiver's common-mode range.

<!-- rule: XTK-18 -->
### Differential Impedance Target
- **Action**: Design each pair to the differential impedance its component maker or interface specification names. Calculate width and gap for that value with a field solver, and enter both in the impedance table.
- **Limit / Target** (standard value): Zdiff = 100 Ω or 85 Ω. For LVDS each trace is a 50 Ω line.
- **Conditions**: If the two traces are far enough apart not to interact, each one is a line of Zdiff / 2: 50 Ω for 100 Ω, 42.5 Ω for 85 Ω. If they are close, each lowers the impedance of the other, and both must be narrower. Tolerance and impedance table are in [impedance-control.md](./impedance-control.md).
- **Exceptions / Trade-offs**: The sources disagree. One rejects a differential impedance target and wants two independent 50 Ω lines. Others demand a calculated pair at 100 or 85 Ω. With widely spaced traces both give the same board at 100 Ω, but not at 85 Ω. Default: state Zdiff and the gap, and prefer the wide gap of XTK-19. The termination has to match: [transmission-lines-and-terminations.md](./transmission-lines-and-terminations.md).
- **How to Check**: The solver result for the drawn W, gap and stackup equals the target within tolerance on every layer the pair uses. The target has a datasheet or specification beside it.

<!-- rule: XTK-19 -->
### Gap Inside a Pair: Together but Not Tight
- **Action**: Route the two traces of a pair along the same path, on the same layer, with the calculated gap between them. Make that gap wide enough that they hardly couple. Do not squeeze them together to gain noise immunity.
- **Limit / Target** (rule of thumb): The sources give no gap. Default: start with the reduced spacing of XTK-03 between the two traces (3 × H in microstrip, 2 × H in stripline) or more, then calculate Zdiff. Use a smaller gap only if density or a specification asks for it, and calculate the width for that gap.
- **Conditions**: A common path makes equal length, equal layers and equal surroundings easy (XTK-21). It is not needed for the receiver, which only wants two clean edges that arrive together.
- **Exceptions / Trade-offs**:
  - The sources disagree. One says to route pairs together with precise width and gap, or they act as two single-ended lines. Another says the traces may run apart, and that each is a noise source for the other. Both agree on equal length, constant impedance and distance to other nets. This rule keeps the common path and drops the tight gap.
  - Harm of a tight gap: narrower traces with more skin-effect loss, or a smaller terminating resistor and less signal, and slower edges at the receiver.
  - The traces may separate, for example around a via or pin, if each keeps Zdiff / 2 on its own and the lengths still match. With a closely coupled pair the impedance rises where the gap opens, so keep such places short.
- **How to Check**: The class has a width and a gap per layer. An offset broadside pair on flex may use two layers, here and in XTK-21: [flex-and-rigid-flex.md](./flex-and-rigid-flex.md) (FLX-25). Report gap changes along each pair: apart from pin escapes the gap is constant, or both traces are wide-gap lines of Zdiff / 2.

<!-- rule: XTK-20 -->
### Distance From a Pair to Everything Else
- **Action**: Keep extra spacing between a pair and all other traces and vias. Do not run other signals parallel to a pair, or to other length- or impedance-controlled traces, for long distances.
- **Limit / Target** (rule of thumb): No general distance is given for pairs. Of two example class tables, one keeps LVDS 12 mil (0.30 mm) from MOS logic, the other more than 25 mil (0.64 mm) from all other classes. Default: the class spacing of XTK-11.
- **Conditions**: A neighbor couples mostly into the nearer trace, so its noise appears between the two traces and the receiver sees it (XTK-31). This includes neighboring pairs.
- **Exceptions / Trade-offs**: Ground vias at a layer change belong next to the pair (XTK-21). Runs that are short by XTK-10 may be closer if the calculated noise fits the budget.
- **How to Check**: DRC of the pair class against all other nets and signal vias. The parallel-run report shows no other net at or above the critical length inside the class spacing.

<!-- rule: XTK-21 -->
### Symmetry of the Two Halves
- **Action**: Give both traces of a pair the same length, layers, number of vias, reference plane and surroundings, including the glass weave below them. Apply every rule for single-ended nets to each half as well: impedance, termination, topology and spacing.
- **Limit / Target** (physical limit): Signal = D+ − D−. Common-mode voltage = (D+ + D−) / 2. Any difference in time or shape between the halves turns signal into common-mode voltage.
- **Conditions**: At a layer change put ground vias near both signal vias, in a symmetrical pattern: [grounding-and-return-paths.md](./grounding-and-return-paths.md).
- **Exceptions / Trade-offs**: Long, very fast pairs that run straight along the weave can get skew from the glass itself. Limits and the zigzag cure are in [high-speed-materials-and-loss.md](./high-speed-materials-and-loss.md).
- **How to Check**: Compare the two nets of each pair in the report: same layers, same via count, length difference within XTK-23. View each layer change: the ground vias mirror each other about the center line of the pair.

<!-- rule: XTK-22 -->
### From a Twisted-Pair Cable to the Board
- **Action**: Continue the cable pair as two independent traces, each with half the differential impedance of the cable. Terminate each trace in the same value to the termination voltage of the logic.
- **Limit / Target** (typical value): Cable about 100 Ω between its two wires, so two 50 Ω traces and two 50 Ω terminations.
- **Conditions**: The cable then sees the same impedance between its wires on the board, and nothing reflects at the connector.
- **Exceptions / Trade-offs**: If the traces run close together, narrow them until the pair is back at the cable impedance. One resistor of twice the line impedance across the pair can replace two in LVDS: [transmission-lines-and-terminations.md](./transmission-lines-and-terminations.md). Links with transformers follow the maker's design guide. Cable shield connections are in [emc-emi-and-esd.md](./emc-emi-and-esd.md).
- **How to Check**: The cable datasheet gives Zdiff. The impedance table shows this value for the pair, or half of it for each trace.

<!-- rule: XTK-23 -->
### Allowed Length Mismatch Inside a Pair
- **Action**: Limit total skew by the fastest receiver edge and any tighter interface or data sheet limit. Convert the routing share to length.
- **Limit / Target** (physical limit): Maximum mismatch = receiver edge time × velocity. Velocity = 11.8 / √Dk in/ns (300 / √Dk mm/ns), about 6 in/ns (150 mm/ns) in FR-4 and the table.
- **Conditions**: Edges must cross on their straight slopes. Flat crossings cause timing uncertainty and jitter.
- **Exceptions / Trade-offs**:
  - The physical limit is a ceiling. Reserve worst-case glass weave and other skew first. Default routing allowance = remaining time × velocity. Keep strict limits strict after subtraction.
  - Near 2.5 Gb/s one source tolerates 50 ps. Another simulation shows a smaller eye at 40 ps. Default total < 40 ps. Aim well below that for routing. For example, with 15 ps reserved and no tighter limit, routing skew must be < 25 ps, giving < 0.15 in (3.81 mm) at 6 in/ns.
- **How to Check**: Compare absolute length mismatch including vias with the remaining allowance. Document receiver edge, velocity and reserves. Without a routing allocation, show worst-case total skew by calculation or simulation including weave. Missing bounds leave compliance `unverified`. No fixed percentage goes to routing.

| Example | Skew (ps) | Length (in / mm) |
| :--- | :--- | :--- |
| Pair rule of one high-speed serial class | 10 | 60 mil / 1.5 |
| Simulated 2.5 Gb/s pair, eye smaller than without skew | 40 | 0.24 / 6 |
| Called tolerable at 2.4 Gb/s | 50 | 0.30 / 7.6 |
| Simulated 2.5 Gb/s pair, eye smaller still | 80 | 0.48 / 12 |
| Laptop display LVDS, 75 MHz, 13.3 ns bit period | 400 | 2.4 / 61 |

<!-- rule: XTK-24 -->
### No Length Tuning Inside the Tolerance
- **Action**: Compare the mismatch of the normally routed pair with its limit (XTK-23) first. Add tuning only if the limit is exceeded. Set pair and class tolerances as loose as signal integrity allows.
- **Conditions**: One corner in a pair stays within the 0.30 in example of XTK-23. With a limit of 2.4 in it is almost impossible to fail.
- **Exceptions / Trade-offs**: Looser tolerances save layout area and time. Keep to an interface specification even where the calculation would allow more.
- **How to Check**: List all pairs with tuning structures. Each one would fail its limit without them.

<!-- rule: XTK-25 -->
### Matching a Bus and Its Clock
- **Action**: Route the clock or strobe of a bus along the same path as its data lines, and avoid large differences in length. Give the match inside a pair and the match across the bus as two separate values.
- **Limit / Target** (rule of thumb): Take the bus value from the timing budget: allowed time difference × velocity (XTK-23). In one example class the pairs match to 60 mil (1.5 mm) and the bundle to 2.4 in (61 mm).
- **Conditions**: Data and clock edges must line up at the receiver. The higher the rate, the tighter the match.
- **Exceptions / Trade-offs**: The same path does not mean minimum spacing: the clock keeps the distance of XTK-11 from its data lines. Memory interfaces have their own values: use the controller's design guide.
- **How to Check**: Length report per bus with the clock as reference. The largest difference lies within the class value, and that value traces back to a timing calculation or datasheet.

<!-- rule: XTK-26 -->
### Net Length Prediction and Detour Limit
- **Action**: Before routing, estimate each timed net by Manhattan length: sum of X plus Y pin-to-pin distances along its routing order. Cap extra routed length by a detour limit from allowed extra delay, never a percentage.
- **Limit / Target** (physical limit): Detour length in inches = allowed extra delay in ns × 11.8 / √Dk. Example: 100 ps at Dk 4 gives 0.59 in (15 mm).
- **Conditions**: Nets whose timing budget rests on the predicted length. Take Dk from the laminate data for your construction: [high-speed-materials-and-loss.md](./high-speed-materials-and-loss.md).
- **Exceptions / Trade-offs**:
  - The source uses Dk 3.7 for most high-Tg FR-4 multilayers, and elsewhere about 4 at 1 GHz and above. Without better data use 4: it gives the shorter length.
  - Do not route diagonally to save delay. The first wires gain, later ones become longer.
  - Length added on purpose for matching counts as detour too. If it exceeds the limit, rerun the timing with the real length.
- **How to Check**: Routed length minus Manhattan length of each timed net is within the detour limit, or timing was rerun with the real length.

<!-- rule: XTK-27 -->
### Adding Length: Trombone or Serpentine
- **Action**: To lengthen many nets on X-Y routed boards, extend their long X and Y segments (trombone). Use a serpentine only for few nets with space around them. Do the tuning early, while via sites and channels are free.
- **Limit / Target** (rule of thumb): In a serpentine leave 3 to 4 × W between neighboring loops. Default: also no less than the reduced S of XTK-03.
- **Conditions**: With loops too close, the signal jumps across and skips part of the added length. Loops are parallel traces, so 3 × W alone is too little where W is smaller than H.
- **Exceptions / Trade-offs**:
  - The sources disagree. One rejects serpentines: they block X and Y routing and all via sites in their area, which hurts most at high layer counts. Another uses them with the gap above. Default: trombone on dense multilayer boards.
  - Where the reduced S does not fit, as on thick two-layer boards, keep at least 3 × W and simulate the delay.
  - A trombone needs vias at its turns. Where vias are to be avoided, as on gigabit links ([impedance-control.md](./impedance-control.md)), use a serpentine on one layer.
- **How to Check**: Measure the gap between loops, edge to edge: at least 3 × W, and at least the reduced S of XTK-03 unless a simulation shows the full added delay. Compare the simulated or measured delay with the length report for one tuned net.

## Common Pitfalls, Myths & Trade-offs

<!-- rule: XTK-28 -->
### Myth: A Guard Trace Stops Crosstalk
- **Action**: Do not add ground or guard traces between signals over a plane. Use the room for spacing.
- **Limit / Target** (calculated example): Stripline, 5 mil lines and spaces, H = 5 mil: 12 percent. Making room for a 5 mil guard trace and a second gap raises S to 15 mil, and crosstalk falls to 2 percent. The distance does that, not the trace.
- **Conditions**: Test boards with and without the grounded trace at equal spacing showed only a small difference. A trace is not a real ground, even with both ends tied to the plane, and it takes up via sites.
- **Exceptions / Trade-offs**:
  - Without a plane it differs. In flex and flat cable grounded conductors between and beside two lines cut their mutual capacitance to about an eighth. A grounded conductor left inductive crosstalk unchanged: [flex-and-rigid-flex.md](./flex-and-rigid-flex.md). Floating ones make it slightly worse.
  - One source suggests ground traces around a group of noisy traces. Follow it only on boards without a continuous plane, where these traces serve as the return path.
  - Copper pour between signals does not isolate them either: [grounding-and-return-paths.md](./grounding-and-return-paths.md). For a stitched via row see XTK-15.
- **How to Check**: Search for ground traces that run between signals on layers with a plane next to them. Each is a coplanar ground, a via fence by XTK-15 or a reference conductor by XTK-14, or it is removed.

<!-- rule: XTK-29 -->
### Guard Segments That Resonate
- **Action**: If a parallel ground or unused trace segment has to stay, make sure that it cannot resonate at a frequency the design uses. Otherwise remove it.
- **Limit / Target** (physical limit): A row of parallel segments, each a quarter wavelength long and grounded at alternating ends, is a band pass filter. Quarter wavelength in inches = 2.95 / (f × √Dk), f in GHz: about 1.5 in (37 mm) at 1 GHz and Dk 4.
- **Conditions**: Filters also form with both ends grounded or both open, and they couple across wide gaps.
- **Exceptions / Trade-offs**: Failure example: a supercomputer backplane had 70 Ω lines 20 mil (0.51 mm) above the plane, with guard traces between them to make up for the height. The segments resonated at the clock frequency and the machine was unstable. Only a new layout with proper spacing helped.
- **How to Check**: List ground and unconnected segments that run parallel to signals. Each has ground vias along its whole length at the pitch of XTK-15, or is much shorter than a quarter wavelength at the highest signal frequency, or a simulation up to that frequency shows no coupling peak.

<!-- rule: XTK-30 -->
### Limiting Parallel Length as the Only Cure
- **Action**: On dense boards with fast edges do not try to control backward crosstalk with a maximum parallel length. Set spacing and height so that the saturated value is acceptable for any length.
- **Limit / Target** (modeled example from a simulation): Halving a parallel run from 12 to 6 in (305 to 152 mm), both above the critical length, gave no reduction at 590 ps edges.
- **Conditions**: Against backward crosstalk the limit must lie below the critical length (XTK-10): 1.5 in (38 mm) at 0.5 ns, under 1 in (25 mm) at 0.3 ns. That makes a dense board impossible to route.
- **Exceptions / Trade-offs**: Short parallel runs, advised by several sources, help in three cases: runs below the critical length (XTK-10), common with slow edges on small boards; forward crosstalk in microstrip (XTK-08); short stretches where the spacing cannot be kept.
- **How to Check**: A length limit against backward crosstalk is below the lower value of XTK-10; otherwise the class needs a spacing rule. One against forward crosstalk in microstrip keeps the forward noise of XTK-08 within the limit of XTK-02.

<!-- rule: XTK-31 -->
### Myth: Side-by-Side Routing Rejects Nearby Noise
- **Action**: Keep other traces away (XTK-20). The receiver may see unequal crosstalk.
- **Limit / Target** (calculated example only): One aggressor beside stripline, planes 15 mil (0.38 mm) apart, heights, widths and gaps 5 mil (0.13 mm). The receiver sees the difference.
- **Conditions**: In free space pickup is nearly equal. Near a plane the field decays quickly with distance.
- **Exceptions / Trade-offs**: Equal pickup assumes a distant source relative to pair spacing or identical exposure. Ground offsets are rejected (XTK-17).
- **How to Check**: For the nearest aggressor use XTK-04 at both distances only for matching same-layer geometry. Multiply the difference in coupling fractions by aggressor swing. For vertical or other unlisted structures simulate the actual stackup and coupling to both traces (XTK-02). Compare differential noise in volts with receiver margin.

| Pair arrangement | Near trace | Far trace | Difference |
| :--- | :--- | :--- | :--- |
| Side by side on one layer | 12% | 2% | 10% |
| One above the other | 12% | 1% | 11% |

<!-- rule: XTK-32 -->
### Changes That Hardly Lower Crosstalk
- **Action**: Do not spend money on thinner copper or a lower Dk to fix crosstalk, nor expect a wider or narrower trace to help by itself. Change S or H, or shorten the parallel run in the cases of XTK-30.
- **Limit / Target** (modeled example from a simulation): In the bus of XTK-06, 0.5 oz instead of 1 oz copper, and Dk 3.8 instead of 4.3, each changed far-end noise by about 0 percent.
- **Conditions**: Above the critical length, backward crosstalk depends on S and H, not on W or Dk.
- **Exceptions / Trade-offs**: A lower Dk or a narrower trace helps indirectly: the plane can move closer at the same impedance (XTK-06). Some sources list Dk as a factor, since capacitive coupling grows with it. Its effect on side-by-side traces near a plane was negligible in the simulation.
- **How to Check**: A change request for crosstalk names a new S or H, or a shorter run that fits XTK-30, not only copper or laminate.

<!-- rule: XTK-33 -->
### Minimum Spacing Left in the Autorouter
- **Action**: Set class spacing before autorouting sensitive or fast nets. Avoid router minima such as 4 mil lines and spaces.
- **Limit / Target** (rule of thumb): Meet XTK-02 or XTK-03 and, for noise-sensitive nets, exceed 6 mil (0.1524 mm) outside qualifying escapes. XTK-12 alone gives no exemption.
- **Conditions**: Tight spacing helps routing but raises coupling steeply. At H = 5 mil, halving 10 mil spacing more than doubles coupling.
- **Exceptions / Trade-offs**: One unknown stackup shows little gain beyond 7 mil. XTK-04 shows gains through 15 or 20 mil. Pin escapes may use fab minimum if short under XTK-10 and within budget. Keep XTK-12 bus checks.
- **How to Check**: Report actual class minima. At 6 mil a normal sensitive segment fails. A listed 6 mil pin escape can pass if the fab permits it, the run is shorter than XTK-10's lower boundary and calculated noise fits the budget. For a bus also check width and simulate both neighbors per XTK-12.

## Related Topics

- [impedance-control.md](./impedance-control.md): width, tolerance, impedance table, vias in fast nets.
- [critical-length-reflections-and-noise.md](./critical-length-reflections-and-noise.md): noise budget, rise time, SSN.
- [transmission-lines-and-terminations.md](./transmission-lines-and-terminations.md): termination of pairs and buses, topology.
- [grounding-and-return-paths.md](./grounding-and-return-paths.md): shared returns, return vias, copper pour.
- [stackup-and-materials.md](./stackup-and-materials.md): signal height and layer pairs.
- [high-speed-materials-and-loss.md](./high-speed-materials-and-loss.md): Dk, loss, glass weave skew.
- [layout-setup-and-routing-strategy.md](./layout-setup-and-routing-strategy.md): net classes, layer directions, example class table.
- [placement-and-floorplanning.md](./placement-and-floorplanning.md): analog and digital regions.
- [emc-emi-and-esd.md](./emc-emi-and-esd.md): board edges, connector ground pins, cable shields.
- [flex-and-rigid-flex.md](./flex-and-rigid-flex.md): guard conductors.
- [clearance-creepage-and-spacing.md](./clearance-creepage-and-spacing.md): spacing for voltage and isolation.
- [dfm-and-fabrication.md](./dfm-and-fabrication.md): minimum trace and space.

## Not Covered Here

- Op-amp layout beyond XTK-13 and XTK-14: use the op-amp datasheet layout section.
- Guard rings for high-impedance nodes (not the guard traces of XTK-28): use datasheets and vendor notes for low-leakage op-amps.
- USB 2.0, USB 3.x and SuperSpeed, HDMI, DisplayPort and eDP, PCI Express, MIPI CSI and DSI, SATA (impedance, skew and length limits, lane rules, AC coupling capacitors): use the interface specification and the IC vendor's hardware design guide.
- Ethernet PHY, magnetics, RJ45 and PoE: use the PHY vendor's hardware design guide, magnetics datasheet and IEEE 802.3.
- RS-485, RS-422 and RS-232 (termination place, bias, stubs): use TIA-485, TIA-422, TIA-232 and the transceiver datasheet.
- RF, analog and mixed-signal routing beyond general rules: for converters use the ADC datasheet.
- Coplanar waveguide with ground, and width and gap tables for a given differential impedance: use a field solver or the fab's impedance calculator.

## Quick Review Checklist

- [ ] Sensitive nets were checked for neighbors on their own layer and those above and below (XTK-01)
- [ ] Compare each class's crosstalk with its budget using the actual S and H. Mark missing limits or evidence `unverified` separately from spacing (XTK-02)
- [ ] Without a calculation, parallel traces are 4 × H apart in microstrip and 3 × H in stripline, or at least 3 × H and 2 × H in tight areas (XTK-03)
- [ ] Microstrip and stripline have separate spacing values (XTK-04)
- [ ] Fab stackup matches the height used for crosstalk (XTK-02, XTK-05)
- [ ] Critical victims were checked at both ends; long or fast microstrip runs also for forward crosstalk (XTK-07, XTK-08)
- [ ] Adjacent signal layers without a plane between them have crossing directions (free on boards with only two routing layers), and no traces run above each other in parallel, except the halves of a calculated broadside pair (XTK-09)
- [ ] Parallel runs at or above the critical length meet the class spacing (XTK-10)
- [ ] Clocks, strobes and switching nodes are in a class with at least 20 mil and the spacing of XTK-03 to other nets, apart from short calculated stretches (XTK-11)
- [ ] Reduce bus spacing only for like signals switching together. Keep ≥1 × W, simulate both neighbors against the noise budget and apply XTK-33 to sensitive nets. Clocks and strobes follow XTK-11 (XTK-12)
- [ ] No fast line runs beside a high-impedance or analog node within the class spacing, or above or below it without a plane between (XTK-13)
- [ ] Maximum adjacent fence pitch center to center ≤ λ/20 at highest relevant frequency (CRL-02 for digital). Round the limit down to the grid. Fences avoid isolation barriers (XTK-15)
- [ ] Paths with a ground offset above the noise margin are differential, and the offset lies within the receiver's common-mode range (XTK-17)
- [ ] Each pair has a Zdiff target from a datasheet or specification, and a solver result for its width and gap on every layer (XTK-18)
- [ ] The gap inside a pair is constant apart from escapes, or both traces are independent lines of Zdiff / 2 (XTK-19)
- [ ] Other nets and signal vias keep the class spacing from pairs, apart from short calculated stretches (XTK-20)
- [ ] Both halves of a pair use the same layers and number of vias, with symmetrical ground vias at layer changes; an offset broadside pair on flex may use two layers (XTK-19, XTK-21)
- [ ] A pair that continues a cable has the cable's differential impedance (XTK-22)
- [ ] Pair mismatch including vias fits the routing share after weave and other skew, or total skew meets receiver edge, specification and applicable default (XTK-23)
- [ ] Only pairs that would fail their limit have tuning (XTK-24)
- [ ] Bus and clock match within a value from the timing budget (XTK-25)
- [ ] Each timed net exceeds its Manhattan length by at most a detour limit worked out from delay, not percent, or timing was rerun with the real length (XTK-26)
- [ ] Serpentine loops are at least 3 × W apart, and at least the reduced S of XTK-03 unless a simulation shows the full added delay (XTK-27)
- [ ] No guard traces between signals over a plane, except coplanar grounds, stitched via fences and analog reference conductors (XTK-28)
- [ ] Parallel ground and unconnected segments have ground vias along their whole length at the pitch of XTK-15, are much shorter than a quarter wavelength at the highest signal frequency, or show no coupling peak in a simulation (XTK-29)
- [ ] Each parallel-length limit against backward crosstalk is below the critical length; one against forward crosstalk in microstrip keeps the calculated noise within the budget (XTK-30)
- [ ] Differential noise from the nearest aggressor fits receiver margin, with simulation for unlisted geometries including vertical pairs (XTK-31)
- [ ] Sensitive and fast nets meet class spacing and sensitive nets also exceed 6 mil, except listed pin escapes at or above fab minimum, shorter than XTK-10's lower boundary and calculated within budget. Retain XTK-12 bus checks (XTK-33)
