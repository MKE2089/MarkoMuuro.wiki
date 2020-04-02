# Hallintatietokanta

# Roolit

## Excel-käyttäjä
```
-- Role: exceluser
-- DROP ROLE exceluser;

CREATE ROLE exceluser WITH
  LOGIN
  NOSUPERUSER
  INHERIT
  NOCREATEDB
  NOCREATEROLE
  NOREPLICATION
  ENCRYPTED PASSWORD 'Q2werty';

COMMENT ON ROLE exceluser IS 'Käytttäjätunnus Exceliin';
```

## GIS-käyttäjä
```
-- Role: gisuser
-- DROP ROLE gisuser;

CREATE ROLE gisuser WITH
  LOGIN
  NOSUPERUSER
  INHERIT
  CREATEDB
  NOCREATEROLE
  NOREPLICATION
  ENCRYPTED PASSWORD 'Q2werty';

COMMENT ON ROLE gisuser IS 'Paikkatieto-ohjelmille tarkoitettu käyttäjätunnus';
```

# GIS-paikkatietokanta

# Työajanseuranta