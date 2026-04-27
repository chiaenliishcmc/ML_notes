- How do we project vectors on to other vectors? What are orthonormal matrices? What properties do they have?
- What are eigenvectors? What properties do they have? Why do they arise in data analysis (particularly, in MDS, PCA and spectral clustering)?
- What is the eigendecomposition of a matrix? What is the singular value decomposition of a matrix? How are they related?

---

# Notes (Not based on lecture)
- Projection of $v$ onto $u$: 
	- $proj_u(v)=\frac{u\cdot v}{||u||^2}u$
	- Component of $v$ that projects onto $u$ 
- Orthonormal matrix
	- Definition: A square matrix where all columns and rows are unit vectors; in addition, they are all perpendicular to each other (column-wise and row-wise).
- Eigenvectors & Eigenvalues
	- $Ax = \lambda x$ 
	- Intuition: For every square matrix $A$, there exists some vector $x$ for which if we multiply $A$by that vector, the result is just a scaled version of that vector. 
	- Data analysis usage:
		- Principal Component Analysis (PCA)(see [[PCA, MDS, Laplacian Eigenmaps, Isomap, Kernel PCA]]): Tells us the "direction" of the maximum variance, which is the eigenvector that corresponds to the biggest eigenvalue  (with the important specification that eigenvectors are **orthnormal**)
		- Multidimensional Scaling (MDS): 
			- Use eigenvectors to preserve the distances between points when shrinking them into lower dimensional maps
			- 1. Distance matrix $\rightarrow$ Similarity Matrix
			- 2. Eigenvector provides new coordinates in lower dimension
			- 3. Eigenvalues show how much "distance" information is preserved in each new coordinate
		- Spectral Clustering: 
			- (Come back)
	  -
- Eigendecomposition vs. SVD
	- Eigendecomposition:
		- Following the definition of Eigenvectors and values, we can break the ==square matrix== $A$ into 
			- $A = V\Lambda V^{-1}$ , where $\Lambda$ is a diagonal matrix of all the eigenvalues that correspond to each eigenvectors (column-wise in $V$)
		- If $A$ is symmetric, then this is called spectral decomposition.
	- Singular Vector Decomposition
		- Break a matrix (does not have to be square) $A$ into
			- $A = U\Sigma V^{T}$ 
			- $U$ and $V^{T}$ are left and right singular vectors respectively. They are both **orthonormal** 
			- $\Sigma$ is singular values (diagonal), they are squareroots of the eigenvalues of the square matrix $A^TA$
	- How are they related? 
		- If $A$ is a symmetric matrix (eg. covariance matrix), then they are the same
		