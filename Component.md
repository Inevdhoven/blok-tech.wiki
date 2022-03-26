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
Ik heb voor de hele app voor het frontend gedeelte een JavaScript bestand `script.js`. Het bestandje is verdeeld met een deel dat gaat over de signup, login, account en een deel dat gaat over de API. Bovenin heb ik een functie die kijkt of het e-mailadres dat is ingevuld wel een e-mailadres is. 

```
// Source https://codepen.io/FlorinPop17/pen/OJJKQeK
function isEmail(email) {
    return /^(([^<>()\[\]\\.,;:\s@"]+(\.[^<>()\[\]\\.,;:\s@"]+)*)|(".+"))@((\[[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}])|(([a-zA-Z\-0-9]+\.)+[a-zA-Z]{2,}))$/.test(email);
}
```

Daaronder zie je het gedeelte over de signup, hier heb ik eerst een aantal variabelen die ik aanmaak om in de functies te gebruiken. Voor alle formulieren kijk ik eerst of het formulier wel op de pagina staat, zodat de code voor signup bijvoorbeeld niet wordt gebruikt wanneer je op de login pagina bent. Daarna begin ik de function met wanneer het formulier wordt ge-submit dan wordt er gekeken of er bijvoorbeeld geen lege velden zijn en dat wat er is ingevuld wel correct is en dat de wachtwoorden die zijn ingevuld wel gelijk zijn aan elkaar. Wanneer dit het geval kan de gebruiker door gaan naar de volgende pagina, maar wanneer dit niet het geval is gaat hij naar de else en wordt het submitten van de pagina tegen gehouden met `event.preventDefault()`. Dan word er doormiddel van de if else statements gekeken wat er niet goed is ingevuld.

Bij de eerste if else statement wordt gekeken of het veld name wel is ingevuld, wanneer het veld leeg is word er een error message laten zien dat er geen naam is ingevuld. Bij de tweede if else statement word naar het email veld gekeken. Hier maak ik gebruik van de functie boven aan de pagina `isEmail()`. Eerst word er gekeken of het veld wel is ingevuld, daarna word er met `isEmail()` of het geen e-mailadres is wanneer dit het geval is komt er een error message, wanneer het e-mailadres correct is gebeurd er niks. Wanneer eerst het e-mailadres incorrect was en daarna weer goed worden de error messages verwijderd. Bij het laatste onderdeel word gekeken naar het wachtwoord en herhaal wachtwoord. Wanneer deze niet leeg zijn word er gekeken of de values van deze velden gelijk zijn aan elkaar. Als dit niet het geval is komt er een error.

```
// Signup
const formSignup = document.querySelector('#formsignup');
const errorMessageName = document.querySelector('.messagename');
const errorMessageEmail = document.querySelector('.messageemail');
const errorMessagePass = document.querySelector('.messagepassword');

if (formSignup) {
    formSignup.addEventListener('submit', (event) => {
        const signupName = document.querySelector('#name');
        const signupEmail = document.querySelector('#email');
        const signupPass = document.querySelector('#password');
        const signupConfirmPass = document.querySelector('#confirm_password');

        if (signupName.value.length != 0 && isEmail(signupEmail.value) && signupPass.value.length != 0 && signupPass.value == signupConfirmPass.value) {
            console.log('Het werkt denk ik');
        } else {
            event.preventDefault();

            if (signupName.value.length != 0) {
                console.log('Er is een naam ingevuld.');
                errorMessageName.classList.remove('errormessage');
                signupName.classList.remove('error');
            } else {
                console.log('Er is geen naam ingevuld.');
                signupName.classList.add('error');
                errorMessageName.classList.add('errormessage');
                errorMessageName.innerHTML = 'Er is geen naam ingevuld.';
            }

            // De else if en esle heb ik van https://codepen.io/FlorinPop17/pen/OJJKQeK
            if (signupEmail.value.length == 0) {
                console.log('Er is geen email ingeuld.');
                signupEmail.classList.add('error');
                errorMessageEmail.classList.add('errormessage');
                errorMessageEmail.innerHTML = 'Er is geen emailadres ingevuld.';
            } else if (!isEmail(signupEmail.value)) {
                console.log('Dit is geen geldig emailadres.');
                signupEmail.classList.add('error');
                errorMessageEmail.classList.add('errormessage');
                errorMessageEmail.innerHTML = 'Er is geen geldig emailadres ingevuld.';
            } else {
                console.log('Het emailadres is goed.');
                errorMessageEmail.classList.remove('errormessage');
                signupEmail.classList.remove('error');
            }

            if (signupPass.value.length != 0) {
                if (signupPass.value == signupConfirmPass.value) {
                    console.log('je wachwoord is hetzelfde');
                    errorMessagePass.classList.remove('errormessage');
                    signupPass.classList.remove('error');
                    signupConfirmPass.classList.remove('error');
                } else {
                    console.log('je wachtwoord is niet gelijk');
                    signupPass.classList.add('error');
                    signupConfirmPass.classList.add('error');
                    errorMessagePass.classList.add('errormessage');
                }
            } else {
                console.log('wachtwoord mag niet leeg zijn');
                errorMessagePass.classList.add('errormessage');
                errorMessagePass.innerHTML = 'Er is geen wachtwoord ingevuld.';
                signupPass.classList.add('error');
                signupConfirmPass.classList.add('error');
            }
        }
    });
}
``` 

Bij login gebeurt er ongeveer hetzelfde. Nu word er alleen nog maar naar het e-mailadres en het wachtwoord gekeken. Boven in de function gebeurd er wel nog wat anders. Wanneer er een fout wachtwoord word ingevuld wordt de pagina opnieuw geladen. Deze code zorgt ervoor dat het e-mailadres dat is ingevuld word opgeslagen en blijft staan, op deze manier hoeft de gebruiker deze niet helemaal opnieuw in te vullen.

```
// Login
const formLogin = document.querySelector('#formlogin');
const loginEmail = document.querySelector('#formlogin #email');
const loginPass = document.querySelector('#formlogin #password');

if (formLogin) {

    // Source https://stackoverflow.com/questions/901115/how-can-i-get-query-string-values-in-javascript
    const urlParams = new URLSearchParams(window.location.search);
    const emailParam = urlParams.get('email');

    if(emailParam) {
        loginEmail.value = emailParam;
    }

    console.log(myParam);
    
    formLogin.addEventListener('submit', (event) => {
        if (isEmail(loginEmail.value) && loginPass.value.length != 0) {
            console.log('Volgensmij werkt het!!!');
        } else {
            event.preventDefault();

            // De else if en esle heb ik van https://codepen.io/FlorinPop17/pen/OJJKQeK
            if (loginEmail.value.length == 0) {
                console.log('Er is geen email ingeuld.');
                loginEmail.classList.add('error');
                errorMessageEmail.classList.add('errormessage');
                errorMessageEmail.innerHTML = 'Er is geen emailadres ingevuld.';
            } else if (!isEmail(loginEmail.value)) {
                console.log('Dit is geen geldig emailadres.');
                loginEmail.classList.add('error');
                errorMessageEmail.classList.add('errormessage');
                errorMessageEmail.innerHTML = 'Er is geen geldig emailadres ingevuld.';
            } else {
                console.log('Het emailadres is goed.');
                errorMessageEmail.classList.remove('errormessage');
                loginEmail.classList.remove('error');
            }

            if (loginPass.value.length != 0) {
                console.log('Het wachtwoord is ingevuld');
                loginPass.classList.remove('error');
                errorMessagePass.classList.remove('errormessage');
            } else if (loginPass.value.length == 0) {
                console.log('Wachtwoord mag niet leeg zijn');
                errorMessagePass.classList.add('errormessage');
                errorMessagePass.innerHTML = 'Er is geen wachtwoord ingevuld.';
                loginPass.classList.add('error');
            } else {
                console.log('Wachtwoord is niet correct');
                errorMessagePass.classList.add('errormessage');
                loginPass.classList.add('error');
            }
        }
    });
}
```

Dan is er ook nog een stuk code voor account, hier gebeurd ongeveer het zelfde als bij signup, er word gecheckt of alle velden wel zijn ingevuld en of wat is ingevuld wel correct is.

Voor de functions van signup, login en account maak ik gebruik van ES6 dit kun je zien aan de arrows die ik gebruik in de functies. 

```
formSignup.addEventListener('submit', (event) => {});
```

### API
Voor dit project heb ik ook een API toegevoegd, via die API krijgt de gebruiker bij het aanmaken van een account en inloggen een boeken tip die random word ingeladen. Hiervoor heb ik de Book API gebruikt van [New York Times](https://developer.nytimes.com/) gebruikt. In de afbeelding hieronder zie je dat ik eerst de URL in een variable stop. Deze URL is nodig om de verschillende boek titels in te laden. Daaronder heb ik een function geplaatst die ervoor zorgt dat dat er random iets in kan worden geladen. Deze gebruik ik in de functie eronder. De function `getApi()` zorgt ervoor dat eerst de data van de URL word opgehaald en in de variabel response word gestopt, van deze data wordt in de variable data JSON gemaakt, zodat het makkelijker is om de titels van de boeken uit te halen. In de if statement zorg ik dat in `bookTip` de plek selecteer waar ik de titels in wil laden. In `titleBook` ga ik opzoek naar de top tien Young Adult boeken en dat er random een van de tien word opgehaald. Dan zorg ik er als laatst voor in de if statement dat deze titel word getoond in de HTML.

![Code om API in te laden](https://github.com/Inevdhoven/blok-tech/blob/main/wiki_images/api_code.png)