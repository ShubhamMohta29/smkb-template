---
type: Concept
title: Stackelberg (sequential) games
description: Sequential-move games where a leader commits to a strategy first and a follower best-responds, why committing first is never worse than playing Nash, and the zero-sum special case.
status: draft
generated: { by: claude/sonnet-5, at: 2026-11-05T05:00:00Z }
sources:
  - id: csc304-lec7
    resource: /CSC304/lectures/notes.md#lec-7---end-of-game-theory
    title: "CSC304 lecture notes: Lec 7 - End of Game Theory"
---

# Stackelberg (sequential) games

A **Stackelberg** or **sequential move game** focuses on two players, a "leader" and a "follower":

- The leader commits to a (possibly mixed) strategy $x_1$ that it cannot change afterward.
- The follower learns $x_1$ and must believe the leader's commitment is credible.
- The follower then chooses a best response $x_2$ (can be assumed pure, without loss of generality). If multiple actions are tied as best responses, ties are broken in the leader's favor — otherwise the leader could use an infinitesimal $\varepsilon$ perturbation of its mixed strategy to force whichever tie-break it prefers anyway.
- $x_2$ is the best response to $x_1$, but $x_1$ need not be a best response to $x_2$ — it's fixed and can't be changed once committed.[^csc304-lec7]

## Why committing first helps

If $(x_1^*, x_2^*)$ is a [Nash equilibrium](nash-equilibrium.md), the leader is always free to commit to $x_1^*$: since it's a NE, $x_2^*$ is still the follower's best response, so the leader gets at least the Nash payoff by committing. The leader may be able to do *better* than $x_1^*$ by committing to something else entirely.

Worked example from the lecture:

||Left|Right|
|-|-|-|
|**Up**|(1,1)|(3,0)|
|**Down**|(0,0)|(2,1)|

The simultaneous-move NE is (Up, Left), paying (1,1). If Player 1 is the Stackelberg leader, committing to Down forces Player 2 to best-respond with Right, giving Player 1 a payoff of 2 instead of 1. Player 1 can do even better with a mixed commitment — e.g. Down with probability $0.5+\varepsilon$, Up with probability $0.5-\varepsilon$: Player 2 still prefers Right, but now there's a chance Player 1 lands on Up and earns 3 instead of 2. (At exactly 50/50, Player 2 is assumed to play Right.)

This advantage doesn't exist in a simultaneous-move game: even if Player 1 *announces* they will play $x_1$, Player 2 has no way to verify they'll actually follow through.[^csc304-lec7]

### Contrast: why the leader needed Down, not just "any" commitment

It's worth being explicit about what makes Down work as a threat where committing to Up would not. Committing to Up changes nothing: Player 2's best response to Up is still Left (payoff 1 beats 0), so the leader gets the same (1,1) as simultaneous play — pointless to commit. Committing to Down works specifically because it *flips* the follower's best response (Right, paying the follower 1, beats Left, paying 0) in a direction that happens to help the leader too (2 beats the 0 they'd get from (Down, Left)). A commitment only pays off for the leader when it changes the follower's incentives *and* the resulting follower response is one the leader actually benefits from — committing to a strategy the follower would ignore is strictly wasted.

## Stackelberg vs. Nash

- Committing first is always at least as good as playing the simultaneous-move game: a NE strategy is always available to commit to, and committing can sometimes do strictly better.
- A real-world application is security/patrol games, where authorities commit to and publicly announce a mixed patrolling strategy.[^csc304-lec7]

## Stackelberg in zero-sum games

Via the [minimax theorem](zero-sum-games.md):
$$\max_{x_1}\min_{x_2} x_1^T A x_2 = \min_{x_2}\max_{x_1} x_1^T A x_2$$
- If P1 goes first: P1 plays the maximin strategy $x_1^*$ maximizing $\min_{x_2}(x_1^*)^T A x_2$; P2 responds with $\arg\min_{x_2} (x_1^*)^T A x_2$.
- If P2 goes first: P2 plays the minimax strategy $x_2^*$ minimizing $\max_{x_1} x_1^T A x_2^*$; P1 responds with $\arg\max_{x_1} x_1^T A x_2^*$.

Because of the minimax theorem, it doesn't matter who commits first in a zero-sum game — both orders reach the same value. This is a sharp contrast with the general (non-zero-sum) case above, where going first was *strictly* better for the leader (2 instead of 1, or a chance at 3) — in zero-sum games that first-mover gain is exactly cancelled out by the fact that anything that helps the leader comes dollar-for-dollar out of the follower, so the follower's best response always erases exactly the advantage the leader tried to create. Stackelberg problems like this are computable in polynomial time.[^csc304-lec7]

## Check yourself

1. In the worked (Up/Down, Left/Right) example, what payoff would Player 1 get by committing to Up instead of Down, and why does that make Up a strictly worse commitment than simultaneous play isn't even required to compare against?
2. Why does tie-breaking in the leader's favor matter for the *mixed* commitment ($0.5+\varepsilon$) to actually work, rather than just always committing to pure Down?
3. Explain in one or two sentences why the Stackelberg leader's advantage disappears in zero-sum games but not in general-sum games like the Up/Down example.

<details>
<summary>Answers</summary>

1. Player 1 gets 1 (Player 2 best-responds to Up with Left, since 1 > 0 for Player 2) — identical to the simultaneous NE payoff. It's not "worse than simultaneous play," it's exactly *equal* to it, which is precisely why it's a wasted commitment: the leader gains nothing by moving first if the commitment doesn't change the follower's best response in the leader's favor.
2. At a 50/50 mix, Player 2 is indifferent between Left and Right in expectation only if the tie-break convention didn't exist — with tie-breaking in the leader's favor, Player 2 picks Right (the one that benefits the leader) rather than Left, which is what lets the leader bank on getting at least the Down-forced payoff while still keeping a chance at Up's 3. Without a leader-favoring tie-break rule, the follower could instead pick Left at the tie, undermining the whole mixed-commitment strategy.
3. In zero-sum games, anything that improves the leader's payoff by exactly that much decreases the follower's, so the follower's best response always cancels the leader's attempted gain — this is exactly what the minimax theorem's equality $V_1^*=V_2^*$ encodes. In general-sum games like Up/Down, a commitment can shift both players' incentives in a way that doesn't have to cancel out, so the leader can gain without the follower's response erasing it.

</details>

[^csc304-lec7]: CSC304 lecture notes: Lec 7 - End of Game Theory
