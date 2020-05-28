### Tarkoitus: 

Asennetaan Windows 10-virtuaalikoneen päälle Docker-virtualisointialusta, jonka palveluksi, kontiksi, laitetaan Apache-web-palvelin.

# Käyttöjärjestelmä

Windows 10 64-bit, Enterprise, VMwaressa

Käyttäjätunnus: Marko

Salasana: Q2werty

VM-Tools asennettu.

## Kytketään Hyper-V päälle Docker:ia varten

### PowerShell (ajetaan Administrator:ina):

```
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All
```

...ja käynnistetään kone uudelleen.

# Docker-asennus

Aloitetaan sivustoilta

```
https://docs.docker.com/docker-for-windows/install/
```

Ladataan ja asennetaan asennuspaketti Docker Desktop (2.3.0.3) Docker Hub:ista.


--- käynnistetään kone uudelleen.


***


**HUOM! ENNEN Docker:in käynnistystä TARKASTA VMWaren asetukset virtuaalikoneelle.**

Muistia tarvitaan: **VÄHINTÄÄN 6Gb**

Proccessors-osiosta **PITÄÄ** tarkastaa virtualisointi-asetukset: 

Virtualization Engine-kohdan **kaikki rastit PÄÄLLE** ensin, jos ei ole. Näiden asetusten muuttaminen vaatii että kyseinen virtuaalikone on suljettuna.


***

Jatketaan avautuvall tutoriaalilla. 

Ensin asennetaan "Git". Ensimmäinen osio ei välttämätttä toimi vieressä olevalla Powershellillä joten ikkunassa oleva komento on ajettu Git Bash:illa ja seuraava vaihe (2) normaalisti vieressä olevalla Powershell-ikkunassa. 3. vaihe ajaa automaattisesti ja

4. vaiheen komento ajetaan PowerShellissä

```
docker run -dp 80:80 docker/getting-started
```

Näin on saatu Dockerin esimerkki-kontti käynnistettyä ja todetaan että Docker ja kontti toimii ok.

Sitten varsinaiseen asiaan, eli etsitään

# Apache (hhtpd)-kontti Docker.hub:ista

Kopiidaan sieltä työpöydälle komento 

```
docker pull httpd
```

Avataan PowerShell (varoiksi Administratorina) ja ajetaan em. komento siellä. Tehdään ilman Docker-tiedostoa.

```
$ docker run -dit --name my-apache-app -p 8080:80 -v "$PWD":/usr/local/apache2/htdocs/ httpd:2.4
```



