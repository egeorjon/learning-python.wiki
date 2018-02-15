
# stdin, stdout, stderr

# Logging

## Introduction

Logging is a means of tracking events that happen when some software runs. Logging provides a set of convenience functions for simple logging usage.

Function | Used for
---- | ----
logging.info(), or logging.debug() |Report events that occur during normal operation of a program (e.g. for status monitoring or fault investigation)
logging.warning() | Issue a warning regarding a particular runtime event
logging.error() or logging.critical() | Report suppression of an error without raising an exception (e.g. error handler in a long-running server process)


The logging functions are named after the level or severity of the events they are used to track. The standard levels and their applicability are described below (in increasing order of severity):

Level | When it’s used
---- | ----
DEBUG | Detailed information, typically of interest only when diagnosing problems. 
INFO | Confirmation that things are working as expected. 
WARNING | An indication that something unexpected happened, or indicative of some problem in the near future (e.g. ‘disk space low’). The software is still working as expected. 
ERROR | Due to a more serious problem, the software has not been able to perform some function. 
CRITICAL |A serious error, indicating that the program itself may be unable to continue running. 

The default level is `WARNING`, which means that only events of this level and above will be tracked, unless the logging package is configured to do otherwise.

## Logging to the screen

```python
import logging
logging.warning('Watch out!')  # will print a message to the console
logging.info('I told you so')  # will not print anything
```
wil give
```
WARNING:root:Watch out!
```

The `INFO` message doesn’t appear because the default level is `WARNING`.

## Logging to a file

```python
import logging
logging.basicConfig(filename='example.log',level=logging.DEBUG)
logging.debug('This message should go to the log file')
logging.info('So should this')
logging.warning('And this, too')
```

All outputs will be done in the file `example.log`. The content of the file will be:
```
DEBUG:root:This message should go to the log file
INFO:root:So should this
WARNING:root:And this, too
```

## Logging configuration

Logging.basicConfig function get the following arguments:

Argument | Purpose
---- | ----
level | the minimum logging level
format | the format of logging entries
filename | the name of the file where logging entries will be writtent
filemode | weither we delete old log file entries ('w'), weither we just add new logging entries in the existing file ('a')

The format argument use some keywords
* `%name%`
* `%levelname%`
* `%asctime%`
* `%message`
* ``

```python
logging.basicConfig(
   level=logging.DEBUG,    
   format='%(asctime)s:%(levelname)s:%(name)s:%(message)s',
   filename="out.log",
   filemode='a'
)
```

## Changing the logging level from the command line



## Changing the format

```python
import logging
logging.basicConfig(format='%(levelname)s:%(message)s', level=logging.DEBUG)
logging.debug('This message should appear on the console')
```

The output is
```
DEBUG:This message should appear on the console
```
If we want to include the date/time:
```python
import logging
logging.basicConfig(format='%(asctime)s %(message)s')
logging.warning('is when this event was logged.')
```
The output is
```
2010-12-12 11:41:42,612 is when this event was logged.
```

We can also define the date/time format:
```python
import logging
logging.basicConfig(format='%(asctime)s %(message)s', datefmt='%m/%d/%Y %I:%M:%S %p')
logging.warning('is when this event was logged.')
```

The output is
```
12/12/2010 11:46:36 AM is when this event was logged.
```


# Command lines parameters

Python allows to run programs from the command line.
We can specify options to these programs by adding **arguments**, of **flags**.

Python provides differents ways to manage these arguments, and the short or long flags.

## Use sys.argv

`sys.argv` is a list containing all arguments, and flags of the command line.

```python
import sys

for arg in sys.argv:
    print arg
```

```shell
$ python script.py abc def --help
script.py
abc
def
--help
```

Comments

* the first element of `argv` is the script itself,
* the other elements are the arguments, and flags.


## getopts

The previous method is useful to collect arguments, but we still need to analyze them.

```python

def usage():
	# print usage


try:
	opts, args = getopt.getopt(argv[1:], "hg:d", ["help", "grammar="])
except getopt.GetoptError:
	usage()
	sys.exit(2)
```

Comments:

* getopt syntax: `getopt(<args>, <short flags>, <long flags>)`
* Short flags:
	* <letter>  for a flag (`h` for -h, `d` for -d)
	* <letter:> for an argument (`g:` for g=)
* Long flags: a list
	* `help` means --help
	* `grammar=` means --grammar=

```python
def main(argv):
    grammar = "kant.xml"
    try:
        opts, args = getopt.getopt(argv, "hg:d", ["help", "grammar="])
    except getopt.GetoptError:
        usage()
        sys.exit(2)
    for opt, arg in opts:
        if opt in ("-h", "--help"):
            usage()
            sys.exit()
        elif opt == '-d':
            global _debug
            _debug = 1
        elif opt in ("-g", "--grammar"):
            grammar = arg
```

## References

* [Python documentation - 3.6 - How to Logging](https://docs.python.org/3.6/howto/logging.html)
* [Logging Cookbook](https://docs.python.org/3.6/howto/logging-cookbook.html#logging-cookbook)