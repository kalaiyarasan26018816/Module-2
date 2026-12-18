# Lambda Function in Python: Addition of Two Numbers

## 🎯 Aim
To write a Python program that defines a **lambda function** which takes two arguments `a` and `b`, and returns their sum.

## 🧠 Algorithm
1. Get two integer inputs from the user.
2. Use a **lambda function** to define a function `f` that returns `a + b`.
3. Call the function with the user inputs and print the result.

## 🧾 Program

# Lambda function to add two numbers

# Take two integer inputs from the user
a = int(input("Enter the first number: "))
b = int(input("Enter the second number: "))

# Define a lambda function that returns the sum of a and b
f = lambda a, b: a + b

# Call the function and print the result
print("The sum of", a, "and", b, "is", f(a, b))
## Output
Enter the first number: 5
Enter the second number: 7
The sum of 5 and 7 is 12
## Result
The Python program was written and executed successfully. It used a lambda function to add two integers entered by the user and displayed the correct sum.
