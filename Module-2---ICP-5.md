# Module 2 - ICP 5

- Topic: Spark Graphs
- Task: convert data frames to graphs
- Configurations: none
- Features: Graph
[Code here](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/icp_5/src/main/scala/ICP_5.scala)

## Question 1 thru 4
#### inputs datsets found [here](https://umkc.app.box.com/s/1drojp9ndqhlpee0gdvuvwuygk8phdyb)

For this we did multiple steps all at once, since it was much easier to do them in one step. After reading the datasets in, there are a chain of function calls: changing column name from 'station_id' to 'id', concatenating latitude and longitude into one column, dropping the lat and long columns, then dropping all duplicates from the dataframe.

For the edges dataset, column names changed from 'Start Terminal' and 'End Terminal' to 'src' and 'dest' respectively. Duplicates were dropped as well 
#### Screenshot
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/icp_5/screenshots/Screen%20Shot%202019-11-11%20at%208.04.02%20PM.png)
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/icp_5/screenshots/Screen%20Shot%202019-11-11%20at%208.04.08%20PM.png)

## Question 5

Output files [here](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/icp_5/modded_input_data.csv/part-00000-d453b909-43f2-4d7e-9b99-aa4793cd709a.csv) and [here](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/icp_5/modded_output_data.csv/part-00000-6e2bbf03-66bf-4ed4-a0e4-eb68621a1c5e.csv)

## Question 6 thru 8
Creating the vertices, edges and graphs were really easy as we had already processed the columns of our data to contain the correct names (id, src, dest). All we had to do was place 'inputs' into the vertices and 'outputs' as the edges.
- printing out the Vertices
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/icp_5/screenshots/Screen%20Shot%202019-11-11%20at%208.04.13%20PM.png)

- printing out the Edges
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/icp_5/screenshots/Screen%20Shot%202019-11-11%20at%208.04.20%20PM.png)

## Question 9 to 10
printing in-degree
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/icp_5/screenshots/Screen%20Shot%202019-11-11%20at%208.04.26%20PM.png)

printing out-degree
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/icp_5/screenshots/Screen%20Shot%202019-11-11%20at%208.04.33%20PM.png)

## Question 11
a Search was done to locate all cells with a bidirectional path (a to b, then b back to a)
- motif data
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/icp_5/screenshots/Screen%20Shot%202019-11-11%20at%208.07.03%20PM.png)

## References:
https://spark.apache.org/docs/2.2.0/streaming-programming-guide.html
https://www.edureka.co/blog/spark-streaming/