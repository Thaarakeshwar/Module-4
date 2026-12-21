## EX 18:🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

## 🎯 Aim
To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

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

## 🧪Program
```
dictionary = {
    'd': 'dog',
    'b': 'banana',
    'a': 'apple',
    'c': 'cat'
}

sorted_keys = dict(sorted(dictionary.items()))
sorted_values = dict(sorted(dictionary.items(), key=lambda item: item[1]))

print(f"The original dictionary is: {dictionary}")
print(f"The dictionary sorted by keys is: {sorted_keys}")
print(f"The dictionary sorted by values is: {sorted_values}")
```
## Sample Output

<img width="922" height="281" alt="image" src="https://github.com/user-attachments/assets/d88c1c41-5693-499a-a3fd-7bde9165a1eb" />


## Result
Thus, the Python program to sort a dictionary by keys and values was successfully implemented and executed, and the output was verified.

