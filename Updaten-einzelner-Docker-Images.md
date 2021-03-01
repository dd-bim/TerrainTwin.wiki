Updaten direkt auf dem Server

`sudo docker images` / `sudo docker image ls` -> listet alle Images

sudo docker inspect <image_id> -> für detailierte Informationen

sudo docker ps ->listet alle laufenden Container

sudo docker stop <container_id> -> bestimmten Container stoppen

sudo docker rm <container_id> -> entfernt Container

sudo docker rmi <image_id> -> entfernt Image

sudo docker pull <image_name:image_tag> -> neues Image mit bestimmtem Tag von Docker Hub laden

sudo docker run <image_name:image_tag> -> Container starten

sudo nano docker-compose.yml / docker-compose.extra.yml -> bearbeiten der .yml-Dateien auf dem Server (Updaten des jeweiligen Docker Image Tags)
Strg+O zum speichern

sudo docker run -p 5433:80 -e 'PGADMIN_DEFAULT_EMAIL=postmaster@example.com' -e 'PGADMIN_DEFAULT_PASSWORD=changeme' -d dpage/pgadmin4:5.0  -> löscht alle Nutzer
