# Tietokantajärjestelmän valinta

Projektin alussa relaatiotietokantana on käytetty SQLiteä, joka on Djangon oletustietokanta. Kehitysvaiheessa tämä helppo ja nopea tiedostopohjainen (db.sqlite3) kirjasto on ollut kätevä vaihtoehto. SQLite ei kuitenkaan kestä suuria käyttäjämääriä, joten se ei sovi tuotantoon, jossa useampi käyttäjä voi olla kirjautuneena samanaikaisesti.

Tuotantotason Django-järjestelmään sopiva tietokannan hallintajärjestelmä on PostgreSQL. Se on vakaa ja suorituskykyinen samanaikaisessa käytössä ja sopii myös mahdolliseen myöhempään skaalaamiseen.

# Käsitemalli

Luonnos käsitemallista

<img width="1004" height="156" alt="image" src="https://github.com/user-attachments/assets/49329e16-e5b8-4832-a938-c4b1f1a4b0d6" />


_1. Versio. Käsitemalli on tehty SQL Power Architect-ohjelmalla_


Käsitemallin kehittäminen:

•	Mietintään vielä taulujen ja kenttien nimeäminen, voi olla tarkoituksen mukaista tehdä englanniksi.
•	Päätettävä onko varaajan avaimena henkilötunnus vai opiskelijanumero. Jos opiskelijanumero, mietittävä mitä avainta käytetään opettajien ym. kohdalla. Opiskelijanumeroa käytettäessä ei henkilötunnusta tarvita lainkaan ohjelmassa Opiskelija -ryhmän tapauksessa.

# Djangon tietokantasuunnittelun vaiheita

## Mallien määrittely
- Python-luokkien periytyminen django.db.models.Model
- tietokantakenttien  määrittely (esim. CharField, IntegerField, DataTimeField)
- suhteet muihin malleihin (ForeignKey, OneToOneField, ManyToManyField)

## Migraatiot
Kun `models.py`-tiedoston malleihin on tehty muutoksia , muutokset siirretään tietokantaan komennolla `python manage.py makemigrations` ja suoritetaan komennolla `python manage.py migrate`. 





