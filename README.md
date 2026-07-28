# ClinEst

> **Clin**ical Trial Statistical **Est**imation

<!-- badges: start -->
[![CRAN status](https://www.r-pkg.org/badges/version/clinest)](https://cran.r-project.org/package=clinest)
[![R-CMD-check](https://github.com/kiheunch/clinest/actions/workflows/R-CMD-check.yaml/badge.svg)](https://github.com/kiheunch/clinest/actions/workflows/R-CMD-check.yaml)
<!-- badges: end -->

**clinest** is a small, dependency-free collection of statistical estimators for
clinical reporting. Each function takes numbers that are already in hand
(estimates, standard errors, counts) and returns a plain data frame with the
point estimate, its confidence interval, and a p-value. That is the entire
contract.

Full-featured frameworks earn their keep once an organization commits to the
ecosystem end to end. Short of that commitment they are overhead, and every one
of them charges a learning curve up front. Analysis conventions also differ by
organization, and bending to several sponsors' standards at once is usually
infeasible, or gets done halfway. **clinest** takes the other route. It drops
into an existing workflow wherever it is needed, and it leaves the estimator in
plain sight instead of behind a modeling interface.

Four rules keep it that way:

* Plain functions. No class hierarchy to construct, no framework to adopt, so
  the return value fits into whatever workflow is already in place
* Dependencies limited to base R and default-installation packages
* Every estimator documented down to the variant and cross-checked against SAS
  and the established R implementations, so the results can be defended and
  reproduced
* Input checks that mean something. Unintended coercion and unexpected input
  stop at the door rather than flowing through to the output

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
