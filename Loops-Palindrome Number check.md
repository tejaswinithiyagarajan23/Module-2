## Loops in Python: Palindrome Number Checker

## 🎯 Aim
To write a Python program that checks whether a given number is a **palindrome** using loops.

## 🧠 Algorithm
1. Get input from the user and assign it to a variable `num`.
2. Assign the value of `num` to a temporary variable `temp`.
3. Initialize a variable `rev` to 0 (used to store the reversed number).
4. Use a `while` loop to reverse the digits:
   - While `temp > 0`:
     - `rev = (10 * rev) + temp % 10`
     - `temp = temp // 10`
5. After the loop, compare `rev` with `num`:
   - If equal, print that the number is a palindrome.
   - Else, print that it is not a palindrome.

## 🧾 Program
# Get input from the user
num = int(input("Enter a number: "))

# Store the original number in a temporary variable
temp = num
rev = 0

# Reverse the digits using a while loop
while temp > 0:
    digit = temp % 10
    rev = (10 * rev) + digit
    temp = temp // 10

# Compare reversed number with the original number
if rev == num:
    print(f"{num} is a palindrome number.")
else:
    print(f"{num} is not a palindrome number.")

## Output
<img width="356" height="77" alt="image" src="https://github.com/user-attachments/assets/e8352171-a0cb-467a-8f5a-20ee085b061a" />
<img width="400" height="85" alt="image" src="https://github.com/user-attachments/assets/36171b55-c2c3-4e3a-a73b-48f74067723f" />


## Result
The Python program to check whether a given number is a palindrome using a while loop was successfully executed, and the output was verified for both palindrome and non-palindrome inputs.
