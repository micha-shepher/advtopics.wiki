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

LapTop = namedtuple('laptop', 'make', 'price', 'weight')

my_imac = LapTop('Apple', '1000', '1.1')

print(f"my laptop is made by {my_imac.make}")

>>> my_imac._asdict()["make"] == my_imac.make
True
```

## Exercise:
1. make a Coffee container with the fields "name", "strength", "brewingmethod"
   - using a dataclass
   - using a simple class
   - using a named tuple
2. what are the differences between these approaches?

## Counter
Counter is a dict that can count value occurances.

### Exercise:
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