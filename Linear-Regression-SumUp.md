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

Below is an image to help better understand the R2:
![R square](https://en.wikipedia.org/wiki/Coefficient_of_determination#/media/File:Coefficient_of_Determination.svg)

The better the linear regression (on the right) fits the data in comparison to the simple average (on the left graph), the closer the value of R^{2} is to 1. The areas of the blue squares represent the squared residuals with respect to the linear regression. The areas of the red squares represent the squared residuals with respect to the average value.