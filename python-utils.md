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
 
 