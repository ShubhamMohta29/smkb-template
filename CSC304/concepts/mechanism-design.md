---
type: Concept
title: "Mechanism design with money: setup and desiderata"
description: The formal model of a mechanism (an outcome rule plus a payment rule) over privately-valued agents, and the four properties used to judge one — truthfulness, individual rationality, no payments to agents, and welfare maximization.
status: draft
generated: { by: claude/sonnet-5, at: 2026-11-05T05:00:00Z }
sources:
  - id: csc304-lec8
    resource: "/CSC304/lectures/notes.md#lec-8---start-of-mechanism-design-with-money"
    title: "CSC304 lecture notes: Lec 8 - Start of Mechanism Design with money"
---

# Mechanism design with money: setup and desiderata

Mechanism design flips the perspective of [game theory](normal-form-games.md): instead of analyzing a given game, a designer chooses the rules of the game — e.g. the reward values in each cell of a normal-form game — to make rational self-interested agents produce some desired outcome. With money, the designer can additionally pay agents or charge agents depending on what they report. The goal throughout is to design a game such that something good happens when everyone acts rationally, and in this course the main target is getting agents to truthfully reveal private information.[^csc304-lec8]

## Mathematical setup

- $A$ = a finite set of possible outcomes.
- Each agent $i$ has a private **valuation** $v_i : A \to \mathbb{R}$, but may *report* a different $\tilde v_i$ instead of their true $v_i$.
- A **mechanism** is a pair of rules $(f, p)$ taking the reported valuation profile $\tilde v = (\tilde v_1,\dots,\tilde v_n)$ as input:
  - $f(\tilde v) \in A$ — the **social choice function**: the outcome implemented.
  - $p(\tilde v) = (p_1,\dots,p_n)$ — the **payment scheme**: $p_i(\tilde v)$ is what agent $i$ must pay, and it can depend on *everyone's* reports, not just $i$'s own.
- Agent $i$'s utility: $u_i = v_i(f(\tilde v)) - p_i(\tilde v)$.
- Agents generally don't know other agents' actions or utilities.[^csc304-lec8]

## Desiderata

- **Truthfulness / strategyproofness**: for all agents $i$, all true valuations $v_i$, and all report profiles $\tilde v = (\tilde v_1,\dots,\tilde v_i,\dots,\tilde v_n)$:
$$u_i(v_i, \tilde v_{-i}) \geq u_i(\tilde v_i, \tilde v_{-i})$$
  "Every agent is at least as happy reporting the truth as telling any lie, no matter what everyone else reports." This is almost the same as truth-telling being a weakly dominated action in the [dominance](normal-form-games.md) sense — the difference is that weak dominance additionally required *strict* improvement against at least one opponent profile, which isn't required here.
- **Individual rationality (IR)**: for all agents $i$, their true $v_i$, and others' reports $\tilde v_{-i}$:
$$u_i(v_i, \tilde v_{-i}) \geq 0$$
  "No agent should regret participating if they tell the truth" — assuming the utility of not participating at all is 0.
- **No payments to agents**: for all $i$ and all $\tilde v$: $p_i(\tilde v) \geq 0$. "Agents pay the centre, never the other way around." Standard for auctions, though some settings (e.g. procurement) reverse this.
- **Welfare maximization**: $f(\tilde v) \in \arg\max_a \sum_i \tilde v_i(a)$ — important when making agents happy matters more than short-term revenue. Equivalently, think of the mechanism itself as "agent $n+1$" with utility equal to total payments received, $\sum_i p_i(\tilde v)$; then total utility across everyone collapses to:
$$\left(\sum_i v_i(f(\tilde v)) - p_i(\tilde v)\right) + \left(\sum_i p_i(\tilde v)\right) = \sum_i v_i(f(\tilde v))$$
  so welfare maximization is just choosing $f$ to maximize the total *reported* value — the social optimum for the reported values.[^csc304-lec8]

### Why the four properties are genuinely independent

It's tempting to think these desiderata come as a package, but each one rules out a different failure, and simple (bad) mechanisms show they can fail separately:

- *"Always give the outcome to agent 1, free of charge."* Satisfies IR (everyone's utility is $\geq 0$, nobody pays) and no-payments trivially, but fails welfare maximization (ignores everyone else's valuation) and fails truthfulness only vacuously — with no payments depending on reports, no agent's report changes anything, so there's nothing to lie *about* in a way that matters, which is itself a red flag that the mechanism is designed to be too inert to be useful.
- *"Give the outcome to whoever reports the highest value, and charge them their own reported value"* (a naive "pay-as-bid" rule). Satisfies welfare maximization and no-payments and even IR at exactly $u_i=0$ for the winner — but is *not* strategyproof: the winner could have reported a slightly lower value, still won, and paid less, so they're incentivized to shade their bid down. This is exactly the failure the [Vickrey auction](vickrey-auction.md) is built to avoid.
- *"Give the outcome to the highest reported bidder, but have them pay a fixed fine of 1000 regardless of their value."* Could still be strategyproof and welfare-maximizing, but breaks individual rationality the moment an agent's true value is below 1000 — they'd regret participating even while telling the truth.

Seeing each property fail on its own, with a one-line reason, is what distinguishes a mechanism designer's checklist from just repeating the four formal definitions.

## Check yourself

1. For the "pay-as-bid" example above, construct a tiny 2-agent numeric scenario (true values, and a lie for the winner) that shows the winner's incentive to misreport explicitly — what do they pay before and after lying?
2. Why does "give the outcome to agent 1 for free" fail welfare maximization specifically, rather than failing truthfulness or IR?
3. A mechanism satisfies IR and no-payments-to-agents but is not welfare-maximizing. Is it possible for such a mechanism to still be strategyproof? Why or why not?

<details>
<summary>Answers</summary>

1. Two agents report true values $v_1=10, v_2=4$. Under pay-as-bid, agent 1 wins and pays their own reported value. Truthfully reporting $10$, agent 1 gets $u_1 = 10-10=0$. If agent 1 instead reports $\tilde v_1 = 5$ (still above $v_2=4$, so still wins), they pay $5$ and get $u_1 = 10-5=5 > 0$ — strictly better than telling the truth, so they're incentivized to lie.
2. Welfare maximization specifically requires $f$ to maximize the *sum* of everyone's reported values; a rule that ignores every report except whether agent 1 exists clearly isn't choosing an outcome based on that sum, so it fails that criterion directly — independent of whether anyone has an incentive to lie (truthfulness) or whether anyone regrets participating (IR), both of which this mechanism happens to satisfy.
3. Yes — strategyproofness only requires that lying never helps *any individual agent*, which says nothing about whether the chosen outcome maximizes total reported welfare. A mechanism that, say, always picks a fixed outcome regardless of reports is trivially strategyproof (nothing you report changes anything) and can simultaneously satisfy IR/no-payments while being arbitrarily far from welfare-maximizing. This is exactly why welfare maximization has to be checked as its own separate property.

</details>

See also: [single-item Vickrey auction](vickrey-auction.md), [VCG auction](vcg-auction.md).

[^csc304-lec8]: CSC304 lecture notes: Lec 8 - Start of Mechanism Design with money
