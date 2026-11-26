---
type: Notes
---

# Notes

## Lec1 - Start of Game Theory

*See also: [Normal form games and strategy dominance](../concepts/normal-form-games.md).*

- **Part 1 of the course:** Game Theory\
Game theory is a way to understand how rational, self-intersted agents act where each agent has a set of possible actions.\
Most relevant real world example of game theory is in security games where authorities need to manage their resources in real time when there are multiple things happening (emergency calls, break ins, murders, etc.). There are models that decide who goes to where to responf to what and those algorithms are driven by game theoretic designs.

- **Part 2 of the course:** Mechanism Design\
Design the rules of the game in a way such that the $n$ rational agents behave *nicely*\
Decide the rewards/penalties
Can be done with/without money. It becomes often impossible without sacrificing the objective a little\
  In mechanism design without money, we must think of certain objectives we want to achieve and how to safeguard them against agents misreporting information and affecting the outcome.

\
Normal Form Games:

- A set of players $N = \{1,\dots,n\}$
- A set of actions $(S_1, \dots, S_n)$, where the action of plaer $i \to S_i$ and the action profile $\vec{S} = (S_1, \dots, S_n)$
- For each player $i$, utility function $u_i:S^n \to \mathbb{R}$. Given the action profile $\vec{S} = (S_1, \dots, S_n)$ each player $i$ gets the reward $u_i(S_1, \dots, S_n)$. The reward that player $i$ gets doesnt just depend on what they pick, but also what every other agent picked.

\
Player Strategies:

- Pure Strats
  - player choosing an action deterministically
  - Ex: Choosing an action to play at every move of a game of chess based on the game history
  - Subset of mixed strat where the chosen action has the probability of 1 and every other action has probability 0.
- Mixed Strats
  - chooses a probability distribution over actions
  - Ex: betray with prob 0.3 and stay silent with prob 0.7

\
Pure Strategy domination: Pure strat $S_i$ dominates pure strat $S_i'$ if the player $i$ is always "better off" playing $S_i$ than $S_i'$, regardless of the strategy of other players.

- $u_i(S_i, \vec{S}_{-i}) \geq u_i(S_i', \vec{S}_{-i}'), \forall \vec{S}_{-i}$
- Strict inequality for some $\vec{S}_{-i}$ means $s_i$ weakly dominates $s_i'$
- Strict inequality for all $\vec{S}_{-i}$ means $s_i$ weakly dominates $s_i'$

\
$s_i$ weakly dominates $s_i'$ when:

- $u_i(s_i, \vec{s}_{-i}) \ge u_i(s_i', \vec{s}_{-i})$ for all $\vec{s}_{-i}$, and
- $u_i(s_i, \vec{s}_{-i}) > u_i(s_i', \vec{s}_{-i})$ for at least one $\vec{s}_{-i}$.

Also, if smthng is weakly dominant, then it *could* also be strictly dominant bcz if that thing is strictly dominant then it *is* weakly dominant.

## Lec 2

*See also: [Nash equilibrium](../concepts/nash-equilibrium.md), [Normal form games and strategy dominance](../concepts/normal-form-games.md).*

Iterated Elimination:

- No single strategy dominates every other strategy, but some might still be dominated
- Assume that every other agent is rational and remove their dominated strategies which may lead to a new dominant strategy

\
Nash Equilibrium:

- A strategy profile $\vec{S}$ is in Nash equilibrium if, for each player $i$, $S_i$ is the best action given that other players are playing $\vec{S}_{-i}$
- $u_i(S_i, \vec{S}_{-i}) \geq u_i(S_i', \vec{S}_{-i}), \forall S_i' \text{ and } \forall i$
- Each player's strategy is only best *given* that strategies of the others and not *regardless*
- Can't reason about a single player in isolation. Can only say you're in NE after seeing the entire strat profile
- Pure strat $S_i$ is deterministic
- Mixed strat $S_i$ can possibly randomize over actions. Fully mixed strat is when every action is played with a positive (>0) probability
- A strategy profile $\vec{S}$ is pure if each $S_i$ is pure (which means every player is playing a pure strategy). These are the cells in the normal form representation
- A pure Nash Eq (PNE) is a pure strat profile that is a NE
- basically the boxes where no one wants to switch (there are no outgoing arrows)

## Lec 3

*See also: [Nash equilibrium](../concepts/nash-equilibrium.md).*

**Nash's Theorem** - Every finite normal game (finite players, finite actions) (matrix form games) has at least one (possibly mixed) Nash Equilibrium

**Indifference Principle** - If $(S_i, \vec{S}_{-i})$ is a Nash eq, then any action to which $S_i$ assigns a positive probability must be a best action given $\vec{S}_{-i}$
$$\text{For each action } a_i \text{ of a player } i \text{ satisfying } Pr_{S_{i}}[a_i] > 0:$$
$$u_i(a_i, \vec{S}_{-i}) \geq u_i (a'_{i}, \vec{S}_{-i}) \text{ for all actions } a_i' \text{ of player } i$$

> Important: Player 1 choose a probability $p$ to make Player 2 indifferent

Applying the indifference principle:

- Let $S_1$ and $S_2$ denote the set of actions of players 1 and 2
- For every $T_1 \subseteq S_1 \space (T_1 \neq \phi)$ and $T_2 \subseteq S_2 \space (T_2 \neq \phi)$
  - write generic strategies $s_1$ and $s_2$ randomizing over $T_1$ and $T_2$
  - Apply the indifference principle to player 1 to solve for $s_2$
  - Apply the indifference principle to player 2 to solve for $s_1$
  - Every solution in which each action in $T_1$ receives a strictly positive probability under $s_1$and each action in $T_2$ recieves a strictly positive probability under $s_2$ is a mixed NE

![Indifference Principle In Action](IndifferencePrincipleInAction.png)
This means that if Player2 play L with $\frac47$ probability and R with $\frac37$ probability, then PLayer 1 is totally indifferent to playing either T or M [he gets the same expected utility from both those actions] (B has been excluded here)

Nash Equilibria:

- Assumptions
  - Assumes the players dont talk with each other and come to an agreement
  - No player can commit first
  - No external help
  - All players are rational
  - All players know that all players are rational
  - All players know that all players know that all players are rational
  - Assume people can calculate the NE and then play the NE
  - Need full information about what other players are doing and the rewards they get to calculate the NE

## Lec 4

*See also: [Price of anarchy and price of stability](../concepts/price-of-anarchy-and-stability.md).*

Price of stability - how far is the best NE from the social optimum\
Price of anarchy - how far is the worst NE from the social optimum

|Price of Anarchy                                                   |Price of Stability                                                 |
|-                                                                  |-                                                                  |
|Worst NE vs optimum                                                |Best NE vs optimum                                                 |
|$\frac{\text{Max total reward}}{\text{Min total reward in any NE}}$|$\frac{\text{Max total reward}}{\text{Max total reward in any NE}}$|
|$\frac{\text{Max total cost in any NE}}{\text{Min total cost}}$    |$\frac{\text{Min total cost in any NE}}{\text{Min total cost}}$    |
$$PoA \geq PoS \geq 1$$

If a game has 1 NE, then the Price of Anarchy and Price of Stability will be equal.

Cost Sharing Games:

- Given strategy profile $\vec{P}$, cost $c_i(\vec{P})$ to player $i$ is sum of his costs for edges $e \in P_i$
- Social cost $C(\vec{P}) = \sum_ic_i(\vec{P})$
- > Note: $C(\vec{P}) = \sum_{e \in E(\vec{P})}c_e$ where $E(\vec{P})$ = {edges taken in $\vec{P}$ by at least one player} because it is essentially just the sum of all the edges taken by at least one player (doest count an edge twice if taken by two players).

\
**Theorem**: The price of anarchy of a cost sharing game is at most $n$
- Suppose the social optimum is $(P^*_1, P^*_2, \dots, P^*_n)$ in which the cost to player $i$ is $c_i^*$
- Take any NE with cost $c_i$ to player $i$
- Let $c_i'$ be his cost if he switches to $P_i^*$
- Since $c_i$ is a NE, then $c_i' \geq c_i$
- But $c_i' \leq n \cdot c_i^*$ because $n \cdot c_i^*$ is the social optimum 
- So, $c_i \leq n \cdot c_i^*$ for each $i \implies$ no worse than $n \space \times$ optimum

## Lec 5

*See also: [Potential games, congestion games, and Braess's paradox](../concepts/potential-games.md).*

__Theorem__: Every cost sharing game has a pure NE
Proof:
- Uses potential functions

\
Potential Functions: $\Phi = \Pi_i S_i \to \mathbb{R_+}$
- is a function such that for every pure strategy profile $\vec{P} = (P_1, \dots, P_n)$, player $i$ and strategy $P_i'$ of $i$ $$c_i(P_i', \vec{P}_{-i}) - c_i(\vec{P}) = \Phi(P_i', \vec{P}_{-i}) - \Phi(\vec{P})$$
- when a singel player $i$ changes their strat, the change in potential function equals the change in cost to $i$
- In contrast, the change in the social cost $C$ equals the total change in cost to all players. Hence, the social cost will often not be a valid function.
- $c_i(P_i', \vec{P}_{-i})$ this means that player $i$ has switched from the strat profile $\vec{P}$ and is no wplaying $P_i'$ while the other players are still playing the same strat profile and this expression denotes the new cost player $i$ has
- social cost is not a good potential fucntion because social cost is the change in rewards/cost of ALL the players while the potential function is interested in the change in rewards/cost for ONLY ONE player

\
Potential Function $\implies$ Pure NE:
- Consider a $\vec{P}$ that minimizes the potential function
- if player $i$ deviates to playing $P_i'$, then by the definition of the potential function: $$c_i(P_i', \vec{P}_{-i}) - c_i(P_i,\vec{P}_{-i}) = \Phi(P_i', \vec{P}_{-i}) - \Phi(P_i, \vec{P}_{-i}) \geq 0$$
- the ineq exists because $\Phi(P_i, \vec{P}_{-i})$ is the lowest possible
- Hence player $i$'s cost cannot decrease by deviating
- Hence every pure strategy profile minimizing the potential function is a pure NE

\
Potential Function for Cost-sharing
- Recall: $E(\vec{P})$ = {edges taken in $\vec{P}$ by at least one player}
- Let $n_e(\vec{P})$ be the number of players taking $e$ in $\vec{P}$
- $$\Phi(\vec{P}) = \sum_{e \in E(\vec{P})}\sum_{k=1}^{n_e(\vec{P})}\frac{c_e}{k} = \sum_{e \in E(\vec{P})} c_e \cdot (1 + \frac12 + \frac13 + \dots + \frac1{n_e(\vec{P})})$$
- Note: the cost of edge $e$ to each player taking $e$ is $c_e/n_e({\vec{P}})$, but the potential fucntion includes all fractions: $c_e/1, c_e/2, \dots, c_e/n_e({\vec{P}})$

\
Now to show that this is actually a good Nash Eq (on the order of $\log n$)
- Social cost: $C(\vec{P}) = \sum_{e \in E(\vec{P})}c_e$
- Potential function: $\Phi(\vec{P}) = \sum_{e \in E(\vec{P})} c_e \cdot (1 + \frac12 + \frac13 + \dots + \frac{1}{n_e(\vec{P})})$
  - where $ 1 \leq 1 + \frac12 + \frac13 + \dots + \frac{1}{n_e(\vec{P})} \leq 1 + \frac12 + \frac13 + \dots + \frac{1}{n}$ because there can be a mximum of n players and the sum HAS to be 1 becasue fo the 1 in the middle expression of the ineq
- so $\forall \vec{P}: C(\vec{P}) \leq \Phi (\vec{P}) \leq C(\vec{P}) \cdot H_n = C(\vec{P}) \cdot O(\log n)$
- Let $\vec{P}_{NE}$ be the Nash Eq minimizing the potential fucntion $\Phi (\vec{P})$
- Let $\vec{P}_{OPT}$ be the social optimum minimizing the social cost $C(\vec{P})$
- Now, $C(\vec{P}_{NE}) \leq \Phi (\vec{P}_{NE}) \leq \Phi(\vec{P}_{OPT}) \leq C(\vec{P}_{OPT}) \cdot O(\log n)$

\
Every game with a potential function has a pure NE, but every game with a pure NE doesn't neceassrily have a potential function

## Lec 6

*See also: [Potential games, congestion games, and Braess's paradox](../concepts/potential-games.md), [Zero-sum games, maximin, and minimax](../concepts/zero-sum-games.md).*

__Congestion Games__:

- Generalize cost sharing games
- $n$ players, $m$ resources (e.g., edges)
- each player $i$ chooses a set of resources $P_i$ (e.g., $s_i \to t_i$ paths)
- when $n_j$ player use resource $j$, each of them gets a cost $f_j(n_j)$
- cost to a player is the sum of costs of resources used
- __Theorem__: Every congestion game is a potential game
- $$\Phi(\vec{P}) = \sum_{j \in E(\vec{P})} \sum^{n_j(\vec{P})}_{k=1}f_j(k)$$
- __Theorem__ every potential game is equivalent to a congestion game

\
__Braess's Paradox__ comes into play when the cost increases as the number of players using that resource increase. This leads to very unintuitive phenomenon. Watch the lecture on 5 Oct (first 15 minutes on what this phenomenon is and how it works and why it can be counterintuitive). Because the final NE can actually be worse than an original NE yet ppl will not want to play the original NE (go over the example shown in this lecture).

\
Best to go over this lecture's recording...\
__Zero-sum games__:

- Special case of games:
  - total reward to all players is constant in every outcome
    - the total reward/cost across all cells stays constant
  - without loss of generality, sum of rewards = 0
    - remember: rewards to each player can be additively shifted without changing the structure of the game
    

- reward for P2 = - reward for P1
  - only need to write a single entry in each cell (lets say reward of P1) which gives us a matrix $A$
  - one player wants to maximise the value (the row player in this case) while the other wants to minimize it (the col player in this case)
  - ||Rock|Paper|Scissor|
    |-|-|-|-|
    |__Rock__|0|-1|1|
    |__Paper__|1|0|-1|
    |__Scissor__|-1|1|0|
  - Reward to the row player when
    - the row player uses mixed strat $x_1 = (x_{1,1}, x_{1,2}, \dots)$ where $x_{1,i}$ is the probability that row player picks the $i$'th row
    - the col player uses mixed strat $x_2 = (x_{2,1}, x_{2,2}, \dots)$ where $x_{1,j}$ is the probability that col player picks the $j$'th row
    - $x_{1,i} \cdot x_{2,j}$ is the probabilty any particular cell is chosen under the mixed strats $x_1$ and $x_2$
    - Given by $$x_1^TAx_2 = \sum_{i,j} x_{1,i} \cdot x_{2,j} \cdot A_{i,j}$$
    - With prob $x_{1,i} \cdot x_{2,j}$, the row player chooses action $i$ and the column player chooses action $j$, giving the row player reward $A_{i,j}$
  - Reward to the column player is $-x_1^TAx_2$

- Maximin Strategy
  - Worst case thinking by the row player
    - If I choose mixed strat $x_1$, _in the worst case_ the column player might end up choosing $x_2$ that minimizes my reward
    - Let me choose $x_1$ the maximizes this "worst-case reward": $$V_1^* = \max_{x_1} \min_{x_2} x_1^TAx_2$$ where,
      - $V_1^*$ = maximin value of the row player
      - $x_1^*$ (maximizer) = maximin strategy of the row player
      - Row player guarantee: "By playing $x_1^*$, I guarantee myself reward at least $V_1^*$"
  - Different to a NE bcz
    - In this case P2 is doing the best thing possible given P1 plays $x_1^*$ (this minimizes P1s reward)
    - However this doesnt mean that $x_1^*$ is P1's best reponse. $x_1^*$ just maximizes the worst case guarantee

- Minimax Strategy
  - Similar worst case thinking by the col player
    - If I choose mixed strat $x_2$, _in the worst case_ the row player might end up choosing $x_1$ that minimizes my reward
    - Let me choose $x_2$ the maximizes this "worst-case reward": $$V_2^* = \min_{x_2} \max_{x_1} x_1^TAx_2$$ where,
      - $V_2^*$ = minimax value of the col player
      - $x_2^*$ (minimizer) = minimax strategy of the col player
      - Col player guarantee: "By playing $x_2^*$, I guarantee that the row player gets at most $V_2^*$"

- Maximin vs Minimax
  |Row|Column|
  |-|-|
  |If I play $x_1^*$, I get reward at least $V_1^ *$|If I play $x_2^*$, the row player gets reward at most $V_2^ *$|
  |$V_1^* = \max_{x_1} \min_{x_2} x_1^T A x_2$|$V_2^* = \min_{x_2} \max_{x_1} x_1^T A x_2$|
  |$\max_{x_1} = x_1^*$|$\min_{x_2} = x_2^*$|
  Claim: It is easy to see that $V_1^* \leq V_2^*$
  - Think of the strategy which is a NE $(x_1^*, x_2^*)$
  - Row player reward: $p = (x_1^*)^T A x_2^*$, where $p$ is just a placeholder value
  - now, $V_1^* \leq p$ bcz of maximin and $p \leq V_2^*$ because of minimax, so $V_1^* \leq V_2^*$
  - But when both players play their safe strategies (when they're in a NE), then $V_1^* = V_2^*$

  - calc maximin and minimax, and then cross them to get the set of all NE. For example, if the result of $\max_{x_1} (\min_{x_2} x_1^T A x_2) = \{a, b\}$ and the result of $\min_{x_2} (\max_{x_1} x_1^T A x_2) = \{d, e\}$, then the set of all NE will be $=\{(a,d),(a,e),(b,d),(b,e)\}$.

## Lec 7 - End of Game Theory

*See also: [Stackelberg (sequential) games](../concepts/stackelberg-games.md).*

Stackelberg Games - not heavily tested in midterm 1.

Sequential Move Games:

- focus on 2 players: "leader" and "follower"
- leader commits to a (possibly mixed) strategy $x_1$ which they cannot change later
- follower learns about $x_1$ and follower must believe that leader's commitmnet is credible
- follower chooses the best response $x_2$
  - can assume to be a pure strat without loss of generality
  - if multiple actions are best response, break ties in favor of the leader (because if it isnt doen this way, then the leader can just make small $\varepsilon$ perturbations in their mixed strategy and FORCE the follower to play the strategy that works in the favor of the leader)
- $x_2$ is the best response to $x_1$, but $x_1$ may not be the best response to $x_2$. howveer, $x_1$ can not be changed
- this actually gives the leader an advantage even tho it may sound different. its becasue if there is a NE $(x_1, x_2)$, then the leader can commit to the $x_1$ part and becasue this is a NE, then $x_2$ is the best response to $x_1$ and the follower will want to play $x_2$
  - think of the example shown in the picture below. as a table it is

    ||Left|Right|
    |-|-|-|
    |__Up__|(1,1)|(3,0)|
    |__Down__|(0,0)|(2,1)|
  The NE of this game is (Up, Left) giving the reward (1,1). However, if this were played sequentially and Player 1 was the leader, then they can choose to play Down because that will then force Player 2 to play Right and this will increase the reward for Player 1.\
  There is however a way for P1 to increase his reward. Its by using a mixed strat where he plays Down with a higher prob (lets say 0.51) then Up (prob = 0.49), because in that case it is still better for P2 to play Right and P1 could end up being lucky and picking Up gaining him a reward of 3 instead of just 2. The probs dont have to be 0.51 and 0.49. They could just be $0.5 + \varepsilon$ and $0.5 - \varepsilon$. If however, P1 plays Up and Down with probabilities 0.5 for each, then we assume that P2 will just play Right.
- This is different to a simultaneous move game because even if player 1 says that they WILL play $x_1$, player 2 has no way of believing that you will follow through.
  ![Extensive Form Representation](ExtensiveFormRepresentation.png)

\
Stackelberg vs Nash
- Commiting first is always better than playing a simultaneous-move game
  - If $(x_1^*, x_2^*)$ is a NE, P1 is always free to commit to $x_1^*$ which ensures that P2 will play a best response (which is $x_2^*$ bcz this is NE) and P1 will get the NE reward
  - P1 may be able to commit to a better strat than $x_1^*$
- An application IRL is in law enforcement where they commit to a mized patrolling strat and announce it publicly, bcz IDK. Bro never talked abt this in class :(. Nvm, he talks abt this later but I honestly don't understand it and its anyway out of syllabus so we chilling.

\
Stackelberg in Zero-Sum
- The minimax theorem: $$\max_{x_1} \min_{x_2} x_1^TAx_2 = \min_{x_2} \max_{x_1} x_1^TAx_2$$
- P1 goes first
  - P1 chooses maximin strat $x_1^*$ maximizing $\min_{x_2} (x_1^*)^TAx_2$
  - P2 responds with $\argmin_{x_2} (x_1^*)^TAx_2$
- P2 goes first
  - P2 chooses minimax strat $x_2^*$ minimizing $\max_{x_1} x_1^TAx_2^*$
  - P1 responds with $\argmax_{x_2} x_1^TAx_2^*$
- In plain english this just means that if I pick an action first, then the follower can pick an action which maximizes their reward, and because its a zero-sum game, that will minimize my reward.

For a worked example on Stackelberg games, watch the last ~13 mins of October 7th Lecture. Stackelberg problems can be computed iin polynomial time.

## Lec 8 - Start of Mechanism Design with money

*See also: [Mechanism design with money: setup and desiderata](../concepts/mechanism-design.md), [Single-item Vickrey auction](../concepts/vickrey-auction.md).*

Mechanism design says that their is an entity who is designing the game (could be us where we choose the reward values for each cell in a normal form game to achieve a certain outcome/desired behavior).

Desired Behavior? - mostly focus on incentivizing the agents/players to truthfully reveal their private information\
With money - can pay agents or ask agents for money depending on what the agents report

Whole purpose is to design a game such that when all players act rationally smthng nice is achieved.

__Mathematical Setup__:
- $A$ = finite set of outcomes
- Each agent $i$ has a private valuation $v_i: A \to \mathbb{R}$
  - Agent $i$ might report $\~v_i$ instead of the true $v_i$
- Mechanism consists of a pair of rules $(f,p)$
  - Input: reported valuations $\~v = (\~v_1, \dots, \~v_n)$
  - $f(\~v) \in A$ is the outcome implemented
  - $p(\~v) = (p_1, \dots, p_n)$ are the payments
    - $p_i(\~v)$ is the amount agent $i$ needs to pay
    - Each agent's payment depends on everyone's reports
- Utility to agent $i: u_i = v_i(f(\~v)) - p_i(\~v)$
- Goal is to design the mechanism $(f,p)$
  - $f$ is called the social choice function
  - $p$ is called the payment scheme

Agents don't necessarily know the other agents' actions/utilities.

__Desiderata__:
- We want the mechanism $(f,p)$ to satisfy some nice properties
  - Truthfullness/strategyproofness
    - for all agents $i$, all $v_i$ (true valuations), and all $\~v = (\~v_1, \dots, \~v_i, \dots, \~v_n)$ (valuations submitted to the centre), $$u_i(v_i, \~v_{-i}) \geq u_i(\~v_i, \~v_{-i})$$
    - "Every agent is at least as happy reporting the truth as telling any lie, irrespective of what other agents report"
    - almost same as telling the truth being a weakly dominated action
    - Whats different? - weak dominance required the action to be strictly better than at least one action taken by another player
  - Individual Rationality
    - For all agents $i$, their true valuation $v_i$, and others' reported valuations $\~v_i$, $$u_i(v_i, \~v_i) \geq 0$$
    - "No agent should regret participating if they tell the truth"
    - Assumes that the utility from not participating is 0
  - No payments to agents
    - For all agents $i$ and for all $\~v_i$, $$p_i(\~v) \geq 0$$
    - "Agents pay the centre. Not the other way around"
    - Common for auctions but we may wanna reverse for other settings
  - Welfare Maximization
    - $f(\~v)$ must be in $\argmax_a \sum_i \~v_i(a)$
    - IMportant when making the users happy matters more than the immediate short-term revenue
    - Or think of the auctioner as "agent $n$ + 1" with utility equal to the totaly payment recd $\sum_i p_i(\~v)$, and look at total utility $$\Big(\sum_i v_i(f(\~v)) - p_i(\~v)\Big) + \Big(\sum_i p_i (\~v)\Big) = \sum_i v_i (f(\~v))$$
    - Basically choosing an $f$ such that the total value for all players is maximized (kind of like the social optimum for the __reported values__)

\
__Single-item Vickrey Auction__:
- Simplifying Notation: $v_i$ = value of agent $i$ for the item
- $f(\~v)$: give the item to agent $i^* \in \argmax_i \~v_i$
- $p(\~v): p_{i^*} = \max_{j \neq i^*} \~v_j$, other agents pay nthng
>- This is basically that the person who reports the highest value will get the item and pay the second highest value bid. For example if there are three ppl and they say (100, 90, 10), the item will go the player 1 but he will pay 90. If the bids were instead (100, 90, 100), then the item will go to either Player 1 or 3, and the one who gets it will still pay 100 because thats the highest value once the bid ofthe person getting the item is removed.
- Theorem: Single-item Vickrey Auction is strategyproof (strategyproofness is that reporting the true valuation is atleast as good (maybe even better) than lying, irrespective of what other ppl report)
- Proof:
  - fix $i$ and $v_i$ (true value of $i$). Fix $\~v_{-i}$ (reported value of all other players)
  - fixing $\~v_{-i}$ also fixes $b = \max_{j \neq i} \~v_j$
  - Case 1: $v_i < b$
    - True report: $i$ loses (since $v_i < b$), so $u = 0$. $i$ does not get the item and pays nothing.
    - Lie:
      - For any $\tilde{v}_i < b$: $i$ still loses, so $u = 0$.
      - For any $\tilde{v}_i > b$: $i$ becomes the highest bidder and wins, and pays $b$ (the highest competing bid, now the second-highest bid overall). Then $u = v_i - b < 0$.
      - For $\tilde{v}_i = b$: there is a tie. If $i$ wins, $u = v_i - b < 0$. If $i$ loses, $u = 0$.
    - Every lie gives $u \leq 0$, which is the truthful utility. So truth is at least as good.
  - Case 2: $v_i = b$
    - True report: $i$ ties with the highest competing bid.
      - If $i$ gets the item: $u = v_i - b = 0$.
      - If $i$ doesn't get the item: $u = 0$, and $i$ pays nothing.
    - Lie:
      - For any $\tilde{v}_i < b$: $i$ loses, so $u = 0$.
      - For any $\tilde{v}_i > b$: $i$ wins and pays $b$. Then $u = v_i - b = 0$.
    - In every outcome $u = 0$, so no lie does better than the truth. $i$ might as well tell the truth.
  - Case 3: $v_i > b$
    - True report: $i$ wins outright (since $v_i > b$) and pays $b$. Then $u = v_i - b > 0$.
    - Lie:
      - For any $\tilde{v}_i < b$: $i$ loses, so $u = 0 < v_i - b$. This is strictly worse.
      - For any $\tilde{v}_i > b$: $i$ still wins and still pays $b$. Then $u = v_i - b$, the same as the truth.
      - For $\tilde{v}_i = b$: there is a tie. If $i$ wins, $u = v_i - b$. If $i$ loses, $u = 0$. Either way, this is no better than the truth.
    - Every lie gives $u \leq v_i - b$, so truth is at least as good.
  - In all three cases, and for every choice of $\tilde{v}_{-i}$, reporting $v_i$ gives $i$ at least as much utility as any $\tilde{v}_i$. So truthful bidding is a (weakly) dominant strategy, and the Vickrey auction is strategyproof.

Example:\
![](VickreyAuctionEx.png)
- Attempt 1 isnt strategy proof because the highest bidder may wanna misreport a value between the second highest bidder adn the third highest bidder so they will then have to pay less.
  - Ex: Reported vals (70, 60, 50, 40). The winners are 70 -> will pay 60 and 60 -> will pay 50. However, the 70 guy can misreport between 50 and 60 and then he will still be a winner and only have to pay 50, so he has incentive to misreport. Not strategy proof.
- Attempt 2 is strategy proof.
  - Same values, (70, 60, 50, 40). Winners are still 70 -> paying 50 and 60 -> paying 50. Now the 70 guy will not want to misreport because even if he does, he's not going to get a higher utility

## Lec 9

*See also: [Vickrey-Clarke-Groves (VCG) auction](../concepts/vcg-auction.md).*

__VCG Auction__:
- General Setup:
  - $A$ = set of outcomes
  - $v_i$ = valuation of agent $i$
  - $\~v_i$ = what agent $i$ reports
  - $f$ chooses the outcome
  - $p$ decides payments
- Vickrey-Clarke-Groves Auction
  - $f(\~v) = a^* \in \argmax_{a \in A} \sum_i \~v_i(a)$ -> maximize welfare
  - $p_i(\~v) = [\max_a \sum_{j \neq i} \~v_j(a)] - [\sum_{j \neq i} \~v_j(a^*)]$ -> $i$'s payment = welfare that others lost due to presence of $i$
  - second term is the welfare for everyone other than player $i$ in the chosen outcome $a^*$
  - first term is the maximum welfare value that everyone other than $i$ could get under ANY outcome $a \in A$
  - Simple Example\
  ![](VCGSimpleExample.png)
    - Q1: XBox to A4 and PS4 to A3
    - Q2:
      - A1 and A2 should be charge 0. So "deleting" either does not change the outcome/payments for others\
      - Payment charged to A3 = 11 - 7 = 4
        - Max welfare to others if A3 is absent = 7 + 4 = 11 (XBox to A4 and PS4 to A1)
        - Welfare to others if A3 is present = 7
      - Payment charged to A4 = 12 - 6 = 6
        - Max welfare to others if A4 is absent = 8 + 4 = 12 (XBox to A3 and PS4 to A1)
        - Welfare to others if A4 is present = 6
    - Final Outcomes
      - A3 gets PS4, A4 gets XBox
      - Payments: A3 pays 4, A4 pays 6
      - Net Utils: A3: 6 - 4 = 2, A4: 7 - 6 = 1
- Properties of VCG Auction
  - Strategyproofness
    - Agents other than $i$ report $\~v_{-i}$
    - Agent $i$ reports $\~v_i \implies$ outcome chosen is $f(\~v) = a$
    - Utility to agent $i$ = $v_i(a) - (\blacksquare - \sum_{j \neq i}\~v_j(a))$, where $\blacksquare$ is a term that $i$ cannot affect
    - Agent $i$ wants $a$ to maximize $v_i(a) + \sum_{j \neq i}\~v(a)$
    - $f$ chooses $a$ to maximize $\~v_i(a) + \sum_{j \neq i}\~v(a)$
    - Hence agent $i$ is best off reporting $\~v_i = v_i$
  - Individual Rationality
    - $a^* \in \argmax_{a \in A} v_i(a) + \sum_{j \neq i} \~v_j(a)$
    - $\~a \in \argmax_{a \in A} \sum_{j \neq i} \~v_j(a)$
    - $$u_i(v_i, \~v_{-i}) = v_i(a^*) - \Big(\sum_{j \neq i} \~v_j(\~a) - \sum_{j \neq i} \~v_j(a^*) \Big) = \Big[v_i(a^*) + \sum_{j \neq i} \~v_j(a^*)\Big] - \Big[\sum_{j \neq i} \~v_j(\~a)\Big]$$
      = Max welfare to all agents - max welfare to others when $i$ is absent $\geq 0$
    - This is because $\sum_j \~v_j(a^*) \geq \sum_j \~v_j(\~a) \geq \sum_{j \neq i} \~v_j(\~a)$
  - No Payments to agents
    - Suppose the agents report $\~v$
    - $a^* \in \argmax_{a \in A} \sum_j \~v_j(a)$
    - $\~a \in \argmax_{a \in A} \sum_{j \neq i} \~v_j(a)$
    - $p_i(\~v) = \sum_{j \neq i} \~v_j(\~a) - \sum_{j \neq i} \~v_j(a^*)$ = Max welfare to others when $i$ is absent - welfare to others when $i$ is present $\geq 0$, because $\sum_{j \neq i} \~v_j(\~a)$ is the best outcome when $i$ is absent, and $\sum_{j \neq i} \~v_j(a^*)$ is just some outcome when $i$ is absent, so the best one must be at least as good as any one outcome
  - Welfare maximization
    - By definition, since $f$ choosesthe outcome maximizing the sum of reported values
  - For example, watch Oct19 lecture from about 35 minutes

## Lec 10

*See also: [Sponsored search auctions: VCG and GSP](../concepts/sponsored-search-auctions.md), [Bayes-Nash equilibrium and incomplete information](../concepts/bayes-nash-equilibrium.md).*

Sponsored Search Auctions:
- Search engine recieves a query
- There are $k$ advertisement slots
  - Clickthrough rates: $c_1 \geq c_2 \geq \dots \geq c_k \geq c_{k+1} = 0$ {The equality is such for convenience. there are ONLY $k$ slots available tho}
- There are $n$ advertisers(bidders)
  - bidder $i$ derives value $v_i$ per click
  - total value to bidder $i$ for slot $j = v_i \cdot c_j$
  - bidder $i$ submits a bid $b_i$, with $b_i = v_i$ being the truthful bid. not necessary that the reported $b_i = v_i$. this equality only shows that if the game is being truthful, then $b_i = v_i$ 
  - without loss of generality, sort bidders so that $b_1 \geq b_2 \geq \dots \geq b_n \geq b_{n+1} = 0$ {again, the final equality is such for convenience}. $b_1$ is the highest bidder

\
Sponsored Search VCG:
- Outcome
  - Maximize reported welfare
  - Bidder $j$ gets slot $j$ for $1 \leq j \leq k$, other bidders get nthng
- Payments
  - Payment charged to bidder $j =$ increase in reported welfare of others if $j$ abstains
    - if $j$ abstains, bidders $j+1$ through $k+1$ would be upgraded by one slot
  - So
    - Payment of bidder $j = \sum^{k+1}_{i = j+1}b_i \cdot(c_{i-1}-c_i)$
    - Payment of bidder $j$ per click = $\sum^{k+1}_{i = j+1}b_i \cdot \frac{(c_{i-1}-c_i)}{c_j}$
- What if all clickthrough rates $c_1 = c_2 = \dots = c_k > c_{k+1} = 0$?
  - Payment of bidder $j$ per click = $\sum^{k+1}_{i=j+1}b_i\cdot\frac{c_{i-1} - c_i}{c_j} = b_{k+1}$
  - Bidders 1 thorugh $k$ pay the value of bidder $k+1$
    - This is the VCG for $k$ identical items

\
Sponsored Search GSP (Generalized Second Price Auction):
- GSP:
  - For $1 \leq j \leq k$, bidder $j$ gets the slot $j$ and pays the bid of bidder $j+1$ per click
  - Other bidders get nthng and pay nthng
- Natural extension of the "second price" idea
  - not strategy proof
  - truth telling is not a NE

\
Bayes-Nash Incentive Compatibility:
- Bayesian Framework
  - Useful for providing weaker incentive gurantees than strategyproofness
  - "Strategyproofness" - best for me to tell the truth, regardless of what other players are doing
  - "Weaker guarantee" - I dont *exactly* know what others are doing, but I have sm idea. IN expectation, its best for me to tell the truth.
    - It is useful in an incomplete information setting
    - This is the framework:
      - Each agent $i$'s valuation $v_i$ is sampled from distribution $D_i$
        - $v_i$'s are independent of each other
        - $T_i$ = valuation spaceof agent $i (support(D_i) \subseteq T_i)$
        - $A_i$ = bid space of agent $i$
        - Agent $i$'s strategy $s_i:T_i \rightarrow A_i$ converts her valuation to her bid
          - Essentially, $s_i(v_i) = b_i$
      - All agents know all $D_i$'s and all $s_i$'s, but only their own $v_i$
        - Agent $i$ reasons about agent $j$'s bid in expectation over $v_j$ drawn from $D_j$ and then $s_j$ applied to it
      - Only consider pure strategies. Still, there will be lot of probabilities involved.
    - Bayes NE
      - Given a strategy profile $\vec{s} = (s_1, \dots, s_n)$
        - Expected utility to agent $i$ is $$E_{\{v_j \sim D_j\}_{j \neq 1}}[u_i(s_1(v_1), \dots, s_n(v_n))]$$ where utility $u_i$ is "value derived - payment charge" under the outcome implemented when each agent $j$ bids $s_j(v_j)$
      - $\vec{s}$ is a Bayes-NE (BNE) if $s_i$ is the best strat for agent $i$ given $\vec{s}_{-i}$
        - "IDK what others' values are. But ik they are rational players, so i can reason about what strategies they might use"

    - Comparison btwn BNE and NE:
      - NE: _Given_ their strats and values, I'm doing the best I can
      - BNE: _Given_ their strats and _in expectation over_ the values, I'm doing the best I can
      - Dominant strat eq: (each player plays their dominant action) _Regardless of_ their strats and values, I'm doing the ebst I can

> Important note: $\Pr(x < X) = X$ and $\Pr(x \leq X) = X$

$$\mathbb{E}[u_i] = \Pr(\text{win})\cdot\mathbb{E}[u_i\mid\text{win}] + \Pr(\text{lose})\cdot\mathbb{E}[u_i\mid\text{lose}]$$
In an auction, $u_i=0$ on losing, so this collapses to $\mathbb{E}[u_i]=\Pr(\text{win})\cdot\big(\mathbb{E}[\text{value}\mid\text{win}]-\mathbb{E}[\text{payment}\mid\text{win}]\big)$ — exactly the part (e) formula. Any BNE expected-utility derivation in a 2-player auction will have this shape.

<!-- smkb:ingested-through -->
