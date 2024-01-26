# Analyseren
We zijn met ons groepje (Ilona, Viktor, Yu Jing, Rutger) woensdag (09/01/23) naar het Funda kantoor geweest, aan de Piet Heinkade. Hier hebben wij samen met onze opdrachtgevers, Lars en Marijn, onze opdracht besproken en de nodige vragen gesteld. Hieronder onze debriefing.

## Debriefing
**Contactgegevens**

>   Bedrijfsnaam: Funda
>
>   Voor- en achternaam: Lars Schuitema
>
>   Datum aanvang: 08/01/2023
>
>   Datum oplevering: 25/01/2023
>
>   Contact: marijn@funda.nl


**Achtergrondinformatie**

_Wie is de opdrachtgever?_

> Funda is een vastgoedplatform voor consumenten en ondernemers. Via Funda kun je huizen kopen, verkopen en huren.

_Unique Selling Points:_

> Funda loopt voorop met de nieuwste toepassingen van internet bij het zoeken naar en vinden van vastgoed. Zij doorgronden de behoeften van de internetgebruiker en bieden de slimste mogelijkheden voor makelaars en adverteerders.

_Mijlpalen en gebeurtenissen_

> Beste Website van het Jaar 2023 in de categorie huisvesting!

**Opdrachtomschrijving**

> Het maken (nabouwen) van een detailpagina en verbeteren waar nodig is in hardcode vanille html, css en javascript. Je bent vrij in het aanpassen van de website, zowel als kleuren als lay-out. Zorg ervoor dat de code mobile first wordt gebouwd.

**Aanleiding**

> De pagina werd opnieuw gebouwd door een intern team, zijn er dingen die ze mee kunnen nemen waar wij mee komen. Onze ideeën kunnen eventueel toegevoegd worden. Funda heeft veel teams die eigen pagina’s maken, wij voegen dus iets toe aan deze pagina die recentelijk herbouwd is.

**Doelstellingen**

> Voor 25 december moeten wij, als frontenders, een detailpagina aanpassen naar eigen behoren en inbreng. Zo moet de toegankelijkheid van de pagina verbeterd worden en mogen wij met nieuwe ideeën komen, zodat er een nieuwe blik en kennis op het ontwerp geworpen wordt.

_Optioneel_
> Google maps kaart

> Complexe carrousel

**Randvoorwaarden**

> Implementeer het design volgens het aangeleverde Figma bestand.

> De pagina moet responsief worden met minimaal 3 breakpoints. (Mobiel, tablet en computer).

> Codeer in semantisch HTML.

> De elementen op de pagina hoeft niet interactief te zijn.

> Gebruik geen frameworks.

> Contact prominent, een sectie met bijvoorbeeld naam/logo/nummer van de makelaar moet belangrijk in beeld zijn.

**Relatie met andere projecten**

> Deze opdracht is onderdeel van de complete Funda website.

**Gebruikers van het eindresultaat**

> De website is bedoeld voor een brede doelgroep van verschillende soorten mensen. Denk hier bijvoorbeeld aan verkopers, kopers en huurders, maar ook nieuwsgierige mensen die de website gebruiken voor entertainment en vrije tijd.

## Wireflow/Breakdown
![image](https://github.com/rutgerkock/funda/assets/114153177/cdaa4ee0-3b77-4ab5-b704-400b22265132)

## Stand-up
**Hoe ver ben je met het mobile first bouwen/ontwerpen en je interactie?**

Larissa: Mobile first gaat goed, de mobiele weergave is af. Mijn interactie werkt met alleen CSS, waar alleen nog wat interactie aan toegevoegd moet worden. Alleen nog wat kleine dingen toevoegen

Remy: Klaar met het mobile-first design, interactie werkt goed. Design is al schaalbaar in de browser

Jaymar: Nog een bug fixen, content uit JS moet nog deels opgemaakt worden. Het mobile-first design is af, dat met JS geldt voor de grotere pagina's.

**Wat is je aanpak/planning voor aankomende week**

Larissa: Laatste dingen rondom de sidebar afmaken, wiki schrijven en aan de readme werken. De presentatie ga ik als voorbeeld gebruiken, ik ben er al uit hoe ik dit ga doen, zodat ik het vandaag kan opleveren. 

Remy: Design afschetsen, laatste dingen coderen. Planning is duidelijk, komt eruit.

Jaymar: met Sanne bug fixen en zelf kijken naar het probleem met de content. Wiki en checkpoints schrijven.

**Heb je ergens hulp bij nodig?

Larissa: User test moet gedaan worden, dat zal ik met iemand samen moeten doen. Rest kom ik uit.

Remy: Ik kom eruit.

Jaymar: Hulp van Sanne met de bug, verder kom ik er zelf uit.

# Ontwerpen
We hebben een Figma bestand ontvangen met de volledige designs, kleuren en lettertypes. Hier heb ik ook icoontjes uit gebruikt.
<img width="600" alt="Screenshot 2024-01-19 at 10 03 25" src="https://github.com/rutgerkock/funda/assets/114153177/537b8c8c-6bff-4981-9411-51140f12292c">


# Bouwen
Toen het tijd werd om te coderen ben ik mobile-first begonnen, specifiek met de nav-bar. Vervolgens ben ik bezig geweest met de interactie die onderdeel is van de nav-bar. Ik heb een dropdown gemaakt met het HTML ```<details>``` element, zonder JavaScript te gebruiken. 

```html
<nav>
            <a href="#">
                <img src="assets/Logo.svg" alt="logo">
            </a>
            <div>
                <details class="detailMenu">
                    <summary id="menu"></summary>
                    <ul class="subMenu">
                        <details>
                            <summary>Kopen</summary>
                            <ul>
                                <li><a href="#">Zoek een koopwoning</a></li>
                                <li><a href="#">Zoek een NVM-aankoopmakelaar</a></li>
                                <li><a href="#">Bereken je maandlasten</a></li>
                                <li><a href="#">Alles dat je moet weten over kopen</a></li>
                            </ul>
                        </details>
                        <details>
                            <summary>Huren</summary>
                            <ul>
                                <li><a href="#">Zoek een koopwoning</a></li>
                                <li><a href="#">Zoek een NVM-aankoopmakelaar</a></li>
                                <li><a href="#">Bereken je maandlasten</a></li>
                                <li><a href="#">Alles dat je moet weten over kopen</a></li>
                            </ul>
                        </details>
                        <details>
                            <summary>Verkopen</summary>
                            <ul>
                                <li><a href="#">Zoek een koopwoning</a></li>
                                <li><a href="#">Zoek een NVM-aankoopmakelaar</a></li>
                                <li><a href="#">Bereken je maandlasten</a></li>
                                <li><a href="#">Alles dat je moet weten over kopen</a></li>
                            </ul>
                        </details>
                    </ul>
                </details>
                <a href="#">
                    <img src="assets/Icon2.svg" alt="iconAccount">
                </a>
            </div>
        </nav>
```

Later ben ik verder gegaan met een andere sectie, waar ik een lijst heb van de kenmerken van een huis. Deze heb ik ook gemaakt met mobile first in gedachte. Deze is inmiddels responsive.

```css
#section_kenmerken div {
    display: flex;
    flex-direction: column;
    gap: 1rem;
    padding: 1rem 0;
}

#section_kenmerken div h3 {
    width: 18rem;
}

@media (min-width: 700px) {

    #section_kenmerken div {
        display: flex;
        flex-direction: row;
    }
}
```

## Kenmerken lijst
Om de kenmerken van een huis op de detailpagina weer te geven heb ik een detail-list gebruikt, zie hieronder hoe dat eruit ziet.

<img width="300" alt="Screenshot 2024-01-19 at 10 03 25" src="https://github.com/rutgerkock/funda/assets/114153177/a228f6f0-54af-412a-9df7-d417eadd2a89">

```html
            <h2>Oppervlakten en inhoud</h2>
            <h2 id="gebruikers_opp_h2">Gebruiksoppervlakten</h2>   
            <dl id="opp_kenmerken">                
                <dt><h3>Wonen</h3></dt>
                <dd><p>571 m²</p></dd>

                <dt><h3>Overige inpandige ruimte</h3></dt>
                <dd><p>311 m²</p></dd>

                <dt><h3>Gebouwgebonden buitenruimte</h3></dt>
                <dd><p>311 m²</p></dd>   
                
                <dt><h3>Externe bergruimte</h3></dt>
                <dd><p>16 m²</p></dd>
    
                <dt><h3>Perceel</h3></dt>
                <dd><p>620 m²</p></dd>
    
                <dt><h3>Inhoud</h3></dt>
                <dd><p>1.750 m³</p></dd>
            </dl>
```

## Interactie 2
Ik had bedacht om de omschrijving uit te klappen, maar wilde dit graag doen zonder JavaScript, had dit eerst als een ```<details>``` element, maar dit was niet ideaal. Na het er met Sanne over te hebben, kwamen we tot de conclusie dat een popover element een goed idee was. Dit heb ik zo toegepast:

```html
<section>
            <h1>Omschrijving</h1>
            <p>Sfeervol en karaktervol, dat is hoe deze prachtige rietgedekte woonboerderij aan de Hapseweg 45 in Wanroij omschreven kan worden.</p>
            <button id="popover_open" popovertarget="my-popover">Lees de volledige omschrijving</button>
            <div popover id="my-popover">
                <p>
                Met zijn bouwjaar uit 1884 ademt dit vrijstaande woonhuis geschiedenis en biedt het een unieke combinatie van rustig wonen in het groene buitengebied en toch alle benodigde voorzieningen binnen handbereik.
                <br><br>
                De ligging van deze woning is werkelijk ideaal voor diegenen die willen genieten van het landelijke leven. Een rustige weg met weinig verkeer brengt je naar deze fraaie woning, die zich bevindt langs een knooppunten wandel- en fietsroute. De groene omgeving, met nabijgelegen Staatsbossen, biedt eindeloze mogelijkheden voor heerlijke wandelingen, fietstochten of verkenning te paard. Met Molenheide en Staatsbossen St. Anthonis om de hoek, evenals het Kasteel Tongelaar, is er altijd iets nieuws te ontdekken.
                <br><br>
                Het huis zelf heeft een prachtig aanzicht en biedt vanuit vele ramen vrij uitzicht op de groene omgeving. Met een rieten dak straalt deze woning die warme en gezellige sfeer uit waar velen naar verlangen. Binnenin zul je versteld staan van de vele originele balken die zichtbaar zijn en de prachtige vloeren die het karakter van de woning benadrukken.
                <br><br>
                Op de begane grond vind je naast de grote, gezellige woonkamer met houtkachel, ook twee werk-/slaapkamers, een opkamer en een speel-/studeerkamer. De ruime hal verwelkomt je met zijn karakteristieke granito- en estrikken plavuizenvloer. In de woonkamer heb je meerdere mogelijkheden om je zit- en eethoek te plaatsen. De eigenaren hebben gemerkt dat de huidige opstelling heel gezellig is.
                <br><br>
                De moderne en luxe keuken is voorzien van alle inbouwapparatuur die je nodig hebt, waaronder een gasfornuis met heteluchtoven, combimagnetron, vaatwasser, afzuigschouw, vriezer en koelkast. Daarnaast bieden twee inbouwkasten extra opbergruimte. De badkamer op deze verdieping zou nog gemoderniseerd kunnen worden en biedt de mogelijkheid om hier een wellnessruimte met sauna te creëren, een heerlijke toevoeging aan dit prachtige huis.
                <br><br>
                De eerste verdieping is recentelijk verbouwd en biedt nu drie slaapkamers, een inloopkast en een moderne badkamer. De badkamer met grote douche, badkamermeubel met dubbele wastafel en toilet is voorzien van vloerverwarming, wat voor extra comfort zorgt.
                <br><br>
                Het huis is grotendeels gemoderniseerd en deels al verduurzaamd. Het dak is grotendeels geïsoleerd en de eigenaren hadden plannen om het huis verder te verduurzamen door de woonkamer te isoleren en dubbel glas en/of voorzetramen te plaatsen, waardoor het energiezuiniger wordt.
                <br><br>
                De tuin rondom de woning biedt volop privacy en rust. Daarnaast beschikt het perceel over een grote schuur en een overkapping waar je kunt genieten van het buitenleven. Met een perceeloppervlakte van maar liefst 3030 m2 zijn er talloze mogelijkheden om jouw droomtuin te realiseren of, zoals nu, wat dieren te houden.
                <br><br>
                Voorzieningen zijn binnen handbereik, met kinderopvang, basisschool, apotheek, huisarts, Albert Heijn, bakker en meer op slechts 1 kilometer afstand in Wanroij. En mocht je behoefte hebben aan de levendigheid van een stad, dan zijn Nijmegen op slechts 25 minuten rijden, en Venlo en Eindhoven beide op 30 minuten rijden.
                <br><br>
                Kortom, deze prachtige woonboerderij aan de Hapseweg 45 in Wanroij biedt alles wat je nodig hebt voor een rustig en landelijk leven. Geniet van het sfeervolle karakter, de fraaie omgeving en de vele mogelijkheden die dit huis te bieden heeft. Kom snel een kijkje nemen en maak jouw droom werkelijkheid!
                </p>
                <button popovertarget="my-popover">Sluiten</button>
            </div>
        </section>
```

```css
#my-popover {
    position: fixed;
    width: 80vw;
    height: 80vh;
    top: 10vh;
    left: 10vw;
    border: rgba(0, 0, 0, 0.15) 1px solid;
    overflow: scroll;
    border-radius: 10px;
}

#my-popover p {
    padding: 0.5rem;
    margin: 0 auto;
}

#my-popover button {
    position: sticky;
    width: 100%;
    height: 10%;
    bottom: 0;
    left: 0;
    background-color: var(--main-color);
    border: none;
    color: white;
    font-family: var(--main-font);
    font-size: var(--main-font-size);
    font-weight: var(--main-font-weight);
}

#my-popover::backdrop {
    backdrop-filter: blur(8px);
}

#popover_open::before {
    content: url('../assets/plus.svg');
    padding-right: 0.5rem;
}

```

# Testen
## User test van interactie
Als interactie heb ik een dropdown-menu gemaakt, waar nog een dropdown menu in zit, om georganiseerd de website te kunnen navigeren.

<img width="300" src="https://github.com/rutgerkock/funda/assets/114153177/8dc724c6-d727-4bc1-b46a-d5ef769cdb10">


Als user-test ga ik kijken of de gebruiker zelfstandig het dropdown-menu gebruikt om de pagina te navigeren. De user-story is: _Je zit op de detailpagina van een huis bij Funda en wilt op zoek naar informatie over het kopen van een huis._

Resultaten: 
Menu is duidelijk te vinden, misschien is een openingsanimatie leuk, maar het is duidelijk onderverdeeld en goed te vinden.

Verbetering:
Ik heb toegevoegd dat als een ander detail in het menu geopend wordt, de andere sluit, zodat er ten alle tijden maar 1 open kan zijn, om het overzicht gebruiksvriendelijk en overzichtelijk te houden.

# Integreren
De pagina staat live op GitHub pages.

# Feedback
Een van de issues die ik heb ontvangen ging over hoe ik soms ID's gebruik in plaats van classes voor styling, dus feedback rondom specificity. Ik heb dit veranderd en gebruik meer classes of algemene element selectors om styling te geven, zie bijv. de code hieronder.
[Issue van Jelte](https://github.com/rutgerkock/funda/issues/5)

```css 
nav {
    background-color: var(--main-color);
    display: flex;
    justify-content: space-between;
    align-items: center;
    width: 100%;
    height: 3rem;
    padding: 0.5rem 1rem;
    z-index: 999;
    position: fixed;
}
```
```css
a {
    font-family: var(--main-font);
    font-size: var(--second-font-size);
    font-weight: var(--third-font-weight);
    color: var(--third-font-color);
    cursor: pointer;
    text-decoration: none;
}
```
```css
    main section:nth-of-type(1) div {
        display: grid;
        grid-template-columns: repeat(2, 1fr);
        height: 100%;
        gap: 0.25rem;
        overflow: hidden;
        padding: 3rem 0 0 0.25rem;
    }
```

Een andere issue die ik heb gekregen van Kaan gaat over de semantiek in mijn HTML, waar ik bepaalde elementen op de verkeerde manier in een lijst zet en hoe ik dit makkelijk verhelpen kan.
[Issue Kaan](https://github.com/rutgerkock/funda/issues/6)
```html
ul>
    <li><a href="#">Zoek een koopwoning</a></li>
    <li><a href="#">Zoek een NVM-aankoopmakelaar</a></li>
    <li><a href="#">Bereken je maandlasten</a></li>
    <li><a href="#">Alles dat je moet weten over kopen</a></li>
</ul>

```

# Sprint review
Bij de sprint-review op het Funda kantoor hebben we een code-review gedaan, dit waren de grooste pun ten die ik daar uit het gekregen.
> Gebruik een enkele nav/footer met css in plaats van een mobiele en een desktop versie.

> **Zie:** https://github.com/fdnd-agency/funda/pull/20#discussion_r1466177655

> Koppel je labels aan je inputs als je een form gebruikt, rondom toegankelijlkheid

> **Zie:** https://github.com/fdnd-agency/funda/pull/20#discussion_r1466163122

> let op de uitlijning van de elementen. Met flex kan je heel makkelijk elementen centreren.
je hebt grid toegepast, maar er zijn nog verbeteringen in te maken. Zo kan je bij de afbeeldingen de hoofd-afbeelding kunnen spreiden over 4 kolommen

> **Zie:** https://github.com/fdnd-agency/funda/pull/20#pullrequestreview-1843361170



# Documentatie
Mijn huidige manier van documenteren bestaat uit een enkele pagina met een heel aantal tussenkopjes. Dit voldoet aan de richtlijnen van 1.3.3 en is op volgorde van de DLC. Het nadeel is dat dit minder overzichtelijk is. We zijn tot de conclusie gekomen dat de ideale manier is om het op volgorde van de DLC onder te verdelen in pagina's, met eigen kopjes. Dit is het meest overzichtelijk, chronologische volgorde binnen de pagina's is dan wel handig, rondom de iteraties. Feedback kan onderaan als los kopje worden genoteerd of als sectie onder testen.

Mijn huidige manier van documentatie in de wiki:

<img width="280" alt="Screenshot 2024-01-24 at 10 50 36" src="https://github.com/rutgerkock/funda/assets/114153177/45a35a5b-8af5-466b-a36b-a812d3988852">

De ideale manier van documentatie in de wiki, mits de pagina's op chronologische volgorde staan:

<img width="280" alt="Screenshot 2024-01-24 at 10 50 36" src="https://github.com/rutgerkock/funda/assets/114153177/15b93a31-1fce-45b0-8e63-8d93430364f6">

