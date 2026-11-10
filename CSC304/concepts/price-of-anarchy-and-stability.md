---
type: Concept
title: Price of anarchy and price of stability
description: Measuring how far Nash equilibria can be from the social optimum — worst case (anarchy) and best case (stability) — with the general bound for cost-sharing games, and why it's tight.
status: draft
generated: { by: claude/sonnet-5, at: 2026-11-05T05:00:00Z }
sources:
  - id: csc304-lec4
    resource: /CSC304/lectures/notes.md#lec-4
    title: "CSC304 lecture notes: Lec 4"
---

# Price of anarchy and price of stability

Given a game with a social optimum and one or more [Nash equilibria](nash-equilibrium.md):

- **Price of anarchy (PoA)**: how far the *worst* NE is from the social optimum.
- **Price of stability (PoS)**: how far the *best* NE is from the social optimum.

| | Price of Anarchy | Price of Stability |
|---|---|---|
| Comparison | Worst NE vs. optimum | Best NE vs. optimum |
| Reward framing | $\dfrac{\text{Max total reward}}{\text{Min total reward in any NE}}$ | $\dfrac{\text{Max total reward}}{\text{Max total reward in any NE}}$ |
| Cost framing | $\dfrac{\text{Max total cost in any NE}}{\text{Min total cost}}$ | $\dfrac{\text{Min total cost in any NE}}{\text{Min total cost}}$ |

$$PoA \geq PoS \geq 1$$

If a game has exactly one NE, PoA and PoS are equal — there's no "worst" vs. "best" to distinguish, which is the easiest way to sanity-check these two don't always differ.[^csc304-lec4]

## Cost-sharing games

- Given strategy profile $\vec P$, the cost $c_i(\vec P)$ to player $i$ is the sum of their costs for the edges $e \in P_i$ they use.
- **Social cost**: $C(\vec P) = \sum_i c_i(\vec P)$.
- Equivalently, $C(\vec P) = \sum_{e \in E(\vec P)} c_e$, where $E(\vec P)$ is the set of edges taken by *at least one* player — this is the same total because it sums each used edge's cost once, however many players share it, rather than once per player.[^csc304-lec4]

## Bounding the price of anarchy

**Theorem**: the price of anarchy of a cost-sharing game is at most $n$ (the number of players).

Proof sketch:
- Let the social optimum be $(P_1^*,\dots,P_n^*)$, costing $c_i^*$ to player $i$.
- Take any NE, costing $c_i$ to player $i$, and let $c_i'$ be player $i$'s cost if they unilaterally switched to $P_i^*$ instead.
- Since the profile is a NE, no such switch helps: $c_i' \geq c_i$.
- But $c_i' \leq n \cdot c_i^*$, because $n \cdot c_i^*$ bounds the cost of switching everyone onto the social optimum's edges.
- Combining the two: $c_i \leq n \cdot c_i^*$ for every player $i$, so no NE is worse than $n$ times the social optimum.[^csc304-lec4]

### Why the $n$ bound is actually necessary — not just a loose worst case

The lecture states the theorem; here's why you can't tighten it to, say, $n-1$ in general. Picture $n$ players who could all share a single edge of cost $1$ for a total social cost of $1$ (split $1/n$ each), but a worse NE has them each take their *own* private edge of cost close to $1$ (nobody individually gains by switching to the shared edge alone, if switching to it while everyone else keeps their private edge doesn't reduce *their own* cost below what they're already paying). In the worst arrangement, social cost at that NE approaches $n \cdot 1 = n$ against an optimum of $1$ — hitting the bound. This is exactly the gap [potential games](potential-games.md) close: the same class of games has a much tighter $O(\log n)$ bound once you account for how cost-sharing actually splits among users of an edge, rather than the crude "worst possible switch" argument used here.

## Check yourself

1. If a game happens to have a unique Nash equilibrium, what does that immediately tell you about the relationship between its PoA and PoS — without computing either number?
2. In the $n$-bound proof, which step would break if players could *coordinate* a joint switch to the social optimum, instead of only being allowed one-at-a-time unilateral deviations?
3. True or false: a game with PoA close to 1 must have a *unique* Nash equilibrium. Justify your answer.

<details>
<summary>Answers</summary>

1. PoA = PoS. With only one NE, "worst NE" and "best NE" are the same equilibrium, so both ratios compare that same NE to the optimum.
2. The step "$c_i' \geq c_i$ since the profile is a NE" relies on NE only ruling out *unilateral* deviations being profitable — it says nothing about whether a *coordinated* group deviation could help everyone simultaneously. If joint switching were allowed, a NE wouldn't need to resist it, so that inequality (and the whole bound) would no longer be justified.
3. False. PoA close to 1 only requires the *worst* NE to be close to optimal — a game can have many equilibria, as long as even the worst of them is nearly as good as the social optimum. Uniqueness is a much stronger and separate condition (as in Q1, uniqueness forces PoA = PoS, but a low PoA alone doesn't force uniqueness).

</details>

[^csc304-lec4]: CSC304 lecture notes: Lec 4
