# L9 · Alternative logic styles

[Formula bank](../../exam-preparation/formula-bank.md) · [Practice](practice.md)

## F01

**Resistive pull-up** · DERIVE

$$
V_{OH}=V_{DD},\qquad V_{OL}=V_{DD}\frac{R_{\mathrm{PDN}}}{R_{\mathrm{PDN}}+R_L},\qquad t_{pLH}\approx0.69R_L C_L
$$

Use the resistive model with ground at zero. High output $V_{OH}$ reaches supply $V_{DD}$ with pull-down off. Low output $V_{OL}$ (all V) depends on conducting pull-down resistance $R_{\mathrm{PDN}}$ and pull-up $R_L$ (Ω).

The rising propagation delay (s) assumes a step, initially near-zero output and lumped load $C_L$ (F). Do not reuse the pull-up resistance for a falling edge.

[L9 649](slides/09-alternative-logic-styles.pdf#page=12) · PE3 Q7, pack P2.3

## F02

**Transmission-gate chain** · DERIVE

$$
t_p\approx0.69 C R_{\mathrm{eq}}\frac{n(n+1)}{2}
$$

For $n$ identical on-state transmission gates of effective resistance $R_{\mathrm{eq}}$ (Ω), each followed by shunt capacitance $C$ (F), estimate 50% delay in seconds using Elmore. Assume an ideal step source and no extra load. Unequal stages or branches require the [shared-path sum](../05-cmos-gate-timing-analysis/formulas.md#f05).

[L9 680](slides/09-alternative-logic-styles.pdf#page=28) · pack P11

## F03

**Dynamic charge sharing** · CHEAT SHEET

$$
\Delta V_{\mathrm{out}}=-V_{DD}\frac{C_A}{C_A+C_L}
$$

Use charge conservation when a load $C_L$ precharged to $V_{DD}$ connects to an initially discharged internal capacitance $C_A$ (both F). Supply and output change are in V. Assume isolated nodes, complete redistribution and negligible leakage or keeper action.

The negative result is a change. Compare $V_{DD}+\Delta V_{\mathrm{out}}$ with the next gate's threshold. A conducting path to ground invalidates the isolated model.

[L9 699–700](slides/09-alternative-logic-styles.pdf#page=37) · PE1 Q1.6
