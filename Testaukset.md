# Sivujen toiminnan testaus selaimessa

Selaimen sivujen toiminta kuvattu reposition sivulla 

python manage.py check --deploy

python manage.py collectstatic

gunicorn tilavaraus.wsgi:application