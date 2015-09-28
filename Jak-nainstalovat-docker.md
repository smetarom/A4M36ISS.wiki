# Ubuntu 14.04

Na http://docs.docker.com/installation/ vpravo v zalozkach Install > Docker Engine > Linux > Ubuntu.

Spust prikaz:
> curl -sSL https://get.docker.com/ | sh

Po uspesne instalaci, spust docker service:
> sudo service docker start

A otestuj spravnost instalace prikazem, ktery vypise hlasku, ze vse probehlo spravne:
> sudo docker run hello-world

Docker image je na https://hub.docker.com/r/jpechane/course-sys-int-systems/
> sudo docker run -it -p 9092:9092 -p 8080:8080 -p 8443:8443 jpechane/course-sys-int-systems
