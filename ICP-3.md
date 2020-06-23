# ICP-3

## Matrix Multiplication program using map reduce algorithm.

 We have  one main class for the matrix multiplication in which we have two classes that are the mapper and reduce classes.

 Suppose we have two matrices as m and n in the mapper phase, each element of both the matrices are divided into key and value pairs so the tuples for m matrix is in the form of (i,j,m[i,j]) and n matrix tuples are (j,k,n[j,k]). In this phase the key and value pairs are generated in the form of (i,k)(m,j,mij). 

 After this it goes to the reducer phase where the inner product of the first element in the first row and first element in the first column of the second matrix and this goes on and we get A*B matrix and each element in the result matrix is the unit of computation.

### MatrixMultiplication.java


### Reducer Class
![](https://github.com/MohitSriram/BDP/blob/master/ICP-3/Documentation/14.PNG)

### Mapper Class
![](https://github.com/MohitSriram/BDP/blob/master/ICP-3/Documentation/15.PNG)

### pom.xml
![](https://github.com/MohitSriram/BDP/blob/master/ICP-3/Documentation/13.PNG)

### Terminal
![](https://github.com/MohitSriram/BDP/blob/master/ICP-3/Documentation/12.PNG)

## Output

![](https://github.com/MohitSriram/BDP/blob/master/ICP-3/Documentation/10.PNG)

![](https://github.com/MohitSriram/BDP/blob/master/ICP-3/Documentation/11.PNG)