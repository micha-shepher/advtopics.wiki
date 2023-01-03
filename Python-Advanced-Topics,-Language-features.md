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

```python
# Python polymorphism example
@ABC.abstractclass
class Organism:
     def eat():
         """ get energy for survival """
         pass
     def dispose():
         """ dispose of toxic material """
         pass
     def procreate():
         """ create next generation """
         pass
     def breath():
         """ obtain oxygen for metabolism """
         pass

class Plant(Organism):
     def photo_synthesis():
         """ create sugar by combining light, h2o and co2 """

class Animal(Organism):
     @property
     def sex():
         """ male or female property """
     def move():
         """ actively change location """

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
     
class Human(Primate):
     @property
     def think():
         """ property of humans """
     def program():
         """ write some software """
     def cook():
         """ use fire to soften food """


class 
      
So, both members are accessable in python, thus encapsulation is violated. However, the convetion is maintained that members with a single underscore or a double ('dunder') are private and should not be used externally.


 

