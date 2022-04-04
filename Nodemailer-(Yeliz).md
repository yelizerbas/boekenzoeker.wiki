# Nodemailer
<img src="https://user-images.githubusercontent.com/94406320/160550126-35c0cd75-ef33-401e-955f-41818139bbb9.png" width="450" height="380">


## Wat is nodemailer
Nodemailer is een nodemodule waarmee je makkelijk automatisch mailtjes kunt sturen via de server. Denk bijvoorbeeld aan de mailtjes die je ontvangt als je een nieuwe account hebt aangemaakt, of een bestelling hebt geplaatst. Deze worden automatisch verzonden door middel van nodemailer, zodat je kunt communiceren met jouw gebruikers. 

## Hoe kan dit geïmplementeerd worden in onze applicatie?
In onze applicatie kun je een account maken. Vaak krijg je bij het maken van een nieuwe account een welkomst e-mail. Zo willen wij het ook toepassen. Als je een account maakt in onze applicatie, moet je een e-mailadres invullen. Er wordt dan automatisch een mail gestuurd via nodemailer om de gebruiker te laten weten dat het is gelukt met een leuk welkom e-mailtje.

## Installeren van nodemailer
Het enige wat je nodig hebt om nodemailer te gebruiken is Node.js versie 6.0 of hoger. Als je dit hebt kun je het heel makkelijk installeren door middel van npm of Yarn. In onzegeval gebruiken wij npm. Je voert de volgende command uit: 

```
Npm install nodemailer
```

Als je het hebt gedownload moet je het natuurlijk ook vereisen in jouw applicatie, anders werkt het niet. Dat doe je zo:

```
Const nodemailer = require (‘nodemailer’);
```

Nu ben je er klaar voor om je code te schrijven.
 
## Code
Om een nodemailer te maken zijn er 3 stappen die je moet doen
1.	Een nodemailer transporter maken. Dit kan met een SMTP of een andere transporter
2.	Bericht opties instellen. (Wat naar wie wordt gestuurd etc)
3.	Het berichtje verzenden met behulp van sendMail() door middel van de transporter die je eerder hebt gemaakt
### SMTP
SMTP is het belangrijkste transportmiddel in Nodemailer voor het bezorgen van berichten. SMTP is ook het protocol dat tussen verschillende e-mailhosts wordt gebruikt. Bijna elke aanbieder van e-mailbezorging ondersteunt op SMTP gebaseerde verzending, zelfs als ze voornamelijk hun op API gebaseerde verzending pushen. SMTP is een protocol dat door veel e-mails hosts wordt gebruikt. 

```
let transporter = nodemailer.createTransport(options[, defaults])
```

Dit voorbeeld zou voor elk apart bericht apart verbinding maken met een SMTP server:
```
nodemailer.createTransport({
  host: "smtp.example.com",
  port: 587,
  secure: false, // upgrade later with STARTTLS
  auth: {
    user: "username",
    pass: "password",
  },
});
```

Dit is een voorbeeld van hoe je een connectie kan maken met een SMTP server voor meerdere berichten:
```
nodemailer.createTransport({
  pool: true,
  host: "smtp.example.com",
  port: 465,
  secure: true, // use TLS
  auth: {
    user: "username",
    pass: "password",
  },
});
```

### Gmail
Ook kan het zonder een SMTP, je kan het namelijk ook doen met Gmail. Je verbind dan jouw eigen gmail door jouw wachtwoord in te voeren. ZO krijgt het toegang tot jouw mailadres. De berichten worden dan verzonden naar de gebruikers via dat mailadres. Dat ziet er zo uit:

```
const transporter = nodemailer.createTransport({
  service: 'gmail',
  auth: {
    user: 'sender@server.com',
    pass: 'password'
  }
});
```

### Bericht opties
Nu kun je echt beginnen. Je kunt het mailtje maken zoals jij wilt. Je kunt allerlei dingen aangeven, dit is een klein lijstje van de standaarddingen in een mail:
*	from – Het e-mailadres van de afzender.
*	to – Een lijst van e-mail adressen in een array naar wie het verzonden wordt
*	cc - Een lijst van e-mail adressen in een array naar wie het verzonden wordt in de cc
*	bcc - Een lijst van e-mail adressen in een array naar wie het verzonden wordt in de bcc
*	subject – Het onderwerp van het e-mail
*	text - De leesbare versie van het bericht als een Unicode-tekenreeks, Buffer, Stream of een bijlage-achtig object 
*	html - De HTML versie van het bericht als een Unicode-tekenreeks, Buffer, Stream of een bijlage-achtig object
*	attachments – Een array voor bijlagen



Een basic mailtje ziet er ongeveer zo uit:
```
var message = {
  from: "sender@server.com",
  to: "receiver@sender.com",
  subject: "Message title",
  text: "Plaintext version of the message",
  html: "<p>HTML version of the message</p>"
};
```


Dus hoe ziet het eruit als je dit allemaal samenvoegt. Dit is een voorbeeld van hoe de volledige code eruit zou zien van een node email:

```
"use strict";
const nodemailer = require("nodemailer");

// async..await is not allowed in global scope, must use a wrapper
async function main() {
  // Generate test SMTP service account from ethereal.email
  // Only needed if you don't have a real mail account for testing
  let testAccount = await nodemailer.createTestAccount();

  // create reusable transporter object using the default SMTP transport
  let transporter = nodemailer.createTransport({
    host: "smtp.ethereal.email",
    port: 587,
    secure: false, // true for 465, false for other ports
    auth: {
      user: testAccount.user, // generated ethereal user
      pass: testAccount.pass, // generated ethereal password
    },
  });

  // send mail with defined transport object
  let info = await transporter.sendMail({
    from: '"Fred Foo 👻" <foo@example.com>', // sender address
    to: "bar@example.com, baz@example.com", // list of receivers
    subject: "Hello ✔", // Subject line
    text: "Hello world?", // plain text body
    html: "<b>Hello world?</b>", // html body
  });

  console.log("Message sent: %s", info.messageId);
  // Message sent: <b658f8ca-6296-ccf4-8306-87d57a0b4321@example.com>

  // Preview only available when sending through an Ethereal account
  console.log("Preview URL: %s", nodemailer.getTestMessageUrl(info));
  // Preview URL: https://ethereal.email/message/WaQKMgKddxQDoou...
}

main().catch(console.error);
```

Bronnen:
* https://nodemailer.com/about/
* https://www.freecodecamp.org/news/use-nodemailer-to-send-emails-from-your-node-js-server/

