# Templating
Voor de app Boekenzoeker maken wij gebruik van de templating engine Handlebars. Wij hebben voor Handlebars gekozen, omdat iedereen van ons groepje dit voor hun individuele feature had gebruikt. Hierdoor kunnen wij het makkelijker samenvoegen. Daarnaast vinden wij Handlebars ook erg makkelijk in gebruik. In de res.render kun je zetten wat je graag wilt ophalen:

```
res.render('account', {
   name: req.user.name,
   email: req.user.email,
   title: 'Account - BookBuddy'
});
```

En dan kun je het heel makkelijk inladen in de HTML. Dit gaat als volgt:

```
<input type="text" name="name" id="name" value="{{name}}">
```

Wat in de {{ }} staat is met Handlebars uit de database gehaald.

Daarnaast is het ook makkelijker om een lijst op te halen doormiddel van een each. Dit doen wij bijvoorbeeld op de filter pagina, met de volgende code: 

```
<section>
   {{#each data}}
       <section>
           <img src={{this.imgSrc}} alt="foto van boek"/>
           <article>
               <h2>{{this.titel}}, {{this.auteur}}</h2>
               <p>{{this.genre}}</p>
           </article>
       </section>
   {{/each}}
</section>
```
