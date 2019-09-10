# ICP 3

- Topic: MapReduce Cont.
- Task: Matrix Multiplication in MapReduce
- Configurations: None
- Features: MapReduce, HDFS

### Inputs
https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/icp_3/input.txt

### Output
https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/icp_3/output.txt
source-code: https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/icp_3/MatrixMultiplier.java
The output was created by letting the mapper map each cell value to the (i,k) cell it would contribute to, then using the reducer to add the products of the columns and rows together

### Limitations:
Again, limited knowledge of java is a decent set back

### References
https://lendap.wordpress.com/2015/02/16/matrix-multiplication-with-mapreduce/
http://www.mathcs.emory.edu/~cheung%20/Courses/554/Syllabus/9-parallel/matrix-mult.html