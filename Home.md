# Advanced Topics in Python
## intro

Python is essentially a multipurpose programming language.
To be precise, it is two languages;
1. python 2.7
2. python 3.5 and above

The reason I consider these two variants as different languages:
1. You cannot mix them: The python 2.7 interpreter cannot digest python 3.5 code, and vice versa.
2. Internally, in python 3.5 everything is an object while in python 2.7 you have objects that inherit from *object* and you have basic data types, such as str and int. This becomes important when external libraries (C or Fortran) are imported.

## Interpreter
Python is an interpreted language. It means that the code is compiled JIT into byte code, which is interpreted by the python interpreter. Interpreter languages are thus slower in execution than traditional compiled languages such as C and Fortran.

### Advantages of interpreted languages
1. No compilation is necessary, so WYSIWYG
2. debugging is simple
3. No low level crap, such as pointers, registers, physical addresses, ports, etc.
4. Memory maintenance is automatic, including garbage collection
5. Platform independence, since there is no machine code

### Disadvantages of interpreted languages
1. execution is statement by statement, thus nested looping is slow.
2. Native code is inefficient.

## Applications
1. Data mining
2. Deep learning
3. Web
4. OS utilities

## Popularity
According to TIOBE Python and C are the most used languages in the world. See [Tiobe index](https://www.tiobe.com/tiobe-index/) 
