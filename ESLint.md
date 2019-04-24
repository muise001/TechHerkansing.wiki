# ES-Lint
Consistentie in je werk is belangrijk. Je zou van jezelf snel zeggen dat je code heel consistent is, omdat je de enige bent die eraan werkt. Hierdoor gebruiken mensen die in hun eentje werken aan projecten minder snel linters. Maar werken we nou wel zo consistent als we alleen werken?

In mijn geval is het antwoord op deze vraag : **Nee**. Dit komt doordat ik vaak gebruik maak van de "auto-complete" functie die ingebouwd zit in mijn teksteditor. Als ik bijvoorbeeld `log` type, dan maakt hij er zelf `console.log();` van. Het laatste teken hierbij is erg belangrijk... De Puntkomma. Deze gebruik ik zelf namelijk nooit, maar staat af en toe wel tussen m'n code door deze (misschien hierom wel on-)handige auto-complete functie. Dit is een manier waarop inconsistente code ontstaat.

Maaaaar.... Een linter is veel meer dan opmaak en consistentie. Het drukt je ook mooi met je neus op de feiten. Zo kan je je linter instellen om ongebruikte variabelen aan te kaarten, lege functies, anonieme functies, onbereikbare code en nog veel meer.

Na het onderzoeken van linters kwam ik erachter dat er een linter is die de markt beheerst als het gaat over Javascript. [ESLint](https://eslint.org/). 

Ik had vrij veel moeite om de linter te begrijpen. Al snel kwam ik op internet veel `.json`, `.js` en packages tegen die "De goede instellingen" zouden aanbieden. Nadat ik er een paar gedownload had en wilde instellen liep ik vast. **Hoe installeer ik in hemelsnaam een linter**

## Installatie
Het installeren van een linter bestaat uit twee stappen.
1. Het downloaden van de linter in je browser
2. Het samenstellen van een configuratiebestand met je persoonlijke preferenties

**Stap 1**
Stap 1 is heel makkelijk. Je gaat in je tekst-editor (in mijn geval Atom) naar de library (`cmd + ,`) en navigeert naar packages. Daar zoek je naar "linter-eslint". Hierna installeer je uiteraard deze package.

Nu ben je er nog niet. Alle lint-functionaliteiten zijn na de installatie bij "default" uitgeschakeld. Dit brengt ons bij stap 2.

**Stap 2**
Je kan op twee manieren een linter samenstellen. 
1. Een bestand aanmaken die `.eslintrc` heet.
2. Een eslintConfig toevoegen in je `package.json`

Let er bij de eerste optie op dat je deze linter op het hoogste niveau in je applicatie neerzet, anders lint je linter nog steeds niet.

## De Linter is geïnstalleerd... wat nu?
Je linter staat nu klaar om gebruikt te worden. Maar wat wil je allemaal gaan linten? Dat is een goeie vraag, vooral met meer dan 270 individuele lint-opties. 

In het begin dacht ik: "moet ik nou die hele linter handmatig samenstellen?". Dat leek me veel gedoe. Ik ben toen gaan kijken naar opties van voor geconfigureerde linters. Je hebt hele bekende zoals die van "Airbnb" en onbekende packages op [npmjs.com](npmjs.com). Verder kan je googlen tot je een ons weegt, maar uiteindelijk kom je altijd bij de - op het eerste gezicht - slecht gedocumenteerde website van ESLint. In de "getting started" tab laten ze je kennis maken met hun meest "basic" functionaliteiten. Dan denk je... is dit alles...? Na de hele site uitgeplozen te hebben kwam ik bij [een plek waar je zelf je linter kan samenstellen](https://eslint.org/demo/) door gemakkelijk checkboxes aan of uit te vinken. Daarna kan je deze configuratie makkelijk downloaden en in je project neerzetten.

## Mijn linter
uiteindelijk is dit mijn linter geworden 
```json
{
    "rules": {
        "no-case-declarations": 2,
        "no-compare-neg-zero": 2,
        "no-const-assign": 2,
        "no-constant-condition": 2,
        "no-dupe-args": 2,
        "no-dupe-class-members": 2,
        "no-dupe-keys": 2,
        "no-duplicate-case": 2,
        "no-empty": 2,
        "no-ex-assign": 2,
        "no-extra-semi": 2,
        "no-fallthrough": 2,
        "no-func-assign": 2,
        "no-global-assign": 2,
        "no-inner-declarations": 2,
        "no-invalid-regexp": 2,
        "no-irregular-whitespace": 2,
        "no-mixed-spaces-and-tabs": 2,
        "no-redeclare": 2,
        "no-regex-spaces": 2,
        "no-self-assign": 2,
        "no-sparse-arrays": 2,
        "no-undef": 2,
        "no-unexpected-multiline": 2,
        "no-unreachable": 2,
        "no-unsafe-finally": 2,
        "no-unsafe-negation": 2,
        "no-unused-labels": 2,
        "no-unused-vars": 2,
        "no-useless-escape": 2,
        "valid-typeof": 2,
        "camelcase": 2,
        "comma-spacing": 2,
        "global-require": 2,
        "indent": [2, 2],
        "linebreak-style": 2,
        "no-console": 1,
        "no-duplicate-imports": 2,
        "no-inline-comments": 2,
        "no-undef-init": 2,
        "no-undefined": 2,
        "no-underscore-dangle": 2,
        "no-useless-catch": 2,
        "no-var": 2,
        "object-curly-newline": 2,
        "object-curly-spacing": [2, "always"],
        "prefer-const": 2,
        "prefer-arrow-callback": 2,
        "prefer-destructuring": 2,
        "prefer-spread": 2,
        "semi": 2,
        "spaced-comment": 2
    },
    "env": {
      "node": true,
      "es6": true,
      "shared-node-browser": true,
      "browser" : true,
    }
}

```

### Bronnen 
* [ESlint](https://eslint.org/)
* [Why You Should Always Use a Linter](https://medium.com/dailyjs/why-you-should-always-use-a-linter-and-or-pretty-formatter-bb5471115a76)
