# 🧪 Pandas Program: Join Two DataFrames Along Rows

## 🎯 AIM

To write a Python program using Pandas to **join two DataFrames along rows** (row-wise concatenation) and assign all data to a new DataFrame.

---

## 🧠 ALGORITHM

1. **Import Libraries**: Import the `pandas` library.
2. **Create First DataFrame**: Use a dictionary to create `student_data1`.
3. **Create Second DataFrame**: Use another dictionary to create `student_data2`.
4. **Concatenate DataFrames**: Use `pd.concat()` with `axis=0` to concatenate both DataFrames row-wise.
5. **Display Result**: Print the new combined DataFrame.

---

## 💻 Program
~~~
import pandas as pd

student_data1 = pd.DataFrame({
    'Name': ['Alice', 'Bob'],
    'Marks': [85, 75]
})

student_data2 = pd.DataFrame({
    'Name': ['Charlie', 'David'],
    'Marks': [90, 80]
})

result = pd.concat([student_data1, student_data2], axis=0, ignore_index=True)

print(result)
~~~

## Output
~~~
      Name  Marks
0    Alice     85
1      Bob     75
2  Charlie     90
3    David     80
~~~

## Result
The program successfully concatenates two DataFrames row-wise using pd.concat() with axis=0. The ignore_index=True parameter creates a continuous row index.
