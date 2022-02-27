# Progress
## Week 1
De eerste opdrachten gingen redelijk goed, soms was het wel even moeilijk. Maar na Googlen of een vraag stellen kon ik vaak weer verder. Ik heb nu een redelijke opzet en weet nu wat ik wil gaan maken. Dit kun je allemaal vinden in de verschillende pagina's van mijn Wiki. 

Voor Frontend heb ik wat onderzoek gedaan. Ik weet nog niet waar ik dit moet plaatsen dus ik zet het even hier.
### Progressive enhancement
#### Wat is progressive enhancement?
Progressive enhancement is een principe die word gebruikt bij het maken van websites en webapplicaties die moderne technologieën gebruiken, zodat deze moderne technologieën toch zullen werken in browsers die deze functies niet ondersteunen. Dit is ook handig voor mensen met een functiebeperking die websites gebruiken terwijl ze bijvoorbeeld JavaScript hebben uitgezet, daarnaast is het ook handig voor mensen met een trage internet verbinding. Bij deze mensen word de basisversie van de website of webapplicatie die volledig werkt laten zien.
https://onlinemarketingagency.nl/marketingtermen/progressive-enhancement/ 

#### Waarom progressive enhancement toevoegen?
Wanneer je progressive enhancement toevoegt aan je website word je website beter accessibele, omdat iedereen de content van je website kan zien. Daarnaast kan het ook zorgen voor betere cross-browser en cross-device support.

#### Look for inspiration, what components do you see in the wild that will fit your matching application?
Instagram.com - Sign up en login

Bol.com - Kies een categorie

Bol.com - Filteren, op taal

Goodreads - Navbar 

TikTok - Navbar

#### What will be done server-side, what will be done client-side?
Wanneer je als gebruiker een account aan het aanmaken bent, word er wanneer je alles hebt ingevuld aan de client side een request gestuurd naar de server side. De server side checkt dan of alles wat is ingevuld goed is of niet en stuurt dan een response naar de client dat bijvoorbeeld het e-mailadres niet goed is ingevuld omdat er geen @ is gebruikt of dat het wachtwoord bepaalde tekens mist. De response van de server side kan ook goed zijn en dat dan het account is aangemaakt en alles wat is ingevuld word in een database opgeslagen.

#### Are you going to use web API's on the client to enhance the user experience?
* Wat is een API?
  - Een API is een boodschapper die verzoeken op neemt en het systeem vertelt wat jij wilt doen en geeft dan antwoord.
  - Een web API is een API die via het internet reist. Je hebt de client die de API op roept en de server die daarop reageert.
  - Een voorbeeld is: als je met het vliegtuig bijvoorbeeld op vakantie wilt ga je bij een service online vliegtickets boeken. De gegevens van de vliegtickets die worden laten zien op basis van de data, aantal personen en plaats waarvan en naar toe wilt die je hebt ingevuld worden uit een API van vliegtuigmaatschappijen gehaald.

Ja, een API om ervoor te zorgen dat wanneer de gebruiker een formulier invult of aan het chatten is altijd op dezelfde plek blijft ook wanneer hij/zij de schermgrootte veranderd of van portrait naar landscape gaat. Dit wil ik doen met de Resize Observer API. Misschien is Geolocation ook handig, wanneer je op locatie iemand zoekt om ook daadwerkelijk mee af te kunnen spreken.

**Dit is een third party API:**
Ja, dit wil ik toepassen, zodat de gebruikers van de app boeken kunnen zoeken in de app en deze kunnen toevoegen aan hun favorieten en aan recent gelezen.

#### What will happen if JavaScript is disabled? Will it degrade gracefully to HTML & CSS?
Als de JavaScript word uitgezet kan je bij mijn matching app geen account meer aanmaken, omdat hier JavaScript voor nodig is. Dan zijn de velden nog wel zichtbaar door de HTML en CSS, maar het is niet meer mogelijk om de ingevulde velden te verzenden. 

## Week 2
Deze week heb ik tot nu toe vooral aan Project en Frontend gewerkt. Zo heb ik het onderzoek wat ik in de les heb gedaan van Frontend zoveel mogelijk proberen af te maken. Voor Project ben ik druk bezig geweest met de readme.md, hier heb ik onderzoek naar gedaan en ik heb een begin gemaakt aan mijn eigen readme.md. Dan heb ik ook onderzoek gedaan naar verschillende licenties en heb ik voor MIT gekozen. Ook heb ik onderzoek gedaan naar [Git strategie](https://github.com/Inevdhoven/blok-tech/wiki/Git) en gekeken naar wat ik wil dit kun je hier vinden. Als laatste ben ik begonnen met het bouwen van mijn prototype met HTML en CSS. Deze heb ik nu voor een groot deel staan als desktop versie. Mijn [prototype](https://github.com/Inevdhoven/blok-tech/wiki/Design) had ik eerst in XD gemaakt om hem beter na te kunnen bouwen.

Het onderzoek naar de readme en license:
### Popular README.mds
**De readmes die ik heb bekeken zijn:**
* Laravel https://github.com/laravel/laravel/blob/9.x/README.md 
* Nodejs https://github.com/nodejs/node/blob/master/README.md 
* Font Awesome https://github.com/FortAwesome/Font-Awesome/blob/6.x/README.md 

#### What do they all heave in common?
* Ze hebben allemaal hun logo boven aan de readme.
* Onder het logo hebben ze allemaal een klein stukje over wat ze doen en wie ze zijn.
* Ze hebben allemaal een stukje over de license.

#### How are they structured?

Ze zijn allemaal opgedeeld in verschillende kopjes. Aan de bovenkant van de readme staat duidelijk wie zij zijn en wat het is. Dan hebben sommige daaronder een inhoudsopgaven wanneer de readme wat langer is, andere hebben dat niet. Verschillende onderdelen zijn opgedeeld als een lijst anderen zij gewoon kleine alinea’s tekst. 

De kopjes zijn duidelijke verdeeld er is een heading 1 en dan hebben ze verschillende heading 2s wanneer er dan nog meer subkopjes zijn hebben ze heading 3s. 

### License
**What’s the difference between each license?**
#### MIT
De MIT licentie is een korte licentie met voorwaarde die alleen het behoud van copyright en licentievermelding vereisen. Verschillende dingen mogen onder andere voorwaarden en zonder broncode worden verspreid.

De rechten die je hebt met deze licentie zijn: de code mag commercieel gebruikt worden, het deel met de licentie mag verspreid worden, het materiaal van de licentie mag gewijzigd worden en als laatste mag de code privé worden gebruikt.

Het deel met de licentie moet altijd een kopie bevatten van de licentie- en copyrightkennisgeving. 

De beperkingen die deze licentie heeft is op betrouwbaarheid op aansprakelijkheid en ook zijn er beperkingen op garantie.

#### Apache License 2.0
Het belangrijkste van deze licentie zijn het behouden van copyright en licentiekennisgevingen vereisen. De gelicentieerde werken met aanpassingen en grotere werken mogen onder andere voorwaarden en zonder broncode worden verspreid.

De rechten die je hebt met deze licentie zijn: de code mag  commercieel gebruikt worden, het deel dat een licentie heeft mag verspreid worden, er mogen wijzigingen worden aangebracht. Als laatste mag de code privé worden gebruikt en worden aangepast.

Bij de code moet altijd de licentie- en copyrightkennisgeving worden bijgevoegd, ook moeten alle wijzigingen worden gedocumenteerd.

De beperkingen aan deze licentie zijn dat de betrouwbaarheid op het gebied van aansprakelijkheid beperkingen heeft, daarnaast staat in deze licentie dat ze geen merkrechten verlenen. Als laatste biedt deze licentie geen garantie.

#### GNU General Public License v3
Met GNU GPLv3 kunnen mensen bijna alles doen wat ze willen met je project, behalve het verspreiden van de closed sources versie.

De rechten die je bij GPL v3 allemaal hebt zijn: de code mag je commercieel gebruiken, je mag wijzigingen aanbrengen in de code, je mag de code verspreiden, ook mag de code privé worden gebruikt. 

Wanneer je de code gebruikt moet je wel de bron bekendmaken, daarnaast moet je ook een copy van de licentie en copyrightkennisgeving erbij plaatsen, wijzigingen moeten worden gedocumenteerd en wijzigingen moeten onder dezelfde licentie worden vrijgegeven.

Wat beperkend is aan deze licentie is dat de betrouwbaarheid niet heel goed is. Zo is er een beperking op aansprakelijkheid. Daarnaast bied de licentie geen garantie.

#### Which one is suitable for this project?
Ik denk dat voor dit project de license MIT het beste past, omdat dit geen groot project is en er daarom niet veel eisen aan hoeven te zitten. Daarnaast is deze licentie kort waardoor anderen deze makkelijk kunnen lezen en begrijpen.
