---
type: Notes
---

# Notes

## Week 1

### Readings

**Predictor** is a function that maps inputs to an output.\
**Training data** are the labelled input-output pairs which is used to train a model.

There are two kinds of supervised learning tasks:

- Regression - if the output to be predicted is a cts number. Eg: house prices
- Classification - if the output can be predicted as a finite discrete category. Eg: sorting emails into spam/no spam
- Or neither when the task is more complex such as writing a caption for an image (which is a string of characters)

The notation $\mathbf{x} \in \mathbb{R}^D$ denotes an **input vector** where each $x_i \in \mathbb{R}, i = 1, /dots, D$ denotes an **inpute feature** and $D$ is the number of features.
$$\mathbf{x} = \begin{bmatrix}x_1 \\ x_2 \\ \vdots \\ x_D\end{bmatrix} \in \mathbb{R}^D$$
The $i^{th}$ input vector in a data set is denoted $\mathbf{x}^{(i)}$\
So $\mathbf{x}_1^{(2)}$ denotes the first feature of the second input vector\
This geometric perspective, representing data as points in $\mathbb{R}^D$ space illustrates the idea that ML describes geometric processes. BY thinking of data points geometrically,w e can use concepts like distance, regions and boundaries to understand how models work.

\
**Target output** is $t$ and predicted output is $y$. Follow the same notations as the training data set for superscripts and subscripts.

A **hypothesis**, **predictor** (or sometimes **model**) $f$ is a specific mapping from an input $x$ to an output prediction $y$. In a regression problem, a predictor is also called a *regressor*. In a classification problem, a predictor is also called a *classifier*. Sometimes, however, model may refer to a model family which are a class of hypotheses with the same structure (e.g., linear, decision trees, neural networks).

**Learning** is the process of choosing a hypothesis $f$ using the training data $D$. Learning is done using a learning algorithm $A$.

**Inference** is the process of using a hypothesis $f$ to make predictions. We obtain a prediction for an input $x$ by using the model $f$ to compute $y = f(x)$

The **decision boundary** is a subset of the data space that separates the different classes. In other words, it is the set of points $x$ in the input space where changing the point by a tiny bit would change its corresponding predicted output.

For a classification task, one way to measure how well a predictor performs on a data set is by computing its **accuracy rate**: the rate at which the predictor produces the correct prediction.
$$\text{accuracy} = \frac{\text{num correct predictions}}{\text{num total predications}} = \frac{\sum^N_{i=1}\mathbb{I}[t^{(i)} = y^{(i)}]}{N}$$
where $\mathbb{I}[e]$ evaluates to 1 if the equation $e$ holds true, otherwise 0. And the error rate is `1 - accuracy`.\
Accuracy is measured across a specific data set.

Accuracy is defined only for classifiers because accuracy relies on exact equality. In regression, $t,y \in \mathbb{R}$ and equality almost never holds up.

In situations where there is a large amount of labeled data, a common approach is to split the data set into three portions: a **training set** consisting of 60-80% of the labelled data, a **validation set** consisting of 10-20% of the labelled data, and a **test set** consisting of 10-20% of the labelled data.

The training set is used by the learning algorithm to select a hypothesis. The other two held-out sets are used for two other reasons: evaluate and choose between different models (using the validation set) and to estimate how well a model will perform on new data (using the test set).\
When the validation set is used to choose between models from the same family, it is often because of hyperparameters - values that impact the model but are held fixed during training.

![Supervised Learning Flow](Supervised_Learning_Flow.png)

Supervised learning models make the underlying assumption that the labelled data points are independent, identically distributed: that each data point $x$ can be thought of as being sampled from the same underlying data sampling distribution $p_x$ and that data points are not co related with one another.

**Feature Engineering** is a term used to describe the process of designing and testing features to use for a machine learning task. The choice of features determines the geometric structure of the data space, and different feature representations can make patterns easier or harder to discover.

**Data augmentation** strategies are commonly used in machine learning: e.g., perturbing/changing the training data by a little bit to create new training data; for example in the MNIST example, we can shift an image 1 pixel to the left/right/up/down, rotate the image by a small angle, or add random noise to the images to change the pixel intensities by a little bit

1-Nearest neighbor algorithm says that for a new data point $x$ for which we want to make a prediction, we find the closest point in the training set and copy its label.

Distance Measures used:

- **Euclidean** - reasonable default choice
$$||\mathbf{x}^{(a)} - \mathbf{x}^{(b)}||_2 = \sqrt{\sum^d_{j=1}(x_j^{(a)} - x_j^{(b)})^2}$$
- **Cosine Similarity** - measures angle between two vectors. Particularly useful when the magnitude of vectors is less important than their direction, such as in text classification
$$\cos{(\mathbf{x}^{(a)},\mathbf{x}^{(b)}) = \frac{\mathbf{x}^{(a)} \cdot \mathbf{x}^{(b)}}{||\mathbf{x}^{(a)}||_2 ||\mathbf{x}^{(b)}||_2}}$$

$k$-Nearest Nodes uses the same idea as above with the slight difference that it uses $k$ number of data points closest to the input. (If using 3NN model then the model will look for the 3 nodes closest to the node we're trynna evaluate)

If $k$ is too small, the model's decision boundary appears noisy. Can achieve 100% training accuracy but is expected to perform poorly on new data. The patterns that are captured are not all real.

**Overfitting**: when a model captures not only the true generizable patterns, but also random noise. Model performs well on training set but fails to generalize to new, unseen data.\
**Underfitting**: when a model is too simple to capture the underlying generalizable patterns that exist. Performs poorly on the training set and also on new, unseen data because it fails to represent the important structure in data.

The optimal choice of $k$ depends on the number of data points $n$. Theory prescribes us the choose $k < \sqrt{n}$. However, in practice, ML practitioners choose $k$ by evaluating which value performs best on the validation set.

The $k$-nearest neighbors classifier is particularly sensitive to ranges of different features. Often the units we use are arbitrary. If we take the leaf example and change the unit we measure the width in (from cm to mm) then the decision boundary looks wildly different. Thus, if one feature has a much larger scale than another, it will dominate the distance calc.$k$-NN is not suitable for high-dimensional data.\
One approach that works reasonably well is to standardize (or normalize) the data so that each dimension has zero mean and 1 variance. This method assumes that each feature is roughly equally “important”, and should be weighted similarly in the distance measurement.
To standardize the data set, we do the following:

- Compute the mean $\mu_j$ and standard deviation $\sigma_j$ for each feature $j$ using the training set
- Create new features: $\~x_j = \frac{x_j-\mu_j}{\sigma_j}$, which are then used for building the $k$-NN model.

$\mu_j \space \& \space x_j$ must be calculated from the trianing data only.

Although the $k$-nearest neighbour algorithm visualization looks quite nice, it is important to note that in realistic, high-dimensional settings, our intuition about distances do not hold. Like many models, the $k$-nearest neighbours algorithm suffers from a fundamental problem in high-dimensional spaces, known as the curse of dimensionality.\
The problem is that in high dimensions, most points are far apart from each other. Intuitively, because there are more dimensions in which two points could be different, points tend to just be further away.

Chebyshev distance = $||\mathbf{x}^{(a)} - \mathbf{x}^{(b)}||_\infty = \max_{j\in{(1,\dots,d)}}|x_j^{(a)} - x_j^{(b)}|$

![HyperCubeDist](HyperCubeDist.png)
As seen in the above picture, most points are far apart in higher dimensions.

### Class Slides

|Supervised Learning|Reinforcement Learning|Unsupervised Learning|
|---|---|---|
|data with ground truth labels|receives reward signal|data without ground truth labels|
|predict labels given input|tries to maximize reward signal|find pattern in data|

Supervised Learning: Learn a function that maps an input to an output based on given input-output pairs

Parameter:

- setting or configuration learned by the model during training (from the data)
- fitted to optimize some objective

Hyperparameter:

- a setting or configuration external to the model
- chosen before training
- governs how the model is learned
- strongly influences model behaviour and performance

Effects of choosing $k$ for $k$-NN models

|Too small|Too large|
|---|---|
|complex decision boundary|smooth decision boundary|
|captures fine grained detail|misses local structure|
|sensitive to noise|stable predictions|
|may overfit|may underfit|

Manhattan Distance: for two points $\mathbf{x} =  \begin{bmatrix}x_1 \\ x_2 \end{bmatrix}$ and $\mathbf{y} =  \begin{bmatrix}y_1 \\ y_2 \end{bmatrix}$ in $\mathbb{R}^2$, $d_\text{Manhattan}(\mathbf{x}, \mathbf{y}) = |x_1 - y_1| + |x_2 - y_2|$
__ask sm1 how Manhattan and cosine distance voronois work.__


## Week 2

### Readings

Each non-leaf node of a decision tree tests a condition on one feature and each leaf node specifies a prediction.

![DecisionBoundaryDecisionTree](DecisionBoundaryDecisionTree.png)\
The decision boundary looks such because the tree boundaries are all axis aligned becuase each spil tests a threshold on a single feature at a time.

A decision tree is constructed through a recursive splitting procedure, where we start with all training points at the root and at each step we choose a feature adn a threshold and split the current points into two subsets and so on. The key question is which feature adn threshold we should split on at each step because an early change in split can totally change the look of the tree as shown below
![DiffSplitOrder](DiffSplitOrder.png)\
Can treat this as a global optimization problem. The **hypothesis space** is the set of all trees we can build from the training data, and the **loss** function is the training error. Can try to minimize the loss by making a big tree which leads to poor generalization (it classifies every training example correctly but breaks when sees unseen data) and searching overall possible trees is computationally intractable.

The better way is to decompose the problem of learning to a sequence of smaller problems. Each sub-problem is a local optimization problem: choose the best split for the data that reached the current node. This is a **greedy** approach because it doesnt care about the future splits. This however doesn't mean that a sequence of locally optimal splits produces the globally optimal tree.

To compute training error for a split we convert each split to a tree with a single split. We adopt the **majority vote rule** where each region predicts the most common class among the training points it contains
![Majority Rules](MajorityRules.png)\
Tree A misclassifies 1 of the 7 training points giving an error of 1/7. Tree B misclassifies 2 of the 7 training points giving an error of 2/7.
Similalry the training error for C is 3/7.\
Since Tree A has the lowest training error, the training error loss function identifies Tree A's split as the best choice.

However there is a major oversight to this where when two trees have the exact same training error. Then the loss function thinks that both trees are equally as good even when that might not be the case.\
![Same Training Error](SameTrainingError.png)\
ML practitioners prefer split #1 for two reasons:

- left side of split #1 is class pure (its all oak and no maple), thus we can confidentaly say that if $\text{width} < 8$ then it is an oak leaf. Split #1 is better at reducing uncertainty about the class labels
- we will eventually want to make additional splits down the tree. a split that doesnt neceassarily decrease error but does decrease uncertainty will still be preferred.

In the context of ML and information theory, entropy measures the uncertainty inherent in a probability distribution over possible outcomes.

> The **entropy** of a discrete random variable $X$ with a p.m.f. $p(x)$ is defined as $$H(X) = -\mathbb{E}_{X \sim p}[\log_2p(X)] = - \sum_{x \in X}p(x)\log_2p(x)$$\
Entropy is measured in bits

It represents how much information, on average, we gain by observing a random draw from the distribution. If the outcome is completely predictable (one outcome has probability 1), we gain no information by observing it, so the entropy is zero. If the outcome is completely unpredictable (uniform distribution), we gain a larger amount of information by observing it, so the entropy is larger.\
Entropy is also a lower bound on the number of bits needed to encode and store a sequence of outcomes of a random variable. If the outcome of a random variable is predictable, then we can find compression schemes to encode and store a sequence of outcomes with a small number of bits. For example, if a coin has only $p = \frac{1}{100}$ chance of coming up heads, then we can store a sequence of outcomes by storing just the indices of coin flips that came up heads, which requires much less storage than storing all outcomes explicitly.

> The **joint entropy** of discrete random variables $X$ and $Y$ with joint p.m.f. $p(x,y)$ is: $$H(X,Y) = - \mathbb{E}_{X,Y \sim p(x,y)}[\log_2p(x,y)] = - \sum_{x \in X} \sum_{y \in Y}p(x,y)\log_2p(x,y)$$
**Expected conditional entropy** of $Y$ given $X$ is: $$H(Y|X) = \mathbb{E}_{x \sim p(x)}[H(Y|X=x)]\\=\sum_{x \in X}p(x)H(Y|X=x)\\=-\sum_{x \in X}\sum_{y \in Y}p(x,y)\log_2p(y|x)$$

Properties of entropy:

- always non-negative $(\geq 0)$
- The Chain Rule: states that joint entropy can be decomposed as the entropy of one variable plus the conditional entropy of the other given the first
$$H(X,Y) = H(X|Y) + H(Y) = H(Y|X) + H(X)$$
- Independence: if random variables $X$ and $Y$ are independent, then $X$ provides no info abt $Y$ so $H(Y|X) = H(Y)$. Then chain rule then implies $H(X,Y) = H(X) + H(Y)$
- Information never increases uncertainty: conditional entropy is always less than or equal to the unconditional entropy: $H(Y|X) \leq H(Y)$. observing $X$ can only reduce or leave unchanged our uncertainty about $Y$.
- Perfect information: if $X$ completely determines $Y$ then $H(Y|X)=0$. Knowing $X$ makes $Y$ certain (there is no uncertainty about $Y$ so no entropy)

Information gain (aka mutual information) quantifies how much observing one random variable reduces our uncertainty about another and is defined as $$IG(Y|X) = H(Y) - H(Y|X)$$
- IG is always non-negative: since $H(Y|X) \leq H(Y)$, we have $IG(Y|X) \geq 0$
- If $X$ and $Y$ are independent, $IG(Y|X) = 0$ since observing $X$ tells us nothing about $Y$
- If $X$ completely determines $Y$, $IG(Y|X) = H(Y)$ because observing $X$ removes all uncertainty about $Y$
- Information gain is symmetric: $IG(Y|X) = IG(X|Y)$

$IG(Y|X)$ is used to determine how good a certain split is when learning a decision tree model. We should select the split that maximizes information gain.

Finding the split that maximizes information gain is a greedy strategy and greedy strats do not guarantee finding the optimal tree overall. It is however the most practical one in real world scenarios.

$k$-NN are faster to trian since we only need to store the data points. However making predicitons with them requires computing distances to all the known data points which can be extremely slow in real life scenarios. In contrast, decision trees require significant computation when learning but are much much faster in making predicions.

**Training time complexiy** and **prediciton time complexity**. they are essentially what the name suggests.

**Gini impurity** is computationally simpler (does not use logs) and produces trees similar to information gain, and is actually the default choice in decision tree algorithms.

IG is not suitable when the target variable is continuous and not discrete

> A model class $\mathcal{A}$ is a universal function approximator if, for any cts target function $f$ and for any desired level of approximation error $\epsilon > 0$ there exists sm hypothesis $h \in \mathcal{A}$ such that $|h(x) - f(x)| < \epsilon$ for all $x$ in the domain

However, an optimal tree wont be the most useful because it will learn teh training set and fail to generalize to real data. Hence our goal is not to find the absolute optimal tree, but to find a useful tree.

For a feature with $k$ categories, there are $2^{k-1} - 1$ ways to partition them into two groups. For continuous features, consider  split pointss between consecutive unique values, usualy the midpoint between consecutive unique values.

**Occams Razor** suggests finding the simplest hypothesis that fits the observations. THe simplest tree that explains the data well is often the best.\
An important consideration when picking a stopping criteria is that we have exponentially less data at lower levels of the tree. That's why we use hyperparameters to control when to stop splititng data.

- *Maximum depth* limits how many levels a tree can have
- *Minimum smaples per node* requires that each node contian at least a certain number of training examples
- *Minimum information gain* requires that a split must provuide at least a certain amount of information gain
- *Minimum samples per leaf* ensures that each leaf has enough examples to make a reliable prediction

### Class Slides

We can use a decision tree for classification and regression tasks

|Classification Tree|Regression Tree|
|---|---|
|At each leaf node, the prediction is the most common target value among all data points|At each leaf node, the prediction is the mean target value among all data points|

|High Entropy|Low Entropy|
|---|---|
|a uniform like distribution|concentrated on a few outcomes|
|flat histogram|histogram concentrated/skewed|
|sampled values are less predictable|sampled values are more predictable|

## Week 3

### Readings

We don't consider all hypotheses/mappings. INstead we restrict to a model family that we ARE willing to consider. **No free lunch theorem** states that there is no universally best algorithm that works optimally across all problems. Effectiveness of any learning algo depends entirely on how well its assumptions align with the problem at hand. This is where **inductive bias** (the assumptions it makes about the world) comes in. Not only helpful, but essential to make the right assumptions.

We restrict the mapping function $f$ for linear models to have the form below
$$y = f(\mathbf{x}) = w_1x_1^{(i)} + w_2x_2^{(i)} + \dots + w_Dx_D^{(i)} + b = \sum^D_{j=1}w_jx_j^{(i)} + b$$

. where

- $y$ is the prediction output generated by our model
- **weight vector** $\mathbf{w} = [w_1 \quad w_2 \quad \dots \quad w_D]^\top$ controls how much each input feature contributes to the prediction
- the **bias** $b$ is an offset term that shifts the prediction. essential as it allows for a flexible model
- $\mathbf{w}$ and $b$ are the parameters of the model, which we will learn from data

$$\mathbf{x} = \begin{bmatrix} x_1 \\ x_2 \\ \vdots \\ x_D \end{bmatrix} \text{, } \mathbf{w} = \begin{bmatrix} w_1 \\ w_2 \\ \vdots \\ w_D \end{bmatrix}$$
having these vectors allows us to rewrite the linear model using got product as shwon below $$y = f(\mathbf{x}) = \mathbf{w}^\top\mathbf{x} + b = [w_1 \quad w_2 \quad \dots \quad w_D] \begin{bmatrix} x_1 \\ x_2 \\ \vdots \\ x_D \end{bmatrix} + b$$
$$= \mathbf{x}^\top\mathbf{w} + b = [x_1 \quad x_2 \quad \dots \quad x_D] \begin{bmatrix} w_1 \\ w_2 \\ \vdots \\ w_D \end{bmatrix} + b$$

Let's introduce dummy features $x_0 = 1$ and $w_0 = b$ because then we can add our bias and the corresponding dummy feature into our weight and features vectors respectively

$$y = \mathbf{w}^\top\mathbf{x} + b \cdot 1 = w_0 \cdot x_0 + \mathbf{w}^\top\mathbf{x} = [w_0 \quad w_1 \quad \dots \quad w_D] \begin{bmatrix} x_0 \\ x_1 \\ \vdots \\ x_D \end{bmatrix} = \mathbf{w'}^\top\mathbf{x'}$$
We drop the `'` symbol by convention so that $y = \mathbf{w}^\top\mathbf{x}$ and its undeerstood that $\mathbf{w}$ and $\mathbf{x}$ contain the dummy features.

the **loss function** measures the discrepancy between a model's prediction and the ground-truth target value for an example.\
For regression we typically use the *squared error loss*
$$\mathcal{L}(y, t) = \frac{1}{2}(y - t) ^2$$
and the difference $y-t$ is called the residual adn we want to minimize it for each example. We have the 1/2 factor to simplify derivative calculations since the pwoer of 2 cancels oput with the 1/2.

Sqaured error has advantages over alternatives such as **absolute error**. With the latter, many diff prediction can lead to the same error as long as there are an equal number of points below and above teh line. Squared error howveer penalizes large deviations heavily and discourages it.

**Cost function** is the average loss across all training data points
$$\mathcal{E}(\mathbf{w}) = \frac1N \sum^N_{i=1}\mathcal{L}(y^{(i)}, t^{(i)})$$

If we plug in the squared error loss into the cost function, we will get the **mean squared error (MSE)** cost function
$$\mathcal{E}(\mathbf{w}) = \frac{1}{2N}\sum^N_{i=1}(\mathbf{w}^\top\mathbf{x^{(i)}} - t ^{(i)})^2$$
This can be vectorized in a few ways:

- *Inner product of the residuals*: $$\mathcal{E}(\mathbf{w}) = \frac{1}{2N}\sum^N_{i=1}(\mathbf{w}^\top\mathbf{x^{(i)}} - t ^{(i)})^2 = \frac{1}{2N} (\mathbf{y}-\mathbf{t})^\top(\mathbf{y}-\mathbf{t})$$
- *Product of the data matrix and weight vector*: $$\mathcal{E}(\mathbf{w}) = \frac{1}{2N}(\mathbf{X}\mathbf{w}-\mathbf{t})^\top(\mathbf{X}\mathbf{w}-\mathbf{t})$$
- *$L^2$ norm notation*: $$\mathcal{E}(\mathbf{w}) = \frac{1}{2N}\sum^N_{i=1}(y^{(i)} - t ^{(i)})^2 = \frac{1}{2N}||\mathbf{Xw -t}||^2_2$$, where the superscript 2 shows exponentiation and the $|| \space ||_2$ denotes teh $L^2$ norm, which is also called the Euclidean norm.
$$||\mathbf{v}||_2 = \sqrt{v^2_1 + v^2_2 + \dots + v^2_n} = \sqrt{\sum^n_{i=1}v^2_i}$$

We want to find parameters $\mathbf{w}$ that minimize $\mathcal{E}(\mathbf{w})$ so that $\mathbf{w^*} = \text{argmin}_\mathbf{w}\mathcal{E}(\mathbf{w})$. There are two approaches: **direct solution** and **gradient descent**. We can do this by

- computing the gradient using partial derivatives
- set the gradient to zero
- solve the resulting system of eqns

Check here for the math behind how to do it: 
https://www.teach.cs.toronto.edu/~csc311notes/linear_regression/lg.html#deriving-gradient-for-the-cost \
Formula: $$\nabla_\mathbf{w}\mathcal{E}(\mathbf{w} = \frac1N\sum^N_{i=1}\nabla_\mathbf{w}\mathcal{L}^{(i)}(\mathbf{w}) = \frac1N\sum^N_{i=1}(\mathbf{w^\top x}^{(i)} - t^{(i)})\mathbf{x}^{(i)} = \frac1N\mathbf{X^\top (Xw-t)}$$

The direct close-form approach works well in simple linear regression because:

- a solution is guaranteed to exist
- optimal weights are unique because the squared loss objective is convex with a single global minimum

However it also has limitations:

- applies only to a small set of problems
  - basic linear regression with squared loss is one of the few cases where a closed form solution exists
- becomes computationally expensive with many features
- doesnt not generalize to most of the complex ML models

ML models can be broken down into three modular components:

- model architecture: specifies the form of relationship btwn inputs and outputs
- loss/cost function: measures how well the model fits the data
- optimization algorithm: determines how the model's parameters are adjusted in order to reduce the loss

**Gradient descent** is an iterative method to find a minimum of a function, and it does exactly that: we start from an initial “guess” $w_0$ of where a minimum might be (or, realistically, just a random point), and iteratively move towards the “downhill direction”.\
The downhill direction is the opposite sign of the gradient.\
Ther magnitude of the update is proportional to the magnitude of the gradient.

> The **gradient descent** optimization algorithm for minimizing a scalar function $J(w): \mathbb{R} \to \mathbb{R}$ involves the following steps
> - Initialize $w = w_0$ as the starting point
> - Repeatedly apply the update rule $w \leftarrow w -\alpha J'(w)$ until a stopping criterion is met

Each application of the gradient descent update rule is one **iteration**\
In teh gradient descent update rule, the value $\alpha \in \mathbb{R}$ is called the **learning rate**. Usually $\alpha$ is set between $< 0.001 \space \& \space 0.1$

We use the same algorithm in higher dimensions, where the direction of steepest descent is $\nabla_\mathbf{w}J(\mathbf{w})$ where $$\nabla_\mathbf{w}J(\mathbf{w}) = \begin{bmatrix} \frac{\partial J}{\partial w_1} \\ \frac{\partial J}{\partial w_2} \\ \vdots \\ \frac{\partial J}{\partial w_D} \end{bmatrix}$$
This makes the formula $$\mathbf{w} \leftarrow \mathbf{w} - \alpha \nabla_\mathbf{w}J(\mathbf{w})$$

The gradient $\nabla_\mathbf{w}J$ is always perpendicular to the contour lines. Because gradient descent steps in the direction $-\nabla_\mathbf{w}J$, each update crosses the contour lines at a right angle, always pointing in the direction of the steepest descent.

![f](GradienbtDescentUpdateRule.png)

Considerations when using gradient descent:

- Learning rate
  - $\alpha$ too small: training can require many iterations
  - $\alpha$ too big: updates can overshoot a minimum
- Stopping Criteria
  - like to stop when parameters converge, i.e., $\mathbf{w}$ barely change from one iteration to the next
  - in practice, we track the training cost $\mathcal{E}$ and stop when the improvement falls below a threshold
  - we may also stop after a fixed number of iterations. best for large input like videos.
- Local vs Global Minima
  - this method finds the local minima
  - the minimum isnt guaranteed to be "good"
  - its fine cuz we only want hypotheses that are "good enough"
- Feature Scaling
  - need to standardize inputs
  - if not, then the gradient descent line zig zags acrossthe heavily weightyed dimension while making very slow progress on the other features

> A **feature mapping/basis expansion** is a function $$\psi:\mathbb{R}^D \to \mathbb{R}^{D'}$$ that maps each input $\mathbf{x} \in \mathbb{R}^D$ to a new feature vector $\psi (\mathbf{x}) \in \mathbb{R}^{D'}$ \
This is used to make a non linear relationship in $\mathbf{x}$ to be linear in $\psi (\mathbf{x})$

![](PolynomialFeatureMapping.png)
![](ExamplePolynomialFeatureMapping.png)

For iinputs that are vectors rather than scalars, powers of a single variable are no longer enough because the target may also depend on how the two features vary together.\
Suppose we want to transform a 2D input $\mathbf{x} = [x_1 \quad x_2]^\top$ into a 2 degree polynomial features. The mapping will be $\psi(\mathbf{x}) = [1 \quad x_1 \quad x_2 \quad x_1x_2 \quad x_1^2 \quad x_2^2]^\top \in \mathbb{R}^6$

The degree $M$ of the polynomial controls the number of input features, and thus the complexity of the resulting regression model. As we increase $M$, the model gains more parameters and becomes capable of fitting increasingly intricate patterns in the training data. However, a more complex model is not always a better model.

- too small
  - too simple to capture the true pattern
  - underfits
- too large
  - overfits
  - memorizes the training data
  - does not learn the underlying pattern
  - generalizes poorly

**Regularization** is a modification of the training procedure that prefers some models over others based on criteria other than the training error. Commonly, regularization is used to improve generalization by preferring simpler models that reduce overfitting.

A possible modification to the training procedure is to add a penalty term $\mathcal{R}$ top the cost function where $\mathcal{R}$ is some measure of model complexity. The combination of $\mathcal{E}$ and $\mathcal{R}$ is minimized $$\mathcal{E}_{reg}(\mathbf{w}) = \mathcal{E}\mathbf{w} + \lambda \mathcal{R}(\mathbf{w})$$

$$\mathcal{R}(\mathbf{w}) = \frac12\sum^D_{j=1}w_j^2 = \frac12||\mathbf{w}||_2^2$$
With this term, we can use a fixed, large value of $M$ and instead tune $\lambda$ as our hyperparameter. When $\lambda$ is too small, the MSE term $\mathcal{E}\mathbf{w}$  dominates, and the regularizer may not do enough to prevent overfitting. When $\lambda$ is too large, the regularizer dominates, which may result in underfitting the data instead. So, we must tune $\lambda$ to strike a balance between the two terms.\
The bias, $b$, is exluded from the regularizer

### Class Slides

Regression Setup:
- Data set with $N$ data point: $$\{(\mathbf{x^{(1)}}, t^{(1)}), (\mathbf{x^{(2)}}, t^{(2)}), \dots, (\mathbf{x^{(N)}}, t^{(N)})\}$$
- where, for the $i^{\text{th}}$ data point
  - $\mathbf{x^{(i)}} \in \mathbb{R}^D$ is the input feature vector
  - $t^{(i)} \in \mathbb{R}$ is the scalar target
- Goal is the learn a function $f: \mathbb{R}^D \to \mathbb{R}$ such that $$t^{(i)} \sim y^{(i)} = f(\mathbf{x}^{(i)}), \text{ for every data point }i$$

Examples:
|Problem|$\mathbf{x}^{(i)}$ (input vector)|$t^{(i)}$ (scalar output)|
|-|-|-|
|Predicting housing price|Square footage, location, # of bed/bathrooms|Price of the house|
|Predicting rainfall|Temperature, humidity, wind, etc|amount of rainall|
|Predicting company revenue|previous sales data|company's revenue|

\
For Linear regression:
- Setup
  - Data set with $N$ data points $$\{(\mathbf{x^{(1)}}, t^{(1)}), (\mathbf{x^{(2)}}, t^{(2)}), \dots, (\mathbf{x^{(N)}}, t^{(N)})\}$$
  - Each data point $\mathbf{x^{(i)}} \in \mathbb{R}^D$ has $D > 1$ features. $$\mathbf{X} = \begin{bmatrix}x^{(1)}_1 & \dots &  x^{(1)}_D \\ x^{(2)}_1 & \dots & x^{(2)}_D \\ \vdots & \ddots & \vdots \\ x^{(N)}_1 & \dots & x^{(N)}_D\end{bmatrix}, \space \space \space \mathbf{t}= \begin{bmatrix}t ^{(1)} \\ t ^{(2)} \\ \vdots \\ t ^{(N)}\end{bmatrix}$$
  - Goal is the learn a function $f: \mathbb{R}^D \to \mathbb{R}$ such that $$t^{(i)} \sim y^{(i)} = f(\mathbf{x}^{(i)}), \text{ for every data point }i$$
- The Model
  - encodes a set of assumptions about $f$, or a set of restrictions on $f$
  - restricts the hypothesis space or the possible functions $f$ that we learn
- Summary Linear Regression
  |||
  |-|-|
  |Linear Model|$$y^{(i)} = \mathbf{w}^\top \mathbf{x}^{(i)}$$ $$\mathbf{y = Xw}$$|
  |Loss Function|$$\mathcal{L}(y^{(i)}, t^{(i)}) = \frac12(y^{(i)} - t^{(i)})^2 = \frac12 (\mathbf{w}^\top \mathbf{x}^{(i)} - t^{(i)})^2$$|
  |Cost Function|$$\mathcal{E}(\mathbf{w}) = \frac{1}{2N}\mathbf{(Xw - t)^\top(Xw-t)}$$|
- Direct Solution
  - Minimize cost (choose $\mathbf{w}$ to minimize the cost function $\mathcal{E}(\mathbf{w})$)
    - Take the derivative of $\mathcal{E}(\mathbf{w})$ w.r.t $\mathbf{w}$
    - Set the derivatives to be 0
    - Solve for the parameters: $\nabla_\mathbf{w} \mathcal{E}(\mathbf{w}) = 0$

Gradient Descent:
- Why use Gradient Descent?
  - general method for optimizing a function
  - easier to implement than direct solution
  - more efficient than direct solution
    - each GD update costs $O(ND)$ rather than $O(D^3)$ for matrix inversion
    - much cheaper if $D$ is large (high dimensional data)
- What is gradient descent?
  - iterative method to find the minima of a function
  - procedure
    - Start with randome point $w_0$
    - apply an update rule iteratively until a stopping condition is met
    - sign of the update should be the opposite of sign of gradient
    - each update's size should be the gradient's magnitude. for example, when the curve is steep, take large steps
- formula: $\mathbf w \leftarrow \mathbf w - \alpha \nabla _\mathbf{w} F(\mathbf{w})$, or $\{w_0 \leftarrow w_0 - \alpha \frac{\partial F(\mathbf w)}{\partial w_0}, w_1 \leftarrow w_1 - \alpha \frac{\partial F(\mathbf w)}{\partial w_1}, \dots, w_D \leftarrow w_D - \alpha \frac{\partial F(\mathbf w)}{\partial w_D}\}$
- Stop
  - in theory: when $\mathbf w$ stops changing
  - in practice:
    - when change in $F(\mathbf w)$ is small enough
    - when we are tired of waiting

- extend the about
- services
- add stuff of things i did before transamerica

## Week 4

### Readings

By convention, $t^{(i)} = 1$ is a __positive__ example and $t^{(i)} = 0$ is __negative__.

Linear regression model computes predictions as a weighted combination of input features

One binary classification model is by using a threshold $r$: $$z = \mathbf{w^\top x} + b, \space \space \space \space y = \begin{cases}1 \text{ if } z \geq r \\ 0 \text{ if } z < r \end{cases}$$
$z$ expands to become $z = b + w_1x_1 + 2_2x_2 + \dots + w_Nx_N$ and the decision boundary occurs at $z=r$. So, the choice of the weights $\mathbf{w}$ affects the decision boundary.

Constraints are used to get $\mathbf{w}$. Below is an example. These constraints split the weight space.\
The __feasible region__ is the intersection of these constraints. Set of weights that correctly classify all training examples\
A dataset is __linearly separable__ if there exists a hyperplane that perfectly separates the two classes. Equivalently, the feasible region is non-empty\
![Example Constraining Weight Space](ExConstrainWeightSpace.png)

In practice, most data sets are not linearly separable, and hence a linear model will misclassify at least one data point for such a dataset.


$$y_k = \text{softmax}(z_1,\dots,z_K)_k = \frac{\exp(z_k)}{\sum^K_{m=1}\exp(z_m)}$$
- outputs form a probability distribution over $K$ classes
- preserves order: larger $z_k$, larger $y_k$. exponents amplify diff
- generalizes sigmoid from binary to $K$ classes
- smooth version of $\argmax$. suitable for grad desc.
- $$L_{CE}\mathbf{(y,t) = -t^\top \log(y)} = \sum^K_{k=1}t_k\log(y_k)$$
- $$\mathbf{w}_k \leftarrow \mathbf{w}_k - \frac\alpha N\sum^N_{i=1}(y_k^{(i)}-t_k^{(i)})\cdot \mathbf{x}^{(i)}$$
- ![](LogisticVsSoftmax.png)

## Week 5

### Readings
Logistic regression classifier computes predictions as $$y = \sigma (\mathbf{w^\top x} + b)$$ where $\sigma = \frac{1}{1 + e^{-z}}$. For $\sigma(z) = 0.5$, as the boundary threshold ($z=0$), the boundary is the set $\{\mathbf{x:w^\top x} + b =0\}$ which is a hyperplane. For binary classification, this means that we can only separate the two classes if they are linearly separable.
> two sets of points are linearly spearable if there exists a hyperplane that perfectly separates them.

So, if a true decision boundary is curved or has multiple disconnected regions, a linear model will not be able to perfectly classify this data ever.

Theorem: XOR is not linearly separable\
Proof 1: ![](AlgebraProofXORNotLinearlySeprable.png)\
Proof 2: ![](GeomatricProofXORNotLinearlySeprable.png)
> A __half space__ in $\mathbb{R}^d$ is the set of all points on side of a hyperplane, $$H = \{\mathbf{x} \in \mathbb{R}^d: \mathbf{a^\top x} + b \geq 0\}$$ for some $\mathbf{a} \in \mathbb{R}^d$ and $b \in \mathbb{R}$. The boundary $\{\mathbf{x:a^\top x} + b = 0\}$ is the hyperplane

> A set $S \subseteq \mathbb{R}^d$ is __convex__ if for every two points $\mathbf{x}^{(a)}, \mathbf{x}^{(b)} \in S$ and every $\lambda \in [0,1]$, the point $\lambda \mathbf{x}^{(a)} + (1 - \lambda)\mathbf{x}^{(b)}$ also lies in $S$. Intuitively, the line segment connecting any two points in $S$, stays inside $S$

> Important to note: a linear decision boundary divides teh data space into 2 halfspaces.each halfspace is convex, and for 2 points in a halfspace, the line segment joining them is also in the halfspace. And for the proof question for this, js say the thing mentioned jn and how 2 of the points and the joining line segment are in one half space and 2 are in another and their intersection point is in both so by contradiction it is not linearly separable

Linear models can not capture datasets that are not linearly seprabale, but we can soemtimes overcome this by using feature maps. However, This feature engineering approach can create more expressive models, but the choice of features requires domain knowledge and manual experimentation. The right interactions are not obvious. Moreover, the number of possible features grows combinatorially. For $d$ inputs, all degree-2 products give $O(d^2)$ new features, which becomes infeasible for large $d$. Adding features aggressively without regularization can also lead to overfitting.

![](ArtificialNeuron.png)
This is essentially what a neuron looks like: axons deliver signals, synapses connect neurons, dendrites receive inputs, cell body integrates the information. Values $x_1 - x_3$ (input features of $\mathbf{x}$) represent electrical signals arriving from other neurons. THese signals through synpases into the dendrites and each synpase has an assosciated weight $w_1 - w_3$ (the learned parameter, $\mathbf{w}$) that models the strength and sign of that synpatic connection (larger weight amplifies, smaller dampens and negative produces an inhibitory effect). Cell body processes the incoming signals and sends the processed signal to a non-linear activation function $f$ (when its the identitiy function, it is the same as a linear model) that determines whether and how the neuron fires given the signal. The neuron output is $y = f(\sum_j w_jx_j + b)$ or equivalently $y = f(\mathbf{w^\top x} + b)$

![](LogisticRegression.png) ![](SoftmaxOneLayer.png)\
Linear models, such as logistic regression and softmax regression, can all be interpreted as neural networks with a single layer. This perspective will serve as a foundation as we move on to deeper and more expressive models.\
Access the interactive model @ https://www.teach.cs.toronto.edu/~csc311notes/neural_networks/neuron_intro.html#fig-network-diagram-conventions to to get a refresher


![](MultiLayerPerceptron.png)\
A neural network combines many neurons to represent complex non-linear functions. The neurons are arranged into layers, and the layers are stacked to form a network. There are three types of layers: input, one or more hidden, and output.
> A __unit__ is any node in a neural network. A __neuron__ is a unit that computes its outputs from its inputs.

Each node in th hidden and output layer is a neuron bcz it recieves input and processes it.

> A __computational layer__ is a layer whose units are neurons.

The above image forms a directed acyclic graph (DAG) and is also called a feedforward neural network.
> __feedforward neural network__ is a neural network whose computations flow only from earlier layers to later ones with no feedback loops. Networks with loops are called __recurrent neural networks__.

> A __fully connected layer__ is a layer in which every unit recieves input from every unit in the previous layer, and only from those units.

> A __multi-layer perceptron__ is a feedforward neural network with one or more hidden layers between the input and output layers, in which every layer is fully connected.

We skip the input layer when counting the number of layers in an MLP bcz it does not perform any computation.

3-layer MLP for the attached image:
- Notation: ![](3-LayerMLPNotation.png)
Also access https://www.teach.cs.toronto.edu/~csc311notes/neural_networks/multi_layer_perceptron.html#notation to read up
- Computations: ![](HiddenLayerComputation1.png) ![](HiddenLayerCOmputation2.png) ![](HiddenLayerComputationLayer2.png)
- Output layer performs the same things as the hidden layer but with $\mathbf{h}^{(2)}$ as its input

For a generic one:
- Notation: ![](GenericMLPNotation.png)
- Hidden layer computation: ![](GenericHiddenLayerComputation.png)
- Output layer computation and loss: ![](OutputLayerComputationAndLoss.png)

![](SummaryMLP.png)
> __Activation function__ $f: \mathbb{R} \to \mathbb{R}$ is typically a non-linear scalar function

In an MLP, $f$ is applied element wise to a layer's pre-activations $\mathbf{z}^{(m)}$ to produce that layer's activation $\mathbf{a}^{(m)}$. The only excpetion is softmax bcz it acts on the entire pre-activation vector rather than each element.

- __Sigmoid__: $$\sigma(z) = \frac1{1 + e^{-z}}$$
  - appeals:
    - smooth and everywhere diff'able. makes gradient based training possible
    - mimics the biologicla intuition of a neuron firing. we cna interpret the sigmoid's output as the neuron's rate of firing or the probability that it fires.
  - drawbacks:
    - saturation: for a high magnitude pre-activation (i.e $|z|$ is large), the sigmoid function becomes saturated. its nearly flat in those regions with derivative almost 0. grad descent barely updates a saturated units incoming weights.'
    - vanishing gradient problem: the derivative attains a max of 0.25 at $z$=0, so change in the input alwasy produces a smaller change in the output. by chain rule, the derivative of the network's output with respect to a weight in the early layer is a product with one $\sigma '$ factor with every sigmoid layer btwn that weight and the output. Each factor is at most 0.25, so weights in the early layersof a deep network learn very slowly
    - cannot change a unit's incoming weights in different directions which slows down training. sigmoid activations are always positive. spose layer $m$ uses sigmoid, then every input to a unit in $m+1$ is positive, so increasing any of the unit's incoming weights increases its pre-activation. so each grad descent update must either increase all these weights, or decrease them. if a good soln reqs increasing sm weights and decreasing the others, grad descent has to zig-zag to it.

- __Hyperbolic Tangent__ ($\tanh$): $$\tanh(z) = \frac{e^z - e^{-z}}{e^z + e^{-z}} = 2[\sigma(2z)] - 1$$
This just shrinks the sigmoid horiztonally by factor of 2, stretches it vertically by factor of 2 and shifts it all down 1 unit.
  - has the same appeals as the sigmoid
  - key difference; $\tanh$ produces outputs in [-1,1] instead of [0,1]
    - this fixes the third problem bcz the units of layer $m+1$ can hv diff signs
  - still suffers from saturation
  - still suffers from vanishing gradient, but its not as bad bcz now the maximum gradient is $4\times$, so the gradients shrink more slowly with depth.

- __Rectified Linear Unit__ (ReLU): $$\text{ReLU} = \max(0,z) = \begin{cases}z \text{ if } z\geq 0 \\ 0 \text{ if } z < 0\end{cases}$$ Basically, passes positivepre-activations unchanged and clamps the negative ones.
  - appeals:
    - cheap to compute
    - close to linear
    - avoids vanishing grad problem. $\text{ReLU'} = \begin{cases}1 \text{ if } z > 0 \\ 0 \text{ if } z < 0\end{cases}$. Value at $z=0$ isn't that important.
  - drawbacks:
    - dead neurons: neuron is dead when grad descent can no longer update its incoming weights. A unit whose pre-activation is negative for every training input awasy outputs 0 and recs a gradient of exactly 0. grad desc doenst update its incming weights so the unit never recovers. Variants such as Leaky ReLUand ELU address this by allowing a small, non-zero output for negative pre-activations.

- __Threshold (Step Function)__: $$f(z) = \begin{cases}1 \text{ if } z\geq 0 \\ 0 \text{ if } z < 0\end{cases}$$ Most directly captures teh "fire or doesnt fire" view of biological neurons
  - can __not__ be used with grad desc cuz it has grad 0 everywhere except at $z=0$, where it is undefined. This method is pretty much obsolete.

- Choice of activation function: it is a hyperparameter we set before trianing starts. the decision is made separately for hidden and output layers.
  - for the hidden layers: activation function should be non-linear and support gradient-based training. hidden layers compute learned features rather than the final prediction, the choice is driven by how well the network trains. ReLU is a common default, with $\tanh$ a reasonable alternative when zero-centred activations matter.
  - The activation function for the output layer is determined by the task. For regression, we often use the identity, which produces a real-valued prediction. For multi-class classification, we typically use the softmax function

## Week 6

By repeated substitution, any number of layers with linear activations collapses to one layer with a linear activation. Non-linear activation functions prevent this collapse.

MLPs with non-linear hidden activations are universal function approximators, which means that if given enough units, they can approximate any cts function as close as we want.

> A model class $\mathcal{A}$ is a universal function approximator if, for any continuous target function $f$, meaning any continuous ground-truth mapping from input $x$ to output $t$, and for any desired level of approximation error $\epsilon > 0$ , there exists some hypothesis $h \in \mathcal{A}$  such that $$|h(x)-f(x)| < \epsilon$$ for all $x$ in the domain or in a relevant, sufficiently large subset of the domain.

> __Universal Approximation Theorem__: Let $\mathcal{X} \subset \mathbb{R}^D$  be compact, meaning closed and bounded. For any continuous function $f:\mathcal{X} \to \mathbb{R}$ and any $\epsilon > 0$, there exists an MLP with a single hidden layer, a finite number of hidden units, and a nonlinear, bounded, continuous activation function $\sigma$, such as sigmoid or $\tanh$, whose output $h(x)$ satisfies $$|h(x) - f(x)| < \epsilon$$ for all $x \in \mathcal{X}$.

Limits to the theorem of universailty:
- doesnt say how many hidden units are needed. Used 1 hidden unit for every input pattern with $t=1$, which in the worst case scenario could be $2^D$
- a network that fits the training data may not generalize and learn the data set and overfit.
- the theorem doesnt tell us how to find the weights. real data rarely has the structure needed to be able to calculate the weights and biases like we have done by hand


\
Backpropogation is basically learning via gradient descent backwards. We compute the partial derivative of the cost with respect to every weight and bias, then apply the same updates. The main challenge is efficiency. A neural network can easily have millions of weights and biases, and computing each partial derivative independently would require millions of computations per update step. However, By propagating information backward through the network and reusing intermediate computations, backpropagation computes the partial derivatives for all parameters in one backward pass. This pass takes about twice the computation of one forward pass, a small constant multiple no matter how many parameters the network has.

![](ComputationGraph.png)\
Computation graphs represent every quantity in the forward pass as a node, whereas in a network diagram they are represented as an edge. Network diagram combines the pre-activation adn the activation into one unit. Computation graphs help with expanding derivatives out so we can use chain rule for back propogation. An example is $\frac{\partial \mathcal{L}}{\partial W_{1,2}^{(3)}}$
$$\frac{\partial \mathcal{L}}{\partial W_{1,2}^{(3)}} = \frac{\partial \mathcal{L}}{\partial a_{1}^{(3)}} \cdot \frac{\partial \mathcal{a_1^{(3)}}}{\partial z_{1}^{(3)}} \cdot \frac{\partial \mathcal{z_1^{(3)}}}{\partial W_{1,2}^{(3)}}$$

![](ComputationGraph2.png)\
> A node in a computation graph __fans out__ if ithas more than one outgoing edge, that is, if its value is used as an input to more than one downstream nodes

![](SmthnWorthWritingDown.png) ##WRITE THIS IN THE CHEAT SHEET

> A __backward pass__ is a traversal of the computation graph that starts at the loss $\mathcal{L} and applies the chain rule in the direction opposite to the forward pass.

> __Dynamic programming__ is a technique that breaks a problem into overlapping subproblems, solves each subproblem once in an order where its dependencies are solved first, and stores each result for reuse.

![](Backpropogation.png)
![](BackPropOutputLayer.png)
![](BackPropLayer2.png)
![](BackPropLayer1.png)
![](BackPropAlg.png)

## Week 7

Consider a Regression problem with one feature.
> The data-generating distribution $p(x,t)$ is the joint distribution over features $x$ and targets $t$. By the chain rule of probability: $$p(x,t) = p(x)\cdot p(t|x)$$ where $p(x)$ is the marginal distribution of the features (how likely we are to encounter different feature values) and $p(t|x)$ is the conditional distribution of the targets given the features (how much the target varies even when the input stays fixed)

> A learning algorithm $\mathcal{A}$ takes a training set $\mathcal{D}$ as input and produces a predictor $f$ as output $$\mathcal{A(D)} = f$$

$\mathcal{D}$ is a random variable (it changes with each draw from the data-generating distribution), and since $f_\mathcal{D}$, or $f$, is a deterministic function of $\mathcal{D}$, $f$ is also a random variable.

Consider and compare 2 families:
- 15-degree polynomial regressor: $y = f(x) = w_0 + w_1x_1 + \dots w_{15}x^{15}$
- Linear regressor: $y = f(x) = wx + b$

Variance measures how much a model's predictions change when trained on different datasets drawn from the same data generating distribution. High variance model produces quite different predictions depending on which training set it happened to see, whereas a low-variance model produces similar predictions across different training sets. The polynomial regressor has high variance bcz it is highly flexible and can fit many diff curve shapes, which makes it sensitive to the data set its being trianed on.

Bias measures how far the average prediction of the model is from the optimal prediction. A high bias model is consistently wrong in the same direction, regardless of the training set. The linear regressor is set to fit a straight line while the underlying fn is a sin which is a curve. No matter how much data it sees, the linear model can not model the sin function causing its avg prediction to systematically deviate from the optimal prediction

Recall that given an input $x$, the target $t$ is drawn from the conditional distribution $p(t|x)$ — that is, the target $t$ is not a fixed function of the input $x$, but a random draw. This means two data points with the same input $x$ can have different target values. No deterministic model can predict both correctly. The prediction error that results from this inherent noise in the data — error that no model or algorithm can eliminate — is called the __irreducible error__ or __Bayes error__.\
Given that some error is unavoidable, what is the best prediction we can make for a given input $x$? It is the conditional mean $\mathbb{E}[t|x]$ — the average value of the target $t$ over all possible draws from $p(t|x)$. Predicting this value minimizes the expected squared error at the input $x$: any prediction above or below the mean incurs extra error on average. A model that outputs $\mathbb{E}[t|x]$ for every input is called the __optimal predictor__ (or the __Bayes predictor__). the optimal predictor stays fixed no matter which dataset appears, because it depends only on the data-generating distribution $p(t|x)$, not on any particular training set. The Bayes error is the expected prediction error of the optimal predictor. No matter how powerful the model or how large the training set, no algorithm can do better than the Bayes error. It is a property of the data-generating distribution itself, not of any learning algorithm.

![](SetupExpectedTestError.png)\
We first isolate he variance:
![](IsolateVariance1.png)
Then we show that the second term is 0:
![](IsolateVariance2.png)
Now, $\mathbb{E}_{x,t,\mathcal{D}}[(f_\mathcal{D}(x)-t)^2] = \mathbb{E}_{x,\mathcal{D}}\big[(f_\mathcal{D}(x)-\overline{f}(x))^2\big]+\mathbb{E}_{x,t}\big[(\overline{f}(x)-t)^2\big]$
> The average predictor $\overline{f}$ is the average of predictors trained on all possible training sets drawn from the data-generating distribution. $$\overline{f}(x)=\mathbb{E}_\mathcal{D}\big[f_\mathcal{D}(x)\big]$$

We do a similar thing for bias error, where we take the second term after the variance decomposition and split it:
![](Bias.png)
Leaves us with $\mathbb{E}_{x,t}\big[(\overline{f}(x)-t)^2\big] = \mathbb{E}_x\big[(\overline{f}(x)-\overline{y}(x))^2\big] + \mathbb{E}_{x,t}\big[(\overline{y}(x)-t)^2\big]$

> The variance of a learning algorithm $\mathcal{A}$ measures the expected variation in the predictors $f_\mathcal{D}(x)$ across different training sets $\mathcal{D}$. $$\mathbb{E}_{x,\mathcal{D}}[(f_\mathcal{D}(x)-\overline{f}(x))^2]$$

> The bias of a learning algorithm $\mathcal{A}$ measures the expected amount of systematic deviation from the average predictor $\overline{f}(x)$ to the optimal predictor $\overline{y}(x)$. $$\mathbb{E}_x\big[(\overline{f}(x)-\overline{y}(x))^2\big]$$

> The Bayes error of a problem (shown below) measures the amount of noise inherent in the problem, due to multiple test data points having the same features $x$ but different target values $t$. $$\mathbb{E}_{x,t}\big[(\overline{y}(x)-t)^2\big]$$

We have already seen, intuitively, that bias and variance tend to move in opposite directions as we change the algorithm’s capacity. That is, there is a bias-variance tradeoff. The toy example illustrates this directly. The linear regression algorithm is high bias, low variance: its predictions are consistently wrong in the same way, but stable across training sets. The degree-15 polynomial is low bias, high variance: on average it approximates the optimal predictor $\overline{y}$ well, but its predictions swing widely depending on which training set it saw.

In practice, we cannot directly compute bias or variance for a real problem. Instead, we need to gather indirect evidence from the gap between training error and validation error. If both training error and validation error are high, the model is likely suffering from high bias. The fix is to increase capacity, for example by using a more expressive model or reducing regularization. If training error is low but validation error is substantially higher, the model is likely suffering from high variance. Fixes include collecting more training data, adding regularization, or using ensemble methods, to be discussed in the next section.

In theory, using a simpler model would also be an option to manage variance. However, high variance is easier to diagnose than high bias, since both high bias and high Bayes error manifest in high training and validation error, and are difficult to distinguish. We therefore almost always start by using a model that will overfit, and then use methods like regularization to control that overfitting. In practical applications, knowing that the Bayes error is high may be a cue to change the learning problem. It might tell you that additional features are required, or that the problem space should be restricted.

The core idea behind ensemble methods is to train several different high-variance models, and combine their predictions together: e.g., by averaging the predictions (in a regression problem) or having the models “vote” on the prediction (in a classification problem).

Mathematics of model averaging:
- $M$ independent training sets $\mathcal{D_1, D_2, \dots, D}_M$ and we train each using the algo $\mathcal{A}$
- $f_m(\mathbf{x})$ is the prediction from the $m$-th model
- avergae these to get $f_{\text{ens}}(\mathbf{x}) = \frac1M\sum^M_{m=1}f_m(\mathbf{x})$
- Bayes error stays unchanged bcz its a property of the data generating distribution itself
- ![](Ensemble.png)

Instead of drawing new training datasets from the true distribution, we draw them from the empirical distribution defined by our training data. That is, we take our single training set with $n$ examples and create $M$ new datasets, each of size $n$, by sampling with replacement from the original training set. This process is called bootstrap sampling, and the resulting ensemble method is called bootstrap aggregation, or bagging for short.\
This strategy is justified because as the size of the training set grows, the empirical distribution converges to the true distribution. In the limit as $n \to \infty$, sampling from the empirical distribution is equivalent to sampling from the true distribution. In practice, with finite datasets, bootstrap sampling provides a reasonable approximation.
![](HowBootStrappingWorkds.png)
The goal of bagging is to reduce variance without increasing bias, while being data efficient. Thus, each individual model in the ensemble may have high variance, but by averaging their predictions, we smooth out the variance.
> A learning method is data efficient if it can make effective use of available training data without requiring additional data collection. A data-efficient method extracts more useful information from the same amount of training data, effectively increasing the information content we can learn from the training examples.

In practice, the variance reduction achieved by bagging is not as dramatic as the idealized theory suggests. The reason is that the bootstrap samples are not truly independent. They are all drawn from the same finite training set, and they overlap substantially. This overlap induces correlation between the models in the ensemble.![](EffectOfCorrelation.png)
This observation leads to an interesting and somewhat counterintuitive strategy: if correlation (due to sharing training data) is limiting the effectiveness of bagging, we can reduce the correlation by making the models more different. This can mean using different learning algorithms in the ensemble (e.g., different choices of hyperparameters or initial settings), or injecting additional randomness into the learning process.

\
$\space$
> A random forest is a bagged ensemble of decision trees where, when constructing each node of each decision tree, we randomly select a subset of features and only consider splits on those features.

This additional randomness makes individual trees more different from each other, even if similar data is used to train the trees. Effectively, this randomness decorrelates the trees and improves the variance reduction compared to standard bagging.
The additional randomness in the random forest comes at a small cost: each individual tree might be slightly worse because it considers fewer features. However, the reduction in correlation more than compensates for this, and the ensemble as a whole performs better. This is another manifestation of the ensemble principle: by having diverse models that make different mistakes, the ensemble can correct for individual errors.
- Bagging works best when the base learner is unstable, as the variance reduction benefit is most pronounced for high-variance models. Decision trees, neural networks, and nearest neighbor methods benefit substantially from bagging because small changes in the training data lead to large changes in their predictions.
- The number of bootstrap samples $M$ is a hyperparameter that can be tuned. Generally, more models lead to better performance, but with diminishing returns. Increasing $M$ from 10 to 100 might provide a noticeable improvement, but increasing from 100 to 1000 might not.
- bagging increases both training and prediction time because we must train and evaluate all $M$ models and aggregate their predictions. The computational cost scales linearly with $M$ for both training and inference
- When tuning hyperparameters for ensemble models, it is crucial to optimize for the entire ensemble’s performance, not the performance of individual models. This is because the goal of ensemble methods is to combine multiple models to achieve better overall performance, even if individual models might be slightly worse.
- Finally, bagging assumes that all models should be weighted equally. This is reasonable when the models are statistically equivalent, but if some models are known to be more reliable than others, it may be beneficial to use a weighted average. In practice, the unweighted average works well in most cases.