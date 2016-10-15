# Docker Essentials

## Manage data in containers

https://docs.docker.com/engine/tutorials/dockervolumes/

> **Mount a host directory as a data volume:**

> In addition to creating a volume using the -v flag you can also mount a directory from your Docker engine’s host into a container.

> `docker run -d -P --name web -v /src/webapp:/opt/webapp training/webapp python app.py`
