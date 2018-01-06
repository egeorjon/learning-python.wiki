# The modules

Modules in Python are simply Python files with the .py extension. These files contain/implement a set of functions.
To use the functions of a module, we need to "import" it.

The command is
```python
import <module>
```
The command `import` loads all functions, classes of the file, and executes the module. It means executes what can be executed (variables definition, commands, ...).

A module is always loaded, and executed once. Even if, in a script, we have several import command of the same module, this module will be loaded and executed only with the first command.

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

# The packages

[Python Package Index (“PyPI”)](http://pypi.python.org) 


# Make our own packages