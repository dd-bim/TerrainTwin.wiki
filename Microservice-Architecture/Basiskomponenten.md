# Basiskomponenten

Unter dem Begriff Basiskomponenten werden alle Container zusammengefasst, die zur Speicherung persistenter Daten benötigt werden. 
Zusätzlich kann pgAdmin als graphische Schnittstelle zum Verwalten der Postgres-Datenbank gestartet werden.

### GraphDB (`:7200`)

```shell script
$ docker-compose -f docker-compose.databases.yml up -d graphdb
```

### MinIO (`:9000`)

```shell script
$ docker-compose -f docker-compose.databases.yml up -d minio
```

### PostgreSQL + PostGIS (`:5432`)

```shell script
# Service starten
$ docker-compose -f docker-compose.databases.yml up -d postgres

# Zugriff via psql-Client
$ docker-compose exec postgres psql -U postgres
```

### pgAdmin (`:5433`)

Eine einfache Administrationsoberfläche für PostgreSQL und PostGIS. Die Anwendung
wird seit Version 4 auch als Service ausgeführt und kann so eingebunden werden.
Die Login-Daten werden ebenfalls über `.env` konfiguriert. Nach dem Login können
beliebige Datenbankinstanzen angesprochen werden.

````shell script
$ docker-compose -f docker-compose.databases.yml up -d pgadmin  
````