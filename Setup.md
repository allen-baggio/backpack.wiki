# Still work in progress

## Prerequisites
### Install the following packages
+ Python 2.x
+ Django 1.8.x
+ Mysql

## Dev Env Stepup
### Setup tables

#### Initial check out
`
python manage.py syncdb
`

#### After make changes to model
`
python manage.py makemigrations
`

`
python manage.py migrate
`


## Local dev server
Go to root folder

`
python manage.py runserver
`

## Create superuser
1. run `
python manage.py createsuperuser
`
2. And enter the admin username and password you want to create
3. Go to browser, enter http://localhost:8000/admin, and use the username and password you just created
4. Then you will see a UI, that you can edit the Mysql data

