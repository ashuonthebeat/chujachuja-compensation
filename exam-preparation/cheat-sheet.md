# Six-side plan

[Dashboard](../README.md) · [Official rules](../course/exam-information/README.md) · [Formula bank](formula-bank.md) · [Paper evidence](../past-exams/analysis.md)

**Draft for three double-sided A4 sheets.** This is a space budget for handwriting. The 17 formulas marked CHEAT SHEET are candidates. Keep definitions and limiting conditions adjacent to each one. The remaining space is for diagrams and procedures.

The three practice papers devote 143/300 marks to gate design, layout and path optimization combined. Sides 2 and 3 and part of side 4 support these linked tasks. The broad conceptual block accounts for another 60/300. Leave room for lab-specific facts and the full current topic list. Percentages below are proposed fractions of a side, independent of mark weights.

## Side 1

**Sheet 1 front · Devices and inverter DC**

- 45% · NMOS and PMOS region table with signed voltages, equality boundaries and a short operating-point check. Show the model change for short channels.
- 30% · VTC axes, switching point, noise-margin labels and the current-to-resistance estimate. Mark the voltage range used to estimate resistance.
- 25% · Diode model choice, body-bias sign and pass-device limiting levels. Reserve a small corner for the rail and units check.

[Diode current and forward drop](../lectures/01-introduction-and-basic-device-models/formulas.md#f01) · [Long-channel operating regions](../lectures/02-nanometer-mosfets/formulas.md#f01) · [Body effect](../lectures/02-nanometer-mosfets/formulas.md#f03) · [Equivalent on-resistance](../lectures/03-the-cmos-inverter/formulas.md#f05)

Every Q3 uses a device model. Only use the lecture law when the prompt has not supplied a different one.

## Side 2

**Sheet 1 back · Gate design and layout**

- 35% · Reference width ratio, limiting paths, fixed widths and late-input placement. Include one small example of a shared transistor.
- 40% · Side-by-side PUN and PDN graphs, shared Euler order, colour key, rails, contacts and a stick-to-schematic checklist.
- 25% · Dynamic versus domino sketches with clock phase and keeper, charge sharing, ratioed gate and transmission-gate cues.

[Static width sizing](../lectures/04-cmos-gates-and-sizing/formulas.md#f02) · [Dynamic charge sharing](../lectures/09-alternative-logic-styles/formulas.md#f03)

Layout blocks carry 55 marks across the sample. Two papers combine layout with dynamic logic.

## Side 3

**Sheet 2 front · Delay and optimal sizing**

- 35% · Active-edge resistance, intrinsic and external load, Miller condition and a branching example. Label rising and falling paths separately.
- 30% · Conditions for equal stage effort, backward sizing and stage-count parity. Keep a short differentiation route for fixed side loads.
- 35% · Elmore shared-path sketch with initial node voltages, best and worst transition checks, time constant versus propagation delay.

[Miller load](../lectures/03-the-cmos-inverter/formulas.md#f04) · [Directional path delay](../lectures/05-cmos-gate-timing-analysis/formulas.md#f02) · [Optimum chain sizing](../lectures/05-cmos-gate-timing-analysis/formulas.md#f03) · [Elmore delay](../lectures/05-cmos-gate-timing-analysis/formulas.md#f05)

All papers ask for an Elmore estimate and a changed path model. Use this side first in a timed lookup test.

## Side 4

**Sheet 2 back · Interconnect, power and lab facts**

- 35% · Plate and fringe terms, sheet resistance, skin depth and a lumped versus distributed line comparison with units per length.
- 35% · Energy per switch versus cycle, activity conventions, crossover and leakage, and what stays fixed under voltage scaling.
- 30% · Reserve for verified E3–E8 process layers, tool names, DRC context, typical delay, supply and capacitance. Do not invent missing values.

[Wire capacitance](../lectures/07-wire-models-and-power/formulas.md#f03) · [Distributed RC wire](../lectures/07-wire-models-and-power/formulas.md#f04)

Every Q1 ends with lab items. E12 interview slides 92–107 give useful prompts while the earlier session handouts are missing.

### Useful maths

**Arithmetic series** · For $N$ terms with constant spacing, the sum is $N(a_1+a_N)/2$.

$$
\sum_{k=1}^{N} k = 1+2+\cdots+N = \frac{N(N+1)}{2}
$$

Use for [equal RC segments on L7 slide 473](../lectures/07-wire-models-and-power/slides/07-wire-models-and-power.pdf#page=15) or a [stack with equal node capacitances](../lectures/06-standard-cells-and-parasitics/formulas.md#f02).

## Side 5

**Sheet 3 front · Sequential timing and arithmetic paths**

- 45% · Launch and capture edge diagram, propagation versus contamination, skew sign and a two-row setup/hold check including feedback.
- 25% · Transparent latch closing edge, internal storage point, mixed edges, reset and synchronizer sketches from E12.
- 30% · Carry recurrence, ripple, skip and select path cues, latest MUX input and short reminders for multiplier partial products.

[Setup and maximum frequency](../lectures/08-sequential-circuits/formulas.md#f02) · [Hold condition](../lectures/08-sequential-circuits/formulas.md#f03) · [Adder path timing](../lectures/10-adders-and-other-logic-circuits/formulas.md#f03)

Sequential timing and adders occur in all three. Keep prefix principles compact. Detailed prefix graph patterns are outside the specified depth.

## Side 6

**Sheet 3 back · Number formats and memories**

- 30% · Two’s complement scaling, signed range, rounding versus truncation, wrap versus saturation, floating-point special cases.
- 40% · NAND and NOR ROM polarity, 6T read/write paths, 3T versus 1T DRAM waveforms, precharge, sense and restore.
- 15% · Bit-line logic and reference sensing, plus small detector, comparator and barrel-shifter cues.
- 15% · Leave blank for repeated mistakes or high-cost lookups found during independent timed attempts.

[Round and wrap](../lectures/11-fixed-point-and-floating-point-arithmetic/formulas.md#f02) · [3T DRAM storage level](../lectures/13-near-and-in-memory-computing/formulas.md#f01)

PE2 and PE3 test number formats. PE3 includes ROM and DRAM. Preserve in-memory computing because the current topic sheet includes it.

## Test before finalizing

For each lookup in a timed attempt, record seconds spent, whether it prevented an error and whether a quick derivation would have been faster. Remove redundant entries, keep a single home for shared formulas and adjust space using [retries](retry.md). Check handwriting at actual A4 size. Prepare a final version only on explicit request.
