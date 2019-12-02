Team ID: 2

Member 1: Michael Homer
Class ID: 10

Member 2: Nathanael Goertzen
Class ID: 9

Member 3: Connor Larson
Class ID: 17
***
Source Code: [Here](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/tree/master/module-2/Lab2) 
Video:  https://youtu.be/KyQ301O0u4I
***
## Introduction 
This Lab deals with Using Spark to implement a Map Reduce Algorithm to find common Facebook Friends. Then to use spark to perform analytical Queries on a data set. Next was to do more queries but this time using spark RDD. And the final part of the lab was to perform a word count on a live stream of Twitter tweets. 
# Question 1
Implement a MapReduce algorithm for finding Facebook common friends problem and run the MapReduce job on Apache Spark.
## Approach
The first thing we did was Import the needed packages. We then Define a Mapper function which will create our key-value list of friends. The key is the user and their first friend and the value is the rest of their friends. Next, we define our Reducer function which will find our common friends. This checks to see if the key is in the Friends value. We then read the data in and send it through a flatmapper with our Mapper function as the parameter. Then We pass that data into a reduceByKey with our Reducer as the parameter. We then save the result to a text file. 
## Workflow 
First, we define our Mapper function which splits the line based on space and stores the two values into a user and friend variable. From here we create our key-value pair. The key is the User and then their first friend. We remove the first friend from the friend's list. The value is the rest of the friends in the list. 
### Mapper function 
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/Lab2/Facebook%20Friends/Documentation%20/Screen%20Shot%202019-12-01%20at%203.41.10%20PM.png)
### Reducer function 
Our Reducer function takes key and checks to see if that key is in the list of friends. If it is then it is returned. 
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/Lab2/Facebook%20Friends/Documentation%20/Screen%20Shot%202019-12-01%20at%203.23.23%20PM.png)
### Main 
This is where our code is all run. We first read in the data from a text file. We then Map it with a flat mapper and our function. From here we Reduce by key using our reducer function. And finally, we collect output the result to a text file. 
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/Lab2/Facebook%20Friends/Documentation%20/Screen%20Shot%202019-12-01%20at%203.23.50%20PM.png)
### Final output  
Our Final Result We printed to a text file and is linked below. 
[Output](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/tree/master/module-2/Lab2/Facebook%20Friends/commonFriends)
## Data Set 
The Data Set we used was provided for use on the lab handout. It was a list of users and their friends represented with numbers. It is linked below. 
[Data Set](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/Lab2/Facebook%20Friends/facebook_combined.txt)
## Evaluation 
Spark is another very efficient tool that can find common facebook friends quickly. It also can be run locally with minimal setup as opposed to Hadoop which needs either a VM or complex setup. 
## Conclusion 
This is our Diagram for our Code. It works just like Hadoop Except it uses spark instead. 
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/Lab%201/Documentation%20/Screen%20Shot%202019-10-05%20at%2011.26.57%20PM.png) 
***
# Question 2
A. Create a Spark DataFrame using one of the datasets and try to use all different StructType.

B. Perform   10   intuitive   questions   in   Dataset. 

C. Perform any 5 queries in Spark RDD’s and Spark  Data  Frames.  Compare the results.
## Approach
First, we created a spark data frame with the input file. Upon creation, we do all of our column renamings. We then cast our home and away team goals to ints for easier use later. Next, we perform 10 queries on the data. Then we create Spark RDD data frames and perform 5 more queries on the data. 
## Workflow 
The first thing we do is import everything that we will need. Then we read in the data set and in the process also rename all columns with spaces so that they can be worked with easier. We then Convert away and home team goals to be ints for easier use later. Finally, we print the schema out to show our results. 
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/Lab2/Facebook%20Friends/Documentation%20/Screen%20Shot%202019-12-01%20at%203.25.01%20PM.png)
### Query 1 
Our first Query returns all the matches played in 1958 using the filter.
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/Lab2/Facebook%20Friends/Documentation%20/Screen%20Shot%202019-12-01%20at%203.25.08%20PM.png)
### Query 2
The next Query also uses a filter but this time returns all of the Final matches. 
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/Lab2/Facebook%20Friends/Documentation%20/Screen%20Shot%202019-12-01%20at%203.25.14%20PM.png)
### Query 3 
The next query returns the total number of Games that the US has played in. 
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/Lab2/Facebook%20Friends/Documentation%20/Screen%20Shot%202019-12-01%20at%203.25.21%20PM.png)
### Query 4 
The next Query gives a general description of attendance at all final games. It returns the count, Mean, Standard deviation, min, and max. 
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/Lab2/Facebook%20Friends/Documentation%20/Screen%20Shot%202019-12-01%20at%203.25.26%20PM.png)
### Query 5 
This query returns the sum of home teams' goals grouped by the stadium and sorted by the number of goals.
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/Lab2/Facebook%20Friends/Documentation%20/Screen%20Shot%202019-12-01%20at%203.25.33%20PM.png)

### Query 6
This Query Returns all the game where winconditions are not blank and then orders them by date
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/Lab2/screenshots/worldcup/Screen%20Shot%202019-12-01%20at%205.36.54%20PM.png)
OutPut 
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/Lab2/screenshots/worldcup/1.png)
### Query 7
This query returns all the final stage games where the home team won by 1 Goal difference. 
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/Lab2/screenshots/worldcup/Screen%20Shot%202019-12-01%20at%205.36.58%20PM.png)
OutPut 
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/Lab2/screenshots/worldcup/2.png)
### Query 8
This Query returns all the highest scoring matches ordered by date. 
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/Lab2/screenshots/worldcup/Screen%20Shot%202019-12-01%20at%205.37.02%20PM.png)
OutPut 
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/Lab2/screenshots/worldcup/3.png)
### Query 9
This query gives the aver home and away team scores. 
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/Lab2/screenshots/worldcup/Screen%20Shot%202019-12-01%20at%205.37.07%20PM.png)
OutPut 
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/Lab2/screenshots/worldcup/4.png)
### Query 10 
This query shows all games that went into over time. 
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/Lab2/screenshots/worldcup/Screen%20Shot%202019-12-01%20at%205.37.10%20PM.png)
OutPut 
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/Lab2/screenshots/worldcup/5.png)

### RDD Data Frame Creation
This is where we create our Spark Rdd Dataframes. Like before we rename the columns on load.
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/Lab2/screenshots/worldcup/Screen%20Shot%202019-12-01%20at%205.36.46%20PM.png)

### Query 1
This 2 part Query gives us all the games that were upsets. 
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/Lab2/screenshots/worldcup/Screen%20Shot%202019-12-01%20at%205.37.22%20PM.png)
OutPut 
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/Lab2/screenshots/worldcup/6.png)
### Query 2
This query uses joins from out last query and from the world cup winners gives the games won and were upsets. 
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/Lab2/screenshots/worldcup/Screen%20Shot%202019-12-01%20at%205.37.27%20PM.png)
OutPut 
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/Lab2/screenshots/worldcup/7.png)
### Query 3
This gives the max attendance grouped by year. 
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/Lab2/screenshots/worldcup/Screen%20Shot%202019-12-01%20at%205.37.32%20PM.png)
OutPut 
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/Lab2/screenshots/worldcup/8.png)
### Query 4
This gets the counts of games that each referee has been apart of.
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/Lab2/screenshots/worldcup/Screen%20Shot%202019-12-01%20at%205.37.36%20PM.png)
OutPut 
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/Lab2/screenshots/worldcup/9.png)
### Query 5
This Query gives all the players who played in a final world cup game. 
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/Lab2/screenshots/worldcup/Screen%20Shot%202019-12-01%20at%205.37.41%20PM.png)
OutPut 
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/Lab2/screenshots/worldcup/10.png)

## Data Set 
We used the world cup Data set. 
[Data Set1](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/Lab2/Spark-WordCount/WorldCupMatches.csv)
[Data Set2](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/Lab2/Spark-WordCount/WorldCupPlayers.csv)
[Data Set3](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/Lab2/Spark-WordCount/WorldCups.csv)
## Evaluation 
Overall both methods are good methods for querying large data sets in a timely and efficient manner. The RDD Data frame is definitely better than the spark one as it formats the data in a much cleaner fashion that is easier to read. The use of these RDD data frames allows a user to do analytics on very large data sets. 
## Conclusion 
If I had to choose which method to query data I would use the RDD as it formats the results much cleaner. Both methods do return correct answers though and will work to get the job done. 
***
# Question 3
Perform Word-Count on Twitter Streaming Data using Spark.
## Approach
We first import all the necessary things. Then we set up our streaming context. From there we create a twitter stream. We then read in each tweet and do a word count on it outputting the result. 
## Workflow 
We first turn logging off to clean up our output. Then we create our spark config and then create a streaming context. Next, we hook that into twitter using their API and our Personal Oath Key. We then save each tweet and then do a word count on it. The wordcount algorithm we used was from our past assignments. We then print our count and save our results. 
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/Lab2/screenshots/wordcount/Screen%20Shot%202019-12-01%20at%205.01.35%20PM.png)
Below are screenshots of 2 of the tweets that that wordcount algorithm was applied to. 
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/Lab2/screenshots/wordcount/Screen%20Shot%202019-12-01%20at%202.50.25%20PM.png)
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/Lab2/screenshots/wordcount/Screen%20Shot%202019-12-01%20at%202.50.30%20PM.png)
## Data Set 
The data set we used for this one was Micheal's twitter. We removed the keys from our repo because he'd rather not have those in the open.  
## Evaluation 
Spark can do some very high-level things with minimal setup and coding. Our wordcount on a twitter stream shows how powerful it can be. While a wordcount only tells you very little if the same application was applied with a natural language processing model then more can be done. Spark provides the platform to do this and run very efficiently. We only ran this locally but if we had a bigger cluster spark can easily scale and would be even more effective. 
## Conclusion 
Our wordcount application on a twitter stream demonstrates the power of spark and how it can be applied to more useful use cases. Spark is a good platform to use and runs efficiently. 
***

# References 
[Link 1](https://www.linkedin.com/pulse/apache-spark-streaming-twitter-python-laurent-weichberger/)
[Link 2](https://github.com/stefanobaghino/spark-twitter-stream-example)

# Contributions 
Nathanael Goertzen made the video and did 5 queries on from number 2. 

Michael Homer did the Twitter streaming question and 5 queries. Also created the repo for the lab and organized the files.

Connor Larson wrote the report and did question 1 and then 5 queries from number 2. 