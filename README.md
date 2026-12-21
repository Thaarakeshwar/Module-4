## NAME: Thaarakeshwar
## REGISTER NO: 212225040466

## EX 16:Classes and Objects in Python: Calculate the Area of a Circle

## 🎯 Aim
To write a Python program that calculates the **area of a circle** based on the radius provided by the user. This program uses a class named `cse` and a method `mech` to perform the calculation.

## 🧠 Algorithm
1. **Get user input**: Take the radius of the circle as input from the user.
2. **Define the class**: Create a class named `cse`.
3. **Define the method**: Inside the class, define the method `mech` to calculate the area of the circle using the formula:  
   Area = pi *r^2 
4. **Execute the program**: Create an object of the class and call the method with the radius value.

## 🧾 Program
```
class cse:
    def mech(self, r):
        area = 3.14 * r * r
        print(f"The area of the circle with radius {r} is: {area}")

r = float(input("Enter the radius of the circle: "))

obj = cse()
obj.mech(r)
```
## Output

<img width="927" height="191" alt="image" src="https://github.com/user-attachments/assets/7a615eaa-b9c9-463d-b157-e7ad022eb1c5" />


## Result
Thus, the Python program to calculate the area of a circle using a class and method was successfully implemented and executed, and the output was verified.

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

## EX 19:Exception Handling in Python: Avoiding Index Errors

## 🎯 Aim
To write a Python program that handles an **IndexError** when trying to access an element beyond the available range of a list.

## 🧠 Algorithm
1. Define a list `list1` with some integer elements.
2. Use a **try-except** block:
   - In the `try` block, attempt to access an index that is out of range (e.g., `list1[5]`).
   - In the `except` block, catch the error and print a custom message `"You're out of list range"`.
3. Print the result based on whether the index access succeeds or fails.

## 🧾 Program
```
list1 = [10, 20, 30]

try:
    print(f"The element at index 5 is: {list1[5]}")
except IndexError:
    print(f"You're out of list range")
```
## Output

<img width="922" height="230" alt="image" src="https://github.com/user-attachments/assets/3d415a92-4702-4dfc-a906-7c60a844afdf" />


## Result
Thus, the Python program to handle an IndexError using a try-except block was successfully implemented and executed, and the output was verified.

## EX 20:File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program
```
with open("/tmp/story.txt", "w") as file:
    file.write("This is a story\n")
    file.write("Apple is red\n")
    file.write("Today is sunny\n")
    file.write("Banana is yellow\n")
    file.write("Tree is tall\n")

count = 0

with open("/tmp/story.txt", "r") as file:
    for line in file:
        if not line.startswith('T'):
            count += 1

print("The number of lines that do not start with 'T' is:", count)
```
## Output

<img width="922" height="167" alt="image" src="https://github.com/user-attachments/assets/007b8f72-0382-4b17-9c36-f5a49ce56cca" />


## Result
Thus, the Python program to count the number of lines in a file that do not start with the letter 'T' was successfully implemented and executed, and the output was verified.
