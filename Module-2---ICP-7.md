# Module 2 - ICP 7

- Topic: Machine Learning
- Task: Run data through various machine learning algorithms
- Configurations: none
- Features: Logistic Regression, Linear Regression, KMeans Clustering, DecisionTree, NaiveBayes, RandomForest
[Code here](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/tree/master/module-2/icp_7)

## Question 1
The brunt of the work for question 1 was mostly preprocessing of data to get it ready for the models. The first thing was to convert numeric data to type double. After that was done, any textual-catagorical data was encoded into numerical representation. Next feature vectors were created then passed to each of the three models

[Code](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/icp_7/src/main/scala/ICP7.scala#L15-L93)

![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/icp_7/screenshots/Screen%20Shot%202019-12-07%20at%209.17.39%20PM.png)

## Question 2
Same with question 2 as with question 3. Most of the work was with preprocessing data and the same steps were taken here, except the data was passed to a kmeans model. used k = 10

[Code](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/icp_7/src/main/scala/ICP7.scala#L96-L123)

![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/icp_7/screenshots/Screen%20Shot%202019-12-07%20at%209.17.42%20PM.png)

## Question 3
Following the same pattern we have been, categorical data was mapped to numeric values and numeric values were mapped to type Double. the dataset was passed through both a linear regression model as well as a logistic regression model.

![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/icp_7/screenshots/Screen%20Shot%202019-12-07%20at%209.17.51%20PM.png)
![](https://github.com/mikelhomeless/cs490-0003-big-data-programming-/blob/master/module-2/icp_7/screenshots/Screen%20Shot%202019-12-07%20at%209.17.55%20PM.png)
