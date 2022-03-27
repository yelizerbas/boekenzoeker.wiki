# Mongoose

![mongoose](https://miro.medium.com/max/648/1*iDvsmUwzZQxJSKdL0xzwIA.png)


## Wat is mongoose?

Mongoose is een Object Document Mapper (ODM). Dit betekent dat je met Mongoose objecten kunt definiëren met een getypeerd schema dat is toegewezen aan een MongoDB-document.

Mongoose biedt veel functionaliteit rond het maken van en werken met schema's. Mongoose bevat momenteel acht SchemaTypes waarmee een eigenschap wordt opgeslagen als wanneer deze wordt bewaard in MongoDB. Zij zijn:

1. String
1. Number
1. Date
1. Buffer
1. Boolean
1. Mixed
1. ObjectId
1. Array

Voor elk gegevenstype kunt u het volgende specificeren:

* een standaardwaarde
* een aangepaste validatiefunctie
* Aangeven dat een veld verplicht is
* een get-functie waarmee de gegevens gemanipuleerd kunnen worden voordat deze als object word geretourneerd
* een set-functie waarmee de gegevens gemanipuleerd kunnen worden voordat deze in de database worden opgeslagen
* indexen maken zodat gegevens sneller kunnen worden opgehaald

Naast deze algemene opties kan je met bepaalde gegevenstypen verder aanpassingen maken voor hoe de gegevens worden opgeslagen en opgehaald uit de database. Met een Stringgegevenstype kun je bijvoorbeeld ook de volgende aanvullende opties meegeven:

* Converteren naar kleine letters en/of hoofdletters.
* Gegevens aanpassen voordat ze worden opgeslagen.
* Een reguliere expressie die het opslaan van gegevens tijdens het validatieproces kan beperken.
* Een opsomming die een lijst met geldige strings kan definiëren.

De properties `Number` en `Date` ondersteunen beide het opgeven van een minimum- en maximumwaarde die is toegestaan ​​voor dat veld.

Het `Buffer` datatype laat je binaire gegevens opslaan. Een voorbeeld hiervan is een afbeelding of een gecodeerd bestand, zoals een PDF-document.

Het `Mixed` datatype verandert de property in  "alles mag". 

Het `ObjectId` datatype specificeert een koppeling naar een ander document in de database. Als u bijvoorbeeld een verzameling boeken en auteurs had, kan het boekdocument een ObjectId eigenschap bevatten die verwijst naar de specifieke auteur van het document.

Met het `Array` datatype kun je JavaScript-achtige arrays opslaan. Met een Array datatype kun je algemene JavaScript-array bewerkingen toepassen, zoals push, pop, shift, slice, etc.


## Hoe te gebruiken?

Eerst instaleer je mongoose in de applicatie:
```
npm install mongoose
```

Vervolgens moet je verbinding maken met een MongoDB databse:
```
var mongoose = require('mongoose');
 
mongoose.connect(uri, options, function(error) {
 
// Check error in initial connection. There is no 2nd param to the callback.
 
});
 
// Or using promises
 
mongoose.connect(uri, options).then(
 
() => { /** ready to use. The `mongoose.connect()` promise resolves to undefined. */ },
 
err => { /** handle initial connection error */ }
 
);
```

Mongoose is nu ingesteld en verbonden met een database.


## Hoe definieer je een mongoose schema?

Dit is een schema dat slechts twee eigenschappen bevat je maakt hem aan en slaat hem op op deze manier:
 
```
var userSchema = mongoose.Schema({
    userName: String,
    password: String
});

userSchema.save(function(err) {
    if (err) throw err;
     
    console.log('Schema successfully saved.');
```

Zoeken en data updaten is mogelijk op deze manier:

**Zoeken**
```
userSchema.find({
    userName: req.body.username
}).exec(function(err, books) {
    if (err) throw err;
     
    console.log(userSchema);
});
```

**Updaten**
```
UserSchema.findByIdAndUpdate('username: req.body.username', { username: req.body.changeusername }, function(err, author) {
        if (err) throw err;
         
        console.log(username);
    });
});
```

Nu we weten hoe mongoose groot en deels werkt kunnen wij gaan proberen dit te verwerken in onze applicatie.

_________
bronnen:

* [MongoDB](https://www.mongodb.com/developer/article/mongoose-versus-nodejs-driver/#:~:text=Mongoose%20is%20a%20Node.,schema%20at%20the%20application%20layer.)
* [Free Code camp](https://www.freecodecamp.org/news/introduction-to-mongoose-for-mongodb-d2a7aa593c57/#:~:text=Mongoose%20is%20an%20Object%20Data,of%20those%20objects%20in%20MongoDB.&text=MongoDB%20is%20a%20schema%2Dless%20NoSQL%20document%20database.)
* [Mongoose](https://mongoosejs.com/)

















