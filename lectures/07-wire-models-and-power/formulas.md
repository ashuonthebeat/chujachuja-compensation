# L7 · Wire models and power

[Formula bank](../../exam-preparation/formula-bank.md) · [Practice](practice.md)

## F01

**Wire resistance** · MEMORIZE

$$
R=\frac{\rho L}{HW}=R_{\square}\frac{L}{W},\qquad R_{\square}=\frac{\rho}{H}
$$

For a uniform wire, length $L$, width $W$ and thickness $H$ in m, resistivity $\rho$ in Ω·m. $R$ is resistance in Ω. Sheet resistance $R_{\square}$ is quoted in Ω per square. $L/W$ counts squares. Keep thickness and material fixed when comparing widths. Excludes contacts and current crowding.

[L7 462](slides/07-wire-models-and-power.pdf#page=10) · [L7 465](slides/07-wire-models-and-power.pdf#page=11) · PE2 Q1.7, pack P2.9

## F02

**Skin depth** · REFERENCE

$$
\delta=\sqrt{\frac{\rho}{\pi f\mu}}
$$

For a good conductor carrying a sinusoidal current, $\delta$ (m) is the characteristic depth at frequency $f$ (Hz), resistivity $\rho$ (Ω·m) and permeability $\mu$ (H/m). Compare with conductor thickness to assess crowding. At fixed material, increasing frequency reduces the effective conducting area when skin depth becomes small.

[L7 467](slides/07-wire-models-and-power.pdf#page=12) · PE3 Q1.6

## F03

**Wire capacitance** · CHEAT SHEET

$$
C_{\mathrm{int}}\approx\frac{\varepsilon_{di}WL}{t_{di}},\qquad C_w=c_wL,\qquad c_w=c_{pp}+c_{\mathrm{fringe}}
$$

For width $W$, length $L$ and dielectric thickness $t_{di}$ (m), $\varepsilon_{di}$ (F/m) is permittivity. The first expression estimates parallel-plate interconnect capacitance (F) for $W\gg t_{di}$. For substrate capacitance $C_w$ (F) including fringing, combine consistent plate and fringe terms per length (F/m).

The slide 452 geometry estimate uses $w=W-H/2$ and $c_w\approx w\varepsilon_{di}/t_{di}+2\pi\varepsilon_{di}/\ln(t_{di}/H)$ for thickness $H$ (m). Avoid tall wires or $t_{di}\le H$ with that estimate. Treat coupling to neighbors separately.

[L7 449](slides/07-wire-models-and-power.pdf#page=3) · [L7 452–454](slides/07-wire-models-and-power.pdf#page=5) · PE2 Q1.7, pack P2.9, P10

## F04

**Distributed RC wire** · CHEAT SHEET

$$
\tau_D=R_s C_w+\tfrac12R_w C_w,\qquad t_p\approx0.69R_s C_w+0.35R_w C_w
$$

For a step through source resistance $R_s$ (Ω), use total wire resistance $R_w=r_wL$ (Ω) and capacitance $C_w=c_wL$ (F). $r_w$ (Ω/m) and $c_w$ (F/m) are uniform along length $L$ (m). Elmore time constant $\tau_D$ and estimated 50% propagation delay $t_p$ are in seconds.

No far-end load in this expression. A terminal load $C_L$ (F) adds $(R_s+R_w)C_L$ to $\tau_D$. Only the wire self-delay grows quadratically at fixed cross-section and material.

For $N$ equal segments with each capacitor at its segment’s far end, the [arithmetic series](../../exam-preparation/cheat-sheet.md#useful-maths) gives the wire contribution $\frac{R_w C_w}{N^2}\sum_{k=1}^{N}k=R_w C_w\frac{N+1}{2N}\to R_w C_w/2$ as $N\to\infty$.

[L7 473](slides/07-wire-models-and-power.pdf#page=15) · [L7 475](slides/07-wire-models-and-power.pdf#page=16) · pack P10 contrasts a lumped wire

## F05

**Switching energy and power** · MEMORIZE

$$
E_R=\tfrac12 C_L V_{DD}^2,\qquad P_{\mathrm{dyn}}=\tfrac12 V_{DD}^2 f_{\mathrm{clk}}\sum_{k=1}^{K}\alpha_k C_k
$$

Each full-swing transition on load $C_L$ (F) dissipates $E_R$ (J) at supply $V_{DD}$ (V). Average capacitive power in W sums the $K$ node loads $C_k$ (F) at clock frequency $f_{\mathrm{clk}}$ (Hz). $\alpha_k$ counts transitions per cycle, including both directions. A free-running clock has $\alpha=2$.

For rising events only, supply energy is $C_L V_{DD}^2$ per full charge. Do not mix these conventions. A quadratic voltage comparison holds for unchanged activity, capacitances and clock frequency.

[L7 517–519](slides/07-wire-models-and-power.pdf#page=37) · PE1 Q2.5, PE2 Q1.5, pack P4, P7, P14
