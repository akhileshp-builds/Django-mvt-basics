# Django Live Presentation Guide

## Step-by-Step Beginner Tutorial with English Explanations and Examples

**Goal:** Demonstrate how to prepare a Python environment, install
Django, create a project and app, understand the important files,
connect URLs to views, define a model, and run the application.

**Suggested duration:** 15--20 minutes\
**Example project:** `myproject`\
**Example app:** `students`

---

# 1. Check the Python Version

Before installing Django, confirm that Python is installed and available
in the terminal.

### Command

```bash
python --version
```

Example output:

```text
Python 3.12.5
```

Your output may show a different version.

If the `python` command does not work on Windows, try:

```bash
py --version
```

To find the Python executable location on Windows:

```cmd
where python
```

### What does this command do?

- `python` runs the Python interpreter.
- `--version` asks Python to display its installed version.

### Presentation explanation

> "Django is a web framework written in Python. Therefore, Python must
> be installed before we can install and use Django. First, I am
> checking the Python version available on my system."

---

# 2. Create a Project Folder

Create a folder for the demonstration and move into it.

```bash
mkdir django-demo
cd django-demo
```

### Explanation

- `mkdir` creates a new directory.
- `cd` changes the current working directory.

The terminal is now inside the `django-demo` folder. We will create the
virtual environment here.

---

# 3. Create a Virtual Environment

### Command

```bash
python -m venv venv
```

If you use the Windows Python launcher:

```bash
py -m venv venv
```

### What is a virtual environment?

A virtual environment is an isolated Python environment for a project.
It allows each project to maintain its own installed packages and
dependency versions.

### Real-world example

Imagine that you work on two projects:

- Project A requires Django 5.
- Project B requires Django 6.

If both projects use the same global Python packages, changing a package
for one project could affect the other project.

Virtual environments help keep their dependencies separate.

### Understand the command

Part Meaning

---

`python` Runs the Python interpreter
 `-m` Runs a Python module as a script
 `venv` Python's built-in virtual environment module
 Final `venv` Name of the environment folder

The command creates a folder named `venv`.

---

# 4. Activate the Virtual Environment

The environment must be activated before installing project
dependencies.

### Windows Command Prompt (CMD)

```cmd
venv\Scripts\activate
```

### Windows PowerShell

```powershell
.\venv\Scripts\Activate.ps1
```

### macOS / Linux

```bash
source venv/bin/activate
```

After activation, the terminal usually displays the environment name:

```text
(venv) C:\django-demo>
```

### How do we know it is activated?

The `(venv)` prefix appears at the beginning of the terminal prompt.

### Presentation explanation

> "I have created a separate Python environment for this project. Now I
> am activating it. Packages installed from this terminal will be
> installed into this environment rather than the global Python
> environment."

### Deactivate the environment

When you want to leave the virtual environment:

```bash
deactivate
```

---

# 5. Install Django

With the virtual environment activated, install Django.

### Command

```bash
python -m pip install django
```

You can also use:

```bash
pip install django
```

### What is pip?

`pip` is Python's package installer. It is used to install and manage
Python packages.

### What is Django?

Django is a high-level Python web framework used to build web
applications. It provides features such as URL routing, database
integration, authentication, an admin interface, security tools, and
template rendering.

### Check the installed package

```bash
python -m pip show django
```

This displays information such as:

- Package name
- Installed version
- Installation location
- Dependencies

### Presentation explanation

> "Now I am installing Django using pip. Since the virtual environment
> is active, Django is installed inside this project's environment."

---

# 6. Check the Django Version

### Command

```bash
python -m django --version
```

Example output:

```text
6.0
```

The actual version depends on the version installed in your environment.

### Difference between the two version commands

```bash
python --version
```

Displays the Python version.

```bash
python -m django --version
```

Displays the Django version available to the currently selected Python
interpreter.

### Presentation explanation

> "Python and Django are two different things. The first command checks
> the Python version, while the second checks the Django version
> installed in the active environment."

---

# 7. Create a Django Project

### Command

```bash
django-admin startproject myproject
```

This creates a Django project named `myproject`.

Move into the project folder:

```bash
cd myproject
```

### What is a Django project?

A Django project is the complete web application configuration. It can
contain multiple apps.

For example, an ERP application might contain:

- Accounts app
- Inventory app
- Sales app
- Purchase app
- Reports app

Each app handles a particular area of functionality.

### Project structure

```text
myproject/
│
├── manage.py
│
└── myproject/
    ├── __init__.py
    ├── settings.py
    ├── urls.py
    ├── asgi.py
    └── wsgi.py
```

Notice that there are two folders with the name `myproject`:

- The outer folder is the project directory.
- The inner folder contains the project's Python configuration
  package.

---

# 8. Understand the Project Files

## 8.1 manage.py

`manage.py` is a command-line utility used to interact with the Django
project.

Examples:

```bash
python manage.py runserver
python manage.py startapp students
python manage.py makemigrations
python manage.py migrate
python manage.py check
```

### Explanation

Instead of manually writing code to perform common project-management
tasks, we use `manage.py` commands.

Presentation explanation:

> "The manage.py file is our main command-line interface for performing
> Django project operations, such as starting the server, creating apps,
> and applying database migrations."

## 8.2 settings.py

The `settings.py` file contains the configuration of the Django project.

Some important settings include:

Setting Purpose

---

`INSTALLED_APPS` Lists the applications enabled in the project
 `DATABASES` Defines database connection settings
 `MIDDLEWARE` Defines middleware components
 `TEMPLATES` Configures template engines and directories
 `STATIC_URL` Defines the URL prefix for static files
 `DEBUG` Enables or disables debug mode
 `ALLOWED_HOSTS` Defines hosts allowed to serve the application

Example:

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
]
```

Presentation explanation:

> "The settings.py file controls how our Django project behaves. For
> example, we register our applications in INSTALLED_APPS and configure
> the database in DATABASES."

## 8.3 urls.py

The project's `urls.py` file contains the main URL configuration.

Example:

```python
from django.contrib import admin
from django.urls import path

urlpatterns = [
    path('admin/', admin.site.urls),
]
```

### What is URL routing?

URL routing means matching an incoming URL to the code that should
handle that request.

For example:

- `/admin/` opens the Django admin site.
- `/students/` can open the students page.
- `/products/` can open a products page.

We will connect our own app URL configuration later.

## 8.4 **init**.py

This file tells Python to treat the directory as a Python package. In
modern Python, some namespace packages can work without it, but Django
creates this file as part of its standard project structure.

## 8.5 asgi.py

This file exposes the Django application as an ASGI application. ASGI
supports asynchronous server interfaces and is useful for asynchronous
application serving.

## 8.6 wsgi.py

This file exposes the Django application as a WSGI application. WSGI is
a standard interface commonly used by synchronous Python web servers.

Presentation explanation:

> "The asgi.py and wsgi.py files are entry points used by application
> servers to communicate with our Django application."

---

# 9. Run the Django Development Server

Before creating our own app, we can check whether the project works.

### Command

```bash
python manage.py runserver
```

Example terminal output:

```text
Starting development server at http://127.0.0.1:8000/
```

Open this address in a browser:

```text
http://127.0.0.1:8000/
```

Django should display its default welcome page.

### What is a development server?

Django includes a lightweight development server for local development
and testing.

**Important:** This server is intended for development, not production
deployment.

### Stop the server

Press:

```text
Ctrl + C
```

in the terminal.

Presentation explanation:

> "The runserver command starts Django's local development server. We
> can use the browser to test our application on localhost."

---

# 10. Create a Django App

A Django project can contain multiple apps. Each app usually handles a
specific feature or business area.

For our example, we will create a `students` app.

Run this command from the directory containing `manage.py`:

```bash
python manage.py startapp students
```

### What is the difference between a project and an app?

---

Project App

---

The complete Django application A component that handles a
 configuration particular feature

Can contain multiple apps Belongs to a Django project

Example: College Management System Example: Students, Courses,
 Attendance

---

### Example

A College Management System could have:

```text
college_project/
│
├── students/
├── teachers/
├── courses/
├── attendance/
└── fees/
```

Each app handles a separate responsibility.

### App structure

```text
students/
│
├── migrations/
│   └── __init__.py
│
├── __init__.py
├── admin.py
├── apps.py
├── models.py
├── tests.py
└── views.py
```

**Important:** Django's `startapp` command does not create a `urls.py`
file by default. We will create that file manually.

---

# 11. Understand the App Files

File / Folder Purpose

---

`admin.py` Register models for the Django admin site
 `apps.py` Contains the app configuration
 `models.py` Defines database models
 `views.py` Contains view functions or classes that handle requests
 `tests.py` Contains automated tests
 `migrations/` Stores database schema migration files
 `__init__.py` Identifies the Python package

## 11.1 admin.py

Used to register models so that they can be managed through Django's
admin interface.

Example:

```python
from django.contrib import admin
from .models import Student

admin.site.register(Student)
```

## 11.2 apps.py

Contains the configuration class for the application.

Example:

```python
from django.apps import AppConfig

class StudentsConfig(AppConfig):
    default_auto_field = 'django.db.models.BigAutoField'
    name = 'students'
```

## 11.3 models.py

Defines the structure of the application's data.

We will create a Student model in a later section.

## 11.4 views.py

Contains the logic that handles a request and returns a response.

We will create a simple view in the URL routing demonstration.

## 11.5 tests.py

Used to write automated tests to check whether our application behaves
as expected.

## 11.6 migrations/

Stores migration files that describe changes to the database schema.

---

# 12. Register the App in settings.py

Creating an app does not automatically add it to the project's installed
application list.

Open:

```text
myproject/settings.py
```

Find `INSTALLED_APPS` and add `students`.

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',

    'students',
]
```

### Why do we register an app?

Django needs to know which applications are part of the project.
Registering the app allows Django to load its models, configuration, and
other application components.

Presentation explanation:

> "We have created the students app. Now we register it in
> INSTALLED_APPS so Django recognizes it as part of our project."

---

# 13. Understand Views with a Practical Example

Open:

```text
students/views.py
```

Add this code:

```python
from django.http import HttpResponse

def home(request):
    return HttpResponse("Welcome to Django!")
```

### Understand the code

**Line 1**

```python
from django.http import HttpResponse
```

Imports the `HttpResponse` class from Django.

`HttpResponse` is used to send an HTTP response back to the client.

**Line 2**

```python
def home(request):
```

Defines a Python function named `home`.

- `def` defines a function.
- `home` is the function name.
- `request` is the incoming HTTP request object.

Django passes the request object to the view when the URL matches this
view.

**Line 3**

```python
return HttpResponse("Welcome to Django!")
```

Creates and returns an HTTP response containing the text.

### What is a view?

A view is a Python function or class that receives a web request and
returns a response.

A view may:

- Return plain text.
- Render an HTML template.
- Read or save database data.
- Validate user input.
- Return JSON data through an API.

Presentation explanation:

> "A view handles the request and decides what response should be
> returned. For this demonstration, our home view simply returns a text
> response."

---

# 14. Create the App's urls.py

Django does not create this file automatically when using `startapp`.

Create a new file:

```text
students/urls.py
```

Add:

```python
from django.urls import path
from . import views

urlpatterns = [
    path('', views.home, name='home'),
]
```

### Understand the code

**Import path**

```python
from django.urls import path
```

Imports the `path()` function used to define URL patterns.

**Import views**

```python
from . import views
```

Imports the views module from the current app.

The dot (`.`) means the current Python package.

**URL pattern**

```python
path('', views.home, name='home')
```

---

Part Meaning

---

`''` Empty URL path; represents the root
 of this included URL configuration

`views.home` The view function to execute

`name='home'` A name for this URL pattern

### What is urlpatterns?

`urlpatterns` is the list of URL patterns that Django checks to find a
matching route.

Presentation explanation:

> "The app-level urls.py file connects URL patterns with the
> corresponding view functions. Here, the empty path is connected to our
> home view."

---

# 15. Connect App URLs to Project URLs

Now open the main project URL file:

```text
myproject/urls.py
```

Update it:

```python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('students.urls')),
]
```

### Understand include()

```python
from django.urls import path, include
```

- `path()` defines URL patterns.
- `include()` connects another URL configuration.

```python
path('', include('students.urls'))
```

This tells Django to include the URL patterns defined in
`students/urls.py` when the root path matches.

### Example with a prefix

Suppose we change the project URL configuration to:

```python
path('students/', include('students.urls')),
```

Then the home view can be accessed at:

```text
http://127.0.0.1:8000/students/
```

For our current demonstration, we are using an empty prefix, so the URL
is:

```text
http://127.0.0.1:8000/
```

---

# 16. Test URL Routing in the Browser

Start the server:

```bash
python manage.py runserver
```

Open:

```text
http://127.0.0.1:8000/
```

Expected browser output:

```text
Welcome to Django!
```

### Understand the request flow

When a user visits the home page:

1. The browser sends an HTTP request to Django.
2. Django checks the project's `urls.py`.
3. The project URL configuration includes `students.urls`.
4. Django checks the URL patterns in `students/urls.py`.
5. The matching pattern points to `views.home`.
6. Django calls the `home(request)` function.
7. The view returns an `HttpResponse`.
8. Django sends the response to the browser.

### Request flow diagram

```text
Browser
   |
   | GET /
   v
Project urls.py
   |
   | include('students.urls')
   v
Students urls.py
   |
   | path('', views.home)
   v
views.py
   |
   | return HttpResponse(...)
   v
Browser receives response
```

Presentation explanation:

> "When a user enters the URL, Django checks the project's URL
> configuration. It then checks the app's URL patterns, finds the
> matching view, executes that view, and sends the returned response to
> the browser."

---

# 17. Understand Models with a Student Example

Now open:

```text
students/models.py
```

Add the following code:

```python
from django.db import models

class Student(models.Model):
    name = models.CharField(max_length=100)
    age = models.IntegerField()
    email = models.EmailField()
```

### What is a model?

A Django model is a Python class that describes the structure of data
that Django manages in a database.

In a typical relational database:

- A model represents a database table.
- A model field represents a database column.
- A model instance represents a record (row).

### Understand the code

**Import models**

```python
from django.db import models
```

Imports Django's model functionality.

**Create the class**

```python
class Student(models.Model):
```

- `class` defines a Python class.
- `Student` is the model name.
- `models.Model` is the parent class provided by Django.

By inheriting from `models.Model`, the class becomes a Django model.

**Name field**

```python
name = models.CharField(max_length=100)
```

Stores text with a maximum length of 100 characters.

**Age field**

```python
age = models.IntegerField()
```

Stores an integer value.

**Email field**

```python
email = models.EmailField()
```

Stores an email address and provides email-format validation through
Django's field validation.

### Real-world database example

The model describes a table conceptually similar to:

```
id name      age email
```

---

```
 1 Arun       22 arun@example.com
 2 Meera      21 meera@example.com
```

Django normally creates an automatic primary-key field if you do not
define one.

**Important:** Writing the model class does not immediately create or
update the database table. We must generate and apply migrations.

---

# 18. Understand Migrations

Migrations are Django's mechanism for applying model changes to the
database schema.

There are two important commands.

## 18.1 makemigrations

```bash
python manage.py makemigrations
```

This command detects model changes and creates migration files.

Example output may look like:

```text
Migrations for 'students':
  students/migrations/0001_initial.py
    + Create model Student
```

### What happens?

Django checks the model definitions and prepares a migration describing
the required database schema change.

## 18.2 migrate

```bash
python manage.py migrate
```

This applies the migration operations to the configured database.

Django's default database is SQLite unless you configure another
database.

### Difference

`makemigrations` `migrate`

---

Creates migration files Applies migration files
 Detects model changes Updates the database schema
 Prepares the changes Executes the changes

### Presentation explanation

> "First, makemigrations creates a migration file based on our model
> changes. Then migrate applies those changes to the database. This is
> how Django manages database schema changes."

---

# 19. Django MVT Architecture

Django is commonly described using the MVT architecture.

MVT stands for:

- Model
- View
- Template

## Model

Responsible for the application's data and database interaction.

Example:

```python
class Student(models.Model):
    name = models.CharField(max_length=100)
```

## View

Responsible for handling requests, applying application logic, and
returning responses.

Example:

```python
def home(request):
    return HttpResponse("Welcome!")
```

## Template

Responsible for presenting data, usually through HTML templates.

Example:

```html
<h1>Welcome to the Student Application</h1>
```

### Simple MVT flow

```text
User / Browser
      |
      v
URL Configuration
      |
      v
View
  |       |
  v       v
Model   Template
  |       |
Database  HTML
      \   /
       v
    Response
       |
       v
     Browser
```

**Important clarification:** Django's URL dispatcher routes the request
to a view. The view can interact with a model and render a template. Our
earlier `HttpResponse` example returns plain text, so it does not use a
template.

### How is MVT different from MVC?

Django's terminology differs slightly from traditional MVC:

---

MVC concept Django concept

---

Model Model

Controller Django's URL dispatcher and
 framework request handling,
 together with the view's
 coordination

View Template

The Django `View` is closer to the controller role in traditional MVC,
while the Django `Template` handles presentation.

---

# 20. Important Commands -- Quick Reference

Command Purpose

---

`python --version` Check Python version
 `python -m venv venv` Create virtual environment
 `venv\Scripts\activate` Activate on Windows CMD
 `pip install django` Install Django
 `python -m django --version` Check Django version
 `django-admin startproject myproject` Create a project
 `python manage.py startapp students` Create an app
 `python manage.py runserver` Start development server
 `python manage.py check` Check the project for common issues
 `python manage.py makemigrations` Create migration files
 `python manage.py migrate` Apply migrations
 `python manage.py showmigrations` Show migration status
 `deactivate` Deactivate virtual environment

---

# 21. Complete Live Demo Command Sequence

Use this as your terminal checklist during the presentation.

### A. Environment setup

```bash
python --version

mkdir django-demo
cd django-demo

python -m venv venv
```

Activate on Windows CMD:

```cmd
venv\Scripts\activate
```

Install Django:

```bash
python -m pip install django
python -m django --version
```

### B. Create project

```bash
django-admin startproject myproject
cd myproject

python manage.py runserver
```

Open `http://127.0.0.1:8000/` and show the default Django welcome page.

Stop the server with `Ctrl + C`.

### C. Create app

```bash
python manage.py startapp students
```

Register `students` in `INSTALLED_APPS`.

### D. Create the view

In `students/views.py`:

```python
from django.http import HttpResponse

def home(request):
    return HttpResponse("Welcome to Django!")
```

### E. Create app URLs

Create `students/urls.py`:

```python
from django.urls import path
from . import views

urlpatterns = [
    path('', views.home, name='home'),
]
```

### F. Connect project URLs

In `myproject/urls.py`:

```python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('students.urls')),
]
```

### G. Create model

In `students/models.py`:

```python
from django.db import models

class Student(models.Model):
    name = models.CharField(max_length=100)
    age = models.IntegerField()
    email = models.EmailField()
```

### H. Create and apply migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### I. Run the application

```bash
python manage.py runserver
```

Open:

```text
http://127.0.0.1:8000/
```

Expected output:

```text
Welcome to Django!
```

---

# 22. Common Beginner Mistakes

## Mistake 1: Installing Django outside the virtual environment

**Problem:** The virtual environment is not activated.

**Solution:** Activate it first, then install Django.

## Mistake 2: Running manage.py from the wrong folder

**Problem:** The terminal cannot find `manage.py`.

**Solution:** Use `cd` to move into the folder containing `manage.py`.

## Mistake 3: Forgetting to register the app

**Problem:** The app is created but not added to `INSTALLED_APPS`.

**Solution:** Add the app name to `INSTALLED_APPS`.

## Mistake 4: Forgetting to create app-level urls.py

**Problem:** You try to include `students.urls`, but that file does not
exist.

**Solution:** Create `students/urls.py` manually.

## Mistake 5: Forgetting to import include

**Problem:** You use `include()` in the project URL configuration
without importing it.

**Solution:**

```python
from django.urls import path, include
```

## Mistake 6: Forgetting migrations

**Problem:** You define a model but do not create or apply migrations.

**Solution:**

```bash
python manage.py makemigrations
python manage.py migrate
```

## Mistake 7: URL not working

Check:

1. Is the app registered?
2. Does `students/urls.py` exist?
3. Is the view function correctly named?
4. Is the app URL configuration included in the project URL
  configuration?
5. Is the URL path correct?

---

# 23. Short Presentation Script

Use these sentences while performing the live demo.

### Introduction

"Today, I am going to demonstrate how to set up a Django development
environment and create a simple Django application. I will also explain
the important files and how URL routing connects a request to a view."

### Python and virtual environment

"First, I am checking the Python version. Since Django is a Python web
framework, Python must be installed on our system. Next, I am creating
and activating a virtual environment to manage this project's
dependencies separately."

### Django installation

"Now I am installing Django using pip. After installation, I am checking
the Django version to confirm that it is available in the active
environment."

### Project and app

"A Django project is the complete application configuration. A project
can contain multiple apps. Each app handles a particular feature or
responsibility."

### Files

"The settings.py file contains project configuration. The urls.py file
manages URL patterns. The views.py file handles requests and returns
responses. The models.py file defines the data structure used by the
application."

### URL and view

"When a user visits a URL, Django checks the URL configuration and finds
the matching view. The view processes the request and returns a response
to the browser."

### Model and migration

"A model defines the structure of our data. We use makemigrations to
generate migration files and migrate to apply those changes to the
database."

### Conclusion

"Today, we created a Django project, created an app, connected URL
patterns to a view, and defined a database model. This is the basic
foundation for building larger Django applications."

---

# 24. Final Presentation Checklist

- [ ] Python is installed and its version is checked.
- [ ] Virtual environment is created.
- [ ] Virtual environment is activated.
- [ ] Django is installed.
- [ ] Django version is checked.
- [ ] Django project is created.
- [ ] Default welcome page is displayed.
- [ ] Project files are explained.
- [ ] Students app is created.
- [ ] App is registered in `INSTALLED_APPS`.
- [ ] `views.py` is explained and updated.
- [ ] `students/urls.py` is created.
- [ ] Project URLs are connected using `include()`.
- [ ] Browser displays "Welcome to Django!"
- [ ] Student model is created.
- [ ] Migrations are generated and applied.
- [ ] MVT architecture is explained.

---

## Final Takeaway

Django helps developers build web applications using Python. Its project
structure separates configuration, URL routing, request handling,
database models, and presentation.

The most important concepts demonstrated in this session are:

1. **Project:** The overall Django application configuration.
2. **App:** A component responsible for a specific feature.
3. **URL:** Maps a requested URL to a view.
4. **View:** Handles the request and returns a response.
5. **Model:** Defines the data structure and database interaction.
6. **Template:** Defines how HTML content is presented.
7. **Migration:** Applies model changes to the database schema.

**Remember:** Understand the flow between the files, not just the
commands. That is the foundation of working with Django.
