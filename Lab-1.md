# Question 2

## Objective:

Implement MapReduce algorithm to perform analysis on YouTube dataset. Like
1. Using dataset perform some Analysis and draw out some insights like what are the top 10 rated videos on YouTube.
2. Who uploaded the most number of videos.

## Dataset Description:

Column 1: Videoidof11characters.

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

The challenge for this dataset involves mapping the categories to each video in the mapping stage then reducing them into a sum of videos in each category in the reduce stage and maintaining a list of the top 5 categories with the most videos.

