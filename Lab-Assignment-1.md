ICP Team Id: 5-2

Member 1 : Pranoop Mutha
Class id: 15

Member 2 Name: Geovanni, West
Class id: 23

For this assignment, we have done in both Python by Geo and Scala by Pranoop. There is an equal contribution from both of us.

**Objective:**

* Using Spark Transformations and Actions,we need to find the users who have rated more than 25 items from a movielens data set which consists of 1,00,000 movie ratings by 943 users on 1682 items.
* Create GitHub Account
* CreateZenHubTool Account with 3 milestones, and atleast 5 issues and show the analytics graph.


**Spark Transformations and Actions:**
<p>A Spark transformation simply calls a Spark job, which may be written in Scala or Python and use SQL and Hive contexts. The Spark job resides in jar files or Python script files.</p>

<p>Transformations is a function that produces new RDD from the existing RDDs. It takes RDD as input and produces one or more RDD as output.Actions are performed that does not change the RDD data. It performs action on the data without changing the data.</p>

The below transformations and actions are being used by us in this lab assignment.

* **map(func)** : Return a new distributed dataset formed by passing each element of the source through a function func.

* **filter(func)** : 	Return a new dataset formed by selecting those elements of the source on which func returns true.

* **reduceByKey(func,[numTasks])** : When called on a dataset of (K, V) pairs, returns a dataset of (K, V) pairs where the values for each key are aggregated using the given reduce function func, which must be of type (V,V) => V. Like in groupByKey, the number of reduce tasks is configurable through an optional second argument.

* **sortByKey([ascending], [numTasks])** :  When called on a dataset of (K, V) pairs where K implements Ordered, returns a dataset of (K, V) pairs sorted by keys in ascending or descending order, as specified in the boolean ascending argument.

* **saveAsTextFile** : rite the elements of the dataset as a text file (or set of text files) in a given directory in the local filesystem, HDFS or any other Hadoop-supported file system. Spark will call toString on each element to convert it to a line of text in the file.

**Input Data**
<p>we have taken movielens data set which consists of 1,00,000 movie ratings by 943 users on 1682 items.</p>

![](https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%201/documentation/Input%20data.png)
<br>

**Scala Code performing Spark Transformations and Actions**
<p>Here we have used initially the split function to split the columns separated by Tab. Then we mapped first column as a key and the each of the key to value 1. Then, we performed a reduceByKey transformation which works as a count function, giving number of times the key gets repeated, then we sorted out the duplicates, filtered the data for having value greater than 25 using filter command and then sorted the results in the descending order using sortBy transformation. Finally we saved the results into text file using saveAsTextFile Action.</p>

![](https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%201/documentation/lab%201%20scala%20code.png)

**Python Code to Transform and perform Actions**
![](https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%201/documentation/la1_code.png)
<br>

**Output from Python**

![](https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%201/documentation/la1_partoutput.png)

**Output from Scala**

![](https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%201/documentation/scala%20op%201.png)
<br>
<br>
![](https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%201/documentation/scala%20op%202.png)
<br>
<br>
![](https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%201/documentation/scala%20op%203.png)
<br>
<br>
![](https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%201/documentation/scala%20op%204.png)
<br>
<br>
![](https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%201/documentation/scala%20op%205.png)
<br>
<br>


**GitHub Account**

**Github Remote Repository:**
<p> We have created the Github Repository named Bigdata in Geo's github</p>

![](https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%201/documentation/github%20repo.png)

**Cloning the repository to desktop:**
<p> I then cloned it to the local and made changes to the source code for scala. Similarly , he made for the Python and included our screen shots</p>

![](https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%201/documentation/github%20clone.png)

**Cloned folder in local:**
<p> This is the folder after cloning into our local system</p>

![](https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%201/documentation/folder%20in%20local%20system.png)

**LabAssignments and ICP folder in the main folder:**
![](https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%201/documentation/lab%20assignments%20folder.png)

**Lab 1 Folder:**
<p>Displaying Lab 1 Folder</p>

![](https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%201/documentation/lab1%20folder.png)

**Documentation and Source folders in Lab 1:**
<p> Created documentation and source folders in the Lab 1 folder</p>

![](https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%201/documentation/doc%20and%20source.png)

**Screenshots in documentation folder:**
<p> Inlcuded screenshots in the documentation folder</p>

![](https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%201/documentation/scrnshots%20doc.png)

**Source code for Python and Scala in Source Code Folder:**
<p>Included source code in the src folder</p>

![](https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%201/documentation/source%20code%20folder.png)

**Zenhub:**

**Issues:**
![](https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%201/documentation/Issues.png)

**Zenhub Board:**
![](https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%201/documentation/board.png)

**Milestones**
![](https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%201/documentation/Milestones.png)

**Burndown Charts or Graphs:**

![](https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%201/documentation/bd%201.png)
<br>
<br>
![](https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%201/documentation/bd%202.png)
<br>
<br>
![](https://github.com/GeoSnipes/Big-Data/blob/master/lab_assignments/Lab%201/documentation/bd%203.png)


Source Code Link:
Scala: https://github.com/GeoSnipes/Big-Data/tree/master/lab_assignments/Lab%201/src/Scala/CS5542-Lab1-SourceCode/Spark%20WordCount
Python: https://github.com/GeoSnipes/Big-Data/tree/master/lab_assignments/Lab%201/src/Python

