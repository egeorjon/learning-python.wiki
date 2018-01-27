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
```



