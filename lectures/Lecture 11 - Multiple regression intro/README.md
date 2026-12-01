## Lecture 11: Multiple regression--introduction

## What you should know and be able to do:

* Know for what purposes a *multiple regression* is useful.
* 
* Explain (intuitively) how OLS is used to calculate multiple regression intercept and slopes.

* Interpret the least squares intercept and slopes from a multiple regression.
  
* Explain (intuitively) what it means to hold ``other variables constant'' via a multiple regression.

* Understand the differences between R-squared and *Adjusted R-squared*.
  
* Be able to explain why a slope coefficient changes after additional explanatory variables are added to the regression equation. In the case of k=2, use the omitted variable bias (OVB) formula to do this.
  
* Explain what a *semi-partial correlation coefficient* is and how it can be used to find the incremental predictive power of an explanatory variable.

* Explain the difference between a *partial correlation coefficient* and a semi-partial correlation coefficient.
  
* Use regression output to conduct significance tests for slope coefficients.
  
## Stata commands:

| Stata command/function | Description |
|---|---|
| `regress y x1 x2 x3` | Least squares regression with three explanatory variables  |
| `estimates store name1` | Store regression estimates under the name "name1" |
| `etable` | Collect stored estimates into a formatted table (see many options) |
| `coefplot` | Visually display coefficient estimates side by side (user-written command) |
| `regress y c.x1##c.x1` | Notation for including a quadratic function of x1 |
| `pcorr y x1 x2 x3` | Obtain partial and semi-partial correlations (and squared versions) |

## Other resources:

Agresti chapters 10-11

Gershenson, S. and S. B. Holt (2015). Gender Gaps in High School Students' Homework Time. *Educational Researcher* 44(8): 432-441. Available [here](https://journals.sagepub.com/doi/full/10.3102/0013189X15616123)


<!---
* x&#772; for x-bar
* &pi; for pi
* p&#770; for p-hat
* &mu; for mu
* &sigma; for sigma
* H<sub>0</sub> to use subscript
--->
