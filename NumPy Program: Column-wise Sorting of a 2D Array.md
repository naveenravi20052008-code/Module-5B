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
import numpy as np

rows, cols = map(int, input("Enter rows and columns: ").split())
matrix = []

for i in range(rows):
    row = list(map(int, input(f"Enter {cols} integers for row {i + 1}: ").split()))
    matrix.append(row)

array = np.array(matrix)
sorted_array = np.sort(array, axis=0)

print("Original array:")
print(array)
print("Column-wise sorted array:")
print(sorted_array)

## Output
<img width="431" height="447" alt="image" src="https://github.com/user-attachments/assets/44f8025e-34fe-4c42-86fb-cf320340daa9" />

## Result
The program sorts each column of the input array in ascending order using np.sort() with axis=0.
