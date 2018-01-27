# Reference

* [PEP 257](https://www.python.org/dev/peps/pep-0257/)
* [Google Python Style Guide](http://google.github.io/styleguide/pyguide.html)

# Comments

For a single line comment, the hash (#) symbol is used:
```python
# This is a comment
>>> a = [1,2,3] # This another comment
```
For comments with multiple lines
```python
# This is a long comment
# and it extends
# to multiple lines
```

Another way of doing this is to use triple quotes, either `'''` or `"""`.

""" This is a long comment
and it extends
to multiple lines
"""

# DocStrings

Python has a unique commenting style using doc strings.
A docstring is a string literal that occurs as the first statement in a module, function, class, or method definition. 

All modules should normally have docstrings, and all functions and classes exported by a module should also have docstrings. Public methods (including the __init__ constructor) should also have docstrings. A package may be documented in the module docstring of the __init__.py file in the package directory.

Such a docstring becomes the __doc__ special attribute of that object. The docstrings are also displayed through the `help`function.

```python
>>> import math
>>> round(1.2)
1
>>> help(round)
Help on built-in function round in module builtins:

round(...)
    round(number[, ndigits]) -> number

    Round a number to a given precision in decimal digits (default 0 digits).
    This returns an int when called with one argument, otherwise the
    same type as the number. ndigits may be negative.

>>> round.__doc__
'round(number[, ndigits]) -> number\n\nRound a number to a given precision in decimal digits (default 0 digits).\nThis returns an int when called with one argument, otherwise the\nsame type as the number. ndigits may be negative.'
```

Similarly:
```python
>>> import math
>>> help(math)
Help on built-in module math:

NAME
    math

DESCRIPTION
    This module is always available.  It provides access to the
    mathematical functions defined by the C standard.

FUNCTIONS
    acos(...)
        acos(x)

        Return the arc cosine (measured in radians) of x.

    acosh(...)
        acosh(x)

        Return the inverse hyperbolic cosine of x.

    ... ...

```

## Docstrings for Functions and Methods

```python
def my_function(arg1, arg2, arg3):
    """Quick description of the function

    Full description of the function
    This description can take several lines

    Args:
        arg1 (type): description of the arg 1
        arg2 (type): description of the arg 2
        arg3 (type): description of the arg 3

    Returns:
        Description of the objects, types returned
    
    Raises:
        Exception: description
    """
```

## Docstrings for classes

```python
class myclass():
    """Quick description of the class

    Full description of the class
    This description can take several lines

    Attributes
        attr1 (type): description
        attr2 (type): description
        attr3 (type): description
    """
```

## DocStrings for a module

Every file should contain license boilerplate. Choose the appropriate boilerplate for the license used by the project (for example, Apache 2.0, BSD, LGPL, GPL)

```python
#!/usr/bin/env python3

# Copyright (c) 20xx Company
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License in the file LICENSE.txt or at
#
#     http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

"""Short description of the module

Long description of the module
with multiple lines
"""
```