# Numbers

List of numbers that can be managed with Python
* Integer
* Float
* Fraction
* Complex 

Type|Python Type | Literal
----|----|----
Integers | int | 123, -25, 32767
decimal|Float| 3.14116, -32.7, 34E-10
Fraction|Fraction| Fraction(1,3)
Complex|complex|3+4j

# Binaries, octal, hexa, decimal

Notation:
* Octal: 0o163
* Hexa: 0x33AAFF
* Binairies: 0b10011010

Conversion functions: `bin()`, `hex()`, `oct()`, `int()`

```python
>>> x = 1234
>>> bin(x)
'0b10011010010'
>>> oct(x)
'0o2322'
>>> hex(x)
'0x4d2'
>>> int('4d2', 16)
1234
>>> int('10011010010', 2)
1234
>>>
```

Display functions:
```python
>>> format(x, 'b')
'10011010010'
>>> format(x, 'o')
'2322'
>>> format(x, 'x')
'4d2'
>>>
```

# Operations on numbers

Operators | Description
---- | ----
x + y | Addition
x - y | Subtraction
x * y | Multiplication
x / y | Division
x // y | floored quotient of x and y
x % y | remainder of x / y
divmod(x, y) | the pair (x // y, x % y)
x ** y | Power
pow(x, y) | Power
x \| y | Bitwise OR (union)
x & y | Bitwise AND (intersection)
x ^ y | Bitwise XOR

# Math library

For simple rounding, use the built-in round(<value>, <ndigits>) function.

```python
>>> import math
>>> round(1.23, 1)
1.2
>>> round(1.27, 1)
1.3
```

The number of digits given to round() can be negative, in which case rounding takes
place for tens, hundreds, thousands, and so on.

```python
>>> import math
>>> a = 1627731
>>> round(a, -1)
1627730
>>> round(a, -2)
1627700
>>> round(a, -3)
1628000
```

Some other Math functions

Syntax | Function/Constant | Example
---|---|---
math.pi | PI | 3.141592653589793
math.sqrt | square root | math.sqrt(9) => 3

# Other libraries

Syntax | Function/Constant | Example
---|---|---
random.random() | random number | 0.7082048489415967
random.choice([1,2,3,4]) | random item| 1

# Decimal numbers

A well-known issue with floating-point numbers: we cannot compare decimal numbers.

```python
>>> a = 4.2
>>> b = 2.1
>>> a + b
6.300000000000001
>>> (a + b) == 6.3
False
>>>
```

```python
>>> from decimal import Decimal
>>> a = Decimal('4.2')
>>> b = Decimal('2.1')
>>> a + b
Decimal('6.3')
>>> print(a + b)
6.3
>>> (a + b) == Decimal('6.3')
True
>>>
```

A major feature of `decimal` is that it allows you to control different aspects of calculations,
including number of digits and rounding.

```python
>>> from decimal import localcontext
>>> a = Decimal('1.3')
>>> b = Decimal('1.7')
>>> print(a / b)
0.7647058823529411764705882353
>>> with localcontext() as ctx:
... ctx.prec = 3
... print(a / b)
...
0.765
>>> with localcontext() as ctx:
... ctx.prec = 50
... print(a / b)
...
0.76470588235294117647058823529411764705882352941176
>>>
```

# Complex

```python
>>> a = complex(2, 4)
>>> b = 3 - 5j
>>> a
(2+4j)
>>> b
(3-5j)
>>>
```

```python
>>> a.real
2.0
>>> a.imag
4.0
>>> a.conjugate()
(2-4j)
>>>
```

```python
>>> a + b
(5-1j)
>>> a * b
(26+2j)
>>> a / b
(-0.4117647058823529+0.6470588235294118j)
>>> abs(a)
4.47213595499958
>>>
```

# Bitwise Operations on Integer Types

Operation | Result
----|----
x \| y | bitwise or of x and y   
x ^ y | bitwise exclusive or of x and y   
x & y | bitwise and of x and y   
x << n | x shifted left by n bits (1)(2) 
x >> n | x shifted right by n bits (1)(3) 
~x | the bits of x inverted 

# Cast numbers

```python
>>> a = 2.0
>>> type(a)
<class 'float'>
>>> a = int(2.0)
<class 'int'>
>>> a = int(2.5)
<class 'int'>
>>> a
2
```

```python
>>> a = 2
>>> type(a)
<class 'int'>
>>> a = int(2)
<class float'>
>>> a
2.0
```