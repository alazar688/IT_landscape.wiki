
```bash

```


een dockercompose is een tool waarmee je meerdere containers teglijk kunt beheren via 1 YAML-configuratiebestand. dit is handig omdat aplictaties meerdere containers teglijk gebruiken. elke container in een docker compose heet een service en de verzameling van al die services heet een stack.
((
Docker Compose maakt het gemakkelijk om de configuratie van je applicatie te definiëren en te beheren met behulp van een eenvoudige YAML-syntax. Voor lokale ontwikkeling is Docker Compose ook heel sterk: het maakt het gemakkelijk om je applicatie lokaal te ontwikkelen en te testen door alle benodigde services in containers uit te voeren. Docker Compose maakt het ook gemakkelijk om je applicatie te implementeren op elke Docker-compatibele omgeving, of het nu gaat om lokale ontwikkelmachines, staging- of test-omgevingen of productieclusters.
))

een image is het resutaat van een dockerfiile






wat is docker bekonpt?
het is een platform voor het bouwen, delen en uitvoeren van containers. en containers zijn images die draaien en geisoleerd zijn. 

waarom word het gebruikt?
docker word gebruikt voor verschillende redenen. het zorgt ervoor dat je aplicaties kan gebruiken op verschillende apparaten door images te delen. docker is gebruikt ook minder van de computer dan een virtual machine.

Historische context/ geschiedenis van docker?()

huidige toepassingen?()

Stap-voor-stap handleiding voor de installatie van Docker met screenshots?()


Basiscommando’s (adhv eigen terminal)
-De essentiële Dockercommando's
```bash
docker build –t getting-started .
```
deze comando maakt een image, de naam van de image is getting-started en '.' is de locatie van de dockerfile waarvan je een iamge wil van maken (in dit geval is dat de huidige map)
```bash
docker ps
```
dit geeft je een overzicht van alle containers die runnen(dit gebruik je als je een container_id wil weten)
```bash
docker ps –all
```
dit geeft je een overzicht van alle container (dus ook de gene die niet runnen)
```bash
docker stop <container_id>
```
dit stopt de container met die id
```bash
docker rm <container_id> 
```
dit verwijderd de container met die id (maar de container mag niet draaien)
```bash
docker rm –f <container_id>
```
dit stopt en verwijderd de container

dit upload jouw image naar Docker Hub
```bash
docker push <username>/<image_name>
```
dit download een image van Docker Hub naar je computer
```bash
docker pull
```
dit zoekt voor image op dockerhub maar het dauwload het niet
```bash
docker search <image_name>
```
dit start een container
```bash
docker run
```
hiermee Log je in op Dockerhub 
```bash
docker login –u <username>
```

'docker exec' zorgt ervoor dat je kan werken in een container door comandos te gebruiken dus deze comando toont de inhoud van file.txt dat zich bevind in de container
```bash
docker exec <container_id> cat /file.txt
```
dit maakt een volume 
```bash
docker volume create <volume_name>
```
dit toon al je lokale images
```bash
docker images
```
dit runt een container en je kunt in een browser via de host_port je container bekijken
```bash
docker run -p <host_port>:<container_port> <image_name>
```



-Voorbeeldgebruik zelf getype in terminal via screenshot()


Dockerfile
-Duidelijke uitleg wat een Dockerfile is
## wat is een dockerfile?
een dockerfile is een tekstbestand waar een aplicaties en hun dependencies(de dingen die je aplicatie nodig heeft om te werken) inzit.
-voorbeeld van een Dockerfile met een duidelijke uitleg van elke regel()



Docker Compose
-Uitgebreide uitleg van wat Docker Compose is en waarvoor het gebruikt wordt
-Voorbeeld van een Docker Compose bestand, met uitleg wat er aangemaakt wordt.()

