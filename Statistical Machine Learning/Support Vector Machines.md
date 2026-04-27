# Concept Questions

- What are hyperplane classifiers?
- The general idea of a maximum margin classifier (hard-margin).
- The idea of the soft-margin SVM (when we allow some points to enter the margin).
- The general role of the d ifferent parts of the optimization problem statement.
- The effect of changing the parameter C, especially on bias/variance and the number of points that influence the boundary. Other ways of interpreting C (and its relation to mis-classification error).
- The slack variables, and their values at optimum.
- Multi-class SVMs, and generally constructing multi-class classifiers from binary ones.
- The hinge-loss and the general idea of using upper bounds for the 0-1 loss.

# Lecture Content
## Support Vector Machine
- Data is linearly separable $\rightarrow$ Hard margin: 
	- draw a line through the middle such that it has the largest distance ($\beta_0+x_i^T\beta$)  to the closest point (the distance is called **margin** $\rightarrow$ SVM is called "maximum margin classifier")
	- Optimization problem: Maximize M, subject to $\sum\beta_j^2 = 1$ , such that $y_i(\beta_0+x_i^T\beta) \geq M\ \forall i$  
- When data is **not** linearly separable $\rightarrow$ Soft margin:
	- Allow for slackness (misclassification)
	- Optimization problem: Maximize $M$, subject to
		- $\sum\beta_j^2 = 1$
		- $\epsilon_i \geq 0$ , $\sum\epsilon_i \leq C$ , 
			- $\epsilon_i$ = 0 if outside of correct margin, $\epsilon_i \in (0,1)$ if inside margin, $\epsilon_i > 1$ if outside of wrong boundary
			- ==$C$ is the total amount of slackness tolerated== (Tune using cross-validation)
		- $y_i(\beta_0+x_i^T\beta) \geq M(1-\epsilon_i) \ \forall i$  
	- $C \uparrow$ $\rightarrow$ High slackness tolerated, high bias low variance 
	- $C \downarrow$ $\rightarrow$ Low slackness tolerated, low bias high variance 

## Comparing SVM with Logistic and LDA - Assumptions needed

|                      | LDA                                                                                                      | Logistic                                                                      | SVM                |
| -------------------- | -------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ------------------ |
| Level of assumptions | Groups are in "clumps", with each clump having Gaussian distribution (Conditional Gaussian distribution) | Requires less assumption, only that the log odds can be modeled by $X^T\beta$ | Fewest assumptions |
## Multiclass SVM
- One-versus-all classification: 
	- Fit K SVMS (One SVM for class i vs. all others, $\forall i \in {1,2,...,K}$ )
	- Choose the class whose SVM has the largest margin $\beta_0K + X^T\beta_k$ 
- One-versus-one classification:
	- Fit (K choose 2) classifiers (Compare each class with every other class)
	- Let all the classifiers vote

## Non-linear SVM４
- Transform $x$ values to obtain more dimension (Eg. a linear 2D boundary is a non-linear 1D boundary) $\rightarrow$ [[Kernels]]
## Hinge Loss
 - An alternative way of writing SVM optimization problem is to ==minimize hinge loss + Ridge penalty==: 
	 - $min_\beta\sum_{i=1}^n(1-y_i(x_i^T\beta+\beta_0))_{+}+\frac{\lambda}{2}||\beta||^2_2$  
	 - Hinge loss for an observation: $(1-y_i(x_i^T\beta+\beta_0))_{+}$
		 - Note that $y_i \in \{-1, 1\}$  
		 - Predict $1$ if $x_i^T\beta+\beta_0 > 0$ , $-1$ otherwise 
		 - $|x_i^T\beta+\beta_0|$ can be seen as the distance to the decision boundary, 1 if the observation falls on the margin.
		 - Therefore:
			 - If classification is correct: $y_i(x_i^T\beta+\beta_0) > 0$ 
				 - If outside of margin (very strong correctness): $L_{hinge} = 0$ 
				 - If within margin (weaker correctness): $L_{hinge} = 1-y_i(x_i^T\beta+\beta_0)$ , note that in this case $0 < L_{hinge} < 1$ 
			 - If classification is incorrect: $y_i(x_i^T\beta+\beta_0) < 0$ 
				 - $L_{hinge} = 1 + |x_i^T\beta+\beta_0|$
				 - Note that $1<L_{hinge}$ , and the loss becomes greater as the distance to the decision boundary becomes greater (on the wrong side)
 - Note that **Hinge Loss** is convex and an upper bound of **0/1 loss** $\rightarrow$ Minimizing hinge loss also minimizes 0/1 loss, which is good because it is easier to compute (due to convexity) 
 
	