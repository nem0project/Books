# Chapter 2: Flow Control - Notes for Automate the Boring Stuff with Python

My simple notes for Chapter 2 of Automate the Boring Stuff with Python by Al Sweigart.
Read the chapter free here: https://automatetheboringstuff.com

## 1. Boolean Values

Python has only two Boolean values:

```python
True
False

## 2. Comparison Operators
print(5 == 5)   # True
print(5 != 5)   # False
print(5 > 3)    # True
print(5 < 3)    # False
print(5 >= 5)   # True
print(5 <= 4)   # False
== means equal, = means save value. This is the most common mistake for beginners.

## 3. Boolean Operators
Python
print(True and True)   # True
print(True and False)  # False
print(True or False)   # True
print(not True)        # False

and = both must be True
or = one is enough to be True
not = flips the value


## 4. if, elif, else
Python
age = 18

if age < 18:
    print("You are young")
elif age == 18:
    print("You are 18")
else:
    print("You are adult")
Python runs only one block. It checks from top to bottom and stops at the first True.

## 5. while Loop
Python
count = 1
while count <= 3:
    print(count)
    count = count + 1
If you forget count = count + 1, the loop will never stop. This is called an infinite loop.

## 6. break and continue
Python
for i in range(5):
    if i == 3:
        break
    print(i)
break = stop the loop completely
continue = skip this round and go to the next round


## 7. for Loop and range()
Python
for i in range(3):
    print("Hello")

for i in range(1, 6, 2):
    print(i)
range(3) = 0, 1, 2
range(1, 6, 2) = 1, 3, 5

## 8. Common Errors in Chapter 2
SyntaxError: You forgot : after if or while. Example: if age > 18
IndentationError: The code inside if is not indented. Python needs 4 spaces.
Infinite Loop: Your while condition never becomes False.


## 9. How to Debug Chapter 2
Put a breakpoint on the if line
Check the Variables panel, what is the value of the condition? True or False?
Use Step Over F10 to see which block Python enters
For while, watch the variable that should change, if it does not change, you found the bug


Exercise
Fix this with a breakpoint:

Python
password = "1234"
while password != "1234":
    print("Try again")
Hint: The loop starts with password already correct, so why does it run? What should the starting value be?



