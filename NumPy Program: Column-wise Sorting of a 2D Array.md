# NumPy Program: Column-wise Sorting of a 2D Array

## 🎯 Aim
To write a **NumPy** program that sorts the elements in each column of a given 2D array in ascending order.

## 🧠 Algorithm

1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Accept a 2D NumPy array from the user.
3. **Sort Column-wise**: Use the `np.sort()` function with `axis=0` to sort each column in ascending order.
4. **Store Result**: Store the sorted result in a new array.
5. **Display Output**: Print the original array and the column-wise sorted array.

## 🧾 Program
```
import numpy as np

rows = int(input("Enter number of rows: "))
cols = int(input("Enter number of columns: "))

elements = []
print("Enter the elements row-wise:")
for i in range(rows):
    row = list(map(int, input().split()))
    elements.append(row)

arr = np.array(elements)
sorted_arr = np.sort(arr, axis=0)

print("Original Array:")
print(arr)
print("Column-wise Sorted Array:")
print(sorted_arr)

## Output
```text
Enter number of rows: 3
Enter number of columns: 3
Enter the elements row-wise:
9 2 7
4 8 1
6 5 3
Original Array:
[[9 2 7]
 [4 8 1]
 [6 5 3]]
Column-wise Sorted Array:
[[4 2 1]
 [6 5 3]
 [9 8 7]]
 ```
## Output
```
Enter number of rows: 3
Enter number of columns: 3
Enter the elements row-wise:
9 2 7
4 8 1
6 5 3
Original Array:
[[9 2 7]
 [4 8 1]
 [6 5 3]]
Column-wise Sorted Array:
[[4 2 1]
 [6 5 3]
 [9 8 7]]
 ```
## Result
Thus, the NumPy program to sort the elements of a 2D array column-wise in ascending order using np.sort() with axis=0 was successfully executed, and the output was verified.
