# Staattiset tiedostot

Komento `python manage.py collectstatic` luo uuden `staticfiles`-kansion ja kopioi tähän yhteen keskitettyyn kansioon kaikki eri sovelluskansioissa olevat Django-projektin staattiset tiedostot, kuten SCC-tyylit, JavaScript-tiedostot ja kuvat. 

Mahdollisia virheitä:

* STATIC_ROOT puuttuu
* static-polut väärin
* WhiteNoise väärin asetettu

