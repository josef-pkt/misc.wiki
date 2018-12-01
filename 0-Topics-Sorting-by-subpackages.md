# 0 Topics Sorting by subpackages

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
