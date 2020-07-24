# Big Data Programming ICP6 for Spark

## OBJECTIVE:

Part –1:

1.Import the dataset as a csv file and create data framesdirectly on import than create graph out of the data frame created.

2.Triangle Count

3.Find Shortest Paths w.r.t. Landmarks

4.Apply Page Rank algorithm on the dataset.

5.Save graphs generated to a file.

Bonus:

1.Apply Label Propagation Algorithm

2.Apply BFS algorithm

## DATASET
https://umkc.box.com/s/vaji06fsdw8bmajg3ndh62v2o1hqpqvv

## FEATURES
Intellij with scala plugin

## APPROACHES
IMPORTING DATASET AND CREATING DATAFRAMES

Here we are importing the stations.csv and trips.csv files and are creating the dataframes on the import statement and also printing the schema. We can see from the screenshot below.



![](https://github.com/MohitSriram/BDP/blob/master/ICP-13/Documantation/1.JPG)

![](https://github.com/MohitSriram/BDP/blob/master/ICP-13/Documantation/2.JPG)

![](https://github.com/MohitSriram/BDP/blob/master/ICP-13/Documantation/3.JPG)

![](https://github.com/MohitSriram/BDP/blob/master/ICP-13/Documantation/4.JPG)

![](https://github.com/MohitSriram/BDP/blob/master/ICP-13/Documantation/5.JPG)

## TRIANGLE COUNT
Triangle count do compute the number of triangles passing through each vertex. The algorithm for the triangle cout is as follows:

### CODE SNIPPET

![](https://github.com/MohitSriram/BDP/blob/master/ICP-13/Documantation/6.JPG)

### OUTPUT:

![](https://github.com/MohitSriram/BDP/blob/master/ICP-13/Documantation/7.JPG)

## SHORTEST PATH

In the below code we compute the shortest path it took from source to destination with respect to landmarks. The shortest path in scala is nothing but the Dijkstra's algorithm

### CODE SNIPPET:


![](https://github.com/MohitSriram/BDP/blob/master/ICP-13/Documantation/8.JPG)

### OUTPUT:

![](https://github.com/MohitSriram/BDP/blob/master/ICP-13/Documantation/9.JPG)

## PAGE RANK ALGORITHM

Page rank algorithm is the algorithm used by google search to rank weights in their search engines and this is named after larry page

### CODE SNIPPET:

![](https://github.com/MohitSriram/BDP/blob/master/ICP-13/Documantation/10.JPG)

### OUTPUT:

![](https://github.com/MohitSriram/BDP/blob/master/ICP-13/Documantation/11.JPG)



![](https://github.com/MohitSriram/BDP/blob/master/ICP-13/Documantation/12.JPG)

## BONUS:


## BREADTH FIRST SEARCH:

### CODE SNIPPET

![](https://github.com/MohitSriram/BDP/blob/master/ICP-13/Documantation/13.JPG)

### OUTPUT:



![](https://github.com/MohitSriram/BDP/blob/master/ICP-13/Documantation/14.JPG)

## SAVING FILE

### CODE SNIPPET:

![](https://github.com/MohitSriram/BDP/blob/master/ICP-13/Documantation/15.JPG)

### OUTPUT

![](https://github.com/MohitSriram/BDP/blob/master/ICP-13/Documantation/16.JPG)

