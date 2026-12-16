# L3 · The CMOS inverter

[Formula bank](../../exam-preparation/formula-bank.md) · [Practice](practice.md)

## F01

**VTC and switching threshold** · DERIVE

$$
V_{in}=V_{out}=V_M,\qquad I_{DSn}+I_{DSp}=0
$$

For an unloaded inverter, equate the magnitudes of the NMOS and PMOS drain currents (A) at equal input and output voltages (V). Substitute the appropriate device models and solve for the switching threshold $V_M$. Elsewhere on the DC transfer curve, use the same current balance with distinct input and output values and recheck both regions.

Symmetric drive and matched threshold magnitudes give the half-supply result with a zero low rail. Slide 177 gives the skew estimate $V_M\approx rV_{DD}/(1+r)$ with $r=(\mu_p V_{Cp}W_p/L_p)/(\mu_n V_{Cn}W_n/L_n)$. Here $r$ is the dimensionless strength ratio, $\mu$ mobility (m²/(V·s)), $V_C$ the critical voltage magnitude for velocity saturation (V), and $W,L$ the channel dimensions (m) of each device. This estimate neglects voltage offsets and channel-length modulation. Avoid using it for a long-channel square-law calculation. For a resistive load, replace the missing transistor current with the resistor current. The device threshold is distinct from $V_M$.

L3 · Printed slides [167–175](slides/03-the-cmos-inverter.pdf#page=4), [176–177](slides/03-the-cmos-inverter.pdf#page=9) · PE1 Q3 (VTC method), Pack P1.6

## F02

**Noise margins** · MEMORIZE

$$
NM_H=V_{OH}-V_{IH},\qquad NM_L=V_{IL}-V_{OL}
$$

Use for the DC noise budget between compatible logic stages. $V_{OH}$ and $V_{OL}$ are the minimum guaranteed high and maximum guaranteed low output. $V_{IH}$ and $V_{IL}$ are the minimum accepted high and maximum accepted low input. All quantities, including margins, are in V. A negative margin signals an interface problem. The inverter trip point cannot replace both input bounds.

L3 · Printed slides [187–189](slides/03-the-cmos-inverter.pdf#page=14) · L3 clicker 192

## F03

**RC delay and edge time** · MEMORIZE

$$
\begin{aligned}
t_{pHL}&\approx\ln(2)R_{eqn}C_L,& t_{pLH}&\approx\ln(2)R_{eqp}C_L\\
t_p&=\frac{t_{pHL}+t_{pLH}}2,& t_{r,f}&\approx\ln(9)R_{eq\,(p,n)}C_L
\end{aligned}
$$

Use a step input and first-order load $C_L$ (F). $R_{eqn},R_{eqp}$ are effective pull-down and pull-up resistances (Ω). $t_{pHL}$ and $t_{pLH}$ are falling and rising **output** propagation delays to 50%, $t_p$ their average. $t_r$ and $t_f$ are 10–90% rise and 90–10% fall times (s), respectively.

The logarithmic factors are exact for the single-pole model. Use the requested direction for asymmetric stages. Averaging hides the slower edge.

L3 · Printed slides [196–199](slides/03-the-cmos-inverter.pdf#page=19), [201–202](slides/03-the-cmos-inverter.pdf#page=21), [219](slides/03-the-cmos-inverter.pdf#page=30) · PE1 Q6, PE2 Q6, PE3 Q7

## F04

**Miller load** · CHEAT SHEET

$$
C_L\approx 2(C_{gd1}+C_{gd2})+C_{db1}+C_{db2}+C_{g3}+C_{g4}+C_w
$$

For the two-inverter example, $C_L$ is the first output load. $C_{gd}$ and $C_{db}$ are gate–drain and drain–bulk capacitances of driver devices 1 and 2, $C_g$ the receiving gate capacitances of devices 3 and 4, and $C_w$ the wire contribution (all in F).

Equal and opposite swings double the voltage change across each driver gate–drain capacitor. Count each once with that multiplier. Do not double an already lumped model or apply the factor to a fixed terminal.

L3 · Printed slides [204–207](slides/03-the-cmos-inverter.pdf#page=23) · Pack P3 (capacitances), PE2 Q6 (load accounting)

## F05

**Equivalent on-resistance** · CHEAT SHEET

$$
R_{eq}\approx\frac34\frac{V_{DD}}{I_{DSsat}},\qquad t_{pHL}\approx0.69R_{eq}C_L
$$

For a supply $V_{DD}$ (V), approximate the falling delay $t_{pHL}$ (s) into $C_L$ (F) using the mean resistance $R_{eq}$ (Ω) at full and half output voltage. $I_{DSsat}$ is the NMOS saturation current (A) at full gate drive. Assume near-constant saturation current and negligible channel-length modulation during this interval.

For supply scaling at fixed geometry and load, recompute the current as well as the numerator. The factor $3/4$ is an estimate, especially if the device enters its linear region early.

L3 · Printed slides [215–219](slides/03-the-cmos-inverter.pdf#page=28) · PE1 Q2.5

## F06

**Inverter scaling** · DERIVE

$$
t_p\approx t_{p0}\left(1+\frac{C_{ext}}{SC_{ref}}\right),\qquad t_{p0}=0.69R_{ref}C_{ref}
$$

Scale both widths by $S$ at fixed channel length and PMOS-to-NMOS ratio. Insert $R_{eq}=R_{ref}/S$ and $C_{int}=SC_{ref}$ into the RC delay with load $C_{int}+C_{ext}$. $R_{ref}$ (Ω) and $C_{ref}$ (F) are unit resistance and intrinsic capacitance. $C_{ext}$ (F) is external load. $t_p$ and intrinsic delay $t_{p0}$ are in s.

A larger driver reduces the external term at fixed load, while the intrinsic term stays constant. A chain needs a separate path optimization.

L3 · Printed slides [232–236](slides/03-the-cmos-inverter.pdf#page=37) · PE1 Q6, PE2 Q1.6, Pack P7
