---
type: Concept
title: Potential games, congestion games, and Braess's paradox
description: Potential functions as a tool for proving pure Nash equilibria exist, congestion games as their general form, and the counterintuitive case where adding an option makes equilibria worse.
status: draft
generated: { by: claude/sonnet-5, at: 2026-11-05T05:00:00Z }
sources:
  - id: csc304-lec5
    resource: /CSC304/lectures/notes.md#lec-5
    title: "CSC304 lecture notes: Lec 5"
  - id: csc304-lec6
    resource: /CSC304/lectures/notes.md#lec-6
    title: "CSC304 lecture notes: Lec 6"
---

# Potential games, congestion games, and Braess's paradox

**Theorem**: every [cost-sharing game](price-of-anarchy-and-stability.md) has a pure Nash equilibrium. The proof uses *potential functions*.[^csc304-lec5]

## Potential functions

A **potential function** $\Phi: \Pi_i S_i \to \mathbb{R}_+$ is a function such that for every pure strategy profile $\vec P = (P_1,\dots,P_n)$, player $i$, and alternate strategy $P_i'$ of player $i$:
$$c_i(P_i', \vec P_{-i}) - c_i(\vec P) = \Phi(P_i', \vec P_{-i}) - \Phi(\vec P)$$

When a *single* player changes their strategy, the change in $\Phi$ exactly equals the change in **that player's own cost** — not the change in social cost. Social cost reflects the change across *all* players, so it is generally not a valid potential function.[^csc304-lec5]

### Worked example: watching $\Phi$ track one player's cost exactly

Two players can each use a shared edge of cost $c_e = 6$, or their own private edge costing $2$ (unused by anyone else). Start with player 1 on the shared edge alone and player 2 on their private edge. $E(\vec P)$ = {shared edge ($n_e=1$), player 2's private edge ($n_e=1$)}, so:
$$\Phi(\vec P) = \frac{6}{1} + \frac{2}{1} = 8$$
Now suppose player 2 switches onto the shared edge too, abandoning their private edge. The shared edge now has $n_e = 2$ users, and the private edge drops out of $E(\vec P')$ entirely (no one uses it anymore):
$$\Phi(\vec P') = \frac{6}{1} + \frac{6}{2} = 9$$
$\Phi$ rose by $9 - 8 = 1$. Check this against player 2's *actual* cost change: before, they paid $2$ for their private edge; after, they pay $6/2 = 3$ for half the shared edge — a rise of $1$. The two numbers match exactly, exactly as the potential-function definition promises, because player 2 was the only one who moved.

### Potential function implies pure NE

Consider the profile $\vec P$ that minimizes $\Phi$. If player $i$ deviates to $P_i'$:
$$c_i(P_i', \vec P_{-i}) - c_i(P_i, \vec P_{-i}) = \Phi(P_i', \vec P_{-i}) - \Phi(P_i, \vec P_{-i}) \geq 0$$
The inequality holds because $\Phi(P_i, \vec P_{-i})$ is already the lowest possible value. So player $i$'s cost cannot decrease by deviating — the potential-minimizing profile is a pure NE.[^csc304-lec5]

### Potential function for cost-sharing games

Let $n_e(\vec P)$ be the number of players using edge $e$ in $\vec P$. Then:
$$\Phi(\vec P) = \sum_{e \in E(\vec P)} \sum_{k=1}^{n_e(\vec P)} \frac{c_e}{k} = \sum_{e \in E(\vec P)} c_e \cdot \left(1 + \frac12 + \frac13 + \dots + \frac{1}{n_e(\vec P)}\right)$$
The actual cost of edge $e$ to each player sharing it is $c_e / n_e(\vec P)$, but $\Phi$ sums *every* fraction from $c_e/1$ up to $c_e/n_e(\vec P)$, not just the one each player pays.[^csc304-lec5]

Since $1 \leq 1 + \frac12 + \dots + \frac{1}{n_e(\vec P)} \leq H_n$ (the $n$-th harmonic number), the social cost and this potential are related by:
$$C(\vec P) \leq \Phi(\vec P) \leq C(\vec P) \cdot H_n = C(\vec P) \cdot O(\log n)$$
Letting $\vec P_{NE}$ minimize $\Phi$ and $\vec P_{OPT}$ minimize social cost $C$:
$$C(\vec P_{NE}) \leq \Phi(\vec P_{NE}) \leq \Phi(\vec P_{OPT}) \leq C(\vec P_{OPT}) \cdot O(\log n)$$
This gives an $O(\log n)$ bound on the [price of anarchy](price-of-anarchy-and-stability.md) for cost-sharing games — a big improvement over the general $n$ bound proved there by a cruder "switch-everyone-at-once" argument.[^csc304-lec5]

A useful caveat: every game with a potential function has a pure NE, but the converse doesn't hold — a game can have a pure NE without having any potential function.[^csc304-lec5]

## Congestion games

**Congestion games** generalize cost-sharing games: $n$ players, $m$ resources (e.g. edges); each player $i$ chooses a set of resources $P_i$ (e.g. an $s_i \to t_i$ path); when $n_j$ players use resource $j$, each of them pays cost $f_j(n_j)$; a player's total cost is the sum of the costs of the resources they use. Cost-sharing games are the special case where $f_j(n_j) = c_j / n_j$ (a fixed edge cost split evenly); congestion games allow *any* nondecreasing cost-per-user function, which is exactly what makes [Braess's paradox](#braesss-paradox) possible below.

- **Theorem**: every congestion game is a potential game, with
$$\Phi(\vec P) = \sum_{j \in E(\vec P)} \sum_{k=1}^{n_j(\vec P)} f_j(k)$$
- **Theorem**: conversely, every potential game is equivalent to some congestion game.[^csc304-lec6]

## Braess's paradox

**Braess's paradox** occurs when a resource's cost *increases* with the number of players using it. Adding a new option can then make the resulting equilibrium worse than the original one — yet players still aren't willing to voluntarily go back to playing the original equilibrium once the new option exists, because nobody can unilaterally improve by abandoning the new route alone (that's exactly the NE condition — it's locally stable even though it's globally worse).[^csc304-lec6] This is the key qualitative difference from cost-sharing games: there, adding capacity (a cheaper way to split a fixed cost among more users) can only help; in general congestion games, a resource that gets *more expensive* per user as load grows can make a new equilibrium strictly worse for everyone than the one before the option existed.

## Check yourself

1. In the worked example above, if a *third* player also joined the shared edge, would $\Phi$'s value for that edge increase by more, less, or the same amount as it did going from one user to two? Why?
2. Why does the potential-function argument for pure NE existence break down for social cost $C$ itself (i.e. why can't you just use $\Phi = C$)?
3. Braess's paradox needs a cost function $f_j$ that increases with congestion. Would the paradox still be possible in a pure cost-sharing game, where each user of edge $e$ always pays exactly $c_e / n_e$? Why or why not?

<details>
<summary>Answers</summary>

1. By *less*: the edge's potential contribution is $c_e \cdot H_{n_e}$, and the harmonic numbers $H_1, H_2, H_3,\dots$ have shrinking gaps ($H_2 - H_1 = \tfrac12$, $H_3 - H_2 = \tfrac13$), so each additional user adds a smaller term than the last.
2. Because a single player's deviation changes the cost of *every* player on the resources affected, not just their own — so the change in $C$ reflects everyone's cost change combined, while the potential-function definition requires the change in $\Phi$ to match the change in cost for *only the deviating player*. $C$ generally fails that matching condition.
3. No — in a cost-sharing game, adding a user to an edge always makes the cost *per user* go down (it's $c_e/n_e$, a fixed total split more ways), so an existing user is never made worse off by someone else joining their edge. Braess's paradox specifically needs the opposite: a resource getting *more expensive* per user as load increases, which is only possible under the more general congestion-game cost functions $f_j(n_j)$, not the cost-sharing special case.

</details>

[^csc304-lec5]: CSC304 lecture notes: Lec 5
[^csc304-lec6]: CSC304 lecture notes: Lec 6
