# CSS
Bij een website hoort styling. Maar tegenwoordig zijn er meer manieren dan alleen CSS om aan die website styling te komen.

Veel mensen gebruiken nu al pre-compilers als `less`, `Sass` en `Scss`. Maar wat zijn de toegevoegde waardes? Is het makkelijk te installeren en is het makkelijk aan te leren.

## Wat is een pre-compiler?
Een pre-compiler geeft de mogelijkheid om een op alternatieve manier CSS te schrijven. Als je klaar bent met het schrijven van je pre-compiled CSS, dan kan je hem "compilen". 
Als dit dan eenmaal ge-compiled is, ontstaat er een `.css` bestand.

De pre-compiler weet namelijk wat je in CSS bedoelt te bereiken door andere syntax. Dan leest hij alles uit en zet het om naar "gewone" CSS. Een ander voordeel, is dat je je CSS-bestand meteen ook minified kan laten compilen. Waardoor het niet alleen makkelijker is om CSS te schrijven, maar je bestanden ook nog kleiner.

Of het laatste helemaal waar is, verschilt aan de grootte en de netheid waarin je je pre-compiled CSS schrijft. Het kan namelijk ook zo zijn dat er veel CSS wordt ge-compiled die door bijvoorbeeld maar één element gebruikt wordt.

De drie pre-compilers waar we naar gaan kijken zijn:
* [Less](http://lesscss.org/)
* [Sass](https://sass-lang.com/)
* Scss

Ik heb in de laatste dagen veel artikelen gelezen over Less, Sass, Scss en CSS. Wat grappig is, is dat als je Sass installeert, je ook gebruik kan maken van Scss.

Nu we een beetje weten wat Pre-compilers doen, kunnen we de volgende vraag beantwoorden:
*Wat zijn de voordelen van Pre-compressors?*
* Schonere Code
* Scheelt tijd
* Berekeningen en Logica
* Veel georganiseerder

## Hoe gebruik je een pre-compiler.
Er zijn veel manieren waarop je je pre-compiled code kan compilen.

**Text-editors**
In je text-editors (zoals Atom en Sublime) zitten packages die je kan gebruiken om je `.less`, `.sass` of `.scss` kan compilen. Ik heb er een paar geprobeerd.

|                  | Sass Autocompile |     Atom-sass    | less-autocompile | sass-compiler | atom-compile-less |
|------------------|:----------------:|:----------------:|:----------------:|:-------------:|:-----------------:|
| Compiles Scss    |         v        |         v        |                  |               |                   |
| Compiles Sass    |         v        |                  |                  |       v       |                   |
| Compiles Less    |                  |                  |         v        |               |         v         |
| Needs Comment    |                  |                  |         v        |       v       |                   |
| Works On Save    |         v        |         v        |         v        |       v       |         v         |
| Works On Command |  `ctrl-shift-c`  | `Alt + Ctrl + c` |                  |               |                   |
| Downloads        |      125.653     |      14.532      |      32.882      |     8.544     | 5.095             |

**NPM**

Je hebt ook npm packages om te compilen. Denk aan:
* [scss-compile](https://www.npmjs.com/package/scss-compile)
* [compile-sass](https://www.npmjs.com/package/compile-sass)
* [less-watch-compiler](https://www.npmjs.com/package/less-watch-compiler)

## Overeenkomsten en verschillen

Als je Sass installeert, krijg je ook meteen de optie om Scss te gebruiken. De manier hoe je switched tussen deze twee is simpelweg door je extensie van het bestand te veranderen.

Less is een pre-compiled taal op zichzelf.

|                              |  Sass |  Scss |  Less |
|------------------------------|:-----:|:-----:|:-----:|
| Able to write CSS in file    |       |   v   |   v   |
| Able to write multiple files |       |       |   v   |
| Uses semicolon               |       |   v   |   v   |
| Indenting necessary          |   v   |       |       |
| Based on                     |  Ruby |  Ruby |   JS  |
| extention                    | .sass | .scss | .less |


Zoals je ziet in het tabel hierboven, kan je in .scss en in .less gewoon CSS schrijven. Waarom kan dit niet in Sass?

### De Syntax

De Syntax van Scss en Less lijken wel een beetje op elkaar. Dit komt omdat de ontwikkelaars van deze talen dachten: "Het moet het schrijven van CSS makkelijker maken, waarom zouden we dan de syntax helemaal veranderen". 

Hieronder zie je de syntax van Less en Scss. Ze zijn exact hetzelfde. Wat maakt deze talen dan anders?

**Less en Scss**
```CSS
.container {
  width: 100%;
  p {
    color: #333;
  }
}
```

Het grote verschil tussen Less en Scss zit hem in de extra functionaliteiten. Zoals het toevoegen van variabelen, mixins, functies etc. Hieronder een voorbeeldje over hoe je variabelen moet toevoegen.
```CSS
// Less
  @width: 10px;

// Scss
  $width: 10px;

// Sass
  $width: 10px
```

Hierboven zie je ook dat het enige dat verschilt tussen Scss en Sass het weghalen van de "semicolon" is. Sass werkt ook eigenlijk exact hetzelfde als Scss. Alleen vind ik Sass er mooier uitzien, maar is het ook meteen veel foutgevoeliger. Hieronder zie je dezelfde functie als die ik geschreven heb voor Less en Scss, maar dan geschreven in Sass.

**Sass**
```CSS
.container
  width: 100%
  p
    color: #333
```

#### functionaliteiten
