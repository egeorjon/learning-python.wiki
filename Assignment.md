

Operation | Interpretation
----|----
`x = 'Spam'` | Basic form
`x, y = 'Spam', 'Ham'` | Tuple assignment
`[spam, ham] = ['yum', 'YUM']` | List assignment
`a, b, c, d = 'spam'` | Sequence assignment, generalized
`a, *b = 'spam'` | Extended sequence unpacking (Python 3.X)
`x = y = 'spam'` | Multiple-target assignment
`x += 42` | Augmented assignment (equivalent to spams = spams + 42)

Basic form
```python
>>> x = 'Spam'
>>> x
'Spam'
```

Tuple assignment
```python
>>> x, y = 'Spam', 'Ham'
>>> x
'Spam'
>>> y
'Ham'
```

List assignment
```python
>>> [spam, ham] = ['yum', 'YUM']
>>> spam
'yum'
>>> ham
'YUM'
```

Sequence assignment
```python
>>> a, b, c, d = 'spam'
>>> a
's'
>>> b
'p'
>>> c
'a'
>>> d
'm'
```

Extended sequence unpacking (Python 3.X)
```python
>>> a, *b = 'spam'
>>> a
's'
>>> b
'pam'
```

Multiple-target assignment
```python
>>> x = y = 'spam'
>>> x
'spam'
>>> y
'spam'
```
The names `x` and `y` are both assigned references to the same string object

