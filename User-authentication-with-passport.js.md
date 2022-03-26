# User authentication with passport.js
Op deze pagina kun je lezen over mijn onderzoek naar user authentication met passport.js. In dit stuk vertel ik over wat user authentication is, waarom het belangrijk is, hoe het werkt en hoe je het kunt gebruiken.

## Wat is user authentication?
User authenticatie verifieert de identiteit van een gebruiker, zodat onbevoegden geen toegang krijgen tot bijvoorbeeld jouw apparaten of netwerk. Dit gebeurd doormiddel van een inlogprocedure, waar een applicatie vraagt om een wachtwoord dat je hebt aangemaakt, om je zo toegang te geven, wanneer je geautoriseerd bent. Wanneer je niet over het juiste wachtwoord beschikt, mislukt te authenticatie. 

Authenticatie zorgt er dus voor dat alleen geautoriseerde gebruikers toegang kunnen krijgen tot een bepaalt systeem, om zo te voorkomen dat er onbevoegde gebruikers toegang tot kunnen krijgen. Wanneer onbevoegde gebruikers namelijk toegang tot een systeem kunnen krijgen, is het mogelijk dat het systeem beschadigd kan raken of dat er informatie wordt gestolen. 

## Waarom is user authentication belangrijk?
Zoals ik hierboven heb geschreven, zorgt authentication ervoor dat er geen onbevoegden in jouw applicatie/systeem komen. Wanneer je veel online doet laat je altijd wel wat achter online. Dit vinden hackers erg interessant en dit gaan zij proberen te traceren en manipuleren om zo je apparaat in gevaar te brengen. Om dit zo veel mogelijk te voorkomen is user authentication erg belangrijk.

## Hoe werkt user authentication?
De eerste stap bij user authentication is door op een website of in een app in te loggen door een gebruikersnaam en wachtwoord in te vullen in de daarvoor bedoelde velden. De volgende stap is het verifiëren van de ingevulde gegevens. Dit proces start wanneer server die je probeert te bereiken jouw gegevens heeft ontsleutelt. Deze gegevens worden vergeleken met de door jou opgeslagen gegevens in de database. Aan het einde keurt de computer de request die je hebt gemaakt goed of wijst het af. Wanneer je request word afgewezen laat het berichten zien waarom het is afgewezen, zoals dat het wachtwoord incorrect is.

## Wat is passport.js en wat doet het?
Passport word gebruikt als authentication middelware binnen veel webtoepassingen om verzoeken te verifiëren. Passport kun je gebruiken met Node.js en is erg flexibel en modulair. Je kunt Passport toevoegen aan op Express gebaseerde webtoepassingen. Met Passport kun je bijvoorbeeld ervoor zorgen dat je gebruikers met Google en Facebook kunnen inloggen, maar je kunt gebruikers ook gewoon met email/username en wachtwoord laten inloggen. Passport.js zorgt er dus voor dat gebruikers op een veilige manier kunnen inloggen tot een bepaalde webtoepassing. Wanneer een gebruiker in een webtoepassing probeert in te loggen word er via passport gekeken naar of wat er is ingevuld wel in de database staat en kijkt dus of de gebruiker wel bevoegd is om in te kunnen loggen. Wanneer het niet het geval is krijgt de gebruiker error messages dat bijvoorbeeld het wachtwoord niet matcht met het e-mailadres dat is ingevuld.

## Hoe kan dit geïmplementeerd worden in onze applicatie?
Wanneer je een webtoepassing wilt gaan maken met een login, waar de gebruiker via e-mail en wachtwoord inlogt kun je Passport gebruiken. Voor het gebruiken van Passport heb je wel node.js en express nodig. Wanneer je dit hebt kun je vervolgens `npm install passport` en `npm install passport-local` invoeren. In een javascript bestand zet je bovenaan de pagina het volgende:

```
Const express = require('express');
Const passport = require('passport');
Const LocalStrategy = require('passport-local');
```

Wanneer je gebruik maakt van package om een wachtwoord te hashen zet je deze er ook bij. Als je een database hebt is het ook belangrijk om de weg naar je schema te benoemen boven aan de pagina.

```
const bcrypt = require('bcrypt');
const User = require('./models/User'); 
```

Daarna kun je de volgende code gebruiken:

```
module.exports = function (passport) { // Wanneer je een los passport-config.js bestand heb moet je er module.exports omheen zetten zodat de function ook in je main js bestand gebruikt kan worden.

    passport.use( // Hier ga je passport gebruiken
        new localStrategy({ usernameField: 'email' }, (email, password, done) => { // 
            User.findOne({ // Hier ga je zoeken in de database
                email: email // Er wordt gezocht naar email
            }).then(async user => {
                if (!user) { // Wanneer er geen gebruiker met het ingevulde e-mailadres bestaat
                    console.log('email not found') // In de console wordt gelogd dat het e-mailadres niet is gevonden
                    return done(null, false, { message: 'Het emailadres dat is ingevuld is niet geregistreerd' }); // Er word een error message laten zien met dat het e-mailadres niet is geregistreerd
                }

                const match = await bcrypt.compare(password, user.password); // Hier word gekeken of het wachtwoord een match is, hier maak ik gebruik van de package bcrypt
                
                if (match) { // Wanneer het een match is
                    return done(null, user); // De gebruiker word doorgestuurd
                } else { // Wanneer het geen match is
                    console.log('password incorrect'); // Het wachtwoord is incorrect word in de console gelogd
                    return done(null, false, { message: 'Het wachtwoord dat is ingevuld is niet correct' }); // Er word een error message laten zien met dat het wachtwoord dat is ingevuld niet correct is
                }
            });
        })
    );

    passport.serializeUser((user, done) =>{
        done(null, user.id);
    });

    passport.deserializeUser((id, done) =>{
        User.findById(id,  (err, user) =>{
            done(err, user);
        });
    })
};
```

Dan heb je naast passport en passport-local ook express-session en express-flash nodig dit installeer je met `npm install express-session` en `npm install express-flash`. Zet dit vervolgens in je main js bestand:

```
const session = require('express-session');
const flash = require('express-flash');
```

Zit dit ook in datzelfde bestand:

```
app.use(flash());
app.use(express.urlencoded({extended: false}));
app.use(session({
    secret: process.env.SESSION_SECRET,
    resave: false,
    saveUninitialized: false
}))
```

In je .env bestand zet je je secret bijvoorbeeld SESSION_SECRET=secret. Hoe moeilijker de secret hoe beter het beveiligd is. Zet daarna ook voor de passport middleware het volgende in het main js bestand:

```
app.use(passport.initialize());
app.use(passport.session());
```

Dan om het de login goed werkend te krijgen zet je het volgende in je route login:

```
app.post('/login', (req, res, next)=> {
    let errors = []; 
    passport.authenticate('local', {
        failureFlash: true, // De error messages worden laten zien
        successRedirect: '/account', // Wanneer het inloggen is gelukt word je geredirect naar /account
        failureRedirect: `/login?email=${req.body.email}`, // Zorgt dat wanneer het wachtwoord niet goed is ingevuld het e-mailadres blijft staan
    })(req, res, next)
    errors.push({msg: 'email not found'}) // Error message wanneer het e-mailadres niet is gevonden.
});
```

**Let op:** wanneer je gebruik maakt van meerder js bestanden zorg ervoor dat je in alle bestanden waar je iets van de de geïnstalleerde packages aanroept je de variable met require aanroept.

## Resources:
https://www.makeuseof.com/what-is-user-authentication/

https://www.techtarget.com/searchsecurity/definition/user-authentication

https://www.passportjs.org/
