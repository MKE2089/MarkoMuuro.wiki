# Käyttöjärjestelmä
Centos 8 64-bit, VMwaressa

VMware-Open-Tools asennettu komennolla

```
dnf install open-vm-tools
```

Käyttäjätunnus: markom (pääkäyttäjä)

Salasana: Q2werty

# Apache, MariaDB ja PHP-asennus
Huom: tässä on käytetty seuraavaa ohjetta:
``` 
Linuxhint: How to install Wordpress on CentOS 8 (https://linuxhint.com/install_wordpress_centos8/)

```
Päivitetään DNF pakettien repot

```
dnf makecache
```

## Apache MariaDB PHP kerralla

```
dnf install mariadb mariadb-server httpd \
httpd-tools php php-cli php-json php-gd php-mbstring php-pdo php-xml \
php-mysqlnd php-pecl-zip wget
```

### Apachen ja MariaDB:n tila ja käynnistys

```
systemctl status httpd
systemctl start httpd
```

Lisätään Apache järjestelmän käynnistykseen:

```
systemctl enable httpd
```

Tehdään MariaDB:lle samat...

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

```
cd /var/www
wget https://wordpress.org/latest.tar.gz
```

Puretaan paketti...

```
tar xvzf latest.tar.gz
```

...ja siivotaan samantein paketti pois

```
rm -v latest.tar.gz
```

Vaihdetaan **wordpress**-kansio ja sen sisällön omistajuus ja ryhmä Apachelle

```
chown -Rf apache:apache ./wordpress/
```

Annetaan SELinuxin säädöt

```
semanage fcontext -a -t httpd_sys_rw_content_t \
"/var/www/wordpress(/.*)?"
```

Otetaan SELinuxin muutokset käyttöön

```
restorecon -Rv /var/www/wordpress
```

### Luodaan uusi Apachen konfiguraatiotiedosto **wordpress.conf** Wordpress:ille vi:llä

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

Wordpress on asennettu, seuraavaksi laukaistaan selaimella osoitteessa localhost.
Huom: Portti 80 ei ole oletuksena auki joten "ulkoapäin" pääsy tehdään myöhemmin.

Kun sivu latautuu tehdään, admin-asetukset seuraavilla tiedoilla;


| Kenttä | Asetus |
|------- | ------ |
| Database Name | **wordpress ** |
| Username | **wordpress ** |
| Password | **secret ** |
| Database Host | **localhost ** |
| Table Prefix | **wp_** |

.. ja lopuksi **"Submit"**

Seuraavaksi muita vaihtoehtoja ei ole, joten "Run the Installation". Asennusikkunassa annetaan seuraavat tiedot:

| Kenttä | Asetus |
| ------ | ------ |
| Site Title | **Markon Wordress** |
| Username | **admin** |
| Password | **Q2werty** |
| Confirm password | **Rasti päälle** koska salasana on heikko |
| Your Email | **Valitsemasi sähköpostiosoite** |
| Search Engine Visibilty | **Rasti päälle** (ei välttämättä vaikutusta) |

Lopuksi **"Install Wordpress"** ja jos kaikki on ok saat **"Success"**-sivun josta voi kirjautua sisään.