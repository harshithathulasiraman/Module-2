## Loops in Python: Palindrome Number Checker

## 🎯 Aim
To write a Python program that checks whether a given number is a **palindrome** using loops.

```python
num = int(input())
temp = num
rev = 0

while temp > 0:
    rev = (10 * rev) + temp % 10
    temp = temp // 10

if rev == num:
    print("The number is a palindrome")
else:
    print("The number is not a palindrome")
```

Output:

```
121
The number is a palindrome
```

Result: The program reverses the digits of the number using a while loop and checks whether the reversed number equals the original.
