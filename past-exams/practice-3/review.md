# Practice Exam 3 · Review after attempting

[Question index](questions.md) · [Formula bank](../../exam-preparation/formula-bank.md) · [Mistake log](../../exam-preparation/mistakes.md)

**Contains hints.** These are suggested methods inferred from the prompts and lecture material. Official solutions were left unopened. Formula links identify relevant tools or background. The problem’s own model takes precedence.

## Q1

| Part | Formula or source | Approach and potential trap |
| --- | --- | --- |
| 1.1 | [L2 F06](../../lectures/02-nanometer-mosfets/formulas.md#f06), [L8 F01](../../lectures/08-sequential-circuits/formulas.md#f01) | Check leakage and switching implications at fixed supply and geometry. |
| 1.2 | [L2 115–117](../../lectures/02-nanometer-mosfets/slides/02-nanometer-mosfets.pdf#page=18) | Use PMOS voltage polarities before reasoning about current magnitude. Distinguish velocity saturation from the square law. |
| 1.3 | [L8 F01](../../lectures/08-sequential-circuits/formulas.md#f01) | Trace overlap of conducting devices. Distinguish charging the load from current across the rails. |
| 1.4 | [L5 F01](../../lectures/05-cmos-gate-timing-analysis/formulas.md#f01) | Check logic parity and fan-out redistribution separately. Test universal claims using limiting loads. |
| 1.5 | [L3 F03](../../lectures/03-the-cmos-inverter/formulas.md#f03) | Compare earliest and latest threshold crossings using the same reference levels. |
| 1.6 | [L7 F02](../../lectures/07-wire-models-and-power/formulas.md#f02) | Use the frequency dependence of penetration depth. Check effective area and conductance signs. |
| 1.7 | Conceptual | Check dependence on stored state. Avoid inferring function from a signal name alone. |
| 1.8 | [L2 F06](../../lectures/02-nanometer-mosfets/formulas.md#f06), [L8 F01](../../lectures/08-sequential-circuits/formulas.md#f01) | Separate leakage mechanisms, temperature dependence and dynamic switching. |
| 1.9 | Lab procedure | Identify body contact and implant polarities from the process stack. Check against the actual 65 nm lab. |
| 1.10 | Lab procedure | Use module-level lab exceptions and the specified floating-input condition. Do not generalize cell-level waivers. |

## Q2

| Part | Formula or source | Approach and potential trap |
| --- | --- | --- |
| 2.1 | [L12 F01](../../lectures/12-memories/formulas.md#f01) | Select one word line at a time and check each bit-line path. Preserve the table bit ordering. |
| 2.2 | [L10 F02](../../lectures/10-adders-and-other-logic-circuits/formulas.md#f02) | Label group ranges and required outputs before assigning cell types. Check for gaps and overlap. |
| 2.3 | [L13 F01](../../lectures/13-near-and-in-memory-computing/formulas.md#f01) | Work interval by interval from the initial charge. Track threshold-limited writes and read polarity. |
| 2.4a | [L1 F02](../../lectures/01-introduction-and-basic-device-models/formulas.md#f02) | Mark driven and isolated nodes, then test for a complete discharge path. Separate the selection and storage signals. |
| 2.4b | [L1 F02](../../lectures/01-introduction-and-basic-device-models/formulas.md#f02) | Restart from the new precharge and storage state. Recheck which devices remain enabled. |
| 2.5 | [L11 F04](../../lectures/11-fixed-point-and-floating-point-arithmetic/formulas.md#f04) | Compare swapping two operands with regrouping three. State the operand and rounding assumptions. |

## Q3

| Part | Formula or source | Approach and potential trap |
| --- | --- | --- |
| 3.1 | [L2 F01](../../lectures/02-nanometer-mosfets/formulas.md#f01) | Use the actual source potential for both voltages. Solve current balance and check the region and rails. |
| 3.2 | [L2 F01](../../lectures/02-nanometer-mosfets/formulas.md#f01) | Apply the region equality before finding the resistor drop and current. Check the sign with the shifted rails. |

## Q4

| Part | Formula or source | Approach and potential trap |
| --- | --- | --- |
| 4.1 | [L6 F01](../../lectures/06-standard-cells-and-parasitics/formulas.md#f01) | Label connected nets first. Show rails, output and every independent transistor explicitly. |
| 4.2 | [L4 F01](../../lectures/04-cmos-gates-and-sizing/formulas.md#f01) | Derive the truth table and compare with required subfunctions. Check all offered applications. |
| 4.3 | [L4 F01](../../lectures/04-cmos-gates-and-sizing/formulas.md#f01) | Check complementary operation independently of literal graph duality. |
| 4.4 | [L6 F01](../../lectures/06-standard-cells-and-parasitics/formulas.md#f01) | Find a common traversal and reconstruct both uninterrupted diffusion rows. Audit every repeated net. |

## Q5

| Part | Formula or source | Approach and potential trap |
| --- | --- | --- |
| 5.1 | [L4 F02](../../lectures/04-cmos-gates-and-sizing/formulas.md#f02) | Normalize to the actual reference widths. Preserve given devices and verify all limiting series paths. |
| 5.2 | [L5 F05](../../lectures/05-cmos-gate-timing-analysis/formulas.md#f05) | Check legal starting charges, active paths and attached capacitances. Give the input pair and the Elmore sum. |
| 5.3 | [L5 F05](../../lectures/05-cmos-gate-timing-analysis/formulas.md#f05) | Enumerate only consecutive allowed states including wraparound. Justify comparisons from pre-existing charge and drive. |

## Q6

| Part | Formula or source | Approach and potential trap |
| --- | --- | --- |
| 6.1 | [L8 601](../../lectures/08-sequential-circuits/slides/08-sequential-circuits.pdf#page=39) | Trace data to the specified internal storage node before isolation. Use the given ideal complementary clock convention. |
| 6.2 | [L8 601](../../lectures/08-sequential-circuits/slides/08-sequential-circuits.pdf#page=39) | Follow the enabled path to the external output from the sampling edge. Avoid counting pre-edge work twice. |
| 6.3 | [L8 601](../../lectures/08-sequential-circuits/slides/08-sequential-circuits.pdf#page=39) | Use the earliest possible contamination relative to isolation. Give the symbolic expression before the numerical result. |

## Q7

| Part | Formula or source | Approach and potential trap |
| --- | --- | --- |
| 7.1 | [L9 F01](../../lectures/09-alternative-logic-styles/formulas.md#f01) | Read the pull-down condition of each stage before applying the fixed input for timing. |
| 7.2 | [L9 F01](../../lectures/09-alternative-logic-styles/formulas.md#f01), [L5 F02](../../lectures/05-cmos-gate-timing-analysis/formulas.md#f02) | Use the pull-up or pull-down appropriate to each edge. Include the lumped wire once and apply the given resistance approximation. |
| 7.3 | [L5 F04](../../lectures/05-cmos-gate-timing-analysis/formulas.md#f04) | Differentiate at fixed load, wire and pull-ups. Check physical roots and the minimum, including size-dependent capacitances. |
