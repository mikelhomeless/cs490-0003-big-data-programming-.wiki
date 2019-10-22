### ICP 2 - module 2
- Topic: Apache Spark
- Task: Use map reduce in spark
- Configurations: none
- Features: mapreduce, scala
#### Question 1
For question one we created a function that merges two lists together like merge sort would. We then, in a mapper, split each individual element into its own list (one integer in each list), then in the reducer, we called the merge function on each individual list recursively 

#### Question 2
For question two, we took the code given to us for BFS and modified to to fit for DFS. Instead of queueing up the next few neighbours of the vertex, we instead travel to the most immediate neighbor, then recursively decent to the leaf node of each path prior to moving on to the next neighbour

source code: https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/icp_1/WordCount/src/main/scala/icp2.scala

output file: https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/icp_1/WordCount/icp1_output.txt

first line of output file is question 1
second line is question 2

### References
https://spark.apache.org/docs/latest/rdd-programming-guide.html
https://www.tutorialspoint.com/apache_spark/advanced_spark_programming.htm
https://data-flair.training/blogs/spark-rdd-operations-transformations-actions/
