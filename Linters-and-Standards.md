# Linters and Standards

### Linter
Voor een linter heb ik gekozen voor 'ESlint' omdat ik hier voorheen ook onderzoek naar heb gedaan en deze het meest werd gebruikt als plugin. Na het verder onderzoeken heb ik de plugin geïnstalleerd en heb ik ook een .eslintrc bestand aangemaakt waar ik via de terminal mijn voorkeuren heb geselecteerd en heb opgeslagen. Dit zorgt ervoor dat mijn voorkeuren voor de syntax van de code overal kunnen worden toegepast en het ook consistent blijft.

Het `.eslintrc`.json` bestand bewaard mijn voorkeuren bij het gebruik van ESLint zoals het gebruik van een 'tab' toets voor inspringen in de code. De inhoud van het bestand is hieronder te zien. 
![eslintrc-file](https://user-images.githubusercontent.com/94388546/224965507-11405b3d-22a5-44af-b095-2424034419a3.jpg)

Toch had ik een aantal problemen met ESlint. Ik zag bijvoorbeeld geen errors tevoorschijn komen terwijl ik de plugin wel had geïnstalleerd en ook de setup ervan had gedaan. Ik heb toen een run-script toegevoegd in het `package.json` bestand waarmee ik ESlint draaiende krijg. Het volgende script heb ik toegevoegd: 
```json
"lint": "eslint . --ext .js --ignore-path .gitignore"
```
Dit kan ik vervolgens in de terminal uitvoeren met `npm run lint`.

Dat werkte wel waarbij ik error meldingen kreeg in de terminal en ook in de `server.js file`. De errors in de terminal zijn hieronder te zien.
![eslint-errors](https://user-images.githubusercontent.com/94388546/224966625-63efb279-0d8d-4201-aec6-ce1a7065660d.jpg)

Wat me toen opviel was dat de errors niet over de syntax gingen maar meer over variabelen die wel nodig zijn voor de werking van het bestand maar voorderest niet opnieuw worden gebruikt. In de afbeelding hieronder is bovenaan `/* eslint-disable */` te zien wat ervoor zorgt dat de errors in dit bestand worden genegeerd en de hinderlijke rode lijntjes verdwijnen die bijvoorbeeld onderaan in de afbeelding onder 
```javascript
const dotenv = require('dotenv').config();
``` 
te zien zouden zijn.
![eslint-fix](https://user-images.githubusercontent.com/94388546/224967809-2eff56c7-79ee-486d-a5ac-94c6c8aaa33e.jpg)

Ook heb ik een `.elsintignore` file aangemaakt voor files die ESlint kan negeren wanneer het draait.
![eslintignore](https://user-images.githubusercontent.com/94388546/224970404-f346657f-2943-430d-8a25-21e465e92b2d.jpg)


### Formatters
Voorheen heb ik ook de plugin 'Prettier' geïnstalleerd wat ik ook heb toegepast om de code mooi eruit te laten zien met de juiste inspringen. Op deze manier is het makkelijker om de code te lezen wanneer je bijvoorbeeld wilt weten welke elementen er zijn genest en leest het voor andere gebruikers ook een stuk makkelijker.

Voor Prettier heb ik een `.prettierrc.json` file waarin mijn voorkeuren staan voor het gebruik met prettier wat hieronder te zien is.
![prettierrc](https://user-images.githubusercontent.com/94388546/224970528-8a8fbed4-43e0-49b2-819c-842f2e53bc2e.jpg)

Daarnaast heb ik ook een `.prettierignore` file gemaakt voor bestanden die Prettier kan negeren.
![prettierignore](https://user-images.githubusercontent.com/94388546/224971478-a470cc32-c8f4-410e-bb6c-fe7c9bae8718.jpg)


### Bronnen
- https://dev.to/andrewbaisden/how-to-use-eslint-and-prettier-for-code-analysis-and-formatting-1b4g
- https://learn.coderslang.com/0023-eslint-disable-for-specific-lines-files-and-folders/#:~:text=Ignore%20multiple%20files%20or%20folders,eslintignore%20in%20the%20root%20catalog.
- https://dev.to/tillsanders/eslint-not-working-in-vscode-help-build-a-troubleshooting-checklist-fdc#:~:text=Open%20the%20command%20palette%20(%20Ctrl,and%20confirm%20with%20'Accept'.