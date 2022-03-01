# Progressive enhancement
## Wat is progressive enhancement?
Progressive enhancement is een principe die word gebruikt bij het maken van websites en webapplicaties die moderne technologieën gebruiken, zodat deze moderne technologieën toch zullen werken in browsers die deze functies niet ondersteunen. Dit is ook handig voor mensen met een functiebeperking die websites gebruiken terwijl ze bijvoorbeeld JavaScript hebben uitgezet, daarnaast is het ook handig voor mensen met een trage internet verbinding. Bij deze mensen word de basisversie van de website of webapplicatie die volledig werkt laten zien.

## Waarom progressive enhancement toevoegen?
Wanneer je progressive enhancement toevoegt aan je website word je website beter accessibele, omdat iedereen de content van je website kan zien. Daarnaast kan het ook zorgen voor betere cross-browser en cross-device support.

## Look for inspiration, what components do you see in the wild that will fit your matching application?
Instagram.com - Sign up en login

Bol.com - Kies een categorie

Bol.com - Filteren, op taal

Goodreads - Navbar 

TikTok - Navbar

## What will be done server-side, what will be done client-side?
Wanneer je als gebruiker een account aan het aanmaken bent, word er wanneer je alles hebt ingevuld aan de client side een request gestuurd naar de server side. De server side checkt dan of alles wat is ingevuld goed is of niet en stuurt dan een response naar de client dat bijvoorbeeld het e-mailadres niet goed is ingevuld omdat er geen @ is gebruikt of dat het wachtwoord bepaalde tekens mist. De response van de server side kan ook goed zijn en dat dan het account is aangemaakt en alles wat is ingevuld word in een database opgeslagen.

## Are you going to use web API's on the client to enhance the user experience?
* Wat is een API?
  - Een API is een boodschapper die verzoeken op neemt en het systeem vertelt wat jij wilt doen en geeft dan antwoord.
  - Een web API is een API die via het internet reist. Je hebt de client die de API op roept en de server die daarop reageert.
  - Een voorbeeld is: als je met het vliegtuig bijvoorbeeld op vakantie wilt ga je bij een service online vliegtickets boeken. De gegevens van de vliegtickets die worden laten zien op basis van de data, aantal personen en plaats waarvan en naar toe wilt die je hebt ingevuld worden uit een API van vliegtuigmaatschappijen gehaald.

Ja, een API om ervoor te zorgen dat wanneer de gebruiker een formulier invult of aan het chatten is altijd op dezelfde plek blijft ook wanneer hij/zij de schermgrootte veranderd of van portrait naar landscape gaat. Dit wil ik doen met de Resize Observer API. Misschien is Geolocation ook handig, wanneer je op locatie iemand zoekt om ook daadwerkelijk mee af te kunnen spreken.

**Dit is een third party API:**
Ja, dit wil ik toepassen, zodat de gebruikers van de app boeken kunnen zoeken in de app en deze kunnen toevoegen aan hun favorieten en aan recent gelezen.

## What will happen if JavaScript is disabled? Will it degrade gracefully to HTML & CSS?
Als de JavaScript word uitgezet kan je bij mijn matching app geen account meer aanmaken, omdat hier JavaScript voor nodig is. Dan zijn de velden nog wel zichtbaar door de HTML en CSS, maar het is niet meer mogelijk om de ingevulde velden te verzenden.