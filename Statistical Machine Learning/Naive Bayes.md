- What is the Naive Bayes modeling assumption? How does Naive Bayes compare to LDA?
- What is Gaussian Naive Bayes?
- What are advantages of Naive Bayes?
- What can Naive Bayes not capture that less naive methods could?

# Lecture Content

## Preface
- Say the data has 2000 observations and 1000 features (extremely high dimensional), [[Linear Discriminant Analysis]]'s method of estimating $f_k(x) = P(X=x|Y=k)$ as multivariate normal using estimated mean and covariance becomes problematic due to data sparseness (say there are 2 classes, we would essentially be trying to estimate 2000 mean values and $\frac{1000\times1000}{2}=500,500$ values in $\Sigma$ with just 2000 observations).
- Solution: Make strong assumptions to avoid having to estimate this many parameters
## Naive Bayes Classifier
- Assumption: All features conditional on $Y$ are independent. (eg. Within the same category, each feature is independent)
- The new model assumption therefore becomes: 
  $f_k(x) = P(X=x|Y=k) = P(X_1=x_1, X_2=x_2,... | Y=k)$
  $= \prod_jP(X_j=x_j|Y=k)$ , $\because$ independence assumption
  $=\prod_jf_k^{(j)}(x_j)$ 
- Now, we only need to estimate ==univariate distributions== rather than multivariate (essentially getting rid of the need to estimate covariances by assuming independence)
- The rest follows the logic of LDA:
	- Estimate $f_k(x)$ by estimating (could be as simple as getting the proportion) and getting the product of  $f_k^{(j)}(x_j)$   , $\forall j$ 
	- $P(Y=k|X=x) = \frac{f_k(x)\pi_k}{P(X=x)}$ 
	- Only need to compare $f_k(x)\pi_k$ to make classification decisions, $\because$ $P(X=x)$ is constant across classes. 
- Decision Boundary usually non-linear
## Guassian Naive Bayes Classifier
- If all features are continuous $\rightarrow$ Can assume each feature follows univariate normal distribution, with constant variance for the same feature across different classes
	-  $X_j|Y=k \sim N(\mu_{jk}, \sigma_j)$ 
- ==A special case of LDA== (where the covariance matrix $\Sigma$ is a diagonal matrix) $\rightarrow$ Linear Decision Boundary
## Pros and Cons
- Pros: 
	- Scales well to high-dimensional data
	- Allows flexibility in determining individual distribution for each feature's univariate distribution
- Cons:
	- Does not capture interactions between features (unlike LDA and QDA)