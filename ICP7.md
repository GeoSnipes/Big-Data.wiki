<h4>Sub-Team Members</h4>
<p>5-2 15 Naga Venkata Satya Pranoop Mutha</p><p>5-2 23 Geovanni West</p>

<hr>
<h1>ICP 7</h1>


**Objective:**
Implement **Linear Regression** for the given data

trX = np.linespace(0,10,100)
trY = 4*trX + 6
and report its 
* a. Training Cost 
* b. Testing Cost and 
* c. Absolute Mean Square Loss Difference.

### **Tensor Flow**
<p> Tensor Flow was originally developed by the Google Brain Team with Google's Machine Intelligence Research organization for the purposes of conducting machine learning and deep neural networks research, but the system is general enough to be applicable in a wide variety of domains as well.</p>

![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp7/Documentation/TensorFlow%20diag.JPG)
 
<p> Tensor flow programs are usually structured into a construction phase, that assembles a graph, and an execution phase that uses a session to execute ops in the graph.</p>
<p>The TensorFlow Python library has a default graph to which ops constructors add nodes. It relies on highly efficient C++ backend to do its computation which is called a session.</p>

**Training and Testing Cost Calculation**
![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp7/Documentation/Training%20and%20Testing%20Cost.png)

**Mean Squared Error Calculation**
![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp7/Documentation/Mean%20Squared%20Error.png)

**Tensor Flow Output Without Noise:**

**`Output 1:`**
![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp7/Documentation/Normal%201.png)

**`Output 2:`**
![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp7/Documentation/Normal%202.png)

**Tensor Flow Output With Noise:**
![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp7/Documentation/Noise%20Addition.png)

**Summary:**
<p> We found a couple of observations from the above outputs:</p>

![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp7/Documentation/summary.JPG)

1. Comparing the output 1 and output 2, we can see that, for the same input, the training cost, testing cost and the mean squared error has changed. This is because, if we observe the training input, linspace command generates 100 random points in the interval from 0 to 10. So, each time when we run the code, it generates different data points. So, for a different set of data points, the training cost,testing cost and mean squared error has been changed.

2. When we added noise, the values have been changed.


[Click here for Source Code](https://github.com/GeoSnipes/Big-Data/tree/master/ICP/icp7/Source)