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
