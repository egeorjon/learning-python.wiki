# Summary

Object | Ordered | Mutable 
----|----|----
Lists | Yes | Yes 
Tuples |Yes | No
Sets | | 
Dictionnaries | | 

# Common operations and functions


Operation | Result
----|----
`x in s` | `True` if an item of s is equal to x, else `False`
`x not in s` | `False` if an item of s is equal to x, else `True`
`s + t` | the concatenation of `s` and `t`
`s * n` or `n * s` | equivalent to adding s to itself n times
`s[i]` | ith item of `s`, origin 0
`s[i:j]` | slice of `s` from `I` to `j` 
`s[i:j:k]` | slice of `s` from `i` to `j` with step `k` 
`len(s)` | length of `s` 
`min(s)` | smallest item of `s` 
`max(s)` | largest item of `s`
`s.index(x[, i[, j]])` | index of the first occurrence of `x` in `s` (at or after index `I` and before index `j`)
`s.count(x)` | total number of occurrences of `x` in `s` 


# Lists

A list is an ordered set of values, where each value is identified by an **index**. The values that make up a list are called its **elements**.

```python
[10, 20, 30, 40]
["spam", "bungee", "swallow"]
["hello", 2.0, 5, [10, 20]]
```

## Create a list

```python
>>> # empty list
>>> empty = []
>>> 
>>> # list of integers
>>> numbers = [1, 2, 3]
>>>
>>> # list with mixed datatypes
>>> mixed_list = [1, "Hello", 3.4]
>>>
>>> print mixed_list, numbers, empty
[1, "Hello", 3.4] [1, 2, 3] []
```

## Access to the elements of a list

```python
>>> numbers = [10, 20, 30, 40]
>>> numbers[0]
10 (1)
>>> numbers[1:3]
[20,30] (2)
>>> numbers[:3]
[10, 20, 30] (3)
>>> numbers[2:]
[30, 40]
```

1. The index starts at 0
1. numbers[1:3] means: get elements from the index 1 to the index 2 (until index 3 excluded)
1. [:3] is equivalent to [0:3]
1. [2:] is equivalent to [2:<end of the list>]

If an index has a negative value, it counts backward from the end of the list:
```python
>>> numbers = [10, 20, 30, 40]
>>> numbers[-1]
30
>>> numbers[-2]
25
```

## List length

```python
>>> numbers = [10, 20, 30, 40]
>>> len(numbers)
4
```

## List membership

```python
>>> horsemen = ['war', 'famine', 'pestilence', 'death']
>>> 'pestilence' in horsemen
True
>>> 'debauchery' in horsemen
False
```

## Operations on list

The + operator concatenates lists:

```python
>>> numbers = [1, 2, 3]
>>> others = [4, 5, 6]
>>> numbers + others
[1, 2, 3,4, 5, 6]
```

Similarly, the * operator repeats a list a given number of times:

```python
>>> numbers = [1, 2, 3]
>>> numbers * 3
[1, 2, 3,1, 2, 3,1, 2, 3]
```

## Functions


# Tuples

Tuple is an ordered sequence of items, same as list.The only difference is that tuples are immutable. Tuples once created cannot be modified.

Syntactically, a tuple is a comma-separated sequence of values:
```python
# Sequence
1, 'string', 0.5, 3, 'a', 'b', 'c'
# Optionnaly we can use parenthesis
(1, 'string', 0.5, 3, 'a', 'b', 'c')
```
## Create a tuple

```python
>>> # Sequence
>>> my_tuple = 1, 'string', 0.5, 3, 'a', 'b', 'c'
>>> my_tuple
>>> (1, 'string', 0.5, 3, 'a', 'b', 'c')
>>>
>>> # Optionnaly we can use parenthesis
>>> my_tuple = (1, 'string', 0.5, 3, 'a', 'b', 'c')
>>>
>>> # Create a tuple with a single element (1)
>>> my_tuple = (3,)
```

Comments
1. The comma is mandatory for creating the tuple. If we do `my_tuple=(3)`, the type of `my_tuple` will be `int`.

## Access to the elements of a tuple

Syntax is the same than for the list.

```python
>>> my_tuple = (1, 'string', 0.5, 3, 'a', 'b', 'c')
>>>
>>> my_tuple[0]
1
>>> my_tuple[1:3]
('string', 0.5)
>>> 
>>> my_tuple[-1]
'c'
```

The tuples are immutable objects:
```python
>>> my_tuple = (1, 'string', 0.5, 3, 'a', 'b', 'c')
>>> my_tuple[0] = 'z'
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: 'tuple' object does not support item assignment
```

## Tuple assignment


## Tuple length

## Tuple membership

```python
>>> my_tuple.index("string")
1
```

## Operations on tuples

The operations may help to modify a tuple. In the following example, we are replacing the first element:

```python
>>> my_tuple = (1, 'string', 0.5, 3, 'a', 'b', 'c')
>>> my_tuple = ('z',) + my_tuple[1:]
>>> my_tuple
('z', 'string', 0.5, 3, 'a', 'b', 'c')


## Functions



# Sets

## Create a set

## Access to the elements of a set

## Set length

## Set membership

## Operations on set

## Functions


# Dictionnaries


## Create a dictionnary

## Access to the elements of a dictionnary

## Dictionnarylength

## Dictionnary membership

## Operations on dictionnary

## Functions
