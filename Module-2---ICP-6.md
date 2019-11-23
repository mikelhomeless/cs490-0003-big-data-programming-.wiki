# Module 2 - ICP 6

- Topic: Spark Graphs
- Task: convert data frames to graphs
- Configurations: none
- Features: Graph
[Code here](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/tree/master/module-2/icp_6)

## Question 1
for this I just used the spark context to load in a csv file and automatically transform it into a dataframe. This also involved renaming columns on station_data from 'station_id' to 'id', as well as from 'Start Terminal' and 'End Terminal' to 'src' and 'dst' respectfully on the trip_data

[Code](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/icp_6/src/main/scala/SparkGraphFrame.scala#L16-L24)

## Question 2
All that needed to be done here was to call triangleCount on the graph that was created from the two datasets imported above

![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/icp_6/screenshots/Question%202.png)

## Question 3
Calling the 'ShortestPaths' function allowed us to locate shortest paths between vertices on our graph. In order to search across all vertex ids the following map function was used `gx.vertices.map(v => v._1).collect()`

![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/icp_6/screenshots/Question%203.png)

## Question 4
Reduced the number of iterations on this one down to 2 since higher values took too long on my computer. Using the pageRank functionality of a graph, I was able to print out the page ranks for each vertex, and a weight for each edge

![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/icp_6/screenshots/Question%204%20p1.png)
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/icp_6/screenshots/Question%204%20p2.png)

## Question 5
Writing a graph to a file is fairly straightforward as you only have to call `.write.parquet` on both vertices and edges of the graph

(Vertex output)[https://github.com/mikelhomeless/cs490-0003-big-data-programming-/tree/master/module-2/icp_6/graphVerticies]
(Edge output)[https://github.com/mikelhomeless/cs490-0003-big-data-programming-/tree/master/module-2/icp_6/graphedges]