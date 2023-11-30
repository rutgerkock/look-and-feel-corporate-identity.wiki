Look-and-feel-corporate-identity -> Ontwerp en maak voor een opdrachtgever een component of website op basis van een bestaande huisstijl

# Analyseren
In de analyse fase van dit project heb ik vastgesteld wat het doel was van de sprint, de bestaande website die ik aan het maken ben voor bRAIN updaten en voldoen aan hun huisstijl, op een consistente manier door de pagina. De huisstijl was mij duidelijk na de living styleguide deeltaak, en ik kon dus snel aan de slag met het daadwerkelijke ontwerpen. Echter was er een probleem waar ik het ook met de opdrachtgever ook al over heb gehad, de huisstijl voldoet niet aan de richtlijnen rondom contrast. Na te overleggen met de opdrachtgever hebben we besloten dat ik iets mag afwijken.

# Ontwerpen
Ik wilde de website baseren op het design van de vorige sprint, in grote lijnen in ieder geval. Ik ben begonnen met de kleuren veranderen, aan de hand van de huisstijl, maar rekening houdend met een voldoende contrastwaarde. Ik ben met een mobiel design begonnen, en heb het per component ontworpen. 

Zie [Figma prototype ](https://www.figma.com/proto/tgGhy49H1yAk3RXctWZMyx/bRAIN?page-id=0%3A1&type=design&node-id=351-567&t=lGyDWGbGBre6Oq0L-1&scaling=min-zoom&mode=design)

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



# Testen

# Integreren

# Feedback