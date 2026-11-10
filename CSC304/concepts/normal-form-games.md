---
type: Concept
title: Normal form games and strategy dominance
description: The matrix representation of a simultaneous-move game, pure vs. mixed strategies, and when one strategy dominates another.
status: draft
generated: { by: claude/sonnet-5, at: 2026-11-05T05:00:00Z }
sources:
  - id: csc304-lec1
    resource: /CSC304/lectures/notes.md#lec1---start-of-game-theory
    title: "CSC304 lecture notes: Lec1 - Start of Game Theory"
  - id: csc304-lec2
    resource: /CSC304/lectures/notes.md#lec-2
    title: "CSC304 lecture notes: Lec 2"
---

# Normal form games and strategy dominance

A **normal form game** is specified by:

- A set of players $N = \{1,\dots,n\}$
- A set of actions $(S_1,\dots,S_n)$, where $S_i$ is player $i$'s action space, and an **action profile** $\vec S = (S_1,\dots,S_n)$
- For each player $i$, a utility function $u_i: S^n \to \mathbb{R}$: player $i$'s reward $u_i(S_1,\dots,S_n)$ depends on *everyone's* action, not just their own.[^csc304-lec1]

## Pure vs. mixed strategies

- **Pure strategy**: the player chooses an action deterministically — e.g., committing to a chess move given the game history so far. A pure strategy is the special case of a mixed strategy where the chosen action gets probability 1 and every other action gets probability 0.
- **Mixed strategy**: the player chooses a probability distribution over actions — e.g., betray with probability 0.3, stay silent with probability 0.7.[^csc304-lec1]

## Strategy dominance

Pure strategy $S_i$ **dominates** pure strategy $S_i'$ if player $i$ is always at least as well off playing $S_i$ instead of $S_i'$, regardless of what every other player does:
$$u_i(S_i, \vec S_{-i}) \geq u_i(S_i', \vec S_{-i}), \ \forall \vec S_{-i}$$

- If the inequality is strict for **all** opponent profiles $\vec S_{-i}$, $S_i$ **strictly** dominates $S_i'$.
- If it is strict for **at least one** opponent profile (and only $\geq$ for the rest), $S_i$ **weakly** dominates $S_i'$.
- Strict dominance implies weak dominance — if a strategy is strictly dominant it is automatically weakly dominant too — but weak dominance does not imply strict dominance.[^csc304-lec1]

### Worked example: why "always confess" strictly dominates

The lecture states the dominance inequality abstractly; a concrete 2×2 case makes it click. Two suspects are interrogated separately and can each **Confess** or **Stay Silent** (classic Prisoner's Dilemma, payoffs = years of freedom, higher is better):

||Other: Silent|Other: Confess|
|-|-|-|
|**You: Silent**|3|0|
|**You: Confess**|4|1|

Check dominance for "Confess" against "Silent" from your perspective:
- If the other player stays silent: confessing gives you 4 vs. 3 for staying silent — strictly better.
- If the other player confesses: confessing gives you 1 vs. 0 for staying silent — strictly better.

Confess beats Silent in *every* column, so Confess **strictly dominates** Silent — and by symmetry the same holds for the other player. Both players confessing is the only outcome surviving dominance, even though both would prefer "both silent." This is why dominance alone can predict play without needing [Nash equilibrium](nash-equilibrium.md) machinery — but it also shows dominance-solvable outcomes aren't always the *best* outcome for the players, only the individually rational one.

## Iterated elimination of dominated strategies

When no single strategy dominates every other strategy outright, some strategies may still be individually dominated. **Iterated elimination** assumes every other agent is rational, so their dominated strategies can safely be removed from consideration; removing them can expose a new dominant strategy for the remaining players that wasn't visible before.[^csc304-lec2]

## Check yourself

1. In the Prisoner's Dilemma example above, is "Confess" a *weakly* or *strictly* dominant strategy for each player, and how can you tell from the table?
2. Suppose a strategy $S_i$ weakly — but not strictly — dominates $S_i'$. Construct (in words) a payoff situation where this happens: what has to be true about at least one column vs. the rest?
3. If iterated elimination removes every strategy except one profile for each player, what can you conclude about that remaining profile with respect to [Nash equilibrium](nash-equilibrium.md)?

<details>
<summary>Answers</summary>

1. Strictly dominant: confessing gives a *strictly* higher payoff (4 > 3, and 1 > 0) in **both** columns, not just one.
2. Weak-but-not-strict dominance needs $S_i$ to tie $S_i'$ in at least one opponent profile while still being $\geq$ everywhere — e.g. $S_i$ beats $S_i'$ by 1 point if the opponent plays $A$, but ties exactly if the opponent plays $B$.
3. It must be the unique Nash equilibrium of the game — a profile surviving iterated elimination down to one choice per player can't have a profitable unilateral deviation left, since every alternative was already shown to be dominated (worse) at some stage.

</details>

[^csc304-lec1]: CSC304 lecture notes: Lec1 - Start of Game Theory
[^csc304-lec2]: CSC304 lecture notes: Lec 2
