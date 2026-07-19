# wat is CI/CD en wat zijn de voordelen?
CI staat voor Continuous Integration en CD staat voor Continuous Delivery/Deployment.
## CI
Continuous Integration is dat er Regelmatige code word gepushet en dat er dan elke keer Automatische builds en automaische tests zijn.

de voordelen van Continuous Integration is dat je snel fouten kan opsporen omdat je steeds de code tests doet. een ander voordeel is dat de merg conficten minder groot zijn omdat je vaak pushed. je bespaart ook tijd omdat de builds en tests automaisch zijn.

## CD
Continuous Delivery/Deployment is de code klaarzetten(Release) dan de versie uitrollen naar de gebruikers(Deploy) en dan draait applicatie en wordt het beheerd(Operate) en dan word de werking van de aplicatie gecontroleerd(Monitor)

door CD worden nieuwe versies van een applicatie sneller uitgebracht. je krijgt sneller feedback bij fouten. en het is betrouwbaarder omdat alles automatisch gebeurt met dezelfde systeem. en de kwaliteit van de applicatie is hoger.


# een CI/CD pipeline opzetten met github
## code in mijn github repo zetten:
klik op uploading an existing file
<img width="959" height="438" alt="image" src="https://github.com/user-attachments/assets/2ad6fa1c-6adb-4650-8af5-570c91a7a2e8" />

sleep u code in het scherm dat geopend is
<img width="959" height="440" alt="image" src="https://github.com/user-attachments/assets/b645ca08-ca42-4c70-9cd4-1fbb09f6c37a" />

dan schrijf je een massaege en druk je op commit changes
<img width="958" height="445" alt="image" src="https://github.com/user-attachments/assets/ea333284-b20d-4d00-8112-b342ee9308e7" />


## Gebruik van GitHub actions om een CI/CD pipeline te maken
klik op create new file onder add file
<img width="959" height="436" alt="image" src="https://github.com/user-attachments/assets/8681bcc6-fcc7-4162-b7c0-f7a476674f7a" />

je geeft de naam van het yaml bestand en het moet beginnen met .github/workflows omdat Github alleen in die map naar workflows zoekt en de naam moet eindigen met .yml en je vult de code in en dan klik je op commit changes en dan klik je op de popup op commit changes.
voor meer informatie:
* https://docs.github.com/en/actions/tutorials/publish-packages/publish-docker-images#publishing-images-to-github-packages
* https://docs.github.com/en/actions/concepts/workflows-and-actions/workflows
<img width="959" height="445" alt="image" src="https://github.com/user-attachments/assets/8898acfe-b7ca-408c-be77-7448da7c4010" />



# je kunt de pipeline testen door een aanpassing te maken in je main
je kunt bijvoorbeeld een readme toevoegen:
klik op add a readme
<img width="1909" height="750" alt="image" src="https://github.com/user-attachments/assets/28bf2caf-6cc3-4ba0-811e-83560ed58fdf" />
na het toevoegen kun je bij actions zien dat het gelukt is 
<img width="955" height="440" alt="image" src="https://github.com/user-attachments/assets/e486cc85-27fe-4393-ad0c-a3e6d74e6759" />



