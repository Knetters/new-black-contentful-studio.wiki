# Contentful Studio en Contentful Experiences

Contentful Studio is een visuele interface waarmee gebruikers content kunnen creëren, beheren en organiseren. Het biedt een gebruiksvriendelijke omgeving voor het toevoegen en bewerken van tekst, afbeeldingen, video's en andere content. Contentful Studio maakt het ook mogelijk om content te previewen en te publiceren naar verschillende kanalen, zoals websites, apps en social media.

Contentful Experiences is een tool waarmee gebruikers web-ervaringen kunnen samenstellen met behulp van de content die in Contentful Studio is gecreëerd. Het biedt een drag-and-drop-interface waarmee gebruikers componenten kunnen toevoegen, rangschikken en aanpassen om hun gewenste ontwerp te creëren. Contentful Experiences kan ook worden gebruikt om content te personaliseren en te targeten op specifieke doelgroepen.

Contentful Studio en Contentful Experiences zijn beide onderdelen van het Contentful Platform, maar ze dienen verschillende doeleinden:

## Contentful Studio:
* Doel: Creëren, beheren en organiseren van content.
* Functies:
    * Visuele interface voor het toevoegen en bewerken van tekst, afbeeldingen, video's en andere content.
    * Mogelijkheid om content te previewen en te publiceren naar verschillende kanalen.
    * Samenwerkingstools voor teamleden om samen aan content te werken.

## Contentful Experiences:
* Doel: Web-ervaringen samenstellen met behulp van content uit Contentful Studio.
* Functies:
    * Drag-and-drop-interface voor het plaatsen van componenten op een canvas.
    * Componenten: basiscomponenten (bijv. tekstblokken), structuurcomponenten (bijv. containers), design system-componenten (uit eigen bibliotheek), en herbruikbare patronen.
    * Hulpmiddelen voor het aanpassen van de stijl en het ontwerp van componenten.
    * Mogelijkheid om content te personaliseren en te targeten op specifieke doelgroepen.

## Samenwerking:
* Contentful Studio en Contentful Experiences werken samen om een compleet platform te bieden voor het creëren, beheren en leveren van digitale content.
* Content gecreëerd in Studio kan worden gebruikt in Experiences om boeiende web-interfaces te bouwen.
* Experiences kan content uit Studio halen en deze aanpassen voor specifieke doeleinden.

## Voordelen voor developers:
* Sneller ontwikkelen: Experiences biedt een visuele interface waarmee developers sneller web-interfaces kunnen bouwen zonder te hoeven coderen voor elke kleine aanpassing.
* Meer flexibiliteit: Developers kunnen hun eigen componenten en design systems integreren in Experiences, waardoor ze meer controle hebben over de look-and-feel van de web-interfaces.
* Minder handmatig werk: Content kan worden hergebruikt in verschillende Experiences, waardoor developers minder tijd kwijt zijn aan het dupliceren van content.

## Voordelen voor klanten en website-eigenaren:
* Snellere time-to-market: Contentful Experiences helpt teams om sneller web-interfaces te creëren en te publiceren, waardoor ze sneller kunnen inspelen op marktveranderingen en de concurrentie voorblijven.
* Verhoogde efficiëntie: Content kan worden hergebruikt in verschillende Experiences, waardoor teams tijd besparen en hun productiviteit verhogen.
* Verbeterde gebruikerservaring: Contentful Experiences maakt het mogelijk om gepersonaliseerde en responsive web-interfaces te creëren die aansluiten bij de behoeften van specifieke doelgroepen.

## Oplossingen en doeleinden:
* Contentful Studio en Contentful Experiences bieden een oplossing voor het creëren, beheren en leveren van digitale content op schaal.
* Ze zijn bedoeld om teams te helpen om boeiende en gepersonaliseerde web-ervaringen te creëren die hun doelgroepen aanspreken.

## Voor- en nadelen:
### Voordelen:
* Verhoogde efficiëntie
* Verbeterde samenwerking
* Meer flexibiliteit
* Snellere time-to-market
* Verbeterde gebruikerservaring

### Nadelen:
* Leercurve: Er is een kleine leercurve voor het gebruik van Contentful Studio en Contentful Experiences.
* Afhankelijkheid van platform: Contentful is een platform-as-a-service (PaaS), dus gebruikers zijn afhankelijk van Contentful voor het hosten en beheren van hun content.
* Kosten: Contentful is een betaalde service, dus er zijn kosten verbonden aan het gebruik van het platform.

## Beperkingen
Na de voor en nadelen genoemd te hebben zijn er nog een aantel beperkingen. Dit zijn geen nadelen maar meer onderdelen die je tegenhouden. 
* Lay-outs: Een van deze obstakels betreft de lay-outs. Het ontbreekt aan een methode om een lay-out te creëren waarbij bijvoorbeeld de header en footer standaard in een sjabloon worden geplaatst, terwijl de pagina's binnen dat sjabloon worden geladen.
* Vertalen: Het is op dit moment nog lastig om locales in te stellen binnen contentful studio. Je kan wel linken naar content-model entries die gebruik maken van locales maar dat werkt toch nog een beetje lastig. Hiervoor moet je eerst een apart content-model aanmaken en die linken naar de content van contentful-studio.

## Wat lost Contentful Studio op?
### Gemakkelijke aanpassing van content
Zonder programmeerkennis kunnen gebruikers gemakkelijk aangepaste elementen plaatsen op gewenste posities binnen de website. Dit betekent dat Scotch & Soda snel en eenvoudig hun eigen website kunnen maken zonder afhankelijk te zijn van ontwikkelaars voor kleine aanpassingen.

### Gebruik van contentmodellen voor vertaling
Hoewel het nodig is om contentmodellen toe te passen voor vertalingen, maakt Contentful Studio dit proces intuïtief. Zodra de contentmodellen zijn ingesteld, kunnen gebruikers eenvoudig hun eigen componenten verslepen naar de gewenste positie, wat resulteert in een efficiënte workflow voor het creëren van meertalige inhoud.
Efficiënte samenwerking: Contentful Studio faciliteert samenwerking tussen teamleden door middel van samenwerkingstools, waardoor ze gelijktijdig aan content kunnen werken en wijzigingen kunnen volgen in real-time.

### Snelheid en flexibiliteit
Door de visuele interface van Contentful Studio kunnen gebruikers snel en flexibel webcontent beheren en aanpassen. Dit stelt Scotch & Soda in staat om snel in te spelen op marktveranderingen en hun online aanwezigheid te verbeteren zonder lange ontwikkelcycli.

Waar ik zelf nog een knelpunt zie is het vertalen van content. Als je de website in meerdere talen wil tonen maak je gebruik van locales in Contentful. Je maakt dan content models waar je de vertaling in zet. Dit staat los van Contentful studio maar je kan de content models wel koppelen aan je componenten. Er is een optie om handmatig je componenten te vullen met content maar dit kan je niet vertalen. Ik heb hier uitgebreid naar gezocht en zelfs met [Contentful zelf besproken](https://github.com/Knetters/new-black-contentful-studio/wiki/Screen-shots#contentful-studio-discord) of dit niet toch mogenlijk was. Het maakt het voor de eindgebruiker van het systeem lastig om vertaalde content toe te voegen aangezien het nog best technisch is. Als dit simpeler kon zou het enorm helpen voor de UX en voor de DX. 

Als ontwikkelaars blijven een essentiële rol spelen in het maken en onderhouden van de componenten die gebruikers binnen Contentful Studio gebruiken om websites te bouwen. Contentful Studio biedt echter de tools om dit proces te stroomlijnen en maakt het gemakkelijker voor ontwikkelaars om samen te werken met niet-technische gebruikers zoals die bij Scotch & Soda.

Tot nu toe is de enige en correcte manier dus om je vertalingen in content modellen toe te passen. Wellicht is dit ook een goede manier omdat je dan je vertalingen op één centrale plek hebt staan. Ik zie in waarom dit de meest logische manier is maar voor mensen die alleen binnen Contentful studio willen werken is dit niet de makkelijkste optie.

## Conclusie
Contentful Studio en Contentful Experiences bieden een krachtige oplossing voor het creëren, beheren en leveren van digitale content op schaal, waardoor teams in staat zijn om boeiende en gepersonaliseerde webervaringen te creëren die hun doelgroepen aanspreken. Deze tools stellen gebruikers in staat om snel en flexibel content te beheren en aan te passen, zonder afhankelijk te zijn van diepgaande programmeerkennis.

Hoewel er voordelen zijn zoals efficiënte samenwerking, verbeterde gebruikerservaringen en snellere time-to-market, zijn er ook beperkingen, zoals een leercurve voor nieuwe gebruikers en de afhankelijkheid van het platform. Bovendien blijft het vertalen van content een uitdaging, waardoor het proces voor gebruikers nog technisch kan aanvoelen.

Desalniettemin bieden Contentful Studio en Contentful Experiences een waardevolle set tools voor zowel ontwikkelaars als eindgebruikers, waardoor het creëren en beheren van digitale content efficiënter en flexibeler wordt. Met voortdurende verbeteringen en mogelijkheden om uitdagingen aan te pakken, blijven deze platforms een belangrijke rol spelen in het digitaliseren van contentcreatie en -levering.