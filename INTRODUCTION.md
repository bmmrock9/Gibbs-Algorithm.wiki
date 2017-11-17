Gibbs Algorithm is for Sampling the where direct sampling techniques from the posterior is not possible.It is extremely useful for sampling multidimensional distributions.The basic problem of sampling is how to obtain samples from a probability distribution p(z).The beauty of Gibbs sampling is that it simpliﬁes a complex high-dimensional problem by breaking it down into simple, low-dimensional problems.Gibbs algorithm is basically based on MCMC(Markov Chain Monte Carlo) strategy, so we have to understand MCMC first.

**MCMC(Markov Chain Monte Carlo):**

MCMC is a general purpose technique for generating fair samples from a probability in high-dimensional space, using random numbers (dice) drawn from uniform probability in certain range.A Markov chain is designed to have π(x)being its stationary (or invariant) probability.


**Markov Chain**

Markov chain is a mathematical model for stochastic systems whose states, discrete or continuous, are governed by a transition probability. The current state in a Markov chain only depends on the most recent previous states, e.g. for a 1st order Markov chain
     
             xt|xt-1,.....,x0 ~ P(xt|xt-1,.....,x0) =P(xt|xt-1)

TheMarkovian property means “locality” in space or time, such as Markov random fields and Markov chain. Indeed, a discrete time Markov chain can be viewed as a special case of the Markov random fields (causal and 1-dimensional).
AMarkov chain is often denoted by (Ω, ν, K)for state space, initial and transition prob.


**Monte Carlo**

Monte Carlo is a small hillside town in Monaco (near Italy) with casino since 1865 like Los Vegas in the US. It was picked by a physicist Fermi (Italian born American) who was among the first using the sampling techniques in his effort building the first man made nuclear reactors in 1942.

****Markov Chain Monte Carlo****

MCMC is a general purpose technique for generating fair samples from a probability in high-dimensional space, using random numbers (dice) drawn from uniform probability in certain range.A Markov chain is designed to have π(x) being its stationary (or invariant) probability.



**Gibbs Sampling Requirements:**

The first requirement for the Gibbs sampler is the observ- able data. The observed data will be denoted Y. In the gen- eral case of the Gibbs sampler, the observed data remains constant throughout. Gibbs sampling requires a vector of parameters of interest that are initially unknown. These pa-rameters will be denoted by the vector . Nuisance parame- ters, , are also initially unknown. The goal of Gibbs sam- pling is to find estimates for the parameters of interest in order to determine how well the observable data fits the model of interest, and also whether or not data independent of the observed data fits the model described by the ob- served data.

Gibbs sampling requires an initial starting point for the pa- rameters. Then, one at a time, a value for each parameter of interest is sampled given values for the other parameters and data. Once all of the parameters of interest have been sam- pled, the nuisance parameters are sampled given the pa- rameters of interest and the observed data. At this point, the process is started over. The power of Gibbs sampling is that the joint distribution of the parameters will converge to the joint probability of the parameters given the observed data.
