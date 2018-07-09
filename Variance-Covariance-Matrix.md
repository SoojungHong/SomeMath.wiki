### What is Variance?

Variance measures how far a data set is spread out. The technical definition is “The average of the squared differences from the mean,” but all it really does is to give you a very general idea of the spread of your data. A value of zero means that there is no variability; All the numbers in the data set are the same. 

example) 

    The data set 12, 12, 12, 12, 12 has a var. of zero (the numbers are identical).
    The data set 12, 12, 12, 12, 13 has a var. of 0.167; a small change in the numbers equals a very small var.
    The data set 12, 12, 12, 12, 13,013 has a var. of 28171000; a large change in the numbers equals a very large number.


### Covariance

Covariance is a measure of how much two random variables vary together. It’s similar to variance, but where variance tells you how a single variable varies, co variance tells you how two variables vary together.
 
![](http://www.statisticshowto.com/wp-content/uploads/2013/12/g-covariance.gif)

### What is Variance-Covariance Matrix?

Reference : 
https://support.minitab.com/en-us/minitab/18/help-and-how-to/modeling-statistics/anova/supporting-topics/anova-statistics/what-is-the-variance-covariance-matrix/

A variance-covariance matrix is a square matrix that contains the variances and covariances associated with several variables. The diagonal elements of the matrix contain the variances of the variables and the off-diagonal elements contain the covariances between all possible pairs of variables.
For example, you create a variance-covariance matrix for three variables X, Y, and Z. In the following table, the variances are displayed in bold along the diagonal; the variance of X, Y, and Z are 2.0, 3.4, and 0.82 respectively. The covariance between X and Y is -0.86.

 	X 	Y 	Z

X 	2.0 	-0.86 	-0.15

Y 	-0.86 	3.4 	0.48

Z 	-0.15 	0.48 	0.82


The variance-covariance matrix is symmetric because the covariance between X and Y is the same as the covariance between Y and X. Therefore, the covariance for each pair of variables is displayed twice in the matrix: the covariance between the ith and jth variables is displayed at positions (i, j) and (j, i).
Many statistical applications calculate the variance-covariance matrix for the estimators of parameters in a statistical model. It is often used to calculate standard errors of estimators or functions of estimators. For example, logistic regression creates this matrix for the estimated coefficients, letting you view the variances of coefficients and the covariances between all possible pairs of coefficients. 


