# Linters and Standards

### Linter
Voor een linter heb ik gekozen voor 'ESlint' omdat ik hier voorheen ook onderzoek naar heb gedaan en deze het meest werd gebruikt als plugin. Na het verder onderzoeken heb ik de plugin geïnstalleerd en heb ik ook een .eslintrc bestand aangemaakt waar ik via de terminal mijn voorkeuren heb geselecteerd en heb opgeslagen. Dit zorgt ervoor dat mijn voorkeuren voor de syntax van de code overal kunnen worden toegepast en het ook consistent blijft.

Het .eslintrc bestand bewaard mijn voorkeuren bij het gebruik van ESLint zoals het gebruik van een 'tab' toets voor inspringen in de code. De inhoud van het bestand is hieronder te zien. 
![eslintrc-file](https://user-images.githubusercontent.com/94388546/224965507-11405b3d-22a5-44af-b095-2424034419a3.jpg)

Toch had ik een aantal problemen met ESlint. Ik zag bijvoorbeeld geen errors tevoorschijn komen terwijl ik de plugin wel had geïnstalleerd en ook de setup ervan had gedaan. Ik heb toen een run-script toegevoegd in het package.json bestand waarmee ik ESlint draaiende krijg. Het volgende script heb ik toegevoegd: `"lint": "eslint . --ext .js --ignore-path .gitignore",`

### Formatters
Voorheen heb ik ook de plugin 'Prettier' geïnstalleerd wat ik ook heb toegepast om de code mooi eruit te laten zien met de juiste inspringen. Op deze manier is het makkelijker om de code te lezen wanneer je bijvoorbeeld wilt weten welke elementen er zijn genest en leest het voor andere gebruikers ook een stuk makkelijker.

### Bronnen
- https://dev.to/andrewbaisden/how-to-use-eslint-and-prettier-for-code-analysis-and-formatting-1b4g