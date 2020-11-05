References: https://www.neuraldesigner.com/learning/tutorials/testing-analysis
---

# 1. Approximation testing methods

| Testing analyses | Example|
|---|---|
|**Testing errors:** <li> use any of errors described in the loss index as metrics <br><li>like: sum squared error, Mean squared error, Mean absolute error, Mean absolute percentage error, Root mean squared error, Root mean squared logarithmic error, Normalized squared error, Minkowski error, Cross entropy error, Log-cosh error, Hinge error <br><li> measured on the testing instances ||
|**Errors statistics:** <li> measure the minimums, maximums, means and standard deviations of the errors between neural network and testing instances </li>|<img src="https://github.com/gitkatrin/gesture_project/blob/master/images/Error_statistics.png" width="1000">|
|**Errors histogram:** <li> distribution of the errors from neural network on testing instances <li> excepeted: normal distribution centered at 0 for each output variable| <img src="https://github.com/gitkatrin/gesture_project/blob/master/images/Errors_histogram.png" width="1300"> (the bins here is 10)|
|**Maximal errors:** <br><li> shows which testing instances provide the maximum errors, to see the deficiencies in the model|<img src="https://github.com/gitkatrin/gesture_project/blob/master/images/Maximal_errors.png" width="250">|
|**Linear regression analysis:** <li> most standard method to test performance in approximation applications <li> plotted: neural network output and targets for testing instances <li> each output variable has 3 parameters <ol><li> a and b: ||