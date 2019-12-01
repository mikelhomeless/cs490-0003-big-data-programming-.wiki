Team ID: 2

Member 1: Micheal Homer
Class ID: 10

Member 2: Nathanael Goertzen
Class ID: 9

Member 3: Connor Larson
Class ID: 17
***
Source Code: [Here]() 
Video:  
***
## Introduction 
# Question 1
Implement a MapReduce algorithm for finding Facebook common friends problem and run the MapReduce job on Apache Spark.
## Approach
The first thing we did was Import the needed packages. We then Define a Mapper class which will create our key-value list of friends. The key is the user and their first friend and the value is the rest of their friends. Next, we define our Reducer class which will find our common friends. This checks to see if the key is in the Friends value. We then read the data in and send it through a flatmapper with our Mapper class as the parameter. Then We pass that data into a reduceByKey with our Reducer as the parameter. We then save the result to a text file. 
## Workflow 

### Mapper Class 
### Reducer Class 
### Final output  
## Data Set 
## Evaluation 
## Conclusion 
![](https://github.com/clarson1229/Big-Data-Programing-/blob/master/Lab%201/Documentation%20/Screen%20Shot%202019-10-05%20at%2011.26.57%20PM.png) 
***
## Introduction 
# Question 2
A. Create  a  Spark  DataFrame  using  one  of  datasetsandtry  to  use  all  different StructType.
B. Perform   10   intuitive   questions   in   Dataset. 
C. Perform  any  5  queries  in  Spark  RDD’s  and  Spark  Data  Frames.  Compare  the results.
## Approach
## Workflow 
### Mapper Class 
### Reducer Class 
### Final output  
## Data Set 
## Evaluation 
## Conclusion 
***
## Introduction 
# Question 3
Perform Word-Count on Twitter Streaming Data using Spark.
## Approach
## Workflow 
### Mapper Class 
### Reducer Class 
### Final output  
## Data Set 
## Evaluation 
## Conclusion 
***

# References 
[Link 1](https://www.linkedin.com/pulse/apache-spark-streaming-twitter-python-laurent-weichberger/)
[Link 2](https://github.com/stefanobaghino/spark-twitter-stream-example)

# Contributions 
 
Nathanael Goertzen did 
Micheal Homer did 
Connor Larson did 