I will roughly separate the whole code to two groups, one is bayesian; and the other is mcmc. 

# Bayesian 
Bayesian describes the Bayes' theorem, constructing the posterior distribution from prior and likelihood distributions.     

![img](http://latex.codecogs.com/svg.latex?P%28%5Ctheta%7Cd%29%20%3D%20P%28%5Ctheta%29%20P%28d%7C%5Ctheta%29)

Bayesian has the following components and parameters: 
  
 - theta:  parameters x samples
 - prior: prior probability 
 - likelihood: likelihood probabilitiy 
 - posterior: posterior probability
 - beta: if we use intermediate Bayesian distribution in annealing process.   

Likelihood has additional components 

![img](http://latex.codecogs.com/svg.latex?P%28d%7C%5Ctheta%29%20%3D%20%5Cexp%5B-%5Cfrac12%7Cd-G%28%5Ctheta%29%7C%5ET%5Csigma_%5Cchi%5E%7B-1%7D%20%7Cd-G%28%5Ctheta%29%7C%5D)

 - forwardModel _d_<sub>pred</sub> = _G_(_&theta;_)
 - data : observations
 - coVariance _&sigma;<sub>d</sub>_ (data covariance) and _&sigma;<sub>p</sub>_ (if forward model sensitivity is considered)
 - Norm: distance function between observation _d_ and prediction _d<sub>pred</sub>_. We only consider L2 now since this is the only form to include covariance.  


I will treat Bayesian as a type of importance distribution. It contains the following methods/actions
 - generateSample: draw samples from prior distribution
 - verifySample: check validity of samples for ranged priors
 - calculateProbability: calculate prior, likelihood, and posterior probabilities
 - importanceWeight: we use likelihood as importance weight; so simply return likelihood probability.  
 - updateLikelihood: this is only used when we consider forward model sensitivity, and takes care of updating
  _&sigma;<sub>p</sub>_, and forward model parameters (Green's function), data if we choose to absorb the Cholesky decomposed _&sigma;<sub>&chi;</sub>_ into Green's function and observation.   

# MCMC
This is the framework of multi-level (with beta steps) MCMC for a generic importance distribution. It is also called as particle filtering. 

MCMC has the following components


- scheduler: annealing schedule, controls how beta varies, could be 
  - covScheduler, beta increases by a step determined by COV=1 and is currently used
  - constantScheduler, increase beta in N equal paces
  - constantLogScheduler, increase beta in N equal paces in log  

- sampler: sampling a given distribution (intermediate Bayesian distribution in each beta step), for Bayesian, this is a burn-in process to equilibrate the samples draw from one distribution (priors, or posterior from previous beta step) to another distribution (posterior for current beta step).   
  - Metropolis-Hastings (MH) sampler with fixed length of chains. 
  - Metropolis-Hastings (MH) sampler with varied length of chains: after a certain length, we check the correlation between initial samples and final samples. If they are de-correlated, we can stop the burn-in process. 
  - Modified MH sampler or other types of multi-stage samplers (e.g, reversible jump MCMC), propose-accept in two or more stages. In modified MH sampler, we first propose-accept based on prior; and then propose-accept based on the whole posterior probability.         
(When beta=1 is reached, and burn-in process is done, we can keep running sampler. Each sample generated (or collecting samples after certain number of jumps) presents a good sample pursuant to posterior distribution. Therefore, we could have more samples to generate PDF).    
  In sampler, I also make the proposal (jump) a selectable component, which could be
  - GaussianProposal, whose scale is given by a+bR (R the acceptance rate), as Sarah did.  
  - GaussianProposal, whose scale is given by exp[2.1(R-R*)] R* is the targeted acceptance rate (e.g., 0.234).  
  - Proposals considering gradient or Hessian information

- stat: records the statistics of sampling: invalid(out of range)/reject/acceptance (called as rejected/unlikely/accepted in 1.1; I would prefer to follow common Monte-Carlo notions to reserve reject for rejected proposals). 

- importance: which handles importance weight calculations, which could be used for COV scheduler, Gaussian Proposal, resampling

- resampler: resampling according to importance weight; various algorithms could be selected.     

- annealer: the main processor, mpiAnnealer and cudaAnnealer are its implementations. 

(I would prefer to use annealing or annealer for the beta process, as in simulated annealing. Tempering could mean another process, e.g, we run several ensembles of chains simultaneously and each ensemble with a different beta; after certain burn-in steps, we exchange ensembles using a Metropolis process, i.e, to swap samples from small betas to high betas and vice versa. I used this technique before, to simulate several sets of physical parameters in parallel. This method might be useful in Bayesian inversion as well: one benefit is to explore more parameter-space (e.g., larger proposal scales at smaller betas) and therefore to avoid converging to a local minimum.)     



