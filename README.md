# Arbitrary Precision Calculator (APC)

## Overview

The Arbitrary Precision Calculator (APC) is a Data Structures project developed in C Programming to perform arithmetic operations on integers of virtually unlimited size.

Unlike standard arithmetic operations that are restricted by fixed-size data types such as `int`, `long`, and `long long`, this calculator stores each digit in a Doubly Linked List, enabling calculations on very large numbers without overflow.

The project supports Addition, Subtraction, Multiplication, and Division while handling numbers that exceed the limits of built-in data types.

---

## Features

* Addition of large integers
* Subtraction of large integers
* Multiplication using Long Multiplication
* Division using Repeated Doubling Technique
* Positive and Negative Number Handling
* Leading Zero Removal
* Input Validation
* Dynamic Memory Management using Doubly Linked Lists

---

## Data Structure Used

### Doubly Linked List

Each digit of the number is stored in a separate node.

Example:

Number:

12345

Stored as:

[1] ⇄ [2] ⇄ [3] ⇄ [4] ⇄ [5]

This approach removes the limitations imposed by standard numeric data types and allows arithmetic operations on numbers of arbitrary length.

---

## Project Workflow

1. Read command-line arguments
2. Validate operands and operator
3. Store digits in Doubly Linked Lists
4. Perform the selected arithmetic operation
5. Generate the result list
6. Display the final output

---

## Arithmetic Operations

### Addition

* Processes digits from Least Significant Digit (LSD) to Most Significant Digit (MSD)
* Uses carry propagation
* Generates the result using linked list insertion

### Subtraction

* Compares operand magnitudes
* Handles borrow propagation
* Removes leading zeros from the final result

### Multiplication

* Implements Long Multiplication
* Generates partial products
* Combines intermediate results using Addition

### Division

* Implements a Repeated Doubling Algorithm
* Finds the largest power-of-two multiple of the divisor
* Reduces the number of subtraction operations
* Generates the quotient efficiently for large integers

---

## Compilation

```bash
gcc *.c -o apc
```

---

## Execution

Addition

```bash
./apc 99999999999999999999 + 1
```

Subtraction

```bash
./apc 100000000000000000000 - 1
```

Multiplication

```bash
./apc 12345678901234567890 x 98765432109876543210
```

Division

```bash
./apc 100000000000000000000 / 7
```

---

## Sample Output

```text
Addition Successful.
RESULT -> 100000000000000000000
```

---

## Learning Outcomes

Through this project, I gained practical experience in:

* Doubly Linked Lists
* Dynamic Memory Allocation
* Big Integer Arithmetic
* Carry and Borrow Propagation
* Long Multiplication Algorithms
* Optimized Division Techniques
* Command-Line Argument Processing
* Modular Programming in C

---

## Author

Mohammed Maaz
