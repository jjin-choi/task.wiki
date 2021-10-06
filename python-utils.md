### concatenate nested list

 - using itertools module

```python
def concat_to_list(data):
    """
    Return a concatenated list contained the given data. 

    Args:
        - data
    Return:
        - output (list): concatenated list.    
    """
    from itertools import chain
    return list(chain.from_iterable(data))
```

 - using numpy module
   + when df[column] has a dictionary 

```python
list(np.concatenate(df[column].map(lambda x: list(x.keys())).values).flat)
```

### get distinct values and count on pandas

```python

# 각 value 의 count 를 dictionary 로 
df['species'].value_counts().to_dict()
```

### numpy where funciton 
 - min 
   + np.min(a): a에서 최소값을 찾음
   + np.argmin(a): a에서 최소값의 위치를 찾음.
 - max
   + np.max(a): a에서 최대값을 찾음.
   + np.argmax(a): a에서 최대값의 위치를 찾음.
 - where
   + np.where(a<1): 조건문을 사용할 때 사용. 출력은 index. 
   + 위 식에서는 a 배열에서 1보다 적은 것들을 출력해줌. 
   + np.where(a>=10, 0, a): 10보다 크거나 같은 값을 찾아서 0으로 바꾸고 아닌 것은 그대로 두라는 조건문. for 문보다 빠르다.
 
## scikit-learn 
### clustering
 - (요약) https://subinium.github.io/MLwithPython-3-5/

#### KMeans
 - k-평균은 군집 알고리즘이지만 PCA나 NMF 같은 분해 알고리즘과 유사한 점을 가지고 있습니다. PCA는 데이터에서 분산이 가장 큰 방향을 찾으려 하고, NMF는 데이터의 극단 또는 일부분에 상응되는 중첩할 수 있는 성분을 찾습니다. 두 방법 모두 데이터 포인트를 성분의 합으로 나타냅니다.
 - transform 메서드가 반환하는 값은 데이터 포인트에서 각 클러스트 중심까지의 거리이므로 그 크기는 ‘샘플 개수 * 클러스터 수’입니다.
 - k-평균의 단점 하나는 무작위 초기화를 사용하여 알고리즘의 출력이 난수 초깃값에 따라 달라진다는 점입니다. 기본적으로 scikit-learn에서는 서로 다른 난수 초깃값으로 10번 반복하여 최선의 결과를 만듭니다. (클러스터 분산의 합이 작은 것) 또 다른 단점으로는 클러스터의 모양을 가정하고 있어서 활용 범위가 비교적 제한적이며, 또 찾으려 하는 클러스터의 개수를 지정해야만 한다는 것입니다. 이런 단점을 개선한 두 가지 군집 알고리즘을 더 살펴보겠습니다.

```python
from sklearn.cluster import KMeans
    
k_means = KMeans(n_clusters=k, random_state=42).fit(X)
y_pred = k_means.fit_predict(X)
    
# get centroid of clusters
k_means.cluster_centers_

# get an array of distances of each sample to the cluster center
k_means.transform()

```