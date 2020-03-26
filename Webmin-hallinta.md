# Palvelimen hallintatyökalu

Koneeseen asennettiin Webmin-pääkäyttötyökalu.

## APT-asennus

Asennusohje löytyy [täältä](http://www.webmin.com/deb.html),

Ohjelmisto kuuntelee TCP-porttia 10000. Liikenne tapahtuu HTTPS-protokaollalla.

Huom! lisätty nano:lla kommentti ja rivi `sources.list` -tiedostoon hakemistossa /etc/apt/sources.list.

```
deb https://download.webmin.com/download/repository sarge contrib
```