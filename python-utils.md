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