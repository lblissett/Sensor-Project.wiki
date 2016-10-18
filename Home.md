Welcome to the Sensor-Project wiki!

**Shortcut mit Docker:**

1. `git clone https://github.com/lblissett/Sensor-Project`
2. `docker-compose up` in lokalen Gitordner ausführen
3. php-seite läuft auf localhost / phpmyadmin auf localhost:8080 (passwort: root/mypass) 

**Docker**

[Docker Essentials](https://github.com/lblissett/Sensor-Project/wiki/Docker-Essentials)

Alle Container stoppen: `docker stop $(docker ps -a -q)`

Alle Container löschen: `docker rm $(docker ps -a -q)`

SSH Ersatz: `docker exec -i -t ContainerID /bin/bash #by ID`

IP Adresse: `docker inspect --format='{{.NetworkSettings.IPAddress}}' ContainerID`

Cheat Sheet: https://github.com/wsargent/docker-cheat-sheet#containers

**NodeMCU**

NodeMCU Voodoo Pinbelegung:

![](https://cdn.instructables.com/FHC/HNS3/IIXJKTEZ/FHCHNS3IIXJKTEZ.MEDIUM.jpg)
