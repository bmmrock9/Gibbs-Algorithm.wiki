Welcome to the Gibbs-Algorithm wiki!

**Abstract:**
Gibbs sampler becomes extremely popular statistical tool now a days for both applied and theoretical work.Here in this article we simply gives how and why Gibbs sampler works.Also we will provide the sample code with different research article related to the Gibbs sampler. We will discuss some important applications of it.

**Introduction**
Gibbs Algorithm is for Sampling the where direct sampling techniques from the posterior is not possible.It is extremely useful for sampling multidimensional distributions.The basic problem of sampling is how to obtain samples from a probability distribution p(z).The beauty of Gibbs sampling is that it simpliﬁes a complex high-dimensional problem by breaking it down into simple, low-dimensional problems.Gibbs algorithm is basically based on MCMC(Markov Chain Monte Carlo) strategy, so we have to understand MCMC first.

**Gibbs Sampling Requirements:**
The first requirement for the Gibbs sampler is the observ- able data. The observed data will be denoted Y. In the gen- eral case of the Gibbs sampler, the observed data remains constant throughout. Gibbs sampling requires a vector of parameters of interest that are initially unknown. These pa-rameters will be denoted by the vector . Nuisance parame- ters, , are also initially unknown. The goal of Gibbs sam- pling is to find estimates for the parameters of interest in order to determine how well the observable data fits the model of interest, and also whether or not data independent of the observed data fits the model described by the ob- served data.

Gibbs sampling requires an initial starting point for the pa- rameters. Then, one at a time, a value for each parameter of interest is sampled given values for the other parameters and data. Once all of the parameters of interest have been sam- pled, the nuisance parameters are sampled given the pa- rameters of interest and the observed data. At this point, the process is started over. The power of Gibbs sampling is that the joint distribution of the parameters will converge to the joint probability of the parameters given the observed data.

**History:**
Gibbs sampling is named after the physicist Josiah Willard Gibbs, in reference to an analogy between the sampling algorithm and statistical physics. The algorithm was described by brothers Stuart and Donald Geman in 1984, some eight decades after the death of Gibbs.In its basic version, Gibbs sampling is a special case of the Metropolis–Hastings algorithm. However, in its extended versions (see below), it can be considered a general framework for sampling from a large set of variables by sampling each variable (or in some cases, each group of variables) in turn, and can incorporate the Metropolis–Hastings algorithm (or more sophisticated methods such as slice sampling, adaptive rejection sampling and adaptive rejection Metropolis algorithms) to implement one or more of the sampling steps.
Gibbs sampling is applicable when the joint distribution is not known explicitly or is difficult to sample from directly, but the conditional distribution of each variable is known and is easy (or at least, easier) to sample from. The Gibbs sampling algorithm generates an instance from the distribution of each variable in turn, conditional on the current values of the other variables. It can be shown (see, for example, Gelman et al. 1995) that the sequence of samples constitutes a Markov chain, and the stationary distribution of that Markov chain is just the sought-after joint distribution.

Gibbs sampling is particularly well-adapted to sampling the posterior distribution of a Bayesian network, since Bayesian networks are typically specified as a collection of conditional distributions.

**Algorithm:**
Steps in Gibbs sampling are..
Formally, the algorithm proceeds as follows, where θ consists of k blocks θ1,θ2,...,θk: at iteration (t)
Draw θ(t+1) 1 from p(θ1|θ(t) 2 ,θ(t) 3 ,...,θ(t) k )
Draw θ(t+1) 2 from p(θ2|θ(t+1) 1 ,θ(t) 3 ,...,θ(t) k )
...
This completes one iteration of the Gibbs sampler, thereby producing one draw θ(t+1); the above process is then repeated many times
The distribution p(θ1|θ(t) 2 ,θ(t) 3 ,...,θ(t) k ) is known as the full conditional distribution of θ1
Set (x0,y0) to some starting value. 
Sample x1 ∼p(x|y0), that is, from the conditional distribution X |Y =y0. 
	Current state: (x1,y0) 
Sample y1 ∼p(y|x1), that is, from the conditional distribution Y |X =x1. 
	Current state: (x1,y1) 
2. Sample x2 ∼p(x|y1), that is, from the conditional distribution X |Y =y1.
	Current state: (x2,y1) 
Sample y2 ∼p(y|x2), that is, from the conditional distribution Y |X =x2.
	Current state: (x2,y2) . . . 
Repeat iterations 1 and 2, M times 

**Example:**
A very good sample selection model is explained in below link with a suitable numerical and proper explanation. 
http://www.computer-services.e.u-tokyo.ac.jp/p/cemano/research/DP/documents/coe-f-167.pdf


**Applications:**
Common Applications of Gibbs sampling: Basically Gibbs sampling can be used to sample in a situation where you know the distribution of some given parameters but you want the marginal inference.
Application in Medicine:
Application in Bioinformatics:
