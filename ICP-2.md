# Hadoop MapReduce and Hadoop Distributed File System (HDFS)
### Using any IDE like Intellij or Eclipse Run on hadoop clusters
### Approach:
1. Fist  java project was created to implement MapReduce functionality, here external JARs file of Hadoop and client were added.

2. A class WordCount was created with the necessary code, the project after resolving the errors was exported as a JAR file.

3. A directory was created using the -mkdir command, called input. The file on which the MapReduce. It was added to the folder from the local system using -put command.

4. Map reduce function was impleneted using the command- hadoop jar /location/of/jar classname /input/filename output. The output of the function is stored in the output folder.

5. Finally, results were visualized using HUE.

### 1.Counting the frequency of words in the given input with MapReduce algorithm

### Code

![](https://github.com/MohitSriram/BDP/blob/master/ICP-2/Documentation/5.PNG)

### Output


![](https://github.com/MohitSriram/BDP/blob/master/ICP-2/Documentation/1.PNG)

![](https://github.com/MohitSriram/BDP/blob/master/ICP-2/Documentation/2.PNG)

![](https://github.com/MohitSriram/BDP/blob/master/ICP-2/Documentation/3.PNG)

### 2.Counting the frequency of words in given text file that starts with letter ‘a’
### Code
![](https://github.com/MohitSriram/BDP/blob/master/ICP-2/Documentation/6.PNG)

### Output

![](https://github.com/MohitSriram/BDP/blob/master/ICP-2/Documentation/4.PNG)

### 3.Bonus Question

![](https://github.com/MohitSriram/BDP/blob/master/ICP-2/Documentation/Capture.PNG)

