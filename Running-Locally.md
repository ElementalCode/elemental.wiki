1.  Run `pip install dj-database-url==0.3.0 Django==1.8.3 whitenoise==2.0.2`
2.  Run `python manage.py runserver 0.0.0.0:3000`
3.  Run `python manage.py createsuperuser` and follow the instructions
4.  Run `python manage.py migrate`
5.  Run `python manage.py makemigrations` (also whenever you modify a model)
6.  Run `python manage.py migrate`
7.  Go to `localhost:3000` to access your local instance.