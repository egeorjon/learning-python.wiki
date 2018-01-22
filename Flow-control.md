# Conditions operators

Operator | Symbol
---------|----------
and | and
or | or
not | not (1)
below / below or equal | < <=
above / above or equal | > >=
equal | ==
not equal | != 
in | in (2)

1. `not` has a lower priority than non-Boolean operators, so `not a == b` is interpreted as `not (a == b)`, and `a == not b` is a syntax error.
1. **In** operator
```python
if ok in ('y', 'ye', 'yes'):
    print('True')
```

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

Examples: 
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
>>> # with dictionnaries
... d = {'x': 1, 'y': 2, 'z': 3} 
>>> for key, value in d.items():
...     print("%:%".format(key,value))
...
x:1
y:2
z:3
```

# *while* statement

Syntax:
```python
while <condition>:
    <statement>
    ... ...
    <statement>
```

Examples

```python
>>> x=1
>>> while x<5:
...     print(x)
...     x +=1
...
1
2
3
4
```

```python
>>> #Infinite loop
>>> while True:
...     print("Infinite")
...
Infinite
Infinite
... ...
Infinite
```

# *break* / *continue* / *else* / *pass*

## *break* / *continue*

* break: stop the loop, and move out of the loop immediately
* continue: stop the current iteration of the loop, and jump to the next iteration

```python
>>> for n in range(2, 10):
...     for x in range(2, n):
...         if n % x == 0:
...             print(n, 'equals', x, '*', n//x)
...             break
...
4 equals 2 * 2
6 equals 2 * 3
8 equals 2 * 4
9 equals 3 * 3
```

```python
>>> for num in range(2, 10):
...     if num % 2 == 0:
...         print("Found an even number", num)
...         continue
...     print("Found a number", num)
Found an even number 2
Found a number 3
Found an even number 4
Found a number 5
Found an even number 6
Found a number 7
Found an even number 8
Found a number 9
```

## *else*

`else` clause is executed when 
* the loop terminates through exhaustion of the list (with for) 
* or when the condition becomes false (with while)

`else` is NOT executed when the loop is terminated by a break statement

```python
>>> for n in range(2, 10):
...     for x in range(2, n):
...         if n % x == 0:
...             print(n, 'equals', x, '*', n//x)
...             break
...     else:
...         # loop fell through without finding a factor
...         print(n, 'is a prime number')
...
2 is a prime number
3 is a prime number
4 equals 2 * 2
5 is a prime number
6 equals 2 * 3
7 is a prime number
8 equals 2 * 4
9 equals 3 * 3
```

# *pass*

The `pass` statement does nothing. It can be used when a statement is required syntactically but the program requires no action.

```python
>>> while True:
...     pass  # Busy-wait for keyboard interrupt (Ctrl+C)
...
```

```python
>>> class AnEmptyClass:
...     pass
...
```



