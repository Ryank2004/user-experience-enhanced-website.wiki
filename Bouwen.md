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