- What is clustering and how does it compare to classification?
- k-means: What does it try to accomplish? What does it minimize? How does it work?
- k-medoids: How does it differ from k-means and what advantages might it have?
- Hierarchical clustering: How does it differ from k-means? How do we interpret dendrograms? How do the different linkages work? What are the relative advantages? What kinds of situations might each linkage perform well in? How do we interpret the cuts of single/complete linkage?
- Graph clustering: What does it mean to cluster a graph? Given a graph, what are reasonable ways to cluster a graph?
- The graph Laplacian matrix: What is it? How do we construct it? What properties does it have? Why (at least roughly) are its eigenvectors useful (how do they look in simple examples)?
- Spectral clustering: What is it? What are its advantages over k-means? What is its relationship to graph clustering? What is the spectral clustering algorithm for k = 2 clusters and for k > 2 clusters.
- Mixture models: What are they? Why/how are they used in clustering? How do they relate to k-means as a method for clustering? Given a mixture model, how do we compute the probability that a particular point came from a particular cluster?

---

## Clustering 
- Clustering basics: 
	- Definition: Divide data into groups such that points in the same group are more similar than points outside of the same groups.
	- Purpose: summary of data, discover new insights about data structure, help with prediction, active learning
	- Different from classification: Labelled (known groups) vs. unlabelled (unknown and undefined groups)
	- Notations:
		- Observations: $X_1, ..., X_n$ 
		- Dissimilarities: $d(X_i, X_j)$
		- \# of clusters: $K$ (chosen)
		- Function that assigns observations to cluster k: $C$ 
	- Measurement of "good" cluster:
		- Within-cluster scatter: $W = \frac{1}{2} \sum_{k=1}^K \frac{1}{n_k} \sum_{C(i)=k, C(j) = k} d_{ij}$ , i.e the average pair-wise distance of points in the same cluster $\rightarrow$ smaller is better
			$\rightarrow$ Cannot just obtain the best $C$ by minimizing $W$, as there are A LOT of possible assignments 
			$\rightarrow$ Utilize greedy algorithms
		- Within-cluster variation (rewriting $W$ as distance to mean of the cluster) $\sum_{k=1}^K \sum_{C(i)=k}||X_i- \bar{X}_k||_2^2$  $\rightarrow$ Small is better
		  $\rightarrow$ Alternate perspective: Seek centers ($c_k = \bar{X_k}$) AND the clustering method $C$ that minimizes $\sum_{k=1}^K \sum_{C(i)=k}||X_i- c_k||_2^2$   $\rightarrow$ How to minimize over both?
- K-means clustering algorithm (minimizes over both conditions iteratively)
	- Minimizes  $\sum_{k=1}^K \sum_{C(i)=k}||X_i- c_k||_2^2$ (within-cluster variation) over both $C$ and $c_k$, $k \in {1,2,...,K}$ 
	- Procedure:
		1. Initial guess of $c_1, ..., c_K$ 
		2. Minimize over $C$ : Assign $X_i$ to the closest $c_k$ 
		3. Minimize over $c_k$: Recalculate cluster center using $c_k = \bar{X}_k$ 
		4. Repeat 2-3 until the within-cluster variation no longer changes
	- Properties:
		- Pros:
			- Each iteration decreases the within-clustervariation
			- Always converges, regardless of initial guess
		- Cons:
			- Final clustering depends on initial guess $\rightarrow$ Typically run multiple times with different initial guesses; then choose the clustering with the smallest final within-cluster variation
			- Greedy, not exhaustive. Not guarantee that the resulting cluster is the global minimum for within-cluster variation
			- Cannot use other, non-euclidean, measures of dissimilarity
			- Cluster centers are not interpretable (just an average, not an actual point.) $\rightarrow$ addressed using k-medoids
			- Cannot handle nested clusters $\rightarrow$ Addressed using hierarchical clustering
			- bad a finding non-spherical clusters 
- K-medoids clustering algorithm
	- Similar to K-means, but in step 3, it chooses $c_k$ to be the point $X_i$ within the cluster that has the minimum distances to all other points ($\sum_{C(j)=k}||X_j-X_i||_2^2$) 
	- Properties:
		- The centers are actual points, hence more meaningful (we can say "This observation is the representation of this cluster")
		- Results in higher within-cluster variation
		- Computationally harder due to medoid computation
- Hierarchical clustering 
	- Different from K-means in that:
		- No random starts (deterministic)
		- Describes all levels of clustering 
		- Gives nested clusters as $K$ increases (i.e when we compare the resulting clusters of $K=5$ vs $K=10$, the two clusters using K-mean might be completely unrelated; whereas the we can be sure that the top levels of the two clusters from hierarchical clustering will be the same)
	- Types of algorithms - Agglomerative vs. Divisive
		- Bottom-up (merge groups, with each point starting as their own group) $\rightarrow$ **Agglomerative** (main focus)
		- Top-down (Split groups into 2 continuously, with all points starting as one cluster) $\rightarrow$ Divisive
	- Dendrogram
		- Height of a node shows the dissimilarity between the two daughter nodes
			![[dendrogram_example.png]]
		- Making a dendrogram:
			1. Start from bottom (singleton, each point is its own cluster)
			2. Recursively merge groups with the smallest dissimilarities $d_{ij}$ 
			   $\rightarrow$ How do we determine the dissimilarities $d_{ij}$ between groups? (Linkages)
	- Linkages: $d(G,H)$ 
		- Single Linkage: The smallest dissimilarity between two points, one in each group $d_{single}(G, H) = min_{i\in G, j \in H} d_{ij}$ 
		- Complete Linkage: The biggest dissimilarity between two points, one in each group $d_{complete}(G, H) = max_{i\in G, j \in H} d_{ij}$  
		- Average Linkage: Average dissimilarity over all the pairs of points in opposite groups $d_{average}(G, H) = \frac{1}{n_G \cdot n_H} \sum_{i\in G, j \in H} d_{ij}$ 
		- Centroid Linkage: Distance between group averages
		  $d_{centroid}(G, H) = ||\hat{X}_G - \hat{X}_H||_2$  
		- Minimax Linkage: The smallest radius that covers all points within two clusters using any point from the two clusters as the center (similar to K-medoids clustering)
		  $d_{minimax}(G,H) = min_{i\in G\cup H}r(X_i, G \cup H)$   
			

| Linkage / Property                                                                                                                                          | Single                                                                                                      | Complete                                                                                                                                                                  | Average                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Centroid                                                | Minimax                                                                         |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------------------------------- |
| **Dendrogram cut height ($h$) interpretation**<br>$\rightarrow$ The internal clusters all have within-cluster $d$ of less than $h$                          | For every point $X_i$, there is at least another point $X_j$ within the same cluster with $d_{ij} \leq 0.9$ | For every point $X_i$, its distance with all other points $X_j$ within the same cluster have $d_{ij} \leq 0.9$                                                            | Hard to interpret                                                                                                                                                                                                                                                                                                                                                                                                                                                          | Not possible                                            | Each point $X_i$ satisfies $d_{ic} \leq h$ ($X_c$ is the center of the cluster) |
| **Operates on dissimilarities $d_{ij}$** <br>$\rightarrow$ accomodates non-euclidean space                                                                  | V                                                                                                           | V                                                                                                                                                                         | V                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |                                                         |                                                                                 |
| **No inversions when run with agglomerative (bottom-up) clustering** <br>$\rightarrow$ i.e height of a parent is always higher than height of its daughters | V<br>                                                                                                       | V                                                                                                                                                                         | V                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | Inversion possible!![[inverse_dendrogram.png]] | V                                                                               |
| Shortcomings                                                                                                                                                | Chaining (easy to cross thin bridges), cluster is spread-out                                                | Crowding<br>(Clusters are compact but not far apart from each other)<br>$\rightarrow$ Point might be closer to a point in another cluster than a point in its own cluster | 1. Hard to interpret cuts<br>2. Clustering results change with monotone increasing transformation<br>(Eg.<br>Let the pair-wise distances in cluster 1 and 2 be:<br>$D_1 = \{1, 4, 5\}$<br>$D_2 = \{2, 2, 2\}$ <br>we would choose cluster 2 (average distance 2 > 3.33)<br>However, let $h$ be a monotone increasing function such that:<br>$h(D_1) = \{1, 201, 202\}$<br>$h(D_2) = \{200, 200, 200\}$ we would now choose cluster 1. (average distance 134.6 > 200)) <br> | Cluster results change with monotone transformation     |                                                                                 |
- Both K-mean and Hierarchical clusterings are **hard** clustering (no overlaps) . They are also not statistical.

## Mixture Model
- Idea: Soft cluster, seek $P(z_i = cluster\ a | x_i)$  and $P(z_i = cluster\ b | x_i)$  ...etc. Rather than assigning one cluster.
- Model the density of the data as a mixture of simple distributions (Mixture Model):
  $f(x) = \sum_{k=1}^K \lambda_k f_k(x)$ 
	- $f_k$: simple distributions
	- $\lambda_k$ : mixture weights
	- $K$: number of mixture components
- Sampling from a mixture model:
	1. Draw $Z \in \{1,...,K\}$ , with $P(Z=k) = \lambda_k$ 
	2. Draw a sample from the simple distribution $f_k$
	$\rightarrow$ LOTP: $f(x) = \sum_{k=1}^K P(Z=k) f(x|Z=k) = \sum_{k=1}^K \lambda_k f_k(x)$  
- Gaussian Mixture Models: 
	- Simple distributions are all multivariate Gaussian
	- $f(x) = \sum_{k=1}^K \lambda_k \phi(x; \mu_k, \Sigma_k)$ 
	- Parameters: $(\mu_k, \Sigma_k)$  and $\lambda_k$  $\forall k\in\{1,...,K\}$ 
		- $\Sigma_k \lambda_k = 1$
		- $\Sigma_k$ is positive-semidefinite (all eigenvalues are all non-negative)
	- Soft clustering procedure: 
		- $P(Z=i|X=x) = \frac{f_i(x)\lambda_i}{\sum_k f_k(x)\lambda_k}$ 
		- $\lambda_i \uparrow$  $\rightarrow$ $P\ \uparrow$ 
		- $f_i(x)$ $\rightarrow$ $P\ \uparrow$ 
	- Estimating the parameters
		- Issue: 
			- We don't know $Z_i$ (clustering assignment) $\rightarrow$ Cannot estimate parameters using QDA
			- We don't know parameters $\rightarrow$ Cannot calculate soft clustering
		- Solution: Expectation-Maximization 
			1. E-step: Treat parameters as known $\rightarrow$ Update $Z_i$ 
			   $\mathbb{P}(Z_i=k|X_i) = \frac{\lambda_k \phi(X_i; \mu_k, \Sigma_k)}{\sum_{j=1}^K \lambda_j \phi(X_i; \mu_j, \Sigma_j)}$ 
			2. M-step: Treat $Z_i$ as known $\rightarrow$ Update (estimate) parameters
			   $\hat{\lambda_k} = \frac{\sum_{i=1}^n P(Z_i=k|X_i)}{n}$ 
			   $\hat{\mu}_k = \frac{\sum_{i=1}^n P(Z_i=k|X_i)X_i}{\sum_{i=1}^nP(Z_i=k|X_i)}$ 
			   and update covariance matrix
			- Procedures: Initialize parameters randomly (in this sense, similar to K-mean) $\rightarrow$ Soft cluster to update $Z_i$ $\rightarrow$ Update parameters
## Graphs
### Building Graphs
- For this class: undirected and weighted graphs, i.e, each edge (between vertices $i$ and $j$) has weight $W_{ij}$ 
	- Nodes: data points
	- Weight of edges: similarity
- Building graphs:
	- **$\epsilon$ -neighborhood graph**: Unweighted, undirected 
		- connect every pair of points $(i,j)$ where $||X_i-X_j||_2 \leq \epsilon$ 
		- Tuning parameter: $\epsilon$ 
	  $\rightarrow$ similar to single linkage clustering (selecting $\epsilon$ is the same as selecting height of cut)
	- **K-nearest neighbor graph**: Unweighted, undirected
		- Connect points $(i, j)$ if $X_i$ or $X_j$ is the k-th nearest neighbor of the other.
		- Tuning parameter: $k$ (has a clearer effect on cluster size)
	- **Weighted Euclidean Distance graph**: weighted, undirected
		- $W_{ij} = exp(-||X_i-X_j||_2^2 / \sigma^2)$ for bandwidth $\sigma$ 
		- Tuning parameter: $\sigma$ 
		  $\rightarrow$ All points are connected, but most $W$ is 0 
### Clustering with graphs
- Clustering with graphs -- partition while cutting as few edges (or minimizing the weight of the edges cut), or minimize the cost of partition
	- $cut(A, B) = \sum_{i\in A, j\in B} W_{ij}$ 
	  $\rightarrow$ Could minimize easily by just cutting off a "whisker", but not useful
	  $\rightarrow$ Want to encourage big clusters
	- **Balanced Partitions**
		- $min_{\text{A, B of equal size}} cut(A, B)$ 
		  $\rightarrow$ solve using Spectral clustering algorithm (so we need to first understand graphs in terms of matrices and eigenvectors)
- Graphs as matrices:
	- **Adjacency matrix** $W_{n \times n}$ , where $W_{ij}$ is the weight of the node between point $i$ and $j$
	- **Degree matrix** $D_{n\times n}$: The sum of the weights connected to each node (diagonal)
	- **Cut Vectors**: For every partition $(A, B)$ , there is a vector $v_{AB}$, where the value is $+1$, $-1$ represents the cluster
	- $cut(A, B) = \sum_{i\in A, j\in B} W_{ij}$
	  $= \frac{1}{8}\sum_{i=1}^n \sum_{j=1}{n}W_{ij}(v_{AB}(i)-v_{AB}(j))^2$ 
	  $= \frac{1}{4} v_{AB}^T (D-W) v_{AB}$ 
	  $\rightarrow$ Finding a balanced cut is the same as finding $v$ that minimizes $v^T (D-W) v$ constrained on $\sum_{i=1}^n v(i)=0$ (balanced)
- **The graph laplacian**
	- $L = D-W$ 
	- Properties:
		- Symmetrical (both D and W are) and real-values $\rightarrow$ has eigendecomposition
		- Notice that $v = [1,1,...,1]^T$ is an eigenvector of $L$ with eigenvalue 0. 
		  $Lv = Dv-Wv = [0,0,...,0]^T$ 
		  $\rightarrow$ All other eigenvectors $v_j$ (due to orthogonality of eigenvectors of symmetric matrices) have to satisfy $v_j \times [1,1,...,1]^T = 0$ 
		  $\rightarrow$ $v_j$ is a cut vector that results in a balanced matrix (same number of elements with -1 as with 1) (but not really cuz we can't guarantee the numbers are +1 or -1. Continue reading...)
- **Spectral clustering:** ^spectralclustering
	- Essentially, we want to solve for $min_v v^T(D-W)v$ with the conditions
		-  $\sum_{i=1}^n v(i)=0$ (balanced)
		- and its entries are +1 or -1 
	- Focus on the first condition:  solution is simply the eigenvector with the second-smallest (after 0, which occurs when $v=[1, ...,1]^T$ ) eigenvalue, also called the Fiedler vector. (This solves the Laplacian Eigenmap optimization [[PCA, MDS, Laplacian Eigenmaps, Isomap, Kernel PCA#^laplacianprob]])
	- To classify (second condition), make entries +1 or -1, we take +1 if value > 0 and -1 if value $\leq 0$ . ==Are partitions still guaranteed to be balanced after this is applied?== 
- Algorithm:
	1. Build graph through any one of the three ways
	2. Construct Lapalcian matrix
	3. Find Fiedler vector
	4. Threshold entries to find clusters
- Clustering into $k$ clusters: 
	1. Build graph, construct Laplacian
	2. Find smallest $k$ eigenvectors $\{v_1, v_2,...,v_k\}$ , put them in matrix $V \in \mathbb{R}^{n \times k}$ (Called **spectral embedding**)
	3. Run k-means using the rows of $V$ as observations
	   $\rightarrow$ better than running k-means on original data accommodates non-spherical data clusters. 
   - Parameters:
	   - $K$: number of clusters (usually look for the first large gap in eigenvalues)
	   - Choice of similarity graph
		   - (if using KNN graph) choice of $k$ in KNN graph
- **Spectral Embedding:**
	- The $k$ smallest eigenvectors  $\{v_1, v_2,...,v_k\}$, $V \in \mathbb{R}^{n \times k}$ 
- Normalized Laplacian:
	- Divides each entry of the Laplacian by the square root of the degree product of the two corresponding nodes. 
	  $L_{normalized}(i,j) = \frac{L(i, j)}{\sqrt{d_i d_j}}$ 
	  $L_{normalized} = D^{\frac{-1}{2}} L D^{\frac{-1}{2}}$ 
	- Gives better clusters