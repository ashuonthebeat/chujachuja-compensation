# L8 · Sequential circuits

[Formula bank](../../exam-preparation/formula-bank.md) · [Practice](practice.md)

## F01

**Power components** · MEMORIZE

$$
P=P_{\mathrm{dyn}}+P_{dp}+P_{\mathrm{stat}},\qquad P_{\mathrm{stat}}=V_{DD}I_{\mathrm{stat}},\qquad P_{dp}\approx\tfrac12 V_{DD} I_{\mathrm{peak}} t_{sc} f_{sw}
$$

For constant supply $V_{DD}$ (V), total power, [capacitive switching](../07-wire-models-and-power/formulas.md#f05), direct-path and static contributions are in W. $I_{\mathrm{stat}}$ is average static current (A). The last term assumes triangular crossover pulses of peak $I_{\mathrm{peak}}$ (A), width $t_{sc}$ (s) and event rate $f_{sw}$ (s⁻¹).

An alternative long-channel estimate is $P_{dp}\approx\beta(V_{DD}-2V_T)^3t_r f_{sw}/24$ for matched strengths $\beta$ (A/V²), equal threshold magnitudes $V_T$ (V), $V_{DD}>2V_T$, negligible load and linear edges of ramp time $t_r$ (s). Use one crossover estimate only.

[L8 531–533](slides/08-sequential-circuits.pdf#page=4) · [L8 541](slides/08-sequential-circuits.pdf#page=9) · PE1 Q1.3, PE2 Q1.4, PE3 Q1.3, pack P4

## F02

**Setup and maximum frequency** · CHEAT SHEET

$$
T_{\min}=\max_{\mathrm{paths}}\left(t_{pd,ff}+t_{pd,logic}+t_{setup,ff}-t_{buf}\right),\quad f_{\max}=1/T_{\min}
$$

For a single-cycle same-edge path, add maximum launch clock-to-Q and logic propagation delays and capture setup time. $t_{buf}$ is the capture clock arrival minus launch arrival, positive for delayed capture. Times and minimum period $T_{\min}$ are in seconds, frequency in Hz.

Check every feasible path including feedback. Mixed edges require actual available time between launch and capture. A setup pass still requires F03.

[L8 555](slides/08-sequential-circuits.pdf#page=16) · [L8 565–566](slides/08-sequential-circuits.pdf#page=21) · [L8 578](slides/08-sequential-circuits.pdf#page=27) · PE2 Q2.3a, pack P12, P13

## F03

**Hold condition** · CHEAT SHEET

$$
t_{cd,ff}+t_{cd,logic}\ge t_{hold,ff}+t_{buf}
$$

For each same-edge path, use minimum clock-to-Q and logic contamination delays, capture hold time and capture-minus-launch skew $t_{buf}$ (all s). Keep a negative hold time signed. The period cancels for this check. Slowing the clock cannot fix this same-edge violation.

[L8 555–556](slides/08-sequential-circuits.pdf#page=16) · [L8 568](slides/08-sequential-circuits.pdf#page=22) · [L8 579](slides/08-sequential-circuits.pdf#page=28) · [L8 606](slides/08-sequential-circuits.pdf#page=41) · PE2 Q2.3b, pack P12, P13

## F04

**Latch race check** · REFERENCE

$$
t_{cd,latch}+t_{cd,logic}\ge T_{\mathrm{high}}+t_{ho,latch}
$$

For two positive-transparent latches with a common ideal clock, compare earliest launch-to-Q plus logic contamination delays with the high-phase duration $T_{\mathrm{high}}$ plus receiving latch hold $t_{ho,latch}$ (all s). This checks race-through, with capture at the closing falling edge. For a single cell, trace its internal data and clock paths separately.

[L8 585–588](slides/08-sequential-circuits.pdf#page=31) · PE1 Q2.3 tests individual latch timing

## F05

**Synchronizer MTBF** · REFERENCE

$$
\mathrm{MTBF}\approx\frac{T_c}{N T_0}\exp\left(\frac{T_c-t_{setup}}{\tau_s}\right)
$$

Estimate mean time between failures (s) for asynchronous events at average rate $N$ (s⁻¹). $T_c$ is clock period, $t_{setup}$ the receiving setup time, $T_0$ the fitted aperture parameter and $\tau_s$ the metastability decay constant (all s).

The model assumes random event phase, an exponential tail and $T_c-t_{setup}$ available for resolution. Use the actual available interval when other delays consume time. Use the input event rate for $N$.

[E12 54](exercises/e12-asynchronous-design-and-interview-questions.pdf#page=27) · [E12 56–57](exercises/e12-asynchronous-design-and-interview-questions.pdf#page=28) · E12 synchronization
