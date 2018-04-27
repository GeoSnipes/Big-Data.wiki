<h4>Sub-Team Members</h4>
<p>5-2 15 Naga Venkata Satya Pranoop Mutha</p>
<p>5-2 23 Geovanni West</p>

<hr>>
<h3>Create the Following Android Applications:</h3>
<h5>
    <ul>
        <li>TensorFlow Server REST API & Web Client</li>
        <li>Image Classification using Tensorflow Lite</li>
    </ul>
</h5>
<p>Compare and contrast the results from all the three approaches</p>
<hr>
<h4>Dataset</h4>
<p>The dataset used in this assignment is 10 classes of different foods. The classes are images of 10 different categories are as follows:</p>
<ul>
    <li>caesar_salad</li>
    <li>caprese_salad</li>
    <li>donuts</li>
    <li>dumplins</li>
    <li>frenchfries</li>
    <li>greek_salad</li>
    <li>guacamole</li>
    <li>hotdogs</li>
    <li>risotto</li>
    <li>sushi</li>
</ul>
<p>Each class contains about 300 images which was used to train the model.</p>
<hr>
<br><br>

<h2>Android Client connecting to Tensorflow Server Using REST API</h2>

<img src="https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%206/Documentation/FlaskExamplePred.png?raw=true">
<p>Web Server Results</p>
<br>
<img src="https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%206/Documentation/FlaskPredonAndroid.png?raw=true" height="500px">
<p>Response received from Web Server</p>

<p>The server code was unchanged from Lab 5. <br><br> New code was created in order to create a connection between the Android app and the Tensorflow Web Server. The app takes a picture of the food and then converts it into base64 (used by the web server)
    and wrapped into a JSON formatted object. It then forwards this data to the server using the POST method.
    <br><br> The server then takes this data and runs Tensorflow to get a prediction and replies back with its best result.</p>

<hr><br><br>
<h2>Tensorflow Lite Application</h2>
<p>After getting our model converted we tested it and it successfully worked.</p>
<img src="https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%206/Documentation/TFLite%20Fries.png?raw=true" height="500px"/>

<p>It was noted that the longer the time given for the application to focus on the image the better the prediction probability became. For example, on first look it gave a 62% chance that it was french fries, then around 4 seconds later it had raised to 94%.</p>