# Module 2 - ICP 5

- Topic: Apache Spark Streaming
- Task: Stream text from a file
- Configurations: none
- Features: Socket stream
[Code here](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/tree/master/module-2/icp_4/src/main/scala)

## Question 1
## inputs
https://github.com/mikelhomeless/cs490-0003-big-data-programming-/tree/master/module-2/icp_4/log

![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/icp_4/Images/Screen%20Shot%202019-11-04%20at%206.56.36%20PM.png)
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/icp_4/Images/Screen%20Shot%202019-11-04%20at%206.56.42%20PM.png)

There were several other outputs so I place the entire output here
[here](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/icp_4/Question%201%20output.rtf)

## Question 2
## inputs 
https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/icp_4/lorem.txt

![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/icp_4/Images/Question%202.png)

To run get the input stream, I had to start the netcat server and provide it with the file to read from `cat lorem.txt | nc -l -p 9999`

## Limitations:
Very limited knowledge of scala

## References:
https://spark.apache.org/docs/2.2.0/streaming-programming-guide.html
https://www.edureka.co/blog/spark-streaming/