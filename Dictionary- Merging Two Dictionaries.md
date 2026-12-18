## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
~~~
dict1 = {'a': 1, 'b': 2}
dict2 = {'c': 3, 'd': 4}

def merge():
    dict3 = {**dict1, **dict2}
    return dict3

print(merge())
~~~

## Output
<img width="337" height="17" alt="image" src="https://github.com/user-attachments/assets/39413470-539d-4758-8231-032f46dc621d" />

## Result
Thus, To write a Python program that merges **two dictionaries** and combines their key-value pairs is done
