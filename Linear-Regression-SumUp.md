## This the study notes of linear regression/multi linear regression
 
For a single variable, the linear regression can be written as y=Mx+ C. We usually use least squared method to get the value of M and C. This page has the math details of calculating the value: [Math behind LSM](https://brownmath.com/stat/leastsq.htm#FindNocalc).

Assumptions for Linear Regression:

* Linear relationship
* Multivariate normality
* No or little multicollinearity
* No auto-correlation
* Homoscedasticity

When we see a curve line, we could either fitting using Linear Regression(use log transformation) or fitting using Polynomial Regression(something like Y = b0 + b1*X + b2*X² + ….). But in real world, if try to fit a single Polynomial Regression, it will tend to overfit and the computation of such a model will be very high. Lasso and Ridge Regression comes to penalize the magnitude of coefficients (b0,b1,b2,…,bn). 

In lasso we penalize the absolute value of the coefficients and in ridge we penalize the square of the coefficients. This process is called regularization.