# Database
Om de data die word ingevuld op de signup pagina te kunnen opslaan en daarmee vervolgens te kunnen inloggen heb ik een database nodig. De database die ik hiervoor ga gebruiken is MongoDB, omdat dit redelijk makkelijk moet zijn om in te verbinden en het gratis is.

## MongoDB
Voor mijn database structure heb ik eerst een schema gemaakt in `User.js` hierin heb ik de volgende code gezet.
```
const mongoose = require('mongoose')

const userSchema = new mongoose.Schema({
    name: {
        type: String,
        required: true,
    },
    email: {
        type: String,
        required: true,
        unique: true,
    },
    password: {
        type: String,
        required: true,
    },
    confirmpassword: {
        type: String,
        required: true,
    },
    date: {
        type: Date,
        default: Date.now,
    }   
});

const User = mongoose.model('User', userSchema)

module.exports = User;
```
Dit zorgt ervoor dat MongoDB weet wat er moet worden opgeslagen in de database.

In mijn backend bestand `index.js` moet je eerst het schema ophalen doormiddel van `const User = require('./models/User');` Daarna kun je met BodyParser dingen die zijn ingevuld in de input velden ophalen. Dit word als volgt gedaan:
```
const newUser = new User({
   name: req.body.name,
   email: req.body.email,
   password: req.body.password,
   confirmpassword: req.body.confirm_password,
});
```
Met `newUser.save()` word de data die is opgeslagen in de variable newUser opgeslagen in de database. Deze data kan ook weer worden opgehaald doormiddel van het gebruik van `.find()` en `.lean()`.

Wat je hebt ingevuld in de input velden word als volgt zichtbaar in de database:

![Hoe de data word laten zien in MongoDB](https://github.com/Inevdhoven/blok-tech/blob/main/wiki_images/database_mongodb.png)