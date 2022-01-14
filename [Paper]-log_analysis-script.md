Hello everyone. I’m Jin Choi. 

I am working at Samsung Electronics as a software engineer.
And I mostly design and build the system for design verification with machine learning techniques.

Before we get started, let me ask you two questions. 

Have you ever struggled with repetitive debugging in a design verification process?
Or have you ever been annoyed with the shortage of license or servers? 

In this presentation, I’m going to share you how our team has successfully reduced verification time with machine learning approach and systematic approach.
As all of you know, the size of digital designs is getting immense.
Moreover, their designs are getting more complicated.

This graph shows that 
engineer efforts and computing infrastructure cost for verification have increased so far.

The trends of 
And these trends will be accelerated with the increasing number of IoT devices, mobile devices and automotive cars.

In this trend, we noticed two problems. 
The first problem is described in this graph. 
The graph shows requests for license in our company for a month. 

This horizontal line indicates the maximum capacity of a license with purple color.
It is shown that the number of requests for licenses are not uniform but biased for a few days. 
In other words, 
resources are idle for some days but very busy for the other days. 

In this situation, many verification engineers have to wait for a long time to get resources and simulate their test cases.
What is worse, 
in such a limited and fluctuated resource capacity, 
verification engineers often debug same errors repetitively from similar test cases throughout multiple projects. 

In this figure, the engineer already resolved common and power-related bugs for test case 1 and test case2.
For test case3, the engineer has to debug for the same common and power-related bugs again. 

While debugging the same errors, memory-related bugs are not revealed. 
Sometimes these kinds of critical bugs are found in the later time of debugging process, 
and this problem can lead to the delay of the project schedule in the end.
To help verification engineers suffering with these issues, we think out four aspects as follows.
First of all, let’s make groups based on similarity. 
And then, prioritize test cases in each cluster and run test cases with higher priority. 
This process makes sure that dissimilar test cases could be launched first. 
For the remaining test cases in each cluster, 
our proposed system automatically runs them when resources are available, 
for example, at midnight, weekend or early in the morning. 
Finally, all of these phases are optimized by distributed systems to make our proposed algorithm served in a timely manner.
This slide shows the overview of proposed algorithm flow. 
Our goal is to reduce time and cost of finding errors with minimum number of test cases. 
To achieve this goal, the proposed algorithm flow has three phases.

In data preprocessing phase, we first collect terabytes of log files generated at the end of simulation. 
And then test cases are clustered based on their similarity. 
Finally, test cases are prioritized to maximize resource utilization and minimize debugging time to find different kinds of errors. 

Before we look into each phase in details, 
you might wonder why we choose log files as input data of machine learning algorithm.
In fact, the easiest way to extract information about test cases is to use test names. 
Test names contain intuitive clues about what behavior test cases are intended to verify.
As you can see, it’s straightforward to figure out similarities between test cases.
However, as the information that test names provided is too limited, 
it is hard to figure out similarity between test cases. 

Also it’s difficult to guarantee that test names always correspond with their actual behaviors because there is no standard naming rule on test names. 
However, there are a lot of data associated with test cases in log files. 
We could get not only test name but also sequences, functions, and errors 
which are actually composed and executed during the test from log files.
Furthermore, these data are reliable and corresponding with the actual behaviors of test cases. 
We could identify unrevealed similarities using these big data.
So, we extract the data of interest in the log file and we’re going to call the data of interest as components. 
This process is the preparation stage for the next clustering phase. 
This phase is called Data Preprocessing Phase. 

First, duplicated components and any number or non-word characters are removed. 
And preserved components are tokenized and transformed into vectors in the suitable form for machine learning model. 

For vectorized components, we used Term frequency and Inverse documents frequency, as known as TF-IDF. 
The number of times a term occurs in a document is called its term frequency. 
When it comes to how common or rare a word in the entire dataset, 
the inverse document frequency of the word is also calculated. 
The closer it is to 0, the more common a word is.
In the clustering phase, we used K Means Clustering algorithm, 
which is one of the simplest and popular unsupervised machine learning algorithm. 
The goal of K-means is simple: grouping similar data points together and discovering underlying patterns. 

First, K value is set, and K number of centroids are selected randomly.
Next, the distances between the centroids and each point are calculated and each point is assigned to a group where the closest centroid is in. 
And then new centroids are calculated again in each cluster.
These steps are repeated until there is no change in the elements of clusters. 

There are two reasons we select K means algorithm for clustering. 
As calculating new centroid in each cluster could be performed in parallel, we can maximize throughput in distributed systems. 
Moreover, K means clustering can be expanded to weighted clustering algorithm, 
and this algorithm can give weights to specific components based on engineers’ domain knowledge or the importance of components. 
The details are well described in our paper.

In K-means clustering algorithm, K value determines the performance of algorithm.
So let me tell you how we pick the best value for K.
To find optimal K value in K-means clustering algorithm, each cluster is evaluated with Silhouette scores and Elbow method. 

Elbow method finds optimal K value until there is no remarkable improvement even with additional costs. 
Silhouette score indicates how clusters are well apart from each other and how similar an object is to its own cluster. 

We choose K value that maximizes Silhouette score considering slope in Elbow method graph.
In each cluster, our proposed algorithm prioritizes test cases in prioritization phase. 
The purpose of this phase is to select test cases that can find different kinds of errors with minimum number of test cases,
so that will shorten overall simulation time with the very least usage of resource. 

After prioritization, the higher prioritized test cases from each clusters are simulated first. 
Then what about the remaining test cases? They are automatically launched when resources are available.

We believe this approach will maximize the resource utilization 
while finding out different kinds of errors in the earlier time of design verification process. 
To find an appropriate method in test case prioritization phase, five methods are compared. 
Random method samples a specific number of test cases randomly from clusters. 
Farthest-First is a method selecting test cases in the order of the farthest distance from the centroid of each cluster. 
Closest-First selects test cases in the order of the closest ones of each cluster. 
Error-Count and Runtime-wise method considers the number of errors in a test case and its run time. 
This method is based on the hypothesis that when there are many error types in a test case, the test case is more useful when extracting failure cases, 
and when the test case has shorter run time, it will find errors as early as possible. 
The purpose of this phase is to sample representative test cases to find different errors as early as possible without running all test cases.

Of five candidates, one method is selected based on how early a specific rate of error detection is achieved.
The most efficient method will be chosen automatically.
To validate our proposed algorithm, 
35000 number of log files are examined and 4500 components are extracted from data preprocessing phase. 

In clustering phase, we found out 18 is the optimal K value for K means clustering. 
The chart on the right side shows the distribution of K means clusters with optimal K value.
Based on the clustering result, we compared five prioritization methods to find out which one is the most appropriate for our data 
and how it could shorten overall verification time and usage of resources. 

In this graph, the gray line shows the conventional verification progress without any clustering and prioritization algorithm. 
The conventional method takes the longest time to find out 90% of errors.
However, the other methods with our proposed algorithm shows a few days’ earlier time to reach the target ratio. 
Of all prioritization methods in our proposed system, farthest first method shows the best performance to reach the goal.
And the closest-first method shows the latest time to reach 90% error detection ratio. 

This result was quite surprised to our team as we expected the error-count and run time aware algorithm will show the best performance of all algorithms. 
In this data, the result indicates that when the test cases are selected from the farthest distance from the centroid, we can find out many errors as soon as possible.

Compared to the conventional approach which took the longest time, our proposed algorithm can shorten 9 days of verification time.  
(여기부터) 
Our proposed method not only reduces overall verification time but also the number of test cases to run. 
This means we can achieve our goal with smallest amount of resources such as license and servers.

In our result, when you set the number of test cases to 100 in the conventional approach, 
our proposed algorithm showed the fewer number of test cases to achieve the goal. 
Of all algorithms, farthest-first algorithm used only 76% of test cases.  
결론 1 – 디버깅에 어떻게 도움이 되는지
결론 2 – 리소스에 유동적으로 대응이 가능하다. 
끝. 
