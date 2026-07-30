# ClinEst

> **Clin**ical Trial Statistical **Est**imation

<!-- badges: start -->
[![CRAN status](https://www.r-pkg.org/badges/version/clinest)](https://cran.r-project.org/package=clinest)
[![R-CMD-check](https://github.com/kiheunch/clinest/actions/workflows/R-CMD-check.yaml/badge.svg)](https://github.com/kiheunch/clinest/actions/workflows/R-CMD-check.yaml)
<!-- badges: end -->

**clinest** is a small, dependency-free collection of functions for calculating
results for clinical reporting. Each functions are designed to be found-one-and-done,
where the goal is to allow user to perform common statistical calculation without
worrying about entire package structure or its dependency.

Full-featured reporting frameworks are a good fit for organizations that adopt them end to end: once the whole pipeline speaks the same conventions, 
the framework carries a lot of weight. That commitment is what makes them pay off, and it is also what makes them a poor fit elsewhere.
If you work across several sponsors, their analysis conventions will differ, and a framework built around one set of conventions has to be 
worked around for the others. There is also a learning curve to absorb before any of it pays back, and keeping up with how individual updates
affect downstream is daunting, especially when you need to comeback to the analyses after years, be it DSMB review or information request.

**clinest** takes the other route. It drops into an existing workflow wherever it is needed, and it returns 
the result in plain sight instead of behind a modeling interface or fancy object class. Something you can casually remember
when needed, use a single function without affecting your entire workflow, and call it a day, while comfortable coming back to it years down the line.

Design choices are:

* Transparent. No class hierarchy to construct, no framework to adopt, so
  the return value fits into whatever workflow is already in place
* Simplicity. Dependencies are limited to base R and default-installation packages
* Methodological. Functions should be chosen by intended methodology,
  not available function that shares the similar name. Functions are documented
  with corresponding literature and compared SAS and the established R implementations,
  so the results can be defended and reproduced
* Scrutiny. Unintended coercion and unexpected input are
  are carefully managed instead of producing a plausible-looking number

---

## Installation

Install the development version from GitHub:

```r
# install.packages("remotes")
remotes::install_github("kiheunch/clinest")
```

Once published to CRAN, install with:

```r
install.packages("clinest")
```

---

## `calc_poolmi()`: pool multiple imputation results by Rubin's rules

Pools estimates and standard errors across imputed datasets, numerically
consistent with SAS `PROC MIANALYZE` and R `mice`. The per-imputation results
can come from any model, and getting them there takes no multiple imputation
framework. Supply them as vectors, or as columns of a stacked data frame with
one row per imputation.

This is the pattern most analysts already work in: fit a model across a list of
imputed datasets, stack the results into one data frame, pool. Two
degrees-of-freedom methods are supported:

| `df` argument | Method | Approximates |
|---|---|---|
| `"1987"` (default) | Rubin (1987) | SAS `PROC MIANALYZE` default |
| `"1999"` | Barnard & Rubin (1999) | R `mice::pool()`, or `PROC MIANALYZE` with EDF |

```r
library(clinest)

# Vectors of estimates and standard errors across 5 imputed datasets
calc_poolmi(est = c(-2.57, -2.11, -1.85, -2.07, -2.13),
            se  = c( 1.05,  0.91,  0.92,  0.85,  0.90))
#>   pool.est   pool.se     lower      upper      p.val
#> 1   -2.146 0.9717592 -4.055013 -0.2369871 0.02765002

# Or stacked into a data frame, one row per imputation
imp_result <- data.frame(
  IMPNO = 1:5,
  est   = c(-2.57, -2.11, -1.85, -2.07, -2.13),
  SE    = c( 1.05,  0.91,  0.92,  0.85,  0.90)
)

calc_poolmi(est = "est", se = "SE", data = imp_result)
#>   pool.est   pool.se     lower      upper      p.val
#> 1   -2.146 0.9717592 -4.055013 -0.2369871 0.02765002
```

### Pooling results from independently fitted models

In practice the estimates come from a model fitted once per imputed dataset.
Assume `admi` is a stacked, multiply imputed analysis dataset, one row per
subject per visit, with `IMPNO` identifying the imputation. Split it into one
data frame per imputation:

```r
admi_list <- split(admi, admi$IMPNO)
```

Fit the same model within each imputation and keep the estimate and standard
error for the effect of interest. Mixed models are the usual choice for
longitudinal endpoints; `lm()` keeps the example short:

```r
model_results <- do.call(rbind, lapply(admi_list, function(dat) {
  wk24  <- subset(dat, AVISIT == "Week 24")
  coefs <- summary(lm(CHG ~ BASE + TRTP, data = wk24))$coefficients
  data.frame(est = coefs["TRTPDrug", "Estimate"],
             SE  = coefs["TRTPDrug", "Std. Error"])
}))
```

`model_results` now holds one row per imputation, ready to pool:

```r
calc_poolmi(est = "est", se = "SE", data = model_results)
```

The pattern holds for any model, mixed models included, as long as each
imputation-specific fit supplies an estimate and its standard error. The
vignette works through the full example, cross-checks the result against
`mice::pool()`, and shows the equivalent `PROC MIANALYZE` calls.

**References:**

- Rubin, D.B. (1987). *Multiple Imputation for Nonresponse in Surveys*. Wiley.
- Barnard, J. and Rubin, D.B. (1999). Small-sample degrees of freedom with
  multiple imputation. *Biometrika*, 86(4), 948-955.

---

## Function Reference

| Function | Description |
|---|---|
| `calc_poolmi()` | Pool estimates across imputations by Rubin's rules |

More estimators are coming, each keeping the same contract: numbers in, one row
of estimate, confidence interval, and p-value out.

---

## License

MIT © Ki Heun Chung
