---
type: Concept
title: Zero-sum games, maximin, and minimax
description: Two-player games where rewards sum to zero, the worst-case-optimal strategy for each side, and why those strategies meet exactly at the value of a Nash equilibrium.
status: draft
generated: { by: claude/sonnet-5, at: 2026-11-05T05:00:00Z }
sources:
  - id: csc304-lec6
    resource: /CSC304/lectures/notes.md#lec-6
    title: "CSC304 lecture notes: Lec 6"
---

# Zero-sum games, maximin, and minimax

A **zero-sum game** is a special case of a normal-form game where the total reward across all players is constant in every outcome. Without loss of generality (rewards can always be additively shifted without changing the game's structure), assume that constant is 0, so reward to player 2 = $-$reward to player 1. A single matrix $A$ (player 1's reward in each cell) then describes the whole game: the row player wants to maximize the entry, the column player wants to minimize it.[^csc304-lec6]

Example — rock–paper–scissors as a payoff matrix for the row player:

||Rock|Paper|Scissor|
|-|-|-|-|
|**Rock**|0|-1|1|
|**Paper**|1|0|-1|
|**Scissor**|-1|1|0|

## Mixed strategies and expected reward

With row player mixed strategy $x_1 = (x_{1,1}, x_{1,2}, \dots)$ and column player mixed strategy $x_2 = (x_{2,1}, x_{2,2}, \dots)$, the probability of cell $(i,j)$ being played is $x_{1,i}\cdot x_{2,j}$, so:
$$\text{reward to row player} = x_1^T A x_2 = \sum_{i,j} x_{1,i}\cdot x_{2,j}\cdot A_{i,j}$$
Reward to the column player is $-x_1^T A x_2$.[^csc304-lec6]

## Maximin and minimax strategies

- **Maximin** (row player's worst-case thinking): if I play $x_1$, the column player might respond with whatever $x_2$ minimizes my reward. So pick $x_1$ to maximize that worst case:
$$V_1^* = \max_{x_1}\min_{x_2} x_1^T A x_2$$
Playing the maximizer $x_1^*$ guarantees the row player a reward of at least $V_1^*$.
- **Minimax** (column player's worst-case thinking, symmetric):
$$V_2^* = \min_{x_2}\max_{x_1} x_1^T A x_2$$
Playing the minimizer $x_2^*$ guarantees the row player gets *at most* $V_2^*$.

This is different from a [Nash equilibrium](nash-equilibrium.md): under maximin, the column player is doing the worst possible thing to the row player given $x_1^*$, but that doesn't mean $x_1^*$ is the row player's best response to that — $x_1^*$ only maximizes the worst-case guarantee, not necessarily the actual payoff against whatever the opponent ends up playing.[^csc304-lec6]

## Maximin ≤ minimax, and the connection to Nash equilibrium

**Claim**: $V_1^* \leq V_2^*$ always. Consider any NE $(x_1^*, x_2^*)$ with row-player reward $p = (x_1^*)^T A x_2^*$. By the maximin definition, $V_1^* \leq p$; by the minimax definition, $p \leq V_2^*$; so $V_1^* \leq V_2^*$. When both players actually play their safe (maximin/minimax) strategies at a Nash equilibrium, the two values coincide: $V_1^* = V_2^*$ — this is the **minimax theorem**, reused in [Stackelberg zero-sum games](stackelberg-games.md).[^csc304-lec6]

### Worked example: deriving maximin/minimax for Matching Pennies

Take the Matching Pennies matrix from [Nash equilibrium](nash-equilibrium.md) (row wins on a match):

||Heads|Tails|
|-|-|-|
|**Heads**|1|-1|
|**Tails**|-1|1|

If the row player commits to Heads with probability $p$, the column player (minimizing) will pick whichever response is worse for the row player:
$$\min_{x_2}\{\,p - (1-p),\ -p + (1-p)\,\} = \min\{2p-1,\ 1-2p\} = -|2p-1|$$
Maximizing over $p$: this worst case is largest exactly when $2p - 1 = 0$, i.e. $p = \tfrac12$, giving $V_1^* = 0$. By the matrix's symmetry, $V_2^* = 0$ too — confirming $V_1^* = V_2^* = 0$, matching the $p=\tfrac12$ NE found via the indifference principle. Away from $p=\tfrac12$ (say $p=0.6$), the guaranteed worst case drops to $-|2(0.6)-1| = -0.2$: exactly the exploit computed in the [Nash equilibrium self-check](nash-equilibrium.md), now seen from the maximin side — committing to an unbalanced mix *lowers your own worst-case guarantee*, not just gives the opponent an edge.

To find *every* Nash equilibrium of a zero-sum game: compute the set of maximizers of the maximin problem and the set of minimizers of the minimax problem, then take the cross product — e.g. if the maximin maximizers are $\{a,b\}$ and the minimax minimizers are $\{d,e\}$, the set of all NE is $\{(a,d),(a,e),(b,d),(b,e)\}$.[^csc304-lec6]

## Check yourself

1. In the worked example, why does the row player's worst-case guarantee $-|2p-1|$ get *more negative* the further $p$ drifts from $\tfrac12$ in either direction, rather than only when $p$ is too low?
2. If a zero-sum game's maximin value $V_1^*$ came out *strictly less* than its minimax value $V_2^*$, what would that imply about the minimax theorem — is that possible for a finite game?
3. Suppose in some other zero-sum game the maximin maximizer set is $\{a\}$ (unique) and the minimax minimizer set is $\{d, e\}$ (two strategies). How many Nash equilibria does the game have, and what are they?

<details>
<summary>Answers</summary>

1. The expression $-|2p-1|$ is symmetric around $p=\tfrac12$: being predictably biased toward Heads ($p>\tfrac12$) lets the opponent exploit it by always playing Tails, and being biased toward Tails ($p<\tfrac12$) is exploited the opposite way — either direction of predictability costs you, which is exactly why the unbiased $p=\tfrac12$ is the unique safe point.
2. No — the minimax theorem (proved via the NE sandwich $V_1^* \leq p \leq V_2^*$) guarantees $V_1^* \leq V_2^*$ always, and Nash's existence theorem guarantees some NE $(x_1^*,x_2^*)$ exists for any finite game, which forces equality $V_1^*=V_2^*$ at that NE's value. A strict $V_1^* < V_2^*$ for a finite zero-sum game would contradict both theorems holding simultaneously, so it cannot happen.
3. Two Nash equilibria: taking the cross product of $\{a\}$ and $\{d,e\}$ gives $\{(a,d), (a,e)\}$.

</details>

[^csc304-lec6]: CSC304 lecture notes: Lec 6
