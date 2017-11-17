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
