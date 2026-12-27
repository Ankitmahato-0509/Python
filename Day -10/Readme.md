# Day 10 – Functions with Outputs & Calculator Mini Project

This notebook is part of my **Python learning journey** and focuses on **Functions with Return Values**, **Multiple Return Paths**, **Docstrings**, **Scope**, and **Function-Driven Program Design**.

The notebook also includes a practical **Calculator** mini project using functions, dictionaries, loops, and user input.

---

## Table of Contents

- [Topics Covered](#-topics-covered)
- [1. Functions with Outputs](#1-functions-with-outputs)
- [2. Formatting Names Inside a Function](#2-formatting-names-inside-a-function)
- [3. Returning a Value](#3-returning-a-value)
- [4. Multiple Return Statements Early Return](#4-multiple-return-statements-early-return)
- [5. Leap Year & Days in Month](#5-leap-year--days-in-month)
- [6. Keyword Arguments](#6-keyword-arguments)
- [7. Functions Inside a Dictionary](#7-functions-inside-a-dictionary)
- [Mini Project – Calculator](#-mini-project--calculator)
- [Key Learning](#-key-learning)
- [Skills Practiced](#-skills-practiced)
- [Requirements](#-requirements)
- [Learning Goal](#-learning-goal)

---

## Topics Covered

- Functions with outputs (return values)
- `print()` vs `return`
- Formatting strings inside functions
- Multiple return statements / early returns
- Input validation inside functions
- Leap year logic with nested conditionals
- Keyword arguments
- Docstrings
- Functions stored in dictionaries
- Looping with `while` and `should_continue` flags
- Building a calculator mini project

---

## 1. Functions with Outputs

A function can **return** a value instead of just printing it. The returned value can be stored in a variable and reused later.

### Example – Printing inside a function

```python
def format_name(f_name, l_name):
    print(f_name.title())
    print(l_name.title())

format_name("ankit", "ANKIT")
```

**Output:**

```
Ankit
Ankit
```

> Here the function only prints — nothing is returned.

---

## 2. Formatting Names Inside a Function

The function can format both names and print the combined result.

```python
def format_name(f_name, l_name):
    formatted_fname = f_name.title()
    formatted_lname = l_name.title()
    print(f"{formatted_fname} {formatted_lname}")

format_name("ankit", "MAHATO")
```

**Output:**

```
Ankit Mahato
```

---

## 3. Returning a Value

Using `return` instead of `print` makes the function's output reusable.

```python
def format_name(f_name, l_name):
    formatted_fname = f_name.title()
    formatted_lname = l_name.title()
    return f"{formatted_fname} {formatted_lname}"

formatted_string = format_name("ankit", "MAHATO")
print(formatted_string)
```

**Output:**

```
Ankit Mahato
```

> The returned string is stored in `formatted_string` and printed outside the function.

---

## 4. Multiple Return Statements Early Return

A function can have more than one `return` statement. The first one that executes ends the function immediately.

```python
def format_name(f_name, l_name):
    if f_name == "" or l_name == "":
        return "You didn't provide valid inputs."
    formatted_fname = f_name.title()
    formatted_lname = l_name.title()
    return f"{formatted_fname} {formatted_lname}"

formatted_string = format_name(
    input("What is your First name? "),
    input("What is your last name? ")
)
print(formatted_string)
```

> If either input is empty, the function returns the error message and stops. Otherwise it returns the formatted full name.

---

## 5. Leap Year & Days in Month

This exercise combines **nested conditionals**, **boolean returns**, and **list indexing** inside functions.

```python
def is_leap(year):
    if year % 4 == 0:
        if year % 100 == 0:
            if year % 400 == 0:
                return True
            else:
                return False
        else:
            return True
    else:
        return False


def days_in_month(year, month):
    month_days = [31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31]

    if is_leap(year) and month == 2:
        return 29

    return month_days[month - 1]


year = int(input("Enter a year: "))
month = int(input("Enter a month: "))
days = days_in_month(year, month)
print(days)
```

**Example:**

```
Enter a year: 2024
Enter a month: 2
29
```

> `is_leap()` returns `True` or `False`, and `days_in_month()` uses that result to decide whether February has 29 days.

---

## 6. Keyword Arguments

Arguments can be passed by name, which makes function calls clearer and order-independent.

```python
def format_name(f_name, l_name):
    formatted_f_name = f_name.title()
    formatted_l_name = l_name.title()
    return f"{formatted_f_name} {formatted_l_name}"

formatted_name = format_name(f_name="AnKIt", l_name="MahATo")
print(formatted_name)
```

**Output:**

```
Ankit Mahato
```

---

## 7. Functions Inside a Dictionary

Functions can be stored as values in a dictionary and called by their key. This is the core idea behind the calculator project.

```python
def add(n1, n2):
    return n1 + n2

def subtract(n1, n2):
    return n1 - n2

def multiply(n1, n2):
    return n1 * n2

def divide(n1, n2):
    return n1 / n2

operations = {
    "+": add,
    "-": subtract,
    "*": multiply,
    "/": divide,
}
```

> Each symbol maps to a function, so `operations["+"](2, 3)` returns `5`.

---

## Mini Project – Calculator

The notebook includes a **Calculator** project.

The program:

- Displays a calculator logo using the `art` module
- Asks for the first number
- Repeatedly asks for an operation and the next number
- Performs the calculation using the function stored in the `operations` dictionary
- Lets the user continue with the previous answer or start a new calculation

### Full Code

```python
import art

def add(n1, n2):
    return n1 + n2

def subtract(n1, n2):
    return n1 - n2

def multiply(n1, n2):
    return n1 * n2

def divide(n1, n2):
    return n1 / n2

operations = {
    "+": add,
    "-": subtract,
    "*": multiply,
    "/": divide,
}

def calculator():
    print(art.Calculator)

    num1 = float(input("What is the first number?: "))
    should_continue = True

    while should_continue:
        for symbol in operations:
            print(symbol)

        operation_symbol = input("Pick an operation: ")
        num2 = float(input("What is the next number?: "))

        answer = operations[operation_symbol](num1, num2)
        print(f"{num1} {operation_symbol} {num2} = {answer}")

        choice = input(
            f"Type 'y' to continue calculating with {answer}, "
            "or 'n' to start a new calculation: "
        )

        if choice == "y":
            num1 = answer
        else:
            should_continue = False
            print("\n" * 20)

calculator()
```

### Example Output

```
What is the first number?: 5
+
-
*
/
Pick an operation: -
What is the next number?: 3
5.0 - 3.0 = 2.0
Type 'y' to continue calculating with 2.0, or 'n' to start a new calculation: y
+
-
*
/
Pick an operation: +
What is the next number?: 5
2.0 + 5.0 = 7.0
```

> The loop continues until the user types `n`, at which point the program clears the screen by printing newlines.

---

## Key Learning

Through this notebook, I practiced:

- Writing functions that return values
- Understanding the difference between `print()` and `return`
- Using multiple return statements for input validation
- Formatting strings with `.title()` and f-strings
- Combining nested conditionals with boolean returns
- Using keyword arguments
- Storing functions in dictionaries
- Iterating over dictionary keys to display options
- Using `while` loops with a `should_continue` flag
- Reusing the previous answer in a chained calculation
- Building a practical calculator mini project

---

## Skills Practiced

| Skill | Description |
|---|---|
| Python | Core language fundamentals |
| Functions | Defining and calling reusable blocks |
| Return Values | Passing data back from functions |
| Conditionals | `if` / `elif` / `else` logic |
| Dictionaries | Key-value storage and function mapping |
| Loops | `while` loops with control flags |
| User Input | Reading and validating input |
| String Formatting | `.title()`, f-strings |
| Keyword Arguments | Named parameters in function calls |
| Logic Building | Structuring multi-step programs |
| Problem Solving | Turning requirements into working code |

---

## Requirements

- Python 3.11+
- Jupyter Notebook / JupyterLab / VS Code
- `art` module for the Calculator logo

Install the `art` module:

```bash
pip install art
```

---

## Learning Goal

This notebook is part of my Python learning journey to:

- Strengthen Python fundamentals
- Understand how functions return and pass data
- Improve logical thinking with nested conditionals
- Practice problem solving through mini projects
- Learn how to store and call functions dynamically
- Prepare for more advanced Python concepts like scope, recursion, and OOP

---
