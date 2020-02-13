# Peruskäyttöjärjestelmän asennus
Käyttöjärjestelmänä Debian 10.2. Asennus tehtiin suomeksi, jolloin saatiin maa-asetukset tietokantakäyttöön sopiviksi.

| Asetus | Arvo |
|---|---|
| Host name | postgres |
| Network | firma.intra |
| Super User | root |
| Super User Password | Q2werty |
| User Full Name | Marko Muuro |
| User Name | markom |
| User Password | Q2werty |
| Desktop Environment | KDE Plasma |

## VMWare Tools
VMWare Tools:in asennus ei onnistu 10.2 versioon, puuttuvien kirjastojen takia. Tästä syystä asennettin Open VM Tools.

```
apt-get update
apt-get install open-vm-tools
```
# EDB PostgreSQL
Koneeseen asennettiin PostgreSQL, versio 11 jakelun virallisesta repositoriosta.

```
apt-get install postgresql-11
```

