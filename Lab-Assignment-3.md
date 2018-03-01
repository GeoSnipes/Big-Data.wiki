<h4>Sub-Team Members</h4>
<p>5-2 15 Naga Venkata Satya Pranoop Mutha</p><p>5-2 23 Geovanni West</p>

<hr>
<h1>Lab 3 Part 1</h1>

<p>Use the project dataset for Image Classification or Object Detection Problem. Handle fuzzy classification/ object detection task using at least two classification algorithms (e.g.,  Decision  Tree, Random Forest, Naïve Bayes). Report the accuracy and confusion matrix obtained.In the Wiki Page, include a brief description of your dataset and your approach and results for image classification.</p>

<h3>Decision Tree Model</h3>
<p>Decision Trees (DTs) are a form of non-parametric supervised learning method used in classification and regression machine learning. The main objective is to develop a model that predicts the value of a target variable by learning simple decision rules inferred from the data features.</p>

<h3>Random Forest Model</h3>
<p>Random forests use forms an ensemble technique for either classification or regression problems. They operate by creating numerous decision tree and give you the best tree with the best result.</p>

<h3>Naive Bayes Model</h3>
<p>Naive Bayes classifiers are a family of simple probabilistic classifiers based on applying Bayes theorem with strong independence assumptions between the features.</p>

<h3>Confusion Matrix</h3>
<p>A confusion matrix is a tabular representation of the performance of a classification model on a set of test data for which the true values are known.</p>

<img src="http://www.dataschool.io/content/images/2015/01/confusion_matrix2.png">

<hr>
<p>First, we ran our feature extraction on our three categories of training images: pizza, fries, and hamburgers. These categories are just a small sample of what will be in our final project</p>
<img src="https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%203/FuzzyImageClassificationScala/Documentation/Categories.png?raw=true" height="400px">

<p>And these produced this features file.</p>
<img src="https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%203/FuzzyImageClassificationScala/Documentation/features.jpg?raw=true" height="400px">

<p>We then ran our object detection program on our sample video. It successfully found the images and showed them in a box. An example of object detection is:</p>
<img src="https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%203/FuzzyImageClassificationScala/Documentation/pizza2.png?raw=true" height="400px">
<img src="https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%203/FuzzyImageClassificationScala/Documentation/fries2.png?raw=true" height="400px">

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

<h1>Lab 3 Part 2</h1>

### **a. Image classification/object detection using Clarifai API** 

**Clarifai API:** This is a powerful visual recognition API. Its main features are:
* Automatically tag our images and video by content. It searches and analyzes our visual data without relying on additional text descriptions.
* We can even find similar images too. 

To generate the API key for Clarifai, we go to [https://www.clarifai.com/api](https://www.clarifai.com/api)
![](https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%203/AndroidImageClassificationusingClarifai/Documentation/Clarifai%20API.png)

**`This is the source code in Android for calling Clarifai API:`**
![](https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%203/AndroidImageClassificationusingClarifai/Documentation/source%20code.png)

**`Home Page:`**
![](https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%203/AndroidImageClassificationusingClarifai/Documentation/Clarifai%20Start.jpg)

**`Selecting Photos from Gallery or Local:`**
![](https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%203/AndroidImageClassificationusingClarifai/Documentation/Select%20from%20photos.jpg)

![](https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%203/AndroidImageClassificationusingClarifai/Documentation/select%20options.jpg)

**`Outputs for various examples:`**

### Output 1: Driving License Board

![](https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%203/AndroidImageClassificationusingClarifai/Documentation/example%201.jpg)

### Output 2: Place with flag

![](https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%203/AndroidImageClassificationusingClarifai/Documentation/example%202.jpg)

### Output 3: Bicycle

![](https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%203/AndroidImageClassificationusingClarifai/Documentation/example%203.jpg)

[Click here for Source Code](https://github.com/GeoSnipes/Big-Data/tree/master/lab_assignments/Lab%203/AndroidImageClassificationusingClarifai/Source)
