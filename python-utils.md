### concatenate nested list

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