List comprehension is powerful and must know concept in Python.

In order to understand what is a list comprehension, let's take an example:
Suppose: we want to create a list of even integers from 2 to 10.

The first approach is building a loop
```python
l = []
for i in range(2,10):
    if i % 2 == 0:
        l.append(i)
```

Python allows an easier way to proceed, using **List Comprehension**
```python
l = [ i for in range(2,10) if i%2 == 0 ]
```

# Syntax

When we have loop like:
```python
for (set of values to iterate):     # The iterator
    if (conditional filtering):     # The filtering
        output_expression()         # Output
```

We can get the same result, in one line, with a List Comprehension:
```python
    [ output_expression() for(set of values to iterate) if(conditional filtering) ]
```

# Examples

```python
>>> [x**2 for x in range(0,10)]
[0, 1, 4, 9, 16, 25, 36, 49, 64, 81]
>>>
>>> [x for x in range(1,20) if x%2==0 ]
[2, 4, 6, 8, 10, 12, 14, 16, 18]
>>>
>>> [ [0]*3 for i in range(0,3) ]
>>> [ [0,0,0]
      [0,0,0]
      [0,0,0] ]
>>>
>>> # Flatten a matrix
>>> matrix = [ [1, 2, 3], [4, 5, 6], [7, 8, 9] ]
>>> return [x for row in matrix for x in row ]
[ 1, 2, 3, 4, 5, 6, 7, 8, 9 ]
>>>
>>> # Transpose a matrix
>>> matrix
>>> matrix = [ [1, 2, 3], 
               [4, 5, 6], 
               [7, 8, 9] ]
>>> [[row[i] for row in matrix] for i in range(3)]
>>> [[1, 4, 7], 
     [2, 5, 8], 
     [3, 6, 9] ]
>>>
>>> # Nested if
>>> [y for y in range(100) if y % 2 == 0 if y % 5 == 0]
[0, 10, 20, 30, 40, 50, 60, 70, 80, 90]
>>>
>>> # Filtering before the loop
>>> ["Even" if i%2==0 else "Odd" for i in range(10)]
['Even', 'Odd', 'Even', 'Odd', 'Even', 'Odd', 'Even', 'Odd', 'Even', 'Odd']
>>> # Corresponding to [0, 1, 2, 3, 4, 5, 6, 7, 9 ]
```

# With Dictionaries

Example: Take two list of values `list1`, and `list2`, and build a dictionnarie with the first list as keys, and the second list as values
With loop:
```python
d = {}
for i in range(len(list1)):
    d[list1[i]] = list2[i]
print(d)
```
with a list comprehension:
```python
{ keys[i] : values[i] for i in range(len(keys)) }
```


