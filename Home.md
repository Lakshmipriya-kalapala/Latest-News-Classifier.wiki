Welcome to the Latest-News-Classifier wiki!

https://lakshmipriya-kalapala.github.io/Latest-News-Classifier/

The methodology used to train each model is as follows:

First of all, we'll decide which hyperparameters we want to tune.
Secondly, we'll define the metric we'll get when measuring the performance of a model. In this case, we'll use the accuracy.
We'll perform a Randomized Search Cross Validation process in order to find the hyperparameter region in which we get higher values of accuracy.
Once we find that region, we'll use a Grid Search Cross Validation process to exhaustively find the best combination of hyperparameters.
Once we obtain the best combination of hyperparameters, we'll obtain the accuracy on the training data and the test data, the classification report and the confusion matrix.
Finally, we'll calculate the accuracy of a model with default hyperparameters, to see if we have achieved better results by hyperparameter tuning.

We need to be aware of the fact that our dataset only contains 5 categories:

 