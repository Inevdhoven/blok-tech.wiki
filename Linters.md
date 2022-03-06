# Linters
Een linter is een tool die je helpt om je code te verbeteren. Dit wordt gedaan doormiddel van het analyseren van de source code. De term linter komt van lint dat c source code analyseerde. Dit was gemaakt door computer scientist Stephen C. Johnson. Linting is belangrijk om ervoor te zorgen dat er minder errors in je code staan en om de kwaliteit van je code te verbeteren.

## Hoe werkt een linting tool?
1. Schrijf de code.
2. Compile de code.
3. Analyseer het met een linter.
4. Bekijk de bugs die zijn gevonden door de tool.
5. Verbeter de code om de bugs op te lossen.
6. Koppel modules, wanneer de code geen bugs meer heeft.
7. Analyseer de modules met de linter.
8. Voer een codebeoordeling uit.

## Wanneer is het slim om het te gebruiken?
Het is slim om de linter al vroeg in het development process te gebruiken al voordat je code word getest en gereviewt. Dit voorkomt dat er extra tijd moet worden besteed aan het vinden van errors, waardoor het reviewen en testen makkelijker en sneller verloopt.

## Wat zijn de voordelen van linters?
* Ze helpen het voorkomen van fouten in je code, waardoor er minder fouten hun weg vinden bij productie.
* Linters zorgen er ook voor dat je code leesbaar, onderhoudbaar en consistenter wordt. Dit kan vooral handig zijn wanneer je in een team werkt, door bepaalde regels toe te passen.
* Ze kunnen zorgen voor veiligere en beter presterende code. Niet alle linters doen dit maar er zijn er een aantal die hier wel voor zorgen.
* Linters kunnen je meer leren over de kwaliteit van de code die je schrijft.

Er zijn veel verschillende linters die je kunt downloaden. Voor dit project ga ik drie verschillende JavaScript linters bekijken, omdat ik met dit project mij vooral ga focussen op het schrijven van JavaScript. Ik ga JSLint, ESLint en JSHint bekijken, omdat ik deze vaak tegen kom in de artikelen die ik tot nu toe heb gelezen/bekeken voor mijn onderzoek over linters.

## JSLint
### Voordelen:
* JSLint bestaat al erg lang.
* Je kan ermee JSON en JavaScript processen. 
* Wanneer je JSLint naar de code laat kijken, krijg je meteen de error te zien die ik je code zitten.

### Nadelen:
* Je kunt er geen custom regels aan toevoegen.
* Je kunt ook geen features uitzetten.
* Is al langere tijd niet meer geüpdate.

## ESLint
### Voordelen:
* Is erg populair en word door veel developers gebruikt voor het linting JavaScript.
* ESLint is er flexibel, om je het kunt customizen naar hoe jij het wilt en je kunt ook de functies uitbreiden met plugins.
* Je kunt aangeven welke JavaScript taal je wilt ondersteunen tijdens het lintingproces.
* Heeft een goede ES6 support.
* Geeft duidelijke warnings en error berichten.
* Heeft een duidelijke en uitgebreide documentatie.
* De errors in de terminal worden erg duidelijk aangegeven met een kleurtje en in een duidelijke lijst.

### Nadelen:
* Op sommige punten kan de documentatie verwarrend zijn.
* Het kan voor beginners moeilijk zijn om het te installeren.
* Je moet van te voren aangeven wat je gebruikt doormiddel van het beantwoorden van vragen in de terminal.

## JSHint
### Voordelen:
* Je kunt alle linting opties veranderen naar hoe jij het wilt hebben.
* Je kunt het voor vanilla JavaScript gebruiken, maar JSHint supports ook verschillende andere JavaScript libraries zoals jQuery, Node.js, Mocha en Mootools.
* JSHint werkt snel.
* Je kunt per folder een nieuwe .jshintrc file aanmaken waar je aan kunt geven waar JSHint naar moet kijken.

### Nadelen:
* Je moet voordat je het echt goed wil gebruiken een .jshintrc aanmaken waar je moet aangeven waar JSHint naar moet kijken.
* D errors worden een stuk minder duidelijk aangegeven als bij ESLint in de terminal.

## Conclusie
Als ik tussen deze drie zou moeten kiezen, zou ik toch voor ESLint gaan, omdat deze het populairste is onder developers. Daarnaast vind ik het erg fijn als iets op een duidelijk manier word weer gegeven, zoals bij ESLint de errors met een kleurtje en in een duidelijke lijst word weergegeven in de terminal. Dat is dan ook al een van de redenen waarom ik niet voor JSLint of JSHint heb gekozen. Ook heb ik voor ESLint gekozen om dat het duidelijke warnings en errors geeft, er een uitgebreide documentatie is en je het doormiddel van de vragen die ze stellen bij het installeren je het helemaal kan customizen naar hoe ik het wil hebben.