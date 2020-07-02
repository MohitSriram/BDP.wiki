# Question 2

## Objective:

Implement MapReduce algorithm to perform analysis on YouTube dataset. Like
1. Using dataset perform some Analysis and draw out some insights like what are the top 10 rated videos on YouTube.
2. Who uploaded the most number of videos.

## Dataset Description:

Column 1: Video id of 11 characters.

Column 2: Uploader of the video.

Column 3: Interval between the day of establishment of YouTube and the date of uploading of the video.

Column 4: Category of the video.

Column 5: Length of the video.

Column 6: Number of views for the video.

Column 7: Rating on the video.

Column 8: Number of ratings given for the video.

Column 9: Number of comments done on the videos.

Column 10: Related video ids with the uploaded video.

## Approach

Firstly, we download the dataset from [Youtubedata.txt](https://umkc.box.com/s/oiagnrbmolxzc0tdkjw5jxbcfecis0un) given store in hadoop we create a new directory Youtube/Input and put the youtubedata.txt.

![](https://github.com/MohitSriram/BDP/blob/master/Lab-1/Documantation/1.PNG)

### We have two stages, mapping stage then reducing them into a sum of videos in each category in the reduce stage and for this we maintain a list of the top 5 categories with the most videos.

### In the mapper we assign the video category as the key value. Some of the challenges are in case we have nil or incomplete. And we have the reduced phase where the we it have to count videos with the same category. Once the execution was finished, we add it to the array. And the code we have below:

![](https://github.com/MohitSriram/BDP/blob/master/Lab-1/Documantation/8.PNG) 

### Terminal

![](https://github.com/MohitSriram/BDP/blob/master/Lab-1/Documantation/2.PNG)

### Output:

![](https://github.com/MohitSriram/BDP/blob/master/Lab-1/Documantation/3.PNG)

### HUE

![](https://github.com/MohitSriram/BDP/blob/master/Lab-1/Documantation/4.PNG)

# Question 4

### 1.Idea of the project.

First Task we are given find the common friends we use the MapReduce algorithm. Here we have to develop an MapReduce algorithm that contains three classes Driver class it acts as main method and objects for the Mapper and Reducer class. The Mapper class the data is splitted using split funtions. And the reducer class the values are combined.

Second task to perform the map reduce for the youtube dataset. This is the part i have worked on. We are given two tasks to find the like what are the top 10 rated videos on YouTube. And who uploaded the most number of videos. First we have map and reduce function which the video category is the key value and the reduce gives the it have to count videos with the same category for the first task. For the second task the map the key value is the video id and the reducer rating containing top 10 videos in order of rating.

Third task we have hive and Sqlr to Apply 10 queries using knowledge of HIVEQl and Understanding the dataset. Now go to query section and apply 10 queries in the section named q.



### 2.Usage of the project in today’s World.

The first is useful for finding the mutual friends in between the friends this can increase the social network. This helps us some new people details who send the friend request by cheacking the friend request.

This is helpful to know which category videos are viewed most by the people and which are liked more.

It is mainly helpful to perform queries and retrieve data from the tables.

### 3.Portion of the project clearly which you have worked.

We have two stages, mapping stage then reducing them into a sum of videos in each category in the reduce stage and for this we maintain a list of the top 5 categories with the most videos.In the mapper we assign the video category as the key value. Some of the challenges are in case we have nil or incomplete. And we have the reduced phase where the we it have to count videos with the same category. Once the execution was finished, we add it to the array. 


### 4.Challenges you faced during the development process.

Biggest difficulty is understanding the problem completely. And when when working on the mapper and reducer phases we have some of the hidden test cases such as if there is no comments. Working on the jar file.

### 5.Explain the milestones of your project and briefly discuss how did you integrate your part with other team member work and what issues you faced e.g. compatibility.

There is no any major issue as we are friends we have divided the work equally and first worked on our tasks and helped each other if find any difficulties. So totally collaborated and successfully completed our lab. 
