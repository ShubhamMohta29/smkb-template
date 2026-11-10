---
type: Concept
title: Vickrey-Clarke-Groves (VCG) auction
description: The generalization of the Vickrey auction to arbitrary outcome sets — pick the welfare-maximizing outcome, charge each agent the externality they impose on everyone else — and why it is simultaneously strategyproof, individually rational, requires no negative payments, and maximizes welfare.
status: draft
generated: { by: claude/sonnet-5, at: 2026-11-05T05:00:00Z }
sources:
  - id: csc304-lec9
    resource: /CSC304/lectures/notes.md#lec-9
    title: "CSC304 lecture notes: Lec 9"
---

# Vickrey-Clarke-Groves (VCG) auction

Using the [mechanism design](mechanism-design.md) notation ($A$ = outcomes, $v_i$ = true valuation, $\tilde v_i$ = reported valuation, $f$ chooses the outcome, $p$ decides payments), the **VCG auction** generalizes the [single-item Vickrey auction](vickrey-auction.md) to any outcome set:

- $f(\tilde v) = a^* \in \arg\max_{a \in A} \sum_i \tilde v_i(a)$ — pick the outcome maximizing reported welfare.
- $p_i(\tilde v) = \left[\max_a \sum_{j \neq i} \tilde v_j(a)\right] - \left[\sum_{j \neq i} \tilde v_j(a^*)\right]$ — agent $i$ pays the welfare that *everyone else* loses because $i$ is present. The first term is the best welfare achievable for everyone but $i$ under *any* outcome; the second is what everyone but $i$ actually gets under the chosen outcome $a^*$.[^csc304-lec9]

## The single-item Vickrey rule, seen as a special case

It's worth mapping the general VCG payment formula back onto the single-item case to see they're the same rule. With one item and outcomes $A = \{$"give it to agent $k$"$\}$, the welfare-maximizing $a^*$ gives the item to $i^* = \arg\max_i \tilde v_i$. For the winner $i^*$: removing them, the best outcome for "everyone else" is to give the item to the second-highest bidder, worth $\max_{j\neq i^*}\tilde v_j = b$; with $i^*$ present, everyone else gets $0$ (nobody else has the item). So $p_{i^*} = b - 0 = b$ — exactly the second-highest bid, matching the [Vickrey rule](vickrey-auction.md) exactly. For any losing agent $j$: removing them changes nothing about who wins or what anyone else gets, so $p_j = 0$. The "externality" framing and the "second-price" framing are the same payment rule described two different ways.

## Worked example

Allocating an XBox and a PS4 among agents A1–A4, maximizing reported welfare gives: XBox to A4, PS4 to A3.

- A1 and A2 are charged 0: removing either one doesn't change the outcome or payments for anyone else.
- A3 pays $11 - 7 = 4$: the best welfare for others without A3 is $11$ (XBox to A4, PS4 to A1); with A3 present, others get $7$.
- A4 pays $12 - 6 = 6$: the best welfare for others without A4 is $12$ (XBox to A3, PS4 to A1); with A4 present, others get $6$.
- Net utilities: A3 gets $6 - 4 = 2$; A4 gets $7 - 6 = 1$.[^csc304-lec9]

## Properties

- **Strategyproofness**: fixing $\tilde v_{-i}$, agent $i$'s utility for outcome $a$ is $v_i(a) - \left(\blacksquare - \sum_{j\neq i}\tilde v_j(a)\right)$, where $\blacksquare$ is a term $i$ cannot affect. So $i$ wants $f$ to pick the $a$ maximizing $v_i(a) + \sum_{j\neq i}\tilde v_j(a)$. But $f$ actually picks $a$ to maximize $\tilde v_i(a) + \sum_{j\neq i}\tilde v_j(a)$ — so $i$ is best off setting $\tilde v_i = v_i$.[^csc304-lec9]
- **Individual rationality**: with $a^* \in \arg\max_a v_i(a) + \sum_{j\neq i}\tilde v_j(a)$ and $\tilde a \in \arg\max_a \sum_{j\neq i}\tilde v_j(a)$:
$$u_i(v_i, \tilde v_{-i}) = \Big[v_i(a^*) + \sum_{j\neq i}\tilde v_j(a^*)\Big] - \Big[\sum_{j\neq i}\tilde v_j(\tilde a)\Big] \geq 0$$
  because $\sum_j \tilde v_j(a^*) \geq \sum_j \tilde v_j(\tilde a) \geq \sum_{j\neq i}\tilde v_j(\tilde a)$.[^csc304-lec9]
- **No payments to agents**: $p_i(\tilde v) = \sum_{j\neq i}\tilde v_j(\tilde a) - \sum_{j\neq i}\tilde v_j(a^*) \geq 0$, since $\tilde a$ is by definition the *best* outcome for everyone but $i$, so it's at least as good for them as the specific outcome $a^*$.[^csc304-lec9]
- **Welfare maximization**: true by construction — $f$ is defined to maximize the sum of reported values.[^csc304-lec9]

## Check yourself

1. Using the single-item mapping above, what would A3's and A4's payments in the worked example look like if instead there were only *one* item (say, just the XBox) being allocated among A3 and A4 alone? Reduce the general formula to confirm it matches the single-item rule.
2. In the worked example, why is A1 and A2's payment exactly 0 even though they're part of the "everyone else" welfare calculation for A3 and A4?
3. Suppose a VCG-like mechanism instead charged agent $i$ the *raw* welfare of everyone else at $a^*$ (i.e. $\sum_{j\neq i}\tilde v_j(a^*)$), without subtracting anything. Which of the four properties would most directly break, and why?

<details>
<summary>Answers</summary>

1. If only A3 and A4 compete for one item with (say) their reported values from the example, the winner would be whichever values it higher, paying the other's value — exactly the single-item Vickrey rule, because with only two agents and one item, "the best welfare for everyone else without $i$" collapses to "what the other agent would get if they won instead," which is just their bid.
2. Because removing A1 or A2 from the problem doesn't change the optimal allocation (XBox to A4, PS4 to A3) or what A3/A4 individually receive — the externality A1 and A2 impose on others is zero, since their presence or absence changes nothing about the chosen outcome.
3. Individual rationality would break first and most directly: an honest agent could end up paying *more* than the value they receive whenever others' raw welfare at $a^*$ exceeds their own $v_i(a^*)$, since nothing in that modified charge is bounded by what $i$ actually gains. The current VCG payment avoids this by subtracting the *actual* welfare others get at $a^*$ from the *best possible* welfare without $i$, which the individual-rationality proof above relies on directly.

</details>

The single-item Vickrey auction is the special case of VCG where the only possible outcomes are "which single agent gets the item."

[^csc304-lec9]: CSC304 lecture notes: Lec 9
