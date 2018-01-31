ICP Team Id: 5-2

Member 1 : Pranoop Mutha
Class id: 15

Member 2 Name: Geovanni, West
Class id: 23


Contribution: We both contributed equally towards this assignment.

**The Objective of the Lab Assignment 1 is: **

Write Spark Transformations and Actions to find the users who have rated more than 25 items.
Create GitHub Account
CreateZenHubTool Account
**Spark Transformations and Actions: **
Transformations is a function that produces new RDD from the existing RDDs. It takes RDD as input and produces one or more RDD as output.

Actions are performed that does not change the RDD data. It performs action on the data without changing the data.

ReduceByKey() : When called on a dataset of (K, V) pairs, returns a dataset of (K, V) pairs where the values for each key are aggregated using the given reduce function func, which must be of type (V,V) => V.

sortByKey(): When called on a dataset of (K, V) pairs where K implements Ordered, returns a dataset of (K, V) pairs sorted by keys in ascending or descending order, as specified in the boolean ascending argument.

filter(): Returns a new dataset formed by selecting those elements of the source on which func returns true