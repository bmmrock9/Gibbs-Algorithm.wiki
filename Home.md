Welcome to the Gibbs-Algorithm wiki!

**Abstract:**

Gibbs sampler becomes extremely popular statistical tool now a days for both applied and theoretical work.Here in this article we simply gives how and why Gibbs sampler works.Also we will provide the sample code with different research article related to the Gibbs sampler. We will discuss some important applications of it.

**Introduction**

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

**History:**

Gibbs sampling is named after the physicist Josiah Willard Gibbs, in reference to an analogy between the sampling algorithm and statistical physics. The algorithm was described by brothers Stuart and Donald Geman in 1984, some eight decades after the death of Gibbs.In its basic version, Gibbs sampling is a special case of the Metropolis–Hastings algorithm. However, in its extended versions (see below), it can be considered a general framework for sampling from a large set of variables by sampling each variable (or in some cases, each group of variables) in turn, and can incorporate the Metropolis–Hastings algorithm (or more sophisticated methods such as slice sampling, adaptive rejection sampling and adaptive rejection Metropolis algorithms) to implement one or more of the sampling steps.
Gibbs sampling is applicable when the joint distribution is not known explicitly or is difficult to sample from directly, but the conditional distribution of each variable is known and is easy (or at least, easier) to sample from. The Gibbs sampling algorithm generates an instance from the distribution of each variable in turn, conditional on the current values of the other variables. It can be shown (see, for example, Gelman et al. 1995) that the sequence of samples constitutes a Markov chain, and the stationary distribution of that Markov chain is just the sought-after joint distribution.

Gibbs sampling is particularly well-adapted to sampling the posterior distribution of a Bayesian network, since Bayesian networks are typically specified as a collection of conditional distributions.

**Algorithm:**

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

**Example:**

A very good sample selection model is explained in below link with a suitable numerical and proper explanation. 

http://www.computer-services.e.u-tokyo.ac.jp/p/cemano/research/DP/documents/coe-f-167.pdf


**Applications:**

**Common Applications of Gibbs sampling: **

Basically Gibbs sampling can be used to sample in a situation where you know the distribution of some given parameters but you want the marginal inference.

**Application in Medicine:**

In following link i am providing and link of article where applications of Gibbs sampling in medicine is explained in detail.They have reviewed the gibbs sampling, involving longitudinal, spatial, covariate measurement and survival models. Applications in immunology, pharmacology, transplantation, cancer screening, industrial epidemiology and genetic epidemiology are discussed.

http://www.jstor.org/stable/2346065

**Application in Bioinformatics:**

In the postgenomics era, high-throughput experiments are routine procedures in biomedical research. Gibbs sampling is well suited for conducting inference on these high-throughput data. We will discuss two of the most successful Gibbs sampling applications: haplotype inference and microarray bicluster analysis.

Single-nucleotide polymorphisms (SNPs) in the genome may help map complex disease genes and influence drug response. However, high-throughput SNP geno-typing and analysis is inefficient and error prone. Usually, a set of closely linked loci has a limited collection of genotypes called haplotypes. Given a population of observed multilocus phenotypes, inferring each individual’s haplotype is more informative and robust. The two variables involved here are the population haplo-type frequencies 0 and the assigned haplotype pairs Z = ((zn, z12),… , (zn1, zn2)) that are compatible with the observed phenotypes. Gibbs sampler can converge on the stationary distribution of the two variables by iteratively updating the two variables in turn conditional on the other. Stephens et al. (2001) use the collapsed Gibbs sampler by iteratively picking an individual at random and updating his/her haplotype on the basis of the haplotype assignments of all other people. This method could be too computationally intensive when the number of SNPs in linked loci is too large. Niu et al. (2002) adopt the partition ligation strategy by dividing the long loci into small blocks, performing haplotype inference on each, and finally ligating the short haplotypes together.

Over the last 8 years, microarray experiments have become the standard procedure to profile the genome-level gene expressions. After microarray data are collected over a large number of biological samples or experimental conditions, clustering analysis can be conducted to find group of genes or conditions with similar expression profiles. When the number of samples or conditions is very large, often, only a subset of genes over a subset of conditions forms a tight enough cluster. Deciding the genes and conditions assigned to such a bicluster can be achieved by Gibbs sampling. Sheng et al. (2003) first discretize the expression values, randomly assign initial genes and conditions to a bicluster, then update genes and clusters in turn. With fixed conditions in the bicluster, every gene i is reassigned on the basis of whether its expression profile under the clustered conditions is similar to the expression profiles of other genes in the bicluster. With fixed genes in the bicluster, every condition j is reassigned on the basis of whether the expression profile of clustered genes under condition j is similar to those under all other conditions in the bicluster. Wu et al. (2004) use a Gibbs sampler that aims to find a bicluster with the largest number of genes whose expression profiles pass a similarity threshold under at least a certain number of conditions. Each sampling iteration removes a condition i in the bicluster, scores each nonclustered condition by counting the number of genes with similar expression profiles if the condition is added to the bicluster, and samples a new condition to the bicluster on the basis of this score. Both methods identify one bicluster at a time, and multiple biclusters can be detected by iteratively masking out the expression values assigned to a converged bicluster.

**Multiple Alignment Using Gibbs Sampling:** 

One application of Gibbs sampling useful in computational molecular biology is the detection and alignment of locally conserved regions (motifs) in sequences of amino acids or nucleic acids assuming no prior information in the patterns or motifs (Thompson et al., 2003; Neuwald et al., 1995; Lawrence et al., 1993). Gibbs sampling strategies claim to be fast and sensitive, avoiding the problem that EM Algorithms fall into as far as getting trapped by local optima. As an example, a set of 29 DNA sequences have been provided. These sequences contain sequences necessary for recogni- tion by erythroid transcription factors, most notably a six nucleotide GATA binding site.

**Discussion**

**Landmark Research in Gibbs Algorithm**

1. Smith, A. F., & Roberts, G. O. (1993). Bayesian computation via the Gibbs sampler and related Markov chain Monte Carlo methods. Journal of the Royal Statistical Society. Series B (Methodological), 3-23.

2. http://opensiuc.lib.siu.edu/cgi/viewcontent.cgi?article=1020&context=epse_pubs "High Performance Gibbs Sampling for IRT Models Using Row-Wise Decomposition"

3.Yanyan Sheng,1 William S. Welling,2 and Michelle M. Zhu2 " A GPU-Based Gibbs Sampler for a Unidimensional IRT Model " International Scholarly Research Notices Volume 2014 (2014), Article ID 368149, 11 pages

**Resources**

Allot of things about gibbs sampling has been explained very well in the wikipedia page 

https://en.wikipedia.org/wiki/Gibbs_sampling 

other important resources about Gibbs sampling are....

https://www.youtube.com/watch?v=a_08GKWHFWo&t=52s (Well Defined vedio of basics of Gibbs Sampling)

For a good understanding of Gibbs algorithm it is very important to understand markov chain monte carlo algorithm which is explained in below link properly please refer.

https://www.youtube.com/watch?v=vTUwEu53uzs 

**Python Code for Gibbs Sampler**

import random,math
 
def gibbs(N=50000,thin=1000):
   
 x=0

    y=0

    print "Iter  x  y"

    for i in range(N):

        for j in range(thin):

            x=random.gammavariate(3,1.0/(y*y+4))

            y=random.gauss(1.0/(x+1),1.0/math.sqrt(2*x+2))

        print i,x,y
 
gibbs()

**C Code for Gibbs sampler**

#include <stdio.h>

#include <math.h>

#include <stdlib.h>

#include <gsl/gsl_rng.h>

#include <gsl/gsl_randist.h>
 
void main()

{

  int N=50000;

  int thin=1000;

  int i,j;

  gsl_rng *r = gsl_rng_alloc(gsl_rng_mt19937);

  double x=0;

  double y=0;

  printf("Iter x y\n");

  for (i=0;i<N;i++) {

    for (j=0;j<thin;j++) {

      x=gsl_ran_gamma(r,3.0,1.0/(y*y+4));

      y=1.0/(x+1)+gsl_ran_gaussian(r,1.0/sqrt(2*x+2));

    }

    printf("%d %f %f\n",i,x,y);

  }

}

**Java Code**

import java.util.*;

import cern.jet.random.tdouble.*;

import cern.jet.random.tdouble.engine.*;
 
class Gibbs

{
 
    public static void main(String[] arg)

    {

    int N=50000;

    int thin=1000;

    DoubleRandomEngine rngEngine=new DoubleMersenneTwister(new Date());

    Normal rngN=new Normal(0.0,1.0,rngEngine);

    Gamma rngG=new Gamma(1.0,1.0,rngEngine);

    double x=0;

    double y=0;

    System.out.println("Iter x y");

    for (int i=0;i<N;i++) {

        for (int j=0;j<thin;j++) {

        x=rngG.nextDouble(3.0,y*y+4);

        y=rngN.nextDouble(1.0/(x+1),1.0/Math.sqrt(2*x+2));

        }

        System.out.println(i+" "+x+" "+y);

    }

    }
 
}

**References**

1. https://en.wikipedia.org/wiki/Gibbs_sampling

2. https://en.wikipedia.org/wiki/Metropolis%E2%80%93Hastings_algorithm

3. Youtube.com

4. Chib, S., & Greenberg, E. (1995). Understanding the metropolis-hastings algorithm. The american statistician, 49(4), 327-335.

5. Elementary uses of the gibbs sampler, Applications to the medical screening test by Eric A. Suess, Christopher. M phraser
