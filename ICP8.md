<h4>Sub-Team Members</h4>
<p>5-2 15 Naga Venkata Satya Pranoop Mutha</p><p>5-2 23 Geovanni West</p>

<hr>
<h1>ICP 8</h1>
<hr>

### `Objective:`
* Write a tensor flow code implementing **SOFTMAX** classification for MNIST Dataset and report its accuracy. 
* Display the tensorboard for the task

<p>Before going into the assignment, we will learn some terminology and basics regarding Softmax Classification, TensorFlow, Deeplearning and some commands used in this code.</p>

**TensorFlow:**
<p>It is an open source machine learning framework and software library for numerical computation using data flow graphs.Nodes in the graph represent the mathemetical operations, while the graph edges represent the multi dimensional data arrays (i.e. tensors) communicated between them. This allows us to deploy to one or more CPU's or GPU's in a desktop, server or mobile device using single API. The leading company Google used this tensorflow.</p>

**Comparing and Contrast of Logistic and SoftMax Regression**
Softmax Regression (synonyms: Multinomial Logistic, Maximum Entropy Classifier, or just Multi-class Logistic Regression) is a generalization of logistic regression that we can use for multi-class classification (under the assumption that the classes are mutually exclusive). In contrast, we use the (standard) Logistic Regression model in binary classification tasks.

**Computation:**

![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp8/Documentation/softmax%20Vs%20Logistic.JPG)

**Differences:**
![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp8/Documentation/differences.JPG)

### `Inputs and Placeholders`
<p>The placeholder_inputs() function creates two tf.placeholder ops that define the shape of the inputs, including the batch size, to the rest of the graph and into which the actual training examples will be fed.</p>

Commands:
* images_placeholder = tf.placeholder(tf.float32, shape=(batch_size,mnist.IMAGE_PIXELS))
* labels_placeholder = tf.placeholder(tf.int32, shape=(batch_size))



### `Feeds`
<p>Feed mechanism is used for patching a tensor directly into any operation in the graph. A feed temporarily replaces the output of an operation with a tensor value. </p>












