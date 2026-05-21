# Lista asennettavista kirjastoista

Render-alusta vaatii Django-projektilta `requirements.txt`-tiedoston. Tiedosto asennetaan ja päivitetään komennolla `python -m pip freeze > requirements.txt`.

# Staattiset tiedostot

Komento `python manage.py collectstatic` luo uuden `staticfiles`-kansion ja kopioi tähän yhteen keskitettyyn kansioon kaikki eri sovelluskansioissa olevat Django-projektin staattiset tiedostot, kuten SCC-tyylit, JavaScript-tiedostot ja kuvat. 

Mahdollisia virheitä:

* STATIC_ROOT puuttuu
* static-polut väärin
* WhiteNoise väärin asetettu

# Asetusten tarkistus

Terminaalin komennolla `python manage.py check --deploy` varmistetaan, että tuotantoympäristön (production) asetukset (settings) ovat kunnossa ja ettei projekti vuoda arkaluontoisia tietoja tai altistu hyökkäyksille. Asetuksista tarkemmin repositorion osiossa Testaukset.

# YAML-tiedosto

Hyvä tapa viedä asetukset ja ympäristömuuttujat Renderiin on luoda render.yaml-tiedosto (Render Blueprints). Tiedosto helpottaa palvelunhallintaa, koska siinä määritellään yhdellä kertaa sekä Django-sovellus, PostgresSQL-tietokanta, ympäristömuuttujat että build-komennot. Asetukset pysyvät tallessa Git-versiossa.

Pienissä projekteissa, kuten tämä, yaml-tiedoston tekeminen ei kuitenkaan ole välttämätöntä, sillä tarvittavat tiedot saa helposti syötettyä suoraan Render Dashboardissa. 

