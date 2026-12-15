# 🔺 Looping(Patterns)-Pascal's Triangle Generator in Python

This project demonstrates a simple Python program to generate **Pascal’s Triangle**, where the number of rows is provided by the user.

---

## 🎯 Aim

To write a Python program that generates **Pascal's Triangle** using numbers. The number of rows is accepted from the user.

---

## 🧠 Algorithm

1. Start the program.
2. Input the number of rows from the user.
3. Loop from 0 to the number of rows.
4. For each row:
   - Print appropriate spaces to shape the triangle.
   - Compute values using the formula:  
     \[
     C(n, k) = \frac{n!}{k!(n-k)!}
     \]
5. Print all rows of Pascal’s Triangle.
6. End the program.

---

## 🧪 Program
import math

# Input the number of rows from the user
rows = int(input("Enter the number of rows: "))

# Loop from 0 to the number of rows - 1
for n in range(rows):
    # Print leading spaces to shape the triangle
    print(" " * (rows - n), end="")
    
    # Compute and print values for each column in the current row
    for k in range(n + 1):
        # Formula: C(n, k) = n! / (k! * (n - k)!)
        value = math.factorial(n) // (math.factorial(k) * math.factorial(n - k))
        print(value, end=" ")
        
    # Move to the next line after each row
    print()


## Sample Output
<img width="397" height="205" alt="image" src="https://github.com/user-attachments/assets/f56b44af-a595-4074-a366-c5273db5a251" />

## Result
The Python program to generate Pascal's Triangle using nested loops and the binomial coefficient formula was successfully executed, and the desired output was verified.
