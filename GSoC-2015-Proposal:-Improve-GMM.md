# GSoC 2015 Proposal: Improve GMM

**Name** Wei Xue

**Email** xuewei4d@gmail.com

**IRC** WeiXue

**Github** xuewei4d

**Blog** http://xuewei4d.github.io

## Programming Skills
I am a PhD student in School of Computing and Information Sciences, Florida International University, US. My main research interests are Machine Learning, Text Mining. I have passed several machine learning related courses in class Machine Learning, Graphical Models, Computer Vision. I also received certifications of two MOOC courses, [Convex Optimization](http://online.stanford.edu/course/convex-optimization-winter-2014), [Machine Learning Techniques](https://www.coursera.org/course/ntumltwo). In these course projects, I used Python and Matlab to solve convex optimization problems and implemented prototypes of Bagging, AdaBoost, CART, RandomForest and Neural Networks. I have been using Python as my primary programming language for 3 years. In the research projects, I programmed crawlers to collect user comments from travel websites, processed text data with scikit-learn, and built topic models with C++. I also have experience of implementing Gibbs sampling for Dirichlet process Gaussian mixture models on Matlab.

## Project Proposal
### Abstract
Current GMM, VBGMM and DPGMM implementations in scikit-learn have many problems. They suffer from interface incompatibility, potential bugs and poor testing. In this project, I propose to clean up APIs of GMM, re-implement VBGMM and DPGMM based on well-known literature, and pass various test cases. 

### Motivation
Gaussian mixture model (GMM) is a popular unsupervised clustering method. GMM corresponds a linear combination of limited Gaussian distributions to represent the probability distribution of observations. In the classic GMM, with the prefix number of Gaussian component, several parameters should be estimated from the training data, including means, covariances and the coefficients in the linear combination. It extends K-means clustering by soft-assignment. Expectation Maximization (EM) is usually used to infer the parameters. Variational inference generalize EM method by fully Bayesian estimation in M-step. GMM using variational Bayesian inference is named VBGMM. On the other hand, Dirichlet process Gaussian mixture model (DPGMM) allows an infinite mixture of Gaussian distributions. It could be approximated by truncated stick-breaking representations, and estimated by truncated variational inference.

In scikit-learn, GMM, VBGMM and DPGMM are all implemented. However, their source code suffers from several problems. 

* Incompatible Interface
    - [Issue 2473 Bug: GMM ``score()`` returns an array, not a value](https://github.com/scikit-learn/scikit-learn/issues/2473)  ```GMM.score``` returns the per-sample likelihood, where as other models return the sum of likelihood.
    - [Issue 3813 log-responsibilities in GMM](https://github.com/scikit-learn/scikit-learn/issues/3813)  ```GMM.score_samples``` returns exponentiated log-responsibility which has possibility of precision loss and overflow.
* Potential bugs
    - [Issue 2454 Scaling kills DPGMM ](https://github.com/scikit-learn/scikit-learn/issues/2454) DPGMM and VBGMM returns incorrect parameter estimations even with simple toy data.
    - [Issue 1764 DPGMM - _update_concentrations fail implementation](https://github.com/scikit-learn/scikit-learn/issues/1764) A bug when updating gamma_, although fixed.
    - [Issue 4267 Density doesn't normalize in VBGMM and DPGMM](https://github.com/scikit-learn/scikit-learn/issues/4267) The ```score_samples``` method of GMM, VBGMM and DPGMM return the probability density at given values, however the integration of these values does not equal to 1.
    - [Issue 1637 dpgmm sample not working](https://github.com/scikit-learn/scikit-learn/issues/1637)
* Documentation
    - [VBGMM DPGMM derivation](http://scikit-learn.org/dev/modules/dp-derivation.html#the-updates) The derivations in these pages are not consistent with the text book [9].
* Testing
    - It seems VBGMM and DPGMM are not tested comprehensively.

### Theory and Implementation

#### Mathematical Derivations
PRML book [9] gives detailed updating equations for Gaussian mixture models and variational inferences for GMM, although some steps of updating parameters of Normal-Wishart distributions are skipped. Blei's paper [11] gives variational inference steps for Dirichlet process mixtures for exponential distributions. Although Gaussian distribution is one of exponential distributions, detailed updating functions should be derived. Existing implementations have three types of covariance matrices to be estimated, ```spherical```, ```tied```, and ```full```. In this step, I will represent detailed updating equations for all types of models and keep notation clean and consistent.

#### Cleaning GMM API
GMM has inconsistent interface to other components of scikit-learn. In this step, I will fix [Issue 2473](https://github.com/scikit-learn/scikit-learn/issues/2473) and [Issue 3813](https://github.com/scikit-learn/scikit-learn/issues/3813). 

#### Implementing VBGMM
In GMM, the parameters are estimated using EM method. In each iterations, E-step optimize the the mixture weights of linear combinations in a Bayesian way, M-step uses maximum likelihood to estimate the parameters of all Gaussian distributions, means and precision matrices. In variational Bayesian inference, M-step is generalized to a full Bayesian way, where means and precision matrices are governed by Gaussian-Wishart distribution. In this step, I will follow the standard mathematical derivations, Chapter 10 in PRML[9].

#### Implementing DPGMM
DPGMM is another mixture models, which uses Dirichlet process as a nonparametric prior of the distribution parameters. It is more flexible than GMM, since the number of components could vary according to the data. The simplest way to infer DPGMM is Monte-Carlo Markov chain (MCMC), but it is generally slow to converge. In Blei's paper [11], truncated variational inference is proposed which has better convergence time. In this step, I will implement the variational inference following Blei's paper [11].

#### Testing
As [Issue 2454](https://github.com/scikit-learn/scikit-learn/issues/2454) pointed out, there are some potential bugs in current implementation. It cannot pass the toy tests. The test cases seems even not done for VBGMM and DPGMM. The testing cases will be comprehensive, and focus on the following aspects. Several IPython Notebook will be demonstrated as well.

* Interface coherence 
* Correctness
* Numerical stability 
* Speed

### Time line
* Week 1 (May 25 - May 31) : Mathematical Derivation
* Week 2, 3 (Jun 1 - Jun 14) : Cleaning GMM
* Week 4, 5 (Jun 15 - Jun 28) : Implementing VBGMM and Testing
* Week 6, 7 (Jun 29 - July 12) : Implementing VBGMM, DPGMM and Testing
* Week 8, 9 (July 13 - July 26) : Implementing DPGMM and Testing
* Week 10, 11 (July 27 - Aug 9) : Testing
* Week 12 (Aug 10 - Aug 16) : Documentation

## References
1. [Issue 1637 dpgmm sample not working](https://github.com/scikit-learn/scikit-learn/issues/1637)
2. [Issue 1764 DPGMM - _update_concentrations fail implementation](https://github.com/scikit-learn/scikit-learn/issues/1764)
3. [Issue 2473 Bug: GMM ``score()`` returns an array, not a value](https://github.com/scikit-learn/scikit-learn/issues/2473)
4. [Issue 2454 Scaling kills DPGMM ](https://github.com/scikit-learn/scikit-learn/issues/2454)
5. [Issue 3813 log-responsibilities in GMM](https://github.com/scikit-learn/scikit-learn/issues/3813)
6. [Issue 4202 GMM and score_samples(X) back to probabilities](https://github.com/scikit-learn/scikit-learn/issues/4202)
7. [Issue 4267 Density doesn't normalize in VBGMM and DPGMM](https://github.com/scikit-learn/scikit-learn/issues/4267)
8. [VBGMM DPGMM derivation](http://scikit-learn.org/dev/modules/dp-derivation.html#the-updates)
9. Bishop, Christopher M. Pattern recognition and machine learning. Vol. 4. No. 4. New York: springer, 2006.
10. Murphy, Kevin P. Machine learning: a probabilistic perspective. MIT press, 2012.
11. Blei, David M., and Michael I. Jordan. "Variational inference for Dirichlet process mixtures." Bayesian analysis 1.1 (2006): 121-143.

## Past Work
* [[MRG + 1] Deprecate estimator_params in RFE and RFECV](https://github.com/scikit-learn/scikit-learn/pull/4368)
* [[MRG + 1] Friendly error on KNeighbors(n_neighbors=0 or not convertible to int)](https://github.com/scikit-learn/scikit-learn/pull/4312)
* [[MRG] implement balanced_accuracy_score](https://github.com/scikit-learn/scikit-learn/pull/4300)