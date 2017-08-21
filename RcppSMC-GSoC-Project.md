# RcppSMC GSoC Project

The [RcppSMC](https://cran.r-project.org/package=RcppSMC) package provides access to the sequential Monte Carlo template class ([Johansen, 2009](https://www.jstatsoft.org/article/view/v030i06)) through R. The aim of the RcppSMC 2017 Google Summer of Code [project](https://github.com/rstats-gsoc/gsoc2017/wiki/RcppSMC) is to develop and enhance the existing package. This page describes the progress made during GSoC.

**Student**:

[Leah South](https://acems.org.au/our-people/leah-south)

**Mentors**:

[Adam Johansen](http://go.warwick.ac.uk/amjohansen/) and
[Dirk Eddelbuettel](http://dirk.eddelbuettel.com/)

**Host organisation**:

The R Project for Statistical Computing

**Acknowledgements:**

Thank you Adam and Dirk for giving me the chance to work on this exciting project. I have learnt a lot from both of you, especially on open source projects, C++ and particle filtering methods. I really appreciate the time you've spent explaining new concepts to me and discussing implementation details with me. I would also like to thank my PhD supervisor [Chris Drovandi](http://staff.qut.edu.au/staff/drovandi/) for supporting and encouraging my involvement in GSoC and for valuable discussions around adaptive SMC methods which are implemented here.

## Background

Sequential Monte Carlo (SMC) methods use importance sampling and resampling steps to sample from a sequence of distributions. A common application of SMC is in signal processing, where SMC algorithms known as particle filters can be used to solve filtering problems. More recently, SMC methods have been used to perform inference in the context of static models. SMC can represent a powerful alternative to Markov chain Monte Carlo (MCMC) in this context because it is naturally adaptive, capable of sampling from complex and multimodal targets, and provides an estimate of the normalizing constant as a byproduct of the method.

The SMC template class (SMCTC) of Johansen (2009) provides a library in C++ for general SMC methods. This library offers a single framework for easy implementation of SMC algorithms including particle filters and the more complex SMC samplers of Del Moral, Doucet and Jasra (2006). In 2012, Dirk Eddelbuettel and Adam Johansen developed RcppSMC, which provides access to SMCTC through R.

Prior to GSoC, RcppSMC provided a general library for SMC methods and contained three particle filtering examples. Some of the goals that were achieved during GSoC were
* Making it easier for users to adapt parameters based on the population of particles, a major benefit of SMC over standard MCMC
* Providing an estimate of the normalizing constant, which is useful both for Bayesian model choice and for pseudo-marginal methods where particle filters can be used to estimate the likelihood
* Updating the packaging and interface by using Rcpp attributes
* Vectorizing some of the algorithm internals to take advantage of the parallelisable nature of SMC
* Adding examples which demonstrate how the library can be used to perform inference on static models and how particle marginal Metropolis Hastings can be applied within the library.


## Progress

Details on the progress made during GSoC, including links to issue tickets and pull requests, are given below.

Changes to the library:
* Switched to population level objects (\ghpr{2} and \ghpr{3}). This change was done early on as it affects many parts of the library.
* Switching to Rcpp attributes and automatic RNGscope (\ghpr{2}, \ghpr{4} and \ghpr{5}). 
* Added multiple normalizing constant estimators (\ghpr{7}).
* Added a framework for additional algorithm parameters and adaptation (\ghit{16} and \ghpr{19}).
* Added common adaptation methods for static Bayesian models (\ghit{17} and \ghpr{20}).

Additional examples:
* Added an example of SMC for static Bayesian models (\ghit{9} and \ghpr{10}). Data annealing SMC, likelihood annealing SMC and likelihood annealing SMC with adapted parameters were all implemented for this example. 
* Added an example of particle marginal Metropolis Hastings which could not have been implemented with the previous library (\ghit{11} and \ghpr{13}).

## Future work

**_This section is not completed yet_**

Some substantial developments which are planned for this package are to:

* _Adding a general example for multi-dimensional linear Gaussian models. Competing SMC algorithms can be compared to results from the Kalman filter and from the fully adapted auxiliary particle filter._
* Increased documentation: vignettes and potentially a journal article for JSS
* Ancestral lines
* Iterated auxiliary particle filter (more general than APF)
* Generalize the examples
* Vectorise more of the code and allow for whole population initialization and move functions.

These plans are also reflected in the package TODO list.

## References

**_This section is not completed yet_**

