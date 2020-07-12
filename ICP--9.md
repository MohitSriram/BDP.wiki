# Big Data Programming ICP2 for Spark

## Objective:
1.K-Means Clustering Algorithm 

2.Create a Map-Reduce Program to perform Merge-Sort Algorithm in Spark.

 3.Implement Depth First Search in Graph in Apache Spark. Tools Used: Intellij IDE using the scala plugin

### Tools Used:
Intellij IDE using the scala plugin
### Algorithm:
##  K-Means Clustering Algorithm 
we use KNN to find the average of nearest neighbours
### code snippet:

![](https://github.com/MohitSriram/BDP/blob/master/ICP-9/Documantation/8.JPG)

### output:

![](https://github.com/MohitSriram/BDP/blob/master/ICP-9/Documantation/9.JPG)
## Merge Sort Algorithm:

Merge Sort is Divide and Conquer method which divides the input array in two halves where it calls for the two halves. Then it merges sorted halves.
### code snippet:


![](https://github.com/MohitSriram/BDP/blob/master/ICP-9/Documantation/10.JPG)
Here array is given as input that is,

arr = Array(10,81,5,700,455,55)

This array is sent to mergesort() where the mid value is found out by dividing the first and last value by 2. divison function is called and then the merge is also called where the lengths of each sub arrays are found in which left and right arrays are created temporarily. Loading and comparison on these two arrays are done. Here the elements which is less than the other one in another array that is put in the merged array. Below depicts the output for the following code.

### output:


![](https://github.com/MohitSriram/BDP/blob/master/ICP-9/Documantation/11.JPG)

## Depth First Search Algorithm:


The depth first search is the algorithm for traversing tree and it starts with the tree root and the goes to all the neighboring nodes at the present depth to moving on to the nodes in the next level.

### code snippet:



![](https://github.com/MohitSriram/BDP/blob/master/ICP-9/Documantation/12.JPG)

### output:


![](https://github.com/MohitSriram/BDP/blob/master/ICP-9/Documantation/13.JPG)
