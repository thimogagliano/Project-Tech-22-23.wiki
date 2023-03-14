# Templating engine

Bij de vorige keer dat ik Blok-Tech volgde heb ik ook al onderzoek gedaan naar de verschillende templating engines waarvan ik gebruik van zou kunnen maken. Ik vond de templating van EJS het beste en wil EJS ook nu gaan gebruiken omdat ik dit het prettigst vind werken en het ook herkenbaar is. 

Onderstaande informatie laat het onderzoek en de keuze van een templating engine zien en komt van de ['Templating engine'](https://github.com/thimogagliano/Block-Tech-Feature/wiki/Templating-engine) wiki pagina van jaar 2021-2022 van Blok-Tech.

### Research templating engines
Bij het onderzoeken van een templating engine die ik het best toe kan passen bij de applicatie heb ik meerdere templating engines onderzocht en redelijk uitgeprobeerd. Ik vond het belangrijk dat de documentatie van de engines goed te volgen is en herkenbaar is met code die ik al beheers.

#### Pug
Ik heb naar de templating engine van [Pug](https://pugjs.org/api/getting-started.html) gekeken waarbij ik eerst naar de website ben gegaan voor de documentatie. Ik heb Pug ook geïnstalleerd om te kijken hoe het werkt en of ik er mee om kan gaan. 
Bij het zien van de website en de documentatie vond ik dat het wel een goede templating engine zou kunnen zijn, ondanks dat de werking ervan mij niet heel goed ligt, maar dit valt nog te leren.

#### Squirrely
Ook heb ik gekeken naar [Squirrely](https://squirrelly.js.org/). Squirrely stond ook ergens bovenaan een lijst met aanbevolen templating engines. In het begin heb ik gekeken naar de documentatie op de website van Squirrely. Hierbij vond ik het nogal lastig te begrijpen en kon ik niet zien hoe dit goed zou kunnen werken als ik dit zou willen uitproberen. Hierdoor heb ik dit al snel achterwege gelaten.

#### EJS
Als laatst heb ik naar de templating engine van [EJS](https://ejs.co/) gekeken. Deze templating engine wordt vaak aanbevolen en is één van de populairdere templating engines. Op de website van EJS heb ik gekeken naar de documentatie wat ik meteen goed te volgen vond. De voorbeelden die werden gegeven voor EJS hebben een goede onderbouwing en de code is herkenbaar met HTML en Javascript. Wat mij ook aansprak waren de `includes` die goed te volgen waren en goed van toepassing komen.

### Keuze templating engine
Vanuit bovenstaand onderzoek heb ik gekozen om met de templating engine van EJS te gaan werken voor de applicatie.

### Templating engine features
Features die ik handig vind voor het gebruiken in de applicatie:
* De includes om partial emplates als `header.ejs`, `head.ejs` en `footer.ejs` en deze met `includes` aan een `pagina.ejs` toe te voegen zodat er code kan worden herbruikt wat tijd en moeite scheelt. Hierbij is het ook makkelijk om te stylen.
* Code die met `includes` en de vele types van includes in een `.ejs` bestand kan worden toegevoegd.
* HTML syntax die volledig wordt ondersteund binnen EJS en ook zonder problemen in `.ejs` bestanden kan worden geschreven.

### Bronnen
- https://pugjs.org/api/getting-started.html
- https://squirrelly.js.org/
- https://ejs.co/
