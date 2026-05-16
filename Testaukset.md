# Sivujen toiminnan testaus selaimessa

Selaimen sivujen toiminta kuvattu reposition sivulla Sivustojen rakenne.



python manage.py check --deploy

python manage.py collectstatic

gunicorn tilavaraus.wsgi:application