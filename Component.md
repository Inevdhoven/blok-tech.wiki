# Component
Bookbuddy is een matching app. De app bestaat nu alleen nog uit signup, login en account aanpassen. Deze pagina’s bestaan nu voor geen groot deel uit HTML met Handlebars, de pagina’s zijn gestyled met CSS en ik heb ook JavaScript toegevoegd. Bookbuddy is nu alleen geschikt voor desktop.

## HTML 
De html begint in de `main.handlebars`, de header word ingeladen via een partial `header.handelbars`. In home.handlebars heb ik een section met daarin een div. Ik heb hier voor een `div` gekozen, omdat de witte achtergrond niet over de hele sectie moest komen maar alleen om de tekst en buttons. De witte achtergrond heeft dus niet echt een functie waardoor ik voor een `div` heb gekozen. Dan word daarin een `h2` ingeladen, omdat er via de header al een `h1` word ingeladen. 

Op de pagina `signup.handlebars` word de header weer ingeladen en daarnaast word een formulier getoond. Hiervoor gebruik ik de volgende elementen `form`, `fieldset`, `legend`, `label` en `input`. 

Ook op de pagina `login.handlebars` maakt ik gebruik van een `form` met `fieldset`, `legend` en `input` velden. 

## CSS
Op het moment word er gebruik gemaakt van een CSS pagina. Hierin maakt ik gebruik van variabelen voor kleuren en de lettertypes die ik gebruik. Het CSS bestand is verder opgedeeld in eerst een deel algemene CSS en daarna per pagina de css die bij die pagina hoort. Voor mijn CSS heb ik een beetje een structuur zo begin ik bij elk element met de `background`, daarna ga ik naar de `width` en `height`, `padding`, `border`, `margin`, dan `display` met het gene dat daarbij hoort en dan komt de rest. 

## JavaScript
Ik heb voor de hele app voor het frontend gedeelte een JavaScript bestand. De bestandje is een soort van in tweeën verdeeld met een deel dat gaat over de signup en een deel dat gaat over de login. Bovenin heb ik een functie die kijkt of het e-mailadres dat is ingevuld wel een e-mailadres is. Daaronder zie je het gedeelte over de signup hier heb ik eerst een aantal variabelen die ik aanmaak om in de functie te gebruiken. Deze staat erbuiten omdat deze ook voor en login gedeelte worden gebruikt.
