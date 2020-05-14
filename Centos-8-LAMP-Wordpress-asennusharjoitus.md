# Käyttöjärjestelmä
Centos 8 64-bit, VMwaressa

Muisti: 2Gb

Prosessorit: 2, säikeitä 2

Levytila: 20Gb  

Kieli ja näppäimistö: Suomi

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

### Apachen tila ja käynnistys

```
systemctl status httpd
systemctl start httpd
```

Lisätään Apache järjestelmän käynnistykseen:

```
systemctl enable httpd
```

