# Lambda Function in Python: Addition of Two Numbers

## 🎯 Aim
To write a Python program that defines a **lambda function** which takes two arguments `a` and `b`, and returns their sum.

## 🧠 Algorithm
1. Get two integer inputs from the user.
2. Use a **lambda function** to define a function `f` that returns `a + b`.
3. Call the function with the user inputs and print the result.

## 🧾 Program
~~~
a = int(input("Enter the first integer: "))
b = int(input("Enter the second integer: "))

f = lambda a, b: a + b

print("Sum:", f(a, b))
~~~
## Output
~~~
Enter the first integer: 7
Enter the second integer: 5
Sum: 12
~~~
## Result
The lambda function f returns the sum of the two input integers.
