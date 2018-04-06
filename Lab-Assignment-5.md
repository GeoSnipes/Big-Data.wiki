<h4>Sub-Team Members</h4>
<p>5-2 15 Naga Venkata Satya Pranoop Mutha</p><p>5-2 23 Geovanni West</p>

<hr>
<h1>Lab 5</h1>
<ul>Write a TensorFlow program for the following Task:<br>
<li>1. UseCNN for your project dataset</li>
<li>2. Use Inception Model on your dataset</li>
<li>3. Use FLASK for creating Web Application for your dataset.</li></ul>

<h3>Data Set</h3>
<p>The data set used in this assignment is 5 classes of different foods. The classes are images of 5 different categories as follows: applepie, babybackribs, beefcarpaccio, caesarsalad, and chickenwings. Each class contains about 1000 images.</p>
<hr>
<h2>Results</h2>
<h4>CNN</h4>
<img src="https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%205/Documentation/CNN%20Accuracy.png?raw=true">
<p>This model may not be appropriate to use with our datatset. It gave a testing accuracy of only 41%. I also tried setting the number of steps/iterations to 2000, it resulted with a 92% training accuracy but the testing accuracy barely increased with a value of 44%.</p>
<br>
<img src="https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%205/Documentation/CNN%20Tensorflow%20cross%20entropy.png?raw=true"><br><br>
<h4>Inception</h4>
<img src="https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%205/Documentation/Inception%20Accuracy.png?raw=true">
<p>The inception model provided a much better result of 87.5% testing accuracy</p>
<br>
<img src="https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%205/Documentation/Inception%20tensorflow%20cross%20entropy%20and%20accuracy.png?raw=true">

<hr>
<h2>Flask Web App Using Inception</h2>
<p>The model does a good job in predicting the food.</p>
<h3>Test1</h3>
<img src="https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%205/Documentation/webapp1.png?raw=true">
<img src="https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%205/Documentation/webapp1flask.png?raw=true">
<p>Gave a 40% probabilty match that the food was caser salad</p><br>
<h3>Test2</h3>
<img src="https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%205/Documentation/webapp2.png?raw=true">
<img src="https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%205/Documentation/webapp2flask.png?raw=true">
<p>Gave a 52% probabilty match that the food was barbecue ribs. Can also motice that chicken wings was a not too far second with 29% probablity match.</p><br>

<br><br>
[Click here for Source Code](https://github.com/GeoSnipes/Big-Data/tree/master/lab_assignments/Lab%205/Source)
