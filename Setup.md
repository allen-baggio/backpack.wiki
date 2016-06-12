# Still work in progress

## Prerequisites
### Install the following packages
+ Python 2.x
+ Django 1.8.x
+ Mysql

## Dev Env Stepup

### 1. Setup tables
Initial check out, run
`
python manage.py syncdb
`

if make changes to model, run

`
python manage.py makemigrations
`

`
python manage.py migrate
`

### 2. Local dev server
Go to root folder
`
python manage.py runserver
`

### 3. Create superuser
On step 1 - setup tables, it will ask you to create superuser, if you didn't create, you can create one as following:

1. run `
python manage.py createsuperuser
`
2. And enter the admin username and password you want to create
3. Go to browser, enter http://localhost:8000/admin, and use the username and password you just created
4. Then you will see a UI, that you can edit the Mysql data

## DB settings when run on Pythonanywhere
In settings.py, change the code on pythonanywhere server to the following:
`
   DATABASES = {
       'default': {
            'ENGINE': 'django.db.backends.mysql',
            'NAME': 'phokon$test',
            'HOST': 'phokon.mysql.pythonanywhere-services.com',
            'PORT': 3306,
            'USER': 'phokon',
            'PASSWORD': 'origou2016',
        }
    }
`