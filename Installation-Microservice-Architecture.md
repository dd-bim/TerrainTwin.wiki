# Installation Microservice Architecture

- [Docker](https://docs.docker.com/engine/install/) und [Docker-Compose](https://docs.docker.com/compose/install/) installieren

## Installation auf Linux Server (händisch)

- Installationsordner erstellen (z.B. /var/opt/microservices)
- `docker-compose.yml` in Ordner kopieren 
- `volumes`-Ordner mit Config-Dateien für Microservices kopieren
- `.env`-Datei mit Zugangsdaten anlegen
- Container starten:
```schell script
$ docker-compose up -d
```

## Installation auf Linux Server (von GitLab)
### Projekt auf Server klonen

````bash
$ cd /var/opt
$ git clone https://kis5.geoinformation.htw-dresden.de/gitlab/clemen/terraintwin
$ cd terraintwin
````

### Konfiguration einrichten

````bash
$ cp .env.example .env
$ nano .env
````

### Docker-Stack starten

````bash
$ docker-compose up -d
````

## Installation lokal auf Windows