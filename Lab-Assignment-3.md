<h4>Sub-Team Members</h4>
<p>5-2 15 Naga Venkata Satya Pranoop Mutha</p><p>5-2 23 Geovanni West</p>

<hr>
<h1>Lab 3 Part 1</h1>

<p>Use   the   project   dataset   for   Image   Classification/Object   Detection   Problem.   Handle fuzzy classification/ object detection task using at least two classification algorithms (e.g.,  Decision  Tree, Random Forest, Naïve Bayes). Report the accuracy and confusion matrix obtained.In the Wiki Page, include a brief description of your dataset and your approach and results for image classification.</p>

<h3>Decision Tree Model</h3>
<p>Decision Trees (DTs) are a non-parametric supervised learning method used for classification and regression. The goal is to create a model that predicts the value of a target variable by learning simple decision rules inferred from the data features.</p>

<h3>Random Forest Model</h3>
<p>Random forests are learning a method for classification or regression. They operate by creating numerous decision tree and give you the best tree with the best result.</p>

<h3>Naive Bayes Model</h3>
<p>Naive Bayes classifiers are a family of simple probabilistic classifiers based on applying Bayes theorem with strong independence assumptions between the features.</p>

<h3>Confusion Matrix</h3>
<p>A confusion matrix is a table that is often used to describe the performance of a classification model (or "classifier") on a set of test data for which the true values are known.</p>

<img src="http://www.dataschool.io/content/images/2015/01/confusion_matrix2.png">

<hr>
<p>First we ran our feature extraction on our three categories of training images: pizza, fries, and hamburgers. These categories are just a small sample of what will be in our fnal project</p>
<img src="https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%203/FuzzyImageClassificationScala/Documentation/Categories.png?raw=true" height="400px">

<p>And these produced this feautures file.</p>
<img src="https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%203/FuzzyImageClassificationScala/Documentation/features.jpg?raw=true" height="400px">

<p>We then ran our object detection program on our sample video. It successfuly found the images and showed them in a box. An example of object detection is:</p>
<img src="https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%203/FuzzyImageClassificationScala/Documentation/ham2.png?raw=true" height="400px">

<br>
<p>Now we ran the decision tree model and confusion matrix and accuracy was generated based on our model.</p>
<img src="https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%203/FuzzyImageClassificationScala/Documentation/Dec%20Tree.png?raw=true" height="400px">
<br>
<p>Now we ran the random forrest model and confusion matrix and accuracy was generated based on our model.</p>
<img src="https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%203/FuzzyImageClassificationScala/Documentation/RFconfusionmatrix.jpg?raw=true" height="400px">
<br>
<p>Now we ran the naive bayes model and confusion matrix and accuracy was generated based on our model.</p>
<img src="https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%203/FuzzyImageClassificationScala/Documentation/NBconfusionmatrix.jpg?raw=true" height="400px">

Note: Models need a lot more training data to actually produce a good accuracy rating. Based on our dataset, based on our dataset, the accuracies given are not acceptable. A lot more training dataset is needed.

<hr><hr><br><br>
<h1> Lab 3 Part 2 Android Application</h1>

Clarifai API
Clarifai provides image and video recognition as a service. It provides a simple avenue to predictions by having you just send it inputs ( image or video). It provides different models focus on what you want to be predicted. For my group, we will be using the food model.
