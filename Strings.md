A string is a list of character.

# General

We can write strings with 3 methods:

* between quotes, like `'"This is a string'`
* between double-quotes, like `'This is a string'`
* between triple-quotes (for block strings), like `"""this a string"""`

# Assigment

```python
a = "My first string"
b = 'My second string'
```

# First manipulations

```python
>>> a = 'spam'
>>> len(a)
4
>>> a[0]
's'
>>> a[3]
'm'
>>> a[-1]  # The last item from the end
'm'
>>> a[-2]  # The second-to-last item from the end
'a'
>>> a[1:3]
'pa'
>>> a[1:]
'pam'
a[:-1]
'spa'
```

# Operations

Strings support concatenation
```python
>>> a = 'spam'
>>> a + ' mail'
'spam mail'
```

but strings are *IMMUTABLE*: we cannot update them.

```python
>>> a = 'spam'
>>> a[0] = 'S'
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: 'str' object does not support item assignment
```