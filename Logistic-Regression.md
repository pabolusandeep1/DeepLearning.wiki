# Lab Assignment - 1

 
## 1.	Objectives
 The main objectives of the assignment are implementation of the logistic regression on a data set and populating the graph in the tensor flow, also comparing the  results obtained. 
## 2.	Approaches/Methods/Workflow:
The process flow goes on as like:
We do the basic import where we import the environment and the main tensor flow modules necessary for the functionality. We also import the dataset and the numpy.

![](https://github.com/pabolusandeep1/DeepLearning/blob/master/LogisticRegression/import.JPG)

Then we setup the placeholders for holding the values at different stages for the user convenience so that we can easily handle the values for the outputs to be displayed. These are simultaneously used as the graph co-ordinates.

![](https://github.com/pabolusandeep1/DeepLearning/blob/master/LogisticRegression/placeholders.JPG)

Then we construct the model and minimize the error using the cross entropy. The gradient descent mainly creates the graph necessary for the plotting from the output values that are populated from the function.

![](https://github.com/pabolusandeep1/DeepLearning/blob/master/LogisticRegression/error_entropy.JPG)

 We now initialize the variables with their default values and then start the training of the given data with these default values. All this process takes place within the session operator where we run the initializer, train the model, compute the average loss, display the loss

![](https://github.com/pabolusandeep1/DeepLearning/blob/master/LogisticRegression/session_sess.JPG)

Then we train the obtained model on the data set of our choice.

## 3.	Datasets 
The data set set used in the program is mnist ,it is one of the tensorflow dataset obtained from the tensorflow official website. It has numbers repeated in columns and rows such that they have 784 data points. This has a 1d tensor size.
## 4.	Parameters
Learning rate, Number of epochs Batch size, Display size 
## 5.	Evaluation & Discussion

![](https://github.com/pabolusandeep1/DeepLearning/blob/master/LogisticRegression/lrgraph.jpeg)

![](https://github.com/pabolusandeep1/DeepLearning/blob/master/LogisticRegression/accuracy1.JPG)

![](https://github.com/pabolusandeep1/DeepLearning/blob/master/LogisticRegression/r1.JPG)

![](https://github.com/pabolusandeep1/DeepLearning/blob/master/LogisticRegression/r2.JPG)

![](https://github.com/pabolusandeep1/DeepLearning/blob/master/LogisticRegression/r3.JPG)

![](https://github.com/pabolusandeep1/DeepLearning/blob/master/LogisticRegression/r4.JPG)

### After changing the hyper parameters we the following results.

![](https://github.com/pabolusandeep1/DeepLearning/blob/master/LogisticRegression/r5.jpeg)

![](https://github.com/pabolusandeep1/DeepLearning/blob/master/LogisticRegression/r6.jpeg)
 

 
## 6.	Conclusion

If learning rate increases the accuracy increases.

If the number of epochs increase that leads to the increased accuracy.

If the size of the batch increases it leads to the decrease in the accuracy.
