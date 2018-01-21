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

Operation | Syntax | Result
---|---|---
Align right | `'{:>10}'.format('test')` | `. . . . . . test`
Align left | `'{:10}'.format('test')` | `test . . . . . .`
Align left | `'{:<10}'.format('test')` |`test . . . . . .`
Character for padding | `'{:_>10}'.format('test')` | `______test`
Center | `'{:^10}'.format('test')` | `. . . . test . . .`
Truncate | `'{:.5}'.format('xylophone')` | xylop
Truncate + padding | `'{:10.5}'.format('xylophone')` | `xylop . . . . `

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

# Named placeholders

with 
```python
data = {'first': 'Hodor', 'last': 'Hodor!'}
person = {'first': 'Jean-Luc', 'last': 'Picard'}
values = [4, 8, 15, 16, 23, 42]
```

Syntax | result
----|----
`'{first} {last}'.format(first='Hodor', last='Hodor!')` | `Hodor Hodor!`
`'{first} {last}'.format(**data)` | `Hodor Hodor!`
`'{p[first]} {p[last]}'.format(p=person)` | `Jean-Luc Picard`
`'{v[4]} {v[5]}'.format(v=values)` | `23 42`

# Datetime

Syntax | result
----|----
`'{:%Y-%m-%d %H:%M}'.format(datetime(2001, 2, 3, 4, 5))` | `2001-02-03 04:05`
`` | ``

# Parametrized formats

Syntax | result
----|----
`'{:{align}{width}}'.format('test', align='^', width='10')` | `. . . . test . . .`
`'{:.{prec}} = {:.{prec}f}'.format('Gibberish', 2.7182, prec=3)` | `Gib = 2.718`
`'{:{width}.{prec}f}'.format(2.7182, width=5, prec=2)` | ` 2.72`
`` | ``
`` | ``