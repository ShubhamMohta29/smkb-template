---
type: Practice
title: "CSC304 Assignment 2 — worked solutions"
description: Walkthrough and answers for CSC304 Fall 2026 Assignment 2 (VCG in continuous/public-project/housing settings, sponsored search, Bayes-Nash equilibria, a twisted second-price auction), worked through in a tutoring session.
status: draft
generated: { by: claude/sonnet-5, at: 2026-11-05T04:56:17Z }
sources:
  - id: hwk2
    resource: "csc304_hwk2.pdf (pasted into chat, not copied into the repo)"
    title: "CSC304 Assignment 2, Fall 2026 (due Nov 6, 2026, 11:59pm ET)"
---

# CSC304 Assignment 2 — worked solutions

Due **November 6, 2026, 11:59pm ET**. Submitted as a group; the student is personally responsible for **Q1** and the **bonus (Q6)**, and used this material as reference/study for the rest. The course's citation policy requires citing any language model consulted, by chat link, for *each* question used in the actual submission — this file is a study aid, not a substitute for that citation on whichever questions go into the group's PDF.

## Q1 — VCG in a Continuous Space

**Approach:** The outcome space $A=[0,10]$ is continuous, so [VCG](../concepts/vcg-auction.md)'s $\arg\max$ becomes a calculus problem rather than a check-every-option search. Total welfare $W(x)=\sum_i v_i(x) = 300-\sum_i(x-y_i)^2$ is maximized exactly where the sum of squared distances to $x$ is minimized — the mean of the $y_i$. Payments reuse the same VCG formula, just re-optimizing $W$ over the two remaining companies each time one is excluded.

**Answer:**
$$W(x) = \big[100-(1-x)^2\big]+\big[100-(5-x)^2\big]+\big[100-(9-x)^2\big] = -3x^2+30x+193$$
$W'(x)=-6x+30=0 \Rightarrow x^* = 5$ (the mean of $1,5,9$; lands in $[0,10]$, and sits exactly at the middle company — a sensible compromise).

Payments, $p_i = \big[\max_x \sum_{j\neq i} v_j(x)\big] - \big[\sum_{j\neq i}v_j(x^*=5)\big]$:
- **Excluding company 1** ($y_2=5,y_3=9$): optimal $x_{-1}^*=\frac{5+9}{2}=7$. Others' welfare there: $v_2(7)+v_3(7)=96+96=192$. Others' welfare at $x^*=5$: $v_2(5)+v_3(5)=100+84=184$. $p_1 = 192-184=\mathbf{8}$.
- **Excluding company 2** ($y_1=1,y_3=9$): optimal $x_{-2}^*=\frac{1+9}{2}=5$ — the *same* as $x^*$. Others' welfare is identical either way ($v_1(5)+v_3(5)=84+84=168$ both times). $p_2 = 168-168=\mathbf{0}$.
- **Excluding company 3** ($y_1=1,y_2=5$): optimal $x_{-3}^*=\frac{1+5}{2}=3$. Others' welfare there: $v_1(3)+v_2(3)=96+96=192$. Others' welfare at $x^*=5$: $v_1(5)+v_2(5)=84+100=184$. $p_3 = 192-184=\mathbf{8}$.

**Build at $x^*=5$. Payments: company 1 pays 8, company 2 pays 0, company 3 pays 8** (total revenue 16). Company 2 pays nothing because it sits exactly where the optimum already is with or without it — it imposes no externality on the other two.

## Q2 — VCG for Public Project

**Approach:** Treat the city as agent $n{+}1$ with value $-C$ if built, $0$ if not, per the hint — this turns "should we build?" into an ordinary [welfare-maximization](../concepts/mechanism-design.md) comparison between the two outcomes, and the per-resident VCG payment formula from [vcg-auction.md](../concepts/vcg-auction.md) does the rest once you track which outcome changes when a resident is removed from the pool.

**Answer:** Let $T=\sum_j v_j$ be total resident value, and $S_{-i}=\sum_{j\neq i} v_j$.

**(a)** Welfare if built (including the city) $= T - C$; welfare if not built $=0$. VCG picks the outcome maximizing total welfare, so it builds iff $T-C \geq 0 \iff T\geq C$ — exactly the stated rule (with the tie broken toward building, as specified).

**(b)** The VCG payment to resident $i$ compares "best welfare for everyone else" with and without $i$:
$$p_i = \max\big(S_{-i}-C,\ 0\big) - \begin{cases}S_{-i}-C & \text{if built}\\ 0 & \text{if not built}\end{cases}$$
If the project is built ($T\geq C$): when $S_{-i}\geq C$ (others alone already clear the cost), both terms equal $S_{-i}-C$, so $p_i=0$. Only when $S_{-i}<C\leq T$ — i.e. $i$ is **pivotal** — does $p_i = 0-(S_{-i}-C) = C-S_{-i} > 0$. If the project isn't built, no one is charged by the problem's own rule. So $p_i\neq0$ only when resident $i$ is pivotal: $\sum_j v_j \geq C > \sum_{j\neq i}v_j$.

**(c)** For a pivotal resident $i$: $p_i = C - \sum_{j\neq i}v_j$.

**(d)** Let $D=T-C\geq0$ (assuming the bridge is built). From (b)/(c), $p_i = \max(0,\ v_i-D)$ for every resident. Let $P=\{i : v_i>D\}$ be the pivotal set, $k=|P|$:
$$\sum_i p_i = \sum_{i\in P}(v_i-D) = \Big(\sum_{i\in P}v_i\Big) - kD \leq T - kD = (C+D) - kD = C + D(1-k)$$
(using $\sum_{i\in P}v_i \leq T$, since it's a subset sum of nonnegative values). If $k\geq1$, $D(1-k)\leq0$ (as $D\geq0$), so $\sum_i p_i \leq C$. If $k=0$, $\sum_i p_i=0\leq C$ trivially. **Either way, $\sum_i p_i \leq C$ — the city never profits.**

## Q3 — Sponsored Search

**Approach:** Sort bidders by value and slots by clickthrough rate; the welfare-maximizing (and GSP) allocation always matches rank-for-rank (highest value to highest CTR — an exchange/rearrangement argument). [VCG's](../concepts/sponsored-search-auctions.md) per-slot price is the externality the assigned bidder imposes on everyone else; GSP's is just the next bidder's bid. Part (c) is cleanest derived directly from the externality definition rather than memorizing a formula — it telescopes into exactly the comparison needed.

**Answer:**

**(a) VCG.** Ranked by value: B(8) > C(5) > A(4) > D(2); ranked by CTR: $s_2(0.5)>s_1(0.3)>s_3(0.2)$. Optimal allocation: **B→$s_2$, C→$s_1$, A→$s_3$, D→nothing**.
Per-bidder payment (total $) = [best welfare for the *other* three] − [others' welfare at the actual allocation, excluding the bidder's own value]:
- **B**: without B, optimal is C→$s_2$,A→$s_1$,D→$s_3$: welfare $=5(.5)+4(.3)+2(.2)=4.1$. With B present, others get $5(.3)+4(.2)+0=2.3$. $p_B^{\$}=4.1-2.3=1.8$ → **per-click $3.60$**.
- **C**: without C, optimal is B→$s_2$,A→$s_1$,D→$s_3$: welfare $=8(.5)+4(.3)+2(.2)=5.6$. With C present, others get $8(.5)+4(.2)+0=4.8$. $p_C^{\$}=5.6-4.8=0.8$ → **per-click $2.667$**.
- **A**: without A, optimal is B→$s_2$,C→$s_1$,D→$s_3$: welfare $=8(.5)+5(.3)+2(.2)=5.9$. With A present, others get $8(.5)+5(.3)+0=5.5$. $p_A^{\$}=5.9-5.5=0.4$ → **per-click $2.00$**.
- **D**: unassigned either way, changes nothing for anyone → **$0$**.

Total VCG revenue $=1.8+0.8+0.4=\mathbf{3.0}$.

**(b) GSP (truthful).** Same allocation (rank-matched). Price per click = the bid of the bidder ranked just below: B pays **C's value, $5$**; C pays **A's value, $4$**; A pays **D's value, $2$**; D pays nothing.
Revenue $= 5(.5)+4(.3)+2(.2) = 2.5+1.2+0.4 = \mathbf{4.1}$ — confirms $\text{GSP}(4.1) \geq \text{VCG}(3.0)$.

**(c) General proof.** With $v_1\geq\dots\geq v_n$, $c_1\geq\dots\geq c_k$, $v_j=0$ for $j>n$, $c_{k+1}=0$, rank $j$ bidder gets slot $j$ under both mechanisms. Deriving the VCG price for slot $j$ directly from the externality definition (removing bidder $j$ shifts ranks $j{+}1,\dots$ up by one slot each; ranks $1,\dots,j-1$ are unaffected and cancel out of the payment):
$$p_j^{VCG} = \sum_{i=j}^{k} v_{i+1}c_i \;-\; \sum_{i=j+1}^{k} v_i c_i = v_{j+1}c_j - \sum_{i=j+1}^{k} c_i\,(v_i - v_{i+1})$$
Since values are sorted descending, $v_i - v_{i+1}\geq 0$ and $c_i\geq 0$, so the subtracted sum is $\geq 0$, giving:
$$p_j^{VCG} \leq v_{j+1}\,c_j = c_j \cdot p_j^{GSP}\text{(per-click)} = \text{GSP revenue from slot }j$$
This holds **slot by slot**, so summing over $j=1,\dots,k$: $\text{VCG revenue} \leq \text{GSP revenue}$, for *any* sponsored search instance with truthful GSP bidding. *(Sanity check against (a)/(b): plugging in the example's numbers reproduces $p_1=1.8,\ p_2=0.8,\ p_3=0.4$ exactly.)*

## Q4 — Bayes-Nash Equilibria

**Approach:** Follow the hint exactly: assume the buyer is truthful ($p_b=v_b$), find the seller's best-response $p_s(v_s)$, then check the buyer's best response given *that* seller strategy is indeed truthful. Both are expected-utility maximizations over a trade probability that's linear in the uniform draw, so each reduces to a one-variable calculus optimization. See [Bayes-Nash equilibrium](../concepts/bayes-nash-equilibrium.md) for the general BNE definition this instantiates.

**Answer:** Assume $p_b=v_b\sim U[0,1]$. Seller's expected utility from quoting $p_s\in[0,1]$: trade happens iff $v_b\geq p_s$, probability $1-p_s$, so
$$E[u_s] = (p_s-v_s)(1-p_s) \;\Rightarrow\; \frac{d}{dp_s}=1-2p_s+v_s=0 \;\Rightarrow\; p_s(v_s) = \frac{1+v_s}{2}$$
(concave, so this is a max; it lands in $[v_s,1]\subset[0,1]$ as required).

Now check the buyer's side: with $v_s\sim U[0,1]$, $p_s=(1+v_s)/2 \sim U[0.5,1]$. Trade happens iff $p_s\leq p_b \iff v_s \leq 2p_b-1$. Writing $q=2p_b-1=\Pr[\text{trade}]$, the buyer's expected utility is
$$E[u_b] = \int_0^{q}\Big(v_b-\tfrac{1+v_s}{2}\Big)dv_s = v_b\,q - \tfrac{q}{2}-\tfrac{q^2}{4}, \qquad \frac{d}{dq}=v_b-\tfrac12-\tfrac{q}{2}=0 \Rightarrow q^*=2v_b-1$$
For $v_b\geq 0.5$: $q^*=2v_b-1 \Rightarrow p_b^* = \frac{q^*+1}{2}=v_b$ — truthful is exactly optimal. For $v_b<0.5$: the unconstrained optimum is negative, so the constrained optimum is the corner $q=0$ (any $p_b\leq0.5$, utility $0$) — truthful bidding ($p_b=v_b<0.5$) is *one* of the tied-optimal choices there too.

**Yes — a BNE with truthful buyer bidding exists. The seller's equilibrium strategy is $p_s(v_s) = \dfrac{1+v_s}{2}$.**

## Q5 — Second-Price Auction with a Twist

**Approach:** Notice the price paid is *always* $\min(b,v')$ regardless of who wins — only *who gets the item* changes with the error. If you bid above the opponent's value, you win with probability $1-p$ (and get nothing with probability $p$); if you bid below, it's the reverse, and in the error branch *you* win paying your own (lower) bid. Writing expected utility as a function of your bid $b$ gives a quadratic — the shape of that quadratic (and hence whether calculus gives a maximum or you need a corner solution) depends on $p$.

**Answer:** Opponent bids $v'\sim U[0,1]$ truthfully.
- If $b>v'$ (you're high): utility $=(1-p)(v-v')$ — you win unless the error strikes, in which case the other person gets it at their own (lower) bid and you get $0$.
- If $b<v'$ (you're low): utility $=p(v-b)$ — you only win via the error, paying your own bid.

$$E[U(b)] = (1-p)\!\int_0^b\!(v-x)\,dx \;+\; p(v-b)(1-b) \;=\; \frac{3p-1}{2}b^2 + \big[v(1-2p)-p\big]b + pv$$

This is a quadratic in $b$. **For $p<\tfrac13$** the coefficient of $b^2$ is negative (concave), so the first-order condition gives a genuine interior maximum:
$$b^*(v,p) = \frac{v(1-2p)-p}{1-3p}$$
(Sanity check: at $p=0$ this gives $b^*=v$, recovering ordinary truthful second-price bidding, as it should.) This is valid as long as it lands in $[0,1]$ — it always satisfies $b^*\leq 1$, but needs $v \geq \frac{p}{1-2p}$ to stay $\geq0$; below that threshold the optimum is the corner $b^*=0$.

**For $p\geq\tfrac13$** the quadratic is convex, so the first-order condition finds a *minimum*, not a maximum — the true optimum sits at a corner ($b^*=0$ or $b^*=1$), and which corner wins depends on both $v$ and $p$ (e.g. at $p=1$, bidding $b^*=0$ is optimal for every $v>0$: you always win via the error and pay nothing). **Flag this to your TA** if the course intends a specific range for $p$ — most of the "interesting" calculus-based answer lives in the $p<1/3$ regime, and the formula above is almost certainly the intended answer, but the full picture genuinely requires this case split.

## Q6 — VCG for Housing Reassignment (Bonus)

**Approach:** This is the same "remove an agent, compare welfare" VCG payment logic as every other question here, but the clever part is in the *proof*, not the setup — the hint's trick (union the $n$ optimal "everyone-but-$i$" matchings and look at the resulting graph's degree structure) is a standard combinatorics move: a graph where every vertex has the same in- and out-degree can be split apart into that many disjoint perfect matchings.

**Answer:** Let $N=\{1,\dots,n\}$, $W(S)=$ max total value over bijections of $S$, $\sigma^*$ the optimal bijection on $N$. By the VCG formula, agent $i$'s payment is
$$p_i = W(N\setminus\{i\}) - \big[W(N) - v_{i,\sigma^*(i)}\big] \;\Rightarrow\; \sum_i p_i = \sum_i W(N\setminus\{i\}) - (n-1)W(N)$$
(using $\sum_i v_{i,\sigma^*(i)} = W(N)$). So the claim $\sum_i p_i\leq0$ reduces to showing $\sum_i W(N\setminus\{i\}) \leq (n-1)W(N)$.

For each $i$, fix an optimal bijection $\sigma_i$ on $N\setminus\{i\}$ achieving $W(N\setminus\{i\})$; view it as $n-1$ directed edges $\{(j,\sigma_i(j))\}$. Taking the union over all $i=1,\dots,n$ gives a multigraph on $N$ with $n(n-1)$ total edges where **every vertex has in-degree and out-degree exactly $n-1$**: vertex $j$ is in the domain/range of $\sigma_i$ for every $i\neq j$ ($n-1$ values of $i$), contributing exactly one out-edge and one in-edge each time.

A digraph that's regular with in-degree = out-degree = $d$ at every vertex always decomposes into $d$ edge-disjoint permutations of the full vertex set (standard corollary of Hall's theorem / König's edge-coloring theorem applied to the equivalent bipartite "agent-as-source vs. agent-as-target" graph: peel off one perfect matching at a time). Here $d=n-1$, so the union decomposes into $n-1$ bijections $\tau_1,\dots,\tau_{n-1}$ of all of $N$ — each one a legitimate candidate outcome for $W(N)$, so $\text{value}(\tau_k)\leq W(N)$ for each $k$.

Since the $\tau_k$'s together use every edge of every $\sigma_i$ exactly once, their total value equals $\sum_i W(N\setminus\{i\})$:
$$\sum_i W(N\setminus\{i\}) = \sum_{k=1}^{n-1}\text{value}(\tau_k) \leq (n-1)\,W(N)$$

**This proves the statement: $\sum_i p_i \leq 0$ in every housing reassignment instance — VCG never makes an overall profit here either**, by the same flavor of argument as Q2(d), just needing the graph-decomposition step to handle the more tangled outcome space.
