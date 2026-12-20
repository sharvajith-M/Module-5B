# NumPy Program: Replace the Second Column in a 2D Array

## 🎯 Aim
To write a **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position.

## 🧠 Algorithm
1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Get a 2D NumPy array and a new column (as another array) from the user.
3. **Delete Column**: Use `np.delete()` to remove the second column (index 1) from the original array.
4. **Insert Column**: Use `np.insert()` to insert the new column at the second column's original position.
5. **Display Result**: Print the updated array with the replaced column.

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

print("Enter the new column elements:")
new_col = list(map(int, input().split()))

arr_deleted = np.delete(arr, 1, axis=1)
arr_updated = np.insert(arr_deleted, 1, new_col, axis=1)

print("Original Array:")
print(arr)
print("Updated Array:")
print(arr_updated)
```

## Output
```
Enter number of rows: 3
Enter number of columns: 3
Enter the elements row-wise:
1 2 3
4 5 6
7 8 9
Enter the new column elements:
10 20 30
Original Array:
[[1 2 3]
 [4 5 6]
 [7 8 9]]
Updated Array:
[[ 1 10  3]
 [ 4 20  6]
 [ 7 30  9]]
 ```
## Result
Result:
Thus, the NumPy program to delete the second column of a 2D array using np.delete() and insert a new column at the same position using np.insert() was successfully executed, and the output was verified.

