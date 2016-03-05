1.  Install Python 2.7
2.  Run `pip install dj-database-url==0.3.0 Django==1.8.3 whitenoise==2.0.2`
3.  Run `python manage.py migrate`
4.  Run `python manage.py makemigrations` (also whenever you modify a model)
5.  Run `python manage.py migrate`
6.  Run `python manage.py createsuperuser` and follow the instructions
7.  Run `python manage.py runserver 3000`
8.  Go to `localhost:3000` to access your local instance.

