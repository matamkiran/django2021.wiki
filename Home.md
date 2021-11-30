Welcome to the django2021 wiki!

step 1  : pip install django
<hr>

step 2 : pip install django-admin
<hr>

step 3 : django-admin startproject MyDjangoProject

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

step 5 :###  python manage.py startapp myapp 



step 5.1:###  python manage.py runserver

**check your server should be up (http://127.0.0.1:8000) **

step 6 : Bind your app to Project in setting.py in INSTALLED_APPS section

step 7: create templates folder (html pages ) 

step 8: template mapping 

step 8.1 : GOTO  settings.py --> TEMPLATES --> DIR
metions your templates folder name 
'DIRS': [os.path.join(BASE_DIR,'yourtemplatefoldername')],







