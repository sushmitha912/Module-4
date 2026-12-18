# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
~~~
d = {'b': 20, 'a': 10, 'c': 30}

# Sort by keys
a = dict(sorted(d.items()))

# Sort by values
b = dict(sorted(d.items(), key=lambda item: item[1]))

print("Original Dictionary:", d)
print("Sorted by Keys:", a)
print("Sorted by Values:", b)
~~~

## Sample Output
<img width="507" height="70" alt="image" src="https://github.com/user-attachments/assets/d50e2d7c-f208-4484-b057-573c92578e8b" />

## Result

Thus, To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order is done

