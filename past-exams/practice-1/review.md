# Practice Exam 1 · Review after attempting

[Question index](questions.md) · [Formula bank](../../exam-preparation/formula-bank.md) · [Mistake log](../../exam-preparation/mistakes.md)

**Contains hints.** These are suggested methods inferred from the prompts and lecture material. Official solutions were left unopened. Formula links identify relevant tools or background. The problem’s own model takes precedence.

## Q1

| Part | Formula or source | Approach and potential trap |
| --- | --- | --- |
| 1.1 | [L2 115–117](../../lectures/02-nanometer-mosfets/slides/02-nanometer-mosfets.pdf#page=18) | Compare transfer curves at matched bias and geometry. Separate velocity saturation from channel-length modulation. |
| 1.2 | [L2 137](../../lectures/02-nanometer-mosfets/slides/02-nanometer-mosfets.pdf#page=29) | Trace the high-field region and distinguish oxide damage from latch-up. |
| 1.3 | [L8 F01](../../lectures/08-sequential-circuits/formulas.md#f01) | Check the overlap interval and peak current. Pure capacitive switching has a different voltage dependence. |
| 1.4 | [L2 F04](../../lectures/02-nanometer-mosfets/formulas.md#f04) | Check source potential, threshold and load separately. Logic swing alone does not establish speed. |
| 1.5 | [L6 396–399](../../lectures/06-standard-cells-and-parasitics/slides/06-standard-cells-and-parasitics.pdf#page=3) | Separate routing resources, area and fabrication cost. Avoid assuming direct leakage savings. |
| 1.6 | [L9 F03](../../lectures/09-alternative-logic-styles/formulas.md#f03) | Distinguish precharge, evaluation and floating storage before judging claims. |
| 1.7 | Conceptual | Compare full-custom and library constraints. Test absolute superlatives. |
| 1.8 | [L10 F01](../../lectures/10-adders-and-other-logic-circuits/formulas.md#f01) | Check simultaneous inversion of every input. Read the negative wording. |
| 1.9 | Lab procedure | Separate diffusion and implant from connection layers. Verify names against the lab. |
| 1.10 | Lab procedure | Match each tool name to a documented lab operation. Verify the negative prompt in the exercise material. |

## Q2

| Part | Formula or source | Approach and potential trap |
| --- | --- | --- |
| 2.1 | [L4 F01](../../lectures/04-cmos-gates-and-sizing/formulas.md#f01) | Track complement parity including the outer bar. Retain intermediate identities for the requested derivation. |
| 2.2 | [L1 F02](../../lectures/01-introduction-and-basic-device-models/formulas.md#f02), [L2 F04](../../lectures/02-nanometer-mosfets/formulas.md#f04) | Apply switch states and pass limits in order. Check isolated nodes against the given initial voltages. |
| 2.3a | [L8 585–587](../../lectures/08-sequential-circuits/slides/08-sequential-circuits.pdf#page=31) | Trace the latest valid change to storage relative to closure. Include the complementary clock delay where relevant. |
| 2.3b | [L8 585–587](../../lectures/08-sequential-circuits/slides/08-sequential-circuits.pdf#page=31) | Sum the enabled D-to-Q path. Do not substitute clock-to-Q. |
| 2.3c | [L8 585–587](../../lectures/08-sequential-circuits/slides/08-sequential-circuits.pdf#page=31) | Compare earliest data contamination with actual isolation. Retain signed time relative to the reference edge. |
| 2.4 | [L10 F03](../../lectures/10-adders-and-other-logic-circuits/formulas.md#f03) | Propagate arrival times through both candidates and the select line. Use the latest MUX input plus its delay and draw ties. |
| 2.5i | [L2 F01](../../lectures/02-nanometer-mosfets/formulas.md#f01), [L3 F05](../../lectures/03-the-cmos-inverter/formulas.md#f05) | Combine the stated long-channel saturation current with the delay model. Hold geometry, mobility and load fixed. |
| 2.5ii | [L7 F05](../../lectures/07-wire-models-and-power/formulas.md#f05) | Compare activity times capacitance times supply squared times frequency. State whether frequency tracks the speed limit. |
| 2.5iii | [L7 F05](../../lectures/07-wire-models-and-power/formulas.md#f05) | Compare power divided by frequency at fixed activity and load. Exclude the currents the prompt omits. |

## Q3

| Part | Formula or source | Approach and potential trap |
| --- | --- | --- |
| 3.1 | [L1 F02](../../lectures/01-introduction-and-basic-device-models/formulas.md#f02) | Draw the conducting path for each input extreme. The large resistance ratio is local to this part. |
| 3.2 | [L2 F01](../../lectures/02-nanometer-mosfets/formulas.md#f01) | Equate resistor current and PMOS current magnitude. Check the resulting source-referenced region inequalities. |
| 3.3 | [L2 F01](../../lectures/02-nanometer-mosfets/formulas.md#f01) | Combine the boundary condition with current balance. Reject roots outside the rails or with the device off. |
| 3.4 | [L3 F01](../../lectures/03-the-cmos-inverter/formulas.md#f01) | Place computed boundaries and endpoints before sketching. Label regions and both axes. |

## Q4

| Part | Formula or source | Approach and potential trap |
| --- | --- | --- |
| 4a | [L4 F01](../../lectures/04-cmos-gates-and-sizing/formulas.md#f01) | Enumerate all conducting paths including the bridge. Verify mutual exclusion and full coverage. |
| 4b | [L4 F02](../../lectures/04-cmos-gates-and-sizing/formulas.md#f02) | Match worst path resistances to the specified reference. Respect fixed widths and shared devices across paths. |
| 4c | [L5 F05](../../lectures/05-cmos-gate-timing-analysis/formulas.md#f05) | Compare permitted transitions, initial charge and final conducting trees. Use shared resistance times capacitance and retain the symbolic sum. |

## Q5

| Part | Formula or source | Approach and potential trap |
| --- | --- | --- |
| 5a | [L4 F01](../../lectures/04-cmos-gates-and-sizing/formulas.md#f01) | Trace diffusion islands and contacts, then verify input complements and identify a layout cost. |
| 5b | [L6 F01](../../lectures/06-standard-cells-and-parasitics/formulas.md#f01) | Map each poly crossing to a transistor. Keep the four original labels. |
| 5c | [L6 F01](../../lectures/06-standard-cells-and-parasitics/formulas.md#f01) | Use nets as vertices and transistors as edges. Seek one gate sequence valid in both graphs. |
| 5d | [L6 F01](../../lectures/06-standard-cells-and-parasitics/formulas.md#f01) | Transfer that order to both rows. Check rail ties and repeated internal nets. |
| 5e | [L9 708](../../lectures/09-alternative-logic-styles/slides/09-alternative-logic-styles.pdf#page=42) | Check precharge and evaluation polarity through the output stage. Include the requested retention device. |
| 5f | [L9 708](../../lectures/09-alternative-logic-styles/slides/09-alternative-logic-styles.pdf#page=42), [L6 F01](../../lectures/06-standard-cells-and-parasitics/formulas.md#f01) | Map every device in the schematic, including clock and feedback. Check dynamic and output nodes remain distinct. |

## Q6

| Part | Formula or source | Approach and potential trap |
| --- | --- | --- |
| 6a | [L5 F03](../../lectures/05-cmos-gate-timing-analysis/formulas.md#f03) | Sum stage RC delays as a function of size. Differentiate and give the minimum with dimensions. |
| 6b | [L5 F02](../../lectures/05-cmos-gate-timing-analysis/formulas.md#f02), [L5 F04](../../lectures/05-cmos-gate-timing-analysis/formulas.md#f04) | Mark each output direction first. Recompute resistance from width and retain intrinsic load in the delay. |
| 6c | [L5 F02](../../lectures/05-cmos-gate-timing-analysis/formulas.md#f02), [L5 F04](../../lectures/05-cmos-gate-timing-analysis/formulas.md#f04) | Repeat for the opposite active networks. Reusing the previous resistance reverses the comparison. |
| 6d | [L5 F02](../../lectures/05-cmos-gate-timing-analysis/formulas.md#f02) | Compare both directions for one realizable size at fixed input and load. Separate optima need not coexist. |
