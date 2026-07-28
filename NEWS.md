# clinest 0.1.0

* Initial release.
* `calc_poolmi()` pools estimates and standard errors across imputed datasets
  by Rubin's rules, taking them as vectors or as columns of a stacked data
  frame. Degrees of freedom follow either Rubin (1987), the SAS `PROC MIANALYZE`
  default, or Barnard and Rubin (1999), matching `mice::pool()`.
