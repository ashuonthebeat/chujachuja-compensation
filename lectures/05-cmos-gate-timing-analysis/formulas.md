# L5 · CMOS gate timing analysis

[Formula bank](../../exam-preparation/formula-bank.md) · [Practice](practice.md)

## F01

**Linear gate delay** · MEMORIZE

$$
t_p=t_{p0}(p+f),\quad t_{p0}=\ln(2)R C_{\mathrm{int,INV}\times1},\quad p=\frac{C_{\mathrm{int}\times1}}{C_{\mathrm{int,INV}\times1}},\quad f=\frac{C_{\mathrm{ext}}}{S C_{\mathrm{int,INV}\times1}}
$$

Estimate propagation delay $t_p$ in seconds using the unloaded unit inverter delay $t_{p0}$ (s). $R$ (Ω) is unit drive resistance. The gate of relative size $S$ has resistance $R/S$ and intrinsic output capacitance $S C_{\mathrm{int}\times1}$. The denominator uses the unit **inverter** intrinsic capacitance. $C_{\mathrm{ext}}$ includes all external loading (all capacitances in F).

First-order step model with matched rise/fall drive. Intrinsic $p$ and effort $f$ are dimensionless. Increasing $S$ reduces only $f$ at fixed external load.

[L5 315](slides/05-cmos-gate-timing-analysis.pdf#page=5) · [L5 327](slides/05-cmos-gate-timing-analysis.pdf#page=11) · PE1 Q6a, pack P10

## F02

**Directional path delay** · CHEAT SHEET

$$
t_p\approx\ln(2)\sum_j R_{\mathrm{eq},j}\left(C_{\mathrm{int},j}+C_{\mathrm{ext},j}\right)
$$

Use when gate ratios or simultaneous switching invalidate equal drive. At stage $j$, $R_{\mathrm{eq},j}$ (Ω) is the active network resistance for the actual output edge. $C_{L,j}$ (F) combines scaled intrinsic output and external capacitance. The path delay is in seconds.

This generalizes the slide's lumped model, ignoring internal nodes and input slew. Follow edge inversions. Count an off-path gate's input load at the branch, excluding its downstream output load.

[L5 315](slides/05-cmos-gate-timing-analysis.pdf#page=5) · [L5 322](slides/05-cmos-gate-timing-analysis.pdf#page=8) · [L5 364](slides/05-cmos-gate-timing-analysis.pdf#page=28) · PE1 Q6b–d, PE2 Q6a, PE3 Q7.2

## F03

**Optimum chain sizing** · CHEAT SHEET

$$
F=\prod_{j=0}^{N-1} f_j,\qquad P=\sum_{j=0}^{N-1}p_j,\qquad f_{\mathrm{opt}}=F^{1/N},\qquad t_{p,\min}=t_{p0}(P+NF^{1/N})
$$

For $N$ stages with fixed first size and final load, $F$ is path effort and $P$ total intrinsic delay, both normalized. Stage terms and unit delay in seconds follow F01. Each intermediate output drives only the next gate. Equalize efforts and size backwards. Fixed wire or branch loads can break this condition.

Stage-count rule of thumb for inverter-like stages with $p_{\mathrm{INV}}=1$ is $\widehat N\approx\log_4 F$. Compare feasible integer counts with the required inversion parity.

[L5 340](slides/05-cmos-gate-timing-analysis.pdf#page=16) · [L5 346–347](slides/05-cmos-gate-timing-analysis.pdf#page=19) · [L5 362](slides/05-cmos-gate-timing-analysis.pdf#page=27) · PE1 Q6a, pack P7, P10

## F04

**One free size** · DERIVE

$$
t_p(S)=aS+\frac{b}{S}+c\quad\Longrightarrow\quad S_\ast=\sqrt{b/a},\qquad t_{p,\min}=2\sqrt{ab}+c
$$

Derived by setting the derivative to zero for a positive continuous scale $S$. Coefficients $a,b>0$ and constant $c$ are in seconds for delay $t_p$ in seconds, with other sizes and loads fixed. Use the same normalization for all three coefficients. Check limits and adjacent legal sizes. Different delay forms require fresh differentiation.

[L5 334–336](slides/05-cmos-gate-timing-analysis.pdf#page=14) · PE1 Q6, PE2 Q6b, PE3 Q7.3

## F05

**Elmore delay** · CHEAT SHEET

$$
\tau_{Di}=\sum_{k=1}^{N} C_kR_{ik},\qquad t_{p,i}\approx\ln(2)\,\tau_{Di}
$$

For a step driving a grounded-capacitance RC tree, sum over $N$ capacitors $C_k$ (F). $R_{ik}$ (Ω) is the resistance common to the source-to-output $i$ path and source-to-node $k$ path. The Elmore time constant $\tau_{Di}$ is in seconds. The 50% delay $t_{p,i}$ uses a separate single-pole approximation.

Base formula assumes initially discharged nodes for charging, with the dual case for falling. For gate transitions, inspect previous charge and the conducting tree before summing. Report $\tau$ directly when matching the lecture's Elmore comparisons. Avoid applying the 0.69 factor twice.

[L5 368](slides/05-cmos-gate-timing-analysis.pdf#page=30) · [L5 372–373](slides/05-cmos-gate-timing-analysis.pdf#page=32) · [L5 382–383](slides/05-cmos-gate-timing-analysis.pdf#page=37) · [L5 388](slides/05-cmos-gate-timing-analysis.pdf#page=40) · PE1 Q4c, PE2 Q4.3, PE3 Q5.2–3, pack P8, P11
