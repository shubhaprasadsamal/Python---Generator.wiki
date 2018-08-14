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

# iter() Function:


s = 'hello'

for i in s:
    print(i)

Result:

h
e
l
l
o


next(s)

---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-39-61c30b5fe1d5> in <module>()
----> 1 next(s)

TypeError: 'str' object is not an iterator


Hence although the string object is iterable but we didn't convert it to generator. To turn this string to a generator:

iter_s = iter(s)

next(iter_s)

result: 'h'

next(iter_s)

result: 'e'