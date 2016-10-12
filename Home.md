Welcome to the Sensor-Project wiki!

Links: 
**Docker**
Alle Container stoppen: docker stop $(docker ps -a -q)
Alle Container löschen: docker rm $(docker ps -a -q)

SSH Ersatz: docker exec -i -t _ContainerID_ /bin/bash #by ID
IP Adresse: docker inspect --format='{{.NetworkSettings.IPAddress}}' _ContainerID_

Cheat Sheet: https://github.com/wsargent/docker-cheat-sheet#containers

NodeMCU Voodoo Pinbelegung:
![](https://cdn.instructables.com/FHC/HNS3/IIXJKTEZ/FHCHNS3IIXJKTEZ.MEDIUM.jpg)
