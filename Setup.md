# Still work in progress

## Prerequisites
### Install the following packages
+ Python 2.x
+ Django 1.8.x
+ Mysql

## Steps
### Setup tables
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
+ run `
python manage.py createsuperuser
`

+ And enter the admin username and password you want to create
+ Go to browser, enter http://localhost:8000/admin, and use the username and password you just created
+ Then you will see a UI, that you can edit the Mysql data

