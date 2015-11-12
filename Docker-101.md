# Jak pracovat s docker

Neco jako git pull. Stahne aktualni image
`docker pull mykogen/iss:v0.1`

## Terminologie
* image = sablona, obraz file systemu
* container = bezici instance image
* Dockerfile = predpis, kterym lze vybuildovat image
* ID = identifikace containeru nebo image. Staci kus hashe nebo primo jmeno

## Uzitecne prikazy
vylistovat bezici containery
`docker ps`

vylistovat zastavene containery
`docker ps -a`

nastartovat zastaveny  container
`docker start <ID>`

nastartovat novy container
`docker run -dit -p 8181:8181 -p 8080:8080 -p 8443:8443 -p 9990:9990 -p 8082:8082 -p 9092:9092  --link CONTAINER_IDENTIFIER:ALIAS --name iss-one-dead mykogen/iss:v0.1 /bin/bash`
nastartuje se container z image mykogen/iss:v0.1 , ktery se bude jmenovat "jmeno". Provede se port forwarding a protoji se s jinym containerem. Zaroven se nastartuje proces bash

nakopirovat data do containeru. Zvlada i slozky
`docker cp source-path containerID:targetpath`

napojit se na container
`docker attach <ID>`

login pro stazeni image
`docker login`

stazeni image
`docker pull mykogen/iss:v0.1`

commitovani zmen
`docker commit -m "add feature" -a "Marek" iss-one-dead mykogen/iss:v0.1`

push do repozitare
`docker push mykogen/iss:v0.1 `