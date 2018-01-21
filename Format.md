Extract from [PyFormat Using % and .format() for great good!](https://pyformat.info/)

# Basic formatting

`'{} {}'.format('one', 'two')`
`'{} {}'.format(1, 2)`

Output: `one two`, `1 2`

Positional index:

`'{1} {0}'.format('one', 'two')`

Output: `two one`

# Value conversion

```python
class Data(object):

    def __str__(self):
        return 'str'

    def __repr__(self):
        return 'repr'
```

`'{0!s} {0!r}'.format(Data())`
Output: `str repr`

Optionaly, `r` can be replaced by `a` for ascii display.

# Padding, and aligning strings

## Align right

`'{:>10}'.format('test')`

Output:`      test`


## Align left


`'{:10}'.format('test')`
`'{:<10}'.format('test')`

Output:`test      `

## Character for padding

`'{:_>10}'.format('test')`

Output: `______test`

## Center

`'{:^10}'.format('test')`

Output: `   test   `

# Numbers

Syntax | result
----|----
`'{:d}'.format(42)` | `42`
`'{:f}'.format(3.141592653589793)` | `3.141593`
`'{:4d}'.format(42)` | `  42`
`'{:06.2f}'.format(3.141592653589793)` | `003.14`
`'{:04d}'.format(42)` | `0042`
`'{:+d}'.format(42)` | `+42`
`'{: d}'.format((- 23))` | `-23`
`'{: d}'.format(42)` | ` 42`
`'{:=+5d}'.format(23)` | `+  23`
