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
    "student_id": ["S1", "S2", "S3"],
    "name": ["Asha", "Ravi", "Maya"],
    "marks": [85, 90, 78]
}

student_data2 = {
    "student_id": ["S4", "S5", "S6"],
    "name": ["Arjun", "Neha", "Kiran"],
    "marks": [88, 92, 81]
}

df1 = pd.DataFrame(student_data1)
df2 = pd.DataFrame(student_data2)

combined_df = pd.concat([df1, df2], axis=0, ignore_index=True)
print(combined_df)

## Output
<img width="345" height="282" alt="image" src="https://github.com/user-attachments/assets/8bd1c8df-741c-4a9d-9191-48b4eb612553" />

## Result
The program concatenates the two DataFrames row-wise and stores the combined data in combined_df.
