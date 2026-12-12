# Strings-Palindrome Check in Python (Without Built-in Functions)

## 🎯 Aim
To write a Python program to check whether the string `"google"` is a **palindrome** or not, without using built-in palindrome checking functions.

## 🧠 Algorithm
1. Assign the string `"google"` to a variable.
2. Reverse the string manually using slicing (`[::-1]`).
3. Compare the original string with the reversed string.
   - If they are equal, print that the string is a palindrome.
   - Otherwise, print that it is not a palindrome.
4. Execute the program.

## 🧾 Program

```
s = "google"

rev = s[::-1]

if s == rev:
    print("Palindrome")
else:
    print("Not a Palindrome")
```
## Output
<img width="480" height="108" alt="{E43B7D36-13F3-4B49-A993-D56F9479FF20}" src="https://github.com/user-attachments/assets/974f2792-c7a3-4db9-b9ca-4b1ba896acff" />

## Result
Thus, the Python program to check whether the string "google" is a palindrome using string slicing was executed successfully.
