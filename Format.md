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
Output: ` `` `` `` `` `` ``test`
