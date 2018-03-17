<h4>Sub-Team Members</h4>
<p>5-2 15 Naga Venkata Satya Pranoop Mutha</p><p>5-2 23 Geovanni West</p>

<hr>
<h1>ICP 9</h1>
<hr>

### `Objective:`
<p>Write a Tensor Flowprogram for the following Task.Implement CNN model for the given MNIST data.</p>

1. Train CNN model using different optimizers and compare their results.
1. Change the configuration of the CNN model. Use filter size 16,36 and 128 . Report the results.
1. Show the tensor board of the tasks.

**Convolution Neural Networks:**
<p>Convolutional Neural Netowrks use 3 basic ideas namely Local Receptive Fields, Shared Weights and Pooling.</p>

* **Receptive Field:**
<p>It is defined as the region in the input space that a particular CNN's feature is looking at (i.e. being affected by). Its field of feature can be fully described by its center location and its size. Convolution layers contain several different feature maps. As of now we are comparing with two types of feature maps. The first one is 32 and the other is 16.</p>

### 32 - feature map:
![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp9/Documentation/wb%20new.png)


### 16 feature map and defining strides:
![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp9/Documentation/wb%20old.png)

**Shared Weights and Biases:**
<p>These define kernel or filter. These helps in greatly reducing the number of parameters involved. We initialize the weights with noise for symmetry breaking and to prevent 0 gradients.</p>

![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp9/Documentation/wb%20and%20bias%20def.png)

**Pooling Layers:**
<p>Pooling layers are usually used immediately after convolution layers. These layers simplify the information in the output from the convolution layers. This layer takes each feature map output from the convolution layer and prepares a condensed feature map</p>


**Dropout:**
<p>Dropout is a form of regularization to avoid overfitting. It is a form of ensemble learning. This creates a different network, which is trained using back propagation as usual. </p>

### `Source Code Explanation:`

The work flow goes in this way. 

1. **Step 1: Learn about the MNIST dataset**

![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp9/Documentation/input%20data.png)

1. **Step 2: Read, load, parse dataset**

![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp9/Documentation/wb%20and%20bias%20def.png)

![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp9/Documentation/relu%20and%20co.png)

1. **Step 3: Build CNN Model**

![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp9/Documentation/wb%20new.png)

1. **Step 4: Train the model**

![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp9/Documentation/opitmizers.png)

1. **Step 5: Evaluate the model**
<p> After evaluating the model, the results and summary are as follows:

![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp9/Documentation/accuracy%20comp.JPG)

<p> When comparing the two optimizer, Adam method has the better accuracy . We can also see that as the number of features increases, the accuracy also increases. This is becuase, AdaGrad or adaptive gradient allows the learning rate to adapt based on parameters. It performs larger updates for infrequent parameters and smaller updates for frequent one. Because of this it is well suited for sparse data (NLP or image recognition). Another advantage is that it basically eliminates the need to tune the learning rate. Each parameter has its own learning rate and due to the peculiarities of the algorithm the learning rate is monotonically decreasing. This causes the biggest problem: at some point of time the learning rate is so small that the system stops learning. </p> 

### `Tensor Flow Diagrams:`

**`1. Cross Entropy - Adam (32 features):`**
![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp9/Documentation/adam%20old/Screenshot%20(156).png)

**`2. Gradient Descent - Adam (32 features):`**
![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp9/Documentation/adam%20old/Screenshot%20(157).png)

**`1. Cross Entropy - AdaGrad (32 features):`**
![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp9/Documentation/adagrad%20old/Screenshot%20(162).png)

**`2. Gradient Descent - AdaGrad (32 features):`**
![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp9/Documentation/adagrad%20old/Screenshot%20(163).png)

**`3. Cross Entropy - Adam (16 features):`**
![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp9/Documentation/adam%20new/Screenshot%20(170).png)

**`3. Gradient Descent - Adam (16 features):`**
![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp9/Documentation/adam%20new/Screenshot%20(171).png)

**`1. Cross Entropy - AdaGrad (16 features):`**
![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp9/Documentation/adagrad%20new/ada%20new%201.png)

**`2. Gradient Descent - AdaGrad (16 features):`**
![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp9/Documentation/adagrad%20new/ada%20new%202.png)



**Source Code Link:**
[https://github.com/GeoSnipes/Big-Data/tree/master/ICP/icp9/Source/MNIST_CNN/MNIST_CNN](https://github.com/GeoSnipes/Big-Data/tree/master/ICP/icp9/Source/MNIST_CNN/MNIST_CNN)

**References:**
* [https://www.tensorflow.org/api_docs/python/tf/](https://www.tensorflow.org/api_docs/python/tf/)




