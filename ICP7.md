# In class programming 7:
- Topic: Cassandra
- Task: Write queries in Cassandra on employee dataset
- Configurations: table setup
- Features: Cassandra

### Question 1:
## Inputs:
`SELECT employee_id, lastname, jobtitle, hiredate FROM employees;`
## Output:
![image for output 1](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/icp_7/Screen%20Shot%202019-10-07%20at%207.00.42%20PM.png)
### Question 2:
## Inputs:
`SELECT lastname, salary FROM employees WHERE jobtitle = 'clerk' allow filtering;`
## Output:
![image for output 2](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/icp_7/Screen%20Shot%202019-10-07%20at%207.06.28%20PM.png)
### Question 3:
## Inputs:
`SELECT lastname, jobtitle, salary FROM employees WHERE hiredate = '2000-02-18' allow filtering;`
## Output:
![image for output 3](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/icp_7/Screen%20Shot%202019-10-07%20at%207.07.54%20PM.png)
### Question 4:
## Inputs:
`SELECT lastname, salary FROM employees;`
## Output:
![image for output 4](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/icp_7/Screen%20Shot%202019-10-07%20at%207.09.20%20PM.png)
### Question 5:
## Inputs:
`SELECT lastname, salary, managerid FROM employees WHERE salary = 45000 allow filtering;`
## Output:
![image for output 5](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/icp_7/Screen%20Shot%202019-10-07%20at%207.12.27%20PM.png)
## Limitations:
Limited knowledge of Java
## References:
https://github.com/chenmiao/Big_Data_Analytics_Web_Text/wiki/Hadoop-with-Cloudera-VM-(the-Word-Count-Example)
https://hadoopi.wordpress.com/2013/05/25/setup-maven-project-for-hadoop-in-5mn/