# Peruskäyttöjärjestelmän asennus
Käyttöjärjestelmänä Debian 10.3. Asennus tehtiin suomeksi, jolloin saatiin maa-asetukset tietokantakäyttöön sopiviksi.

| Asetus | Arvo |
|---|---|
| Host name | DebianWeb |
| Network | firma.intra |
| Super User | root |
| Super User Password | Q2werty |
| User Full Name | Marko Muuro |
| User Name | markom |
| User Password | Q2werty |
| Desktop Environment | KDE Plasma | 
|| Gnome | 
|| Mate |

## VMWare Tools
VMWare Tools:in asennus ei onnistu 10.2 versioon, puuttuvien kirjastojen takia. Tästä syystä asennettin Open VM Tools.

```
apt-get update
apt-get install open-vm-tools
```
## Sudoers-ryhmän päivitys
Oma käyttäjätunnus lisättiin super users käyttäjiin

su -l
usermod -aG sudo käyttäjätunnus

# EDB PostgreSQL
Koneeseen asennettiin PostgreSQL, versio 11 jakelun virallisesta repositoriosta.

```
apt-get update
apt-get install postgresql-11
```


## Pääkäyttäjän salasana-määritys
Asennus EI luo pääkäyttäjälle salasanaa. Se määritellään seuraavasti:

```
su
su - postgres
psql -c "alter user postgres with password 'Q2werty'"
ALTER ROLE
```
Asennushakemisto
```
Tietokantapalvelin: /usr/share/posgrersql/11/
Asetukset: etc/
```
## Tehty muutokset tiedostoon pg_hba.conf kansiossa etc/posgresql/11/main/
Lisätty rivit loppuun:
```
"# Allow LAN connections to all databases"
"host   all    all   192.168.222.0/24   md5"
```
Jakelun versiossa ainoastaan loopback-osoite on käytössä, siksi lisätty rivitiedoston "postgresql.conf" kohtaan "Connections and Authentication", jolla otetaan verkkokortti käyttöön:
```
listen_addresses = '*'
```
## pgAdmin 4 pääkäyttäjätyökalu
Pääkäyttötoimia varten koneeseen asennettiin PgAdmin 4 ja Apache 2 web-palvelin.
Asennuksessa otetaan käyttöön erillinen repositorio ja siihen liittyvät salausavaimet:

```
apt-get install curl ca-certificates gnupg
curl https://www.postgresql.org/media/keys/ACCC4CF8.asc | apt-key add -
```

Muokataan pgdg.list-tiedostoa komennolla
```
nano /etc/apt/sources.list.d/pgdg.list
```

Lisätään seuraava rivi, tallenetaan ja suljetaan:

```
deb http://apt.postgresql.org/pub/repos/apt/ buster-pgdg main
```
Pakollinen päivitys, web-palvelimen ja pääkäyttötyökalun asennus käynnistetään:
``` 
apt-get update
apt-get install pgadmin4  pgadmin4-apache2
```
## PostGIS-paikkatietolaajennus
Paikkatietojen ja funktioiden käyttö edellyttää PostGIS-laajennuksen asentamisen.
```
sudo apt update
sudo apt install postgis postgresql-11-postgis-2.5
```