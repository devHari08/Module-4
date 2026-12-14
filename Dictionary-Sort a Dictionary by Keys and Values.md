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
```
dict1 = {3:'z',1:'k',4:'d'}

dk=(sorted(dict1.items()))
dv=(sorted(dict1.items(), key=lambda items:items[1]))

print(f'Original dictionary {dict1}')
print(f'sorted by keys {dict(dk)}')
print(f'sorted by values {dict(dv)}')
```
## Sample Output
<img width="402" height="65" alt="image" src="https://github.com/user-attachments/assets/c2a6b679-0671-4423-8e7a-57f17f368b20" />

## Result

Successfully wrote  a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order
