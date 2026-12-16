# L13 · Near- and in-memory computing

[Formula bank](../../exam-preparation/formula-bank.md) · [Practice](practice.md)

## F01

**3T DRAM storage level** · CHEAT SHEET

$$
V_{X,\mathrm{high}}\approx \min(V_{\mathrm{BL1}},V_{\mathrm{WWL}}-V_{Tn})
$$

Estimate the high voltage at storage node $X$ after a long enough high write through an NMOS. $V_{\mathrm{BL1}}$ is the write bit-line voltage, $V_{\mathrm{WWL}}$ the asserted write word-line voltage and $V_{Tn}$ the effective threshold, all in V. This switch model assumes an initially lower node, fixed threshold and negligible leakage. An isolated node can retain its previous charge. The separate precharged read bit line senses an inverted value.

The minimum follows from [L2 slide 153](../02-nanometer-mosfets/slides/02-nanometer-mosfets.pdf#page=37).

L13 slides [976](slides/13-near-and-in-memory-computing.pdf#page=4) · PE3 Q2.3

## F02

**1T DRAM charge sharing** · DERIVE

$$
\Delta V_{\mathrm{BL}}=\frac{C_S}{C_S+C_{\mathrm{BL}}}(V_X-V_{\mathrm{PRE}})
$$

Conserve charge on the cell and bit-line capacitances $C_S,C_{\mathrm{BL}}$ (F) as they equalize. $V_X$ is the initial stored voltage and $V_{\mathrm{PRE}}$ the bit-line precharge voltage. $\Delta V_{\mathrm{BL}}$ is the change from precharge, all in V. This ideal two-capacitor model neglects leakage, injection and incomplete settling. It estimates the small signal before amplification. A 1T read requires restoration.

L13 slides [979–981](slides/13-near-and-in-memory-computing.pdf#page=6)

## F03

**SRAM bit-line logic** · REFERENCE

$$
\mathrm{BL}=\bigwedge_i Q_i,\qquad \mathrm{!BL}=\bigwedge_i\overline{Q_i}=\overline{\bigvee_i Q_i}
$$

For each simultaneously enabled row $i$, $Q_i$ is the stored bit in one column. The two physical bit lines $\mathrm{BL}$ and $\mathrm{!BL}$ yield Boolean results after separate sensing against a reference. The model assumes high precharge, detectable discharge from one cell and no read disturb. With mixed data the two results need not be complements. Excessive simultaneous activation risks corrupting stored values.

L13 slides [1004–1009](slides/13-near-and-in-memory-computing.pdf#page=18)
