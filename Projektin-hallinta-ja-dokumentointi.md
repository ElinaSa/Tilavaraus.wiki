# Versionhallinta
- GitHub
- GitHub Desktop

# API
Ohjelmointirajapintana on käytössä Djangon REST Framework.
 
Framework on asennettu syöttämällä VS Coden terminaaliin komento `pip install djangorestframework`, minkä jälkeen `settings.py`-tiedoston `INSTALLED_APPS`-osioon on lisätty `rest_framework`.

# Dokumentaatio
- GitHub Wiki-sivut
- README.md projektin tärkeimmille ohjeille
- API-dokumentaatioon käytetään kirjastoa `drf-yasg`.

## Asennetut kirjastot

Riippuvuudet on tallennettu ohjelman `requirements.txt` -tiedostoon. Djangon ja muiden kirjastojen riippuvuudet voi luoda tai päivittää requirements.txt tiedostoon terminaalissa komennolla `python -m pip freeze > requirements.txt`

| kirjasto | selite | mahdollistaa | 
|---|---|---|
asgiref | Djangon käyttämä ASGI-apukirjasto, ASGI =  Asynchronous Server Gateway Interface | asynkroniset näkymät, WebSocket-yhteydet, modernit palvelimet
Django | Itse Django-framework | URL-reititys, näkymät,  admin-paneeli, autentikointi, template, ORM tietokantakerros 
djangorestframework | Django REST Framework (DRF) | REST API -rajapinnat (API endpoint, JSON-vastaukset, serializerit, API-autentikointi, tokenit, ViewSetit, Swagger/OpenAPI-tuki)
drf-yasg | Django REST Framework - Yet Another Swagger Generator | Automatisoi API-dokumentaation luomisen Django REST Framework-projekteissa
gunicorn | Pythonin WSGI (Web Server Gateway Interface) verkkopalvelin | toimii siltana web-palvelimen ja Python-sovelluksen esim. Djangon välillä, vakaa ja suorituskykyinen tuotantokäytössä
pipdeptree | riippuvuuspuu | Näyttää projektin kirjastojen riippuvuusketjun terminaalissa
psycopg2-binary | PostgreSQL-ajuri Pythonille, joka sisältää valmiiksi käännetyt binäärit |  Yhdistää Djangon ja PostgreSQL-tietokannan
python-dotenv | lukee `.env`-tiedoston ympäristömuuttujat | salasanojen, API-avainten yms. kriittisen datan turvallinen käyttö
sqlparse | Djangon sisäisesti käyttämä SQL-kyselyiden parseri ja formatteri | SQL-kyselyiden muotoilu, debuggaus, migraatiot
tzdata | aikavyöhyketiedot | käsittelee päivämääriä ja kellonaikoja, oikeat timezone-tiedot
whitenoise | Python-kirjasto staattisten tietojen tarjoamiseen tuotantopalvelimella |  kuvien ja CSS- tiedostojen toimiminen tuotannossa

Useimmat kirjastot asennetaan Visual Studio Coden terminaalissa komennolla `pip install kirjaston_nimi`.

Osaa kirjastoista ei asenneta erikseen, vaan ne tulevat jonkin asennetun kirjaston mukana. Riippuvuudet voi tarkistaa tajamalla komennon `pipdeptree`, jolloin saa terminaaliin näkyviin riippuvuuspuun.

```
drf-yasg==1.21.15
├── Django [required: >=4.0, installed: 5.2.1]
│   ├── asgiref [required: >=3.8.1, installed: 3.8.1]
│   ├── sqlparse [required: >=0.3.1, installed: 0.5.3]
│   └── tzdata [required: Any, installed: 2025.2]
├── djangorestframework [required: >=3.13, installed: 3.16.0]
│   └── Django [required: >=4.2, installed: 5.2.1]
│       ├── asgiref [required: >=3.8.1, installed: 3.8.1]
│       ├── sqlparse [required: >=0.3.1, installed: 0.5.3]
│       └── tzdata [required: Any, installed: 2025.2]
├── inflection [required: >=0.3.1, installed: 0.5.1]
├── packaging [required: >=21.0, installed: 26.2]
├── pytz [required: >=2021.1, installed: 2026.2]
├── PyYAML [required: >=5.1, installed: 6.0.3]
└── uritemplate [required: >=3.0.0, installed: 4.2.0]
gunicorn==26.0.0
└── packaging [required: Any, installed: 26.2]
pip==26.1.1
pipdeptree==2.35.3
└── packaging [required: >=26, installed: 26.2]
psycopg2-binary==2.9.11
python-dotenv==1.2.1
whitenoise==6.12.0

```


## Sisäinen dokumentaatio
Tässä projektissa sisäiseen dokumentaatioon on käytetty ainoastaan kommentointia. Hyviä tapoja dokumentointiin olisivat myös Pythonin `docstrings` koodissa ja Djangon `help_text` lomakkeissa.


# Työkalut 
Työn seurannan apuna ovat `GitHub`in `Issues` ja `Visual Studio Code`n laajennus `Todo Tree`.

