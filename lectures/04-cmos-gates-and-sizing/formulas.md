# L4 · CMOS gates and sizing

[Formula bank](../../exam-preparation/formula-bank.md) · [Practice](practice.md)

## F01

**Complementary CMOS duality** · MEMORIZE

$$
\overline{AB}=\bar A+\bar B,\qquad \overline{A+B}=\bar A\bar B,\qquad Y=\overline{F_{PDN}}
$$

For a fully complementary static gate, $F_{PDN}$ is the condition for a conducting path to ground. $A,B$ are Boolean inputs and $Y$ the output. Juxtaposition means AND, $+$ means OR, and a bar means inversion (all dimensionless).

In a series-parallel network, exchange series and parallel to construct the dual pull-up. Keep each gate’s input label because PMOS conducts on low. For a bridge network, verify conducting paths explicitly.

L4 · Printed slides [250–253](slides/04-cmos-gates-and-sizing.pdf#page=7), [257–260](slides/04-cmos-gates-and-sizing.pdf#page=10) · PE1 Q4a, PE2 Q4.2a, PE3 Q4.3, Pack P8

## F02

**Static width sizing** · CHEAT SHEET

$$
R_n\approx\frac{R}{S_n},\qquad R_p\approx\frac{2R}{S_p},\qquad
R_{series}=\sum_i R_i,\qquad R_{parallel}^{-1}=\sum_i R_i^{-1}
$$

At fixed minimum length, $S_n,S_p$ are width multiples relative to minimum width. $R$ is the unit NMOS on-resistance. The lecture assumes unit PMOS resistance $2R$. $R_i$ denotes an active device or branch resistance (all in Ω).

For reference widths $a$ PMOS and $b$ NMOS in unit widths, target worst pull-up $2R/a$ and worst pull-down $R/b$. Check every feasible weakest path. Preserve locked widths and account for any integer or area constraints. The standard equal-resistance case uses $a=2,b=1$.

L4 · Printed slides [281–285](slides/04-cmos-gates-and-sizing.pdf#page=22) · PE1 Q4b, PE2 Q4.2b, PE3 Q5.1, Pack P8

## Related model

The [directional path sum](../05-cmos-gate-timing-analysis/formulas.md#f02) combines individual RC delays. See L4 printed slides [289–293](slides/04-cmos-gates-and-sizing.pdf#page=26) and [301–302](slides/04-cmos-gates-and-sizing.pdf#page=32) for the derivation and PE1 Q6, PE2 Q6, PE3 Q7 and pack P10 for applications.
