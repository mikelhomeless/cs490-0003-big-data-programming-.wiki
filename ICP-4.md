# ICP 4

- Topic: Hive QL
- Configurations: None
- Features: Hive

## Task 1
Queries 1 - 3
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/icp_4/1_i.png)
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/icp_4/1_ii.png)
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/icp_4/1_iii.png)

Query 4
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/icp_4/1_iv.png)
Here we had to used vol_IN - vol_OUT > 500 in the where condition to only return differences greater than 500. It appears that there are none

## Task 2
Queries 1 - 4
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/icp_4/2_i.png)
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/icp_4/2_ii.png)
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/icp_4/2_iii.png)
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/icp_4/2_iv.png)

Query 5
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/icp_4/2_v.png)
using the where clause to only collect elements who's sport is in Shooting allows us to be able to group by country and year to get the countries who have won a metal in it

## Task 3
Part 1 Set up of DB and Loading in data
Code:
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/icp_4/3_i.png)
Result:
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/icp_4/3_i_2.png)
we specify in the command that all of the data here is delimited by a comma, as opposed to in an earlier exercise where we delimited by tabs. 

Part 2
Code: 
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/icp_4/3_ii.png)
Result:
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/icp_4/3_ii_results.png)
We find the movies of genre Action or Drama by using the 'like' statement to look for either of those two genres within the genre field. Because we didn't use a group by/join/ order by command, a map reduce was not needed

Part 3
Code:
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/icp_4/3_iii.png)
Result:
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/icp_4/3_iii_results.png)
We use the alias we created on AVG(rating) in the selection part of the query in the where condition so that we can determine when an average is equal to 5

Part 4
Code:
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/icp_4/3_iv.png)
Result:
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/icp_4/3_iv_result.png)

In order to get the data, we had to do a join between ratings and movies tables. We reuse the alias for AVG(r.rating) in the order by clause to sort the values by the average value. Desc defines that we want to sort in descending order

## References
http://www.slideshare.net/cloudera/hw09-hadoop-development-at-facebook-hive-and-hdfs
https://www.ukdataservice.ac.uk/media/604456/hiveworkshoppractical.pdf