Asennetaan node.js-ympäristö, jollei sitä ole koneessa ennestään. Lataus tapahtuu osoitteesta: https://nodejs.org/en. Visual Studio Codeen voi lisätä Node-projekteja varten npm Intellisense-laajennuksen, joka helpottaa komentojen kirjoittamista. Projektia varten luodaan repositorio Githubiin. Repositorioon luodaan gitignore-tiedosto, jonka malliksi valitaan Node.

Kun repositorio on kloonattu paikalliselle koneelle, luodaan package.json-tiedosto, joka sisältää sovelluksen perustiedot ja listaa asennetut kirjastot. Luonti tapahtuu komennolla npm init Esimerkkisovellus tallennetaan nimellä app.js ja sitä varten asennetaan express- ja express-handlebars-kirjastot:

`npm install express`

`npm install express-handlebars`

```handlebars

{
  "name": "node-express-perusharjoitus",
  "version": "1.0.0",
  "description": "Harjoitellaan node-palvelimen koodausta",
  "main": "app.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "repository": {
    "type": "git",
    "url": "git+https://github.com/TiViOpetus/Node-Express-perusharjoitus.git"
  },
  "keywords": [
    "Node"
  ],
  "author": "MikaV",
  "license": "ISC",
  "bugs": {
    "url": "https://github.com/TiViOpetus/Node-Express-perusharjoitus/issues"
  },
  "homepage": "https://github.com/TiViOpetus/Node-Express-perusharjoitus#readme",
  "dependencies": {
    "express": "^5.1.0",
    "express-handlebars": "^8.0.3",
    "nodemon": "^3.1.10"
  }
}
```

Jotta palvelinta ei tarvitse jatkuvasti käynnistää koodimuutosten jälkeen voi asentaa nodemon-sovelluksen komennolla `npm install nodemon`. Tarvittaessa komennon perään voi lisätä argumentin -g jolloin laajennus on käytettävissä kaikissa Node-projekteissa.