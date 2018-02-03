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


