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
 