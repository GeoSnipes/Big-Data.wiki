<h4>Sub-Team Members</h4>
<p>5-2 15 Naga Venkata Satya Pranoop Mutha</p><p>5-2 23 Geovanni West</p>

<hr>
<h1>Lab 2 Part 1</h1>
Part 1 includes these steps:
<br>Run KeyFrameDetection, which:
<p><ul><li><span>Takes a video</li>
<br><li>Breaks it up into seperate frames</li>
<br><li>Get key frames from the list of frames</li>
</ul></p>
<img src="https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%202/part1/documentation/KeyFrameCode.png?raw=true" alt="KeyFrameCode">

Then run Image Annotation, which:
<p><ul><li>Pass these key frames onto Clarifai</li>
<br><li>Once response is received, display the images with their respective description</li>
</ul></p>
<img src="https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%202/part1/documentation/ImageAnnotate.png?raw=true" alt="AnnotateCode">

<hr>
<h1>Lab 2 Part 2</h1>

**`Objective:`**
<p>The objective is to classify the images collected from videos or data set which is used above using the below classification algorithms and then compare and contrast their accuracy.</p>

* Random Forest
* Decision Tree
* Naive Bayes

**`Features:`**
<p><ul><li><span>Random Forest</li>
<p>This method is one of the most successful machine learning models for classification and regression. In order to reduce the overfitting limitation, it combines many decision trees. It also handles categorical fashion in a similar way the decision trees handle. It also supports multi class classification. It doesn't require feature scaling. It can also capture both linear and non-linear feature interactions.</p>
<br><li>Decision Tree</li>
<p>Decision trees are widely used since they are easy to interpret, handle categorical features, extend to the multiclass classification setting, do not require feature scaling, and are able to capture non-linearities and feature interactions. Tree ensemble algorithms such as random forests and boosting are among the top performers for classification and regression tasks.</p>
<br><li>Naive Bayes</li>

<p>Naive Bayes is a simple multiclass classification algorithm with the assumption of independence between every pair of features. Naive Bayes can be trained very efficiently. Within a single pass to the training data, it computes the conditional probability distribution of each feature given label, and then it applies Bayes’ theorem to compute the conditional probability distribution of label given an observation and use it for prediction.</p>

</ul></p>

<hr>

**`Steps of Implementation:`**
<p><ul><li><span>Decision Tree</li>
<p>The recursive tree construction is stopped at a node when one of the following conditions is met:</p>

* The node depth is equal to the maxDepth training parameter.
* No split candidate leads to an information gain greater than minInfoGain.
* No split candidate produces child nodes which each have at least minInstancesPerNode training instances.


There are some problem specification parameters which are used to solve the data set. They are:
* **algo:** Type of decision tree
* **numClasses:** Number of Classes
* **categoricalFeaturesInfo:** specifies categorical features and number of categorical features each of the feature can take.
<p>For example, Map(0 -> 2, 4 -> 10) specifies that feature 0 is binary (taking values 0 or 1) and that feature 4 has 10 categories (values {0, 1, ..., 9}). Note that feature indices are 0-based: features 0 and 4 are the 1st and 5th elements of an instance’s feature vector.</p>

**`Code Snippet for Decision Tree:`**
![](https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%202/part2/documentation/DT1.png)
![](https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%202/part2/documentation/DT2.png)

**`Output for Decision Tree`**
![](https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%202/part2/documentation/DT%20output.png)

<hr><hr>
<p><ul><li><span>Random Forest</li>
This model traines a set of decision trees separately in order to ensure a parallel training. This injects randomness into the training process so that each decision tree behaves different. This combining reduces the variance of the predictions which improves the performance on test data.

In training, it includes mainly two things
1. BootStrapping - subsampling original data set on each iteration to get different training set
2. Considering different random subsets of features to split on at each tree node

While coming to prediction, it aggregates all the decision trees and outputs the best decision which suits for the data set. 

There are 2 main parameters which are very important in the random forest. They are numTrees and maxDepth. As the name indicates, numTrees is the count of decision trees and maxDepth denotes the maximum depth of all the decision trees taken into consideration.

**`Code Snippet for Random Forest:`**
![](https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%202/part2/documentation/RF1.png)
<br>
![](https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%202/part2/documentation/RF2.png)
<br>
![](https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%202/part2/documentation/RF3.png)
<br>

**`Output for Random Forest`**
![](https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%202/part2/documentation/best%20param%20RF.png)


<hr><hr>
<p><ul><li><span>Naive Bayes</li>
<p>This model is typically used for document classification. This just splits the data set into training and test data and then compare the training data set w.r.t. test data set. It takes an RDD of labelled point and an optional parameter lambda as input and we need to specify the model type parameter which is default taken as "multinomial".</p>

**`Naive Bayes Code Snippet and Output:`**
![](https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%202/part2/documentation/Naive%20code%20and%20ouptut.png)

**`Summary:`**
![](https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%202/part2/documentation/accuracy%20comparison.JPG)

<p> From the above table, we can summarize that Random Forest is the best classification method for image classification. It is obvious because, it selects the best decision tree. So, it has the best accuracy than the other two models. As expected, the naive bayes works good only for the text classification. So, it has the least accuracy than the rest of the models.</p>
<p>On the other way, though the Random Forest has the best accuracy among the models, when we see the value, it is very low i.e. 41% which is not at all a good value. So, we need to either select a data set which is more accurate in key frame detection or we need to change the split ratio for training and test data and observe the models which suits best for the data and where we get more accuracy value.</p>

**`Screenshots for model changed to split ratio as 70-30`**
When we changed to 70-30 split ratio, the accuracy increased to almost double the value for random forest and it reached 98%


![](https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%202/part2/documentation/random%20forest%20new.png)

![](https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%202/part2/documentation/naive%20new.png)
 






