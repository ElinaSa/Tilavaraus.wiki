# Käyttäjähallinta

Django tarjoaa sisäänrakennetun käyttäjähallinnan.

Mieti, miten hyödynnät sitä:
- opiskelijat voivat varata tiloja
- adminit voivat lisätä uusia tiloja ja muokata varauksia

Ryhmät ja käyttöoikeudet:
- `@login_required`-varmennukset
- eri näkymät eri käyttäjärooleille

## Käyttäjäryhmien suunnittelua

•	Varauksia voivat tehdä vain rekisteröityneet käyttäjät. 

•	Rekisteröityneet opiskelijat voivat tehdä varauksia, muokata omia varauksiaan ja perua oman varauksensa. Opiskelijat voivat nähdä varauskalenterista onko tila vapaa vai varattavissa, mutta eivät muiden varaajien tietoja. 

•	Henkilöt, joille on määritelty admin-oikeudet, voivat muokata kaikkia varauksia, tehdä tai poistaa niitä muiden puolesta sekä lisätä käyttäjiä ja tiloja sekä poistaa käyttäjiä rekisteristä. Adminit voivat nähdä kaikkien varausten kaikki tiedot.


