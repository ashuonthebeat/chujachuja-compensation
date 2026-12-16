# L11 · Fixed-point and floating-point arithmetic

[Formula bank](../../exam-preparation/formula-bank.md) · [Practice](practice.md)

## F01

**Signed fixed-point range** · MEMORIZE

$$
x=(u-s2^{I+F})2^{-F},\quad -2^{I-1}\le x\le 2^{I-1}-2^{-F}
$$

Decode the two’s complement format $\{I,F,\mathrm{s}\}$ with $I$ integer bits including the sign, $F$ fractional bits, unsigned word value $u$ and sign bit $s$. The exact step is $2^{-F}$ in the units of $x$. This also covers integers when $F=0$. Negation by inversion plus one wraps at the most negative code.

L11 slides [859–861](slides/11-fixed-point-and-floating-point-arithmetic.pdf#page=22), [869–870](slides/11-fixed-point-and-floating-point-arithmetic.pdf#page=27), [873](slides/11-fixed-point-and-floating-point-arithmetic.pdf#page=29) · PE2 Q2.5a, pack P15b

## F02

**Round and wrap** · CHEAT SHEET

$$
q=\operatorname{round}(x2^F),\qquad u=q\bmod 2^{I+F}
$$

Encode real $x$ in a word of $I+F$ bits with $F$ fractional bits. $q$ counts rounded steps of size $2^{-F}$ and $u$ is the nonnegative integer code. Keep its low $I+F$ bits, then interpret the sign if needed. The modulo form follows from dropping high bits. Saturation clamps instead. Check the specified tie rule when exactly halfway.

L11 slides [871](slides/11-fixed-point-and-floating-point-arithmetic.pdf#page=28), [883–884](slides/11-fixed-point-and-floating-point-arithmetic.pdf#page=34), [891–893](slides/11-fixed-point-and-floating-point-arithmetic.pdf#page=38) · PE2 Q2.5b

## F03

**Fixed-point product** · DERIVE

$$
xy=\frac{uv}{2^{F_1+F_2}},\qquad F_{\mathrm{out}}=F_1+F_2
$$

Multiply the decoded integer codes $u,v$ of fixed-point values $x,y$ and combine their powers of two. $F_1,F_2,F_{\mathrm{out}}$ count fractional bits. The product is exact if its full width is retained. For unsigned inputs, the sum of the integer widths suffices for the integer part. Respect signedness and avoid throwing away low bits when implementing a fractional constant by shifts.

L11 slides [879–880](slides/11-fixed-point-and-floating-point-arithmetic.pdf#page=32) · pack P15d

## F04

**Normal floating-point value** · REFERENCE

$$
x=(-1)^s m\,2^e,\qquad m=(1.\mathrm{frac})_2,\quad e=\mathrm{exp}-\mathrm{bias}
$$

For normalized binary numbers, $s$ is the sign bit, $\mathrm{frac}$ the stored fraction field, $m$ the significand, $\mathrm{exp}$ the unsigned exponent field and $e$ the signed exponent after subtracting the format bias. All are dimensionless. Zero and all-ones exponent **fields** need separate handling. For addition, track alignment, normalization and rounding. Keep swapping operands distinct from regrouping them.

See also [L12 slides 908–909](../12-memories/slides/12-memories.pdf#page=2).

L11 slides [898–901](slides/11-fixed-point-and-floating-point-arithmetic.pdf#page=42) · PE3 Q2.5 (related)
