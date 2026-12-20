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
~~~
import numpy as np

arr = np.array([list(map(int, input("Enter a row: ").split()))
                for _ in range(3)])

sorted_arr = np.sort(arr, axis=0)

print("Original array:")
print(arr)

print("Column-wise sorted array:")
print(sorted_arr)
~~~
## Output
~~~
Enter a row: 3 1 8
Enter a row: 2 5 6
Enter a row: 1 4 7
Original array:
[[3 1 8]
 [2 5 6]
 [1 4 7]]
Column-wise sorted array:
[[1 1 6]
 [2 4 7]
 [3 5 8]]
 ~~~

## Result
The program successfully sorts each column of a 2D NumPy array in ascending order using np.sort() with axis=0.


