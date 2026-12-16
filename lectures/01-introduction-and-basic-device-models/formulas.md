# L1 · Introduction and basic device models

[Formula bank](../../exam-preparation/formula-bank.md) · [Practice](practice.md)

## F01

**Diode current and forward drop** · CHEAT SHEET

$$
I_D=I_S\left(e^{V_D/(n\phi_T)}-1\right),\qquad \phi_T=\frac{kT}{q}\approx26\,\mathrm{mV}\quad (300\,\mathrm K)
$$

Use Shockley’s model for a DC operating point outside breakdown. $I_D$ is anode-to-cathode current and $I_S$ saturation current (A). $V_D$ is anode minus cathode voltage and $\phi_T$ the thermal voltage (V). $n$ is the ideality factor, $k$ Boltzmann’s constant (J/K), $T$ absolute temperature (K) and $q$ elementary charge (C).

For manual analysis, use an open circuit when off or $V_D\approx V_{Don}$ when conducting. Use the supplied forward drop if given. A common silicon estimate is $V_{Don}\approx0.7\,\mathrm V$. Verify that the assumed conducting current is positive.

L1 · Printed slides [54–55](slides/01-introduction-and-basic-device-models.pdf#page=27), [57–59](slides/01-introduction-and-basic-device-models.pdf#page=29) · Pack P6

## F02

**MOS switch test** · MEMORIZE

$$
\text{NMOS on}\iff V_{GS}>V_{Tn},\qquad
\text{PMOS on}\iff V_{SG}>\lvert V_{Tp}\rvert
$$

Trace conducting paths under the abrupt switch model. $V_{GS}=V_G-V_S=-V_{SG}$ uses gate and source potentials. $V_{Tn}>0$ and $V_{Tp}<0$ are signed thresholds (all in V). Below the respective turn-on magnitude, treat the switch as open. Ignore subthreshold current and assume no forward-biased body diode.

At the threshold boundary the ideal channel current tends to zero. A changing source can turn a switch off even with fixed gate voltage. See [pass limits](../02-nanometer-mosfets/formulas.md#f04).

L1 · Printed slides [65–66](slides/01-introduction-and-basic-device-models.pdf#page=33), [70](slides/01-introduction-and-basic-device-models.pdf#page=35) · PE1 Q2.2, PE2 Q2.2, Pack P5
