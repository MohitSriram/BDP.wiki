# Icp_spark 7

## Big Data Programming ICP7 for Spark

## In Class Programming 7

## TOOLS USED

python is installed and variables are set. spark is set and the environment variables are set. winutils are set up. all packages are installed and pip also.

## APPROACHES
## NAIVE BAYES
The first algorithm we take here is naive bayes where the dataset is already given in the source which we have taken and downloaded. The dataset taken is adult .csv file on which rdd was created. here we have given input as labeled point of the rdd and output is generated as naive bayes algorithm as showing the accuracy. The code is in the below screenshot.


![](https://github.com/MohitSriram/BDP/blob/master/ICP-14/Documantation/1.JPG)

![](https://github.com/MohitSriram/BDP/blob/master/ICP-14/Documantation/2.JPG)

![](https://github.com/MohitSriram/BDP/blob/master/ICP-14/Documantation/3.JPG)

b.Decision tree
This is nothing but the greedy algorithms. here it does the recurrsive binary partitioning and each partitioin is chosen by selecting the best splits in order to maximize the information gain at a tree node. as here rdd is given as input and the classifier is runned and the accuracy is produced.

![](https://github.com/MohitSriram/BDP/blob/master/ICP-14/Documantation/4.JPG)

![](https://github.com/MohitSriram/BDP/blob/master/ICP-14/Documantation/5.JPG)

![](https://github.com/MohitSriram/BDP/blob/master/ICP-14/Documantation/6.JPG)

![](https://github.com/MohitSriram/BDP/blob/master/ICP-14/Documantation/7.JPG)

## C.Random forest
RANDOM FOREST random forests are the learning methods for the classification and regression and also the others that happens by constructing mutltitude of decision trees at training time .then output of the mean prediction of the individual trees is shown.

![](https://github.com/MohitSriram/BDP/blob/master/ICP-14/Documantation/8.JPG)

![](https://github.com/MohitSriram/BDP/blob/master/ICP-14/Documantation/9.JPG)

![](https://github.com/MohitSriram/BDP/blob/master/ICP-14/Documantation/10.JPG)

## 2.CLUSTERING
### a.K-Means
This is a clustering algorithm that clusters the data points into defined number of clusters. we have taken the diabetics patients csv file is loaded and rdd is created and also vector is created and conversion of the categorical to numerical is done. after that predictions are made and cluster centers are shown.

![](https://github.com/MohitSriram/BDP/blob/master/ICP-14/Documantation/11.JPG)

![](https://github.com/MohitSriram/BDP/blob/master/ICP-14/Documantation/12.JPG)

![](https://github.com/MohitSriram/BDP/blob/master/ICP-14/Documantation/13.JPG)

## 3.Regression:
## a.Linear Regression
First is the linear regression for which is performed on the csv file and iterations and transformations are also done on the data. after fitting the data the model is run. the output shown below shows the iterations , residuals and rmse.

![](https://github.com/MohitSriram/BDP/blob/master/ICP-14/Documantation/14.JPG)

![](https://github.com/MohitSriram/BDP/blob/master/ICP-14/Documantation/15.JPG)

![](https://github.com/MohitSriram/BDP/blob/master/ICP-14/Documantation/16.JPG)

![](https://github.com/MohitSriram/BDP/blob/master/ICP-14/Documantation/17.JPG)

![](https://github.com/MohitSriram/BDP/blob/master/ICP-14/Documantation/18.JPG)

## b.Logistic Regression
Second one is the logistic regression which is the another statistical model which uses the logistic function which models the binary dependent variable. here the regression is run on the fitted data and the csv file is also given. The output is also shown in the below screenshots.



![](https://github.com/MohitSriram/BDP/blob/master/ICP-14/Documantation/19.JPG)

![](https://github.com/MohitSriram/BDP/blob/master/ICP-14/Documantation/20.JPG)

![](https://github.com/MohitSriram/BDP/blob/master/ICP-14/Documantation/21.JPG)