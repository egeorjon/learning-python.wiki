# Introduction

When we write a program, we have two kinds of errors
* Syntax errors (or parising errors): errors occurring when we write something wrong (bad syntax, missing semi-colon, ...)
    * This error is raised by Python, as soon as we are trying to run the program. 
    * If we have such error, nothing is executed.
* "runtime" errors: errors occurring during the program execution. 
    * The program syntax is correct,
    * But something goes wrong.

These runtime errors are called **Exceptions**.
```python
>>> int('a')
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
ValueError: invalid literal for int() with base 10: 'a'
>>>
```
or 
```python
>>> 3.14/0
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
ZeroDivisionError: float division by zero
>>>
```
In the two examples above, 
* `ValueError`, and `ZeroDivisionError` are exception types,
* `invalid literal for int() with base 10: 'a'` and `float division by zero` are the error messages

When these exceptions occur, it causes the current process to stop and passes it to the calling process until it is handled. If not handled, our program will crash.

# Handling Exception with Python

Syntax:
```python
try:
   # Do something
   ... ...

except <Exception type 1> as <Exception message>:
   # Handle <Exception type 1> exception
   ... ...

except Exception type 2 as <Exception message>, Exception type 3 as <Exception message>:
   # Handle multiple exceptions
   # ... ...

except:
   # handle all other exceptions
   ... ...
else:
   # Option statement
   # statements to be executed when the try section: sentence is done without error
   ... ...
finally:
   # Option statement
   # Executed no matter what happen in the try section
   ... ...
```

Example:
```python
try:
    result = Numerator / Denominator
except NameError:
    print("Variable Numerator or DenominatorLa is not defined.")
except TypeError:
    print("One of the variable Numerator / Denominator is not a numeric value, and cannot be used in a division")
except ZeroDivisionError:
    print("Denominator is equal to 0")
else:
    print("The division result is", result)
```

## Exception are objects

The exceptions are objects: once we get them with the `as` statement, we can use them as usual objects.
```python
try:
    f = open("nawak")
except IOError as e:
    print("args: ", e.args)
    print("errno: ", e.errno)
    print("filename: ", e.filename)
    print("strerror: ", e.strerror)
    raise e # we can raise the exception again in order to catch it later
    # raise <another exception> we can raise another exception.
``` 

This example will give the following result:
```
## args: (2, 'No such file or directory')
## errno: 2
## filename: nawak
## strerror: No such file or directory
```

# User defined exceptions

Python has many [built-in exceptions](#built-in-exception-hierarchy) which forces your program to output an error when something in it goes wrong.
However, sometimes you may need to create custom exceptions that serves your purpose
We have two ways for managing our own exceptions
* Use the existing exception classes,
* Add and manage our own exception classes

## Use the existing exception classes
The syntax is the following:
```python
try:
    # statements
    ... ...
    raise <built-in exception type>(<message>)
except <the built-in exception type> as <exception>)
    # statements
    ... ...
```
Example
```python
try:
   a = int(input("Enter a positive integer: "))
   if a <= 0:
      raise ValueError("That is not a positive number!")
except ValueError as ve:
   print(ve)
```
provides the following result:
```
Enter a positive integer: -2
That is not a positive number!
```

## Create our own exception type

Example coming from [Programiz](https://www.programiz.com/python-programming/user-defined-exception)

```python
# define Python user-defined exceptions
class ValueTooSmallError(Exception):
   """Raised when the input value is too small"""
   pass

class ValueTooLargeError(Exception):
   """Raised when the input value is too large"""
   pass

# our main program
# user guesses a number until he/she gets it right

# you need to guess this number
number = 10

while True:
   try:
       i_num = int(input("Enter a number: "))
       if i_num < number:
           raise ValueTooSmallError
       elif i_num > number:
           raise ValueTooLargeError
       break
   except ValueTooSmallError:
       print("This value is too small, try again!")
       print()
   except ValueTooLargeError:
       print("This value is too large, try again!")
       print()

print("Congratulations! You guessed it correctly.")
```

# Built-in Exception hierarchy

```
BaseException
 +-- SystemExit (Raised by sys.exit() function)
 +-- KeyboardInterrupt (Raised when the user hits interrupt key (Ctrl+c or delete))
 +-- GeneratorExit
 +-- Exception
      +-- StopIteration
      +-- StopAsyncIteration (Raised by next() function to indicate that there is no further item to be returned by iterator)
      +-- ArithmeticError
      |    +-- FloatingPointError (Raised when a floating point operation fails.)
      |    +-- OverflowError (Raised when result of an arithmetic operation is too large to be represented.)
      |    +-- ZeroDivisionError (Raised when second operand of division or modulo operation is zero)
      +-- AssertionError (Raised when assert statement fails)
      +-- AttributeError (Raised when attribute assignment or reference fails)
      +-- BufferError
      +-- EOFError (Raised when the input() functions hits end-of-file condition)
      +-- ImportError (Raised when the imported module is not found)
      |    +-- ModuleNotFoundError
      +-- LookupError
      |    +-- IndexError (Raised when index of a sequence is out of range)
      |    +-- KeyError (Raised when a key is not found in a dictionary)
      +-- MemoryError (Raised when an operation runs out of memory)
      +-- NameError (Raised when a variable is not found in local or global scope)
      |    +-- UnboundLocalError (Raised when a reference is made to a local variable in a function or method, but no value has been bound to that variable)
      +-- OSError (Raised when system operation causes system related error)
      |    +-- BlockingIOError
      |    +-- ChildProcessError
      |    +-- ConnectionError
      |    |    +-- BrokenPipeError
      |    |    +-- ConnectionAbortedError
      |    |    +-- ConnectionRefusedError
      |    |    +-- ConnectionResetError
      |    +-- FileExistsError
      |    +-- FileNotFoundError
      |    +-- InterruptedError
      |    +-- IsADirectoryError
      |    +-- NotADirectoryError
      |    +-- PermissionError
      |    +-- ProcessLookupError
      |    +-- TimeoutError
      +-- ReferenceError (Raised when a weak reference proxy is used to access a garbage collected referent)
      +-- RuntimeError (Raised when an error does not fall under any other category)
      |    +-- NotImplementedError (Raised by abstract methods)
      |    +-- RecursionError
      +-- SyntaxError (Raised by parser when syntax error is encountered)
      |    +-- IndentationError (Raised when there is incorrect indentation)
      |         +-- TabError (Raised when indentation consists of inconsistent tabs and spaces)
      +-- SystemError (Raised when interpreter detects internal error)
      +-- TypeError (Raised when a function or operation is applied to an object of incorrect type)
      +-- ValueError (Raised when a function gets argument of correct type but improper value)
      |    +-- UnicodeError  (Raised when a Unicode-related encoding or decoding error occurs)
      |         +-- UnicodeDecodeError (Raised when a Unicode-related error occurs during decoding)
      |         +-- UnicodeEncodeError (Raised when a Unicode-related error occurs during encoding)
      |         +-- UnicodeTranslateError (Raised when a Unicode-related error occurs during translating)
      +-- Warning
           +-- DeprecationWarning
           +-- PendingDeprecationWarning
           +-- RuntimeWarning
           +-- SyntaxWarning
           +-- UserWarning
           +-- FutureWarning
           +-- ImportWarning
           +-- UnicodeWarning
           +-- BytesWarning
           +-- ResourceWarning
```

# References

* [Gestion des erreurs en Python](http://sametmax.com/gestion-des-erreurs-en-python/)
* [The definitive guide to Python exceptions ](https://julien.danjou.info/blog/2016/python-exceptions-guide)