<h4>Sub-Team Members</h4>
<p>5-2 15 Naga Venkata Satya Pranoop Mutha</p><p>5-2 23 Geovanni West</p>

<hr>
<h1>ICP 10</h1>
<hr>

### `Objective:`
<p>Using the inception model:</p>
 
1. Train the given dataset(given in source code) for 100 iterations and report accuracy
1. Provide TensorBoardvisualizations for Training, weights, loss etc. and validation.

####  Inception
Inception-v3 is trained for the ImageNet Large Visual Recognition Challenge using the data from 2012. This is a standard task in computer vision, where models try to classify entire images into 1000 classes.
<hr>
<h1>Running</h1>
Adjusting the iterations to 100:
<img src="https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp10/documentation/increment100.jpg?raw=true">
<br><br>
Final test accuracy was 87.3%
<img src='https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp10/documentation/trainAccuracy100iter.jpg?raw=true'>
<br><br>
After changing to 200 iterations, the final test accuracy was 89.9%
<img src='https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp10/documentation/trainAccuracy200iter.jpg?raw=true'>
<br><br>
Self-test:
The first image saw a 91.5% match of tulips.
<img src='https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp10/documentation/testimg1.jpg?raw=true'>
<br><br>
The second image saw a 49.6% match for roses and a 43.9% match for sunflowers.
<img src='https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp10/documentation/testimage2.jpg?raw=true'>

<br><br><br>
<h3>Tensorflow</h3>
Tensorflow visualisations are as follows. The data is based off the 200 iteration run.:
<br>
Accuracy and Cross Entropy<br>
<img src='https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp10/documentation/acc_and_crossentropy.jpg?raw=true'>
<br><br>
Activation<br>
<img src='https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp10/documentation/activation.jpg?raw=true'>
<br><br>
Bias Mean<br>
<img src='https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp10/documentation/bias_summary_mean.jpg?raw=true'>
<br><br>
Weights Mean<br>
<img src='https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp10/documentation/weights_summary_mean.jpg?raw=true'>
<br><br>
Bias and weight Histogram<br>
<img src='https://github.com/GeoSnipes/Big-Data/blob/master/ICP/icp10/documentation/bias_and_weights_histogram.jpg?raw=true'>

