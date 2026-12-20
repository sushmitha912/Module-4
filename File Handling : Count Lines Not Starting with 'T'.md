# File Handling in Python: Count Lines Not Starting with 'T'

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
~~~
with open("story.txt", "w") as f:
    f.write("The sun is bright.\n")
    f.write("Hello world.\n")
    f.write("Today is Monday.\n")
    f.write("Python is easy.\n")
    f.write("This is a story.\n")

count = 0

with open("story.txt", "r") as f:
    for line in f:
        if not line.startswith('T'):
            count += 1

print("Count:", count)
~~~
## Output
<img width="122" height="35" alt="image" src="https://github.com/user-attachments/assets/2847dcfb-875d-49be-ba8c-f4df7a2b85ca" />


## Result
Thus, To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'` is done.
