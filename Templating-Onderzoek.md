# Templating
Omdat deze website gaat bestaan uit meerdere pagina's die er hetzelfde uitzien, maar andere content moeten bevatten, zal ik gebruik moeten maken van een templating tool. 

Op het internet heb ik een lijst gevonden met de [10 beste HTML templating tools](https://colorlib.com/wp/top-templating-engines-for-javascript/) van dit moment. Hieruit heb ik een aantal tools uitgekozen die ik nader wil onderzoeken.

De tools die ik zal testen zijn :
* [Handlebars](https://handlebarsjs.com/)
* [EJS](https://ejs.co/)
* [https://pugjs.org/api/getting-started.html](Pug)
* [https://mozilla.github.io/nunjucks/](Nunjucks)

## Handle Bars
Handle Bars is een kleine library met een gemakkelijke syntax. Zo kan je makkelijk variabelen in je HTML-tags plaatsen door simpelweg twee brackets (`{{ }}`) om je variabele heen te zetten. Ook kan je (als je meer nodig hebt dan een variabele) templates maken. 
```javascript
var context = {title: "Mijn datingsite", body: "Meld je nu aan!"};
var html    = template(context);
```

Dit zou er zo uit komen te zien

```javascript
<div class="entry">
  <h1>Mijn datingsite</h1>
  <div class="body">
    Meld je nu aan!
  </div>
</div>
```

Voordelen : 
* Makkelijke Syntax

Nadelen :
* Vooral handig voor kleine websites
* Werkt Client-side

## EJS
EJS is een library die vaak gebruikt wordt in combinatie met Node.js (dit gebruik ik ook om de server-side javascript mee te schrijven). Wat deze tool goed doet, is dat je via Node bijvoorbeeld variabelen meestuurt met het nog niet ge-renderde `.ejs` bestand. Mocht je een variabel niet hebben meegestuurd, dan kan je dit in de template afhandelen
```javascript
<% if (user) { %>
  <h2><%= user.name %></h2>
<% } %>
```

Als er dus geen user bekend is, laad hij ook geen lege `<h2>` in.

Wat ook handig is, is dat je een standaard Header, Footer of ander Component kan maken. Deze kan je boven- of onderin (of natuurlijk op een andere plek kan inladen). Dit doe je door bijvoorbeeld `<%- include('head'); -%>` toe te voegen ergens in je `.ejs` bestand. Deze "head" moet je echter wel zelf aanmaken (duhu...)

Voordelen : 
* Duidelijke errors (voor development)
* Werkt goed samen met Node
* Makkelijke Syntax
* Je werkt direct in je HTML bestand

Nadelen :
* Veel gebruik van pre- en sub-fixes (`<% %>`)

## PUG
Pug is een templating tool die express in hun docs gebruikt als default. Wel merkte ik snel dat als je gewend bent om `python` te gebruiken, dit de go-to tool is om te gebruiken. Dit komt omdat de indenting bij Pug ontzettend belangrijk is. Als je indenting niet op orde is, dan klapt je site eruit. Zelf ben ik niet ervaren in Python, dus is dit voor mij minder makkelijk te gebruiken.

Hoe werkt PUG.
Laten we zeggen dat je een bestand hebt. (`template.pug`). Hierin staat :
```HTML
p Welkom terug #{naam}!
```

Door het onderstaande stukje javascript toe te voegen, krijg je uiteindelijk `<p>Welkom terug Danny!</p>`

```javascript
const pug = require('pug');

pug.renderFile('template.pug', {
  naam: 'Danny'
});
```

Voordelen : 
* Default van express
* Heel clean

Nadelen :
* Slecht gedocumenteerd op hun website
* Je verliest snel overzicht

## Nunjucks
Nunjucks is ook een populaire templating tool. Zo wordt deze onder andere aangeraden door "Mozilla Webmaker" en gebruikt door de "Firefox Marketplace". Nunjucks is erg overzichtelijk. Net als Handle Bars gebruikt Nunjucks ook brackets `{{ }}` om de html met de variabelen te onderscheiden. Maar ook lijkt Nunjucks een beetje op EJS (nee, niet alleen door de `%`-tekens in het template). Dit komt doordat je javascript kan typen in je templating tool.
Helaas hebben ze een "eigen" javascript library, die het maken van templates (volgens hun) vermakkelijkt. Dit ziet er zo uit :

```javascript
<h1>Posts</h1>
<ul>
{% for item in items %}
  <li>{{ item.title }}</li>
{% else %}
  <li>This would display if the 'item' collection were empty</li>
{% endfor %}
</ul>
```

Ik moet zeggen dat dit er inderdaad netjes uitziet. Alleen denk ik wel dat je hierdoor gelimiteerd wordt aan het aantal "vanilla javascript" dat je in je template kan gebruiken. Ook moet je behalve het leren van het maken van een template ook nog extra syntax leren, omdat dit niet hetzelfde is als "vanilla Javascript"

voordelen :
* Zeer goeie documentatie
* Erg overzichtelijk

nadelen :
* Kost veel tijd om aan te leren
* Eigen manier van javascript schrijven in template

# Conclussie
EJS komt er als templating tool het beste uit. Dat komt omdat dit makkelijk is om te leren, je javascript kan schrijven in een HTML-template en makkelijk variabelen mee kan geven vanuit Node (dus ook vanuit je database). 
