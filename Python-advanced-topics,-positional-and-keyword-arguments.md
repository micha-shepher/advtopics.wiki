## Positional arguments to a function
Positional arguments are identified by their position is the arg list.

```python
def func(a: int, b: str)
    print(a, b)
```
## Keyword arguments to a function
Keyword arguments are identified by their name, not their position. Many programmers prefer using only keyword arguments, as they are much more readable and less error-prone.
```python
def func(a: int = 0, b: str = '')
    print(a, b)

>>> func(b = 'hello', a = 3)
# told you! order does not matter.
3, hello
>>> func()
0,
# got an answer, because func used the default values, 0 and ''
```
## Mixed arguments in a function
When using both positional and keyword, place the positional arguments first.
```python
def mixed(a: int, b: byte, c: Rectangle, k1: Table=None)
    pass

def generaldef( *args, **kwargs )
    print (f"received {len(args)} positional arguments and {len(kwargs)} keyword arguments")
>>> generaldef(1, 2, 3, k1='Micha', k2=None)
received 3 positional arguments and 2 keyword arguments
>>> generaldef(k1='Micha', 3)
  File "<input>", line 1
SyntaxError: positional argument follows keyword argument
```

## Variable arguments
Often we do not know in advance how many positional arguments and keyword arguments to expect. This mainly happens in super classes. Why? As we descend down the inheritance ladder, we will usually get more specific arguments. For example
```python
class Pizza:
    def ingredients(self, crust=None, toppings=None, sauce=None, cheese=None, **kwargs)
        """ set the ingredients of the pizza

class Devil(Pizza):
    def ingredients(self, **kwargs):
        if 'chili' in kwargs:
             print('warning: don't give this to any baby')

class Pepperoni(Devil):
    def ingredients(self, **kwargs):
        if 'salami' in kwargs:
            print('this is extra lekker!')
```
Thus, the writer of the base class has no way of guessing the subclasses arguments. Usually, you would see this signature in the method:
```python
def method(self, *args, **kwargs):
    # do stuff with arguments
```
