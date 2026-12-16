# L6 · Standard cells and parasitics

[Formula bank](../../exam-preparation/formula-bank.md) · [Practice](practice.md)

## F01

**Consistent Euler paths** · MEMORIZE

$$
E_{\mathrm{PUN}}=E_{\mathrm{PDN}}
$$

Here $E$ denotes the **ordered gate-label sequence** on an Euler trail in the pull-up or pull-down graph. This is a layout criterion using dimensionless labels. Each transistor edge must occur exactly once. Vertices are electrical nets and may repeat.

For aligned gates with one continuous diffusion per row, choose traversal directions giving the same sequence. Equal sets of labels alone are insufficient. If no common order exists, reconsider equivalent network arrangements.

[L6 411–413](slides/06-standard-cells-and-parasitics.pdf#page=10) · [L6 415](slides/06-standard-cells-and-parasitics.pdf#page=12) · PE1 Q5c–d, PE2 Q5c, PE3 Q4.4, pack P9

## F02

**Stack fan-in delay** · DERIVE

$$
t_{pHL}\approx0.69R_{\mathrm{neq}}\sum_{k=1}^{n} kC_k,\qquad \sum_{k=1}^{n}k=\frac{n(n+1)}{2}
$$

For a falling NAND output through $n$ series NMOS devices of equal resistance $R_{\mathrm{neq}}$ each (Ω), index switching capacitances $C_k$ (F) from ground to $C_n=C_{\mathrm{out}}$. Delay is in seconds. Quadratic growth assumes comparable capacitances and fixed per-device resistance.

For unequal widths or initially discharged internal nodes, revisit [Elmore delay](../05-cmos-gate-timing-analysis/formulas.md#f05). The position of a late input matters.

[L6 427–428](slides/06-standard-cells-and-parasitics.pdf#page=18) · [L6 430](slides/06-standard-cells-and-parasitics.pdf#page=19) · PE2 Q4.2a, PE3 Q5.2, pack P8
