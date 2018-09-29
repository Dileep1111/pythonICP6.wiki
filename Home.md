# ICP 6

Program 1:

### Implementing Naïve Bayes method using scikit-learn library

Here we are importing libraries and methods from sklearn like datasets, metrics , svm, naive_bayes sklearn.model_selection.
By importing GaussianNB we are implementing naive_bayes.
"irisdatasets=datasets.load_iris()" using this command we are loading data set.
By methods "data" and "target" we are getting the data and response of the data set.
split method splits the data of arrays or matrices for training and testing samples.
_"class sklearn.naive_bayes.GaussianNB(priors=None, var_smoothing=1e-09)"_ is a class which Can perform online updates to model parameters via partial_fit method.("model=GaussianNB()")

GaussianNB have many methods like fit, predict, partial fit, and score and many more.
fit method fits Gaussian Naive Bayes according to X, y.

predict method
Perform classification on an array of test vectors X.
which takes Parameters:X : array-like, shape = [n_samples, n_features] and Returns:C : array, shape = [n_samples]
Predicted target values for X.
metrics.accuracy_score(y_test, y_pred)
Accuracy classification score.
In multilabel classification, this function computes subset accuracy: the set of labels predicted for a sample must exactly match the corresponding set of labels in y_true.
metrics.accuracy_score(y_test, y_pred))

![code and output](https://raw.githubusercontent.com/Dileep1111/pythonICP6/master/Source/ScreenShots/wiki2.png)