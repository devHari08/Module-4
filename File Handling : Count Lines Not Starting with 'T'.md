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
```
with open ('story.txt','r') as f:
    count=0
    for i in f:
        if i[0]!='T':
            count+=1
        else:
            continue
    print(count)

story.txt
There is a bird in this area
but also not in this area
lets go to the mall and lets eat dinner
```
## Output
<img width="40" height="21" alt="image" src="https://github.com/user-attachments/assets/58e836e1-fe22-4421-92f8-9b6eb2311298" />

## Result
Successfully wrote a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.
