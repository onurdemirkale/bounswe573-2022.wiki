# Research

## Week 1 (01.03.2022 - 08.03.2022)

### 1. What is Git?

Git is a version management system, which is used for controlling and tracking code changes over time. Git is also free, open source and distributed. Distributed means that everyone has a copy of their development history. Git uses tree data structures and hashes under the hood to provide its functionality.

### 2. What is GitHub?

GitHub is currently most popular Git repository hosting platform. Hosting is done over Cloud.

### 3. Basic Git commands:

* `git init` initializes a new Git repository. The repository contains various versions of the project.

* `git add` adds a change made in the working directory to the staging area. 

* `git commit` is used to capture a snapshot of the staged changes in the staging area of a Git repository. 

* `git log` returns a history of commits made in the Git repository. The returned history contains information such as the SHA hash, author and date of the commit.

* `git checkout` command can be executed for both commits and branches. We can use this command to view and old commit or switch to another branch. 

* `git branch` lists all the branches in the project repository.

* `git merge` is used to integrate the forks made by a branch back together into a single branch. 

### 4. Git Branches & HEAD

A Git branch is a pointer to a commit in simple terms. The default branch of a Git repository is master and every time a commit is made, this pointer moves forward. 

We can create a new branch which represents an independent  line of development. Whenever we make commits on this new branch, the commits are recorded in the history of this branch, which can be accessed using the `git log` command, and commits on this branch result on a fork.

To keep track of the branch that we are on, Git uses the pointer called HEAD. Whenever we use the `git checkout` command, this pointer moves on to the latest commit on the branch we are on.

`git checkout` can be used to switch to a commit as well on a branch. If switch to a commit on a branch, the HEAD is said to become detached. 

### 5. How to get data out of Wikidata API?

The data stored on WikiData can be accessed through persistent URIs by appending the ID of the item on top of the URI 'http://www.wikidata.org/entity/{item-name}'. To access the data in a format of our choosing we can also extend the URL with an extension suffix that indicates the format of or item. Such as 'http://www.wikidata.org/entity/{item-name}.json'

Although accessing items through persistent URIs are useful, its use cases are limited. To perform complex queries and extract any kind of data, WikiData SPARQL endpoint can be used. For simple use cases, WikiData provides a GUI (https://query.wikidata.org) to perform queries, however for use cases related applications, the REST API endpoint can be used ( https://query.wikidata.org/bigdata/namespace/wdq/sparql?query={SPARQL}). More information on how to use this endpoint can be found in the following link (https://github.com/blazegraph/database/wiki/REST_API#query). 

## Week 2 (08.03.2022 - 15.03.2022)

### Information dump on the Django framework

* manage.py which is located inside the root directory is an automatically created command-line utility that lets us interact with the created Django project.  

* To start a lightweight development server, the following command can be run ‘python3 manage.py runserver’. (Note: Due to my local settings, i have to specify the Python of version i am running. I have multiple versions of Python installed.) 

* To specify a specific port to run the development server on, we can specify the port number following the runserver command, such as: ‘python3 manage.py runserver PORT_NUMBER’ 

* The Databases object inside settings.py file can be edited to accommodate a Postgres server. When the port and the name of the database is specified, Django automatically establishes connection. 

* A simple Django application can be created using the ‘startapp’ command. When an application is created through this command, the basic directory structure of an app is automatically generated.  

* The views.py file of an application needs to be mapped to an URL so that it can be called, which can be done by creating an urls.py file in the application folder and mapping the views using the path() function. However mapping the views by themselves inside the application folder are not enough, urls.py file inside the root folder also has to be edited to include the mapped urls using the include() function. 

* Django comes with a default set of installed Django applications, such as authentication system, session framework and messaging framework which might be used to shorten development life cycle. 

* To include created applications in our Django project, it is necessary that we edit the INSTALLED_APPS in the settings.py to include our application. 

* Django ‘migrate’ command can be used to create any necessary database tables according to the database settings provided inside the settings.py file. 

* In Django, a model contains information related to the data that we will store in our database. A model has several variables which are instances of the class ‘Field’.  Instance type of the class ‘Field’ can be specified for the related type of data. Django uses these models to create database schemas and create an API to establish access to these models. 

* When creating a model in Django, the  __str__() method should be added to our models so that we can receive an interactive prompt and the objects representation can be used later on, such as when using the Django’s built-in admin application. 

* ‘makemigrations’ command is to store changes made to our model as a migration. Django uses these migrations to store the changes made to our model. The ‘sqlmigrate’ can be used to take these migrations and return their SQL, this command does not run the migration, it simply prints the required SQL by Django. In production environments, this could be used by database administrators who would require the SQL script to note the changes. 

* By using the ‘migrate’ command, we can synchronize the changes made to our models with the schema in the database after making migrations. 

* To simplify, when making a model change in Django, the following steps have to be: 
   1. Edit the models located inside 
   2. Run the command ‘makemigrations’ to create migrations for the changes 
   3. Run the command ‘migrate’  to apply the migrations against the schemas in the database.

* Python shell can be invoked using the command ‘python3 manage.py shell’. The shell can be used the explore the database API. 

* In the Python shell, the database API can be called using the following commands:
   * ‘from application-name.models import’ to import the models of a created applications.
   * ‘Object-name’.objects.all() to return all of the objects stored in the database.
   * variable-name = Object-name() to create an object with the model specified to our database as a schema and store it in a variable.
   * variable-name.save() to save the object in the database.
   * variable-name.id to return to the id of the object. 

* It is a common good practice in Django to add __str__() method to models, so that the representation of the object stored in the database can be accessed later on. 

* A superuser for the Django admin framework can be created using the command ‘python3 manage.py createsuperuser’. 

* It is possible to use the Django admin framework  to make a model modifiable through the admin page. The admin.py file of the application can be edited to include a model. The admin framework automatically generates a form from the specified model.

## Week 6 (05.03.2022 - 12.04.2022)

### Information dump on Docker and Docker-Compose

## Week 9 (26.04.2022 - 03.05.2022)

### Information dump on the Django framework

* The ALLOWED_HOSTS represent the host/domain names that the Django site can serve. The host names need to be specified for production. 

* models.OneToOneField can be used to store the extra information that relates to a model built-in Django model. Additionally, signal receivers can be defined when employing such methods so that the related model can also be updated/created when instances are updated /created. 

* ForeignKey is used to define many-to-one relationships. 

* By default, Django adds an id field to each model, which is used as the primary key for that model. We can create our own primary key field by adding the keyword arg primary_key=True to a field. 

* BaseCommand is the base class for creating custom Django management commands. 

* self.check is a method that is available in the base command class to check if the Django app is ready. 

* It is good practice to implement a wait command to wait for the database to be available before Django attempts to connect to the database to avoid unexpected crashes. 

* WSGI is not very dependable for serving statistic files. Instead reverse proxy is preferred to serve static files. 

* A view is a “type” of web page in the Django application that generally serves a specific function and has a specific template.  

* In Django, web pages and other content are delivered by views. Each view is represented by a Python function.  Django will choose a view by examining the URL that’s requested. 

* To get from a URL to a view, Django uses what are known as ‘URLconfs’. A URLconf maps URL patterns to views. 

* The Django project’s TEMPLATES setting describes how Django will load and render templates.  By convention DjangoTemplates looks for a “templates” subdirectory in each of the INSTALLED_APPS. 

* default.conf.tpl is an NGINX configuration file so that NGINX knows how to handle requests. 
    * Inside this file, ‘/location’ block is used to catch any URLs that start with /static. Then they are forwarded to /vol/static as defined. 
    * The ‘/‘ block catches everything else and forwards them to the wsgi service.  

* #!/bin/sh on top of a shell script tells that we want to use a standard shell script. 

* Inside the shell script, envsubst < /etc/nginx/default.conftpl > /etc/nginx/conf.d/default.conf