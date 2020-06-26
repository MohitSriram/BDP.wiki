# In Class Programming 5

## Objective:

1.Use Sqoop to import and export mySQL Tables to HDFS.

2.Create Hive Tables through HQL Script, Use Sqoop to import and export tables to Relational Databases

3.Perform three queries from databases

## Task-1

First start mysql and create a table and put data in it and using the import statement all the data are transferred from mysql to hdfs. Then again create a table with the same parameters on mysql and do not put any data, we will use the export command to transfer the data from hdfs to mysql.

### SQL
![](https://github.com/MohitSriram/BDP/blob/master/ICP-5/Documentation/1.PNG)

### Hadoop import
![](https://github.com/MohitSriram/BDP/blob/master/ICP-5/Documentation/2.PNG)

### SQL
![](https://github.com/MohitSriram/BDP/blob/master/ICP-5/Documentation/3.PNG)

### Hadoop export
![](https://github.com/MohitSriram/BDP/blob/master/ICP-5/Documentation/4.PNG)

## Task -2

The data is been tranferred between mysql and hive using import and export commands.Same as the above approach

### Hive
![](https://github.com/MohitSriram/BDP/blob/master/ICP-5/Documentation/2.1.PNG)

### Hadoop export
![](https://github.com/MohitSriram/BDP/blob/master/ICP-5/Documentation/2.2.PNG)

### SQL
![](https://github.com/MohitSriram/BDP/blob/master/ICP-5/Documentation/2.3.PNG)

### Hive
![](https://github.com/MohitSriram/BDP/blob/master/ICP-5/Documentation/2.4.PNG)

### SQL
![](https://github.com/MohitSriram/BDP/blob/master/ICP-5/Documentation/2.5.PNG)

## Task-3

In this we load the data into mysql and then it is imported into hive.

### Creating a table named shakespeare in sql and Loading the data present in all-shakespeare.txt in to table shakespeare
![](https://github.com/MohitSriram/BDP/blob/master/ICP-5/Documentation/3.1.PNG)

### Importing data present in mysql table to hive table and Applying Statistics query on shakespeare table (hive):
![](https://github.com/MohitSriram/BDP/blob/master/ICP-5/Documentation/3.2.PNG)

### Applying Word count query on Shakespeare table(hive):
![](https://github.com/MohitSriram/BDP/blob/master/ICP-5/Documentation/3.3.PNG)

### Applying pattern query on shakespeare(hive):
![](https://github.com/MohitSriram/BDP/blob/master/ICP-5/Documentation/3.4.PNG)