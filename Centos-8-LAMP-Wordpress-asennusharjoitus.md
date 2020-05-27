# Käyttöjärjestelmä
CentOS 8 64-bit, VMwaressa

VMware-Open-Tools asennettu komennolla

```
dnf install open-vm-tools
```

Käyttäjätunnus: markom (pääkäyttäjä)

Salasana: Q2werty

# Apache, MariaDB ja PHP-asennus
Huom! Kaikki asennukset tehdään joko Sudo-oikeuksilla tai root:ina!  Tässä on käytetty seuraavaa ohjetta:
``` 
Linuxhint: 

How to install Wordpress on CentOS 8

https://linuxhint.com/install_wordpress_centos8/

```
Päivitetään DNF-pakettien repot

```
dnf makecache
```

## Asennetaan Apache-MariaDB-PHP 

```
dnf install mariadb mariadb-server httpd \
httpd-tools php php-cli php-json php-gd php-mbstring php-pdo php-xml \
php-mysqlnd php-pecl-zip wget
```

### Apachen ja MariaDB:n tila ja käynnistys
Apache...

```
systemctl status httpd
systemctl start http
systemctl enable httpd
```

ja MariaDB.

```
systemctl status mariadb
systemctl start mariadb
systemctl enable mariadb
```

## Luodaan tietokanta Wordpress:ille
Kirjaudutaan MariaDB:hen

```
mysql -u root -p
```

_Salasanaa ei ole oletuksena asetettu, joten pelkkä **Enter**:in painallus riittää nyt._

Luodaan tietokanta nimellä **wordpress**:

```
CREATE DATABASE wordpress;
```

Luodaan käyttäjä nimellä **wordpress**, kaikilla oikeuksilla ja salasanalla **"secret"** juuri luotuun tietokantaan **wordpress**.

```
GRANT ALL ON wordpress.* TO 'wordpress'@'localhost' IDENTIFIED BY 'secret';
```

Otetaan asetukset käyttöön ja poistutaan MariaDB:stä

```
FLUSH PRIVILEGES;
quit
```

## Wordpress:in lataus ja asennus

Vaihdetaan kansioon www ja haetaan sinne Wordpress:in viimeisin paketti.
```
cd /var/www
wget https://wordpress.org/latest.tar.gz
```

Puretaan paketti ja siivotaan se samantein pois

```
tar xvzf latest.tar.gz
rm -v latest.tar.gz
```

Vaihdetaan **wordpress**-kansio ja sen sisällön omistajuus ja ryhmä Apachelle

```
chown -Rf apache:apache ./wordpress/
```

### Luodaan uusi Apachen konfiguraatiotiedosto **wordpress.conf** Wordpress:ille nanolla tai vi:llä

Lisätään seuraavat rivit:

```
<VirtualHost *:80>
ServerAdmin root@localhost
DocumentRoot /var/www/wordpress
<Directory "/var/www/wordpress">
Options Indexes FollowSymLinks
AllowOverride all
Require all granted
</Directory>
ErrorLog /var/log/httpd/wordpress_error.log
CustomLog /var/log/httpd/wordpress_access.log common
</VirtualHost>
```

Tallenetaan tiedosto ja käynnistetään Apache uusiksi.

```
systemctl restart httpd
```

Wordpress on asennettu, seuraavaksi ensikäynnistys selaimella osoitteessa **localhost**.

Huom: Portti 80 ei ole oletuksena auki, joten  reikä portille 80 puhkotaan myöhemmin asennettavalla firewalld:n GUI:lla. Tehdään tässä ensin admin-asetukset seuraavilla tiedoilla;


| Kenttä | Asetus |
|------- | ------ |
| Database Name | wordpress |
| Username | wordpress |
| Password | secret |
| Database Host | localhost |
| Table Prefix | wp_ |

.. ja lopuksi **"Submit"**

Jatketaan seuraavaksi klikkaamalla **"Run the Installation"**. Asennusikkunassa annetaan seuraavat tiedot:

| Kenttä | Asetus |
| ------ | ------ |
| Site Title | Markon Wordress |
| Username | admin |
| Password | Q2werty |
| Confirm password | Rasti päälle koska salasana on heikko |
| Your Email | Valitsemasi sähköpostiosoite |
| Search Engine Visibilty | Rasti päälle (ei välttämättä vaikutusta) |

Lopuksi **"Install Wordpress"** ja jos kaikki on ok saadaan **"Success"**-sivu, josta voi kirjautua sisään.

# Asennetaan palomuuri, firewalld

## Tehdään portille 80 ja Webmin:iä varten portille 10000 reiät

Avataan firewalld:n graafinen liittymä ja RICH RULES-välilehdellä lisätään uudet säännöt. Koska web-portti 80 ei ole oletuksena auki, sille pitää tehdä reikä.

Portti 80:

| Kenttä | Asetus |
| ------ | ------ |
| Family | IPv4 |
| Prioriteetti | 0 |
| Element| Portti, 80 |
| Toiminto | Hyväksy |
| Kohde | oma ip-alue/24 |

Testataan fyysisen koneen selaimella sivuston toimivuus, "ulkoapäin". Seuraavaksi tarvitaan Webmin:ille pääsy, joten puhkotaan sille samalla istunnolla reikä valmiiksi porttiin 10000.

Portti 10000:
| Kenttä | Asetus |
| ------ | ------ |
| Family | IPv4 |
| Prioriteetti | 0 |
| Element| Portti, 10000 |
| Toiminto | Hyväksy |
| Kohde | oma ip-alue/24 |

Asennetaan hallintatyökalut **Webmin** ja **PHPadmin**.

# Webmin asennus

Huom! Käytetty tätä ohjetta:

```
Linuxize.com

How to Install Webmin on CentOS 8

https://linuxize.com/post/how-to-install-webmin-on-centos-8/
```

### Tehdään uusi repo-tiedosto:

```
nano /etc/yum.repos.d/webmin.repo
```

Lisätään seuraavat rivit, tallennetaan ja suljetaan.

```
[Webmin]
name=Webmin Distribution Neutral
#baseurl=https://download.webmin.com/download/yum
mirrorlist=https://download.webmin.com/download/yum/mirrorlist
enabled=1
```

### Haetaan GPG-avain

```
rpm --import http://www.webmin.com/jcameron-key.asc
```

### Asennetaan Webmin

```
dnf install webmin
```

Testataan vielä että Webmin toimii ok, siis portissa 10000. 

Huom! käytä muodossa: https://xxx.xxx.xxx.xxx:10000

# BIND DNS Server

Bind haettu ja asennettu Webmin:in kautta. Mitään asetuksia ei ole tehty.

# PHPadmin asennus

Käytetty ohje:

Linuxhint:

https://linuxhint.com/install_phpmyadmin_centos8/

Luodaan Apche conf-tiedosto PHPMyAdmin:ille

```
vi /etc/httpd/conf.d/phpmyadmin.conf
```

Lisätään tiedostoon rivi:

```
Alias /phpmyadmin /var/www/phpMyAdmin-5.0.0-all-languages
```
Tallenetaan ja poistutaan. Käynnistetään Apache uudestaan.

```
systemctl restart httpd
```

Siirrytään selaimella osoitteeseen http://locahost/phpmyadmin/

Käyttäjä: root

Salasana: Ei ole

Kun on päästy sisään tehdään salasanan vaihto ja kirjaudutaan uudestaan.