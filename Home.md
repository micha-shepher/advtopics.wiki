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
Python is used for diverse application domains. Every application domain requires specific knowledge of libraries and frameworks. Knowing just python does not help you at all, just like knowing the alphabet does not help you write novels. These are just some of the application domains in which Python is prevalent: 
1. Data mining - obtaining data from the web for research and business
1. Deep learning, AI, pattern recognition - For many advanced applications in automation, education and industry
1. Imaging - For business and science graphics and image processing
1. Web - For making web applications
1. OS utilities and scripting - Maintenance and admin applications
1. Math and science apps - Used extensively in high tech companies, aero, auto and semi.
1. Gaming - Tutorials, wizards, webapps, social media
1. Risk analysis - Math models for finance, banks, insurance companies, government
1. Research - Natural and social sciences, universities, high tech
1. Fast prototyping
1. Automated testing and simulation

The following a table summarizes the popular libraries used in the domains above:
| domain | lib1 | lib2 | lib3 | lib 4| lib 5 |
| ---  | --- | --- | --- | --- | --- |
| `Data mining` | scrapy | sqlalchemy | requests | selenium | Beautiful Soup |
| `AI` | tensor flow | Keras | PyFlow | Theano| SkiKit-learn |
| `Imaging` | PIL | PyGal | Matplotlib | OpenCV | SkiKit |
| `Web` | Django | Flask | FastAPI |||
| `OS` | subprocess | Celery | os |shutil||
| `Math` | NumPy | SciPy | Pandas |||
| `Gaming` | Pygame | kivy ||||
| `test` | pytest | unittest | tox | selenium | beautifulsoup | robot |

All of the libraries mentioned are big and require a lot of study and experimenting. Most of the time spent on learning python is obtaining proficiency in the libraries. To best learn the libraries one should consult
* [youtube](https://youtube.com)
* [pypi](https://pypi.org)
* [stackoverflow](https://www.stackoverflow.com/)
* [google](https://www.google.com/)
* [W3schools](https://www.w3schools.com/python/)

For example, to master NumPy you would probably need several weeks.

## Popularity
According to TIOBE Python and C are the most used languages in the world. See [Tiobe index](https://www.tiobe.com/tiobe-index/), [TIOBE Python](https://www.tiobe.com/tiobe-index/python) 

## Availability
I will not discuss python 2.7 anymore, since it is not supported. The python 3 family is supported by [Python home](https://python.org).
Python has thousands of available libraries. Many of the libraries are written in C for efficiency (such as NumPy), so the interpreter disadvantage is not noticeable. The python libraries are available by [Python pypi lib repo](https://pypi.org).


