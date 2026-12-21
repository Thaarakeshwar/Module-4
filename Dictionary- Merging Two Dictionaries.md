## EX 17:Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
```
dict1 = {'a': 10, 'b': 20}
dict2 = {'c': 30, 'd': 40}

def merge():
    merged_dict = {**dict1, **dict2}
    return merged_dict

print(f"The first dictionary is: {dict1}")
print(f"The second dictionary is: {dict2}")
print(f"The merged dictionary is: {merge()}")
```
## Output

<img width="926" height="282" alt="image" src="https://github.com/user-attachments/assets/1aaf39e8-752a-4e65-81b0-61d58b5c88f4" />


## Result
Thus, the Python program to merge two dictionaries using the ** unpacking operator was successfully implemented and executed, and the output was verified.

