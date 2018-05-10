# ASSIGNMENT 3

## Name: Sandeep Pabolu
## Class id: 35

### I.	Introduction

Basically, in this lab assignment the major focus has been on the various types of neural networks. So the various types considered are : CNN(Convolutional Neural Networks), RNN(Recurrent Neural Network) and the last one is LSTM(Long Short Term Memory).

So, the major comparison between the CNN and RNN are:

•	CNN pushes finite size of the inputs and produces finite size of outputs. Whereas the later can take random amount of the input and produce random amount of the output.

•	CNN is a feed-forward neural network while the RNN uses its internal memory for the process for processing the input sequences.

•	Connectivity pattern is seen in the CNN among the neurons which include the response of the overlapping regions tilting the visual fields. In the case of the RNN it used the time-series that will show effect in the past and the future answer prediction.

•	CNN used in the image and video prediction. Whereas RNN is used for the text and speech prediction.

### II.	Objectives

1.	Text classification with CNN, RNN, LSTM

2.	Comparison of results between all the Neural Networks
 

### III.	Workflow

### 1.	Import statements

![](https://github.com/pabolusandeep1/DeepLearning/blob/master/CNNvsRNNvsLSTM/documentation/1.jpeg)

### 2.	Txt file containing words for training

![](https://github.com/pabolusandeep1/DeepLearning/blob/master/CNNvsRNNvsLSTM/documentation/2.jpeg)
  
### 3.	Parameters 
 
![](https://github.com/pabolusandeep1/DeepLearning/blob/master/CNNvsRNNvsLSTM/documentation/3.jpeg)

### 4.	Input to graphs and assigning weights
 
![](https://github.com/pabolusandeep1/DeepLearning/blob/master/CNNvsRNNvsLSTM/documentation/4.jpeg)

### 5.	RNN CODE
 
![](https://github.com/pabolusandeep1/DeepLearning/blob/master/CNNvsRNNvsLSTM/documentation/5.jpeg)

### 6.	Loss and optimizer , model evaluation, Variable initialization
 
![](https://github.com/pabolusandeep1/DeepLearning/blob/master/CNNvsRNNvsLSTM/documentation/6.jpeg)

### 7.	Launching graph in tensor board
 
![](https://github.com/pabolusandeep1/DeepLearning/blob/master/CNNvsRNNvsLSTM/documentation/7.jpeg)

### 8.	Continuation code
 
![](https://github.com/pabolusandeep1/DeepLearning/blob/master/CNNvsRNNvsLSTM/documentation/8.jpeg)

### 9.	Finding the word in the dictionary
 
![](https://github.com/pabolusandeep1/DeepLearning/blob/master/CNNvsRNNvsLSTM/documentation/9.jpeg)



### IV.	Datasets

The data set is a small dataset about MAMZELLE AURLIE  which describes about her and all her information.

![](https://github.com/pabolusandeep1/DeepLearning/blob/master/CNNvsRNNvsLSTM/documentation/dataset.JPG)


### V.	Parameters:

•	Learning Rate = 0.001

•	Number of training iterations = 10000

•	Number of display steps = 1000

•	Number of inputs = 2

•	Number of hidden layers = 10


### VI.	Evaluation & Discussion (Conclusion)

### 1.	Task 1 graph
 
![](https://github.com/pabolusandeep1/DeepLearning/blob/master/CNNvsRNNvsLSTM/documentation/e1.JPG)

### 2.	Task1-accuracy

![](https://github.com/pabolusandeep1/DeepLearning/blob/master/CNNvsRNNvsLSTM/documentation/e2.JPG)

### 3.	Task1 deploy

![](https://github.com/pabolusandeep1/DeepLearning/blob/master/CNNvsRNNvsLSTM/documentation/e3.JPG)

### 4.	Task1 loss

![](https://github.com/pabolusandeep1/DeepLearning/blob/master/CNNvsRNNvsLSTM/documentation/e4.JPG)
 
### 5.	Task2 graph
 
![](https://github.com/pabolusandeep1/DeepLearning/blob/master/CNNvsRNNvsLSTM/documentation/e5.JPG)

### 6.	Task2 accuracy
 
![](https://github.com/pabolusandeep1/DeepLearning/blob/master/CNNvsRNNvsLSTM/documentation/e6.JPG)

### 7.	Task2 loss
 
![](https://github.com/pabolusandeep1/DeepLearning/blob/master/CNNvsRNNvsLSTM/documentation/e7.JPG)

### 8.	Task2 deploy
 
![](https://github.com/pabolusandeep1/DeepLearning/blob/master/CNNvsRNNvsLSTM/documentation/e8.JPG)

### VII.	Conclusion:

The observations are :

1.	The  text is short and since I have  used the sentiment analysis is more considered to be best with the CNN.

2.	Bec of the classification is based on the feature detection like the angry, sadness, etc CNN gives much better accuracy than the RNN.
