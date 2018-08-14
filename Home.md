Welcome to the Python---Generator wiki!

Generator function allow us to write a function that can send a back a value and then later resume to pick up where it left off.

Main difference in syntax will be using a yield statement

def cube(n):
    result = []
    for i in range(n):
        result.append(i**3)
    return result


cube(10)

Result:

[0, 1, 8, 27, 64, 125, 216, 343, 512, 729]

This is not memory effective, since it stores all the list value.

Now let's try a different way hold only one value in the memory:

def cube(n):
    result = []
    for i in range(n):
        result.append(i**3)
    return result



for x in cube(10):
    print(x)


Result:

0
1
8
27
64
125
216
343
512
729

Now let's use generator functionality by using "yield" statement:

def cube(n):
    for i in range(n):
        yield (i**3)

yield_result = cube(11)

next(yield_result)

Result: 0

next(yield_result)

Result: 1

next(yield_result)

Result: 8

Another example on Fibonacci series:

