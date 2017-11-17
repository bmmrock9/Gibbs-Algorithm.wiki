Steps in Gibbs sampling are..

Formally, the algorithm proceeds as follows, where θ consists of k blocks θ1,θ2,...,θk: at iteration (t)

Draw θ(t+1) 1 from p(θ1|θ(t) 2 ,θ(t) 3 ,...,θ(t) k )

Draw θ(t+1) 2 from p(θ2|θ(t+1) 1 ,θ(t) 3 ,...,θ(t) k )..

This completes one iteration of the Gibbs sampler, thereby producing one draw θ(t+1); the above process is then repeated many times

The distribution p(θ1|θ(t) 2 ,θ(t) 3 ,...,θ(t) k ) is known as the full conditional distribution of θ1 Set (x0,y0) to some starting value. 

Sample x1 ∼p(x|y0), that is, from the conditional distribution X |Y =y0. 
	
        Current state: (x1,y0) 

Sample y1 ∼p(y|x1), that is, from the conditional distribution Y |X =x1. 
	
        Current state: (x1,y1) 

Sample x2 ∼p(x|y1), that is, from the conditional distribution X |Y =y1.
	
        Current state: (x2,y1) 

Sample y2 ∼p(y|x2), that is, from the conditional distribution Y |X =x2.
	
        Current state: (x2,y2) . . . 
Repeat iterations 1 and 2, M times 

**Properties Of Gibbs Sampling**

While Gibbs sampling can be an effective means of deter- mining common motif patterns, it is important to keep in mind some of its properties in order to ensure proper use and analysis of results. The Gibbs sampler requires relatively large sets (on the order of 15 or more sequences) for weakly conserved patterns to reach statistical significance. Gibbs sampling is a heuristic and not an exhaustive search, so you are not guaranteed to reach an optimal value. How- ever, the sampling approach allows motif detection to move away from locally optimal solutions unlike expectation maximization approaches. In order for motifs to be detected, the user must specify an estimate for the width of the motifs, and how many motifs should be detected for the algorithm to perform the best. Gibbs sampling allows the user to view sub optimal results which may in themselves be meaningful. This approach is fast and sensitive, generally finding an optimized local alignment model for N sequences in N-linear time.
