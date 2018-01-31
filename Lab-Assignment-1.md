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


**Spark Transformations and Actions: **
Transformations is a function that produces new RDD from the existing RDDs. It takes RDD as input and produces one or more RDD as output.

Actions are performed that does not change the RDD data. It performs action on the data without changing the data.

ReduceByKey() : When called on a dataset of (K, V) pairs, returns a dataset of (K, V) pairs where the values for each key are aggregated using the given reduce function func, which must be of type (V,V) => V.

sortByKey(): When called on a dataset of (K, V) pairs where K implements Ordered, returns a dataset of (K, V) pairs sorted by keys in ascending or descending order, as specified in the boolean ascending argument.

filter(): Returns a new dataset formed by selecting those elements of the source on which func returns true