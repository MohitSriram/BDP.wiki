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




