# Core types

Type|Comments/examples
-----|----
numbers | 1, 2, 3.14116, Fraction
Strings | "Alfred", 'Example'
lists | [1, 2, 3] [ 'A', 'B', 'C] [1, 'AB', '3', 'Toto']
Dictionnaries | { Key1: Value1, Key2:Value2 } { 1:'A', 2:'B', 3:'C' }
Tuples | (1, 'A', 2, 'B')
Booleans | True False
Other core types | None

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

## Binaries, octal, hexa, decimal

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

## Operations on numbers

Operators | Description
---- | ----
x + y | Addition
x - y | Subtraction
x * y | Multiplication
x / y | Division
x ** y | Power
x \| y | Bitwise OR (union)
x & y | Bitwise AND (intersection)
x ^ y | Bitwise XOR

# Strings
