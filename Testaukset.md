# Kehitysvaiheen toimintatestit

## Sivujen toiminnan testaus selaimessa

Selaimen sivujen toiminta kuvattu repositorion sivulla Sivustojen rakenne.


## API-testaus: REST Frameworkin toiminta selaimessa 

****Varattavien tilojen listaus****

<img width="637" height="537" alt="image" src="https://github.com/user-attachments/assets/9f5dd067-0267-4efa-8fa2-a8a74a67da08" />

****Varausten listaus****

<img width="660" height="959" alt="image" src="https://github.com/user-attachments/assets/74ae872b-df47-4b17-8c74-6b61188802b4" />


Pitkän varausten listauksen jälkeen samassa näkymässä myös: 


<img width="1177" height="575" alt="image" src="https://github.com/user-attachments/assets/b71712ad-23c4-40fc-bac8-f4c942aac4e4" />

****Tietyn varauksen tiedot****

<img width="1313" height="899" alt="image" src="https://github.com/user-attachments/assets/d4096bdc-3eb7-4b0f-b8bb-d7aa73b79fbf" />


# Tietoturvan ja suorituskyvyn tarkistukset

Terminaalin komennolla `python manage.py check --deploy` varmistetaan, että tuotantoympäristön (production) asetukset (settings) ovat kunnossa ja ettei projekti vuoda arkaluontoisia tietoja tai altistu hyökkäyksille. 

**Esimerkki komennon antamista varoituksista:**

```
WARNINGS:
?: (security.W004) You have not set a value for the SECURE_HSTS_SECONDS setting. If your entire site is served only over SSL, you may want to consider setting a value and enabling HTTP Strict Transport Security. Be sure to read the documentation first; enabling HSTS carelessly can cause serious, irreversible problems.
?: (security.W008) Your SECURE_SSL_REDIRECT setting is not set to True. Unless your site should be available over both SSL and non-SSL connections, you may want to either set this setting True or configure a load balancer or reverse-proxy server to redirect all connections to HTTPS.
?: (security.W009) Your SECRET_KEY has less than 50 characters, less than 5 unique characters, or it's prefixed with 'django-insecure-' indicating that it was generated automatically by Django. Please generate a long and random value, otherwise many of Django's security-critical features will be vulnerable to attack.
?: (security.W012) SESSION_COOKIE_SECURE is not set to True. Using a secure-only session cookie makes it more difficult for network traffic sniffers to hijack user sessions.
?: (security.W016) You have 'django.middleware.csrf.CsrfViewMiddleware' in your MIDDLEWARE, but you have not set CSRF_COOKIE_SECURE to True. Using a secure-only CSRF cookie makes it more difficult for network traffic sniffers to steal the CSRF token.

System check identified 5 issues (0 silenced).
```

## Tietoturva ja salaiset tiedot

****Onko `DEBUG`-asetus pois päältä?****

Tuotantoon mennessä Debugin on oltava `.env`-tiedostossa `false`. `Settings.py`-tiedostossa asetus on: ```DEBUG = os.getenv('DEBUG','False')=='True'```

****Onko `SECRET_KEY` asianmukaisesti suojattu?****

Avain ei saa olla liian heikko eli liian lyhyt tai liian yksinkertainen. Myöskään se ei saisi alkaa `django-insecure-`, sillä se osoittaa että Django on luonut sen automaattisesti. Avaimen tulisi olla pitkä ja satunnainen arvo, mielellään vähintään 50 merkkiä ja ainakin 5 yksilöllistä merkkiä.

## Evästeet ja HTTPS

****Onko evästeiden suojaus otettu käyttöön?****

Suojatun istuntoevästeen käyttö vaikeuttaa verkkoliikenteen nuuskijoiden tekemää käyttäjäistuntojen kaappaamista. `SESSION_COOKIE_SECURE` on asetettava arvoon `True`. Istuntocookie lähetetään vain HTTPS-yhteydessä. 

Vaihtoehtoisesti arvoksi voi kirjoittaa `not DEBUG`, jolloin se ei hankaloita paikallista HTTP-kehitystä.

**Onko lomakkeiden ja muiden lähettävien pyyntöjen suojaus kunnossa?**

`django.middleware.csrf.CsrfViewMiddleware` -tietoturvaohjelmisto suojaa verkkosovellusta `CSRF` (Cross-Site Request Forgery) -hyökkäyksiltä ja varmistaa  että lähetettävät pyynnöt ovat käyttäjän omalta sivustolta eivätkä ulkopuoliselta huijaussivustolta. Jotta suojausta voi käyttää, on asetettava `CSRF_COOKIE_SECURE`n arvoksi `True`.

Myös tähän arvoksi voi Truen sijasta asettaa `not DEBUG`, jolloin se ei hankaloita paikallista HTTP-kehitystä.

**Onko verkkoselain pakotettu käyttämään HTTPS-yhteyttä?**

HSTS (HTTP Strict Transport Security) on tietoturvamekanismi, joka pakottaa selaimen käyttämään suojattua HTTPS-yhteyttä. Tämä estää salakuuntelun ja "man-in-the-middle"-hyökkäykset. HSTS estää tarpeettomat uudelleenohjaukset HTTP-versiosta HTTPS-versioon, mikä nopeuttaa sivuston avaamista.

Esimerkki HSTS:n käyttöönoton asetuksista `settings.py`-tiedostossa:

```python
# Pakottaa HSTS-otsakkeen ja kertoo selaimelle, kuinka kauan (sekunneissa) 
# asetusta muistetaan. Esimerkissä aika on yksi vuosi (31536000 sekuntia).
SECURE_HSTS_SECONDS = 31536000

# Määrittää, että HSTS koskee myös kaikkia mahdollisia aliverkkotunnuksia (esim. www)
SECURE_HSTS_INCLUDE_SUBDOMAINS = True

# Lisää sivustosi HSTS Preload -listalle, joka on verkkoselaimiin kovakoodattu lista.
# Tämä suojaa myös ensimmäisellä vierailukerralla.
SECURE_HSTS_PRELOAD = True

# Ohjaa kaikki HTTP-pyynnöt automaattisesti HTTPS:ksi (vaatii Django SecurityMiddlewaren)
SECURE_SSL_REDIRECT = True

```
⚠️ Ylläolevat asetukset voivat olla päällä vain tuotantoympäristössä (Production)! Paikallisessa kehitysympäristössä (Localhost) ne voivat estää sivuston käytön kehityksen aikana.

Kehitysvaiheessa suositeltu asetus on:
```Python
SECURE_HSTS_SECONDS = 0 if DEBUG else 31536000
```



python manage.py collectstatic

gunicorn tilavaraus.wsgi:application

Testaus Postmanilla tai Djangon sisäisillä työkaluilla