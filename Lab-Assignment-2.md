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

Then run Image Annotation, which:
<p><ul><li>Pass these key frames onto Clarifai</li>
<br><li>Once response is received, display the images with their respective description</li>
</ul></p>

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
<p><ul><li><span>Random Forest</li>
This model traines a set of decision trees separately in order to ensure a parallel training. This injects randomness into the training process so that each decision tree behaves different. This combining reduces the variance of the predictions which improves the performance on test data.

In training, it includes mainly two things
1. BootStrapping - subsampling original data set on each iteration to get different training set
2. Considering different random subsets of features to split on at each tree node

While coming to prediction, it aggregates all the decision trees and outputs the best decision which suits for the data set. 

There are 2 main parameters which are very important in the random forest. They are numTrees and maxDepth. As the name indicates, numTrees is the count of decision trees and maxDepth denotes the maximum depth of all the decision trees taken into consideration.

**`Code Snippet for Random Forest:`** 







