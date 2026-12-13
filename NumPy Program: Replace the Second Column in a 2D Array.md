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

import numpy as np

rows, cols = map(int, input("Enter rows and columns: ").split())
matrix = []

for i in range(rows):
    row = list(map(int, input(f"Enter {cols} integers for row {i + 1}: ").split()))
    matrix.append(row)

new_column = np.array(
    list(map(int, input(f"Enter {rows} integers for the new column: ").split()))
)

array = np.array(matrix)
without_second_column = np.delete(array, 1, axis=1)
updated_array = np.insert(without_second_column, 1, new_column, axis=1)

print("Updated array:")
print(updated_array)


## Output
<img width="562" height="355" alt="image" src="https://github.com/user-attachments/assets/444ce9a7-6f0c-4157-b1e3-dfe5b2840990" />

## Result
The program replaces the second column of the input array with the new column.
