Sub-Team Members Class ID: 5-2 15 Naga Venkata Satya Pranoop Mutha 5-2 23 Geovanni West

<hr>

This ICP is related to get familiar with concepts of Linear Regression, Supervised Learning and Unsupervised Learning, and Clustering of Data. In this ICP, we take 3D Road Network data and apply Linear Regression fit to it. Then we observe the Training Mean Square Error and Test Mean Square Error.

# **Linear Regression:**
<p>Regression is statistical process for estimating the relationships among variables. It predicts the value of dependent variable for a given value of the explanatory variable.</p>
<p>The parameters in the linear regression model are very easy to interpret.</p>
<p>Yi=b0+b1X1+b2X2++bpXp+e</p> , where b0 is the intercept and bp is slope for the pth variable xp. Y is a quantitative variable.</p>
<p>In Linear Regression, first we read data, generate training and test data in a particular ratio (We have taken 70-30 ratio in this ICP). Then we build model, evaluate training and test error, then save and load model.</p>

**Input Data:** 
![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp3/Documentation/Input%20Data.png)

**Then we load and parse the data**
![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp3/Documentation/Linear.png)

**Then we build the model**
![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp3/Documentation/Build%20linear.JPG)

<p> Using small batches of random data (stochastic training). In this case, stochastic gradient descent. Ideally we should use all data but expensive. Instead we use a different subset everytime. Its also cheap and benificial.</p>

**Now, we evaluate training mean square error and test mean square error**
![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp3/Documentation/MSE%20eval.JPG)

**Next we save and load the result into file**
![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp3/Documentation/save%20and%20load%20linear.JPG)


**Results**
![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp3/Documentation/Linear.png)

**<p>Training Mean Squared Error** = 1.95062302120918E16</p>
**<p>Test Mean Squared Error** = 1.9596847563029088E16</p>

<hr>
<hr>

# **K - Means Clustering**

<p> K - Means Clustering is a unsupervised learning, which does a task of grouping a set of objects in such a way that objects in the same group(called cluster) are more similar to each other than to those in other clusters.</p>

<p>Clustering algorithms mainly rely upon distance metric between data points</p>

<p>It also minimizes inter-class similarity and maximizes intra-class similarity</p>

<p>In K-Means clustering, 'K' stands for number of clusters, it is typically a user input to the algorithm. It is iterative in nature.</p>

<p>The basic idea in this method is partitioning and similarity measure using Eucledian distance and assigning data points to the nearest cluster. </p>

<p>The main goal is to minimize the squared error</p>

<p> So in this example, for the 3D Road Network Data, we apply both K = 3 and K = 4.</p>

**Case 1: K = 3**

**Source Code:**
![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp3/Documentation/K%20Means%2C%20K%3D3.png)

**Outlier Point:**
![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp3/Documentation/k%20means%203%20out%20of%20bounds.JPG)

* **Within Set Sum of Squared Errors** = 8.58246791862488E14



**Case 2 : K = 4**

**Source Code:**
![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp3/Documentation/K%20Means%2C%20K%20%3D%204.png)

**Outlier Point 1:**
![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp3/Documentation/k%20means%204%20out%20of%20order.JPG)

**Outlier Point 2:**
![]( https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp3/Documentation/k%20means%204%20out%20of%20order%202.JPG)

* **Within Set Sum of Squared Errors** = 2.031178299721398E14


