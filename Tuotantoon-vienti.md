# Valmistelut Renderiä varten

## Lista asennettavista kirjastoista

Render-alusta vaatii Django-projektilta `requirements.txt`-tiedoston. Tiedosto asennetaan ja päivitetään komennolla `python -m pip freeze > requirements.txt`.

## Käännöskomennot (Build Command)

`build.sh` on projektin juurikansioon tehtävä skriptitiedosto, joka automatisoi ohjelman kääntämisen lähdekoodista suoritettavaksi ohjelmaksi ja valmistelee sen asennusta tai jakelua varten.  Tiedosto sisältää sarjan komentorivikehotteita, jotka suoritetaan peräkkäin. Usein sen avulla asennetaan riippuvuudet, ajetaan tietokantamigraatiot ja kerätään staattiset tiedostot. 

Esimerkki build.sh-tiedoston sisällöstä: 
```
#!/usr/bin/env bash
# Lopeta skriptin suoritus heti, jos jokin komento epäonnistuu
set -o errexit

# 1. Päivitetään pip ja asennetaan riippuvuudet
pip install --upgrade pip
pip install -r requirements.txt

# 2. Kerätään staattiset tiedostot (esim. WhiteNoiselle)
python manage.py collectstatic --no-input

# 3. Ajetaan tietokantamigraatiot Renderin PostgreSQL-tietokantaan
python manage.py migrate

```

Linux-ympäristössä skriptille on annettava suoritusoikeudet, jotta Render voi ajaa skriptin. Tämä tehdään projektin juurikansiossa komennolla `chmod +x build.sh` ennen koodin vientiä GitHubiin.

Windows-ympäristössä komentoa ei voi tuollaisenaan ajaa, mutta Git huomaa oikeudet kun commit ja push on tehtynä.

Build.sh-tiedosto ei kuitenkaan ole välttämätön, jos manuaalisesti luodut staattiset tiedostot pushataan suoraan Git-repositorioon ja tietokantamigraatiot ajetaan Renderin hallintapaneelin Shell-välilehdeltä käsin heti julkaisun jälkeen ja aina tietokantarakenteen muuttuessa.
 
### Staattiset tiedostot manuaalisesti 

Komento `python manage.py collectstatic` luo uuden `staticfiles`-kansion ja kopioi tähän yhteen keskitettyyn kansioon kaikki eri sovelluskansioissa olevat Django-projektin staattiset tiedostot, kuten SCC-tyylit, JavaScript-tiedostot ja kuvat. 

Mahdollisia virheitä:

* STATIC_ROOT puuttuu
* static-polut väärin
* WhiteNoise väärin asetettu

## WSGI-palvelin
Djangon oma kehityspalvelin ei sovi tuotantoon. `gunicorn`

## Käynnistyskomento (Start Command)
`gunicorn tilavaraus.wsgi:application` ei toimi Windowsilla, tämä kirjataan vain Renderiin käynnistyskomennoksi.
Windows-ympäristössä Visual Studio Coden terminaalissa käytetään edelleen komentoa `python manage.py runserver`.

## Asetusten päivitys

`settings.py`-tiedoston ja `.env`-tiedoston ALLOWED_HOSTS on päivitettävä lisäämällä listaan Render-osoite.

Tuotannossa on oltava `.env`-tiedostossa `DEBUG = False`.

## Ympäristomuuttujat

Tietoturvan takia on välttämätöntä, että tietokantayhteydet luetaan ympäristömuuttujista, eivätkä ole suoraan luettavissa `settings.py`-tiedostossa.

Apuna voi käyttää `dj_database_url` kirjastoa, jolloin tiedot on kirjattuna yhteen ympäristömuuttujaan esim. `DATABASE_URL`.

Tässä projektissa tietokannan tiedot on tallennettu omina ympäristömuuttujinaan `.env`-tiedostoon ja `settings.py`-tiedostossa ne on määritelty `DATABASES`-sanakirjana hakemaan tiedot `.env`istä.
```python
DATABASES = {
    'default': {
       
        'ENGINE': os.getenv('DB_ENGINE'),
        'NAME' : os.getenv('DB_NAME'),
        'USER' : os.getenv('DB_USER'),
        'PASSWORD' : os.getenv('DB_PASSWORD'),
        'HOST' : os.getenv('DB_HOST'),
        'PORT' : os.getenv('DB_PORT'), 
    }
}
```
Ohjelmakoodin ympäristömuuttujat päivitetään Renderin tietokannan luonnin jälkeen vastaamaan sen antamia tietoja.

## Asetusten tarkistus

Terminaalin komennolla `python manage.py check --deploy` varmistetaan, että tuotantoympäristön (production) asetukset (settings) ovat kunnossa ja ettei projekti vuoda arkaluontoisia tietoja tai altistu hyökkäyksille. Asetuksista tarkemmin repositorion osiossa Testaukset.

## YAML-tiedosto 

Hyvä tapa viedä asetukset ja ympäristömuuttujat Renderiin on luoda `render.yaml`-tiedosto (Render Blueprints). Tiedosto helpottaa palvelunhallintaa, koska siinä määritellään yhdellä kertaa sekä Django-sovellus, PostgresSQL-tietokanta, ympäristömuuttujat että build-komennot. Asetukset pysyvät tallessa Git-versiossa.

Pienissä projekteissa, kuten tämä, yaml-tiedoston tekeminen ei kuitenkaan ole välttämätöntä, sillä tarvittavat tiedot saa helposti syötettyä suoraan Render Dashboardissa. 

# Renderin käyttöönotto

Render on pilvipalvelu, jonne ohjelmoijat voivat viedä sovelluksensa ja verkkosivunsa julkaistavaksi.
[Render Dashboard](https://render.com/docs/render-dashboard) on verkkokäyttöliittymä, jonka avulla hallitaan [Render](https://render.com/)-pilvipalvelualustan resursseja.

Renderiin kirjautumisen jälkeen siellä on 
luotava projekti
luotava uusi tietokanta ja kopioitava Renderin tietokannalle antamat asetukset sekä projektin että ohjelmakoodin ympäristömuuttujiin.