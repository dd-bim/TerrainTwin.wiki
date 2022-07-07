Unter dem Begriff Basiskomponenten werden alle Container zusammengefasst, die zur Speicherung persistenter Daten benötigt werden. 
Zusätzlich kann pgAdmin als graphische Schnittstelle zum Verwalten der Postgres-Datenbank gestartet werden.

### GraphDB (Port:`7200`)

```shell script
$ docker-compose -f docker-compose.databases.yml up -d graphdb
```

### MinIO (Port:`9000`)

```shell script
$ docker-compose -f docker-compose.databases.yml up -d minio
```

### PostgreSQL + PostGIS (Port:`5432`)

```shell script
# Service starten
$ docker-compose -f docker-compose.databases.yml up -d postgres

# Zugriff via psql-Client
$ docker-compose exec postgres psql -U postgres
```

### pgAdmin (Port:`5433`)

Eine einfache Administrationsoberfläche für PostgreSQL und PostGIS. Die Anwendung
wird seit Version 4 auch als Service ausgeführt und kann so eingebunden werden.
Die Login-Daten werden ebenfalls über `.env` konfiguriert. Nach dem Login können
beliebige Datenbankinstanzen angesprochen werden.

````shell script
$ docker-compose -f docker-compose.databases.yml up -d pgadmin  
````

### BIMserver (Port:`9005`)

Auf den BIMserver werden alle IFC Dateien hochgeladen, sodass die API zum Erstellen von Abfragen an das jeweilige BIM-Modell verwendet werden kann.  
Nach dem ersten Starten des Containers muss der BIMserver manuell eingerichtet werde. Das heißt, es muss ein Admin angelegt werden und es müssen die gewünscheten Plugins installiert werden, wofür eine Internetverbindug benötigt wird. Es wird empfohlen, alle vorgeschlagenen Plugins zu installieren.

Für Version 1.5.182 und 1.5.183 (inoffizielle Version 01/22):  
Für eine richtige Anzeige der Ifc Modelle im BIMvie.ws Viewer muss in dessen Oberfläche unter _Server -> Installed Plugin Bundles -> IfcOpenshell-BIMserver-plugin -> IfcOpenShell_ die CommitSha Version auf die aktuelle Version (Stand 03/22: 721fe47) geändert werden. Danach Speichern und den BIMserver neu starten.  
  
https://github.com/opensourceBIM/BIMserver/issues/1207#issuecomment-878117652  
https://github.com/opensourceBIM/BIMserver/issues/1103 

```shell script
$ docker-compose -f docker-compose.databases.yml up -d bimserver
```

Proxy-Einstellungen auf dem Server zum erreichen des BIMserver
```shell script
location /bimserver/ {
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Host $http_host;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";

        proxy_pass http://localhost:9005/;
        }

```
- bimvie.ws ist auf dem Server nur über die `https` / `ssl` Verbindung verfügbar
- `http` verursacht einen WebSocket Error, der mit den genannten Einstellungen nicht behoben wird
  
### GeoServer (Port:`8085`)

```shell script
$ docker-compose -f docker-compose.databases.yml up -d geoserver
```

### datacat stack (Port:`3000`, Datenbank Neo4j Port `7474`)

Erstellung, Verwaltung und Bereitstellungen von Datenkatalogen 

Besteht aus:
- Frontend
- API
- Datenbank Neo4j
- Mailserver (Ports: `2500`, `9080`, `9085`)

```shell script
$ docker-compose -f docker-compose.databases.yml up -d datacat_db datacat_api datacat_web datacat_mail
```
