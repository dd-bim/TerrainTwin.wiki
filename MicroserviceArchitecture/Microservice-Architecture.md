Die Microservice Architektur (MSA) verbindet Programme und Funktionen für das Projekt TerrainTwin und stellt diese einheitlich über eine REST-Schnittstelle bereit. 

- Grundlage für die MSA ist das Spring Boot Framework (Java)
- für die Veröffentlichung der REST-API wird OpenAPI 3 verwendet 
- dieses [Tutorial](https://t2informatik.de/blog/softwareentwicklung/microservices-mit-spring-boot-und-docker-erstellen-teil-1/) wird als Grundlage verwendet

## Aufbau, Funktionsweise und Starten der Microservice Architektur

![Architektur](../images/Architektur.PNG)

### Komponenten
[Discovery/Eureka Server](MicroserviceArchitecture/Discovery-Eureka-Server)  
[Config Server](MicroserviceArchitecture/onfig-Server)   
[Admin Server](MicroserviceArchitecture/Admin-Server)   
[Gateway Service](MicroserviceArchitecture/Gateway-Service)  
[MinIO Upload Service](MicroserviceArchitecture/MinIO-Upload-Service)  
[File Input Handler](MicroserviceArchitecture/File-Input-Handler)  
[Csv2Rdf Converter Service](MicroserviceArchitecture/Csv2Rdf-Converter-Service)  
[Geometry Handler](MicroserviceArchitecture/Geometry-Handler)  
[Dashboard Service](MicroserviceArchitecture/Dashboard-Service) 
[Topology Service](MicroserviceArchitecture/Topology-Service)  
[Scheduler Service](MicroserviceArchitecture/Scheduler-Service)  
[IFCTerrain Service](MicroserviceArchitecture/IFCTerrain-Service)  
[Semantic Connector und Semantic Connector Web](MicroserviceArchitecture/Semantic-Connector)  
[BIMserver Query Service](MicroserviceArchitecture/BIMserver-Query-Service)  
[IfcContour Creator](MicroserviceArchitecture/Ifc-Contour-Creator)  

... to be continued.

Alle Komponeten sind auf [Docker Hub](https://hub.docker.com/search?q=schi11er&type=image) verfügbar.

### allgemeine Ordnerstruktur
  - Komponentenname
    - Dockerfile
    - pom.xml
    - src/main
      - java/com/Microservices
        - ...Application.java
        - connection
        - controller
        - domain/model
        - service
      - resources
        - bootstrap.yml
        - ...

### Funktionsweise Code
- `Application.java` enthält die Main-Class zum starten der Anwendung und die allgemeine API Definition
- `domain/model` enthält Klassen und deren Methoden
- `service` enthält die Funktionalität des Services
- `controller` enthält die REST-Schnittstellen Definitionen sowie teilweise Schnittstellen für Nutzung des Service über eine HTML-Datei im Browser bzw. eine GUI
- `bootstrap.yml` enthält Einstellungen zu Discovery und Config Server
- jede Komponete wir mit der jeweiligen `Application.java` gestartet
- Server werden zuerst gestartet, der Gateway Service zuletzt 
- Services loggen sich im Config Server ein und laden dort befindliche Eigenschaftsdatein, je nach aktivem Profil
- Services registrieren sich mit diesen beim Discovery Server
- Gateway Server stellt durch Routing alle Services über einen Port(`8084`) bereit 
- geroutete API Definitionen der einzelnen Services werden in der `GatewayServiceApplication.java` gesammelt und als gebündelte REST-API bereitgestellt

## REST-API

- wird von jedem Microservice bereitgestellt
- Gateway bündelt die REST-API's
- Interfaces sind zusätzlich verlinkt
- Requests können direkt in API über Button "Try it out" verwendet werden
- für Requests kann Domain bei "Servers" gewählt werden. `http://localhost:port` für lokale Installation ist fest implementiert, andere Domain kann über die Variable `DOMAIN_URL` in der `.env`-Datei hinzugefügt werden

![Gateway-Swagger](../images/Gateway_Swagger.PNG)

## Bereitstellung der Microservice Architektur mittels Docker

- im Root-Verzeichnis der MSA Dockerfile erstellen, welches das Docker Image eines Linux Servers (Alpine) inklusive OpenJDK 15 (Java) enthält (z.B. openjdk:15-jdk-alpine3.12)
- Dockerfile ausführen, um ein Basis-Image zu erstellen (Vorteile: bei Update von Alpine oder OpenJDK muss nur Basis-Image geändert werden, Build-Prozess ist signifikant schneller)
```schell script
$ docker build -t alpine-jdk:base .
```
- zweites Dockerfile mit Maven Image erstellen 
```schell script
$ docker build -f mvn.Dockerfile -t mvn-build:base .
```
- Dockerfiles für jede Komponente der MSA in deren Ordner erstellen:
  1. mit dem `mvn-build:base`-Image wird ein temporäres Image 
      - in diesem wird das Projekt als `JAR`-File verpackt und intern gespeichert
  2. `alpine-jdk:base`-Image dient als Basis für das fertige Image
     - in diese wird die `JAR`-Datei unter /opt/lib kopiert
     - Befehl zum Ausführen der JAR-Datei mit Java
     - Port, über den jeder Container Daten nach außen bereitstellt

```schell script
FROM maven:3.8-openjdk-15-slim as mvn-build
WORKDIR /app/build
COPY ./src ./src
COPY pom.xml .
RUN mvn package -Dmaven.test.skip=true

FROM alpine-jdk:base
COPY --from=mvn-build /app/build/target/*.jar /opt/lib/application.jar
CMD ["java", "-jar", "/opt/lib/application.jar"]
EXPOSE 7204
```

- Erstellen der Images durch Buil der Dockerfiles:
```schell script
$ docker build -t [Image-Name] .
```
- alternativ Build über eine `docker-compose.build.yml`-Datei (funktioniert nur lokal im Projekt):
```schell script
version: '3.8'
services:
    configserver:
        container_name: configserver
        hostname: configserver
        build:
            context: .
        image: schi11er/tt_configserver:latest 
        ...
```
```schell script
$ docker-compose -f docker-compose.build.yml up -d
```
- startet zu jedem Image auch einen Container
- für beliebige Verwendung der Images Upload in den [Docker Hub](https://hub.docker.com/u/schi11er) über:
```schell script
$ docker-compose push
```  
- Beispiel zum herunterladen eines Images von Docker Hub:
```schell script
$ docker pull schi11er/tt_configserver:latest
```
- oder besser über eine `docker-compose.yml`-Datei
- diese regelt: 
  - den Download aller Images von Docker Hub und Start der Container (`image`) 
  - das Verhalten bei Fehlern (`restart`)
  - das Port-Mapping zwischen Container und Außenwelt (`ports`)
  - die Verknüpfung untereinander (`networks`)
  - Abhängikeiten untereinander (`depends_on`)
  - sowie ggf. Verwaltung von Variablen (`environment`)
  - Variablen, z.B. Zugangsdaten, werden in einer `.env`-Datei definiert
```schell script
version: '3.8'
services:
...
    minio-upload-service:
        container_name: minio-upload-service
        image: schi11er/tt_minio-upload-service:latest
        restart: unless-stopped
        ports:
            - 7204:7204
        networks:
            - terraintwin_microservices
        depends_on: 
            - configserver
            - eurekaserver
        environment:
            - minio.url=${MINIO_URL}
            - minio.port=${MINIO_PORT}
            - minio.access_key=${MINIO_ACCESS_KEY}
            - minio.secret_key=${MINIO_SECRET_KEY}

... weitere Container
```
```schell script
$ docker-compose up -d
```

## Volumes-Ordner
- `configs`: enthält Konfigurationsdateien für die einzelnen Container, die zur Laufzeit in die Container gemountet werden, bzw. über den Config-Server bereitgestellt werden
- `logs`: Logfiles der Container werden in diesem Ordner gesammelt