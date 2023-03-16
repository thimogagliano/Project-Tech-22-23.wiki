# API's research
Voor een API heb ik gekeken naar web API's die beschikbaar zijn om te gebruiken. Ik heb niet echt een web API kunnen vinden die goed bij mijn progressive enhancement past of bij het concept wat ik heb. Ik heb wel de volgende API's bekeken die wellicht handig kunnen zijn in het algemeen:
- Intersection Observer API, voor bijvoorbeeld het lazy loaden van een pagina.
- HTML DOM API, opent veel mogelijkheden voor het document object model in de HTML.
- Fetsch API, geeft een javascript interface waarmee je voor toegang tot en het gebruiken van onderdelen van het protocol zoals verzoeken en antwoorden.

Voor een third party API wil ik iets gebruiken waarmee gebruikers kunnen zien welke bestaande genres er zijn van muziek of een API die iets van data van festivals kan laten zien voor de gebruiker. Ik heb gekeken naar een API die genres kan laten zien van muziek maar heb hier niks van kunnen vinden anders dan API's van bijvoorbeeld Deezer of Spotify. Deze API's zijn alleen gefocust op de data binnen hun eigen applicatie zoals nummers, albums en artiesten.

Wel heb ik een API genaamd 'Songkick API' gevonden die data kan laten zien van voorgaande en toekomstige evenementen rond een bepaalde locatie. Deze API lijkt me wel veelbelovend voor het concept. Helaas zijn ze bezig met onderhoud aan de API en is er dus geen mogelijkheid om een API key te verkijgen.

### Toepassing web API
Voor de toepassing van een API heb ik gebruik gemaakt van de [Intersection Observer API](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API#a_simple_example). Deze API maakt het mogelijk om elementen in de html te observer wanneer deze in en uit de viewport van het device gaan. Hiermee kunnen vervolgens scripts worden uitgevoerd om bijvoorbeeld pas afbeeldingen in te laden wanneer deze zich binnen een bepaald gebied bevinden.

Ik heb de Interaction Observer API toegepast om een 'Naar begin' knop te maken zodat gebruikers gemakkelijk terug kunnen gaan naar het begin van de pagina. Dit heb ik gekozen omdat ik ook een pagina heb gemaakt waarbij festivals te zien in de komende periode. Het aantal festivals in Nederland is gigantisch groot en zo kan een pagina ook erg lang worden, met de gekozen web API kan ik een knop laten verschijnen wanneer er een stuk naar beneden wordt gescrollt op de pagina.

### Implementatie van web API
De code die ik gebruik voor de web API 'Interaction Observer' staat in het mapje `public` genaamd `api.js`. De code is hieronder te zien;
```javascript
// Variabelen
const titleSection = document.querySelector('.titlesection');

const naarBovenButton = document.querySelector('.naarBegin');

const options = {
    // intersection naar beneden verplaatsen met 300 pixels
    rootMargin: '300px'
};

const observer = new IntersectionObserver(function(entries, observer) {
    entries.forEach(entry => {
        console.log(entry.target);
        if (entry.isIntersecting) {
            // als het element 'titleSection' zichtbaar is, verwijder de classList
            naarBovenButton.classList.remove('naarBeginZichtbaar');
        } else {
            // als het element 'titleSection' niet zichtbaar is, voeg de classList toe
            naarBovenButton.classList.add('naarBeginZichtbaar');
        };  
    });
}, options);

observer.observe(titleSection);
```
De variabelen die ik aanroep in `api.js` zijn hieronder in de HTML te zien:
```html
    <main>
    <section class="titlesection">
        <h3><%= title %></h3>
    </section>
    <section>
        <% festivals.forEach(festivals => { %>
            <section class="listitem">
                <h3>Festival: <%= festivals.naam %></h3>
                <li>Datum: <%= festivals.datum %></li>
                <li>Muziekgenres: <%= festivals.genres %></li>
            </section>
        <% }); %>
    </section>
    </main>
    <footer>
        <a href="#" class="naarBegin">Naar begin</a>
        <%- include('../partials/footer') %>
    </footer>
    <script src="/scripts/api.js"></script>
```
Vervolgens zorg ik er met styling in `style.scss` voor dat de knop onzichtbaar is bij het bezoeken van de pagina en pas in zicht komt wanneer laatste `classList` genaamd 'naarBeginZichtbaar' wordt toegevoegd. De styling is hieronder te zien:
```scss
.naarBegin {
    padding: 0.5em;
    background-color: $prim-button-color;
    border: 2px solid $prim-button-color;
    border-radius: 20px;
    color: $sec-text-color;
    text-decoration: none;
    text-align: center;
    font-weight: 600;
    width: 7em;
    position: absolute;
    bottom: -100px;
    left: calc(50% - 3.5em);
    transition: 0.2s;  
}

.naarBeginZichtbaar {
    padding: 0.2em;
    background-color: $prim-button-color;
    border: 2px solid $prim-button-color;
    border-radius: 20px;
    color: $sec-text-color;
    text-decoration: none;
    text-align: center;
    font-weight: 600;
    width: 7em;
    position: absolute;
    bottom: 100px;
    left: calc(50% - 3.5em);
    transition: 0.2s;
}
```
Bij de styling is het enige wat is veranderd de 
```scss
    bottom: -100px;
```
naar
```scss
    bottom: -100px;
```
Via onderstaande link is te zien hoe dit eruitziet op de webpagina:

<script type="text/javascript" async src="https://play.vidyard.com/embed/v4.js"></script>

<!-- Put this wherever you would like your player to appear -->
<img
  style="width: 100%; margin: auto; display: block;"
  class="vidyard-player-embed"
  src="https://play.vidyard.com/DzbsVSDWKLV5ExiLUjEgSD.jpg"
  data-uuid="DzbsVSDWKLV5ExiLUjEgSD"
  data-v="4"
  data-type="inline"
/>

### Bronnen
- https://www.youtube.com/watch?v=T8EYosX4NOo (voornamelijk)
- https://codyhouse.co/gem/back-to-top/
- https://css-tricks.com/how-to-make-an-unobtrusive-scroll-to-top-button/

