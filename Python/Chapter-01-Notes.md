# Chapter 1: Python Basics - Notes for Automate the Boring Stuff with Python

My simple notes for Chapter 1 of Automate the Boring Stuff with Python by Al Sweigart.
Read the chapter free here: https://automatetheboringstuff.com

## 1. What is Python?

Python is a programming language that reads like English.
You write instructions, and Python runs them one by one from top to bottom.

## 2. print() and input()

```python
print("Hello")
name = input("What is your name? ")
print("Hello " + name)

## 3. Variables and Data Types

```python
age = 20
price = 19.99
name = "Ahmed"
is_student = True

## 4. Operators
print(2 + 3)   # 5
print(10 - 4)  # 6
print(2 * 3)   # 6
print(10 / 2)  # 5.0
print(10 % 3)  # 1

## 5. Common Errors in Chapter 1
SyntaxError: You forgot a bracket or a quote. Example: print("Hello
NameError: You used a variable that does not exist. Example: print(my_name) without creating my_name
TypeError: You mixed text and number. Example: "Age: " + 20

## 6. How to Debug Chapter 1
Read the error message from bottom to top
Put a breakpoint on the line you think is wrong
Check the Variables panel, what is the value of each variable?
Fix one thing, then run again

## Exercise
Try this and fix the bug with a breakpoint:
name = "Ahmed"
age = 20
print("My name is " + name + " and I am " + age)

Hint: age is int, you cannot add int to str directly.
