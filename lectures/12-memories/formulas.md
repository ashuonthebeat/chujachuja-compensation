# L12 · Memories

[Formula bank](../../exam-preparation/formula-bank.md) · [Practice](practice.md)

## F01

**NAND and NOR ROM polarity** · DERIVE

$$
\mathrm{BL}_{\mathrm{NAND}}=D,\qquad \mathrm{BL}_{\mathrm{NOR}}=\overline{D}
$$

Here $D$ is a Boolean indicator for a transistor present at the selected row and column, and $\mathrm{BL}$ is the raw bit-line logic level. These identities follow by tracing a path to ground in the illustrated pulled-up arrays. In the NAND string the selected word line goes low and an absent device is bypassed. In the NOR array the selected word line goes high and an absent device leaves an open branch. Check for an output inverter before recording a word.

L12 slides [940](slides/12-memories.pdf#page=18), [942](slides/12-memories.pdf#page=19), [944–945](slides/12-memories.pdf#page=20) · PE3 Q2.1

## F02

**SRAM read cell ratio** · REFERENCE

$$
\mathrm{CR}=\frac{W_1/L_1}{W_5/L_5}
$$

In the illustrated 6T read, M1 pulls down the stored low node and M5 connects it to a precharged bit line. $W_i,L_i$ are width and length in the same units, e.g. nm. The ratio is dimensionless. At fixed bias and process, a larger ratio generally reduces read disturbance. The reported 1.25–2 range is typical. It gives no universal write criterion.

L12 slides [957–959](slides/12-memories.pdf#page=26), [963](slides/12-memories.pdf#page=29)
