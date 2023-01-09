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
print(f"my friend josh facebook account is {josh.facebook})
```

## Named Tuple

Example:
```python
from collections import namedtuple

laptop = namedtuple('LapTop', 'make', 'price', 'weight')

my_imac = LapTop('Apple', '1000', '1.1')

print(f"my laptop is made by {my_mac.make}")
```

## Exercise:
1. make a Coffee container with the fields "name", "strength", "brewingmethod"
   - using a dataclass
   - using a simple class
   - using a named tuple
2. what are the differences between these approaches?