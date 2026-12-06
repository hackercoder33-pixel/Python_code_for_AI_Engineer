Python Basics: Chapter-wise Notes

A Jupyter notebook (all_python_ch.ipynb) with short, hands-on examples covering core Python concepts for beginners. Each chapter is a section of the notebook with runnable code cells.

Chapters covered
#	Chapter	Topics
07	Conditional and logical operators	==, !=, >, <, >=, <=, booleans, comparing input() values
08	Type conversion	Implicit conversion (int * float), explicit conversion with int(), float(), str()
09	if / elif / else	Decision making with conditions
10	Functions	Defining functions, parameters, return values
11	Loops	while loop, for loop with range(), looping over lists, continue / break, even number filter
-	Troubleshooting	Syntax errors and runtime errors (for example, division by zero) with fixes
Key concepts at a glance
python
# Comparison returns a boolean
print(4 != 3)          # True

# input() always returns a string, so convert before comparing
age = int(input("what is your age? "))

# if / elif / else
if age == 5:
    print("you can join the school")
elif age > 5:
    print("you should join the higher school")
else:
    print("you can't join the school")

# Function with a return value
def future_age(age):
    return age + 10

# Loops
for i in range(5, 10):
    print(i)
Requirements
Python 3.9 or newer
Jupyter Notebook or JupyterLab
bash
pip install notebook
How to run
Download or clone this project.
Start Jupyter:
bash
jupyter notebook all_python_ch.ipynb
Run the cells from top to bottom with Shift + Enter.
Notes
input() always returns a string. Comparing it directly with an integer gives False, so convert it first with int().
Code after a return statement inside a function never runs.
Some cells are meant to raise errors. The troubleshooting section shows a syntax error and a runtime error (25/0) on purpose so you can learn how to fix them.
Two cells need fixing before they run:
In the while loop cell, x=x+1 is not indented to match the loop body, which causes an IndentationError.
In the last cell, the string "hello name) is missing its closing quote.
The print_school(age, text) function takes a text parameter but never uses it. The name "ali" is hard-coded inside the messages.
Author

Beginner Python learning notes, organized by chapter.
