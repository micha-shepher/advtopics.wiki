## Positional arguments to a function
```python
def func(a: int, b: str)
    print(a, b)
```
## Keyword arguments to a function
```python
def func(a: int = 0, b: str = '')
    print(a, b)

>>> func(b = 'hello', a = 3)
3, hello
>>> func()
0,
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

## Variable positional arguments
## Variable keyword argument