<img src="https://www.python.org/static/img/python-logo-large.png" width="32"
/> [Python](https://docs.python.org/3/index.html)
===========

_A quick reference for Python 3 essentials_


## [💬 Expressions](https://docs.python.org/3/reference/expressions.html)
| [OPERATOR PRECEDENCE](https://docs.python.org/3/reference/expressions.html#operator-summary) |   |
|----------------------------------------------------------------------------------------------|---|
| `(...)` `[...]` `{...}` | bracketed expression / comprehension
| `x[]` `x[:]` `f(...)` `obj.x` | subscript / slice / call / attribute
| [`await`](https://docs.python.org/3/library/asyncio.html) | v3.5+
| `**` | exponential
| `+x` `-x` `~x` | positive / negative / bitwise not 
| `*` `@` `/` `//` `%` | division / multiplication
| `+` `-` | addition / subtraction
| `<<` `>>` | shift
| `&` | bitwise and
| `^` | bitwise xor
| `\|` | bitwise or
| `in` `not in` `is` `is not` `<` `<=` `>` `>=` `!=` `==` | [membership](https://docs.python.org/3/reference/expressions.html#membership-test-operations) / [identity](https://docs.python.org/3/reference/expressions.html#is-not) / [comparison](https://docs.python.org/3/reference/expressions.html#comparisons)
| `not` | boolean not
| `and` | boolean and
| `or`  | boolean or
| `... if ... else ...` | [ternary conditional expression](https://docs.python.org/3/reference/expressions.html#conditional-expressions)
| `lambda [args]: <expression>` | [anonymous function](https://docs.python.org/3/tutorial/controlflow.html#lambda-expressions)
| `yield [expression]`
| [`:=`](https://peps.python.org/pep-0572/) | assignment expression (walrus operator) v3.8+


## 📖 [Docstrings](https://peps.python.org/pep-0257/)
```python
"""Docstrings: first statement inside function|class|module|package.

Anything public facing should have docstrings.
They are used by `pydoc` and can be accessed via `.__doc__`.
Indent the entire docstring the same as the quotes on the first line.
Docstring tools lstrip a minimum of second+ non-blank indentation from
second+ lines.           Wrap docstrings / comments at 72 characters --|
                                                 Google says wrap them at 80 --|
"""
"""String literals just after docstrings are 'additional docstrings'."""


var = val  """attribute docstring"""


class Object:
  var = val  """attribute docstring"""

  def __init__(self):
    self.var = val  """attribute docstring"""

  def method(self):
    """Do X and return a list."""
    ...


r"""C:\path\to\location"""

```


## [🛠️ Built-in Functions](https://docs.python.org/3/library/functions.html)
```python
abs(number)          # absolute value
all(iteratble)       # True if all truthy elements or empty
any(iterator)        # True if any truthy element; False if empty
ascii(object)        # printable representation; non-ascii characters escaped
bin(integer)         # binary string; `format(integer, 'b')` for no prefix
bool(object)         # True unless __bool__() is False or __len__() is zero; no arg is False
                     # Falsies: None, False, 0, '', (), [], { }, set(), range(0)
...
divmod(a, b)         # returns `(a//b, a%b)` for int; `math.floor(a/b)` or 1 less for float
enumerate(iterable[, start=0])  # returns iterable enumerate object, which itself
                                # returns tuples w/ count (from `start`) & value (from beginning) each iteration
...
open(path, mode='r', buffering=-1, encoding=None, errors=None, newline=None, closefd=True, opener=None)
        # 'b' - returns a binary `bytes` object
        # 't' - returns a text `str` object (default)
        # 'r' - for read (default)
        # 'w' - for write
        # 'a' - for write; append if file exists
        # '+' - for read & write
        # 'x' - for exclusive creation; fail if file exists; 3.3+
        # with open('data.bin', 'rb') as f: ...
ord(character)  # returns ascii byte value / unicode codepoint
...
range([start=0,] stop[, step=1])  # returns immutable sequence up to `stop` (exclusive); negative `start` unsupported
...
sorted(iterable, key=None, reverse=False)  # returns new sorted list; stable; `key` is single arg function to extract comparison key
staticmethod(function)    # `@staticmethod` decorator function: `method = staticmethod(function)`; no `self` or `cls` arg
str(object[, encoding='utf-8', errors='strict'])  # returns string version of `object`
sum(iterable[, start=0])  # returns sum of `start` + items in `iterable` from left to right; `start` as keyword arg in 3.8+
super()                   # delegates method calls / attribute lookups to parent or sibling class
tuple(iterable=())        # returns immutable sequence tuple
...
```


---


# [Standard Library](https://docs.python.org/3/library/index.html)

## [🔢 Math](https://docs.python.org/3/library/math.html)
```python
import math

math.pi

math.ceil(n)
math.floor(n)
math.log2(n)
math.pow(n, p)
math.sqrt(n)
```

## [📚 Collections](https://docs.python.org/3/library/collections.html)

### [Deque](https://docs.python.org/3/library/collections.html#deque-objects)
```python
import collections
deque = collections.deque()

deque.append(x)      # O(1)
deque.appendleft(x)  # O(1)
deque.clear()
deque.copy()         # 3.5+
deque.count(x)       # 3.2+
deque.extend(iterable)
deque.extendleft(iterable)
deque.index(x[, start[, stop]])  # 3.5+
deque[index]        # O(1) at ends; O(n) worst case
deque.insert(i, x)  # O(1) at ends; O(n) worst case; 3.5+
len(deque)
deque.maxlen        # read-only; 3.1+
deque.pop()         # O(1)
deque.popleft()     # O(1)
deque.remove(value)
deque.reverse()     # 3.2+
deque.rotate(n=1)
```


## [🛒 Data Structures](https://docs.python.org/3/tutorial/datastructures.html)

### Dict
* [`dict`](https://docs.python.org/3/builtins/stdtypes.html#mapping-types-dict-frozendict) (built-in)
  - Optimal mapping
  - Optimal updates
  - Optimal space efficiency
  - Remembers insertion order: [PyPy 2.5](https://doc.pypy.org/en/latest/release-2.5.0.html#highlights) & [CPython 3.6](https://docs.python.org/3.6/whatsnew/changelog.html#id135); all implementations 3.7+
* [`collections.OrderedDict`](https://docs.python.org/3/library/collections.html#ordereddict-objects)
  - Optimal insertion-order tracking
  - Optimal (frequent) reordering
  - Equality operation includes checking order
```py
dict(**kwargs)            # dict(a=1, b=2)
dict(mapping, **kwargs)   # dict({ 'a': 1, 'b': 2 }, c=3)
dict(iterable, **kwargs)  # dict([('a',1), ('b',2)], c=3); dict(zip(['a','b'], [1,2]), c=3)
{ 'a': 1, 'b': 2 }
{ n: n**2 for n in range(5) }

list(d)  # returns list of keys
len(d)   # O(1)
d[key]   # `collections.Counter` returns `0` for missing items instead of raising `KeyError`; O(1) average; O(n) worst
d[key] = value  # O(1) average; O(n) worst
del d[key]      # O(1) average; O(n) worst
key in d        # O(1) average; O(n) worst
key not in d    # O(1) average; O(n) worst
iter(d)         # returns iterator over keys; same as `iter(d.keys())`
dict.clear()    # removes all items
dict.copy()     # O(n)
dict.fromkeys(iterable, value=None, /)  # class method
dict.get(key, default=None, /)          # O(1) average; O(n) worst
dict.items()    # returns new view of (key, value) pairs
dict.keys()     # returns new view of keys
collections.OrderedDict().move_to_end(key, last=True)  # `d[k] = d.pop(k)`; `last=False` to first; raises `KeyError`
dict.pop(key[, default])  # O(1) average; O(n) worst
dict.popitem()            # LIFO order in 3.7+
collections.OrderedDict().popitem(last=True)  # LIFO; `last=False` is FIFO
dict.reversed(d)  # returns reversed iterator over keys; same as `reversed(d.keys())`; 3.8+
dict.setdefault(key, default=None, /)
dict.update(key_value_pairs)  # O(len(key_value_pairs))
dict.values()     # returns new view of values
d | other         # 3.9+
d |= other        # O(len(other)); 3.9+
```


### [Heap / Priority Queue](https://docs.python.org/3/library/heapq.html)
```python
from heapq import *

heapify(list)  # Transform list in-place, into zero-based "min heap"; O(n) time
heappop(heap)  # Pop & return smallest value; raises `IndexError` if empty
heappush(heap, item)     # example: `heappush(heap, (1, 'some data'))`
heappushpop(heap, item)  # Push item, then pop smallest; more efficient than `heappush(); heappop()`
heapreplace(heap, item)  # Pop smallest, then push item; raises `IndexError` if empty
merge(*iterables, key=None, reverse=False)  # returns iterator over presorted, ascending inputs as single sorted output; kwargs 3.5+
# Next two functions best for 1 < n < large; If n==1 use `max()` or `min()`; If n is large use `sorted()`...
nlargest(n, iterable, key=None)   # returns n largest elements list; like `sorted(iterable, key=None, reverse=True)[:n]`
nsmallest(n, iterable, key=None)  # returns n smallest elements list; like `sorted(iterable, key=None)[:n]`

### Time: O(n log n); Space: O(n)
def heapsort(iterable):
    heap = []
    for item in iterable: heappush(heap, item)
    return [heappop(heap) for _ in range(len(heap))]

### Time: O(n log n); Space: O(1)
def heapsort(sequence):
    heap = []
    for _ in range(len(sequence)):
        item = sequence.pop()
        heappush(heap, item)
    for _ in range(len(heap)):
        sequence.append(heappop(heap))
    return sequence
```

### [List](https://docs.python.org/3/library/stdtypes.html#list)
* [_Methods_](https://docs.python.org/3/tutorial/datastructures.html#more-on-lists)
  ```python
  list(iterable=())  # []
  list('abc')        # ['a', 'b', 'c']
  [x for x in iterable]
  
  len(list)
  list.append(obj)    # add obj to end; like `a[len(a):] = [x]`
  list.clear()
  list.copy()         # returns shallow copy; like `a[:]`
  list.count(value)   # returns count of `value` in list
  list.extend(iterable)  # appends each item from `iterable`; like `a[len(a):] = iterable`
  list.insert(i, x)      # insert before element `i`; `list.insert(0, x)` is front
  list.index(value[, start[, end]])  # returns index of `value`; raises `ValueError` if no such item
  list.pop(index=-1)  # removes and returns item; raises IndexError if out of range or list is empty
  list.remove(value)
  list.reverse()      # reverse elements in place; O(n) worst
  list.sort(*, key=None, reverse=False)  # sort list in-place; use `sorted()` function for new list; O(n log n) worst
  ```
* [_Comprehensions_](https://docs.python.org/3/tutorial/datastructures.html#list-comprehensions)

### [Memory View](https://docs.python.org/3/library/stdtypes.html#memory-views)
```py
view = memoryview(obj)  # returns view over buffer protocol objects: bytes, bytearray, array.array (without copying)
```

### [Set](https://docs.python.org/3/library/stdtypes.html#set)
```py
set([interable])
frozenset([iterable])
s = { 'one', 'two' }
s = { ch for ch in 'abc' }

len(s)
x [not] in s

set.isdisjoint(other)  # True if no common elements; when intersection is empty set

set.issubset(other)    # True if every element is in other
set <= other           #
set < other            # True if proper subset; `set <= other and set != other`

set.issuperset(other)  # True if every element in other is set
set >= other           #
set > other            # True if proper superset; `set >= other and set != other`

set.union(*others)     # Returns new set with all elements from set and others
set | other | ...      #

set.intersection(*others)  # Returns new set with only common elements
set & other & ...          #

set.difference(*others)    # Returns new set with elements not in others
set - other - ...          #

set.symmetric_difference(other)  # Returns new set with elements found in either set, but not both
set ^ other                      #

set.copy()                 # Returns shallow copy

### Mutation Operations ###
set.update(*others)  # Adds elements from others
set |= other | ...   #
set.intersection_update(*others)  # Keeps elements found in it and others
set &= other & ...                #
set.difference_update(*others)  # Removes elements found in others
set -= other | ...              #
set.symmetric_difference_update(other, /)  # Keeps elements found in either set, but not both
set ^= other                               #
set.add(element)      # Add element to set
set.remove(element)   # Remove element from set; Raises KeyError if element isn't in set
set.discard(element)  # Remove element from set if present
set.pop()    # Remove and return arbitrary element from set; Raises KeyError if set is empty
set.clear()  # Remove all elements from set
```

### [Str](https://docs.python.org/3/library/stdtypes.html#text-sequence-type-str)
* [_Methods_](https://docs.python.org/3/library/stdtypes.html#string-methods)
  ```python
  str.capitalize()                # return capitalized copy of string
  str.casefold()                  # 3.3+
  str.center(width[, fillchar])
  str.count(sub[, start[, end]])
  str.encode(encoding='utf-8', errors='strict')  # keyword args in 3.1+
  str.endswith(suffix[, start[, end]])
  str.expandtabs(tabsize=8)
  str.find(sub[, start[, end]])   # return -1 if substring not found
  str.format(*args, **kwargs)
  str.format_map(mapping, /)      # 3.2+
  str.index(sub[, start[, end]])  # raise ValueError if substring not found
  str.isalnum()
  str.isalpha()
  str.isascii()  # 3.7+
  str.isdecimal()
  str.isdigit()
  str.isidentifier()
  str.islower()                    # return true if all caseable characters are lowercase & there's at least one
  str.isnumeric()
  str.isprintable()
  str.isspace()
  str.istitle()
  str.isupper()                    # return true if all caseable characters are uppercase & there's at least one
  str.join(iterable)               # return concatenation of strings in iterable; 'separator'.join(it)
  str.ljust(width[, fillchar])
  str.lower()                      # return lowercased copy of string
  str.lstrip([chars])
  str.maketrans(x[, y[, z]])       # static method
  str.partition(sep)               # split into 3-tuple: (part before, separator, part after) or (string, '', '') if not found
  str.removeprefix(prefix, /)      # return `string[len(prefix):]`; 3.9+
  str.removesuffix(suffix, /)      # return `string[:-len(suffix)]`; 3.9+
  str.replace(old, new, count=-1)  # `count` as keyword arg in 3.13+
  str.rfind(sub[, start[, end]])   # return highest index substring found at
  str.rindex(sub[, start[, end]])  # like `.rfind()` but raises ValueError if sub not found
  str.rjust(width[, fillchar])     # return right justified string
  str.rpartition(sep)              # like `.partition()` but return split at last occurrence of separator
  str.rsplit(sep=None, maxsplit=-1)
  str.rstrip([chars])
  str.split(sep=None, maxsplit=-1)
  str.splitlines(keepends=False)
  str.startswith(prefix[, start[, end]])
  str.strip([chars])
  str.swapcase()
  str.title()
  str.translate(table)
  str.upper()
  str.zfill(width)
  ```

### [String](https://docs.python.org/3/library/string.html)
```python
import string

string.ascii_letters    # string of upper & lowercase ascii letters
string.ascii_lowercase  # string of lowercase ascii letters
string.ascii_uppercase  # string of lowercase ascii letters
string.digits           # string of 0 through 9
string.hexdigits        # string of 0 through 9, a through f, A through F
string.octdigits        # string of 0 through 7
string.punctuation      # string of C locale ascii punctuation: !"#$%&'()*+,-./:;<=>?@[\]^_`{|}~
string.printable        # string of all printable ascii characters
string.whitespace       # string of ascii whitespace characters: ' \t\n\r\v\f'
```


## [🏬 Data Types](https://docs.python.org/3/library/datatypes.html)

### [array](https://docs.python.org/3/library/array.html)

### [pprint](https://docs.python.org/3/library/pprint.html)
```python
import pprint

pprint.pp(...)           # pretty prints an object (`sort_dicts=False` by default); 3.8+
pprint.pprint(...)       # pretty prints an object
pprint.PrettyPrint(...)  # constructs object (same args as `pprint.pprint`)

pprint.pprint(object,
              stream=None,  # file-like object; `None` is `sys.stdout`
              indent=1,     # nested indentation
              width=80,     # max desired characters per line
              depth=None,   # number of nesting levels; `None` is unconstrained
              *,
              compact=False,             # as many items as fit in `width` per line; 3.4+
              sort_dicts=True,           # `False` is insertion order; 3.8+
              underscore_numbers=False)  # format integers with a thousands separator `_`; 3.10+
```


## [🪆 Functional Programming](https://docs.python.org/3/howto/functional.html)

* [Generator Expressions & List Comprehensions](https://docs.python.org/3/howto/functional.html#generator-expressions-and-list-comprehensions)
  ```py
  sum(i*i for i in range(10))  # argument evaluates to iterator; wrap in `()` if other args or outside of call
  ```
  - [PEP 289 – Generator Expressions](https://peps.python.org/pep-0289/)
* [Functional Programming Modules](https://docs.python.org/3/library/functional.html)
  - [`itertools`](https://docs.python.org/3/library/itertools.html)

## [⚙️ Runtime Services](https://docs.python.org/3/library/python.html)

### [sys](https://docs.python.org/3/library/sys.html)
```python
import sys

sys.argv            # `arg[0]` is script name, empty string, or '-c'
sys.byteorder       # 'big' or 'little' -endian
sys.exit([status])  # `None` = `0`; `2` for command-line syntax; Any other object/string is `1` & prints to `sys.stderr`
sys.flags           # named tuple with command-line flags
sys.getrecursionlimit()           # 1000
sys.getsizeof(object[, default])  # byte size of object; raises `TypeError` if no size & missing `default`
sys.setrecursionlimit(limit)      # upper limit is platform dependent
sys.stdin
sys.stdout
sys.stderr
sys.stdlib_module_names
```


## 🗣️ Statements
### [`try`](https://docs.python.org/3/reference/compound_stmts.html#the-try-statement)
```python
try:
  ...
[except [(type1, type2, ...) [as value]]:]  # Handles type or all/other exceptions
[else:]     # Runs if no exception's raised; requires at least one `except` clause
[finally:]  # Always runs; required if there's no `except` clause
```


## [⏲️ Performance Measurement](https://docs.python.org/3/tutorial/stdlib.html#performance-measurement)

### [timeit](https://docs.python.org/3/library/timeit.html)
```python
import timeit

min(timeit.repeat(
        stmt='pass',
        setup='pass',           # 'from __main__ import name1, name2'
        timer=<default timer>,  # `time.perf_counter()` 3.3+
        repeat=3,               # `repeat=5` 3.7+
        number=1000000,
        globals=None            # globals=globals(); 3.5+
))

# Determine average overhead...
repeat = 5
sum(timeit.repeat(               # use `sum()` instead of `min()`
        'for i in range(n): i',  # e.g. cost of range, loop & name evaluations
        'n = 5',
        repeat=repeat
)) / repeat                      # get average by dividing by `repeat` count
```


## 📋 Notes

* Python 3.11+ upgrades [Timsort](https://en.wikipedia.org/wiki/Timsort) to [Powersort](https://en.wikipedia.org/wiki/Powersort)
