# Python objects
In modern python, everything is an object:
* basic types - Int, Float, String, Complex, Dict, List, Set, Tuple
* class types - General classes, data classes, abstract classes
* code types - functions, blocks, statements
Since everything is an object, the programmer can create on the fly objects and modify them. Including generated code. This technique is used to make class families (called meta classes) that organize and simplify the coding. Almost all popular libraries use this feature.

## Mutable Object 
Are objects whose content can be changed in runtime, such that
```python
x = dict(a=3, b=4)
x['a']
>>> 3
x
>>> {'a': 3, 'b': 4}
x['a'] = 'Blueberry'
x
>>> {'a': 'Blueberry', 'b': 4}
```

## Immutable objects
Sometimes you want to prevent changing the content of an object in runtime (think: constants, configuration items, etc.)
Objects such as tuples allow this, for example,

```python
 
a = (1, 2, 3, 5,)
a[3]
>>> 5
a[3] = 7777
Traceback (most recent call last):
  File "<input>", line 1, in <module>
TypeError: 'tuple' object does not support item assignment
```

Mutable objects:
* List - [obj1, obj2, obj3, ....]
* Dict - {key1: obj1, key2: obj2, ....]
* Set - {obj1, obj2, ....}

Immutable objects:
* Tuple - [obj1, obj2, ....]

Notice, that the objects within any object can be either mutable or immutable, for example:

```python
s = List()
s.append([1,2,])
s.append('Micha')
s.append(tuple(1, 2))
s.append(dict(a=1, b=[1,2,])
s
[[1,2,],'Micha',(1,2,),{'a':1, b:[1,2,]}]
```
As seen here, an object is a mix of a mutable and immutable sub objects, which is fine. For example, if we need to parse an English sentence, some of the elements need to be immutable and some mutable:
```python
x = parse('I love you so much')
x
>>> ((Subject, (NounPhrase, 'I'),
      (Verb, 'love')
       (NounPhrase,  'you')
       (AdverbPhrase, 'so much')))
```
### Exercise:
1. Come up with an example where tuple should be used instead of a list.
1. Where is a list of lists useful?
1. Where is a list of different objects useful? (for example ['1', 1, {3, 4}, 'elephant'])
1. Construct a dictionary using a list of keys and a list of values in a loop.
1. Remove all duplicates from a given list.
1. Test if the all values of a dict belong to the same type.

## Comprehensions.
It is possible to construct a list in the following ways:
```python
l = list()
l = [1, 2, 3, ]
l = list()
for i in range(10):
    l.append(i*i-i)
```
Using list comprehensions you can create a list as an expression:
```python
>>> [i**2 for i in range(10) if i % 2 == 0]
[0, 4, 16, 36, 64]
```

Use comprehensions for dicts:
```python
>>> keys = list('Micha')
>>> values = range(5)
>>> {k:v for k,v in zip(keys, values)}
{'M': 0, 'i': 1, 'c': 2, 'h': 3, 'a': 4}
```

Use comprehensions for sets:
```python
>>> mylist = [1, 2, 6]
>>> hislist = [2, 6, 321, 'adjective']
>>> myset = {i in mylist if i in hislist}
>>> len(myset)
2
>>> 321 in myset
False
```

### Exercise:
> Create a list of sets using nested comprehension (without for loops). For example
```python
>>> myanswer
[{1}, {2, 3}, {4, 5, 6}]
```
 
## Python classes

### Python OOP features

Python is "almost" OOP. It supports 
* inheritance
* multiple inheritance
* polymorphism
* meta programming
* abstract methods
* interfaces

The problem is 
* encapsulation.
Encapsulation needs to guard private members of a class from the visibility and modifiability of the user. Python does not have private members, so encapsulation is volutary. For example:

```python
class Encap:
    _private_member: int = 1
    public_member: int = 3

e = Encap()
e.public_member
>>> 3
e._private_member
>>> 1
```
       
So, both members are accessable in python, thus encapsulation is violated. However, the convetion is maintained that members with a single underscore or a double ('dunder') are private and should not be used externally.

### Polymorphism example

```python
# Python polymorphism example
from ABC import abstractmethod
class Organism(ABC):
     @abstractmethod
     def eat(self, *args, **kwargs):
         """ get energy for survival, abstract method, must be overridden """
         raise NotImplementedError
     @abstractmethod
     def dispose(self, *args, **kwargs):
         """ dispose of toxic material """
         raise NotImplementedError
     @abstractmethod
     def procreate(self, *args, **kwargs):
         """ create next generation """
         raise NotImplementedError
         
     @abstractmethod
     def breath(self, *args, **kwargs):
         """ obtain oxygen and emit co2 for metabolism """
         raise NotImplementedError

class Plant(Organism):
     """ A plant is an organism that performs photosynthesis"""
     def photo_synthesis():
         """ create sugar by combining light, h2o and co2 """
         print("I make sugar to build cellulose for growth, and tempt animals to spread my seeds."
               "I also contribute free oxygen to the atmosphere, you owe me your existence!")

class Animal(Organism):
     """ An animal is an organism who has a gender and can move around """
     @property
     def sex():
         """ male or female property """
     def move():
         """ actively change location """

class Carnivor(Animal):
     """A carnivor is an animal that consumes meat """
     def eat(food="furry thing"):
         print(f"sorry, killing {food}s is necessary for my health.")

class Herbivor(Animal):
     """a herbivor enjoys munching grass"""
     def eat(food="green shoots"):
         print(f"don't have to kill no {food}, but might need to chew my cud")

class Vertebrate(Animal):
     """ a vertebrate is an animal with a spine (except for some people I know)"""
     @property
     def spine():
         """I do have a spine"""

class Mammal(Animal, Vertebrate):
     def pregnancy():
         """ carry offspring in females """
     def birth():
         """ emit embryo from womb """
     def nurse():
         """ feed young using milk """

class Primate(Mammal):
     @property
     def opposing_thumb():
         """ unique to primates """
     def climb():
         """ opposing thumbs makes climbing easy """
         print ("Luv them green tall things! Everything seems better from my point of view.")
      
     
class Human(Primate):
     @property
     def think():
         """ property of humans """
     def program():
         """ write some software """
     def cook():
         """ use fire to soften food """
         print("Contemplating a big mac, or maybe pizza????")

```

Exercise:

1.  Complete the program
    - Determine which methods should raise NotImplementedError
    - Determine which methods should have the @abstractmethod decorator
    - Determine which methods should call the super() of base classes
    - Assign logical print statements to have some testing output. 
1. Test the program by instantiating objects and calling methods, for example:
```python
>>> myself = Human(name='Micha', gender='Male')
>>> myself.program('Python')
I luv programming OOP using Python!
>>> myself.is_vertebrate()
True
>>> myself.is_plant()
False
>>> myself.pregnancy()
TypeError: Males cannot get pregnant.
>>> zebra = Herbivor(species='Zebra', sex='Female')
>>> is_instance(zebra, Herbivor)
True
>>> zebra.pregnancy(number=3)
Really glad to have 3 kids in my belly
>>> zebra.birth()
Glad all of them have stripes and they are not pink
>>> zebra.nurse(who='Dick')
Dick is drinking now its share. Must eat more grass tomorrow.
```

## Unit testing

After fixing the code in organism.py (above) run the following unit test.
It must run without error.
```python
rom unittest import TestCase

from chapter2.organism import Human


class TestHuman(TestCase):
    def test_eat(self):
        h = Human(sex='Female')
        h.eat(food='Rashugullah')
        h.move((4, 3.3))
        h.birth(name='Marjorie')

    def test_dispose(self):
        h = Human(sex='Male')
        self.assertEqual(h.sex, 'Male')
        h.breath()
        h.climb()
        h.dispose()

    def test_opposingThumb(self):
        h = Human(sex='Male')

        self.assertEqual(h.opposing_thumb, True)

    def test_female_stuff(self):
        h = Human(sex='Female')
        h.pregnancy()
        h.birth(name='Edward', number=1)
        h.nurse()
        h.sex = 'Male'

        with self.assertRaises(TypeError):
            h.pregnancy()

        with self.assertRaises(TypeError):
            h.birth()

        with self.assertRaises(TypeError):
            h.nurse()


    def test_procreate(self):
        self.assertTrue(True)

    def test_breath(self):
        self.assertTrue(True)
```
 

