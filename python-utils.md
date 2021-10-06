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

#### Agglomerative Clustering
 - 시작할 때 각 포인트를 하나의 cluster 로 지정하고 특정 종료 조건을 만족할 때까지 가장 비슷한 두 cluster 를 합친다. 
   + 종료조건은 cluster 개수. 지정된 개수의 cluster 가 남을 때까지 비슷한 cluster 를 합친다. 
   + `linkage` 옵션: 가장 비슷한 클러스터를 측정하는 방법
     * `ward`: 기본값. 분산을 가장 작게 증가시키는 두 클러스터를 합침. 비교적 비슷한 크기의 클러스터 생성. 
     * `average` or `complete`: 클로스터 포인트 사이의 평균 거리/최대 거리가 가장 짧은 두 클러스터를 합침. 
     * 클러스터에 속한 포인트 수가 많이 다를 때에는 average 나 complete 가 나을 수 있음. 
 - KMeans 과 다르게 새로운 데이터 포인트에 대해서 예측할 수 없음. 따라서 `predict` 가 아닌 `fit_predict` 이용.


#### DBSCAN (Density-Based Spatial Clustering of Applications with Noise)
 - 클러스터 개수를 미리 지정할 필요가 없으며 복잡한 형상도 찾을 수 있고 어떤 클래스에도 속하지 않는 포인트를 구분할 수 있음.
 - 특성 공간에서 가까이 있는 데이터의 밀도 높은 곳의 포인트를 찾음.
   + density region: 밀집 지역이 한 클러스터를 구성하며 비교적 비어있는 지역을 경계로 다른 클러스터와 구분됨. 
 - 핵심 샘플
   + `min_samples`
   + `eps`: eps 거리 안에 데이터가 min_samples 개수만큼 들어 있으면 이 데이터 포인트를 핵심 샘플로 분류
     * `eps` 보다 가까운 핵심 샘플은 동일한 클러스터로 합쳐짐. 
     * `eps` 를 너무 크게 하면 클러스터가 단 하나의 클로스터에 속하고, 너무 작으면 잡음이 많아짐. 

```python 
from sklearn.cluster import DBSCAN
X, y = make_blobs(random_state=0, n_samples=12)

dbscan = DBSCAN()
clusters = dbscan.fit_predict(X)
print("클러스터 레이블:\n{}".format(clusters))
# 클러스터 레이블:
# [-1 -1 -1 -1 -1 -1 -1 -1 -1 -1 -1 -1]
# 모든 포인트에 잡음 포이인트를 의미하는 -1이 할당되었고, 이는 작은 샘플에 적합하지 않은 eps와 min_samples 기본값 때문입니다.
# 여러가지 변수 값에 대한 클러스터 할당을 체크해봅시다.
mglearn.plots.plot_dbscan()
# min_samples: 2 eps: 1.000000  cluster: [-1  0  0 -1  0 -1  1  1  0  1 -1 -1]
# min_samples: 2 eps: 1.500000  cluster: [0 1 1 1 1 0 2 2 1 2 2 0]
# min_samples: 2 eps: 2.000000  cluster: [0 1 1 1 1 0 0 0 1 0 0 0]
# min_samples: 2 eps: 3.000000  cluster: [0 0 0 0 0 0 0 0 0 0 0 0]
# min_samples: 3 eps: 1.000000  cluster: [-1  0  0 -1  0 -1  1  1  0  1 -1 -1]
# min_samples: 3 eps: 1.500000  cluster: [0 1 1 1 1 0 2 2 1 2 2 0]
# min_samples: 3 eps: 2.000000  cluster: [0 1 1 1 1 0 0 0 1 0 0 0]
# min_samples: 3 eps: 3.000000  cluster: [0 0 0 0 0 0 0 0 0 0 0 0]
# min_samples: 5 eps: 1.000000  cluster: [-1 -1 -1 -1 -1 -1 -1 -1 -1 -1 -1 -1]
# min_samples: 5 eps: 1.500000  cluster: [-1  0  0  0  0 -1 -1 -1  0 -1 -1 -1]
# min_samples: 5 eps: 2.000000  cluster: [-1  0  0  0  0 -1 -1 -1  0 -1 -1 -1]
# min_samples: 5 eps: 3.000000  cluster: [0 0 0 0 0 0 0 0 0 0 0 0]
```

#### 군집 평가하기
 - 정답이 있을 때 군집 알고리즘의 결과를 실제 정답 클러스터와 비교하여 평가할 수 있는 지표들이 있습니다. 1(최적일 때)과 0(무작위 분류일 때) 사이의 값을 제공하는 ARI(adjusted rand index) 와 NMI(normalized mutual information) 가 가장 널리 사용하는 지표입니다. (ARI는 음수가 될 수 있습니다.)

```python
from sklearn.metrics.cluster import adjusted_rand_score
X, y = make_moons(n_samples=200, noise=0.05, random_state=0)

# 평균이 0, 분산이 1이 되도록 데이터의 스케일을 조정합니다
scaler = StandardScaler()
scaler.fit(X)
X_scaled = scaler.transform(X)

fig, axes = plt.subplots(1, 4, figsize=(15, 3),
                         subplot_kw={'xticks': (), 'yticks': ()})

# 사용할 알고리즘 모델을 리스트로 만듭니다
algorithms = [KMeans(n_clusters=2), AgglomerativeClustering(n_clusters=2),
              DBSCAN()]

# 비교를 위해 무작위로 클러스터 할당을 합니다
random_state = np.random.RandomState(seed=0)
random_clusters = random_state.randint(low=0, high=2, size=len(X))

# 무작위 할당한 클러스터를 그립니다
axes[0].scatter(X_scaled[:, 0], X_scaled[:, 1], c=random_clusters,
                cmap=mglearn.cm3, s=60, edgecolors='black')
axes[0].set_title("Randomly - ARI: {:.2f}".format(adjusted_rand_score(y, random_clusters)))

for ax, algorithm in zip(axes[1:], algorithms):
    # 클러스터 할당과 클러스터 중심을 그립니다
    clusters = algorithm.fit_predict(X_scaled)
    ax.scatter(X_scaled[:, 0], X_scaled[:, 1], c=clusters,
               cmap=mglearn.cm3, s=60, edgecolors='black')
    ax.set_title("{} - ARI: {:.2f}".format(algorithm.__class__.__name__,  adjusted_rand_score(y, clusters)))
```

 - 정답이 없을 때는 타깃값이 필요 없는 군집용 지표로 실루엣 계수(silhouette coefficient) 가 있습니다. 그러나 이 지표는 실제로 잘 작동하지 않습니다. 실루엣 점수는 클러스터의 밀집 정도를 계산하는 것으로, 높을수록 좋으며 최대 점수는 1입니다. 밀집된 클러스터가 좋긴 하지만 모양이 복잡할 때는 평가가 잘 들어맞지 않습니다. (원형 클러스터에서 값이 더 높게 나옴) 


```python 

from sklearn.metrics.cluster import silhouette_score

X, y = make_moons(n_samples=200, noise=0.05, random_state=0)

# 평균이 0, 분산이 1이 되도록 데이터의 스케일을 조정합니다
scaler = StandardScaler()
scaler.fit(X)
X_scaled = scaler.transform(X)

fig, axes = plt.subplots(1, 4, figsize=(15, 3), subplot_kw={'xticks': (), 'yticks': ()})

# 비교를 위해 무작위로 클러스터 할당을 합니다
random_state = np.random.RandomState(seed=0)
random_clusters = random_state.randint(low=0, high=2, size=len(X))

# 무작위 할당한 클러스터를 그립니다
axes[0].scatter(X_scaled[:, 0], X_scaled[:, 1], c=random_clusters,
                cmap=mglearn.cm3, s=60, edgecolors='black')
axes[0].set_title("Randomly : {:.2f}".format(
        silhouette_score(X_scaled, random_clusters)))

algorithms = [KMeans(n_clusters=2), AgglomerativeClustering(n_clusters=2),
              DBSCAN()]

for ax, algorithm in zip(axes[1:], algorithms):
    clusters = algorithm.fit_predict(X_scaled)
    # 클러스터 할당과 클러스터 중심을 그립니다
    ax.scatter(X_scaled[:, 0], X_scaled[:, 1], c=clusters, cmap=mglearn.cm3,
               s=60, edgecolors='black')
    ax.set_title("{} : {:.2f}".format(algorithm.__class__.__name__, silhouette_score(X_scaled, clusters)))
```

## pandas
### dataframe 과 series 합칠 때 
#### 위/ 아래로 합칠 경우 

```python
df.append(Series, ignore_index=True)
```

#### 좌/우로 합칠 경우

```python
pd.concat([df_1, Series_1], axis=1, ignore_index=True)
```