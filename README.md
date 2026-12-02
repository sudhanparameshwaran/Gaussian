# Gaussian Elimination

## AIM:
To write a program to find the solution of a matrix using Gaussian Elimination.

## Equipments Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Moodle-Code Runner

## Algorithm
1. Get the number of variables and read the augmented matrix.
2. Convert the matrix into upper triangular form using Gaussian elimination.
3. Find the values of variables using back substitution.
4. Display the calculated values of \(X_0, X_1, \ldots, X_{n-1}\) up to two decimal places.

## Program:
```
/*
Program to find the solution of a matrix using Gaussian Elimination.
Developed by: Sudhan P
RegisterNumber: 26019297
*/
```
import os
os.environ["OPENBLAS_NUM_THREADS"]= "1"

import numpy as np
import sys

n = int(input())

a = np.zeros((n,n+1))

x = np.zeros(n)

for i in range(n):
    for j in range(n+1):
        a[i][j]=(input())
        
for i in range(n):
    if a[i][i] == 0.0:
        sys.exit('Divide by zero detected!')

    for j in range(i+1,n):
        ratio = a[j][i]/a[i][i]

        for k in range(n+1):
            a[j][k] = a[j][k] - ratio * a[i][k]

x[n-1] = a[n-1][n]/a[n-1][n-1]

for i in range(n-2,-1,-1):
    x[i] = a[i][n]

    for j in range(i+1,n):
        x[i] = x[i] - a[i][j]*x[j]

    x[i] = x[i]/a[i][i]

print(" ".join(f"X{i} = {x[i]:.2f}" for i in range(n)))

## Output:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/1a1f7f10-f4f1-45ce-8674-b9213a4e5744" />


## Result:
Thus the program to find the solution of a matrix using Gaussian Elimination is written and verified using python programming.

