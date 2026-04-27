# Concept Questions
- What is the generative model for LDA? 
- What do the resulting decision rules look like?
- How do we estimate the various quantities in the decision rule?
- What kind of problems will LDA perform well in? When might it fail? 
- What is Mahalanobis distance and what does it measure?
- How do we reduce LDA to a type of nearest-centroid classifier (say when all the bπk are equal)?
- How would you make a classifier that is less biased than LDA? How would you make a classifier that is less variable than LDA?
- How do LDA and QDA compare (in terms of bias and variance)?

# Lecture Content
## LDA
- **Generative classifier** (review [[Basics of Supervised Statistical Learning]]), use prior probabilities and likelihood probabilities to compare posterior probabilities
	- posterior probabilities: $P(Y=k|X=x)$
	- prior probabilities: $P(Y)$
	- likelihood: $P(X=x|Y=y)$
	- $P(Y=k|X=x) = \frac{P(Y)P(X=x|Y=y)}{P(X=x)}$ , where $P(X=x)$ is the same for the same observation. 
- ==**Linear Discriminant Analysis**==: A procedure using estimated likelihood and prior probabilities by assuming:
	- Data within each class are normally distributed : $(X|Y=j)\sim N(\mu_j, \Sigma)$ 
	- Distinct $\mu_j$ for each class $j$, constant covariance matrix $\Sigma$ 
	- $\rightarrow$ Different groups are similarly distributed clusters with different locations 
- Goal: 
	- Find class $j$ that ==maximizes the **discriminant function==** (i.e product of likelihood and prior) $\delta_j(x) = f_j(x)\pi_j$ , where
		- $f_j(x)$ is the pdf of $N(\mu_j, \Sigma)$ 
		- $\pi_j$ = $P(Y=j)$ 
	- We get $\delta_j(x) = f_j(x)\pi_j = x^T\Sigma^{-1}\mu_j-\frac{1}{2}\mu_j^T\Sigma^{-1}\mu_j + log\pi_j$ 
		- This is an affine function of x
-  ==LDA procedure== : $f^{LDA}(x) = argmax_{j=1,...,k} \delta_j(x)$ 
- Parameters in $\delta_j(x)$ that need to be estimated from training data:
	- $\mu_j$ : Estimate using sample mean of class $j$ 
		- $\hat{\mu_j} = \frac{1}{n_j}\sum_{y_i=j}x_i$  
	- $\pi_j$ : Estimate using proportion of observations in class $j$ 
		- $\hat{\pi_j} = \frac{n_j}{n}$ 
	-  $\Sigma$ : Estimate using pooled sample covariance matrix 
		- $\hat{\Sigma} = \frac{1}{n-K}\sum^K_{j=1}\sum_{i:y_i=j}(x_i-\hat{\mu}_j)(x_i-\hat{\mu}_j)^T$ 
- Decision Boundaries (eg. class **a** vs. class **b**): 
	- Linear boundary: $\delta_a(x) = \delta_b(x)$ 
	- On one side $\delta_a(x) \geq \delta_b(x)$ $\rightarrow$ select class a
	- On the other side $\delta_a(x) \leq \delta_b(x)$  $\rightarrow$ select class b
	- If loss is no longer 0-1 OR if $\pi_j$ changes $\rightarrow$ boundary shifts
- ==Mahalanobis Distance==:
	- Note that $-\frac{1}{2}x^T\Sigma^{-1}x$ is constant regardless of class. 
	- We get an identical minimization problem when we add the term to $\delta_j$ :
		- $-\frac{1}{2}x^T\Sigma^{-1}x + x^T\Sigma^{-1}\mu_j-\frac{1}{2}\mu_j^T\Sigma^{-1}\mu_j + log\pi_j$ 
		- The first three terms combine to be $\frac{1}{2}$ times the addictive inverse of the Squared Mahalanobis DIstance (distance between $x_i$ and $\mu_j$ under covariance $\Sigma$): $-\frac{1}{2}(x-\mu_j)^T\Sigma^{-1}(x-\mu_j)$ 
	- Therefore, maximizing the discriminant function is identical to minimizing the Mahalanobis Distance minus the log prior: 
		- $-\delta_j(x) = \frac{1}{2}(x-\mu_j)^T\Sigma^{-1}(x-\mu_j) - log\pi_j$ 
	- Logic of Mahalanobis distance (p.15-16)
		- Transform: $(x-\mu_j)^T\Sigma^{-1}(x-\mu_j) = (\tilde{x}-\tilde{\mu_j})^T(\tilde{x}-\tilde{\mu_j})$ , where
			- $\hat{\Sigma} = UDU^T$ (Eigenvalue decomposition)
			- $\tilde{\mu_j} = D^{\frac{-1}{2}}U^T\hat{\mu_k}$ 
			- $\tilde{x}  = D^{\frac{-1}{2}}U^T\hat{x}$  
		-  $\tilde{x}$ and $\tilde{\mu_j}$ represent the new point and center respectively after **sphering** - or reshaping the data such variances are 1 across all features and covariance is 0 between different features (essentially the covariance matrix becomes an identify matrix)
		- The distance between the new point and center is the Mahalanobis Distance between the original point and center. 
- ==LDA Procedure in terms of Mahalanobis Distance==:
	1. Compute sample estimate $\mu_j$ , $\pi_j$ , and $\Sigma$ 
	2. Factor $\hat{\Sigma}$ into $UDU^T$ 
	3. Transform $\hat{\mu_j}$
	4. For each point, transform $x$ into $\tilde{x}$ , then select the nearest centroid $\mu_j$ in the sphered space adjusting for the prior probabilities of the class ($log\pi_j$ ) . i.e Find class $k$ such that $\frac{1}{2}||\tilde{x} - \tilde{\hat{\mu_k}}||_2^2 -log\hat{\pi}_k$ is the smallest.  

## QDA
- No longer assuming constant $\Sigma$ across class. 
- Same math and concepts, except now $\Sigma$ becomes $\Sigma_j$ 
- Implication: Decision boundary is no longer linear but **quadratic** 
- Advantage: Boundaries can curve and account for more patterns

## Trade-off between LDA and QDA
- LDA: Potentially higher bias and lower variance (less parameters to estimate, just one $\Sigma$ )
- QDA: Potentially lower bias but higher variance (more parameters to estimate, every class requires its own $\Sigma_j$ estimate)

## Issues
- What if the dimension is so high (i.e too many features) that it's hard to estimate $\mu_j$ (logic: data becomes too sparse, $\hat{\mu_j}$ becomes highly sensitive to random noise or outliers / the concept of using distance breaks down because everything is so far away) ? 
  $\rightarrow$ [[Naive Bayes]] 



![[07_LDA_QDA-2026-02-23-21-59.pdf]]