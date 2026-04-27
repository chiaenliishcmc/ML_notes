# Conceptual Questions
- What is bagging, and how does it try to improve a classifier? When might it work?
- What choices are made when bagging trees (tree depth, pruning, number of trees) and why?
- What is the effect of bagging on bias and variance?
- How are predictions made for bagged forests? What is the difference between voting (aggregating labels) and probability averaging (aggregating the class probability estimates), and why might you prefer the latter?
- What is the difference between random forests and bagging, and what are some advantages of the random forest approach?
- What is out-of-bag error? What does it estimate and how is that estimate made? How is it different from cross-validation, and why might you prefer it?
- What are variable importance measures doing and how?

# Lecture Concepts
## The Bootstrap
- A resampling tool
- A bootstrap sample of size $m$ draws $m$ observations from the available data ($n$ observations) at random **with replacement**. $\rightarrow$ Ideally, this should follow the distribution of the data itself, since it is drawn independently. 
	- Usually set $m=n$ , resembling a new training set
- Usage: Assess variance of an estimator / Construct confidence interval (Estimating multiple $\beta$ using multiple bootstrapped samples and calculating variance)
- Some training observation is drawn multiple times into a bootstrap sample, some might not be drawn at all (can be used for validation?)
## Bagging
- Ensemble classifier (see [[Boosting]]) where each model is fit with a bootstrapped sample, with less emphasis on weak learners
- Each tree is allowed to grow large without pruning (since averaging over multiple classifiers limits variance)
- Effect on bias and variance:
	- Bias: Averaging does not affect bias
	- Variance: Averaging over multiple classifiers, variance is non-increasing
- Estimating class probabilities: 
	- Vote proportion $\neq$ Class probabilities! 
		- Eg. if $P(Y=1|X=x) = 075$ and all the classifiers correctly selected $Y=1$, vote proportion would be $1$. 
	- Instead, look at class probabilities given x in each bagged tree, and take the average 
	  $\rightarrow$ ==Another method of bagging classification==: Choose the class with the highest average probabilities among the trees. (Yields better predictions + we get the class probabilities)

## Random Forest
- Improve bagging by allowing only a subset of features to be considered in each split.
	- Increases independence between trees (lower variance)
	- Nice balance among correlated variables
	- Better predictions

## Out-of-bag Estimation
- An observation from the training data is usually not used in 1/3 of the bootstrapped samples
- Take advantage of this to validate the ensemble model:
	1. For each observation, get the average prediction from the 1/3 of trees that didn't include it in during fitting $\rightarrow$ a loss for every observation in the training data. 
	2. Average the losses to get an out-of-bag MSE estimate! 
## Variable Importance
- Bagged classifier, with its many trees, is hard to interpret.
- Using random forest to determine variable importance (say for one feature):
	- Measure decrease in RSS (or Gini index) whenever a feature is used for split. Average over all trees. 
	- Randomly leave out a covariate and see how much performance drops

## Disadvantage
- Loss of interpretability 
- Computational complexity (Growing B trees instead of 1, and even more with pruning or validation involved)