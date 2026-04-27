- What are neural networks?  What does it mean to “learn” features in a classifier? How do neural networks achieve this?  
- How do we represent classifiers (like neural networks) as networks? How do we interpret these networks?  
- How do we construct “deep” neural networks? Broadly, what are the different architecture choices we make when using a neural network classifier/regressor? 
- (At a very high-level) how do we train/fit neural networks?


---
## Motivation and Intuition
- Motivation: Address non-linear relationship through linear regression by constructing more features ($x \rightarrow \phi(x)$). Neural network, in particular, constructs features automatically from the data ($x \rightarrow \phi(x;\theta)$ ), where $\theta$ is the weight assigned to each feature.
- Estimating $\phi$: 
	- $\phi$ should not just be $x^T \theta$, which is a linear function of $x$ , this results in the same regression result as if we just used $x$
	- Use a non-linear function : $\phi_j(x;\theta) = g(x^T\theta_j)$ 
		- $g$ can be expit, ReLu, Sigmoid,...etc. 
		- Sigmoid ![[sigmoid_function.png]]
		- ReLu (often used for hidden layers) ![[relu_function.png]]
- The model: $y = \sum_{j=1}^{p'} w_j \theta(x;\theta_j, c_j)$ 
- We can add layers of features, such that each feature of a given layer is a non-linear transformation of the previous layer's features (i.e the **automatic feature engineering** mentioned previously) , before finally all the features in the final hidden layer are used to estimate the result $\rightarrow$ Feedforward neural networks
	- Depth: # of hidden layers
	- Width: # of nodes in each layer
	- Each edge (i.e "engineered feature") defines a $\theta_{j,k}$ (j and k are depth and width indices)
## Feedforward Neural Networks
- A single hidden layer with enough hidden units can approximate functions to any desired precision $\rightarrow$ Hard to find $\rightarrow$ Multiple layers is simpler
- Choices:
	- Depth: # of layers
	- Width: # of neurons per layer (can vary with layer)
	- Type of activation 
	- Connectivity (Fully connected)?
	- Loss function (what to optimize)
- Going last hidden layer nodes $h$ to final output
	- Continuous outcome $\rightarrow$ Linear function $w^T h + b$
	- Binary outcome $\rightarrow$ Logistic regression $P(Y=1|X)= \frac{1}{1+e^{-w^Th}}$ 
	- Multiple categories $\rightarrow$ Multinomial-logistic $P(Y=i|X) = \frac{e^{w_i^Th}}{\sum_j e^{w_j^Th}}$ 
- Fitting model
	- Determine the loss function $F(w)$ : Measure model performance ($w$ are the linear coefficients of all layers)
		- Eg. $F(w) = \sum_{i=1}^{n} (y_i - \hat{y}(x_i, w))^2$ 
	- Minimize it over $w$ (no closed-form solution) $\rightarrow$ Gradient Descent
## Gradient Descent
- Want to minimize $F(w)$ over $w \in \mathbb{R}^m$ , we
	1. Start at a point, say $w^{(t)}$ 
	2. Compute gradient at that point
	   $\nabla F(w^{(t)}) = (\frac{\partial F}{\partial w_1}, \frac{\partial F}{\partial w_2},..., \frac{\partial F}{\partial w_m})$ 
	   $\rightarrow$ Local direction of steepest increase. 
	   $\rightarrow$ To minimize F, we take a step in the opposite direction
	3. Choose step size $\eta$, update $w^{(t+1)} = w^{(t)} -  \eta \nabla F(w^{(t)})$ 
- Issue: Expensive calculation ($w$ can be extremely long with high depth and width)
  $\rightarrow$ Backpropagation
## Backpropagation
- Going forward in a neural net (simplified to 3 layers):
	1. $x = f(w)$ 
	2. $y = g(x)$
	3. $z = h(y)$
		$\rightarrow$ $z = h(g(f(w)))$
- Applying chain-rule, we have
  $\frac{\partial z}{\partial w} = \frac{\partial z}{\partial y}\frac{\partial y}{\partial x}\frac{\partial x}{\partial w}$ 
  $=h'(y)g'(x)f'(w)$ 

## Stochastic Gradient Descent
- Evaluating the gradient on all data points (i.e the loss function using all points) is expensive, so we consider: 
	- Evaluate on just one point $\rightarrow$ **Stochastic Gradient Descent**
	- Evaluate on a small group of points $\rightarrow$ **Batch Stochastic Gradient Descent**
## Current research focus
- What are neural networks good at representing?
- When/why do these networks overfit? (they are very flexible and can fit to random noises with 0 training error) How do we regularize?
- How to optimize in a way that is better than local search (gradient descent) that gives us the most useful weights? Especially with large datasets and networks.
## Regularization
- **Penalties**: Add penalty term for weights magnitude on loss function, 
	- Eg. $L_2$ Ridge penalties: 
	  i.e add $\lambda(||W^{(1)}||^2_2 + ||W^{(2)}||^2_2)$ (in the case of 2 layers) to loss function
	- $L_1$ would also work for sparse weights 
	$\rightarrow$ Called "Weight Decay"
- **Dropout**: Hide some nodes (or edges) at each iteration, then take average of many repetitions 
- **Data Augmentation**: Adding to training set and by  transforming existing training data by a little bit. This makes the training set bigger and also make the model robust (invariant) to the applied transformations.  (Eg. Add a slightly rotated 3 into the training data)

## Other Neural Networks Architectures
- Convolutional Neural Networks (CNN): Grid-like inputs $\rightarrow$ Reduce the number of parameters (beginning with grids) 
- Recurrent Neural Networks (RNN): sequential data
- Generative Adversarial Network (GAN): Want to generate realistic-looking images 
	1. Fix generator; train discriminator (which classifies real vs. cake)
	2. Fix discriminator; train generator (which generates images from random noise through a neuralnet) 
	- Issues: A phenomenon where the generated image is more confidently misclassified than the real image (correctly classified not as confidently) $\rightarrow$ Reaffirms the fact that NN is a black box. Although they perform extraordinarily well on tasks, they can be very brittle and fail dramatically 

## Unsupervised Learning with NN
- Either for the purpose of clustering or dimension reduction
- **Autoencoder**: 
	- Pretend that our inputs are also outputs $\rightarrow$ Go through the entire journey of a neural net $\rightarrow$ Hopefully ends up with the identify map (which is the input) ![[autoencoder.png]]
	- During the journey, we first decrease (encode/dimension reduction) the number of nodes in each layer, and then increase (decode) back to the initial number of nodes
	- The middle layer values the reduced features
	- Use-case: Dimension reduction, denoising, clustering (K-means, mixture models, graphs)
- **Variational Autoencoders: Generative Autoencoders**
	- Assume that the middle layer has a known distribution (eg. standard multivariate normal)
		- Generating $X$ in a latent variable framework
			1. Imagine there is a random vector $Z$ (the cluster) $\rightarrow$ 
			   Learning task: What is the distribution of Z
			2. Generate $X$ by first generating $z$ from the $Z$ distribution, then sample from the conditional distribution $X|Z=z$ 
			   Learning task: What is the distribution $X|Z$ ? 
	- How do we learn when only $X$ is observed?
		- $Z|X=x$ (Encoder)
		- $X|Z=z$ (Decoder)
		- Marginal: $Z$ 
		$\rightarrow$ Train parameters using neural nets

	- Purpose:
		- Represent X in a lower dimension
		- Generate new (artificial) sample points
	- Class-conditional VAE (TBD)







