# Sivujen toiminnan testaus selaimessa

Selaimen sivujen toiminta kuvattu repositorion sivulla Sivustojen rakenne.





python manage.py check --deploy

python manage.py collectstatic

gunicorn tilavaraus.wsgi:application