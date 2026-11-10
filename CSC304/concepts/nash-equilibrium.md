---
type: Concept
title: Nash equilibrium
description: The definition of Nash equilibrium, pure Nash equilibria, Nash's existence theorem, the indifference principle for computing mixed equilibria, and the assumptions behind the solution concept.
status: draft
generated: { by: claude/sonnet-5, at: 2026-11-05T05:00:00Z }
sources:
  - id: csc304-lec2
    resource: /CSC304/lectures/notes.md#lec-2
    title: "CSC304 lecture notes: Lec 2"
  - id: csc304-lec3
    resource: /CSC304/lectures/notes.md#lec-3
    title: "CSC304 lecture notes: Lec 3"
---

# Nash equilibrium

A strategy profile $\vec S$ is a **Nash equilibrium (NE)** if, for every player $i$, $S_i$ is the best action *given that* every other player is playing $\vec S_{-i}$:
$$u_i(S_i, \vec S_{-i}) \geq u_i(S_i', \vec S_{-i}), \ \forall S_i' \text{ and } \forall i$$

Each player's strategy only needs to be best **given** the others' strategies, not best regardless of what they do — this is the key difference from [strategy dominance](normal-form-games.md), which demands a strategy beat the alternative *no matter* what others do. Because NE is conditional on the whole profile, a player's strategy can't be judged "in NE" in isolation; the whole profile has to be checked together. Every strategy surviving [iterated elimination of dominated strategies](normal-form-games.md) down to one option per player is automatically a NE (nothing dominated is left to deviate to), but most NE arise in games where dominance never fully pins down play — NE is the strictly more general solution concept.[^csc304-lec2]

## Pure Nash equilibria

- A strategy profile is **pure** if every $S_i$ is pure (every player deterministically picks one action). Pure profiles are exactly the cells of the normal form matrix.
- A **pure Nash equilibrium (PNE)** is a pure strategy profile that is also a NE — informally, the cells with no outgoing arrows: no player wants to unilaterally switch away.
- A mixed strategy is **fully mixed** when every action is played with strictly positive probability.[^csc304-lec2]

## Nash's existence theorem

**Nash's Theorem**: every finite normal-form game (finitely many players, finitely many actions — i.e. a matrix-form game) has at least one, possibly mixed, Nash equilibrium.[^csc304-lec3]

This is why mixed strategies matter even in small games: **Matching Pennies** (each player picks Heads or Tails; row player wins if they match, column player wins if they don't) has *no* pure NE at all — check every cell and someone always wants to flip. Nash's theorem guarantees a *mixed* NE exists anyway, and the indifference principle below is exactly the tool for finding it.

## The indifference principle

If $(S_i, \vec S_{-i})$ is a Nash equilibrium, then any action to which $S_i$ assigns positive probability must itself be a best response to $\vec S_{-i}$:
$$\text{for each action } a_i \text{ of player } i \text{ with } \Pr_{S_i}[a_i] > 0: \quad u_i(a_i, \vec S_{-i}) \geq u_i(a_i', \vec S_{-i}) \text{ for all actions } a_i' \text{ of player } i$$

**Using it to solve for mixed equilibria**: for every nonempty $T_1 \subseteq S_1$ and $T_2 \subseteq S_2$,
- write generic strategies $s_1, s_2$ randomizing only over $T_1, T_2$,
- apply the indifference principle to player 1 to solve for $s_2$ (the probabilities that make player 1 indifferent across $T_1$),
- apply it to player 2 to solve for $s_1$,
- any solution where every action in $T_1$ gets strictly positive probability under $s_1$, and every action in $T_2$ gets strictly positive probability under $s_2$, is a mixed NE.

The lecture's figure has player 2 mixing $L$ with probability $\frac47$ and $R$ with probability $\frac37$, which makes player 1 indifferent between $T$ and $M$ (with $B$ excluded from the support).[^csc304-lec3]

### Worked example: solving Matching Pennies by indifference

Payoffs to the row player (column player's payoff is the negative — this is a [zero-sum game](zero-sum-games.md)):

||Heads|Tails|
|-|-|-|
|**Heads**|1|-1|
|**Tails**|-1|1|

Let the row player play Heads with probability $p$, Tails with $1-p$. For the column player to be indifferent between Heads and Tails (required at any NE where they mix both), their expected payoff from each must match:
$$\text{col plays Heads: } -p + (1-p) \quad = \quad \text{col plays Tails: } p - (1-p)$$
$$1 - 2p = 2p - 1 \implies p = \tfrac12$$
By the symmetry of the matrix, the column player's mixing probability works out to $\tfrac12$ too. So the unique NE is both players playing Heads/Tails with probability $\tfrac12$ each — matching the intuition that any predictable bias would let the opponent exploit it.

## Assumptions behind Nash equilibrium

- Players don't communicate or reach a binding agreement beforehand.
- No player can commit first (contrast with [Stackelberg games](stackelberg-games.md), where one player does).
- No external help.
- All players are rational, and this is common knowledge — all players know all players are rational, know that they know it, and so on.
- Players are assumed able to actually calculate the NE and then play it.
- Computing the NE requires full information about what every other player is doing and what rewards they get.[^csc304-lec3]

## Check yourself

1. Why does Matching Pennies have no pure Nash equilibrium, but Nash's theorem still guarantees *some* equilibrium exists?
2. In the Matching Pennies calculation above, what would go wrong (concretely) if the row player played Heads with probability $p = 0.6$ instead of $0.5$? Who could exploit it, and how?
3. A game is solved down to a single profile by iterated elimination of dominated strategies. Does this profile have to be a *pure* Nash equilibrium — why or why not?

<details>
<summary>Answers</summary>

1. In every one of the four pure cells, the losing player strictly prefers to flip to the other action (e.g. at (Heads, Heads), the column player wants to switch to Tails) — so no pure cell is stable. Nash's theorem only promises a *possibly mixed* equilibrium, which is exactly the $(\tfrac12,\tfrac12)$ mix found above.
2. If the row player's Heads probability is $0.6$, the column player's expected payoff from always playing Tails is $0.6(1) + 0.4(-1) = 0.2 > 0$, better than playing Heads ($0.6(-1)+0.4(1) = -0.2$). So the column player should always play Tails, exploiting the predictable bias — which is exactly why indifference (not just "any mix") is required at equilibrium.
3. Yes. Iterated elimination only ever removes *dominated* strategies, i.e. ones that are never a best response to anything an opponent could do. If elimination leaves exactly one pure strategy per player, no player has anything left to profitably deviate to, so by definition that profile satisfies the Nash equilibrium condition — and it's pure, since every surviving strategy is pure.

</details>

See also: [normal form games](normal-form-games.md), [price of anarchy and stability](price-of-anarchy-and-stability.md), [potential games](potential-games.md), [zero-sum games](zero-sum-games.md).

[^csc304-lec2]: CSC304 lecture notes: Lec 2
[^csc304-lec3]: CSC304 lecture notes: Lec 3
