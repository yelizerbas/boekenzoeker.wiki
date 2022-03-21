# Code Standaarden

Codestandaarden zijn belangrijk bij het samenwerken in een team: je code blijft consistent en voor iedereen leesbaar. Voor dit project hebben wij codestandaarden voor HTML, CSS en JS opgesteld.

## Javascript (JS)
* Wij gaan camelCase gebruiken
* Geen var, alleen let en const
* Promises worden met async function
* Indent word 4 spaties
* We gaan gebruik maken van ES6
* Om alles te controleren gebruiken wij ESLint
* Wij maken gebruik van '' en dus geen ""

## CSS 
* Wij gaan gebruik maken van variabelen in de root (voor kleur en fonts)
* Voor het aangeven waar welk deel van CSS over gaat gebruiken wij grote comments (voorbeeld hieronder)
```
/********************************************

*********************************************

********************TEKST******************

*********************************************

********************************************/
```
* Tussen de selector en { een spatie

## HTML
* We gebruiken alleen ids wanneer het element maar een keer voorkomt op de pagina en deze id echt nodig is voor styling of JavaScript
* We maken gebruik van semantische HTML en gebruiken alleen divs als het echt nodig is
* Het inspringen is altijd duidelijk voor een ander