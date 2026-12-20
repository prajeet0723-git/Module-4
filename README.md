## PRAJEET M (26017091)

# 1. Classes and Objects in Python: Calculate the Area of a Circle

## 🎯 Aim
To write a Python program that calculates the **area of a circle** based on the radius provided by the user. This program uses a class named `cse` and a method `mech` to perform the calculation.

## 🧠 Algorithm
1. **Get user input**: Take the radius of the circle as input from the user.
2. **Define the class**: Create a class named `cse`.
3. **Define the method**: Inside the class, define the method `mech` to calculate the area of the circle using the formula:  
   Area = pi *r^2 
4. **Execute the program**: Create an object of the class and call the method with the radius value.

## 🧾 Program
```py
import math

class cse:
    def mech(self, r):
        area = math.pi * r * r
        print(f"Area of circle: {area:.2f}")

radius = float(input("Enter radius: "))
obj = cse()
obj.mech(radius)
```

## Output
<img width="609" height="494" alt="Classes and Objects in Python: Calculate the Area of a Circle Output" src="./images/01_area_of_circle.png" />

## Result
Successfully wrote a Python program using a class `cse` and method `mech` to calculate the area of a circle.

# 2. Dictionary Operations in Python: Merging Two Dictionaries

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

# 3. Dictionary-Python Program to Sort a Dictionary by Keys and Values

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
```py
dictionary = {'banana': 'yellow', 'apple': 'red', 'cherry': 'maroon', 'grape': 'green'}

sorted_by_keys = dict(sorted(dictionary.items()))
sorted_by_values = dict(sorted(dictionary.items(), key=lambda item: item[1]))

print("Original:", dictionary)
print("Sorted by keys:", sorted_by_keys)
print("Sorted by values:", sorted_by_values)
```

## Sample Output
<img width="1095" height="464" alt="Dictionary - Sort a Dictionary by Keys and Values Output" src="./images/03_sort_dictionary.png" />

## Result
Successfully wrote a Python program to sort a dictionary alphabetically by both keys and values.

# 4. Exception Handling in Python: Avoiding Index Errors

## 🎯 Aim
To write a Python program that handles an **IndexError** when trying to access an element beyond the available range of a list.

## 🧠 Algorithm
1. Define a list `list1` with some integer elements.
2. Use a **try-except** block:
   - In the `try` block, attempt to access an index that is out of range (e.g., `list1[5]`).
   - In the `except` block, catch the error and print a custom message `"You're out of list range"`.
3. Print the result based on whether the index access succeeds or fails.

## 🧾 Program
```py
list1 = [10, 20, 30, 40]
try:
    print(list1[5])
except IndexError:
    print("You're out of list range")
```

## Output
<img width="523" height="328" alt="Exception Handling in Python: Avoiding Index Errors Output" src="./images/04_index_error_handling.png" />

## Result
Successfully wrote a Python program that handles an `IndexError` gracefully using a `try-except` block.

# 5. File Handling in Python: Count Lines Not Starting with 'T'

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
```py
count = 0
with open("story.txt", "r") as f:
    for line in f:
        if not line.startswith("T"):
            count += 1
print("Number of lines not starting with 'T':", count)
```

## Output
<img width="718" height="544" alt="File Handling in Python: Count Lines Not Starting with 'T' Output" src="./images/05_count_lines_not_t.png" />

## Result
Successfully wrote a Python program to count the number of lines in `story.txt` that do not start with `'T'`.
