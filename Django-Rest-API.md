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