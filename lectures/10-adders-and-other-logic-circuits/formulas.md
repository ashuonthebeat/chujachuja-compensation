# L10 · Adders and other logic circuits

[Formula bank](../../exam-preparation/formula-bank.md) · [Practice](practice.md)

## F01

**Full adder and GPK** · MEMORIZE

$$
G_i=A_i B_i,\quad P_i=A_i\oplus B_i,\quad K_i=\overline{A_i}\,\overline{B_i}
$$

$$
C_i=G_i+P_iC_{i-1},\qquad S_i=P_i\oplus C_{i-1}
$$

For operand bits $A_i,B_i$ at position $i$, $G,P,K$ mean generate, propagate and kill. $C_{i-1}$ enters, $C_i$ leaves and $S_i$ is the sum bit. These are exact Boolean identities. Juxtaposition means AND, $+$ means OR and $\oplus$ means XOR. For the full-adder inversion property, count **all three** inputs.

L10 slides [749–750](slides/10-adders-and-other-logic-circuits.pdf#page=4), [764](slides/10-adders-and-other-logic-circuits.pdf#page=11), [782](slides/10-adders-and-other-logic-circuits.pdf#page=20) · PE1 Q1.8, PE3 Q2.2, pack P15

## F02

**Group carry** · DERIVE

$$
G_{i:j}=G_{i:k}+P_{i:k}G_{k-1:j},\quad P_{i:j}=P_{i:k}P_{k-1:j}
$$

Combine an upper block $i{:}k$ with the adjacent lower block $k-1{:}j$ by substituting the lower carry into the upper recurrence. Group generate $G$ and propagate $P$ are Boolean. A black cell produces both, a gray cell only $G$. Swapping the groups changes the generate term. The current topic sheet requires prefix principles and trade-offs, with graph details excluded.

L10 slides [774](slides/10-adders-and-other-logic-circuits.pdf#page=16), [782–783](slides/10-adders-and-other-logic-circuits.pdf#page=20), [787](slides/10-adders-and-other-logic-circuits.pdf#page=22) · PE2 Q2.4, PE3 Q2.2

## F03

**Adder path timing** · CHEAT SHEET

$$
t_{\mathrm{pd,RCA}}\approx (N-1)t_{\mathrm{pd,carry}}+t_{\mathrm{pd,sum}}
$$

$$
t_{\mathrm{out}}=\max(t_{\mathrm{in0}},t_{\mathrm{in1}},t_{\mathrm{select}})+t_{\mathrm{MUX}}
$$

The first expression estimates arrival at the highest sum bit for $N$ identical ripple stages with simultaneous inputs, a sensitized carry chain and negligible wiring. Use per-stage carry and sum propagation delays. Check the final carry separately if required.

The second expression is the model specified in PE1 p. 10 and PE2 p. 9. $t_{\mathrm{in0}},t_{\mathrm{in1}},t_{\mathrm{select}}$ are arrival times, $t_{\mathrm{MUX}}$ is a delay and $t_{\mathrm{out}}$ is the output arrival time. Use one unit throughout, e.g. ns. Trace parallel branches independently and keep tied critical paths.

L10 slides [756](slides/10-adders-and-other-logic-circuits.pdf#page=7), [774–776](slides/10-adders-and-other-logic-circuits.pdf#page=16) · PE1 Q2.4, PE2 Q2.4, pack P15
