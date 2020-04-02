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
```
-- Database: paikkatiedot

-- DROP DATABASE paikkatiedot;

CREATE DATABASE paikkatiedot
    WITH 
    OWNER = postgres
    ENCODING = 'UTF8'
    LC_COLLATE = 'fi_FI.UTF-8'
    LC_CTYPE = 'fi_FI.UTF-8'
    TABLESPACE = pg_default
    CONNECTION LIMIT = -1;

COMMENT ON DATABASE paikkatiedot
    IS 'QGIS-ohjelman tietokanta';

GRANT ALL ON DATABASE paikkatiedot TO postgres;

GRANT TEMPORARY ON DATABASE paikkatiedot TO gisuser;

GRANT TEMPORARY, CONNECT ON DATABASE paikkatiedot TO PUBLIC;
```

## Paikkatietolaajennus
```
-- Extension: postgis

-- DROP EXTENSION postgis;

CREATE EXTENSION postgis
    SCHEMA public
    VERSION "2.5.4";
```

# Työajanseuranta
```
-- Database: tyoajanseuranta

-- DROP DATABASE tyoajanseuranta;

CREATE DATABASE tyoajanseuranta
    WITH 
    OWNER = postgres
    ENCODING = 'UTF8'
    LC_COLLATE = 'fi_FI.UTF-8'
    LC_CTYPE = 'fi_FI.UTF-8'
    TABLESPACE = pg_default
    CONNECTION LIMIT = -1;

COMMENT ON DATABASE tyoajanseuranta
    IS 'Sovellus mikrotuen työtuntien seuraantaan';
```
## Taulut
### Henkilö
```
-- Table: public.henkilo

-- DROP TABLE public.henkilo;

CREATE TABLE public.henkilo
(
    henkiloid integer NOT NULL DEFAULT nextval('henkilo_henkiloid_seq'::regclass),
    etunimi character varying(20) COLLATE pg_catalog."default" NOT NULL,
    sukunimi character varying(30) COLLATE pg_catalog."default" NOT NULL,
    CONSTRAINT henkilo_pkey PRIMARY KEY (henkiloid)
)
WITH (
    OIDS = FALSE
)
TABLESPACE pg_default;

ALTER TABLE public.henkilo
    OWNER to postgres;

GRANT SELECT ON TABLE public.henkilo TO exceluser;

GRANT ALL ON TABLE public.henkilo TO postgres;
```