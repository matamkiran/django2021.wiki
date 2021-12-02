<body bgcolor=blue>
Welcome to the django2021 wiki!

<hr>
step 1  : pip install django
<hr>

step 2 : pip install django-admin
<hr>

step 3 : django-admin startproject MyDjangoProject

<hr>
step 4: Goto setting.py change your database connection details ( if you want to connect to database)

`DATABASES = {`
    `'default': {`
        `'ENGINE': 'django.db.backends.postgresql_psycopg2',`
        `'NAME': 'test',`
        `'USER': 'postgres',`
        `'PASSWORD': 'root',`
        `'HOST': 'localhost',`
        `'PORT': '5432',`
    `}`
`}`

<hr>
step 5 :###  python manage.py startapp myapp 



step 5.1:###  python manage.py runserver

**check your server should be up (http://127.0.0.1:8000) **

<hr>
step 6 : Bind your app to Project in setting.py in INSTALLED_APPS section

<hr>
step 7: create templates folder (html pages ) 

<hr>
step 8: template mapping 

step 8.1 : GOTO  settings.py --> TEMPLATES --> DIR
metions your templates folder name 
'DIRS': [os.path.join(BASE_DIR,'yourtemplatefoldername')],

<hr>

step 9: Create Model in models.py

`# Create your models here.`
<br>
`class EmployeeDetails(models.Model):`
    
    `name=models.TextField()`
    `gender=models.TextField(default='M')`
    `address=models.TextField(default='India')`

<hr>
step 10: Register with admin 

`from myapp.models import EmployeeDetails`

`admin.site.register(EmployeeDetails)`

<hr>
**step 11: make migration of the model**
python manage.py makemigrations
<hr>
**step 12 : migrate model to database**
python manage.py migrate 
<body>
