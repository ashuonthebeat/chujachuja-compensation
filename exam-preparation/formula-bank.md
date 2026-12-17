# Formula bank

[Dashboard](../README.md) · [Six-side plan](cheat-sheet.md) · [Question index](../past-exams/analysis.md) · [Practice pack](practice-problems.pdf)

**48 selections.** Open a formula name for the complete expression, definitions, units, assumptions, traps and source links. Slide numbers are printed numbers. E12 uses its own numbering. PE1–PE3 refer to the supplied practice exams. P1–P15 refer to the problem pack. Some references test the same principle under a different model.

| Priority | Entries | Selection rule |
| --- | --- | --- |
| MEMORIZE | 13 | Fundamental relationships needed immediately. |
| CHEAT SHEET | 17 | Worth looking up under pressure because derivation is slow or mistakes are costly. |
| DERIVE | 11 | Reconstruct quickly from a known starting point. |
| REFERENCE | 7 | Useful in a narrower setting. Reassess after timed attempts. |

Priorities reflect the [current scope](../course/exam-information/exam-topics-hs2026.pdf), use in the three practice exams and reconstruction effort. Personal error history is still empty.

[L1](#l1) · [L2](#l2) · [L3](#l3) · [L4](#l4) · [L5](#l5) · [L6](#l6) · [L7](#l7) · [L8](#l8) · [L9](#l9) · [L10](#l10) · [L11](#l11) · [L12](#l12) · [L13](#l13)

## L1

**Introduction and basic device models** · [Practice](../lectures/01-introduction-and-basic-device-models/practice.md)

| Relationship | Priority | Compact form | Condition or check | Slides | Practice |
| --- | --- | --- | --- | --- | --- |
| [Diode current and forward drop](../lectures/01-introduction-and-basic-device-models/formulas.md#f01) | CHEAT SHEET | $I_D=I_S(e^{V_D/(n\phi_T)}-1)$ | Use the specified on-voltage for the switch model. | 54–55, 57–59 | [P6](practice-problems.pdf#page=13) |
| [MOS switch test](../lectures/01-introduction-and-basic-device-models/formulas.md#f02) | MEMORIZE | $V_{GS}>V_{Tn},\ V_{SG}>\lvert V_{Tp}\rvert$ | Recheck with the final source voltage. | 65–66, 70 | [PE1 Q2.2](../past-exams/practice-1/questions.md#q2), [PE2 Q2.2](../past-exams/practice-2/questions.md#q2), [P5](practice-problems.pdf#page=9) |

## L2

**Nanometer MOSFETs** · [Practice](../lectures/02-nanometer-mosfets/practice.md)

| Relationship | Priority | Compact form | Condition or check | Slides | Practice |
| --- | --- | --- | --- | --- | --- |
| [Long-channel operating regions](../lectures/02-nanometer-mosfets/formulas.md#f01) | CHEAT SHEET | $I_{DS,\mathrm{sat}}=\tfrac12\mu_n C_{ox}\tfrac WL(V_{GS}-V_{Tn})^2$ | Ideal saturation. Test the region before accepting a root. | 86, 93, 95–96, 149 | [PE1 Q3](../past-exams/practice-1/questions.md#q3), [PE3 Q3](../past-exams/practice-3/questions.md#q3), [P6](practice-problems.pdf#page=13) |
| [Channel-length modulation](../lectures/02-nanometer-mosfets/formulas.md#f02) | DERIVE | $I_{DS}\approx I_{DS,0}(1+\lambda V_{DS})$ | Saturation only. Check whether the question sets λ to zero. | 92–93, 149 | [PE1 Q3](../past-exams/practice-1/questions.md#q3), [PE3 Q3](../past-exams/practice-3/questions.md#q3) |
| [Body effect](../lectures/02-nanometer-mosfets/formulas.md#f03) | CHEAT SHEET | $V_T=V_{T0}+\gamma(\sqrt{2\lvert\phi_F\rvert+V_{SB}}-\sqrt{2\lvert\phi_F\rvert})$ | NMOS source minus bulk. | 98–100 | [PE1 Q2.5](../past-exams/practice-1/questions.md#q2), [P1.3](practice-problems.pdf#page=2) |
| [Pass-transistor voltage limits](../lectures/02-nanometer-mosfets/formulas.md#f04) | MEMORIZE | $V_{out,n}\approx\min(V_{in},V_G-V_{Tn})$ | Charging NMOS. Discharging PMOS uses a lower bound. | 152–154 | [PE1 Q2.2](../past-exams/practice-1/questions.md#q2), [PE2 Q2.2](../past-exams/practice-2/questions.md#q2), [PE3 Q2.3](../past-exams/practice-3/questions.md#q2), [P5](practice-problems.pdf#page=9) |
| [Gate capacitance](../lectures/02-nanometer-mosfets/formulas.md#f05) | MEMORIZE | $C_{gate}\approx C_{ox}WL,\ C_{ox}=\varepsilon_{ox}/t_{ox}$ | Area model. Check bias before partitioning. | 127–129 | [PE2 Q1.5](../past-exams/practice-2/questions.md#q1), [P3](practice-problems.pdf#page=6) |
| [Subthreshold leakage](../lectures/02-nanometer-mosfets/formulas.md#f06) | REFERENCE | $I_{DS}\approx I_s e^{(V_{GS}-V_T)/(n\phi_T)}$ | Below threshold, positive drain bias well above thermal voltage. | 124–125, 149 | [PE2 Q1.2](../past-exams/practice-2/questions.md#q1), [PE3 Q1.1 and Q1.8](../past-exams/practice-3/questions.md#q1) |

## L3

**The CMOS inverter** · [Practice](../lectures/03-the-cmos-inverter/practice.md)

| Relationship | Priority | Compact form | Condition or check | Slides | Practice |
| --- | --- | --- | --- | --- | --- |
| [VTC and switching threshold](../lectures/03-the-cmos-inverter/formulas.md#f01) | DERIVE | $V_{in}=V_{out}=V_M,\ I_{DSn}=-I_{DSp}$ | Both transistors in saturation at the usual trip point. | 167–175, 176–177 | [PE1 Q3](../past-exams/practice-1/questions.md#q3) (VTC method), [P1.6](practice-problems.pdf#page=2) |
| [Noise margins](../lectures/03-the-cmos-inverter/formulas.md#f02) | MEMORIZE | $NM_H=V_{OH}-V_{IH},\ NM_L=V_{IL}-V_{OL}$ | Compare guaranteed output to required input on each side. | 187–189 | [L3 clicker 192](../lectures/03-the-cmos-inverter/slides/03-the-cmos-inverter.pdf#page=17) |
| [RC delay and edge time](../lectures/03-the-cmos-inverter/formulas.md#f03) | MEMORIZE | $t_{pHL}\approx0.69R_{eqn}C_L,\ t_r\approx2.2R_{eqp}C_L$ | 50% crossing versus 10–90% slew. | 196–199, 201–202, 219 | [PE1 Q6](../past-exams/practice-1/questions.md#q6), [PE2 Q6](../past-exams/practice-2/questions.md#q6), [PE3 Q7](../past-exams/practice-3/questions.md#q7) |
| [Miller load](../lectures/03-the-cmos-inverter/formulas.md#f04) | CHEAT SHEET | $C_{gd,eff}\approx2C_{gd}$ | Only for equal and opposite terminal swings. | 204–207 | [P3](practice-problems.pdf#page=6) (capacitances), [PE2 Q6](../past-exams/practice-2/questions.md#q6) (load accounting) |
| [Equivalent on-resistance](../lectures/03-the-cmos-inverter/formulas.md#f05) | CHEAT SHEET | $R_{eq}\approx\tfrac34 V_{DD}/I_{DSsat}$ | Endpoint average for the first half of discharge. | 215–219 | [PE1 Q2.5](../past-exams/practice-1/questions.md#q2) |
| [Inverter scaling](../lectures/03-the-cmos-inverter/formulas.md#f06) | DERIVE | $t_p\approx t_{p0}(1+C_{ext}/(SC_{ref}))$ | External load fixed. Scaling also loads the preceding stage. | 232–236 | [PE1 Q6](../past-exams/practice-1/questions.md#q6), [PE2 Q1.6](../past-exams/practice-2/questions.md#q1), [P7](practice-problems.pdf#page=15) |

## L4

**CMOS gates and sizing** · [Practice](../lectures/04-cmos-gates-and-sizing/practice.md)

| Relationship | Priority | Compact form | Condition or check | Slides | Practice |
| --- | --- | --- | --- | --- | --- |
| [Complementary CMOS duality](../lectures/04-cmos-gates-and-sizing/formulas.md#f01) | MEMORIZE | $\overline{AB}=\bar A+\bar B,\ \overline{A+B}=\bar A\bar B$ | Derive the pull-down condition before complementing. | 250–253, 257–260 | [PE1 Q4a](../past-exams/practice-1/questions.md#q4), [PE2 Q4.2a](../past-exams/practice-2/questions.md#q4), [PE3 Q4.3](../past-exams/practice-3/questions.md#q4), [P8](practice-problems.pdf#page=18) |
| [Static width sizing](../lectures/04-cmos-gates-and-sizing/formulas.md#f02) | CHEAT SHEET | $R_n\approx R/S_n,\ R_p\approx2R/S_p$ | Match each reference edge separately. Check the given ratio. | 281–285 | [PE1 Q4b](../past-exams/practice-1/questions.md#q4), [PE2 Q4.2b](../past-exams/practice-2/questions.md#q4), [PE3 Q5.1](../past-exams/practice-3/questions.md#q5), [P8](practice-problems.pdf#page=18) |

## L5

**CMOS gate timing analysis** · [Practice](../lectures/05-cmos-gate-timing-analysis/practice.md)

| Relationship | Priority | Compact form | Condition or check | Slides | Practice |
| --- | --- | --- | --- | --- | --- |
| [Linear gate delay](../lectures/05-cmos-gate-timing-analysis/formulas.md#f01) | MEMORIZE | $t_p=t_{p0}(p+f)$ | Balanced drive, output capacitance only | 315, 327 | [PE1 Q6a](../past-exams/practice-1/questions.md#q6), [P10](practice-problems.pdf#page=24) |
| [Directional path delay](../lectures/05-cmos-gate-timing-analysis/formulas.md#f02) | CHEAT SHEET | $t_p\approx\ln(2)\sum_j R_{\mathrm{eq},j}C_{L,j}$ | Rebuild each active path for the specified edge | 315, 322, 364 | [PE1 Q6b–d](../past-exams/practice-1/questions.md#q6), [PE2 Q6a](../past-exams/practice-2/questions.md#q6), [PE3 Q7.2](../past-exams/practice-3/questions.md#q7) |
| [Optimum chain sizing](../lectures/05-cmos-gate-timing-analysis/formulas.md#f03) | CHEAT SHEET | $f_{\mathrm{opt}}=F^{1/N},\quad t_{p,\min}=t_{p0}(P+NF^{1/N})$ | Fixed path effort and free intermediate sizes | 340, 346–347, 362 | [PE1 Q6a](../past-exams/practice-1/questions.md#q6), [P7](practice-problems.pdf#page=15), [P10](practice-problems.pdf#page=24) |
| [One free size](../lectures/05-cmos-gate-timing-analysis/formulas.md#f04) | DERIVE | $S_\ast=\sqrt{b/a}$ | Only after collecting positive linear and reciprocal terms | 334–336 | [PE1 Q6](../past-exams/practice-1/questions.md#q6), [PE2 Q6b](../past-exams/practice-2/questions.md#q6), [PE3 Q7.3](../past-exams/practice-3/questions.md#q7) |
| [Elmore delay](../lectures/05-cmos-gate-timing-analysis/formulas.md#f05) | CHEAT SHEET | $\tau_{Di}=\sum_k C_k R_{ik}$ | Use shared resistance and the prior node voltages | 368, 372–373, 382–383, 388 | [PE1 Q4c](../past-exams/practice-1/questions.md#q4), [PE2 Q4.3](../past-exams/practice-2/questions.md#q4), [PE3 Q5.2–3](../past-exams/practice-3/questions.md#q5), [P8](practice-problems.pdf#page=18), [P11](practice-problems.pdf#page=26) |

## L6

**Standard cells and parasitics** · [Practice](../lectures/06-standard-cells-and-parasitics/practice.md)

| Relationship | Priority | Compact form | Condition or check | Slides | Practice |
| --- | --- | --- | --- | --- | --- |
| [Consistent Euler paths](../lectures/06-standard-cells-and-parasitics/formulas.md#f01) | MEMORIZE | $E_{\mathrm{PUN}}=E_{\mathrm{PDN}}\ \text{(label order)}$ | Same ordered gates on both diffusion rows | 411–413, 415 | [PE1 Q5c–d](../past-exams/practice-1/questions.md#q5), [PE2 Q5c](../past-exams/practice-2/questions.md#q5), [PE3 Q4.4](../past-exams/practice-3/questions.md#q4), [P9](practice-problems.pdf#page=22) |
| [Stack fan-in delay](../lectures/06-standard-cells-and-parasitics/formulas.md#f02) | DERIVE | $t_{pHL}\approx0.69R_{\mathrm{neq}}\sum_{k=1}^{n}kC_k$ | Identical series devices, node order from ground | 427–428, 430 | [PE2 Q4.2a](../past-exams/practice-2/questions.md#q4), [PE3 Q5.2](../past-exams/practice-3/questions.md#q5), [P8](practice-problems.pdf#page=18) |

## L7

**Wire models and power** · [Practice](../lectures/07-wire-models-and-power/practice.md)

| Relationship | Priority | Compact form | Condition or check | Slides | Practice |
| --- | --- | --- | --- | --- | --- |
| [Wire resistance](../lectures/07-wire-models-and-power/formulas.md#f01) | MEMORIZE | $R=R_{\square}L/W,\quad R_{\square}=\rho/H$ | Uniform cross-section and low frequency | 462, 465 | [PE2 Q1.7](../past-exams/practice-2/questions.md#q1), [P2.9](practice-problems.pdf#page=4) |
| [Skin depth](../lectures/07-wire-models-and-power/formulas.md#f02) | REFERENCE | $\delta=\sqrt{\rho/(\pi f\mu)}$ | High-frequency current crowding | 467 | [PE3 Q1.6](../past-exams/practice-3/questions.md#q1) |
| [Wire capacitance](../lectures/07-wire-models-and-power/formulas.md#f03) | CHEAT SHEET | $C_w=(c_{pp}+c_{\mathrm{fringe}})L$ | Multiply per-length values by length once | 449, 452–454 | [PE2 Q1.7](../past-exams/practice-2/questions.md#q1), [P2.9](practice-problems.pdf#page=4), [P10](practice-problems.pdf#page=24) |
| [Distributed RC wire](../lectures/07-wire-models-and-power/formulas.md#f04) | CHEAT SHEET | $\tau_D=R_s C_w+R_w C_w/2$ | Uniform unloaded line. Distinguish the [arithmetic series](cheat-sheet.md#useful-maths) result for $\tau_D$ from the 50% delay. | 473, 475 | [P10](practice-problems.pdf#page=24) contrasts a lumped wire |
| [Switching energy and power](../lectures/07-wire-models-and-power/formulas.md#f05) | MEMORIZE | $P_{\mathrm{dyn}}=\tfrac12 V_{DD}^2 f_{\mathrm{clk}}\sum_k\alpha_k C_k$ | Activity counts both directions | 517–519 | [PE1 Q2.5](../past-exams/practice-1/questions.md#q2), [PE2 Q1.5](../past-exams/practice-2/questions.md#q1), [P4](practice-problems.pdf#page=7), [P7](practice-problems.pdf#page=15), [P14](practice-problems.pdf#page=33) |

## L8

**Sequential circuits** · [Practice](../lectures/08-sequential-circuits/practice.md)

| Relationship | Priority | Compact form | Condition or check | Slides | Practice |
| --- | --- | --- | --- | --- | --- |
| [Power components](../lectures/08-sequential-circuits/formulas.md#f01) | MEMORIZE | $P=P_{\mathrm{dyn}}+P_{dp}+V_{DD}I_{\mathrm{stat}}$ | Keep leakage, crossover and capacitive switching separate | 531–533, 541 | [PE1 Q1.3](../past-exams/practice-1/questions.md#q1), [PE2 Q1.4](../past-exams/practice-2/questions.md#q1), [PE3 Q1.3](../past-exams/practice-3/questions.md#q1), [P4](practice-problems.pdf#page=7) |
| [Setup and maximum frequency](../lectures/08-sequential-circuits/formulas.md#f02) | CHEAT SHEET | $T_{\min}=\max_{\mathrm{paths}}(t_{pd,ff}+t_{pd,logic}+t_{setup}-t_{buf})$ | Positive capture skew helps setup | 555, 565–566, 578 | [PE2 Q2.3a](../past-exams/practice-2/questions.md#q2), [P12](practice-problems.pdf#page=28), [P13](practice-problems.pdf#page=31) |
| [Hold condition](../lectures/08-sequential-circuits/formulas.md#f03) | CHEAT SHEET | $t_{cd,ff}+t_{cd,logic}\ge t_{hold,ff}+t_{buf}$ | Positive capture skew hurts hold | 555–556, 568, 579, 606 | [PE2 Q2.3b](../past-exams/practice-2/questions.md#q2), [P12](practice-problems.pdf#page=28), [P13](practice-problems.pdf#page=31) |
| [Latch race check](../lectures/08-sequential-circuits/formulas.md#f04) | REFERENCE | $t_{cd,latch}+t_{cd,logic}\ge T_{\mathrm{high}}+t_{ho,latch}$ | Two same-phase positive latches | 585–588 | [PE1 Q2.3](../past-exams/practice-1/questions.md#q2) tests individual latch timing |
| [Synchronizer MTBF](../lectures/08-sequential-circuits/formulas.md#f05) | REFERENCE | $\mathrm{MTBF}=\frac{T_c}{NT_0}e^{(T_c-t_{setup})/\tau_s}$ | E12 model with one resolution interval | E12 54, 56–57 | E12 synchronization |

## L9

**Alternative logic styles** · [Practice](../lectures/09-alternative-logic-styles/practice.md)

| Relationship | Priority | Compact form | Condition or check | Slides | Practice |
| --- | --- | --- | --- | --- | --- |
| [Resistive pull-up](../lectures/09-alternative-logic-styles/formulas.md#f01) | DERIVE | $V_{OL}=V_{DD}R_{\mathrm{PDN}}/(R_{\mathrm{PDN}}+R_L)$ | Low output is a divider, rising edge charges through load | 649 | [PE3 Q7](../past-exams/practice-3/questions.md#q7), [P2.3](practice-problems.pdf#page=4) |
| [Transmission-gate chain](../lectures/09-alternative-logic-styles/formulas.md#f02) | DERIVE | $t_p\approx0.69CR_{\mathrm{eq}}n(n+1)/2$ | Uniform unbuffered chain | 680 | [P11](practice-problems.pdf#page=26) |
| [Dynamic charge sharing](../lectures/09-alternative-logic-styles/formulas.md#f03) | CHEAT SHEET | $\Delta V_{\mathrm{out}}=-V_{DD}C_A/(C_A+C_L)$ | Floating precharged output and discharged internal node | 699–700 | [PE1 Q1.6](../past-exams/practice-1/questions.md#q1) |

## L10

**Adders and other logic circuits** · [Practice](../lectures/10-adders-and-other-logic-circuits/practice.md)

| Relationship | Priority | Compact form | Condition or check | Slides | Practice |
| --- | --- | --- | --- | --- | --- |
| [Full adder and GPK](../lectures/10-adders-and-other-logic-circuits/formulas.md#f01) | MEMORIZE | $C_i=G_i+P_i C_{i-1}$ | Use XOR for propagate. The sum also needs the incoming carry. | 749–750, 764, 782 | [PE1 Q1.8](../past-exams/practice-1/questions.md#q1), [PE3 Q2.2](../past-exams/practice-3/questions.md#q2), [P15](practice-problems.pdf#page=35) |
| [Group carry](../lectures/10-adders-and-other-logic-circuits/formulas.md#f02) | DERIVE | $G_{i:j}=G_{i:k}+P_{i:k}G_{k-1:j}$ | Combine adjacent groups in significance order. | 774, 782–783, 787 | [PE2 Q2.4](../past-exams/practice-2/questions.md#q2), [PE3 Q2.2](../past-exams/practice-3/questions.md#q2) |
| [Adder path timing](../lectures/10-adders-and-other-logic-circuits/formulas.md#f03) | CHEAT SHEET | $t_{\rm out}=\max_j(t_j)+t_{\rm MUX}$ | Include data and select under the practice papers’ MUX model. | 756, 774–776 | [PE1 Q2.4](../past-exams/practice-1/questions.md#q2), [PE2 Q2.4](../past-exams/practice-2/questions.md#q2), [P15](practice-problems.pdf#page=35) |

## L11

**Fixed-point and floating-point arithmetic** · [Practice](../lectures/11-fixed-point-and-floating-point-arithmetic/practice.md)

| Relationship | Priority | Compact form | Condition or check | Slides | Practice |
| --- | --- | --- | --- | --- | --- |
| [Signed fixed-point range](../lectures/11-fixed-point-and-floating-point-arithmetic/formulas.md#f01) | MEMORIZE | $x=(u-s2^{I+F})2^{-F}$ | The sign bit is included in the integer width here. | 859–861, 869–870, 873 | [PE2 Q2.5a](../past-exams/practice-2/questions.md#q2), [P15b](practice-problems.pdf#page=35) |
| [Round and wrap](../lectures/11-fixed-point-and-floating-point-arithmetic/formulas.md#f02) | CHEAT SHEET | $u=\operatorname{round}(x2^F)\bmod 2^{I+F}$ | Apply only for rounding with wrapping. | 871, 883–884, 891–893 | [PE2 Q2.5b](../past-exams/practice-2/questions.md#q2) |
| [Fixed-point product](../lectures/11-fixed-point-and-floating-point-arithmetic/formulas.md#f03) | DERIVE | $F_{\mathrm{out}}=F_1+F_2$ | Use full precision before resizing. | 879–880 | [P15d](practice-problems.pdf#page=35) |
| [Normal floating-point value](../lectures/11-fixed-point-and-floating-point-arithmetic/formulas.md#f04) | REFERENCE | $x=(-1)^s(1.\mathrm{frac})_2\,2^{\mathrm{exp}-\mathrm{bias}}$ | Normal finite values only. Align exponents before addition. | 898–901 | [PE3 Q2.5](../past-exams/practice-3/questions.md#q2) (related) |

## L12

**Memories** · [Practice](../lectures/12-memories/practice.md)

| Relationship | Priority | Compact form | Condition or check | Slides | Practice |
| --- | --- | --- | --- | --- | --- |
| [NAND and NOR ROM polarity](../lectures/12-memories/formulas.md#f01) | DERIVE | $\mathrm{BL}_{\rm NAND}=D,\ \mathrm{BL}_{\rm NOR}=\overline D$ | One selected row, raw pulled-up bit line. | 940, 942, 944–945 | [PE3 Q2.1](../past-exams/practice-3/questions.md#q2) |
| [SRAM read cell ratio](../lectures/12-memories/formulas.md#f02) | REFERENCE | $\mathrm{CR}=(W_1/L_1)/(W_5/L_5)$ | For the 6T read, compare pull-down with access strength. | 957–959, 963 | — |

## L13

**Near- and in-memory computing** · [Practice](../lectures/13-near-and-in-memory-computing/practice.md)

| Relationship | Priority | Compact form | Condition or check | Slides | Practice |
| --- | --- | --- | --- | --- | --- |
| [3T DRAM storage level](../lectures/13-near-and-in-memory-computing/formulas.md#f01) | CHEAT SHEET | $V_{X,\mathrm{high}}\approx\min(V_{\mathrm{BL1}},V_{\mathrm{WWL}}-V_{Tn})$ | Check the write bit-line limit and the read polarity. | 976 | [PE3 Q2.3](../past-exams/practice-3/questions.md#q2) |
| [1T DRAM charge sharing](../lectures/13-near-and-in-memory-computing/formulas.md#f02) | DERIVE | $\Delta V_{\rm BL}=\frac{C_S}{C_S+C_{\rm BL}}(V_X-V_{\rm PRE})$ | Before sensing, with the cell and bit line isolated from drivers. | 979–981 | — |
| [SRAM bit-line logic](../lectures/13-near-and-in-memory-computing/formulas.md#f03) | REFERENCE | $\mathrm{BL}=\bigwedge_i Q_i,\quad \mathrm{!BL}=\bigwedge_i\overline{Q_i}$ | Both lines precharged, separate reference sensing. | 1004–1009 | — |
