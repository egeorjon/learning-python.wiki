# Conditions operators

Operator | Symbol
---------|----------
and | and
or | or
not | not
below / below or equal | < <=
above / above or equal | > >=
equal | ==
not equal | != 

# *If* statement

Syntax:
```python
if <condition>:
    <statement>
    ... ...
    <statement>
[elif <condition>:
    <statement>
    ... ...
    <statement>
[else:
    <statement>
    ... ...
    <statement>
]]
```

Example:
```python
if x > 0 and y > 0:
    print("Both values are above 0"
elif x<0 and y>0:
    print("x<0 and y>0")
else 
    print("The other cases")
```

# *for* statement
 Python’s for statement iterates over the items of any sequence (a list or a string).

Syntax:
```python
for <variable> in <sequence>:
    <statement>
    ... ...
    <statement>
```
Again, sequence = list or string

Example: 
```python
>>> values = [ 1, 3, 5]
>>> for i in values:
...     print(i)
...
1
3
5
```

```python
>>> for i in range(4):
...     print(i)
...
0
1
2
3
```

```python
>>> for i in range(1,4):
...     print(i)
...
1
2
3
```

```python
>>> d = {'x': 1, 'y': 2, 'z': 3} 
>>> for key, value in d.items():
...     print("%:%".format(key,value))
...
x:1
y:2
z:3
```

# *while* statement