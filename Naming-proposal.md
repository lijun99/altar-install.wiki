I will roughly separate the whole code to two groups, one is bayesian; and another is mcmc. 

## Bayesian 
Bayesian defines the Bayes' theorem, constructing the posterior distribution from prior and likelihood distributions.     

![img](http://latex.codecogs.com/svg.latex?P%28%5Ctheta%7Cd%29%20%3D%20P%28%5Ctheta%29%20P%28d%7C%5Ctheta%29)

Bayesian has three components

 - Prior or PriorEnsemble : 
 - Likelihood  
 - Posterior 

Likelihood has additional components 

![img](http://latex.codecogs.com/svg.latex?P%28d%7C%5Ctheta%29%20%3D%20%5Cexp%5B-%5Cfrac12%7Cd-G%28%5Ctheta%29%7C%5ET%5Csigma_%5Cchi%5E%7B-1%7D%20%7Cd-G%28%5Ctheta%29%7C%5D)

 - forwardModel _d_<sub>pred</sub> = _G_(_m_)
 - coVariance _\sigma_