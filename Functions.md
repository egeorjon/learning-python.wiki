# Functions

Syntax:
```python
def <function name>(<arguments>):
     """ <Documentation strings>
     """
    <statement>
    ... ...
    <statement>
```
For *documentation strings*, please go to [Comments DocStrings](./Comments-DocStrings)

# Variables spaces

The execution of a function introduces a *new symbol table used for the local variables* of the function. This table is **local**

With Python, when we refer to a variable v
* Python will first look for the variable in the local table
* then, if the variable is not found, Python will look for the variable in the local table of the calling function

No local variable `a` exists, Python is using the first `a` declared
```python
>>> a = 5
>>> def print_a():
...     print("a = {0}.".format(a))
... 
>>> print_a()
a = 5.
>>> a = 8
>>> print_a()
a = 8.
>>>
```
Local variable exists, Python uses it, rather than using the first `a`
```python
>>> a = 5
>>> def print_a():
...     a = 8
...     print("a = {0}.".format(a))
... 
>>> print_a()
a = 8.
>>> a
5
```
# Global variable



# Functions parameters

## Default arguments

```python
def my_function(arg1, arg2=4, arg3='Please try again!'):
    pass
``` 
In this case, when we call the function, the only the first argument is mandatory. The other are optionals.

This function can be called as following:
* `my_function('Test')`,
* `my_function('Test', 3)`,
* `my_function('Test', 3, 'Thanks')`.

The default values are evaluated at the point of function definition in the defining scope, so that
```python
i = 5

def f(arg=i):
    print(arg)

i = 6
f()
```

## Keyword Arguments

Functions can also be called using keyword arguments of the form kwarg=value
with the following definition
```python
def my_function(value, action='add', type='weight'):
    pass
``` 

We can call the function with the following sentences:
* `my_function(1000)`,
* `my_function(1000, type='length')`,
* `my_function(value=1000, action='multiply')`,
* `my_function(type='length', value=1000)`.

