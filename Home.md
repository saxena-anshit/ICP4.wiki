# **Introduction**

This ICP is about how to carry out transformations and actions using Apache Spark. For this we need to learn how spark works and what is an RDD.

## RDD - Resilient Distributed Datasets

RDD is a fundamental data structure of Spark which is immutable distributed collection of objects, divided into logical partitions. So we manipulate it using python objects to extract data out of datasets.

## Objectives
Performing at least 3 transformations and actions

### Installing Spark:

Command: pip install pyspark

### Importing the spark library and related packages

![](https://github.com/saxena-anshit/ICP4/blob/master/screenshorts/import.png)

### Reading the data file

![](https://github.com/saxena-anshit/ICP4/blob/master/screenshorts/readfile.png)

### The Data File Used for this ICP

![](https://github.com/saxena-anshit/ICP4/blob/master/screenshorts/datafile.png)

### Using map() Transformation with collect() action

map(func) - Returns a new distributed dataset formed by passing each element of the source through a function func. 

collect() - Return all the elements of the dataset as an array at the driver program. This is usually useful after a filter or other operation that returns a sufficiently small subset of the data. 

![](https://github.com/saxena-anshit/ICP4/blob/master/screenshorts/mapcode.png)

Line 1: Reads the file

Line 2: Splits the elements using map() transformation

Line 3: Chooses a column, in this case "Partner", using map() transformation

Line 4: Using collect() action printing the output

And the output: 
![](https://github.com/saxena-anshit/ICP4/blob/master/screenshorts/mapoutput.png)

### Using map(), distinct() Transformation with collect() action

distinct([numPartitions])) - Returns a new dataset that contains the distinct elements of the source dataset.

![](https://github.com/saxena-anshit/ICP4/blob/master/screenshorts/distinctcode.png)

Line 1: Reads the file

Line 2: Splits the elements using map() transformation

Line 3: Chooses a column, in this case "MultipleLines", using map() transformation

Line 4: Separates the distinct elements, using distinct() transformation

Line 5: Using collect() action printing the output

And the output: 

![](https://github.com/saxena-anshit/ICP4/blob/master/screenshorts/distinctoutput.png)

### Using map(), reduceByKey() Transformation with collect() action

reduceByKey(func, [numPartitions]) - When called on a dataset of (K, V) pairs, returns a dataset of (K, V) pairs where the values for each key are aggregated using the given reduce function func, which must be of type (V,V) => V. Like in groupByKey, the number of reduce tasks is configurable through an optional second argument. 

![](https://github.com/saxena-anshit/ICP4/blob/master/screenshorts/reducybykeycode.png)

Line 1: Reads the file

Line 2: Splits the elements using map() transformation

Line 3: Chooses a column, in this case "Gender", using map() transformation

Line 4: Essentially finds out how many time the element is used, using reduceByKey() transformation

Line 5: Using collect() action printing the output

And the output: 

![](https://github.com/saxena-anshit/ICP4/blob/master/screenshorts/reducybykeyoutput.png)

### Using map(), filter() Transformation with collect() action

filter(func) - Return a new dataset formed by selecting those elements of the source on which func returns true. 

![](https://github.com/saxena-anshit/ICP4/blob/master/screenshorts/filtercode.png)

Line 1: Reads the file

Line 2: Splits the elements using map() transformation

Line 3: Filters the whole document searching for the term "105.5" using filter() transformation and the stores the rows with this term in df4 using collect() action

Line 4: Prints the result

And the output: 

![](https://github.com/saxena-anshit/ICP4/blob/master/screenshorts/filteroutput.png)

### Using collect(), take(n) and count() actions

collect() - Return all the elements of the dataset as an array at the driver program This is usually useful after a filter or other operation that returns a sufficiently small subset of the data

count() - Return the number of elements in the dataset

take(n) - Return an array with the first n elements of the dataset

![](https://github.com/saxena-anshit/ICP4/blob/master/screenshorts/actionscode.png)

![](https://github.com/saxena-anshit/ICP4/blob/master/screenshorts/actionsouput.png)

## References

Spark Guide - https://spark.apache.org/docs/latest/rdd-programming-guide.html

Source Code - https://github.com/saxena-anshit/ICP4

Report - https://github.com/saxena-anshit/ICP4/wiki/