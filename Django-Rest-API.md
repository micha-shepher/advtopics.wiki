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

