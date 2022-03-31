# MVC
MVC staat voor Model, View en Controller. Het is een populaire manier voor het organiseren van je code. De bedoeling van MVC is dat elke onderdeel van je code een verschillend doel heeft, zo gaat het ene stukje over de data van je app, het andere zorgt ervoor dat je app er mooi uit komt te zien en weer een ander stuk gaat over hoe je app functioneert. 

MVC zorgt ervoor dat het voor jouw en anderen makkelijker word om je code later te bekijken en aan te passen. Daarnaast wordt het ook makkelijker om je code te delen met anderen.

![MVC](https://hackernoon.com/_next/image?url=https%3A%2F%2Fcdn.hackernoon.com%2Fimages%2Fzi133krl.jpg&w=3840&q=75)

## Makkelijkere uitleg
MVC werkt een beetje als het maken van een Thanksgiving dinner. Je hebt een koelkast vol met eten, wat lijkt op de Model. Deze koelkast de Model bevat al de producten die je gaat gebruiken voor het maken van het dinner. Om het eten te maken heb je waarschijnlijk een of meerdere recepten die je gaat volgen. Deze recepten zijn als de Controller. Het recept vertelt je namelijk welke producten uit de koelkast je gaat gebruiken en hoelang het duurt om het te maken. Als laatste moet je nog de tafel opmaken met borden en bestek, die je gasten gebruiken om het eten dat is gemaakt op te eten. Deze items op de tafel zijn de View. Deze zorgen er namelijk voor dat je met de Model en Controller’s kunt communiceren.

## MVC in de echte wereld
Het gebruik maken van een MVC kan erg handig zijn bij het plannen van je app. Wanneer je bijvoorbeeld een todo app gaat maken, word het onderdeel van de Model bijvoorbeeld het onderdeel dat de taken zijn en dat een lijst een collectie is van taken. De View laat zien wat de todos en lijstjes er uit komen te zien, zoals de font en kleur. Dan de Controller deze zorgt ervoor dat een gebruiker taken kan toevoegen of kan selecteren als voldaan. De Controller zorgt er dus voor dat de Views button om iets toe te voegen aan de Model, zodat wanneer je op taak toevoegen klikt er een nieuwe taak aan de Model word toegevoegd. 

## Hoe zouden wij MVC kunnen gebruiken?
**Model:** Is een bestand dat alle data logic verwerkt, interacts met een database, stuurt een response terug naar de Controller

**View:** Verwerkt de data presentatie en stuurt dit terug naar de controller.

**Controller:** Dit zou een apart bestand moeten zijn waar alle request in staan, de Controller zou nooit data logic moeten verwerken. Interacteert met de View, wanneer er een response van de Model is gekomen, om data te laten presenteren aan de gebruiker. Zorgt dat wat de view heeft gestuurd word gepresenteerd aan de gebruiker.

**De model en de view doen niks met elkaar.**

Wij zouden de JavaScript bestanden kunnen opdelen, met in de Controller alles wat word opgehaald en dan een bestand met de Model waarin alles staat wat moet worden opgehaald. Alle HTML/Handlebars komt in de View.

**Resources:**
* https://www.codecademy.com/article/mvc 
* https://hackernoon.com/writing-a-simple-mvc-model-view-controller-app-in-vanilla-javascript-u65i34lx
* https://www.youtube.com/watch?v=DUg2SWWK18I 