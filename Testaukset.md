# Sivujen toiminnan testaus selaimessa



python manage.py check --deploy

python manage.py collectstatic

gunicorn tilavaraus.wsgi:application