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

Het grote verschil tussen Less en Scss zit hem in de extra functionaliteiten. Zoals het toevoegen van variabelen, mixins, functies etc (hier vertel ik later meer over). Hieronder een voorbeeldje over hoe je variabelen moet toevoegen.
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
Ik heb de term Mixins al een keer laten vallen. Mixins is een een soort CSS class die je direct toe kan voegen aan bepaalde elementen zonder dat je deze class hoeft te geven aan HTML element.

Less
```CSS
.mixin() {
  transform+_: scale(2);
}
.myclass {
  .mixin();
  transform+_: rotate(15deg);
}
```

Sass 
```CSS
=mixin($property)
  transform: $property

.myclass
  transform: scale(2)
  +mixin(rotate(15deg))
```

Beide code resulteert in onderstaande CSS
```CSS
.myclass {
  transform: scale(2) rotate(15deg);
}
```

Naast Mixins hebben deze pre-compiler legio andere functionaliteiten zoals
* Het direct calculaties doen zonder calc()
  * bijv. `background: #444 + #111`
  * bijv. `width: 13rem + 11px`
* calc-percent (Sass en Scss)
  * Geeft de procentuele waarde van twee variabelen
  * `width: calc-percent(650px, 1000px);` = `width: 75%`
* Lighten(), Darken()
  * Geeft een lichtere of donkerdere variant van de kleur
  * `lighten(red, 10%)` = maakt het rood 10% donkerder

De beste funtionaliteit van zowel Less, Sass en Scss vind ik dat je je HTML tree (deels of volledig) kan nabouwen in CSS. Hierdoor wordt je css heel specifiek, kan je het sneller schrijven en heb je minder kans dat andere elementen die die styling niet moeten krijgen, toch die styling krijgen. Hieronder een voorbeeld geschreven in Less. Deze functionaliteit is ook mogelijk bij Sass en Scss. De functionaliteiten die ik gebruik in dit voorbeeld zijn : 
* CSS variabelen
* HTML tree
* het toevoegen van inline hovers
* calculaties
* mixins

```CSS
@pageWidth: 100vw
@pageMargin: 10vw

.width() {
  width: @pagewidth - @pageMargin;
}

body {
  .width();
  margin: @pageMargin;
  display: flex;
  justify-content: space-around;
  div.wrapper {
    width: 50%;
    display: inherit;
    flex-direction: column;
    p {
      color: red;
      &hover: {
        color: coral
      }
    }
    li {
      color: blue;
    }
  }
  img {
    width: 50%;
  }
}
```

Zo zijn er nog talloze functies die je kan gebruiken. En als ze niet al bestaan, kan je die zelf toevoegen.

## Wie van de drie.... eehm 4..?
De hamvraag na dit onderzoek is: "wat ga ik gebruiken? CSS, Sass, Scss of Less?"

### CSS
Voordelen
* Makkelijke syntax

Nadelen
* Wordt snel onoverzichtelijk

### Sass
voordelen
* Schoner
* Scheelt tijd
* Legio extra functionaliteiten
* Je hoeft geen semicolons meer te gebruiken

nadelen
* Indenting is heel belangrijk. Als dit niet op orde is, klapt (een deel van) je CSS eruit.
* Moet eerst gecompiled worden voordat het bruikbaar is

### Scss
voordelen
* Schoner dan CSS (wel minder schoon dan Sass)
* Scheelt tijd
* Legio extra functionaliteiten

nadelen
* Je moet rekening houden met semicolons 
* Moet eerst gecompiled worden voordat het bruikbaar is

### Less
voordelen
* Schoner dan CSS (wel minder schoon dan Sass)
* Scheelt tijd
* Legio extra functionaliteiten
* Je kan makkelijk meerdere bestanden met elkaar koppelen. Hierdoor is het vooral handig om te gebruiken bij hele grote applicaties

nadelen
* Je moet rekening houden met semicolons 
* Moet eerst gecompiled worden voordat het bruikbaar is

## Conclusie
CSS is niet meer de makkelijkste manier om CSS te schrijven. Het enige nadeel van de pre-compilers is natuurlijk dat het eerst nog gecompiled kan worden. Dat kost even tijd om te configureren voor het project. Verder moet ik zeggen Sass, Scss en Less heel erg op elkaar lijken. Sass lijkt op Scss omdat de syntax voor het schrijven van de functionaliteiten hetzelfde is. Het verschil tussen Sass en Scss is dat je bij Sass rekening moet houden met de indenting en niet met curly-brackets en dat Sass geen semicolons nodig heeft.

Het verschil tussen Scss en Less is dat de functionaliteiten volgens een andere syntax geschreven worden en dat ze allebei een aantal functionaliteiten hebben die de ander niet heeft. Zoals `lighten()` (hierboven al uitgelegd). Het voordeel van beide talen is natuurlijk dat je zo'n functie als "lighten" gemakkelijk zelf kan schrijven. Wat ook een groot verschil is tussen Less en Scss, is dat less gebouwd is met het idee dat je hier heel veel kleine bestandjes van hebt, die je door je hele applicatie heen plaatst. Less is dus ook meer gefocussed op het importeren en exporteren van variabelen, mixins of functies vanuit andere bestanden. Ook kan je in zowel Less als Scss gewoon de CSS kan schrijven zoals je gewent bent

De twee die het meeste verschillen zijn Less en Sass. Deze verschillen zowel in Syntax als in functionaliteiten. Ook is Sass gebouwd met Ruby en is Less gebouwd met JavaScript.

Door dat laatste zinnetje neig ik het meeste naar Less. De syntax van alle drie de pre-compilers zijn makkelijk te leren, maar functies schrijven vind ik logischer in Less. Zo ook het maken van mixins etc. Verder zitten er eigenlijk maar hele kleine verschillen tussen de drie. Maar toch om deze redenen werk ik het liefst met Less.
