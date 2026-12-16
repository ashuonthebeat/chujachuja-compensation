# L2 · Nanometer MOSFETs

[Formula bank](../../exam-preparation/formula-bank.md) · [Practice](practice.md)

## F01

**Long-channel operating regions** · CHEAT SHEET

$$
\begin{aligned}
u&=V_{GS}-V_{Tn},\qquad \beta_n=\mu_n C_{ox}\frac{W}{L}\\
I_{DS}&=\begin{cases}
0 & u\le 0\\
\beta_n(u-V_{DS}/2)V_{DS} & 0\le V_{DS} < u\\
\beta_n u^2/2 & V_{DS}\ge u>0
\end{cases}
\end{aligned}
$$

Use for long-channel DC analysis with $V_{DS}\ge0$, negligible leakage and no channel-length modulation. $I_{DS}$ is drain-to-source current (A). $V_{XY}=V_X-V_Y$ for gate G, drain D and source S. $u$ is overdrive and $V_{Tn}$ threshold (all voltages in V). $\beta_n$ is device strength (A/V²), $\mu_n$ mobility (m²/(V·s)), $C_{ox}$ oxide capacitance density (F/m²), $W,L$ channel width and length (m).

For PMOS use $u=V_{SG}-\lvert V_{Tp}\rvert$, $V_{SD}$ and hole mobility $\mu_p$ to get the **magnitude** $I_{SD}=-I_{DS}$. Check the assumed region and the rail limits after solving. PE2 Q3 supplies a different current law.

**Short-channel limit.** At fixed geometry and drain bias in strong velocity saturation, the magnitude of the saturation current can grow roughly linearly with gate overdrive. The quadratic model above then overstates the growth. See [L2 slides 115–117](slides/02-nanometer-mosfets.pdf#page=18), PE1 Q1.1 and PE3 Q1.2.

L2 · Printed slides [86](slides/02-nanometer-mosfets.pdf#page=4), [93](slides/02-nanometer-mosfets.pdf#page=7), [95–96](slides/02-nanometer-mosfets.pdf#page=8), [149](slides/02-nanometer-mosfets.pdf#page=35) · PE1 Q3, PE3 Q3, Pack P6

## F02

**Channel-length modulation** · DERIVE

$$
I_{DS}\approx I_{DS,0}(1+\lambda V_{DS})
$$

Start with the ideal NMOS saturation current $I_{DS,0}$ in [F01](#f01). At fixed gate and body bias, apply the first-order slope correction for drain-source voltage $V_{DS}$ (V). Both currents are in A and the empirical coefficient $\lambda$ in V⁻¹. A given $\lambda=0$ removes the correction. Avoid applying it twice or using this model for velocity saturation.

L2 · Printed slides [92–93](slides/02-nanometer-mosfets.pdf#page=7), [149](slides/02-nanometer-mosfets.pdf#page=35) · PE1 Q3, PE3 Q3

## F03

**Body effect** · CHEAT SHEET

$$
V_T=V_{T0}+\gamma\left(\sqrt{2\lvert\phi_F\rvert+V_{SB}}-\sqrt{2\lvert\phi_F\rvert}\right)
$$

Use the classical NMOS body-bias model for a reverse-biased or unbiased source–bulk junction. $V_T$ is threshold, $V_{T0}$ threshold at zero bias, $\phi_F$ Fermi potential, and $V_{SB}=V_S-V_B$ source minus bulk potential (V). $\gamma$ is the body coefficient ($\mathrm{V}^{1/2}$).

At fixed source voltage and process parameters, lowering the bulk voltage raises the threshold. If given $V_{BS}$, reverse its sign. A supplied adjusted threshold needs no second correction.

L2 · Printed slides [98–100](slides/02-nanometer-mosfets.pdf#page=10) · PE1 Q2.5, Pack P1.3

## F04

**Pass-transistor voltage limits** · MEMORIZE

$$
\begin{aligned}
V_{out,n}&\approx\min(V_{in},V_G-V_{Tn})\\
V_{out,p}&\approx\max(V_{in},V_G+\lvert V_{Tp}\rvert)
\end{aligned}
$$

Use the first line for an initially conducting NMOS charging a node and the second for a PMOS discharging one. $V_{in}$ is the driven terminal, $V_G$ the gate potential, $V_{out}$ the final node potential, and $V_{Tn},V_{Tp}$ the thresholds (V). Assume fixed thresholds, negligible competing drive and enough settling time.

Check the initial state and gate voltage at each device. A floating node may retain charge. Equal gate voltages in a series path do not imply a fresh threshold loss per transistor.

L2 · Printed slides [152–154](slides/02-nanometer-mosfets.pdf#page=37) · PE1 Q2.2, PE2 Q2.2, PE3 Q2.3, Pack P5

## F05

**Gate capacitance** · MEMORIZE

$$
C_{gate}\approx C_{ox}WL,\qquad C_{ox}=\frac{\varepsilon_{ox}}{t_{ox}}
$$

Estimate the geometric gate capacitance $C_{gate}$ (F) from width $W$, length $L$ and oxide thickness $t_{ox}$ (m), with permittivity $\varepsilon_{ox}$ (F/m). $C_{ox}$ is per area (F/m²). At fixed oxide and length, doubling width doubles this area term. The estimate ignores overlap and fringe terms. The source, drain and body shares depend on the operating region.

L2 · Printed slides [127–129](slides/02-nanometer-mosfets.pdf#page=24) · PE2 Q1.5, Pack P3

## F06

**Subthreshold leakage** · REFERENCE

$$
I_{DS}\approx I_s\exp\left(\frac{V_{GS}-V_T}{n\phi_T}\right),\qquad \phi_T=kT/q
$$

Use this NMOS weak-inversion approximation below threshold for positive $V_{DS}\gg\phi_T$, ignoring channel-length modulation. $I_s$ is the current scale (A), $I_{DS}$ the drain current (A), $n$ the dimensionless slope factor, $V_{GS}$ the gate-to-source voltage, $V_T$ the threshold and $\phi_T$ the thermal voltage (all in V). $k$ is Boltzmann’s constant (J/K), $T$ temperature (K) and $q$ elementary charge (C).

Compare thresholds at fixed temperature, gate bias, drain bias and model parameters. The exponential uses thermal voltage in the denominator. The switch model's zero off-current cannot predict standby power.

L2 · Printed slides [124–125](slides/02-nanometer-mosfets.pdf#page=23), [149](slides/02-nanometer-mosfets.pdf#page=35) · PE2 Q1.2, PE3 Q1.1 and Q1.8
