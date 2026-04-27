## After getting data
(EDA)
- Figure out variable types, distributions, relationships
	- Dimension of data, variables, and observations  $\rightarrow$ constrains choice of method
	- Variable types: factors, dates, numeric, geographic locations (eg. might want to encode and latitude or longitude)
	- Variable distribution (Graphs): # of factor levels, imbalance, skewness, bimodal? (mixture)
	- Simple relationship between variables (eg. covariance matrix)
	-  Plot univariate, bivariate distributions / conditional plots (different classes), check temporal or spatial structure $\rightarrow$ informs modeling and guides feature extraction
	
- Any issues? Outliers, missing data, inconsistent coding
	- These problems are things that are either addressed and/or reported
	- Outliers: Not well-defined, defining them as points that aren't well fit by a model can be dangerous
		- Case 1: Fixable (typos, alternate NaN coding, special events)
		- Case 2: Can be treated as missing data
		- Case 3: Model might be poorly specified
	- Missing data: 
		- Remove whole observation $\leftarrow$ If missingness **is not informative** (if it is then removing might be biasing the sample)
		- Imputation: Need to be cautious if, after imputing, the prediction error decreases. 
