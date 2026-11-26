---
type: Concept
title: "Sponsored search auctions: VCG and GSP"
description: Allocating k ad slots of decreasing clickthrough rate among n bidders — the VCG mechanism's allocation and per-click payment rule (and its reduction to k-identical-item VCG when CTRs tie), the GSP "next-highest-bid" rule search engines actually use and why it isn't strategyproof, and the general result that truthful GSP revenue is always at least VCG revenue.
status: draft
generated: { by: claude/sonnet-5, at: 2026-11-10T02:05:41Z }
sources:
  - id: csc304-lec10
    resource: /CSC304/lectures/notes.md#lec-10
    title: "CSC304 lecture notes: Lec 10"
  - id: csc304-hwk2-q3
    resource: /CSC304/practice/assignment-2.md#q3--sponsored-search
    title: "CSC304 Assignment 2, Q3 — Sponsored Search (worked numeric example)"
---

# Sponsored search auctions: VCG and GSP

A search engine has $k$ advertisement slots with clickthrough rates $c_1 \geq c_2 \geq \dots \geq c_k \geq c_{k+1} = 0$ (the extra $c_{k+1}=0$ just makes "no slot" a slot, for convenience). There are $n$ bidders, each deriving value $v_i$ per click, so bidder $i$'s value for slot $j$ is $v_i \cdot c_j$. Bidder $i$ submits a bid $b_i$ (truthful would mean $b_i = v_i$, but nothing forces that). Sort bidders so $b_1 \geq b_2 \geq \dots \geq b_n \geq b_{n+1} = 0$.[^csc304-lec10]

This is [mechanism design](mechanism-design.md) applied to a specific outcome space (assignments of bidders to slots), so it's worth seeing how the general [VCG auction](vcg-auction.md) rule specializes here, and comparing it against the rule search engines actually run.

## VCG for sponsored search

- **Allocation**: maximize reported welfare — bidder $j$ (the $j$-th highest bidder) gets slot $j$ for $1 \leq j \leq k$; everyone else gets nothing. This is a rank-match: highest value to highest CTR, by an exchange argument (swapping any two out-of-order assignments can only lower total welfare).
- **Payment**: bidder $j$'s externality is the increase in everyone else's reported welfare if $j$ had abstained — abstaining shifts bidders $j+1,\dots,k+1$ up by one slot each:
$$\text{Payment of bidder } j = \sum_{i=j+1}^{k+1} b_i \cdot (c_{i-1}-c_i), \qquad \text{per-click} = \sum_{i=j+1}^{k+1} b_i \cdot \frac{c_{i-1}-c_i}{c_j}$$
- **Special case — equal CTRs** ($c_1 = \dots = c_k > c_{k+1} = 0$): the per-click formula telescopes to $b_{k+1}$ for every winner — all $k$ winners pay the $(k{+}1)$-th bidder's value per click. This is exactly VCG for $k$ identical items, confirming the sponsored-search rule generalizes (rather than replaces) the plain multi-unit case.[^csc304-lec10]

## GSP (Generalized Second Price)

The rule search engines actually run is simpler: bidder $j$ gets slot $j$ and pays the *next* bidder's bid, $b_{j+1}$, per click — the "obvious" extension of second-price to multiple slots. But it is **not strategyproof**, and truth-telling is not even a Nash equilibrium in general — a bidder can sometimes profit by shading their bid to land in a cheaper slot. GSP is only analyzed properly with [Bayes-Nash equilibrium](bayes-nash-equilibrium.md) reasoning, since plain Nash/dominance arguments don't apply.[^csc304-lec10]

## Worked example: VCG vs. GSP revenue

Four bidders with values A=4, B=8, C=5, D=2 (ranked B > C > A > D) compete for three slots with CTRs $s_1=0.3$, $s_2=0.5$, $s_3=0.2$ (ranked $s_2 > s_1 > s_3$). The welfare-maximizing (and GSP) allocation rank-matches: **B→$s_2$, C→$s_1$, A→$s_3$, D→nothing**.[^csc304-hwk2-q3]

**VCG payments** (externality each winner imposes on the other three):
- B: without B, the best allocation of the rest is C→$s_2$, A→$s_1$, D→$s_3$, welfare $=5(.5)+4(.3)+2(.2)=4.1$; with B present, others get $5(.3)+4(.2)+0=2.3$. $p_B = 4.1-2.3=1.8$ → per-click $\frac{1.8}{0.5}=3.60$.
- C: without C, the best is B→$s_2$, A→$s_1$, D→$s_3$, welfare $=8(.5)+4(.3)+2(.2)=5.6$; with C present, others get $8(.5)+4(.2)+0=4.8$. $p_C = 5.6-4.8=0.8$ → per-click $2.667$.
- A: without A, the best is B→$s_2$, C→$s_1$, D→$s_3$, welfare $=8(.5)+5(.3)+2(.2)=5.9$; with A present, others get $8(.5)+5(.3)+0=5.5$. $p_A=5.9-5.5=0.4$ → per-click $2.00$.
- D: unassigned either way, so D changes nothing for anyone → $p_D=0$.

Total VCG revenue $=1.8+0.8+0.4=\mathbf{3.0}$.

**GSP payments** (truthful bids): B pays the next bid down, C's $5$, per click; C pays A's $4$; A pays D's $2$; D pays nothing. Revenue $=5(.5)+4(.3)+2(.2)=2.5+1.2+0.4=\mathbf{4.1}$.

So here $\text{GSP}(4.1) \geq \text{VCG}(3.0)$ — and this isn't a coincidence of these numbers. Comparing the VCG payment for slot $j$, $p_j^{VCG} = v_{j+1}c_j - \sum_{i=j+1}^k c_i(v_i-v_{i+1})$, against GSP's per-click price $v_{j+1}$ for that same slot: because values are sorted descending, the subtracted sum is $\geq 0$, so $p_j^{VCG} \leq v_{j+1}c_j = c_j \cdot p_j^{GSP}$ slot-by-slot. Summing over all $k$ slots: **truthful GSP revenue is always at least VCG revenue**, for *any* sponsored search instance.[^csc304-hwk2-q3]

## Check yourself

1. Why does abstaining bidder $j$ only shift bidders *ranked below* them up a slot, rather than affecting bidders ranked above? What does that imply about which terms cancel out of the VCG payment formula?
2. In the equal-CTR special case, every winner pays the $(k{+}1)$-th bidder's value, regardless of their own rank among the $k$ winners. Does this match your intuition for ordinary VCG with $k$ identical items (e.g. $k$ identical concert tickets)? Why should rank not matter there?
3. Using the worked example's numbers, suppose bidder C shades their bid down from $5$ to $4.5$ (still above A's $4$) under GSP. Does C's allocation change? Does C's price per click change? Use this to explain concretely why GSP is not strategyproof, even though this particular shade doesn't help C.

<details>
<summary>Answers</summary>

1. Abstaining only *removes* bidder $j$ from the ranking — bidders ranked $1,\dots,j-1$ still have strictly higher bids than everyone remaining, so their slots (and the slots above $j$) are untouched; only bidders ranked $j+1,\dots,k+1$ each move up exactly one slot to fill the gap. Since the top $j-1$ assignments are identical with or without $j$, their contribution to "everyone else's welfare" is the same in both terms of the VCG payment and cancels — only the shifted tail $j+1,\dots,k+1$ survives in the formula.
2. Yes — with $k$ identical tickets, there's no notion of "better" or "worse" slot among the $k$ winners (all CTRs equal), so by symmetry no winner should pay more or less than another based on where they're "ranked" among the winners; the only thing that matters is who's the highest bidder *excluded*, i.e. bidder $k+1$, and that's exactly what the formula gives everyone.
3. C's allocation doesn't change — C's bid of $4.5$ is still the second-highest (above A's $4$), so C still gets $s_1$. C's price per click also doesn't change, since GSP charges the *next* bidder's bid (A's $4$), not C's own bid — shading down to $4.5$ still exceeds $4$, so the price charged is unaffected. This particular shade is a wash, but it illustrates the mechanism: because your own bid only affects *which slot you get*, not *what you pay* (that depends on the bidder below you), there exist other shades — e.g., shading enough to drop to a cheaper, lower-CTR slot — that can increase your utility if the quality drop is cheap relative to the price drop. That possibility is exactly what breaks strategyproofness; GSP's price formula was designed by analogy to single-item second-price without checking that the analogy survives having multiple distinct slots.

</details>

See also: [VCG auction](vcg-auction.md), [mechanism design](mechanism-design.md), [Bayes-Nash equilibrium](bayes-nash-equilibrium.md).

[^csc304-lec10]: CSC304 lecture notes: Lec 10
[^csc304-hwk2-q3]: CSC304 Assignment 2, Q3 — Sponsored Search
