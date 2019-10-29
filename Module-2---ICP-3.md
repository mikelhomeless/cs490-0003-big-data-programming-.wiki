# Module 2 - ICP 3

- Topic: Apache Spark SqlContext
- Task: create queries on datasets in spark
- Configurations: none
- Features: sqlContext

## inputs
https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/icp_3/survey.csv

## Question 1
### 1.1
For question 1, we used the sqlContext to read in the file. We had to add in the `option("header", "true")` so that the columns were named the same thing as the column names in the file
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/icp_3/assests/q1.png)

### 1.2
Because dataframes already provide write functionality, we just wrote to the file that way
[output file](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/icp_3/replacement.csv/part-00000-2583d9c2-3133-4405-b35a-8fa744400700-c000.csv)

### 1.3
to determine if there are duplicates, we can use the built-in `dropDuplicates` function on the dataframe. if the count of this dataset is less than the original, then we know that duplicates exist.

![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/icp_3/assests/q3.png)
### 1.4
The data was split using a random split function. We then used the `union` function to union the dataframes, then a sql statement to order them by country

![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/icp_3/assests/q4.png)

### 1.5
we used the `groupBy` method on the dataframe in order to group rows

![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/icp_3/assests/q5.png)
## Question 2
### 2.1
Here we used sql queries to group by country and get the counts of people in them
the second query we do a count of the number of people that live in each state
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/icp_3/assests/q2.1.png)
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/icp_3/assests/Screen%20Shot%202019-10-28%20at%208.13.15%20PM.png)

### 2.2
There wasn't much to this one, just collect the dataframe and then index the 13th row (12)
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/icp_3/assests/Screen%20Shot%202019-10-28%20at%208.10.18%20PM.png)

## Output and Source code
source code [here](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/icp_1/WordCount/src/main/scala/AddedFilter.scala).


Output files [here](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/tree/master/module-2/icp_1/WordCount/saved) notice there's no words with less than one letter in the file

## Limitations:
Very limited knowledge of scala

## References:
spark-project.org/documentation