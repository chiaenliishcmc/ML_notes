# Conceptual Questions
- What are ensemble classifiers?
- How does boosting work to improve a classifier?
- Given details of the adaboost algorithm, you should be able to explain what the different steps do and how they make boosting work (in a conceptual sense)
- You should be able to contrast boosting and bagging, and how they improve the base classifier (usually trees) differently.
- What is the exponential loss? Again (as with the hinge-loss) the idea of minimizing upper bounds on the 0/1 loss.
- What is gradient boosting doing, and what does this let you change about your boosting algorithm (compared to adaboost)? Why might you want to do this? Mostly intuition is sufficient for this part

# Lecture Concepts
## Ensemble classifier
- Ensemble classifiers
	- $y \in \{-1, 1\}$
	- Multiple (say $b$) weak classifiers $\hat{f}^{(t)}(x)$ , where $t \in \{1, 2, ..., b\}$ 
	- Classifiers vote to decide on final classification: $\hat{f}(x) = sign(\sum_{t=1}^b\hat{f}^{(t)}(x))$ 
## Boosting
- One way of constructing ensemble classifier: ==Boosting==
	- Sequentially fit weak estimators, with each estimator putting more weight ($w_i$) on predicting correctly observations that were misclassified by the previous estimator.
	- Each resulting weak estimator may have different weights ($\alpha_t$) on the final vote based on accuracy
	- How to determine $w_i$, $\alpha_t$ ? $\rightarrow$ Different types of algorithms 
- A type of boosting algorithm: ==Adaboost== 
	1. Assign equal weights ($w_i = \frac{1}{n}\ \forall i$) to all observations
	2. Fit the first *stump* (i.e a tree with just one split) by minimizing weighted error $e_b$ 
	3. Assign the weight to this first weak classifier: $\alpha_b = log\frac{1-e_b}{e_b}$ 
	4. Recalculate the weight, assigning heavier weight to misclassified observations:
	   $w_i \leftarrow w_i \cdot exp(\alpha_b \mathbb{I}(\text{Got misclassified}))$ 
	5. Repeat $B$ times ($B$ is the number of weak learners, which is a tuning parameter)
	6. Each weak learner vote, with their vote (-1 or +1) weighted using $\alpha$ . The sign of the sum is the final classification. 
- ==Boosting minimizes exponential loss rather than 0/1 loss== 
	- Exponential loss: $\frac{1}{n}\sum_{i=1}^n exp(-y_i f(x_i))$ , where $\hat{f}(x) = \sum_{b=1}^B \alpha_b \hat{f}^{(b)}(x)$ 
	- Exponential loss is similar to Hinge loss in that it is convex; and making it small ensures that the 0/1 loss is also small.

## Gradient Boosting
- Boosting for regression trees:
	1. Fit a simple regression tree to the data $\hat{f}^{(1)}(x)$ 
		- Residuals: $R^{(1)}(x) = y - \hat{f}^{(1)}(x)$ 
	2. Fit another simple regression tree to $R^{(1)}(x)$, yielding $\hat{f}^{(2)}(x)$ 
		- Now, $\hat{f}^{(2)}(x) + R^{(2)}(x) = y - \hat{f}^{(1)}(x)$ 
		- $\rightarrow$ $R^{(2)}(x) = y - \hat{f}^{(1)}(x)- \hat{f}^{(2)}(x)$ 
	3. Repeat until $B$ trees are fit.
## Upside and Downside
- Upside: Reduce variance by simple trees; reduce bias by sequentially fitting better trees and voting
- Downside: Trees are still highly sensitive, resulting in high variance
	- $\rightarrow$ Perhaps fitting trees with data independent of each other will reduce bias
	- $\rightarrow$ But do we have enough data to fit that many trees?
	- $\rightarrow$ Bootstrapping! (See [[Bagging, Random Forest]])