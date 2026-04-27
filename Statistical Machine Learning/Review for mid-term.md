- No detailed calculation, coding, or proof in exam, difficulty looks like sample problems (but longer)
- Conceptual understanding of everything until random forest
- Bring:
	- brain
	- writing implement
	- One hand-written double-sided A4

### Recap
- Ensemble classifiers: multiple classifier voting
- One type of ensemble classifier: ==Boosting==
### Boosting
- How to estimate the classifiers in the ensemble
	- Change training samples with every iteration to force the next classifier to focus on the weak points of the previous classifier. 
- How much should we value each new classifier
	- If a classifier is more accurate, give more weight $\rightarrow$ weight of classifier b is $\alpha_b = log\frac{1-e_b}{e_b}$ 
	- where $e_b$ is the weighted error (based on weight of observation) of the classifier 
Gradient Boosting (!Not in scope for midterm!)
- Ensemble of regression models
- Fit a simple mean tree model, then continuous fit new tree to residuals. 
### Bagging
- Fit models over a collection of ==bootstrap samples==. 
- The models fitted using the bootstrapped samples vote to decide on the class of a new observation
### Random Forest
- Limit the features that can be used for each step $\rightarrow$ highly varied trees
- Out of bag error estimation: Use data points that were not chosen for a specific bootstrap sample to test model $\rightarrow$ Out-of-bag MSE

