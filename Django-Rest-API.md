# Django Rest API

## Intro

Sometimes, external applications need to access your application written in Django. The services provided by the application you are writing or maintaining can be used by different programs, using a REST Api.

REST means that the context and content of the application is stateless after each call. To read more about the philosophy of REST, refer to [REST API](https://www.redhat.com/en/topics/api/what-is-a-rest-api)

In this chapter we explore the options provided by [Django rest framework](https://www.django-rest-framework.org/). There are many packages that provide some kind of REST API support, but this one is the most common.

We will adapt the Bank model of page6 to provide a rest API framework.

Some of the work in this chapter may seem like a lot of "magic". To understand more about the rest api framework, it is suggested to follow [Django rest tutorial](https://www.django-rest-framework.org/tutorial/quickstart/)

## Applying rest api to the bank model.

### Changes to the settings.py

go to the file Bank/settings.py and edit ALLOWED_HOSTS and INSTALLED_APPS:

```python
ALLOWED_HOSTS = ["*"]


# Application definition

INSTALLED_APPS = [
    'banks.apps.BanksConfig',
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'rest_framework',
]

REST_FRAMEWORK = {
    'DEFAULT_PAGINATION_CLASS': 'rest_framework.pagination.PageNumberPagination',
    'PAGE_SIZE': 10
}

```

- The statement ALLOWED_HOSTS allows the application to be deployed anywhere.
- The INSTALLED_APPS is enhanced with rest_framework and our application, `banks`.
- The REST_FRAMEWORK dictionary describes the pagination regime of the rest api.

### Changes to urls

Urls, or endpoints, are http addresses assigned to views. For example, http://myserver:8080/banks can be an api endpoint that refers to the Bank maintenance page.

For our example, we declare the necessary urls to work with our bank model.

#### Change file Bank/urls.py

Change the code in this file to include the url collection in banks.urls, add admin endpoint and authentication end point.

```python from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('banks.urls')),
    path('api-auth/', include('rest_framework.urls', namespace='rest_framework'))
]
```

#### Change file banks/urls.py

add the code to the file:
```python from django.urls import include, path
from rest_framework import routers
from . import views

router = routers.DefaultRouter()
router.register(r'users', views.UserViewSet)
router.register(r'groups', views.GroupViewSet)
router.register(r'banks', views.BankViewSet)
router.register(r'branches', views.BranchViewSet)
router.register(r'clients', views.ClientViewSet)
router.register(r'accounts', views.AccountViewSet)

# Wire up our API using automatic URL routing.
# Additionally, we include login URLs for the browsable API.
urlpatterns = [
    path('', include(router.urls)),
    path('api-auth/', include('rest_framework.urls', namespace='rest_framework')),
]
```

### Add the file banks/serializers.py

Serializers are necessary to convert database records from an internal representation to JSON streams, and back from JSON to python internal representation. This is necessary, so that API clients can receive data in a conventional way. We use JSON, but XML or YAML formats are also possible.

A serializer inherits most of the information from the Django model, so not a lot of boilerplate code is needed.

Content of the file:
```python
from django.contrib.auth.models import User, Group
from rest_framework import serializers

from banks.models import (Bank, Branch, Client, Account, )


class BankSerializer(serializers.ModelSerializer):
    class Meta:   # class Meta includes all meta information of the serializer
        model = Bank.  # Original django model of Bank, as coded in banks/models.py.
        fields = '__all__'  # include all fields of Bank in the api.

class BranchSerializer(serializers.ModelSerializer):
    class Meta:
        model = Branch
        fields = '__all__'

class ClientSerializer(serializers.ModelSerializer):
    class Meta:
        model = Client
        fields = '__all__'

class AccountSerializer(serializers.ModelSerializer):
    class Meta:
        fields = '__all__'
        model = Account
```

### Changes to banks/views.py

Now that we have serializers to convert data to and from our banks model, let's define some views so that the user will be able to list, update and add Banks, Branches, Clients and Accounts.

For this we define a ViewSet for each of the models in banks/models.py. A ViewSet combines the functionality necessary to maintain the model: list, add or update any record in our banks model.

A ViewSet has minimally the following members:
- a queryset - defines which records are selected for changing. Normally, this is objects.all().
- a serializer class - The one we already defined in banks/serializers.py
- a permission class list - List of permissions (you can ignore this for this tutorial).

Edit the file banks/views.py and add the following code:
```python
from django.contrib.auth.models import User, Group
from rest_framework import viewsets
from rest_framework import permissions

from .models import Bank, Branch, Client, Account
from .serializers import (UserSerializer, GroupSerializer, BankSerializer,
                          AccountSerializer, ClientSerializer, BranchSerializer)


class UserViewSet(viewsets.ModelViewSet):
    """
    API endpoint that allows users to be viewed or edited.
    """
    queryset = User.objects.all().order_by('-date_joined')
    serializer_class = UserSerializer
    permission_classes = [permissions.IsAuthenticated]


class GroupViewSet(viewsets.ModelViewSet):
    """
    API endpoint that allows groups to be viewed or edited.
    """
    queryset = Group.objects.all()
    serializer_class = GroupSerializer
    permission_classes = [permissions.IsAuthenticated]


class BankViewSet(viewsets.ModelViewSet):
    """
    API endpoint that allows banks to be viewed or edited.
    """
    queryset = Bank.objects.all()
    serializer_class = BankSerializer
    permission_classes = [permissions.IsAuthenticated]

class BranchViewSet(viewsets.ModelViewSet):
    """
    API endpoint that allows branches to be viewed or edited.
    """
    queryset = Branch.objects.all()
    serializer_class = BranchSerializer
    permission_classes = [permissions.IsAuthenticated]


class ClientViewSet(viewsets.ModelViewSet):
    """
    API endpoint that allows clients to be viewed or edited.
    """
    queryset = Client.objects.all()
    serializer_class = ClientSerializer
    permission_classes = [permissions.IsAuthenticated]


class AccountViewSet(viewsets.ModelViewSet):
    """
    API endpoint that allows accounts to be viewed or edited.
    """
    queryset = Account.objects.all()
    serializer_class = AccountSerializer
    permission_classes = [permissions.IsAuthenticated]
```

## Testing the rest API

We are now ready to test the API.

Follow the steps:
1. run the test server
```
$ python manage.py runserver

(advtopic) michas-air:Bank mshepher$ python manage.py runserver
Watching for file changes with StatReloader
Performing system checks...

System check identified some issues:

WARNINGS:
?: (urls.W005) URL namespace 'rest_framework' isn't unique. You may not be able to reverse all URLs in this namespace

System check identified 1 issue (0 silenced).
January 12, 2023 - 13:11:50
Django version 4.1.5, using settings 'Bank.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CONTROL-C.

```
If you get this warning you can ignore it, as we are not using namespaces in this example.
This step activated the django test server listening on port 8000 in DEBUG mode. In this mode, every exception will stop the application and provide a very detailed diagnostics of the problem and suggest steps to remedy them.

`in another terminal, while the server is still running...`

2. type the following commands:
```
$ curl --user myname:mypassword http://localhost:8000/banks/
{"id":1,"name":"RABO","number":"1","country":"NL"}
$ curl --user myname:mypassword http://localhost:8000/banks/2/
{"id":2,"name":"ING","number":"2","country":"NL"}

$ curl --user myname:mypassword http://localhost:8000/branches/
{"count":6,"next":null,"previous":null,"results":[{"id":1,"city":"Geldrop","bank":1},{"id":2,"city":"Eindhoven","bank":1},{"id":3,"city":"Veldhoven","bank":1},{"id":4,"city":"Eindhoven","bank":2},{"id":5,"city":"Geldrop","bank":2},{"id":6,"city":"Veldhoven","bank":2}]}

$ curl --user myname:mypassword http://localhost:8000/branches/4/
{"id":4,"city":"Eindhoven","bank":2}

```

repeat the command also for clients and accounts.

3. In the browser, while the development server is running, go to the following urls:
```
http://localhost:8000/
```
Now, first login (top right corner)

![login](https://user-images.githubusercontent.com/8578853/212099302-b9f25760-382f-46d0-84fa-7b428df40ff4.png)

![login2](https://user-images.githubusercontent.com/8578853/212099339-0c309370-f615-49bd-bb7d-4155f0d177d6.png)

Now you can perform API actions.
Go to the `bank` API endpoint, http://localhost:8000/banks/
![bank](https://user-images.githubusercontent.com/8578853/212099659-d20c45b7-34af-4663-ae82-5fa469a5bea0.png)

On the top part you can see the result of the JSON list of banks. On the bottom part there is a POST form if you need to add a new bank.

Go to the `branch` API endpoint, http://localhost:8000/branches/

![branch](https://user-images.githubusercontent.com/8578853/212100065-4750ca11-d8e1-443a-b515-e603290f0944.png)

Go to the `client` API endpoint, http://localhost:8000/clients/

![client](https://user-images.githubusercontent.com/8578853/212100321-937bfc19-f8ce-409f-abe6-ffb9278d3558.png)

Go to the `account` API endpoint, http://localhost:8000/branches/

![account](https://user-images.githubusercontent.com/8578853/212100509-d75e4279-2248-422a-9063-d125ef16035b.png)

## Exercise REST API

1. go to the following links, explain the results and experiment with
- json view
- api view (press the top right blue button `GET`
2. in the links, go to the bottom part and try to switch between 
- json
- html 
3. Add a bank "Chase Manhattan", USA
4. Add a branch "NY City" to RABO bank
5. Add a client called "Engelbert Humperdinck"
6. Add an account RABO, NY branch, Engelbert Humperdinck, 1000, 1000, 1000

## Exercise REST API
1. The rest API we declared does not allow deletion of items. Why is that?
(hint: DELETE might work in the detail view)
2. Try adding bank ("ABN", "NL", number 777)
3. Try adding branch("ABN", "Utrecht")
4. Try adding an account using the new branch.
5. DELETE the ABN bank.
6. What happened to the new account?

```
http://localhost:8000/banks/
http://localhost:8000/banks/1/
http://localhost:8000/branches/
http://localhost:8000/branches/4/
http://localhost:8000/clients/
http://localhost:8000/clients/38/
http://localhost:8000/accounts/
http://localhost:8000/accounts/38/
```

 