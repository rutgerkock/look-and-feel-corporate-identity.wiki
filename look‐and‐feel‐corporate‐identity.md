Look-and-feel-corporate-identity -> Ontwerp en maak voor een opdrachtgever een component of website op basis van een bestaande huisstijl

# Analyseren
In de analyse fase van dit project heb ik vastgesteld wat het doel was van de sprint, de bestaande website die ik aan het maken ben voor bRAIN updaten en voldoen aan hun huisstijl, op een consistente manier door de pagina. De huisstijl was mij duidelijk na de living styleguide deeltaak, en ik kon dus snel aan de slag met het daadwerkelijke ontwerpen. Echter was er een probleem waar ik het ook met de opdrachtgever ook al over heb gehad, de huisstijl voldoet niet aan de richtlijnen rondom contrast. Na te overleggen met de opdrachtgever hebben we besloten dat ik iets mag afwijken.

# Ontwerpen
Ik wilde de website baseren op het design van de vorige sprint, in grote lijnen in ieder geval. Ik ben begonnen met de kleuren veranderen, aan de hand van de huisstijl, maar rekening houdend met een voldoende contrastwaarde. Ik ben met een mobiel design begonnen, en heb het per component ontworpen. 

Zie [Figma prototype.](https://www.figma.com/proto/tgGhy49H1yAk3RXctWZMyx/bRAIN?page-id=0%3A1&type=design&node-id=351-567&t=lGyDWGbGBre6Oq0L-1&scaling=min-zoom&mode=design)

# Bouwen
Vervolgens kon ik beginnen met bouwen. Ik ben compleet opnieuwe begonnen omdat ik nieuwe dingen heb geleerd rondom opbouw van html en css, en hoe ik mijn pagina toegankelijker kan maken. Tijdens het bouwen liep ik tegen een aantal dingen aan, die in mijn hoofd makkelijker waren, maar die in werkelijkheid nog vrij ingewikkeld waren. Hier ben ik met wat hulp van medestudenten en een hoop gegoogle uitgekomen. 

Het bouwen heb ik gedaan per sectie. Mijn pagina bestaat uit 5 secties, waar om de beurt mee bezig ben geweest, eerst allemaal mobiel. Ik heb nieuwe dingen toegevoegd, zoals scroll-snap of bepaalde functies in html, bijvoorbeeld het vereist maken van input velden in mijn form.
```css
.articles {
    margin-left: 8%;
    display: flex;
    flex-direction: row;
    overflow-x: scroll;
    height: 28rem;
    scroll-snap-type: x mandatory;
    position: relative;
}

.articleContainer {
    flex: 0 0 75vw;
    max-width: 30rem;
    display: flex;
    flex-direction: column;
    position: relative;
    overflow: hidden;
    border-radius: 20px;
    margin: 1rem 2rem 1rem 0;
    scroll-snap-align: start;

}
```


```html
        <form>
            <label for="name">Naam</label>
            <input type="text" id="name" name="name" required>
            <label for="email">Email</label>
            <input type="email" id="email" name="email" required>
            <label for="message">Bericht</label>
            <textarea id="message" name="message" required></textarea>
            <input type="submit" value="Verstuur">
        </form>
```

Ook heb ik gebruik gemaakt van custom properties in mijn css om de huisstijl makkelijker te kunnen toepassen en eventueel aanpassen, ik heb hier vooral gebruik gemaakt van custom properties voor de lettertypes en kleuren, ik wil meer gebruik van ze maken voor marges, schaduwen en border-radius, maar dit is iets wat ik volgende sprint wil gaan toepassen.

```css
* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
    --background-color: #fafafa;
    --second-title-color: #3E4F66;
    --under-title-color: #3E4F66;
    --highlight-color: #69CD58;
    --title-font: 'Raleway', sans-serif;
    --second-font: 'Open Sans', sans-serif;
    --title-font-size: 3rem;
    --second-font-size: 1.3rem;
    --title-font-weight: 500;
    --second-font-weight: 500;
    --third-font-size: 1.4rem;
}
```

# Testen
Ik de lighthouse test gedaan op mijn pagina, waar ik na een aantal aanpassingen een score van 100 op had, vervolgens heb ik geprobeerd met alleen mijn toetsenbord door de pagina te kunnen gaan, wat goed lukte. 

![image](https://github.com/rutgerkock/look-and-feel-corporate-identity/assets/114153177/156b39d6-3a91-4996-84b1-fb95271dfb20)

# Integreren
De pagina staat live op GitHub pages.

# Review met opdrachtgever
Ik heb mijn pagina aan de opdrachtgever laten zien, die erg enthousiast was met mijn progres en aanpassingen richting de huisstijl, waar ik de vorige sprint erg vanaf week. Na wat vragen te stellen kwam ik tot de conclusie dat een LinkedIn link en een email-adres aan de footer toegevoegd mochten worden. Verder was de enige opmerking dat ik heel goed op weg was en dat hij benieuwd was naar het eindresultaat. Ik had zelf wat ideeën bedacht om de sectie over de app interactiever te maken dan een foto en een uitleg. Ik heb in Figma een aantal opties laten zien, en die besproken. We zijn tot de conclusie gekomen dat iets interactiefs erg leuk zou zijn, en dat een van de opties die ik had bedacht een goede optie zal zijn.