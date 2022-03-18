# Component
Bookbuddy is een matching app. De app bestaat nu alleen nog uit signup, login en account aanpassen. Deze pagina’s bestaan nu voor geen groot deel uit HTML met Handlebars, de pagina’s zijn gestyled met CSS en ik heb ook JavaScript toegevoegd. Bookbuddy is nu alleen geschikt voor desktop.

## HTML 
De html begint in de `main.handlebars`, de header word ingeladen via een partial `header.handelbars`. In home.handlebars heb ik een section met daarin een div. Ik heb hier voor een `div` gekozen, omdat de witte achtergrond niet over de hele sectie moest komen maar alleen om de tekst en buttons. De witte achtergrond heeft dus niet echt een functie waardoor ik voor een `div` heb gekozen. Dan word daarin een `h2` ingeladen, omdat er via de header al een `h1` word ingeladen. 

Op de pagina `signup.handlebars` word de header weer ingeladen en daarnaast word een formulier getoond. Hiervoor gebruik ik de volgende elementen `form`, `fieldset`, `legend`, `label` en `input`. 

![Signup HTML](https://github.com/Inevdhoven/blok-tech/blob/main/wiki_images/signup_html.png)

Ook op de pagina `login.handlebars` en `account.handlebars` maak ik gebruik van een `form` met `fieldset`, `legend`, `label` en `input` velden. 

## CSS
Op het moment word er gebruik gemaakt van een CSS pagina. Hierin maak ik gebruik van variabelen voor kleuren en de lettertypes die ik gebruik. Het CSS bestand is verder opgedeeld in eerst een deel algemene CSS en daarna per pagina de css die bij die pagina hoort. Voor mijn CSS heb ik een beetje een structuur zo begin ik bij elk element met de `background`, daarna ga ik naar de `width` en `height`, `padding`, `border`, `margin`, dan `display` met het gene dat daarbij hoort en dan komt de rest. 

Variabelen die ik gebruik: <br>
![Voorbeeld CSS variabelen](https://github.com/Inevdhoven/blok-tech/blob/main/wiki_images/variabelen_css.png)

De CSS structuur die ik gebruik:<br>
![Voorbeeld CSS structuur](https://github.com/Inevdhoven/blok-tech/blob/main/wiki_images/voorbeeld_structuur.png)

### Pre/Post processors
Voor dit project maak ik gebruik van CSS variabelen om de kleuren en lettertypes makkelijker te kunnen aangeven (Zie afbeelding bij CSS). Verder maak ik geen gebruik van pre proccesors. Het was de bedoeling om ook SCSS te gaan gebruiken, maar hier heb ik helaas niet genoeg tijd voor gehad. Verder heb ik voor het onderdeel post processor een Autoprefixer gebruikt om mijn code te prefixen, waardoor de CSS beter is voor de verschillende browsers die er zijn. De Autoprefixer heb ik vooral gebruikt voor de elementen van felxbox, zodat er bijvoorbeeld -ms- voor komt te staan. Hieronder zal ik een afbeelding plaatsen. 

![Pre/Post processors](https://github.com/Inevdhoven/blok-tech/blob/main/wiki_images/post_processor.png)

## JavaScript
Ik heb voor de hele app voor het frontend gedeelte een JavaScript bestand. Het bestandje is een soort van in tweeën verdeeld met een deel dat gaat over de signup en een deel dat gaat over de login. Bovenin heb ik een functie die kijkt of het e-mailadres dat is ingevuld wel een e-mailadres is. Daaronder zie je het gedeelte over de signup hier heb ik eerst een aantal variabelen die ik aanmaak om in de functie te gebruiken. Deze staan erbuiten omdat deze ook voor het login gedeelte worden gebruikt. Voor de functions van signup en login maak ik gebruik van ES6 dit kun je zien aan de arrows die ik gebruik in de functies. 

```
formSignup.addEventListener('submit', (event) => {});
```

### API
Voor dit project heb ik ook een API toegevoegd, via die API krijgt de gebruiker bij het aanmaken van een account en inloggen een boeken tip die random word ingeladen. Hiervoor heb ik de API Book API gebruikt van [New York Times](https://developer.nytimes.com/) gebruikt.