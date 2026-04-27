# Concept Questions
- What are decision trees, and how do we use them for regression or classification?
- Be familiar with the basic procedure of fitting and cross-validating them, as well as evaluating them on a point. (You do not need to know the precise details of pruning)
- In classification trees, how do we estimate class probabilities? How do we decide where to split? What do the different purity criteria (Gini, Misclassification error etc.) help us with and how? 
- What characteristics to they have that we like? What characteristics do they have that we dislike?
- How do they behave in terms of bias/variance? How does this depend on the tree depth?
- How do decision trees treat categorical variables? What concerns might you have?

# Lecture Concepts

## Decision Trees
- Key idea: Partition feature space, within each feature space use a simple predictor to decide class $\rightarrow$ Flexible, non-linear
	- Use *regression* to decide space outcome (take average of points in the space)
	- Use *classification* to decide space outcome (take mode of point labels in the space)
- Method of partitioning feature space or "growing trees"
	- ==CART== algorithm: a greedy method that selects the next split that minimizes misclassification error (Formal mathematical definition in P.7 of first slide 11)
	  $\rightarrow$ Uses misclassification error as measure of purity
- Other measures of purity:
	- Misclassification error
	- Gini index :
		- $Gini(R_j)=\sum_{k=1}^K\hat{p}_k(R_j)(1-\hat{p}_k(R_j))$ 
		- Pick split that minimizes $n_{R_1}Gini(R_1)+n_{R_2}Gini(R_2)$  
	- Entropy, variance,...etc.
- ==CART Pruning==: After getting a big tree by splitting repeatedly, we collapse leaves into parent nodes. 
	- Optimization problem: Find $T$ to minimize $C_\alpha(T) = \sum_{j=1}^{|T|}n_{R_j}[1-\hat{p}_{c_j}(R_j)] + \alpha |T|$ 
	- $n_{R_j}[1-\hat{p}_{c_j}(R_j)]$  :Total number of misclassifications in leaf $j$ (total of |T| leaves)
	- $\alpha |T|$ : Penalty on complexity (based on number of leaves in the given tree)
	- $\rightarrow$ $\alpha$ determines tree complexity (bigger value yields simpler tree) and can be selected by cross-validation
## Downside
- Predictive power is usually not optimal due to high variance (a change in an initial split changes all subsequent splits due to greedy nature)
- f we grow really small trees (decision stumps) to reduce variance, the result is high bias. 
- $\rightarrow$ A good solution: Grow multiple small trees ([[Boosting]])
- 
![[11_Trees_Boosting_Marked (1).pdf]]