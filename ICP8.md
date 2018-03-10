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

<p>After creating placeholders for the data, the graph is built from the mnist.py file according to a 3-stage pattern: inference(), loss(), and training().</p>

* inference() - Builds the graph as far as is required for running the network forward to make predictions. It takes the images placeholder as input and builds on top of it a pair of fully connected layers with ReLU activation followed by a ten node linear layer specifying the output logits.

Commands:
* hidden1 = tf.nn.relu(tf.matmul(images, weights) + biases)
* hidden2 = tf.nn.relu(tf.matmul(hidden1, weights) + biases)
* logits = tf.matmul(hidden2, weights) + biases


### `Notations:`

* loss() - Adds to the inference graph the ops required to generate loss. First, the values from the labels_placeholder are converted to 64-bit integers. Then, a tf.nn.sparse_softmax_cross_entropy_with_logits op is added to automatically produce 1-hot labels from the labels_placeholder and compare the output logits from the inference() function with those 1-hot labels.

**Command:**
* labels = tf.to_int64(labels)
* cross_entropy = tf.nn.sparse_softmax_cross_entropy_with_logits(labels=labels, logits=logits, name='xentropy')

<P>It then uses tf.reduce_mean to average the cross entropy values across the batch dimension (the first dimension) as the total loss.</p>

=> loss = tf.reduce_mean(cross_entropy, name='xentropy_mean')

* training() - Adds to the loss graph the ops required to compute and apply gradients. Firstly, it takes the loss tensor from the loss() function and hands it to a tf.summary.scalar, an op for generating summary values into the events file when used with a tf.summary.FileWriter (see below). In this case, it will emit the snapshot value of the loss every time the summaries are written out.

**Commands:**
* tf.summary.scalar('loss', loss)
* optimizer = tf.train.GradientDescentOptimizer(learning_rate)

<p>Once the graph is built, it can be iteratively trained and evaluated in a loop controlled by the user code in fully_connected_feed.py.</p>

### `Feeds`
<p>Feed mechanism is used for patching a tensor directly into any operation in the graph. A feed temporarily replaces the output of an operation with a tensor value. </p>












