# Ubuntu 14.04

Na http://docs.docker.com/installation/ vpravo v zalozkach Install > Docker Engine > Linux > Ubuntu.

Spust prikaz:
> curl -sSL https://get.docker.com/ | sh

Po uspesne instalaci, spust docker service:
> sudo service docker start

A otestuj spravnost instalace prikazem, ktery vypise hlasku, ze vse probehlo spravne:
> sudo docker run hello-world

# Nainstalovat nas image

Rozbal nekam ze stranek predmetu docker-demo.zip. Jdi do rozbaleneho adresare a spust prikaz:
> sudo docker build -t iss-app .

ktery stahne image a pojmenuje ho "iss-app". Jmeno je volitelne.

Spust aplikaci prikazem:
> sudo docker run -d -p 8080:8080 iss-app
