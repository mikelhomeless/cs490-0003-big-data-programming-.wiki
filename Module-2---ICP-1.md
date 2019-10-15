# Module 2 - ICP 1

- Topic: Apache Spark
- Task: Use map reduce within spark
- Configurations: none
- Features: Mapreduce, partitioning

## inputs
https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/icp_1/WordCount/input.txt

## Question 1
For question one, I created mappers. The first mapper involved adding a filter after the mapper to get rid of any words with less than one letter. The second mapper involved counting the number of recurring BiGrams. (sequence of two words). Bigrams are used in natural language processing to find context of a word so finding the number of times a bigram occurs in a file will be important.

## Question 2
For this question we did a hash partition after we mapped the words. This can be seen in the outputs as three files. 



## Output and Source code
source code [here](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/icp_1/WordCount/src/main/scala/AddedFilter.scala).


Output files [here](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/tree/master/module-2/icp_1/WordCount/saved) notice there's no words with less than one letter in the file

## Limitations:
Very limited knowledge of scala

## References:
spark-project.org/documentation