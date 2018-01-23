# Summary
Object | Ordered | Mutable 
----|----|----
Lists | Yes | Yes 
Tuples | | 
Sets | | 
Dictionnaries | | 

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

# Sets

# Summary