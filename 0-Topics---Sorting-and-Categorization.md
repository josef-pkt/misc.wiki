# 0 Topics - Sorting and Categorization

How to I sort my bibliography, pdfs and printed papers?

## Main categories

### models by distribution

general articles

- GLM, LEF. discrete
- count models
- ...
- modified distributions
  - mixtures
  - truncation and censoring
  - ,,,


### estimators

- MLE
- QMLE
- GMM
- M-estimator
- ...

### models by response type

- continuous
- binary
- multinomial
- count
- proportion and rates
- simplex, compositional
- ... 


### models by structure of data

- cross-section (independent)
- time series
- longitudinal, panel
- multivariate, multi-equation
- ...


### modifier topics

(topics overlap)

- constraints
- penalization
- variable selection
- sieve, semi-parametric
- robust covariance (in which category are they supposed to go?)
- ...


### post estimation

- testing
- prediction
- margins

for each

- confidence intervals

### inference not model based (stats)

- hypothesis tests
- confidence intervals


### computational

- resampling
  - bootstrap
  - simulated
  - cross-validation
  - jacknife

- optimization
- linear algebra
- distributed and out of memory


### general theoretical background

- specification, score, conditional moment, ... tests
- ...

???

(for myself I don't sort by difficulty level)


## Some topics

not clear if or how they fit in a categorization

- treatment, IPW, imputation, double robust, ...
- endogeneity, IV, ...
- sample selection
- random effects, coefficients, "hierarchical"
- dispersion estimation (in which category should this go?)


## Statsmodels subpackages

- base
  - infrastructure including data handling, optimization
  - post-estimation, testing, ...
  - modifiers transformed, constrained, penalized

- tsa
  - stats, including hypothesis tests and descriptive
  - AR/ARIMA
  - VAR, multivariate
  - statespace

- regression
  - basic linear model
  - mixed effects, MixedLM
  - QuantileRegression
  - truncated, Tobit ???
  - sample selection, heckman ???

  see also

  - GLM/LEF

- discrete
  - binary
  - multinomial
  - discrete choice (structured multinomial)
  - count
  - limdep, truncated ???

  see also

  - GLM/LEF

- genmod
  - GLM
  - GEE
  - GAM
  - double exponential, dispersion

  see also

  - regression
  - discrete

- robust
  - RLM M-estimator, ...
  - ??? missing

  see also

  - QuantileRegression

- duration, survival
  - includes censored ?
  - Cox PH
  - Kaplan- Meier, non-parametric
  - ...
  - parametric: AFT, proportional hazard models
  - semi-parametric: Poisson, Binomial

- nonparametric
  - KDE
  - kernel regression

- GMM
  - ??? what goes here, 
  - basic estimator -> maybe `base`
  - IV including tests

- imputation
  - MICE
  - ...

- treatment
  - ...

- panel
  - basic
  - large fixed effects. absorb

- multivariate
  - principal component
  - canonical correlation
  - ??? any plans

- distribution
  - not much right now
  - ecdf

- emplike

- stats
  - by type of data
    - weightstats, continuous
    - proportion, rates, multinomial
    - variance, covariance
    - distribution, gof
  - multiple testing, comparison
  - anova
  - power and sample size
  - robust
  - ...

supporting 

- formula
- tools
- subsampling ??? bootstrap, permutation, cross-validation, monte-carlo


