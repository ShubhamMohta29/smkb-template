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
