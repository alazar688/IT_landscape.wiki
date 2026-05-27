een image is het resutaat van een dockerfiile

een dockerfile is een tekstbestand waar een aplicaties en hun dependencies inzit.

een dockercompose is een tool waarmee je meerdere containers teglijk kunt beheren via 1 YAML-configuratiebestand. dit is handig omdat aplictaties meerdere containers teglijk gebruiken. elke container in een docker compose heet een service en de verzameling van al die services heet een stack.
((
Docker Compose maakt het gemakkelijk om de configuratie van je applicatie te definiëren en te beheren met behulp van een eenvoudige YAML-syntax. Voor lokale ontwikkeling is Docker Compose ook heel sterk: het maakt het gemakkelijk om je applicatie lokaal te ontwikkelen en te testen door alle benodigde services in containers uit te voeren. Docker Compose maakt het ook gemakkelijk om je applicatie te implementeren op elke Docker-compatibele omgeving, of het nu gaat om lokale ontwikkelmachines, staging- of test-omgevingen of productieclusters.
))








wat is docker bekonpt?
het is een platform voor het bouwen, delen en uitvoeren van containers. en containers zijn images die draaien en geisoleerd zijn. 

waarom word het gebruikt?
docker word gebruikt voor verschillende redenen. het zorgt ervoor dat je aplicaties kan gebruiken op verschillende apparaten door images te delen. docker is gebruikt ook minder van de computer dan een virtual machine.

Historische context/ geschiedenis van docker?()

huidige toepassingen?()

Stap-voor-stap handleiding voor de installatie van Docker met screenshots?()


Basiscommando’s (adhv eigen terminal) 
-De essentiële Dockercommando's
1) docker build –t getting-started .
deze comando maakt een image, de naam van de image is getting-started en '.' is de locatie van de dockerfile waarvan je een iamge wil van maken (in dit geval is dat de huidige map)
2) docker ps
dit geeft je een overzicht van alle containers die runnen(dit gebruik je als je een container_id wil weten)
3) docker ps –all
dit geeft je een overzicht van alle container (dus ook de gene die niet runnen)
4) docker stop <container_id>
dit stopt de container met die id
5) docker rm <container_id> 
dit verwijderd de container met die id (maar de container mag niet draaien)
6) docker rm –f <container_id>
dit stopt en verwijderd de container
((
docker push <username>/<image_name> = upload jouw image naar Docker Hub
docker pull = download een image van Docker Hub naar je computer
docker search <image_name> = dit zoekt voor image op dockerhub maar het dauwload het niet
docker run = start een container
))
7) docker login –u <username>
hiermee Log je in op Dockerhub 
<img width="714" height="63" alt="Schermafbeelding 2025-11-04 131715" src="https://github.com/user-attachments/assets/08a1e19b-e097-4bc2-941e-366021e4ee46" />

8) docker exec <container_id> cat /file.txt
'docker exec' zorgt ervoor dat je kan werken in een container door comandos te gebruiken dus deze comando toont de inhoud van file.txt dat zich bevind in de container
9) docker volume create <volume_name>
dit maakt een volume 
10) docker images
dit toon al je lokale images
11) docker run -p <host_port>:<container_port> <image_name>
dit runt een container en je kunt in een browser via de host_port je container bekijken

-Uitleg wat ze doen, welke opties ze hebben, ...
hetzelfde als bovenstaande
-Voorbeeldgebruik zelf getype in terminal via screenshot
internet 

Dockerfile
-Duidelijke uitleg wat een Dockerfile is
een Dockerfile is 
-voorbeeld van een Dockerfile met een duidelijke uitleg van elke regel
internet moet overeen komen dia 19/25

Docker Compose
-Uitgebreide uitleg van wat Docker Compose is en waarvoor het gebruikt wordt
-Voorbeeld van een Docker Compose bestand, met uitleg wat er aangemaakt wordt.(())

