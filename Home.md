# ICP 6

Program 1:

### Implementing Naïve Bayes method using scikit-learn library



**Youtube link**: https://youtu.be/AvVemBf75RA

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


### Implement linear SVMmethodusing scikit library and use the SVM with RBF kernel on the same dataset.

Here we are importing packages for support vector , accuracy, split train data and datasets.
In the next step we load data from csv file then ,load data in variables x, y.
We split the training and test data for both x and y for linear kernel and rbf kernel.
By using this line "lmodel=SVC(kernel='linear')" and " rmodel=SVC(kernel='rbf') "we are defining the model for both linear and rbf.
By this method lmodel.fit(train_x, train_y ) fit training data into linear kernel.
By this line "prediction=lmodel.predict(test_x)" we are going to predict the test data using linear kernel.
Now calculate accuracy score for linear kernel using "accuracy_score(prediction, test_y)"

By this method " rmodel.fit(train_x1, train_y1) " we fit the data into abc kernel.
By this method  "pred=lmodel.predict(test_x1)" we are going to predict the test data for abc kernel.
#calculate accuracy for rbc kernel model using the function accuracy_score(pred, test_y1).
![icp6](https://raw.githubusercontent.com/Dileep1111/pythonICP6/master/Source/ScreenShots/wiki1.png)