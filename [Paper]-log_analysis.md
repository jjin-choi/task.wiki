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

> TABLE I. COMPARISON OF PROPOSED TECHNIQUE WITH PREVIOUS STUDIES
 - technique used in our paper
   + Framework for classification (clustering) of data mining techniques used for Test case prioritization. 
   + K-means clustering
   + Text mining
   + (TODO) Apriori algorithm, Association rule algorithm
   + (TODO) DBSCAN clustering
   + (TODO) History Based Evaluation 

### Proposed methodology
 - Data gathering
   + Assign complexity: Complexity of function points in a system determines, the more number of functionality a system has, the more complex the system is. (Complex, Medium and Simple)


## § A Test Case Prioritization Approach Based on Software Component Metrics
### Abstract
> Our proposal has three steps: i) infer code components’ criticality values using a fuzzy inference system; ii) calculate test cases’ criticality; iii) prioritize the test cases using ant colony optimization. 

### Introduction 
> The approach obtains a subset of test cases from a software system’s original test suite. To do so, it complies with an imposed time constraint related to the time to execute the test cases and maximizes the total criticality of the selected test cases. Although the approach has shown reasonable results, it has limitations; the use of a selection technique can decrease the potential of fault detection of a test suite
 - limitation: selection technique 


## $ Out paper
 - KMeans clusters (TWS)
   + components: 673 개 
   + clusters: 13개 
   + KMeans.cluster_centers_: nested 배열. 총 cluster 개수만큼 존재. 각 cluster_centers_ 는 components 차원으로 존재. 
   + 즉, KMeans.cluster_centers_ shape 는 (13, 673)

```python
k_means = KMeans(n_clusters=k, random_state=42).fit(X)
k_means.cluster_centers_.shape
# return (13, 673)
```

 - distance of KMeans clustering

```python
# Step 5.1.2 - Get distance to cluster center

def dist_KMeans(X, k, idx=0):
    """
    
    Args:
        - X (matrix) : data. must have testname column.
        - k (int) : the number of clusters.
        - idx (int) : column index.
        
    Return:
        - X_ (matrix) : testname, distance, and label.
    """

    from sklearn.cluster import KMeans
    
    X_ = pd.DataFrame(X['testname'])
    
    # KMeans clustering 
    kmeans = KMeans(n_clusters=k, random_state=42).fit(X.iloc[:, idx:])
    
    # get label for testname
    X_['y'] = kmeans.fit_predict(X.iloc[:, idx:])
    X_dist = kmeans.transform(X.iloc[:, idx:])
    
    # get distance from centroid of cluster 
    X_['dist'] = [ X_dist[i][X_['y'].iloc[i]] for i in range(0, X_dist.shape[0])]
    
    return X_
```

### DBSCAN
- How to determine epsilon and minpts parameters of dbscan
   + MinPts : 2 dimensions 이상이면 minPts = 2 * dimension 하는 편이 좋다. 
   + http://www.sefidian.com/2020/12/18/how-to-determine-epsilon-and-minpts-parameters-of-dbscan-clustering/
   + (paper) chrome-extension://efaidnbmnnnibpcajpcglclefindmkaj/viewer.html?pdfurl=https%3A%2F%2Fiopscience.iop.org%2Farticle%2F10.1088%2F1755-1315%2F31%2F1%2F012012%2Fpdf

### T-SNE
Perplexity 가 10 일 때에는 세 군집이 여전히 잘 분리가 되어 임베딩이 됩니다. 하지만 perplexity 가 커질수록 조금씩 군집 간 경계가 모호해지고, perplexity 가 지나치게 크게 되면 군집간 경계가 사라져 모든 점들이 뒤섞입니다. 특히 perplexity = 30 일 때에는 임베딩된 점들 간의 거리가 등간격이 됩니다. 이 패턴은 데이터의 개수가 작은데 perplexity 가 지나치게 크기 때문에 이를 맞추기 위하여 σ 가 과하게 커졌기 때문입니다. 모든 점들 간의 "" 가 균등해질 때 perplexity 가 최대가 될 수 있기 때문입니다.

즉, 아래의 perplexity = 30 처럼 점들 간 간격이 균등한 그림이 그려진다면 데이터의 개수가 지나치게 작을 때 입니다. 이 때에는 perplexity 를 작게 조절하면 됩니다.

### PCA & SVD 
 - Latent Semantic Analysis (LSA) - 잠재 의미 분석
 - Principle Component Analysis (PCA) - 주성분 분석
 - ingular Value Decomposition (SVD) - 특이값 분해 
 - 차이점:  
   + LSA는 단어들 사이의 일차 관계만 허용한다.또한 사람이 의미를 파악하기 어려운 단어 조합들도 많이 나온다. PCA는 단어 빈도들의 분산이 가장 커지는 조합을 찾을뿐이다. 따라서 사람이 보기에는 전혀 다른 주제의 여러 단어가 하나의 차원으로 합쳐지는 일이 발생한다.
   + scikit-learn의 TruncatedSVD 모형은 LSA에 대한 좀 더 직접적인 접근 방식이다. 이 모형에서는 scikit-learn PCA 모형이 숨겼던 세부 사항을 어느 정도 직접 살펴 볼 수 있다. 자료 모형이 클 경우에는 TruncatedSVD 대신 PCA를 사용하는 것이 더 빠르다. Truncated의 SVD부분은 TF-IDF 행렬을 세 개의 행렬로 분할한다. TF-IDF 행렬에 관한 정보가 적은 차원들은 폐기한다. 폐기된 차원들은 말뭉치의 문서들 전체에서 그 분산이 작은 '주제'에 해당한다. 이런 차원은 의미에 큰 작용하지 않는다. 이런 주제들은 문서에서 영양가 없는 단어들이다. 불용어, 조사 등이 해당된다. 
   + https://bnmy6581.tistory.com/11