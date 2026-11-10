---
type: Concept
title: Single-item Vickrey auction
description: The second-price sealed-bid auction rule for a single item, the intuition for why it's strategyproof, and the case-by-case proof that truthful bidding is a dominant strategy.
status: draft
generated: { by: claude/sonnet-5, at: 2026-11-05T05:00:00Z }
sources:
  - id: csc304-lec8
    resource: "/CSC304/lectures/notes.md#lec-8---start-of-mechanism-design-with-money"
    title: "CSC304 lecture notes: Lec 8 - Start of Mechanism Design with money"
---

# Single-item Vickrey auction

Using the [mechanism design](mechanism-design.md) notation with $v_i$ = agent $i$'s value for the single item on offer:

- $f(\tilde v)$: give the item to $i^* \in \arg\max_i \tilde v_i$ — the highest reported bidder wins.
- $p(\tilde v)$: the winner pays $p_{i^*} = \max_{j \neq i^*} \tilde v_j$ — the *second*-highest bid; everyone else pays nothing.

So the highest bidder wins and pays the second-highest bid. Example: bids $(100, 90, 10)$ — player 1 wins, pays 90. Tied example: $(100, 90, 100)$ — the item goes to either tied top bidder, who still pays 100 (the highest bid among the remaining bidders once the winner is removed).[^csc304-lec8]

## The one-sentence intuition

Your own bid decides **whether** you win, but — once you're winning — it never decides **what you pay**: the price is fixed by the second-highest *other* bid, a number entirely outside your control. Since inflating your bid can only change whether you cross that fixed price (possibly dragging you into a losing deal), and deflating it can only risk losing an item you'd have profited from, there is no direction in which lying helps. This is the plain-English version of the case analysis below, and it's also *why* the mechanism-design desideratum list in [mechanism design](mechanism-design.md) singles out the Vickrey rule as the fix for the pay-as-bid mechanism's failure.

## Theorem: the Vickrey auction is strategyproof

Fix agent $i$, true value $v_i$, and the reports of everyone else $\tilde v_{-i}$, which fixes $b = \max_{j \neq i} \tilde v_j$ (the highest competing bid).

- **Case $v_i < b$**: truthfully, $i$ loses, $u = 0$. Any lie with $\tilde v_i < b$ still loses ($u=0$); any lie with $\tilde v_i > b$ makes $i$ win and pay $b$, giving $u = v_i - b < 0$; a tie ($\tilde v_i = b$) gives $u \leq 0$ either way. Every lie gives $u \leq 0$ — the truthful utility — so truth is at least as good.
- **Case $v_i = b$**: truthfully, $i$ ties with the top competing bid; whether $i$ wins ($u = v_i - b = 0$) or loses ($u=0$), the result is $u=0$. Every possible lie also gives $u \leq 0$ (losing: $u=0$; winning: $u = v_i - b = 0$). No lie beats the truth.
- **Case $v_i > b$**: truthfully, $i$ wins outright and pays $b$, so $u = v_i - b > 0$. Lying to lose gives $u = 0 < v_i - b$ (strictly worse). Lying but still winning gives the same $u = v_i - b$ (no better). A tied lie gives $u \leq v_i - b$. So truth is at least as good as every lie.

In every case and for every possible $\tilde v_{-i}$, reporting the true $v_i$ gives $i$ at least as much utility as any lie — truthful bidding is a (weakly) dominant strategy, matching the [truthfulness desideratum](mechanism-design.md).[^csc304-lec8]

## Why the price has to be the *second*-highest bid

A naive alternative — charging the winner an amount tied to their own bid — breaks strategyproofness. For reported bids $(70, 60, 50, 40)$:

- **Attempt 1** (not strategyproof): paying the bid immediately below your own lets the top bidder shade their report down. The 70-bidder would normally pay 60, but can misreport anything strictly between 50 and 60 and still win while paying only just above 50 — so they have an incentive to lie.
- **Attempt 2** (the Vickrey rule — strategyproof): the 70-bidder still wins and pays 50 either way, because the price doesn't depend on their own report once they're already winning, so misreporting can't lower what they pay without losing the item.[^csc304-lec8]

This pair of attempts is a direct illustration of the one-sentence intuition above: Attempt 1 fails *because* the price tracks the winner's own bid (so shading it down pays off); Attempt 2 fixes it *because* the price is pinned to someone else's bid instead.

## Check yourself

1. In Attempt 1 with bids $(70, 60, 50, 40)$, what is the *lowest* value the 70-bidder could report and still win, and what would they pay at that report? Why does this confirm the misreporting incentive?
2. Using the case analysis above, what single-sentence rule tells you whether a lie can ever strictly help agent $i$, in terms of $v_i$ and $b$?
3. Suppose bids are $(100, 90, 10)$ and the second-place bidder (true value 90) considers reporting $95$ instead. Walk through which case from the proof applies and confirm they're not better off.

<details>
<summary>Answers</summary>

1. Just above 50 (anything $> 50$, e.g. $50.01$) — they'd still beat the 50- and 40-bidders and pay just above 50 under Attempt 1's "pay the next bid down" rule, instead of the 60 they'd pay by reporting truthfully. This confirms the incentive because it's a strictly lower payment for the same win.
2. A lie can only ever help if it flips the outcome in a way that exploits the *gap* between $v_i$ and $b$ — but the proof shows every case where $v_i \neq b$ already has the truthful choice landing on the side of that gap that maximizes utility, so no, a lie can never strictly help; at best (when $v_i=b$) it ties.
3. The 90-bidder has $v_i = 90$ and faces $b = \max(100,10) = 100$ from their perspective, i.e. $v_i < b$ (case 1). Reporting $\tilde v_i = 95$ is still $<100=b$, so they still lose and get $u=0$, same as telling the truth — no improvement, consistent with case 1's conclusion that every lie gives $u \leq 0$, the truthful utility.

</details>

See also: [VCG auction](vcg-auction.md), which generalizes this rule beyond single-item auctions.

[^csc304-lec8]: CSC304 lecture notes: Lec 8 - Start of Mechanism Design with money
