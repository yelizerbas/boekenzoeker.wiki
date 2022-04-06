# Performance & Optimisation

## Node.js compression middleware

Features include deflation and gzip.
Compression middleware zorgt ervoor dat het aantal data wat gedownload moet worden van een website of app veel kleiner wordt. Zo runt alles veel beter wanneer de gebruiker de site bezoekt.

`$ npm install compression`

## API

`const compression = require('compression')`

## Image compression met Multer en Sharp
 Alles wordt tegenwoordig erg snel ingeladen, maar dit kan altijd sneller. We gaan kijken naar hoe afbeeldingen sneller ingeladen kunnen worden op een pagina door middel van Express, Multer en Sharp. 
 
Om te beginnen moet je eerst Multer en Express gedownload hebben. In ons geval hebben wij dat al gedaan dus slaan we dat over in dit stukje onderzoek. Dit is waar we mee beginnen:

```
const express = require("express");
const multer = require("multer");

const app = express();
const storage = multer.memoryStorage();
const upload = multer({ storage });

app.use(express.static("./uploads"));

app.get("/", (req, res) => {
 return res.json({ message: "Hello world 🔥" });
});

app.listen(3000);
```

We beginnen met een maken van een eindpunt om een http-request te doen met app.post. De middleware wordt ook toegevoegd, en er wordt maar 1 bestand geuploard die ‘picture’ heet.
```
app.post("/", upload.single("picture"), async (req, res) => {
 // The logic goes here.
});
```

De volgende stap is om te kijken of het mapke ‘uploads’ daadwerkelijk bestaat. Zo niet, vragen wij of het mapje voor ons gemaakt kan worden d.m.v Node.js. Daar is een module voor, die fs heet. Je ziet dus staan dat als het mapje niet bestaat het wordt aangemaakt met fs.dkdirSync. 
```
app.post("/", upload.single("picture"), async (req, res) => {
 fs.access("./uploads", (error) => {
   if (error) {
     fs.mkdirSync("./uploads");
   }
 });
 // Even more logic goes here.
});
```

Nu gaan we aan de slag met Sharp. Sharp is een node module waarmee je heel makkelijk bestanden kunt verkleinen, maar voordat we daarmee aan de slag gaan moeten we eerst de afbeeldingen in een willekeurige string zetten, omdat afbeeldingen dezelfde naam kunnen hebben. Ook wordt er een tijdstempel neergezet. Dan hebben we dankzij Multer toegang tot de buffer en de originele naam van de afbeelding.
```
app.post("/", upload.single("picture"), async (req, res) => {
 fs.access("./uploads", (error) => {
   if (error) {
     fs.mkdirSync("./uploads");
   }
 });
 const { buffer, originalname } = req.file;
 const timestamp = new Date().toISOString();
 const ref = `${timestamp}-${originalname}.webp`;
 // Even more logic goes here.
});
```
Nu geven we de afbeelding door aan Sharp en configureer je de afbeelding naar de kwaliteit die jij wilt. Dit wordt meegegeven aan de afbeelding die in het mapje uploads staat. 
```
app.post("/", upload.single("picture"), async (req, res) => {
 fs.access("./uploads", (error) => {
   if (error) {
     fs.mkdirSync("./uploads");
   }
 });
 const { buffer, originalname } = req.file;
 const timestamp = new Date().toISOString();
 const ref = `${timestamp}-${originalname}.webp`;
 await sharp(buffer)
   .webp({ quality: 20 })
   .toFile("./uploads/" + ref);
 // Almost finished...
});
```

Als laatst moet er nog een variabele gemaakt worden waarin we de link van de pagina zetten waarnaar de afbeelding geüpload moet worden. Uiteindelijk zou het er zo uitmoeten zien, je hebt succesvol een fotobestand verkleind:
```
const express = require("express");
const multer = require("multer");
const sharp = require("sharp");
const fs = require("fs");

const app = express();
const storage = multer.memoryStorage();
const upload = multer({ storage });

app.use(express.static("./uploads"));

app.get("/", (req, res) => {
  return res.json({ message: "Hello world 🔥" });
});

app.post("/", upload.single("picture"), async (req, res) => {
  fs.access("./uploads", (error) => {
    if (error) {
      fs.mkdirSync("./uploads");
    }
  });
  const { buffer, originalname } = req.file;
  const timestamp = new Date().toISOString();
  const ref = `${timestamp}-${originalname}.webp`;
  await sharp(buffer)
    .webp({ quality: 20 })
    .toFile("./uploads/" + ref);
  const link = `http://localhost:3000/${ref}`;
  return res.json({ link });
});

app.listen(3000);
```

Bron:
* https://dev.to/franciscomendes10866/image-compression-with-node-js-4d7h