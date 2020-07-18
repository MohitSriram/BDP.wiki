# BigDataProgramming-Spark-ICP4

## Introduction:
This in class programming is about spark streaming.

### Task 1:

first task we have to write a program to take a file as input and divide it into log files Input:

![](https://github.com/MohitSriram/BDP/blob/master/ICP-11/Documantation/1.PNG)

it shows the log file generation in data streaming. In file code when we run it it creates 30 files one after the other in a interval of 5 seconds and these files are stores the content from lorem.txt using the code and all the files created under the log folder. Whereas in the streaming code it creates the streaming of data from the txt files that are created from the file.py code. streaming will execute each in 3 seconds of time and here we are finding the word count from each file we are reading. First we run the file.py code and the log txt files creation continues and at the same time the streaming.py code also executes where we see the word count. Below are the screenshots which show the output.
![](https://github.com/MohitSriram/BDP/blob/master/ICP-11/Documantation/2.PNG)

### Output:
![](https://github.com/MohitSriram/BDP/blob/master/ICP-11/Documantation/5.PNG)


## Task-2:
first we create the streaming context with 2 threads and batch interval of 5 and a dstream is created which connect to hostname and port number. First here the lines are divided into words then we count each word in each batch and we print them. First we execute the tcp.py in pycharm while on the same side we need to open the command prompt and use netcat. for that first we need to install netcat. after installing while running the program we need to type the nc -l -p port number command then type some words. These words will be shown as the output in the execution part. Below you can see the outputs screenshot.

### Code:
![](https://github.com/MohitSriram/BDP/blob/master/ICP-11/Documantation/3.PNG)

![](https://github.com/MohitSriram/BDP/blob/master/ICP-11/Documantation/9.PNG)

### Output:
![](https://github.com/MohitSriram/BDP/blob/master/ICP-11/Documantation/7.PNG)

## Bonous:
### Code:
![](https://github.com/MohitSriram/BDP/blob/master/ICP-11/Documantation/4.PNG)
### Output:
![](https://github.com/MohitSriram/BDP/blob/master/ICP-11/Documantation/8.PNG)

