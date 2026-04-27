# Concept Questions
- Broadly, why is learning by example (as opposed to rule based learning) useful? 
- What is the key statistical assumption in statistical learning?
- How do we assess predictions Yb or prediction functions fb(x)? 
- What are loss functions? 
- What is classification and what is regression?  
- What is the typical loss function that we care about in classification and in regression?  
- How are classification and regression related? 
- Why is regression not the best tool for solving classification problems?  
- What is the Bayes classifier? 
- What is its form in binary classification, K-class classification and in (binary) classification with an imbalanced loss?  
- What are generative and discriminative classifiers? What are their advantages and disadvantages?

# Lecture Content

## 01_Intro
- Supervised Learning notation (p24, 25)
	- Design matrix: rows ($x_{1?}$) are individual observations, columns ($x_{?1}$) are observations of one particular variable $\rightarrow$ the i-th observation is represented as $x_i$ 
- Comparing / evaluating prediction methods: (p29-30)
	- loss function ($L(y,\hat{y})$): How much to penalize *one* incorrect prediction 
		- 0/1 loss / squared loss
	- Risk ($R(\hat{y}(x)$) ): The expected loss of a procedure given unseen data. estimated using average loss of test examples (unbiased estimate)

![[01_Intro.pdf]]
## 02_Classification
- Choosing a good predictor $\rightarrow$ Minimize empirical risk based on chosen loss function(P.11-15)
	- Using the risk-minimizing procedure, the resulting risk is the **unpredictable error**, stemming from inherent noises in the data due to features that are unaccounted for rather than the model being used. 
	- **Bayes Classifier**: The classifier that minimizes the 0/1 loss risk, the resulting unpredictable error is called *Bayes Risk* (p.16-17)

|                                                           | Regression (Squared Loss)                                | Classification (0/1 Loss)                                                         |
| --------------------------------------------------------- | -------------------------------------------------------- | --------------------------------------------------------------------------------- |
| Best Predictor                                            | $f^*(x) = \mathbb{E}[Y=1\|X=x]$                          | Pick the most likely label : <br>$f^*(x)= argmax_{j\in\{0,...,k-1\}} P(Y=j\|X=x)$ |
| Unpredictable Error (risk of the best theoretical models) | $\mathbb{E}((Y-f^*(x))^2)$ <br>= $\mathbb{E}[var(Y\|X)]$ | $\mathbb{E}[min\{P(Y=0\|X), P(Y=1\|X)\}]$ (AKA Bayes Error, Binary case)          |


- Classification vs. Regression (P.18-19)
	- Regression: What is $\mathbb{E}[Y|X]$ ?
	- Classification: Is  $\mathbb{E}[Y|X]$  greater than a given boundary (based on loss) or not? 
- **Generative** vs. **Discriminative** Classifiers (p.20-)
	- <u>Discriminative</u>: What is the difference between class A and class B? (find decision boundary) (==Logistic regression, SVM, neural networks==)
	- <u>Generative</u>: Understand the underlying distribution within each category (what does class A look like?), and then calculating, given that category, how likely each output category is; combined with how likely that category is, we can compare which output is more likely. $\rightarrow$ One model for each class, the model can be used to generate new data points that resemble that category.  (==Naive Bayes, Linear Discriminant Analysis==)
![[02-Classification1-2026-02-21-15-26.pdf]]
## 3_Multiclass Classification
- We can also evaluated the risk of multi-class classifier using Bayes procedure (p.5)
- For K classes, there are K(K-1) possible mistakes. 
	- These can be represented as a **cost matrix C** of size $k\times k$, with the diagonals being correctly classified 
	- $\rightarrow$  $L_{01}$ = Loss when class 1 is mistakenly classified as class 0 (p.7)
