## § Weight and Cluster Based Test case Prioritization Technique
### Abstract
>  To achieve this goal, we proposed a technique in which we use a customer assigned weight abstracted from business requirements to keep the customer’s preference first, based on that three main clusters formed. Then we calculate proposed cost and time percentage for each test case using function points and complexity measure, with in each cluster.
 - Cluster: High, Medium and Low priorities clusters by K-medoids algorithm.
 - Formula for the calculation of time and cost based priority percentage
 - further classified according to company's time and cost preference. 

### Introduction 
> The data set has been sorted based on weights and K-means algorithm is applied to divide it in to “K” number of clusters. Then we calculate a priority
percentage against each function point of test cases, according to the requirements. We then apply K-Medoids [14] based on calculated cost and time priority percentage on each split priority cluster.
 - k means → k medoids algorithm

> In 2014 a clustering based approach to reduce test cases is proposed by (Rashi et al, 2014). Selenium tool is used to produce a set of test cases, DBSCAN clustering algorithm is applied to them, and afterwards a filter is applied on the test case data set for the removal of redundant test cases [22]. 
 - DBSCAN clustering algorithm

> In this paper, authors introduce the equation, which calculate the priority using the historical information [25].Taking there previously published study they proposed and improved technique according to historical performance data with variable co-efficient. The problem here is that for that method we need to have an access to the historical records of previous projects too. so, this doesn’t work well for the new ones with huge number of test cases [3]. Chin- YuHuang et al proposed somehow similar technique based on historical regression testing records but with the use of genetic algorithm [26]. There still we need historical data, moreover no particular criteria to deal with cost and time, besides that it shows improvement in fault detection.
 - according to historical performance data with variable co-efficient. 
 - cons: do not work well for the new ones. 

> prioritization. In our technique, we first make clusters according to user/customer’s priority, and then later on calculate and classify on the base of cost and time percentage. This approach affectively split the huge number of test cases to a suitable priority cluster.