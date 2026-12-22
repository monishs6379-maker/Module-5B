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
import pandas as pd

student_data1 = {
    'student_id': ['S1', 'S2', 'S3'],
    'name': ['Anu', 'Bala', 'Kumar']
}

student_data2 = {
    'student_id': ['S4', 'S5', 'S6'],
    'name': ['Ravi', 'Priya', 'Ram']
}

df1 = pd.DataFrame(student_data1)
df2 = pd.DataFrame(student_data2)

df3 = pd.concat([df1, df2], axis=0)

print("Combined DataFrame:")
print(df3)
## Output
  student_id   name
0         S1    Anu
1         S2   Bala
2         S3  Kumar
0         S4   Ravi
1         S5  Priya
2         S6    Ram
## Result
a Python program using Pandas to **join two DataFrames along rows** (row-wise concatenation) and assign all data to a new DataFrame has been successfully executed.
