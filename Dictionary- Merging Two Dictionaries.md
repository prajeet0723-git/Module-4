## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
```py
dict1 = {'a': 1, 'b': 2}
dict2 = {'b': 3, 'c': 4}

def merge(d1, d2):
    return {**d1, **d2}

merged = merge(dict1, dict2)
print("Merged dictionary:", merged)
```

## Output
<img width="542" height="412" alt="Dictionary Operations in Python: Merging Two Dictionaries Output" src="./images/02_merge_dictionaries.png" />

## Result
Successfully wrote a Python program to merge two dictionaries using the `**` unpacking operator.
