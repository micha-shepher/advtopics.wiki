# Containers

Containers are objects that store data. The most common container is a list. A class is a container too. Suppose, you only want a container which you can refer to attributes easily? for example, obj.name, obj.value, etc. Using a dict requires a sloppy syntax: obj["name"].

Well? There are a few options.

## dataclass.

Example:

```python
from dataclasses import dataclass

@dataclass
class Friend:
    name:  str
    tel:  str
    facebook:  str

myfriend josh = Friend("Joshua Gold", "06-111-22223", "josh@facebook.com")
print(f"my friend josh facebook account is {josh.facebook}")
```

## Named Tuple

Example:
```python
from collections import namedtuple

LapTop = namedtuple('laptop', 'make', 'price', 'weight')

my_imac = LapTop('Apple', '1000', '1.1')

print(f"my laptop is made by {my_imac.make}")

>>> my_imac._asdict()["make"] == my_imac.make
True
```

## Exercise special containers:
1. make a Coffee container with the fields "name", "strength", "brewingmethod"
   - using a dataclass
   - using a simple class
   - using a named tuple
2. what are the differences between these approaches?

## Counter
Counter is a dict that can count value occurances.

### Exercise counter:
Evaluate what the following sniplet does:
```python
from collections import Counter

str = "Now is the time for all good men to come to the aid of their country."

c = Counter(str)

print(f"The 3 most common letters are {c.most_common(3)}")
```

## DefaultDict

Consider the following sniplet:
```python
d = {}
l = 'M is a very fine student'
for word in l.split():
    if not word in d:
         d[word] = 0
    else:
         d[word] += 1
```

What is the problem? We need to check whether the key is already in the dictionary before we increment the value. This is awkward. A simpler solution is:

```python
from collections import defaultdict
d = defaultdict(int)

l = 'M is a very fine student. I am glad M is a good pupil.'

for work in l.split():
    d[word] += 1

print(f"The word 'a' appears {d['a']} times in the sentence.")
```

## Types

Types can be very helpful for readability of the code. Python is not strongly typed, so there is no variable declaration. However, sometimes it is helpful to mention the variable types to enhance the readability of the code. Also, document generators such as [Sphinx](https://www.sphinx-doc.org) rely on variable types. For example:
```python

def my_func(l: list, d: dict, book: Book) -> List[int]:
    pass

# or

def my_func(l, d, book):
    pass
```

Obviously, the style suggested lets the reader know what types are expected of the arguments and what the function return. This is especially useful when trying to debug code written by others, such as legacy code. 

Utilities such as PyCharm, mypy, check the types automatically and warn the programmer when using the wrong type. For example

```python
def verify(nominator: float, denominator: float) -> bool:
    if denominator - 0.0 < epsilon:
        return False
>>> verify(12.0, 'micha')
TypeError:
    .....
```

What happens if you call verify with string arguments? TypeError is raised. PyCharm and MyPy will warn you if you have some like this in your code.

### Exercise docstring
Explain all the elements in the following sniplet:

```python
    def render_gdp_table(self, table: List[Dict]) -> str:
        """
        render the json table as an HTML table
        :param table: json list of dicts with keys 'Country Code', 'Country Name', 'Value', 'Year'
        :return: html table containing the gdp data
        """
```
1. What does the directive :param: mean?
2. What does the directive :return: mean?
3. What does List[Dict] mean?

# Decorators

Decorators are syntax-candy for function wrappers.
The purpose of decorators is to minimize boilerplate code and make it more readable and easy to use.

## Example decorator

Assume that we want to check the type of the first argument in a function, and log if it is not correct.

```python
def typical_def(arg1: List[float] = None, **kwargs) -> bool:
    """
    example of boilerplate arg checking
    :param arg1: First argument is a list of floats
    :result: True if arg1 complies with the type rules
    """
    if not isinstance(arg1, list):
         logger.error('arg1 is not a list')
         raise TypeError('arg1 is not a list')
    for item in arg1:
         if not isinstance(item, float):
              logger.error(f'item {item} is not a float')
              raise TypeError(f'item {item} is not a float')
    # OK, argument is fine
    do_something(arg1)
    return True
```

As you see, 90% of the code in the sniplet is boilerplate. If we need this check in other functions, we need to call this boilerplate code or include it as is, which is messy. Using a decorator can solve this elegantly:

```python
@check_validity_arg1
def nice_def(arg1: List[float], **kwargs) -> bool:
    """
    example of boilerplate arg checking
    :param arg1: First argument is a list of floats
    :result: True if arg1 complies with the type rules
    """
    do_something(arg1)
    return True
```

What did we do? we moved the boilerplate code to the decorator, and we can use this decorator for each function that expects a list of floats as first argument. How do we implement this decorator? A decorator is a wrapper function, that does the following:
1. accepts the decorated function as an argument
2. runs the boilerplate code
3. calls the function
4. returns the wrapper function.

Now we can use the decorator in any function we choose.
```python

def check_arg1(func: callable) -> callable
    """
    the decorator calling function
    :param func: The decorated function, given as an argument
    :return: the wrapper function, to be used as decorator
    """
    def arg_checker(arg1: List[float], **kwargs):
        # first, call the boilerplate junk to test validity of arg1
        # ....wrapper function begins here....
        if not isinstance(arg1, list):
             logger.error('arg1 is not a list')
             raise TypeError('arg1 is not a list')
        for item in arg1:
             if not isinstance(item, float):
                  logger.error(f'item {item} is not a float')
                  raise TypeError(f'item {item} is not a float')
        
        # now call the decorated function and return its value
        return func(arg1, **kwargs)
        # .... wrapper function ends here ....

    # now, return the wrapper to be used as a wrapper function in the decorator.
    return arg1_checker
```

## Exercise decorators

1. Write a wrapper, that logs the names, types and values of each positional argument and each keyword argument
2. Test your wrapper using at least 3 different functions with three different signatures.

   