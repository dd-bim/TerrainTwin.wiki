# Updaten einzelner Docker Images und Container auf dem Server
```shell script
$ sudo docker images / sudo docker image ls
``` 
-> listet alle Images

```shell script
$ sudo docker inspect <image_id> 
``` 
-> für detailierte Informationen eines Images

```shell script
$ sudo docker ps 
``` 
->listet alle laufenden Container

```shell script
$ sudo docker stop <container_id> 
``` 
-> bestimmten Container stoppen

```shell script
$ sudo docker rm <container_id> 
``` 
-> entfernt Container

```shell script
$ sudo docker rmi <image_id> 
``` 
-> entfernt Image

```shell script
$ sudo docker pull <image_name:image_tag> 
``` 
-> neues Image mit bestimmtem Tag von Docker Hub laden

```shell script
$ sudo docker run <image_name:image_tag> 
``` 
-> Container starten

```shell script
$ sudo nano docker-compose.yml / docker-compose.extra.yml 
``` 
-> bearbeiten der .yml-Dateien auf dem Server (Updaten des jeweiligen Docker Image Tags)
, Strg+O zum speichern

