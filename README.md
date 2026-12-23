# Degage

Webpage: https://axd1967.github.io/degage

Omdat ik telkens emails moet gaan schrijven en die daarna niet terugvind (of ik moet ze nog maar eens doorsturen ;-) ) ga ik mijn opmerkingen hier condenseren en deze pagina doorsturen.

De nieuwste opmerkingen komen telkens bovenaan de lijst.

## 1. huidige web-app

### optimaal reserveren

Een use case die terugkomt: hoe lang kan ik een vtg reserveren? 

Momenteel gaat dit zo:

1. ik kies een minimale periode dat ik een vtg nodig heb
2. dan krijg ik een lijst van vtgn
3. daarna moet ik opnieuw via "Naam" de berschikbare periode van een geschikt vtg vinden zodat ik kan zien of ik dat vtg wat langer kan reserveren

Wat ik wil: waar ik ook op de naam van een vtg klik kan ik naar de planning van dat vtg gaan.


### leren rijden

Ik ben geen eigenaar, dus ik kan niet zien welke extra criteria eigenaars kunnen aankruisen. Is mss een goede rol in de testen: "eigenaar".

- de optie "geschikt voor rijles" moet verbeterd worden. Sommige auto's zijn niet geschikt omdat de handrem niet kan bereikbaar is voor de passagier. Merk op dat wagens zoals Tesla bijvoorbeeld de P-stand kunnen gebruiken om tot stilstand te komen; dit is niet algemeen geweten, dus moet op een of andere manier worden vermeld.
- misschien moet er een apart veld komen voor "M18" versus "M36".

### varia

- het **schadelogboek** (ontbreekt regelmatig, is rommelig, onleesbaar, soms door de ontlener aangepast) moet in de app worden bijgehouden, niet op een velletje papier dat kan verdwijnen
- end user docs moeten in dezelfde repo als de app ipv in een aparte plaats (een wiki, website, ...) zodat de end user docs mee evolueren met de app features
- in theorie zoude app open source kunnen zijn...
- de app moet SemVer gebruiken en release notes publiceren
- bouwjaar van het vtg is interessante info (om het opzoeken van handleidingen te vergemakkelijken)
- het label van een aanvraag blijft prive maar moet altijd nog kunnen worden aangepast; er is geen reden om dit-read-only te maken eens de aanvraag is verstuurd
- er is geen reden om het aantal favoriete vtg te beperken
- een ontlener moet in de buurt van een willekeurig adres kunnen zoeken, niet alleen in de buurt van de woonplaats van de ontlener
- het samenvoegen van aaneensluitende aanvragen moet versoepeld worden. het gedoe met kilometerstanden is rommelig.
- de kalender van een vtg moet rekening houden met de min/max reserveerbaarheid; ongeldige periodes worden grijs gemaakt
- ISO 8601 toepassen in emails
- trips moeten altijd read-only beschikbaar blijven. Nu worden ze gearchiveerd en niet langer beschikbaar voor eindgebruiker. (En we gaan ervan uit dat records nooit uit de DB worden verwijderd.)

## 2. gebruikers

### achteruit parkeren

Maak er een gewoonte van om achteruit in te parkeren.

- is veel veiliger
- zeker als gebruiker die het vtg voor het eerst bestuurt is het niet evident om al direct ahteruit te rijden. En niet iedereen beheerst achteruit rijden zoals het zou moeten.
- op het einde van de rit kan de gebruiker verondersteld zijn genoeg
ervaring te hebben met het vtg om het in achteruit in te parkeren
- is beter voor de motor
- in noodgeval kan men snel vertrekken

Ik heb weet van minstens 1 voertuig waar achteruit rijden niet evident is. Dat allemaal omdat vooruit inrijden gemakkelijk is?

Dit zou op https://www.degage.be/7-wintertips-voor-een-vlotte-deelrit/ kunnen vermeld worden.

### varia

- als je de kindersloten activeert of de airbag deactiveert (!!!), probeer alles terug te zetten zoals het was voor de rit
- zet niet zomaar het start-stop systeem uit (tenzij de eigenaar dit expliciet vraagt?)

## 3. eigenaars

### de snelheidszone van de standplaats van een vtg (meestal zone 30)

Vermeld op de profielpagina van het voertuig in welke snelheidszone wordt vertrokken: z30, woonerf, bebouwde kom, ....
Gebruikers komen bijna per definitie te voet, fiets, openbaar vervoer en weten dus wellicht niet wat de snelheidsbeperking is.
De database moet een tekstveld (liever dan een numeriek veld) bevatten dat toelaat de zone in te geven. Een tekstveld laat wat meer vrijheid voor speciale gevallen.
