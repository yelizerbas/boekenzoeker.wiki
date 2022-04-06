# Pre-processors

![sass](https://user-images.githubusercontent.com/98404201/161250281-28c8c477-5348-440a-9099-65e5111b52e3.png)

Naarmate je CSS bestand groter, uitgebreider en onoverzichtelijker wordt, is het mogelijk om een Pre-processor te installeren en te gebruiken. Een pre-processor kan hiermee helpen. Deze zorgt ervoor dat je CSS er netter uitziet, het meer dynamisch is en georganiseerd wordt.

## Sass

Sass is een Stylesheet taal wat samengesteld is voor CSS. Met Sass kun je variabelen, nested rules, functies en nog veel meer met CSS syntax schrijven. Ook zorgt het ervoor dat je CSS goed georganiseerd is en het maakt het mogelijk dat verschillende designs in projecten op andere dingen te gebruiken.

De beste manier om Sass toe te passen is in je terminal. Wanneer je het geïnstalleerd hebt, kun je met de `sass` command je Sass naar CSS compilen. Vertel het alleen in welk bestand het toegepast moet worden.
`sass input.scss output.css` zou het Sass file `input scss` compilen naar `output.css`.


### Syntax

Sass gebruikt `tab` in plaats van `{} en ;` om het formaat van het document te beschrijven.

![image](https://user-images.githubusercontent.com/98404201/161269564-9ab7b9c6-95cb-4fde-beb7-d170f72454fc.png)

### Variables

Een variabele is een manier om informatie wat je opnieuw wilt gebruiken door je hele stylesheet heen op te slaan. Een paar voorbeelden zijn kleuren en fonts, maar bijna alle CSS values zijn mogelijk. Sass gebruikt hiervoor een `$` symbool, zoals in het volgende voorbeeld.
`$primary-color: #000000
color: $primary-color`

### Nesting

Wanneer je HTML schrijft, zie je dat er duidelijk gebruik gemaakt kan worden van nesting. CSS heeft dit niet. Met Sass kun je dit wel doen, de CSS selectors worden dan hetzelfde weergeven als de visuele hiërarchie gebruikt door HTML.

![image](https://user-images.githubusercontent.com/98404201/161283079-b630cdc9-aedb-48ac-b586-13b7f539744e.png)

### Partials

Het is mogelijk om verschillende partial Sass files te creëren die kleine stukjes CSS bevatten die je weer in andere Sass bestanden kunt gebruiken. Zo kun je alles netjes houden en is het makkelijk om weer up te daten. Dit gebruik je ook in je Handlebars, het scheelt je heel veel onnodige copy pastes.

### Modules

Het is niet nodig om alle Sass in één bestand te schrijven. Door middel van de @use regel kun je het opsplitsen. Deze regel laadt een ander Sass bestand als een module.

![image](https://user-images.githubusercontent.com/98404201/161283879-86056718-7e75-4543-92e8-b4e7757aafac.png)

## Installatie

Nu we weten wat de voordelen van Sass zijn, kun je het gaan toepassen in je project. Hoe doe je dit nou precies?
Je kunt Sass installeren via je browser, of de command line. Het snelste is via de command line. Wij gebruiken Node.JS en runnen daarom `npm install -g sass`.  Om te checken of het goed geïnstalleerd is, run je daarna `sass --version`. Voor meer info run je `sass --help`.
Wanneer de installatie gelukt is, kun je de `.css` bestanden die je al hebt compilen naar `.cscc`
Een voorbeeld hiervan is:
`sass source/stylesheets/index.scss build/stylesheets/index.css`

Met een `style.scss` bestandje kun je verschillende scss bestanden importeren. Voor ons project hebben wij voor alle verschillende pagina's een `.scss` bestand gemaakt. Door de `body` in de bestanden in je templating engine een id te geven, kun je in je `scss` files aangeven dat het om een `#id` gaat en er vervolgens in editen zoals hierboven is besproken.

Om ervoor te zorgen dat je localhost zichzelf kan blijven updaten wanneer je de styling aanpast, kun je nog een command runnen, zoals wij gebruikten:
`public/scss/style.scss public/css/styledev.css`
Als je zorgt dat de server aan blijft staan hoef je hem alleen maar te refreshen wanneer je een `.scss` pagina opslaat!

# Post-processors