# django_test
## Description
Django test project for learning and experimentation purposes.

## Setup
1. **Create a virtual environment**: `python -m venv venv`
2. **Activate the virtual environment**: 
   - On Windows: `venv\Scripts\activate`
   - On Unix/Linux/MacOS: `source venv/bin/activate`
3. **Install dependencies**: `pip install django`
4. **Create a new Django project**: `django-admin startproject django_test`
5. **Navigate to the project directory**: `cd django_test`
6. **Create a new Django app**: `python manage.py startapp test_app`
7. **Apply database migrations**: `python manage.py migrate`
8. **Run the development server**: `python manage.py runserver`

## Structure
```markdown
django_test/
    manage.py
    django_test/
        __init__.py
        asgi.py
        settings.py
        urls.py
        wsgi.py
    test_app/
        __init__.py
        admin.py
        apps.py
        models.py
        tests.py
        urls.py
        views.py
        migrations/
            __init__.py
```

## Features
* Basic Django project setup
* Example app with models, views, and URLs
* Database migration support
* Development server for testing and debugging
