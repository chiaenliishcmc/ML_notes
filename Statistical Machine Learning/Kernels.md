# Concept Questions
- How do we build non-linear classifiers using linear classification methods with feature expansion?
- The idea of the kernel trick. Re-writing SVMs in terms of inner-products and replacing inner-products with kernels.
- What intuitively is the kernel doing? What do we gain by using kernels, and why is using kernels (typically) easier than using feature expansion?

# Lecture Concepts
## Feature Expansions
- Expanding on the optimization problem from [[Support Vector Machines]], given that we add quadratic features to tackle non-linear classification, the number of parameters to optimize over become over $p^2$ (where $p$ is the number of original features) $\rightarrow$ Can easily explode computationally as we add features. 
- Solution: **Kernelization** 

## Kernelization
- Since $\hat{\beta}$ can be written in terms of some linear combination of $x$, the distance from a point $x$ to the hyperplane can be written using the inner product of the features $x$ (P.17 of L9) 
	- $\rightarrow$ Implication: Optimize over $\alpha$ (係數 of the linear combination of $x$ that forms $\beta$ ) rather than $\beta$ 
- Kernel function: A function to directly compute inner products in high dimensional space without needing to form the high-dimensional vectors first. 
	- Linear kernel (the normal inner products) :  $K(x_i, x_{i'}) = \sum_{j=1}^px_{ij}x_{i'j}$ 
	- Polynomial Kernel (inner products of d-dimension) : $K(x_i, x_{i'}) =(1+\sum_{j=1}^px_{ij}x_{i'j})^d$ 
	- Radial Kernel (inner product of infinite-dimensions) :$K(x_i, x_{i'}) = exp(-\gamma\sum_{j=1}^p(x_{ij}-x_{i'j})^2)$ 
		- $\gamma$ is a tuning parameter

![[09_SVM_Kernels_Marked (1).pdf]]