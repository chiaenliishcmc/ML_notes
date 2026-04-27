- How do we validate procedures / carry out cross-validation? What are the common pitfalls and concerns?
	- Validation procedure:
		1. Split data into 80-20 (fitting-testing)
		2. Split fitting (80) into training-validation; or just use cross-validation (or out-of-bag errors if bootstrapping) on the fitting set
		3. Fit chosen model on the fitting set
		4. Use testing set to get accurate picture of the model (DO NOT TOUCH TESTING SET UNTIL THE FINAL STEP)
	- Cross-validation: 
		- High computational costs
		- Not immune to winner's curse (choosing a model that performed better in CV-error by chance)
		- Easy to forget to exclude the validation set when doing ANYTHING data-driven (including any sort of data-driven feature selection process, and obvsly the training)


- What are the advantages of the common machine learning algorithms? Briefly describe why they have these advantages.
	- 


- What effect does base rate imbalance in your classification problem have? What problems might it cause and how you might correct for these?
	- Base rate imbalance $\rightarrow$ if 90% is class 1, then a stupid model classifying everything as 1 would achieve 90% accuracy. 
	- Solutions: Downsampling / upsampling 
	- Look at false positive / false negative 
	
- How should one think about the tradeoff between bias and variance when tuning a model? How do we diagnose this from training and test error? How do we guess whether we need to be moving to a more biased or more flexible model?
	- Sample-size curves, model-complexity curves, regularization curves
	- Training-error << test-error $\rightarrow$ Overfit, variance problem, need more regularization (more biased)
	- Training error = test-error $\rightarrow$ Underfit, bias problem, need more flexibility 

- How can you actually increase/decrease the bias/variance for all the procedures you’re familiar with?
	- Get more data
	- Make more/better features
	- Use a more flexible model
	- Use a more regularized model
	