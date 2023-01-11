# Webapps

One of the most useful application of Python is writing webapps. Webapps are applications written to be run on a server in the cloud and used by browser clients that interface with the server using HTTP calls.

To create a webapp one usually uses a framework. It is perfectly possible to write a webapp without any framework, and there are some examples for that. However, 99% of all webapps do make use of a webapp framework.

A Framework is a library containing loads of boilerplate code. If you don't use a framework, you must write this boilercode yourself. This is a lot of work and it is very error-prone, so don't do it.

The following table contains a summary of frequently used python frameworks.



| framework | MVC | WSGI | ASGI | ORM | Templates | NoSql | RestAPI | Admin | Ease of use |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Django | yes | yes | yes | yes | yes | no | yes | yes | high learning curve |
| Flask | yes | yes | no | no | yes | yes | yes | no | low learning curve |
| web2py | yes | yes | no | yes | yes | yes | yes | yes | low learning curve | 
| FastAPI | yes | yes | yes | no | yes | yes | yes | yes | low learning curve |

Explanation of the features:
1. MVC stands for 
   - Model = the database model, usually relational db
   - View = the code responsible for the presentation, usually frontend code
   - Controller = The code doing the business rules: fetching and saving records, computing values, presenting results, making graphs
   MVC means that the code is split into three groups, M, V, C. This makes maintenance easier.
2. WSGI - This is bridge coupling to the web server, such as apache. WSGI is the standard.
3. ASGI - An async bridge coupling to the web server. Allows advanced features such as web-sockets.
4. ORM - (object relational model) Pythonian way of modeling tables, fields, indeces, SELECTs, JOINS, etc.
5. Template - a hybrid language combining python objects with HTML tags.
6. NoSql - a database management system not relying on relational DB. Examples: MongoDB. 
7. RestAPI - Automatic way to interface with the server backend code to retrieve data, store data and perform computations on data.
8. Admin - High level plugin to allow for authentication, DB management and deployment.

For this tutorial I choose Django. The reason is that Django incorporates everything under one roof. With any other framework one must also learn other packages which can be equally daunting. For example, with no builtin ORM one should usually learn SQLAlchemy.

## Django MVC

Django MVC is based on:
1. M - The model part is implemented by the Django ORM. The following example is a usage of a typical model (see below).
2. V - The View part is implement by writing one of more templates. Templates are embedded python logic within an HTML file. The example below shows a typical usage.
3. C - The controller part is an implementation of one or more classes that react to the GET or PUSH http requests of the client and provide  in return:
   - a context = which is a dictionary containing data to be rendered
   - a response object = which contains the HTTP response to the request.

## Example Django model
In this example I show how django defines a simple relational model. The model contains some tables and relations between the tables. These are the business rules:
1. Every bank has one or more clients
1. Every bank has one or more branches
1. Every client has one or more accounts

```python
 
from django.db import models


class Bank(models.Model):
    """
    Model definition of a bank
    """
    name = models.CharField(max_length=100)
    number = models.DecimalField(max_digits=8, decimal_places=0)
    country = models.CharField(max_length=100)

    def __str__(self):
        return(f'{self.name}, {self.country}')


class Branch(models.Model):
    """
    Model definition of a bank branch
    """
    bank = models.ForeignKey(Bank, on_delete=models.CASCADE)
    city = models.CharField(max_length=100)

class Client(models.Model):
    """
    Model definition of a client
    """
    name = models.CharField(max_length=100)
    birthday = models.DateField()

class Account(models.Model):
    """
    Model definition of a bank account
    """
    client = models.ForeignKey(Client, on_delete=models.CASCADE)
    branch = models.ForeignKey(Branch, on_delete=models.CASCADE)
    balance = models.DecimalField(max_digits=12, decimal_places=2)
    max_withdrawal = models.DecimalField(max_digits=8, decimal_places=2)
    max_debt = models.DecimalField(max_digits=8, decimal_places=2)

```

## Exercise
1. Create a django project called Bank
2. Create a django app called banks
3. Run migrations on the models above

To achieve this you need to follow the guidelines in [Django tutorial](https://docs.djangoproject.com/en/4.1/intro/) Tutorial 01 and 02.

## Exercise
1. Change the model above so that a client may have more than one account in a branch, for example, a paying account and a savings account.
1. Complete the __str__ method for all models
2. run migrations

## Exercise
1. open the django shell
   - python manage.py shell
2. run the following commands in the shell
```python
>>> from banks.models import Client, Bank, Branch, Account
>>> b = Bank(name='RABO', number=1, country='NL')
>>> b.save()
>>> br = Branch(bank=Bank.objects.first(), city='Eindhoven')
>>> br.save()
>>> c = Client(branch=Branch.objects.first(), name='(enter your name here)', birthday='1990-01-01')
>>> c.save()
>>> a = Account(client=Client.objects.first(), branch=Branch.objects.first(), balance=10000, max_withdrawal=2000, max_debt=2000)
>>> a.save()
>>> print(b, br, c, a)
>>> exit()
```

## Exercise
1. Write a script populate(), which fills the database with:
   - one additional bank
   - 3 branches per bank
   - 10 clients per branch
   - one account per client.
2. Use random.randint to generate sums
3. Use [Random name generator](http://random-name-generator.info/) to generate names
4. Use [Random date generator](https://www.randomlists.com/random-date?dup=true&qty=22&date2=2010-01-10&date1=1950-01-10) to generate birthdays
5. Run and test the script populate.py
6. Open django shell
   - python manage.py shell
7. Type in shell:
```python
>>> from banks.models import Account
>>> for account in Account.objects.all():
        print(account)
>>> print(f'The number of active accounts is {Account.objects.count()}.')
```

## Django ORM query sets

Django allows SQL queries containing SELECT, JOIN and other keywords without writing any SQL syntax.
The way Django ORM achieves that is by using query sets. For most python programmers this is much friendlier, since we don't have to incorporate foreign languages into our code.

### Examples Query Sets

Query one model:
```python
from banks.models import Bank, Branch, Client, Account

>>> Bank.objects.all()
<QuerySet [<Bank: 1: RABO>, <Bank: 2: ING>]>
>>> Bank.objects.first()
<Bank: 1: RABO>
>>> Bank.objects.last()
<Bank: 2: ING>
>>> Bank.objects.filter(name='RABO')
<QuerySet [<Bank: 1: RABO>]>
>>> Bank.objects.filter(name='Chase Manhattan')
<QuerySet []>
```

But using ORM we can query a JOIN of any models.
Make a list of all ING accounts. What we need is a INNER JOIN of the tables Account, Branch and Bank.
ORM query set syntax uses the __ (dunder) notation for this. For example:

`>>> Account.objects.filter(branch__bank__name='ING')`

`<QuerySet [<Account: 2: ING: Eindhoven: mshepher>, <Account: 2: ING: Geldrop: Frank Porter>, <Account: 2: ING: Geldrop: Darrel Walton>, <Account: 2: ING: Geldrop: Charlie Steele>, <Account: 2: ING: Geldrop: Barbara Watts>, <Account: 2: ING: Geldrop: Della Bass>, <Account: 2: ING: Geldrop: Wilbur Alvarado>, <Account: 2: ING: Geldrop: Darla Valdez>, <Account: 2: ING: Geldrop: Marlene Morris>, <Account: 2: ING: Geldrop: Glenda Dixon>, <Account: 2: ING: Geldrop: Kristi Mcgee>, <Account: 2: ING: Geldrop: Karl Richards>, <Account: 2: ING: Geldrop: Terri Patterson>, <Account: 2: ING: Geldrop: Nelson Castro>, <Account: 2: ING: Geldrop: Janet Klein>, <Account: 2: ING: Geldrop: Ira Alexander>, <Account: 2: ING: Geldrop: Drew Wade>, <Account: 2: ING: Geldrop: Muriel Ferguson>, <Account: 2: ING: Geldrop: Rebecca Mann>, <Account: 2: ING: Geldrop: Tony Burns>, '...(remaining elements truncated)...']>`
`

### More query set examples:
1. make a list of names of clients having a negative balance:

```python
>>> Account.objects.filter(balance__lt=0).values("client__name")
>>> Account.objects.filter(balance__lt=0).values("balance", "client__name")
<QuerySet [{'balance': Decimal('-537.00'), 'client__name': 'Darla Valdez'}, {'balance': Decimal('-196.00'), 'client__name': 'Charles Maldonado'}]>
>>> 
```

2. Congratulate all clients whose birthday is next week:
```python
import datetime

weeknr = datetime.datetime.today().isocalendar[1] + 1  # next week!

for client in Client.objects.all():
    if client.birthday.isocalendar()[1] == weeknr:
        print(f"Congratulations {client.name} on your birthday in {client.birthday.isoformat()}")

```

3. Send a warning for all clients with a negative balance:
```python
for val in Account.objects.filter(balance__lt=0).values("balance", "client__name", "branch__bank__name"):
    balance, cust, bankname = val.values()
    send_email(f'Dear {cust}, {bankname} does not approve of negative balance.'
               f'your current balance is {balance}')
```
## Exercise:
1. Open the django shell
2. type:
```python
>>> x = Account.objects.filter(branch__bank__name='ING', client__name__startswith='Fl')
>>> print(str(x.query))
```
3. Explain the output of the select statement.

## Exercise:
1. Write a script that computes the age group of the wealthiest clients. Your script should group the clients in age groups 0-20, 21-40, 41-60, >60. For each group, sum the balances and divide by the number of clients per group.
2. Send an e-mail to the wealthiest clients, mentioning savings options:
   - Gold = balance > 60,000
   - Silver = balance 50,000 - 60,000
   - Bronze = balance 35,000 - 50,000
   - Plastic = balance 5000-35,000.
3. Notify each branch if they have savings opportunities, with names and balances, like: Branch x, the following clients are candidates to the  Gold savings account: (list of clients)






