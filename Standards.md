# Coding Standards
Voor mijn projecten heb ik vaak een aantal standaards waar ik mij aan houd, zodat het voor mij maar ook voor anderen duidelijk is. Zo kijk ik naar comments in mijn code, heb ik een bepaalde mappen structuur, is mijn css op een bepaalde manier opgebouwd, enzovoort. 

## Mappen structuur
Voor dit project heb ik verschillende mapjes aangemaakt:
* Wiki images: Dit mapje is er voor alle afbeeldingen die ik nodig heb voor in mijn Wiki.
* Views: Hier zit alles kwa HTML/Handlebars bestanden in.
* Static: Hierin vind je de mapjes CSS, JS, img en SCSS. In het mapje CSS vind je style.css waarin alle css staat die word gebruikt voor dit project. Daarnaast is er ook nog een dev css bestand hierin komt alle compilde SCSS. In het mapje JS vind je het JavaScript bestand voor dit project. Dan heb je het mapje img waar alle afbeeldingen in staan die ik in mijn feature gebruik. Als laatste heb ik nog het mapje SCSS hierin komen alle SCSS bestanden die dan naar CSS worden gecompiled, dit heb ik nog niet overgezet waardoor nu nog style.css word ingeladen.
* Models: Hierin komen alle schemas voor mijn database.
* Data: Hierin staat het bestandje data.json waarmee ik eerst alle data niet dynamisch inlaad.

## Code comments
De comments die je vooral tegen komt in mijn code zijn er om uitleg te geven waar dat deel van de code over gaat. In de handlebars bestanden zul je niet snel een comment vinden, omdat je hier in de bestand naam al kunt zien waar het over gaat. In het CSS bestand heb ik boven elk onderdeel dat specifiek ergens over gaat een comment gezet met dat het bijvoorbeeld variabelen zijn of dat het code voor de signup pagina is.

In de JavaScript heb ik drie functies waar ook boven staat precies waar het over gaat. Daarnaast vind je hier ook comments met de sources die ik heb gebruikt.

## CSS structuur
Voor de CSS heb ik een eigen structuur die gebruik, zodat ik verschillende onderdelen makkelijk kan vinden. Zo begin ik boven aan altijd met de variabelen en daarna de algemene styling. Daarna ga ik van pagina naar pagina en gebruik ik voor iedere pagina een eigen id, zodat ik bepaalde styling kan overschrijven. Meer informatie over de structuur die ik gebruik kun je lezen op de volgende pagina [Component](https://github.com/Inevdhoven/blok-tech/wiki/Component).

## Handlebars
Voor mijn feature maak ik gebruik van Handlebars. Dit is een templating engine. Ik heb naar drie verschillende templating engine onderzoek gedaan dit kun je [hier](https://github.com/Inevdhoven/blok-tech/wiki/Templating-engine) lezen. Alle Handlebars bestanden staan in het mapje views. Het main bestand waar de HTML begint kun je in het mapje layout vinden. Verder is er ook nog een mapje partials in views hierin vind je alle onderdelen. Dit is nu alleen nog maar de header, omdat ik verder nog geen elementen heb die op meerdere pagina's voor komen. De header kan ik namelijk met `{{header}}` dynamisch inladen op andere pagina's.

## Formatters
Om mijn code netjes te laten inspringen maak ik gebruik van de formatter Prettier. Alleen hoeft deze extensie vaak niet veel te doen, omdat ik het vaak zelf al goed laat inspringen. Dit heb ik mijzelf namelijk door de jaren heen zo aangeleerd en ik kan er zelf ook niet tegen als het niet goed staat. Wat ik wel vaak door elkaar gebruik zijn de haaktjes "" en '', dit komt omdat ik gewent ben bij tekst "" te gebruiken en bij bijvoorbeeld het ophalen van een querySelector '' gebruik in JavaScript. Dit heb ik een keer zo aangeleerd en vind ik lastig om niet meer zo te gebruiken. Op zo'n moment ik Prettier voor mij erg handig.