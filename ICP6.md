<h4>Sub-Team Members</h4>
<p>5-2 15 Naga Venkata Satya Pranoop Mutha</p><p>5-2 23 Geovanni West</p>

<hr>
<h1>ICP 6</h1>

**Objective:**

<p>Use the video key frames from previous assignment for Image Classification/Object Detection Problem. Handle fuzzy classification/object detection task using at least two classification algorithms (e.g., Decision Tree, Random Forest, Naïve Bayes). Report the accuracy and confusion matrix obtained. </p>

<hr>

**`Features:`**
<p><ul><li><span>Random Forest</li>
<p>This method is one of the most successful machine learning models for classification and regression. In order to reduce the overfitting limitation, it combines many decision trees. It also handles categorical fashion in a similar way the decision trees handle. It also supports multi class classification. It doesn't require feature scaling. It can also capture both linear and non-linear feature interactions.</p>

![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp6/documentation/rf1.JPG)

<br><li>Decision Tree</li>
<p>Decision trees are widely used since they are easy to interpret, handle categorical features, extend to the multiclass classification setting, do not require feature scaling, and are able to capture non-linearities and feature interactions. Tree ensemble algorithms such as random forests and boosting are among the top performers for classification and regression tasks.</p>

![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp6/documentation/decisiontree1.JPG)

<br><li>Fuzzy classification</li>
<p>Fuzzy classification is the process of grouping elements into a fuzzy set whose membership function is defined by the truth value of a fuzzy propositional function. The membership function is computed the percentage (confidence rate) of matched features of images compared with features of each category. The confidence rate tells if a image belongs to a particular category.</p>
<br><li>Confusion Matrix</li>
<p>A confusion matrix is a table that is often used to describe the performance of a classification model (or "classifier") on a set of test data for which the true values are known. The confusion matrix itself is relatively simple to understand, but the related terminology can be confusing.</p>
<hr>

**Input Data:**
Here, we will first start off with the feature extraction. First, we have taken a "sample.mkv" video file which consists of different kinds of foods. What we do over here is, we create key frames and we can see that it identifies the key frames with the pink spots which pops up in a box. Here, we are categorizing the images into 3 categories namely "Pizza", "Fries" and "HamBurger".

![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp6/documentation/Categories.png)

### **Feature Extraction:**
So, from the video, we extracted 3 food categories given in separate text files. The o/p looks like this.

**`Hamburger:`**
![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp6/documentation/Hamburger.png)

**`Pizza:`**
![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp6/documentation/Pizza.png)

**`Fries:`**
![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp6/documentation/Fries.png)

<hr>
<hr>

**Bounding Box outputs:**
<br>
**`Fries:`**
![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp6/documentation/fries1.png)

![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp6/documentation/fries2.png)

![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp6/documentation/fries3.png)

<hr>

**`Pizza:`**
![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp6/documentation/pizza1.png)

![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp6/documentation/pizza2.png)

<hr>

**`Hamburger:`**
![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp6/documentation/ham1.png)

![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp6/documentation/ham2.png)

### **Image Classification:**
<p>Coming to the image classification, the first thing we need to have is the training data and the test data. For this, the "features.txt" will be the training data and the "hamburger.txt" , "pizza.txt", and "fries.txt" together will be the test data.</p>

<p>In this assignment, we are using Random Forest and the Decision Tree as the 2 classification methods.</p>

**`Decision Tree:`**
![](https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp6/documentation/Dec%20Tree.png)

**Summary:**

For both the random forest and the decision tree, we get 33.3 % accuracy which says that this model is not at all a good model for the classification of this data or data is too low.

[Click here for Source Code](https://github.com/GeoSnipes/Big-Data/tree/master/ICP/icp6/src/CS5542-Tutorial3B-SourceCode)

