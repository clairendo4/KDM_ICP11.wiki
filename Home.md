**Welcome to the KDM_ICP11 wiki!**

***

**DESCRIPTION OF ICP**

***

in this ICP  we will use the source code provided in class with any dataset of our choice to implement CNN model,Keras and activation functions with hyperparameters

***

**WHAT I HAVE LEARNED IN THIS ICP**

***
I learned about Convolutional Neural Networks and how to apply them on image datasets, i also understood how autoencoder contributes to this task and last but not least i learned how to modify the hyperparameters important in our model

***
OBJECTIVES OF THIS ICP
The objective of this ICP is to run the source code provided with a different image dataset and report the results based on accuracy and if possible change some hyperparameters to see how the accuracy gets affected. The hyperparameters i will be focusing on for this ICP include;
num_filters,batch size, epoch etc

***

**DESCRIBE THE DATASET**

***

When deciding on my dataset, i was focused on looking for one with a good number of images and i found this dataset named fashion_mnist from https://www.tensorflow.org/api_docs/python/tf/keras/datasets/fashion_mnist
This is a dataset of 60,000 28x28 grayscale images of 10 fashion categories, along with a test set of 10,000 images. This dataset can be used as a drop-in replacement for MNIST. The class labels are:(TABLE)
![](https://github.com/clairendo4/KDM_ICP11/blob/main/SCREENSHOTS/TABLE.png)

***

**HYPERPARAMETERS**

***

Hyperparameters Activation Function: Relu (Recti linear Unit) reduce our input from 784 -> 512 -> 256 -> 128 -> 64 (encoder path), then expand it back up 64 -> 128 -> 256 -> 512 -> 784(decoder path).

***
**IMPLEMENTATION**
![](https://github.com/clairendo4/KDM_ICP11/blob/main/SCREENSHOTS/1.png)
![](https://github.com/clairendo4/KDM_ICP11/blob/main/SCREENSHOTS/2.png)
![](https://github.com/clairendo4/KDM_ICP11/blob/main/SCREENSHOTS/3.png)
![](https://github.com/clairendo4/KDM_ICP11/blob/main/SCREENSHOTS/4.png)
![](https://github.com/clairendo4/KDM_ICP11/blob/main/SCREENSHOTS/5.png)
![](https://github.com/clairendo4/KDM_ICP11/blob/main/SCREENSHOTS/6.png)
![](https://github.com/clairendo4/KDM_ICP11/blob/main/SCREENSHOTS/7.png)
![](https://github.com/clairendo4/KDM_ICP11/blob/main/SCREENSHOTS/8.png)
![](https://github.com/clairendo4/KDM_ICP11/blob/main/SCREENSHOTS/9.png)
![](https://github.com/clairendo4/KDM_ICP11/blob/main/SCREENSHOTS/10.png)

***

**ACCURACY**

***
ANY OTHER OBSERVATIONS MADE
I observed that the difference in the images after applying the autoencoder with my dataset was more that with the dataset used in class, Also my code ran faster than with the initial dataset used in class

with the dataset used, we had an accuracy of approximately 88% and we see our final output array
![](https://github.com/clairendo4/KDM_ICP11/blob/main/SCREENSHOTS/11.png)

**CHALLENGES FACED**

***

Takes too long to run

***

**VIDEO LINK**
https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=c8dc1151-bfae-4714-8edc-ad10005326c9