# The modules

Modules in Python are simply Python files with the .py extension. A module contains Python definitions and statements. 
To use the functions of a module, we need to "import" it.

The command is
```python
import <module>
```
The command `import` loads all functions, classes of the file, and initiate the module, by executing executable statements.

A module is always initiated once. Even if, in a script, we have several import commands of the same module, this module will be loaded and executed only with the first import command.

```python
>>> import(math)
>>> math.floor(1.2)
1
```

## More about modules

Two functions can help us to see what the module is providing
* `dir(<module>)`
* `help(<module>.<function>)`

Example:
```python
>>> import math
>>>
>>> dir(math)
['__doc__', '__loader__', '__name__', '__package__', '__spec__', 'acos', 'acosh', 'asin', 'asinh', 'atan', 'atan2', 'atanh', 'ceil', 'copysign', 'cos', 'cosh',
'degrees', 'e', 'erf', 'erfc', 'exp', 'expm1', 'fabs', 'factorial', 'floor', 'fmod', 'frexp', 'fsum', 'gamma', 'gcd', 'hypot', 'inf', 'isclose', 'isfinite', 'is
inf', 'isnan', 'ldexp', 'lgamma', 'log', 'log10', 'log1p', 'log2', 'modf', 'nan', 'pi', 'pow', 'radians', 'sin', 'sinh', 'sqrt', 'tan', 'tanh', 'tau', 'trunc']
>>>
>>> help(math.floor)
Help on built-in function floor in module math:

floor(...)
    floor(x)

    Return the floor of x as an Integral.
    This is the largest integer <= x.
>>>
```

## More about import

Each module has its own private symbol table, which is used as the global symbol table by all functions defined in the module.It means that we can use variables, functions, inside a module, with the same names than in another module, without worrying about accidental clashes.

```python
>>> import(math)
>>> floor(1.2)
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
NameError: name 'floor' is not defined
>>>
>>> math.floor(1.2)
1
>>> 
```
There is a variant of the import statement that imports names from a module directly into the importing module’s symbol table.
```python
>>> from math import floor, ceil
>>> floor(1.2)
1
>>> ceil(1.2)
2
>>> log10(100)
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
NameError: name 'log10' is not defined
>>>
```

We can use also a wilcard
```python
>>> from math import *
>>> floor(1.2)
>>> 1
>>> ceil(1.2)
>>> 2
>>> log10(100)
2.0
>>>
```
Use exception to prevent error message 
```python
try:
    from PIL import Image
except ImportError:
    sys.exit("Cannot import from PIL: Do `pip3 install --user Pillow` to install")
```

## Modules and executable statements

If we try to use a module as a script, 
```python
$ python <module file>
```
it will happen exactly the same thing than when we use the `import`command
```python
import <module>
```

For performing tests on the module's functions, or for using the module as a script, we may want to manage two different behaviors of the module.

This can be done using the global variable __name__. 

```python
''' Module Test_module.py
'''
def func1():
    print('Function 1')

def func2():
    print('Function 2')

if __name__ = "__main__":
    func1()
    func2()
```

if we execute the module from the command line we have the following result:
```
$ python test_module.py
Function 1
Function 2
```
if we import the module, we have no output
```python
>>> import test_module
>>>
```
 
# The modules search path

When a module <module> is imported, the interpretor searches
1. In the built-in modules list,
1. In a list of directories given by the variable `sys.path`

This variable is initiated using the values of 
* The directory containing the input script (or the current directory when no file is specified).
* PYTHONPATH, an operating system variable, containing a list of directory names, with the same syntax as the shell variable PATH.
* The installation-dependent default.


# The packages

# Install / uninstall public packages

Packages are a way of structuring Python’s module namespace by using “dotted module names”. For example, the module name `A.B` designates a submodule named `B` in a package named `A`.

A package is a directory containing modules. This directory must include also the file `__init__.py`

For example
```
conversion
    __init__.py
    clothes.py
    physical
        __init__.py
        length.py
        weight.py
    chemical
        __init__.py
        ... ...
```
With this packages structure, we can use several syntaxes for import
```python
>>> import conversion.physical.length
>>>
>>> from conversion.physical import length
>>>
```

## Import * for packages
By default this command is not possible.

The only solution is for the package author to provide an explicit index of the package. The import statement uses the following convention: if a package’s `__init__.py` code defines a list named `__all__`, it is taken to be the list of module names that should be imported when from package import * is encountered.
```python
__all__ = [ "length", "weight" ]
```

## Intra packages references

When packages are structured into subpackages, we can use both absolute, and relative path
For example, if we want, from the chemical package, use a module of the physical package, we can have the following syntax
```python
from ..physical import length
```
Same if we want to use a module of the physical package from the module clothes.py
```python
from .physical import length
```


# Install / uninstall public packages

[Python Package Index (“PyPI”)](http://pypi.python.org) 

To be completed
