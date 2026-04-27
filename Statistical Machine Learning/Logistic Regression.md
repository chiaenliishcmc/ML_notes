# Concept Questions
- How does logistic regression model P(Y = 1 | X = x)?  
- How do you interpret the coefficients from logistic regression?  
- How do we classify based on logistic regression models? 
- What do the boundaries look like?  
- How is logistic regression estimated? 
- What happens to logistic regression under perfect separation of the classes?  
- How are logistic regression and LDA similar or different, and when might each be a better choice?  
- What happens to logistic regression when you have many variables, and how does ridge/lasso fix it? What happens with bias/variance?

# Lecture Content

## Logistic Regression 1
- Linear regression doesn't work well for classification:
	- not bounded within \[0,1]. In addition
	- using least squares is weird for binary classification 
- Solution:  Squeeze linear function output ($z$) back into \[0,1] using *expit* function $P(Y=1|X) = \frac{exp(z)}{1+exp(z)}$ 
	- $z$ , the log-odds that Y=1, is the output of the linear function: $z = logit(p) = log(\frac{P(Y=1|X)}{P(Y=0|X)}) = \beta_0 + \beta^Tx$ 
	- $\therefore logit^{-1}(z) = expit(z)$, one-to-one and monotonically increasing, meaning we can define identical decision boundary using either:
		- (0-1 loss) decision boundary:
			- Choose $Y=1$ if  $\beta_0 + \beta^Tx > 0.5$ 
			- identically (p.25), if $log(\frac{P(Y=1|X)}{P(Y=0|X)}) > 0$
		- $\rightarrow$ A **linear classifier** because a decision boundary is defined
- Procedures:
	1. Model $log(\frac{P(Y=1|X)}{P(Y=0|X)}) = \beta_0 + \beta^Tx$ to obtain $\hat{\beta}$
	2. Estimate conditional probabilities using $P(Y=1|X) = \frac{exp(z)}{1+exp(z)}$ 
	3. Compare and select class
- Interpretation of coefficients:
	- The odds that $Y=1$ is $exp( \beta_0 + \beta^Tx)$
		- For every one unit increase in $x$, the odds that $Y=1$ multiplies by $exp(\hat{\beta})$
- Estimating coefficients : 
	- Minimizing 0/1 loss is computationally hard 
	- Use MLE instead (P26, 27)
![[03_Logistic Regression-2026-02-21-17-31.pdf]]

## Logistic Regression 2
