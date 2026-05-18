# Kehitysympäristön määrittely


[Visual Studio Coden asennus](https://code.visualstudio.com/)

[Python extensions-plugin Visual Studio Codeen](https://marketplace.visualstudio.com/items?itemName=ms-python.python) 

[Pythonin asennus ](https://www.python.org/downloads/)

## Django-projektin käynnistys

Python-laajennusten asennustyökalu `pip` asennetaan tai päivitetään terminaalissa komennolla `python -m pip install --upgrade pip`.

Django asennetaan komennolla `python -m pip install django`.

Django-projektin pohja luodaan komennolla `django-admin startproject projektin_nimi`. Tämä generoi kansioon projektin minimisisällön, jota muokkaamalla pääsee rakentamaan omaa sovellusta.


## Virtuaaliympäristö

Virtuaalinen ympäristö  luodaan  ja aktivoidaan komennolla 
Selkeä tapa virtuaaliympäristön (`venv`) luomiseen on käynnistää CMD/komentorivi, siirtyä siellä `cd`-komennon avulla haluamaansa kansioon ja luoda virtuaalinen ympäristö komennolla `py -3 venv .venv`. 

Riittää, että ympäristön luo projektiin kerran, mutta aktivointi on syytä suorittaa tai tarkistaa aina ohjelmointiympäristön avaamisen yhteydessä. Aktivointi tapahtuu komentorivikehotteella `.venv\scripts\activate`. Tämän jälkeen komentorivillä voi käynnistää `Visual Studio Code`n komennolla `code .`


## Ympäristömuuttujien tallentaminen

Arkaluontoisten tietojen, kuten salasanojen, tietokantayhteyksien ja API-avainten, tallentamiseksi on luotu `.env`-tiedosto projektin juurihakemistoon ja `settings.py`-tiedoston asetukset on määritelty lukemaan nämä muuttujat `.env`istä.

`.env`-tiedostoa ei koskaan viedä versionhallintaan, vaan se on lisättävä `.gitignore`-tiedoston listaukseen.

## Versionhallinta

- GitHub
- GitHub Desktop

Kehitysvaiheessa käytetään `development`-haaraa, jolloin toimintoja pystyy kokeilemaan suoraan paikallisessa selaimessa `localhost`.

Tuotantoon mennessä käytössä on `main`-haara, johon on tehty tarvittavat asetusten muutokset ja huomioitu tietoturvallisuus paremmin.

## Django Rest Framework

Käyttöönotto tapahtuu komennolla `pip install djangorestframework`
