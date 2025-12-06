# Projektin tavoite 

Projektin tavoitteena on tehdä Rasekolle immersiohuoneen tilavarausjärjestelmä Django-projektina. Huoneessa on mahdollista uppoutua virtuaalitodellisuuteen ilman monen hankalaksi kokemia virtuaalilaseja tilassa seinillä olevien virtuaalielementtien avulla.
Aluksi on olemassa yksi varattava tila. Järjestelmää suunniteltaessa on huomioitava, että tulevaisuudessa tiloja voi olla useampia.
Järjestelmän käyttäjiä tulevat olemaan Rasekon opiskelijat, opettajat ja hallinnolliset toimijat. Käyttäjien on oltava rekisteröityneitä. Eri käyttäjäryhmille annetaan erilaiset käyttöoikeudet järjestelmään.

# Tehtävä

Tee suunnitelma Django-projektista tilavarausjärjestelmälle, joka mahdollistaa tilojen varaamisen opiskelijoille. Järjestelmää tulisi suunnitella laajennettavaksi niin, että tulevaisuudessa siihen voidaan lisätä muitakin tiloja ja resursseja.

Tehtävänanto:
Mallinnus

Suunnittele tietokantarakenne tilavarausjärjestelmälle. Minimissään siihen pitäisi kuulua:
Käyttäjät (opiskelijat, opettajat, hallinnolliset toimijat)
Tilat (alkuun yksittäisiä tiloja, mutta myöhemmin laajennettavissa muihin tiloihin)
Varaukset (varauksen ajankohta, tila, käyttäjä)
Mieti, miten tietokantarakenne mahdollistaa skaalautuvuuden uusille resursseille.
Käyttöliittymä ja käyttölogiikka

Luo varauslomake, jossa opiskelijat voivat valita tilan, ajankohdan ja tehdä varauksen.
Lisää mahdollisuus perua tai muokata varauksia.
Näytä kalenteri tai lista jo tehdyistä varauksista.
Käyttöoikeudet

Varmista, että vain rekisteröityneet opiskelijat voivat tehdä varauksia.
Mieti mahdollisia käyttöoikeuksia eri käyttäjärooleille (esim. admin voi muokata kaikkia varauksia).
Laajennettavuus

Suunnittele järjestelmä niin, että uusia tiloja ja resursseja voidaan helposti lisätä myöhemmin.
Mieti, pitäisikö järjestelmään lisätä ominaisuuksia, kuten varausten hyväksyntä tai kapasiteettirajoitukset.
Valinnainen lisätehtävä

Mieti, miten API voitaisiin toteuttaa, jotta järjestelmästä saataisiin tietoa ulkopuolisille sovelluksille (esim. mobiilisovellus tai integrointi kampuksen kalenteriin).
Tee alustava suunnitelma sovelluksen rakenteesta, tietokantamalleista ja käyttöliittymän toiminnoista. Voit hyödyntää tehtävän liitteenä olevaa suunnittelupohja.pdf-tiedostoa sen toteuttamisessa. Palauta tehtävään oma suunnitelmasi.