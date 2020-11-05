References: https://www.neuraldesigner.com/learning/tutorials/testing-analysis
---

# 1. Approximation testing methods

| Testing analysis | Example|
|---|---|
|**Testing errors:** <li> use any of errors described in the loss index as metrics <br><li>like: sum squared error, Mean squared error, Mean absolute error, Mean absolute percentage error, Root mean squared error, Root mean squared logarithmic error, Normalized squared error, Minkowski error, Cross entropy error, Log-cosh error, Hinge error <br><li> measured on the testing instances ||
|**Errors statistics:** <li> measure the minimums, maximums, means and standard deviations of the errors between neural network and testing instances </li>|<img src="https://github.com/gitkatrin/gesture_project/blob/master/images/Error_statistics.png" width="1000">|
|**Errors histogram:** <li> distribution of the errors from neural network on testing instances <li> excepeted: normal distribution centered at 0 for each output variable| <img src="https://github.com/gitkatrin/gesture_project/blob/master/images/Errors_histogram.png" width="1300"> (the bins here is 10)|
|**Maximal errors:** <br><li> shows which testing instances provide the maximum errors, to see the deficiencies in the model|<img src="https://github.com/gitkatrin/gesture_project/blob/master/images/Maximal_errors.png" width="250">|
|**Linear regression analysis:** <li> most standard method to test performance in approximation applications <li> plotted: neural network output and targets for testing instances <li> each output variable has 3 parameters: <ol><li> a and b: correspond to the y-intercept and the slope of best liear regression relating to outputs and targets <li> R2: correlation coefficent between scaled outputs and targets </ol><li> perfect fit (outputs exacly equal to trargets): slope = 1, y-intercept = 0, correlation = 1|<img src="https://github.com/gitkatrin/gesture_project/blob/master/images/Linear_regression_analysis.png" width="500"> (correlation = 0.952, intercept = 13.9 and slope = 0.89, correlation coefficient is the most important parameter (very close to 1) -> neural network predicts the noise very well)|

# 2. Classification testing methods
| Testing analysis | Example|
|---|---|
|**Confusion matrix:** <li> rows: target classes in dataset <li> columns: corresponding output classes from neural network <li> diagonal cells (\): number of cases that were correctly classified <li> off-diagonal cells (/): misclassified cases <li> 4 cases in binary classification: <ol><li> true positive (TP): correctly identified <li> false positive (FP): incorrectly identified <li> true negative (TN): correctly rejected <li> false negative (FN): incorrectly rejected </ol>|<img src="https://github.com/gitkatrin/gesture_project/blob/master/images/confusion_matrix.png" width="300"> <li> output of neural network is probability -> decision threshold determines the classification <li> default decision threshold = 0.5|
|**Binary classification tests:** <li> ||