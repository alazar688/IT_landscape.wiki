
# Docker
## wat is Docker beknopt?
het is een platform voor het bouwen, delen en uitvoeren van containers. en containers zijn images die draaien en geïsoleerd zijn. 

## waarom wordt het gebruikt?
Docker wordt gebruikt voor verschillende redenen. het zorgt ervoor dat je applicaties kan gebruiken op verschillende apparaten door images te delen. Docker is ook gebruikt omdat het minder van de computer gebruikt dan een virtual machine.

## geschiedenis van Docker?
Docker werd gemaakt door Solomon Hykes in Frankrijk bij een bedrijf genaamd dotCloud. Docker werd dan gelanceerd in maart 2013. en het was een heel groot succes dus het bedrijf dotCloud werd hernoemd naar Docker inc in oktober 2013.

## huidige toepassingen?
Docker wordt gebruikt op verschillende plekken zoals onderwijs voor studenten die het leren. het wordt ook gebruikt in machine learning, game servers en Internet of Things 

## Stap-voor-stap handleiding voor de installatie van Docker met screenshots?
typ dit in powershell om WSL 2 te installeren:
```bash
wsl --install
```
en dan moet je een gebruikersnaam en wachtwoord invullen:
<img width="915" height="415" alt="image" src="https://github.com/user-attachments/assets/bec21c4b-21cb-4c6a-b730-ff88ae70a4a4" />

en dan moet je je computer opnieuw opstarten(het kan zijn dat je heel lang moet wachten voordat je je computer terug kan gebruiken)

voor Docker te installeren ga naar deze website(voor Windows klik op [Docker Desktop for Windows - x86_64]): https://docs.docker.com/desktop/setup/install/windows-install

daarna krijg je dit scherm en klik je op ok
<img width="955" height="448" alt="image" src="https://github.com/user-attachments/assets/d8bcd694-43dc-4e23-a0e3-c5cf703f6869" />
en dan klik je op close and restart zodat je computer herstart
<img width="950" height="450" alt="image" src="https://github.com/user-attachments/assets/5b4ebfd6-2521-43a9-95a1-5ed9942e4a0f" />

als je dan Docker opent dan zie je dit en moet je op accept drukken en dan kun je inloggen in het volgende scherm
<img width="1915" height="500" alt="image" src="https://github.com/user-attachments/assets/ffe0c13a-f88c-4049-b724-610728b46b2e" />



## Basis Docker commando’s
dit commando maakt een image en '.' is de locatie van de Dockerfile waarvan je een image wil maken (in dit geval is dat de huidige map)
```bash
docker build -t <imageName> .
```
dit geeft je een overzicht van alle containers die runnen(dit gebruik je als je een container_id wil weten)
```bash
docker ps
```
dit geeft je een overzicht van alle containers (dus ook diegene die niet runnen)
```bash
docker ps --all
```
dit stopt de container met de doorgegeven container id
```bash
docker stop <container_id>
```
dit verwijdert de container met de doorgegeven container id (maar de container mag niet draaien)
```bash
docker rm <container_id> 
```
dit stopt en verwijdert de container
```bash
docker rm –f <container_id>
```
dit upload jouw image naar Docker Hub
```bash
docker push <username>/<image_name>
```
dit download een image van Docker Hub naar je computer
```bash
docker pull <imageName>
```
dit zoekt voor image op Docker Hub maar het download het niet
```bash
docker search <image_name>
```
dit start een container door een image te laten draaien
```bash
docker run <image_name>
```
hiermee log je in op Docker Hub 
```bash
docker login –u <username>
```
'docker exec' zorgt ervoor dat je kan werken in een container door commando's te gebruiken dus deze commando toont de inhoud van file.txt dat zich bevind in de container
```bash
docker exec <container_id> cat /file.txt
```
dit maakt een volume 
```bash
docker volume create <volume_name>
```
dit toont al je lokale images
```bash
docker images
```
dit runt een container en je kunt in een browser via de host_port je container bekijken
```bash
docker run -p <host_port>:<container_port> <image_name>
```


## dit is hoe die commando's kunnen eruit zien in de terminal:
```bash
docker ps
```
<img width="1737" height="701" alt="image" src="https://github.com/user-attachments/assets/aa29bf7e-cbc3-4c29-8bf7-8856b1ef70ee" />


```bash
docker ps –all
```
<img width="1711" height="248" alt="image" src="https://github.com/user-attachments/assets/8b776911-3de5-4568-99b1-ae2c28899f53" />


```bash
docker rm –f <container_id>
```
<img width="1402" height="84" alt="image" src="https://github.com/user-attachments/assets/1791811c-d5c0-49bc-b0de-f18aaaaf27d4" />


```bash
docker search <image_name>
```
<img width="1363" height="908" alt="image" src="https://github.com/user-attachments/assets/86b0e493-aaa4-4657-b539-6ce78ba5848e" />


# Dockerfile
## wat is een Dockerfile?
een Dockerfile is een tekstbestand waar een applicatie en hun dependencies(de dingen die je applicatie nodig heeft om te werken) inzit.

## dit is een voorbeeld van een Dockerfile met uitleg bij elke regel:
```bash
# dit is de image die de container gaat gebruiken en de 3.9-slim is de versie van de image
FROM python:3.9-slim

# dit is een werk map die je aanmaakt in de container
WORKDIR /app

# hier kopieer je de inhoud van de app.py file en plaatst het in de werkmap
COPY app.py .

# dit is het stuk dat als eerste word uitgevoerd als de container opstart met commando docker run <naamVanDeImage>
CMD ["python", "app.py"]
```


# Docker Compose
## wat is Docker Compose is en waarvoor wordt het gebruikt?
een Docker Compose is een tool waarmee je meerdere containers tegelijk kunt beheren via 1 YAML-configuratiebestand. dit is handig omdat de applicaties meerdere containers tegelijk gebruiken. elke container in een Docker Compose heet een service en de verzameling van al die services heet een stack.
dus Docker Compose wordt gebruikt voor applicaties die meerdere containers gebruiken zodat je die makkelijk kan gebruiken op elk apparaat.

## dit is een voorbeeld van een Docker Compose bestand:
de drupal service in dit Docker Compose bestand start een CMS website op. CMS is software waar je makkelijk sites kan mee maken. en de postgres service is de database waar alles word in opgeslagen.
```bash
services:

  drupal:
    image: drupal:10-apache
    ports:
      - 8080:80
    volumes:
      - /var/www/html/modules
      - /var/www/html/profiles
      - /var/www/html/themes
      - /var/www/html/sites
    restart: always

  postgres:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: example
    restart: always
```
