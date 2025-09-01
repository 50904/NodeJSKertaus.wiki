Näkymien tuottaminen Express-Handlebars-kirjatolla
Jotta palvelin osaa tuottaa Express-Handlebars-näkymät palvelin on alusettava käyttämään oikeita kirjastoja. Seuraavassa koodikatkelmassa on tyypilliset palvelimen asetukset. Esimerkissä sovellus on kirjoitettu tiedostoon app.js.

```handlebars
// NODE.JS-POHJAINEN WEB-PALVELIN EXPRESS-KIRJASTOLLA TOTEUTETTUNA
// ===============================================================

// KIRJASTOT
// ---------

const express = require('express');
const {engine} = require('express-handlebars');

// Luodaan palvelin
const app = express();

// Määritellään TCP-portti, jota palvelin kuuntelee
// Se luetaan ympärisömuuttujasta PORT tai jos sitä ei ole käytetään porttia 8080
const PORT = process.env.PORT || 8080;

// Määritellään polut kansioihin
// Määritellään polku staattisten tiedostojen kansioon
app.use(express.static('public'));

// Määritellään polku sivujen näkymiin
app.set('views', './views');

// Tehdään palvelimen express-asetukset
app.engine('handlebars', engine());
app.set('view engine','handlebars');
```

Edellä kuvatun koodin jälkeen kirjoitetaan palvelimen varsinainen ohjelmakoodi, jonka ytimen muodostaa URL-reititys. Viimeisenä riveinä app.js-tiedostossa on palvelimen käynnistys ja mahdolliset lokitulostukset.

```handlebars
app.listen(PORT)
console.log('Started server on port', PORT)
```