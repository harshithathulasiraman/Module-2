# 🔺 Looping(Patterns)-Pascal's Triangle Generator in Python

This project demonstrates a simple Python program to generate **Pascal’s Triangle**, where the number of rows is provided by the user.

---

## 🎯 Aim

To write a Python program that generates **Pascal's Triangle** using numbers. The number of rows is accepted from the user.

```python
from math import factorial

n = int(input())

for i in range(n):
    print(" " * (n - i - 1), end="")
    for j in range(i + 1):
        c = factorial(i) // (factorial(j) * factorial(i - j))
        print(c, end=" ")
    print()
```

Output:

```
5
    1 
   1 1 
  1 2 1 
 1 3 3 1 
1 4 6 4 1 
```

Result: The program reads the number of rows and prints Pascal's Triangle using the formula C(n, k) = n! / (k! (n-k)!).

## Result

