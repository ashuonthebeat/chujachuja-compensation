# Practice Exam 2 · Review after attempting

[Question index](questions.md) · [Formula bank](../../exam-preparation/formula-bank.md) · [Mistake log](../../exam-preparation/mistakes.md)

**Contains hints.** These are suggested methods inferred from the prompts and lecture material. Official solutions were left unopened. Formula links identify relevant tools or background. The problem’s own model takes precedence.

## Q1

| Part | Formula or source | Approach and potential trap |
| --- | --- | --- |
| 1.1 | [L2 F01](../../lectures/02-nanometer-mosfets/formulas.md#f01) | Mark current and voltage reference directions. Keep signed current distinct from magnitude. |
| 1.2 | [L2 F06](../../lectures/02-nanometer-mosfets/formulas.md#f06), [L8 F01](../../lectures/08-sequential-circuits/formulas.md#f01) | At fixed supply, check overdrive, leakage and overlap current separately. |
| 1.3 | [L5 F01](../../lectures/05-cmos-gate-timing-analysis/formulas.md#f01) | Test parity and the division of effort across stages. Separate intrinsic and loaded delay. |
| 1.4 | [L8 F01](../../lectures/08-sequential-circuits/formulas.md#f01) | Check overlap duration and drive strengths. Avoid treating load and input slope as the same parameter. |
| 1.5 | [L7 F05](../../lectures/07-wire-models-and-power/formulas.md#f05) | Use the switched-capacitance sum including interconnect. State which geometry changes. |
| 1.6 | [L3 F06](../../lectures/03-the-cmos-inverter/formulas.md#f06) | Scale resistance and internal capacitance oppositely. Preserve the stated external load. |
| 1.7 | [L7 F01](../../lectures/07-wire-models-and-power/formulas.md#f01), [L7 F03](../../lectures/07-wire-models-and-power/formulas.md#f03) | Check resistance and parasitic capacitance separately. Distinguish signal frequency from propagation time. |
| 1.8 | [L9 708](../../lectures/09-alternative-logic-styles/slides/09-alternative-logic-styles.pdf#page=42) | Check allowed input transitions during evaluation and count the restoring stage. |
| 1.9 | Lab procedure | Verify tap placement, width grids and operating corners against lab evidence. |
| 1.10 | Lab procedure | Use the course tool tutorial. Keyboard shortcuts cannot be inferred from transistor physics. |

## Q2

| Part | Formula or source | Approach and potential trap |
| --- | --- | --- |
| 2.1 | [L4 F01](../../lectures/04-cmos-gates-and-sizing/formulas.md#f01) | Factor shared literals and use absorption. Verify complemented inputs against the original. |
| 2.2 | [L2 F04](../../lectures/02-nanometer-mosfets/formulas.md#f04) | Track active switches and local source voltages. Re-evaluate thresholds for each input row. |
| 2.3a | [L8 F02](../../lectures/08-sequential-circuits/formulas.md#f02) | Enumerate enabled data and feedback paths. Include relative clock arrival, then take the most restrictive period. |
| 2.3b | [L8 F03](../../lectures/08-sequential-circuits/formulas.md#f03) | Use contamination delays on each path. Preserve the negative hold specification and skew sign. |
| 2.4 | [L10 F03](../../lectures/10-adders-and-other-logic-circuits/formulas.md#f03) | Track carry, bypass select and MUX inputs separately. Compare final sums and carry outputs. |
| 2.5a | [L11 F01](../../lectures/11-fixed-point-and-floating-point-arithmetic/formulas.md#f01) | Weight the sign bit negatively and scale the signed integer by the binary point. |
| 2.5b | [L11 F02](../../lectures/11-fixed-point-and-floating-point-arithmetic/formulas.md#f02) | Scale, round and wrap to the specified total width. Check the resulting pattern by decoding. |

## Q3

| Part | Formula or source | Approach and potential trap |
| --- | --- | --- |
| 3.1 | Given I–V graph and Ohm’s law | Read slopes and breakpoints from the supplied graph. State all domains and check continuity and units. |
| 3.2 | Given I–V graph and Ohm’s law | Intersect the new law with the resistor load line. Test the assumed region instead of using a square law. |

## Q4

| Part | Formula or source | Approach and potential trap |
| --- | --- | --- |
| 4.1a | [L2 F04](../../lectures/02-nanometer-mosfets/formulas.md#f04) | Trace each switch configuration and check the quality of the passed levels before digitizing. |
| 4.1b | [L4 F01](../../lectures/04-cmos-gates-and-sizing/formulas.md#f01) | Compare the completed truth table with all input combinations. Preserve input ordering. |
| 4.2a | [L4 F01](../../lectures/04-cmos-gates-and-sizing/formulas.md#f01) | Build complementary networks and consider late input placement. Verify transistor count and output inversion. |
| 4.2b | [L4 F02](../../lectures/04-cmos-gates-and-sizing/formulas.md#f02) | Use the unusual reference ratio and enumerate feasible integer widths. Apply the area objective before timing tie-breaks. |
| 4.3 | [L5 F05](../../lectures/05-cmos-gate-timing-analysis/formulas.md#f05) | Check initial internal charge and parallel paths. Form the final RC network before weighting the moving capacitances. |

## Q5

| Part | Formula or source | Approach and potential trap |
| --- | --- | --- |
| 5a | [L6 F01](../../lectures/06-standard-cells-and-parasitics/formulas.md#f01) | Label nets at contacts and branches. A crossing alone need not be a connection. |
| 5b | [L4 F01](../../lectures/04-cmos-gates-and-sizing/formulas.md#f01) | Simplify the conduction function and reconstruct an equivalent smaller network. Compare truth tables. |
| 5c | [L6 F01](../../lectures/06-standard-cells-and-parasitics/formulas.md#f01) | Draw both optimized graphs and check each edge is consumed once in matching order. |
| 5d | [L9 685](../../lectures/09-alternative-logic-styles/slides/09-alternative-logic-styles.pdf#page=30), [L6 F01](../../lectures/06-standard-cells-and-parasitics/formulas.md#f01) | Check dynamic polarity, clock devices and continuity in each diffusion row. Distinguish dynamic from domino. |

## Q6

| Part | Formula or source | Approach and potential trap |
| --- | --- | --- |
| 6a | [L5 F02](../../lectures/05-cmos-gate-timing-analysis/formulas.md#f02) | Use the actual simultaneous transition and ratios. Count both branch input loads at the fork and only the traversed downstream delay. |
| 6b | [L5 F04](../../lectures/05-cmos-gate-timing-analysis/formulas.md#f04) | Hold the other sizes fixed and minimize the symbolic delay. Verify a positive minimum with the original expression. |
