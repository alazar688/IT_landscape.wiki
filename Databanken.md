Inleiding tot MongoDB
-Korte uitleg over MongoDB en de voordelen van een NoSQL database()
MongoDB is een NoSQL database waarbij de gegevens niet worden opgeslagen in tabellen en rijen maar in BSON documenten. BSON lijkt hard JSON.in mongoDB is een document ook vergelijkbaar met een rij. en een een groep docuementen(ook wel collection genoemd) is vergelijkbaar met een tabel.

NoSQL databases hebben verschillende voordelen: Met NoSQL-databases kan je ongestructureerde of semi-gestructureerde gegevens opslaan 
en je hebt geen vooraf gedefinieerd schema nodig.
en NoSQL databanken kunenn data verdelen over verschillende servers(dit heet distributed architectures) waardoor ze enorme hoeveelheden gegevens kunnen verwerken.
en een andere voordeel van NoSQL databases is dat er NoSQL databases zijn die geoptimaliseerd zijn voor specifieke datamodellen waardoor bepaalde aplicaties snelheids- en prestatievoordelen krijgen.
-Praktische toepassingen van MongoDB
MongoDB word gebruikt voor verschillende dingen: gaming, artificial intelligence, mobiele apps en internet of things


Installatie (met eigen screenshots!)
-Gedetailleerde instructies voor het starten van een MongoDB container met docker
dit is hoe je de MongoDB container start met docker:
1) open een map in visual studio en maak een docker-compose.yml file aan. 
<img width="1919" height="1013" alt="image" src="https://github.com/user-attachments/assets/fc506854-8ab1-4a53-86a6-3c44f14900bd" />
2) zet een docker compose code met een beheerssoftware(zoals mongo express) in de file en als je daarmee hulp nodig hebt kun je deze site bezoeken: https://blog.bonneto.ca/posts/docker-mongo/
<img width="1919" height="1012" alt="image" src="https://github.com/user-attachments/assets/1e206933-29bc-4749-a58e-81d6bf638c97" />
3) run de docker compose file via de terminal met deze comando:  docker-compose up -d
<img width="1919" height="510" alt="image" src="https://github.com/user-attachments/assets/c429f3ed-0778-462b-a981-881603cdba46" />
4) en dan kun je via de url "http://localhost:8081/" dit zien
<img width="1919" height="951" alt="image" src="https://github.com/user-attachments/assets/ce669bc4-f777-41e6-b101-2fe39ceef409" />

-Voorbeelden van docker commando's voor het beheren van een MongoDB container
dit zijn voorbeelden van docker commando's voor het beheren van een MongoDB container:
deze comando gaat in je container, en dan kun je daar comandos ingeven.
1) docker exec -it <containernaam> mongosh --username <yourUserNam> --password <yourPassword>
<img width="1914" height="790" alt="image" src="https://github.com/user-attachments/assets/4c9ea4ee-8bab-4756-b1ee-91bfe91700e6" />
dit zorgt ervoor dat je naar een bepaalde database kan gaan
2)use DbVanAlazar
<img width="386" height="91" alt="image" src="https://github.com/user-attachments/assets/6a85b06c-3d7e-42af-83c4-ffea043ecbdc" />
dit zorgt ervoor dat je een document kan aanmaken in een collectie
3) db.movies.insertOne({key: "value", key: value})
<img width="1914" height="209" alt="image" src="https://github.com/user-attachments/assets/1b5c478c-8cc6-43a9-b498-46fe53f9fd54" />
dit toont alle documenten in een collectie
4)db.movies.find({})
<img width="1919" height="988" alt="image" src="https://github.com/user-attachments/assets/ce837bc8-21a1-4414-8f5f-dc5dd976c20e" />
hiermee kun je een document zoeken uit je collectie door een key en de bijbehorende value te geven van de gezochte document
5)db.movies.find({keyname: "valuename"})
<img width="938" height="329" alt="image" src="https://github.com/user-attachments/assets/b8f0c82f-4c8a-4fa2-a043-4a50e9c1c408" />
hiermee kun je 
6) docker ps
<img width="1919" height="540" alt="image" src="https://github.com/user-attachments/assets/93ea5ea9-ee29-4289-b9b7-f9b1fda59e27" />
hiermee kun je containers zoals de mongodb containers stoppen en starten
7)docker stop <containernaam>, docker start <containernaam>
<img width="1919" height="1006" alt="image" src="https://github.com/user-attachments/assets/b6a6f5ae-4280-41df-88a2-be583e5c6069" />
 



-Bijkomendse installatie van een beheerssoftware met behulp van docker (+ het gebruik ervan)()
dit is hoe je een database maakt in mongoDB:
1) vul een naam in voor je database en klik dan op create database
<img width="1914" height="891" alt="image" src="https://github.com/user-attachments/assets/7a803017-e64e-4f8e-855f-c51ffcfcccc3" />
2) en dan klik je op je database die je hebt aangemaakt en dan vul je een naam in voor je collection en klik je op create collection
<img width="1914" height="885" alt="image" src="https://github.com/user-attachments/assets/a0d2fe7e-3f39-4ab6-82be-b1df175954c9" />
3) en dan klik je op new document om je rij te maken
<img width="1919" height="881" alt="image" src="https://github.com/user-attachments/assets/647ad256-a7c9-4b3e-b25a-b39756f32ae6" />
4) hier moet je, je key values paren zetten en als je klaar bent klik je op save
<img width="1913" height="864" alt="image" src="https://github.com/user-attachments/assets/3a3d95dd-100a-4196-87a3-242db060210f" />



Beheer
-Uitleg van basisbeheersacties zoals het maken van back-ups, schaalbaarheid, ...
je kunt met deze comando een backup maken van je database in de backupBestandsnaam die je doorgeeft.
docker exec <containerNaam> sh -c 'mongodump --archive' > <backupBestandsnaam>

deze comando zet je backup terug in de database
docker exec -i <containerNaam> sh -c 'mongorestore --archive' < <backupBestandsnaam>

schaalbaarheid is het vermogen om groeien samen met de groeiende vraag
en mongoDB heeft 2 manieren om een goede schaalbaarheid te hebben: er is verticaal schalen en horizontaal schalen. verticaal schalen is het sterker maken van je server door hardware toe te voegen en horizintaal schalen is het verspreiden van je data door meerdere servers

-Gebruik van docker volumes voor persistente opslag
als je je container verwijderd, verwijder je ook alle data die erin zat zoals de data in je data base. daarom moet je volumes gebruiken voor je data op te slaan zelfs als je je container verwijderd.