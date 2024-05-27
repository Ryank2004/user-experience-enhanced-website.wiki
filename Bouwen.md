## Code Refacoring

**HTML**

Ik ga als eerst mijn navigatie menu refactoren. Vorige sprint viel het Joost op dat ik 2 keer hetzelfde menu in mijn HTML heb staan. één voor mobiel en één voor desktop. Dit heb ik zo gedaan, omdat ik toen ergens mee vast liep tijdens het maken van het hamburger menu. Dit is niet nodig en daarom ga ik nu 1 menu maken.

Dit was het eerst:

```html

    <ul class="mobile-menu-lijst">
        <li><a class="mobile-lijst-item" href="/">Home</a></li>
        <li><a class="mobile-lijst-item" href="/initiatieven">Initiatieven</a></li>
        <li><a class="mobile-lijst-item" href="/">Over Ons</a></li>
        <li><a class="mobile-lijst-item" href="/">FAQ</a></li>
        <li><a class="mobile-lijst-item" href="/">Contact</a></li>
    </ul>
    <nav class="navigatiebalk">
        <a class="h2" href="/">BuurtBond</a>
            <ul class="menu-lijst">
                <li><a class="lijst-item active-state" href="/">Home</a></li>
                <li><a class="lijst-item" href="/initiatieven">Initiatieven</a></li>
                <li><a class="lijst-item" href="/over ons">Over Ons</a></li>
                <li><a class="lijst-item" href="/faq">FAQ</a></li>
                <li><a class="lijst-item" href="/contact">Contact</a></li>    
            </ul>
            <div class="hamburger">
                <div class="bar"></div>
                <div class="bar"></div>
                <div class="bar"></div>
            </div>
```

Nu heb ik het zo gerefactored:

```html
 <nav class="navigatiebalk">
        <a class="h2" href="/">BuurtBond</a>
            <ul class="menu-lijst">
                <li><a class="lijst-item active-state" href="/">Home</a></li>
                <li><a class="lijst-item" href="/initiatieven">Initiatieven</a></li>
                <li><a class="lijst-item" href="/over ons">Over Ons</a></li>
                <li><a class="lijst-item" href="/faq">FAQ</a></li>
                <li><a class="lijst-item" href="/contact">Contact</a></li>    
            </ul>
            <div class="hamburger">
                <div class="bar"></div>
                <div class="bar"></div>
                <div class="bar"></div>
            </div>
            <a  href="/aanmelden" class="lijst-button"><span>Aanmelden</span></a>
    </nav>
```

Ik heb met CSS het hamburger menu nog steeds laten werken. Veel cleaner zo!

## Scroll animatie fixen

Ik heb momenteel op de initiatieven pagina een Scroll functie op elke kaart gezet door middel van een class op de kaart in de ForEach loop. Dat ziet er zo uit:
```HTML
<% initiatieven.forEach(function(initiatief){ %>
                <li class="initiatief-kaart reveal">
```
Het probleem dat ik nu heb is dat de eerste kaart onzichtbaar is bij de zero state, terwijl deze technisch gezien wel in het scherm staat dus dan zou de functie ook moet worden uitgevoerd. Ik ga nu met een "if" ervoor zorgen dat de eerste loop de class niet krijgt. Dit heb ik als volgt gedaan:

```html
<% initiatieven.forEach(function(initiatief, index){ %>
                <li class="initiatief-kaart <%= index === 0 ? '' : 'reveal' %>">
```
"<%= index === 0 ? '' : 'reveal' %>" is een JavaScript ternaire operator. Deze controleert of de index gelijk is aan 0. Als dat zo is, wordt er geen class toegevoegd (''). Is de index niet 0, dan wordt de special-class toegevoegd.

**Waarom index en geen initiatieven?**

Als je Initiatieven === 0 gebruikt, vergelijk je eigenlijk de inhoud van het item met 0, niet de positie in de array. Dit betekent dat je zou controleren of de waarde van het item zelf gelijk is aan 0, wat niet nuttig is als je wilt controleren of een item het eerste is in een lijst. Dit zou alleen nuttig zijn als je specifiek items wilt filteren die gelijk zijn aan 0.

Hier is een kort voorbeeld om dit te illustreren:
Stel dat je een lijst hebt met nummers [3, 5, 0, 8]. Als je initiatieven === 0 zou gebruiken, dan zou het derde item in de lijst (wat 0 is) geen class krijgen, en dat is niet wat je wilt.

De juiste aanpak is daarom het gebruik van de index om te controleren of het de eerste iteratie van de loop is

## Navigatie interactie server-side maken

Momenteel heb ik een client-side interactie gemaakt. Dit kan beter, want als JavaScript niet werkt of uit staat bij de gebruiker dan werkt de feedback ook niet. Dit is niet cruciaal, maar het zou wel mooi zijn. Hier kan je lezen over hoe ik dit heb gemaakt in spint 9 [Bouwen](https://github.com/Ryank2004/the-web-is-for-everyone-interactive-functionality/wiki/Bouwen). Het is een pittig stukje JavaScript en had t gevoel dat dit makkelijker kon. 

Nu in sprint 10 heb ik deze code weggehaald. Dit is hoe ik het server-side heb geschreven:
```Javascript
app.get('/', function (request, response) {
    response.render('index', {actief: 'Home'});
});

app.get('/initiatieven', function (request, response){
    fetchJson('https://fdnd-agency.directus.app/items/dh_services').then((initiatievenData) => {
        response.render('initiatieven', {
            initiatieven: initiatievenData.data,
            actief: 'Initiatieven'
        });
    });
});

app.get('/detail/:id', function (request, response){
    fetchJson(apiUrl + '/' + request.params.id).then((initiatiefDetail) => {
        response.render('detail', {
            initiatief: initiatiefDetail.data,
            actief: 'Initiatieven'
        });
    });
});

app.get('/aanmelden', function (request, response){
    fetchJson(apiUrl).then((initiatievenData) => {
        response.render('aanmelden', {
            initiatief: initiatievenData.data,
            actief: 'Aanmelden'
        });
    });
});
```

Ik geef nu mee bij het renderen van een pagina welke pagina actief is. Nu moet ik nog een stukje schrijven in de navigatie waar hij de class selecteert.

## Like button

Op basis van de ontwerpen die we gezamenlijk hebben gemaakt in het begin van sprint 10.