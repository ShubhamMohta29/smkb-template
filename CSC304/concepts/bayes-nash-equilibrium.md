---
type: Concept
title: Bayes-Nash equilibrium and incomplete information
description: The Bayesian framework for games where each agent only knows their own valuation (drawn from a known distribution) and must reason about others' strategies in expectation — the Bayes-Nash equilibrium (BNE) definition, how it sits strictly between dominant-strategy and ordinary Nash guarantees, and a worked double-auction example that finds a truthful-buyer BNE.
status: draft
generated: { by: claude/sonnet-5, at: 2026-11-10T02:05:41Z }
sources:
  - id: csc304-lec10
    resource: /CSC304/lectures/notes.md#lec-10
    title: "CSC304 lecture notes: Lec 10"
  - id: csc304-hwk2-q4
    resource: /CSC304/practice/assignment-2.md#q4--bayes-nash-equilibria
    title: "CSC304 Assignment 2, Q4 — Bayes-Nash Equilibria (worked double-auction example)"
---

# Bayes-Nash equilibrium and incomplete information

[Strategyproofness](mechanism-design.md) is the strongest incentive guarantee: truth-telling is best no matter what anyone else does. **Bayes-Nash incentive compatibility** is a deliberately weaker, more realistic guarantee for settings where an agent doesn't know others' exact values but does know the distribution they're drawn from — truth-telling only needs to be best *in expectation*.[^csc304-lec10]

## The Bayesian framework

- Each agent $i$'s valuation $v_i$ is drawn independently from a known distribution $D_i$.
- $T_i$ is agent $i$'s **type space** (valuation space), with $\text{support}(D_i) \subseteq T_i$; $A_i$ is agent $i$'s **action space** (bid space).
- A **strategy** $s_i : T_i \to A_i$ maps a valuation to a bid: $s_i(v_i) = b_i$.
- All agents know every $D_j$ and every $s_j$, but each agent only observes their *own* $v_i$ — so agent $i$ reasons about agent $j$'s bid only in expectation, over $v_j \sim D_j$ pushed through $s_j$.
- (This course only considers pure strategies $s_i$, even though the *outcome* is still random through the $v_j$'s.)[^csc304-lec10]

## Bayes-Nash equilibrium

Given a strategy profile $\vec s = (s_1,\dots,s_n)$, agent $i$'s expected utility is
$$\mathbb{E}_{\{v_j \sim D_j\}_{j\neq i}}\big[u_i(s_1(v_1),\dots,s_n(v_n))\big]$$
A profile $\vec s$ is a **Bayes-Nash equilibrium (BNE)** if, for every agent $i$, $s_i$ maximizes this expectation given $\vec s_{-i}$ — "I don't know others' exact values, but I know they're rational and I know the distributions, so I can reason about what strategy they're likely using."[^csc304-lec10]

### Where BNE sits between dominant strategies and NE

| Guarantee | What "best response" is conditioned on |
|---|---|
| Dominant-strategy equilibrium | *Regardless of* others' strategies **and** values — the strongest guarantee |
| Bayes-Nash equilibrium (BNE) | *Given* others' strategies, *in expectation over* their values |
| Nash equilibrium (NE) | *Given* others' strategies **and** their exact realized values — only checkable after seeing the whole profile |

BNE is strictly weaker than requiring a dominant strategy (it only has to work on average, not against every possible realization), but it's the natural fit for incomplete-information settings where ordinary NE can't even be stated, since no one observes the full action profile in advance.[^csc304-lec10]

## Worked example: a double auction

A buyer with value $v_b \sim U[0,1]$ submits price $p_b$; a seller with cost $v_s \sim U[0,1]$ (independent of $v_b$) submits price $p_s$; trade happens at price $\frac{p_b+p_s}{2}$ if $p_b \geq p_s$. Does a BNE exist where the buyer bids truthfully ($p_b = v_b$)?[^csc304-hwk2-q4]

**Seller's best response**, assuming the buyer is truthful: quoting $p_s$ trades iff $v_b \geq p_s$, which (since $v_b\sim U[0,1]$) happens with probability $1-p_s$. The seller's expected utility is
$$\mathbb{E}[u_s] = (p_s - v_s)(1-p_s) \;\Rightarrow\; \frac{d}{dp_s} = 1 - 2p_s + v_s = 0 \;\Rightarrow\; p_s(v_s) = \frac{1+v_s}{2}$$
concave in $p_s$, so this is a genuine maximum, and it lands in $[v_s,1]$ as required (the seller never quotes below their own cost).

**Checking the buyer's side**, now that $p_s = \frac{1+v_s}{2} \sim U[0.5,1]$: trade happens iff $p_s \leq p_b \iff v_s \leq 2p_b-1$. Writing $q = 2p_b-1$ for the trade probability, the buyer's expected utility works out to $\mathbb{E}[u_b] = v_b q - \frac{q}{2} - \frac{q^2}{4}$, maximized at $q^* = 2v_b - 1$ for $v_b \geq 0.5$ — which inverts to $p_b^* = v_b$, exactly truthful. For $v_b < 0.5$ the unconstrained optimum is negative, so the real optimum is the corner $q=0$ (bid anything $\leq 0.5$), and truthful bidding ($p_b = v_b < 0.5$) is one of the tied-optimal corner choices.

**Conclusion**: yes, a BNE with a truthful buyer exists, with the seller playing $p_s(v_s) = \frac{1+v_s}{2}$. Note this says nothing about the seller being truthful — the seller's equilibrium bid is strictly above their true cost whenever $v_s < 1$, since in a double auction (unlike a single-sided auction) each side has an incentive to bias their report away from the truth to shift the trade price in their favor.

> An aside worth remembering when working with continuous uniform distributions: $\Pr(x<X) = X$ and $\Pr(x \leq X) = X$ — a single point has probability 0, so strict and non-strict inequalities give the same probability.[^csc304-lec10]

## Check yourself

1. In the double auction above, why does the seller's optimal strategy $p_s(v_s)=\frac{1+v_s}{2}$ never equal $v_s$ (truthful) for any $v_s < 1$, while the buyer's optimal response to *that* strategy is exactly truthful? What's asymmetric between the two sides of this market?
2. Suppose instead $v_b \sim U[0,1]$ but the seller is known to have a *fixed, publicly known* cost $v_s = 0.2$ (not private, no distribution needed). Would "Nash equilibrium" or "Bayes-Nash equilibrium" be the right solution concept to analyze the buyer's bid here, and why?
3. A dominant-strategy equilibrium is also always a BNE, but not every BNE is a dominant-strategy equilibrium. Using the seller's strategy $p_s(v_s)=\frac{1+v_s}{2}$ as a concrete counterexample, explain why it is a best response *in expectation* over $v_b$ but not necessarily against *every* fixed value the buyer's bid could take.

<details>
<summary>Answers</summary>

1. The buyer's optimum happened to invert back to $p_b^*=v_b$ given the seller's specific linear strategy — a feature of how the uniform distribution and the linear price-splitting rule interact in this particular problem, not a general law that "whoever best-responds second ends up truthful." The real asymmetry is that the seller moved "first" in the sense of being optimized against the (assumed) truthful buyer, so the seller fully incorporates their own shading motive ($p_s>v_s$ raises the trade price they receive, which is strictly good for them up to the point it reduces trade probability too much) — nothing in the setup forces the seller's optimum to coincide with truth the way it happened to for the buyer here.
2. Nash equilibrium is the right fit: once the seller's cost is common knowledge (not drawn from a distribution the buyer must average over), the buyer knows the seller's exact value and the seller's resulting best strategy exactly, so the buyer can best-respond to a known fixed target rather than to a distribution — there's no "expectation over types" left to take, which is precisely what distinguishes BNE from NE.
3. Fixing the seller's strategy $p_s(v_s)=\frac{1+v_s}{2}$ as a best response means it maximizes the seller's *expected* utility averaging over $v_b\sim U[0,1]$ when the buyer plays $p_b=v_b$. It is not a dominant strategy because the seller's genuinely-best quote depends on what the buyer's bid distribution looks like — if the buyer instead always bid some fixed known $p_b=0.9$ (a different, degenerate "distribution"), the seller's best response would generally be a different fixed number near $0.9$, not the formula $\frac{1+v_s}{2}$. A dominant strategy would have to stay optimal against *every* possible action the buyer could take, not just against the buyer's assumed equilibrium strategy averaged over their true distribution.

</details>

See also: [sponsored search auctions](sponsored-search-auctions.md) (GSP truth-telling is a BNE question, not a dominant-strategy one), [mechanism design](mechanism-design.md), [Nash equilibrium](nash-equilibrium.md).

[^csc304-lec10]: CSC304 lecture notes: Lec 10
[^csc304-hwk2-q4]: CSC304 Assignment 2, Q4 — Bayes-Nash Equilibria
