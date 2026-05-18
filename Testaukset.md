# Sivujen toiminnan testaus selaimessa

Selaimen sivujen toiminta kuvattu repositorion sivulla Sivustojen rakenne.

# Tietoturvan ja suorituskyvyn tarkistukset

Terminaalin komennolla `python manage.py check --deploy` varmistetaan, että tuotantoympäristön (production) asetukset (settings) ovat kunnossa ja ettei projekti vuoda arkaluontoisia tietoja tai altistu hyökkäyksille. Komento tarkistaa seuraavat asiat:

## Tietoturva ja salaiset tiedot

****Onko `DEBUG`-asetus pois päältä?****

Tuotantoon mennessä Debugin on oltava `.env`-tiedostossa `false`. `Settings.py`-tiedostossa asetus on: ```DEBUG = os.getenv('DEBUG','False')=='True'```

****Onko `SECRET_KEY` asianmukaisesti suojattu?****

Avain ei saa olla liian heikko eli liian lyhyt tai liian yksinkertainen. Myöskään se ei saisi alkaa `django-insecure-`, sillä se osoittaa että Django on luonut sen automaattisesti. Avaimen tulisi olla pitkä ja satunnainen arvo, mielellään vähintään 50 merkkiä ja ainakin 5 yksilöllistä merkkiä.
## Evästeet ja HTTPS
****Onko evästeiden suojaus otettu käyttöön?****


python manage.py collectstatic

gunicorn tilavaraus.wsgi:application