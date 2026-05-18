# Staattiset tiedostot

Komento `python manage.py collectstatic` luo uuden `staticfiles`-kansion ja kopioi tähän yhteen keskitettyyn kansioon kaikki eri sovelluskansioissa olevat Django-projektin staattiset tiedostot, kuten SCC-tyylit, JavaScript-tiedostot ja kuvat. 

Mahdollisia virheitä:

* STATIC_ROOT puuttuu
* static-polut väärin
* WhiteNoise väärin asetettu

# Asetusten tarkistus

Terminaalin komennolla `python manage.py check --deploy` varmistetaan, että tuotantoympäristön (production) asetukset (settings) ovat kunnossa ja ettei projekti vuoda arkaluontoisia tietoja tai altistu hyökkäyksille. Asetuksista tarkemmin repositorion osiossa Testaukset.