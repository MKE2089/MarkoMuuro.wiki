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

