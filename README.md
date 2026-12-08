# C – 2D Array Row Analysis

## 📌 Project Overview

This project focuses on processing specific rows of a two-dimensional array using C functions.

The exercises demonstrate how additional function parameters can be used to select a particular row and perform calculations on its elements.

## 🎯 Learning Objectives

- Passing two-dimensional arrays to functions.
- Using additional parameters to select specific rows.
- Accessing array elements using row and column indices.
- Performing calculations on selected rows.
- Returning calculated values from functions.
- Understanding nested loops and conditional statements.

## 🧠 Topics Covered

| Topic | Description |
|---|---|
| 2D Arrays | Working with rows and columns |
| Functions | Creating and calling functions |
| Function Parameters | Passing arrays and row indices |
| Array Traversal | Accessing selected rows |
| For Loops | Iterating through columns |
| If Statements | Checking numerical conditions |
| Return Values | Returning calculation results |

## 📊 Exercise 1 – Branch Sales Analyzer

A company has three branches, each selling four different products.

The program calculates the total sales of a selected branch.

### Example Data

```c
int sales[3][4] = {
    {12, 8, 15, 5},
    {7, 10, 6, 9},
    {20, 4, 11, 13}
};
```

### Function

`calculateBranchTotal()`

The function receives the sales array and a branch index. It calculates the total sales of the selected branch and returns the result.

### Expected Output

```text
Branch 1 total sales: 32
```

## 🔍 Exercise 2 – Positive Number Counter

A second exercise uses a 3x3 array.

The program counts the positive numbers in each row by calling a function with the selected row index.

### Example Data

```c
int values[3][3] = {
    {2, -1, 5},
    {-3, 4, 0},
    {7, 8, -2}
};
```

### Expected Output

```text
Row 0: 2 positive numbers
Row 1: 1 positive numbers
Row 2: 2 positive numbers
```

## 💡 Key Takeaways

This practice session reinforces how functions can operate on specific parts of a two-dimensional array.

It also demonstrates how a single function can be reused with different row indices instead of repeating the same calculation.

## 🛠️ Technologies

- Programming Language: C
- IDE: Code::Blocks
- Standard Library: stdio.h

---

**Part of my daily C programming practice.**
