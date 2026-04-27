- What is the goal of dimension reduction? How does each method achieve this goal?
- PCA: What is PCA? What are the principal components? What are the PC scores?
- What is the proportion of variance explained? What is a scree plot? How does one actually compute the principal components, and the dimension-reduced data set? 
- MDS: What is MDS? What is its relationship to PCA?
- Kernel PCA: What is it? What is its relationship to PCA?
- Isomap: What is Isomap? What is its relationship to MDS?
- Laplacian eigenmaps: What are they? What is the relationship to spectral clustering?
- Can you do each of these tasks, specifically, can you compute the dimension-reduced data set using the inner-product matrix or the covariance matrix? If so, how? What inputs are necessary for doing subtasks within each method, where they exist (e.g., computing principal component directions)? Again, how?
- Broadly, understanding how the different methods are related and how you would actually perform them.

---
## PCA
- Dimension reduction: 
	- Goal: Reduce the number of features but preserve as much information (variance explained) as possible 
		- $\rightarrow$ good for visualization, lowering computing cost 
	- Statistically, they are directions of maximum variances
- PCA:
	- Assuming the $X$ is centered
	- Intuition:
		- Find new, uncorrelated variables (Principal Components) that capture the maximum amount of variance in the data
		- **PC scores**: the new coordinates (feature-value) after projecting onto the principal components
		- **Proportion of variance explained (PVE)**: % of total variance explained by each PC
		- **Scree plot**: Graph showing the PVE of each PC, look for elbow to determine numbers of PC's to use. 
	- Definition:
		- First principal component direction of $X$: The unit vector $v_1 \in \mathbb{R}^n$ that maximizes the sample variance of $Xv_1$ , which is $\hat{\mathbb{V}}(Xv) = v^T \hat{\Sigma} v$ , compared to all other unit vectors. 
			- i.e  $v_1 =argmax_{||v||_2=1} v^T \hat{\Sigma} v$ 
			- The **amount of variance explained** by the first component is $d_1^2 \equiv \hat{\mathbb{V}}(Xv_1) = v_1^T \hat{\Sigma} v$ 
			- $Xv_1$ is the **First Principal Component Score** 
		- We can show that $v_1$ is just the top eigenvector (has the largest eigenvalue) of $\hat{\Sigma}$  (Spectral decomposition $\hat{\Sigma} = v_1^T D v_1$ ) and that $d_1^2$ is just its eigenvalue ($D_{11}$). 
		- The $k$-th principal component direction $\rightarrow$ the eigenvector with the $k$-th largest corresponding eigenvalue ($D_{kk}$) 
	- Alternative approach using SVD (without having to obtain $\hat{\Sigma}$ ):
		- Let $X = U \times \tilde{D} \times V^T$ (SVD)
			- $U$: Eigenvectors of $XX^T$
			- $\tilde{D}$ : Singular values of X (Diagonal), defined as the square-roots of the eigenvalues of $XX^T$. 
			- $V$: Eigenvectors of $\hat{\Sigma}$, the covariance matrix
		- PC1 score = $Xv_1 = u_1 \tilde{d}_{11}$ 
		  $\rightarrow$ PC score is determined by $U$ and $D$ , without needing to know the covariance matrix. This is useful for when $p>n$ (more features than observations), which makes the covariance matrix massive and inefficient. 
		- $d_1^1 = D_{11} = \frac{\tilde{D}_{11}^2}{n}$ 
		- Projection of $X$ onto $v_1$ : $Xv_1 v_1^T$ Map reduced dimension back to original p-dimensional space, essentially a reconstruction that can help with determining how much of the original $n \times p$ matrix is captured by PC1
		  $\rightarrow$ Expanding to $k$ eigenvectors, we can approximate $X$ by $XV_k V_k^T$ (i.e best rank k approximation), and see how different it is from X. 
## Kernel PCA
- Intuition: The regular PCA might not be effective in separating non-linear patterns. Instead, we first map features to a high-dimensional feature space, and then run PCA in the higher dimension.
- High level: Kernel converts distances to similarities (essentially obtaining $XX^T$ as $K$) $\rightarrow$ Performs PCA using SVD ([[#PCA]]) (obtain U and $\tilde{D}$ through eigendecomposing K) $\rightarrow$ Obtain PC scores $U \times \tilde{D} = U \times \sqrt{D}$  
- Notice that:
	- Given $X^T X$, we wouldn't be able to visualize the data, since $X^T X \in \mathbb{R}^{p \times p}$ 
	- But given the inner product matrix $XX^T \in \mathbb{R}^{n \times n}$ , it has the correct dimension (same as $W$ ), and thus can be used to visualize the data using PCA 
- Kernalizing PCA (RBF kernel, see [[Kernels]]):
	- Calculate the $n \times n$ matrix $K$, where $K_{ij} = exp(-\frac{||X_i - X_j||_2^2}{\gamma ^2})$   
		- Converts distances $X_i - X_j$ to **similarities**
		- $\gamma$ is a tuning parameter, representing the bandwidth (bigger $\gamma$ means that similarity drops off slowly)
		- The $n \times n$ matrix can therefore be thought of as "pairwise similarities" 
		- This plays a same role as $XX^T$ 
	- Calculate eigedecomposition $K = U \times D \times U^T$ 
		- use $U \times \sqrt{D}$ as PC scores (Look at the alternative approach for PCA) $\rightarrow$ Plot using the first two columns
## Multidimensional Scaling
- High level: Has access to $\Delta \in \mathbb{R}^{n \times n}$ $\rightarrow$ **recover inner products $B$** $\rightarrow$ Performs PCA using SVD ([[#PCA]]) (obtain U and $\tilde{D}$ through eigendecomposing K) 
- Instead of $XX^T$ (or $K$ , calculated using RBF kernel), we are given the **distances** $\Delta \in \mathbb{R}^{n \times n}$ , where
  $\Delta_{ij} = ||X_i - X_j||_2$ 
	- Non-identifiability, i.e invariant when performing: 
		- Translation: $x_i \leftarrow x_i + t$ 
		- Orthonormal transformation: $x_i \leftarrow Ox_i$ , where $O \in \mathbb{R}^{p \times p}$ satisfied $O^T O = I$ 
- Seek: A lower-dimension $z_1,...,z_n \in \mathbb{R}^k$ for some small $k$ such that $||z_i - z_j||_2 \approx \Delta_{ij}$ , without relying on $X$ or $XX^T$ 
- Procedure:
	1. Recover inner-product matrix $B = XX^T$ 
		- $A_{ij} = -\frac{1}{2} \Delta_{ij}^2 = B_{ij} - (B_{ii} + B_{jj})/2$  $\rightarrow$ Obtain $B$ 
		- $B = (I-M) A (I-M)$ $\rightarrow$ Double center over both columns and rows of A to recover B, where $M = \frac{1}{n}11^T$ 
	2. Performs PCA using SVD
- Advantage: the distance can be non-euclidean (eg. Isomap)

## Isometric Feature Mapping (Isomap)
- A way of **constructing a graph**, and then **defining the graph distance matrix**, $\Delta^{Isomap}_{ij}$ , so that the distance matrix can be used to perform MDS
	- Graph construction:
		- Connect $i$, $j$ if one is the other's $k$ nearest neighbor (KNN graph in [[clustering#Graphs]]), resulting in the edge $e = \{i,j\}$ 
		- Weight of the edge is $w_e = ||X_i - X_j ||_2$ 
	- Distance matrix:
		- $\Delta_{ij}^{Isomap} \equiv \text{ The shortest path from i to j on the graph}$
		  $= min_{Paths\ P \in E\ from\ i\ to\ j} \sum_{e \in P} w_e$      
	$\rightarrow$ With the distance matrix, perform MDS ([[#Multidimensional Scaling]])

## Laplacian Eigenmaps
- High level: We use the the second smallest eigenvector as a form of dimension reduction to just one dimension. 
- (no idea what this means) A more optimization-theoretic viewpoint of spectral embeddings ([[Clustering#Graphs#Clustering with graphs]])
- Objective: Obtain a 1D embedding (essentially compressing all $X_i$ , which might initially have p features, into a single real number, $f_i$ ) such that points that were close on the original graph are also close on the line. 
	- Optimization problem: Choose $f_i \forall i \in \{1,...,n\}$ to minimize $\sum_{i=1}^n \sum_{j=1}^n W_{ij}(f_i - f_j)^2$ (Similar to minimizing cost of a cut, just that instead of a binary +1 vs. -1 assignment to each observation, we allow a real number) ^laplacianprob
	- Additional constraints to facilitate solving:
		- $\sum_{i=1}^n f_i^2 = 1$ (make $f$ a unit vector)
		- $\sum_{i=1}^n f_i = 0$ (center $f$)
	- This is the exact same as solving for the ideal cut in Laplacian, before we threshold and assign groups ([[Clustering#^spectralclustering]]), which is the second smallest eigenvector of the laplacian 
- (More general, aka can be higher dimension) Algorithm:
	1. Build graph $\rightarrow$ Find Laplacian
	2. Compute bottom $k$ eigenvectors as embeddings
	3. Visualize using V 