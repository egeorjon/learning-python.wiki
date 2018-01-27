# Summary
Object | Ordered | Mutable 
----|----|----
Lists | Yes | Yes 
Tuples |Yes | No
Sets | No | Yes
Dictionnaries | Yes | Yes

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

Usually, we swap the values of two variables, with the following method:
```python
temp = a
a = b
b = temp
```
We need to use a temporary variable to proceed.

Python provides a quicker method:
```python
a, b = b, a
```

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
```

# Sets

Set is an **unordered** collection of **unique** items. Common uses include membership testing, removing duplicates from a sequence, and computing mathematical operations such as intersection, union, difference, and symmetric difference. 

## Create a set

```python
>>> a={1,'a',3,'z'}
>>> a
{'a', 1, 3, 'z'}
>>>
```
As we can see the values displayed are not in the same order than the values defined.

```python
>>> a=set()
>>> a
set()
>>>
```

```python
>>> a={1,'a',3, 1, 'z', 'a'}
>>> a
{'a', 1, 3, 'z'}
>>>
```
A **set** contains only unique values.


## Access to a set / Change a set

Sets are mutable. But since they are unordered, indexing have no meaning.
We cannot access or change an element of set using indexing or slicing. Set does not support it.

```python
>>> a[1]
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: 'set' object does not support indexing
>>>
```

We can add data to a set with `add()`, and `update()`. The `update()` function can get `list`, `tuple`, `set` or `string`.

```python
>>> a={1,'a'}
>>> a
{1,'a'}
>>> a.add(3)
>>> a
{1,'a', 3}
>>> a.update([1, 'z'])
>>> a
{'a', 1, 3, 'z'}
```

We can also remove elements `remove()` `discard()`.

* With `discard()` no error message is displayed, even if the element we want to remove, doesn't exist
* With `remove()` raises an error message if the element doesn't exist

```python
>>> a = {'a', 1, 3, 'z'}
>>> a
{'a', 1, 3, 'z'}
>>> a.discard(1)
>>> a
{'a', 3, 'z'}
>>> a.discard('e')
>>> a
{'a', 3, 'z'}
>>> a.remove('z')
>>> a
{'a', 3}
>>> a.remove('e')
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
KeyError: 'e'
```

Other method: `pop()`

```python
>>> a = {'a', 1, 3, 'z'}
>>> a
{ 1, 'a', 3, 'z'}
>>> value = a.pop()
>>> a
{'a', 3, 'z'}
>>> value
1
>>>
```

For deleting everything:
```python
>>> a.clear()
>>> a
set()
>>>
```

## Operations on sets

```python
>>> a = { 1, 2, 3, 4 }
>>> b = { 3, 4, 5, 6 }
```
![Two sets](https://github.com/egeorjon/learning-python/blob/master/images/sets_two.png)

Operation | Meaning | Results
----  |---- | ----
`a \| b` | Union | ![Union of 2 sets](https://github.com/egeorjon/learning-python/blob/master/images/sets_union.png)
`a.union(b)` or `b.union(a)` | Union | ![Union of 2 sets](https://github.com/egeorjon/learning-python/blob/master/images/sets_union.png)
`a.intersect(b)` or `b.intersect(a)`| Intersection | ![Intersection of 2 sets](https://github.com/egeorjon/learning-python/blob/master/images/sets_intersection.png)
`a - b` or `a.difference(b)` | Difference | ![Difference of 2 sets](https://github.com/egeorjon/learning-python/blob/master/images/sets_difference.png)
`a ^ b` or `a.symetric_difference(b)` | Symetric difference | ![Symatric difference of 2 sets](https://github.com/egeorjon/learning-python/blob/master/images/sets_symetric_diff.png)

## Other methods and functions

Method and functions | Description
--- | ---
`copy()` | Return a shallow copy of a set 
`isdisjoint()` | Return True if two sets have a null intersection 
`issubset()` | Return True if another set contains this set 
`issuperset()` | Return True if this set contains another set 
all() | Return True if all elements of the set are true (or if the set is empty). 
any() |Return True if any element of the set is true. If the set is empty, return False. 
enumerate() | Return an enumerate object. It contains the index and value of all the items of set as a pair. 
len() | Return the length (the number of items) in the set. 
max() | Return the largest item in the set. 
min() | Return the smallest item in the set. 
sorted() | Return a new sorted list from elements in the set(does not sort the set itself). 
sum() | Return the sum of all elements in the set. 


# Dictionnaries

Python dictionary is an unordered collection of items. While other compound data types have only value as an element, a dictionary has a key: value pair.

Dictionaries are optimized to retrieve values when the key is known.

## Create a dictionnary

```python
>>> a = {}
>>> a
{}
>>> type(a)
<class 'dict'>
>>> a = { 1: 'Red', 2: 'Blue', 3:'Yellow', 4: 'Green'}
>>> a
{1: 'Red', 2: 'Blue', 3: 'Yellow', 4: 'Green'}
>>> a = { 'name': 'Doe', 1:'Red', 5:[ 3, 2, 1] }
>>> a
{'name': 'Doe', 1: 'Red', 5: [3, 2, 1]}
>>>
```

## Access to the elements of a dictionnary

```python
>>> a = { 'firstname': 'John', 'lastname': 'Doe', 'age': 26 }
>>> a['firstname']
'John'
>>> a.get('age')
26
>>>
```
The `get` method returns `none` if the element doesn't exist.

## Add or update an element in a dictionary

```python
>>> a = { 'firstname': 'John', 'lastname': 'Doe', 'age': 26 }
>>> a
{'firstname': 'John', 'lastname': 'Doe', 'age': 26}
>>> a['age'] = 27
>>> a['height'] = 1.85
>>> a
{'firstname': 'John', 'lastname': 'Doe', 'age': 27, 'height': 1.85}
>>>
```

## Delete / remove elements from a dictionary

```python
>>> a = {'firstname': 'John', 'lastname': 'Doe', 'age': 27, 'height': 1.85}
>>> age = a.pop('age')
>>> a
{'firstname': 'John', 'lastname': 'Doe', 'height': 1.85}
>>> age
27
>>> element = a.popitem()
>>> a
{'firstname': 'John', 'lastname': 'Doe'}
>>> element
('height', 1.85)
>>> del a['firstname']
>>> a
{'lastname': 'Doe'}
>>> a.clear()
>>> a
{}
>>> del a
>>> a
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
NameError: name 'a' is not defined
```

## Operations and Functions

Operations or Functions | Description
----|----
`clear()` | Remove all items form the dictionary. 
`copy()` | Return a shallow copy of the dictionary. 
`fromkeys(seq[, v])` | Return a new dictionary with keys from `seq` and value equal to `v` (defaults to None). 
`get(key[,d])` | Return the value of key. If `key` does not exit, return `d` (defaults to None). 
`items()` | Return a new view of the dictionary's items (key, value). 
`keys()` | Return a new view of the dictionary's keys. 
`pop(key[,d])` | Remove the item with `key` and return its value or `d` if key is not found. If `d` is not provided and key is not found, raises KeyError. 
`popitem()` | Remove and return an arbitary item (key, value). Raises KeyError if the dictionary is empty. 
`setdefault(key[,d])` | If `key` is in the dictionary, return its value. If not, insert `key` with a value of `d` and return `d` (defaults to None). 
`update([other])` | Update the dictionary with the key/value pairs from other, overwriting existing keys. 
`values()` | Return a new view of the dictionary's values 
`all()` | Return True if all keys of the dictionary are true (or if the dictionary is empty). 
`any()` | Return True if any key of the dictionary is true. If the dictionary is empty, return False. 
`len()` | Return the length (the number of items) in the dictionary. 
`cmp()` | Compares items of two dictionaries. 
`sorted()` | Return a new sorted list of keys in the dictionary. 

