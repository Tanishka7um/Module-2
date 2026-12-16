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
<img width="647" height="397" alt="Screenshot 2026-12-16 111323" src="https://github.com/user-attachments/assets/ed989811-d3a1-4234-8838-1fd9188bf481" />

## Output
<img width="817" height="137" alt="Screenshot 2026-12-16 111331" src="https://github.com/user-attachments/assets/40495377-15b2-4ede-ba59-ef5d534bff57" />

## Result
Thus, the program is executed successfully.
