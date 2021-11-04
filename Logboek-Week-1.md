## Dag 1

* Intro van het vak gevolgd
* Enquête ingevuld
* Git [repo](https://github.com/jabirtisou/Functional-Programming) aangemaakt
* [Dataset](https://github.com/jabirtisou/Functional-Programming#-license) bekeken 
* Cleaning keuze gemaakt voor mijn [concept](https://github.com/jabirtisou/Functional-Programming/wiki/Concept)


## Dag 2

* Json ophalen in JS
* Onderzocht hoe ik int kan laten herkennen uit string
* Hoe ik de specifieke vraag uit het object kan pakken.

Ik ben eerst gaan zoeken hoe ik mijn JSON bestand kan ophalen. Ik kwam verschillende manieren tegen op het [internet](https://stackoverflow.com/questions/19706046/how-to-read-an-external-local-json-file-in-javascript). Ik heb gekozen om fs library te gebruiken. Hiermee zou ik eventueel na het cleanen de dataset opnieuw in een nieuwe json bestand kunne opslaan. Om fs library te gebruiken moest ik eerst nodeJS gaan installeren omdat het zonder niet werkt. Fslibary is van Nodejs. Ik hoefde geen package te downloaden.
Het was erg simpel:

```js
fs = require("fs"); // Fs module ophalen
var file = "data.json"; // Bestandnaam van de dataset
var data = JSON.parse(fs.readFileSync(file)); // Door parse verandert JSON in een object.
```

Hierna ben ik verder op onderzoek gegaan hoe ik een cijfer kan laten herkennen uit een string. Door een tip van Robert ben ik gaan kijken naar parseINT. Dit is een manier dat gemakkelijk de int uit een string haalt zonder complexe code. Ik ben het eerst gaan testen door een variable ante maken met een zelfde antwoord uit het dataset. Het ging wel eerst fout omdat ik geen variable had meegegeven waar parscint zou moeten opslaan.

```js
var test = parseInt("1e verdieping");
console.log(test); //output: 1
```

Daarna ben ik gaan zoeken hoe ik de specifieke vraag "Op welke verdieping van het TTH studeer je het liefst?" kan pakken uit elke object om daaruit de value Parseint uit te gaan voeren.
Ik heb een variable aangemaakt met de vraag. Hiermee ga ik in elke object dmv forEach laten controleren met een for loop waar de key en value uit elkaar wordt gehaald of de key gelijk is aan de variabele die ik heb aangemaakt met de vraag dit heb ik zo gedaan.

```js
const questionKey = "Op welke verdieping van het TTH studeer je het liefst?";
data.forEach((obj) => {
    for (let [key, value] of Object.entries(obj)) {
      if (key === questionKey) {
    }
```


### Bronnen
https://stackoverflow.com/questions/19706046/how-to-read-an-external-local-json-file-in-javascript
https://stackoverflow.com/questions/54907549/keep-only-selected-keys-in-every-object-from-array
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/entries
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach

## Dag 3

* Values Parseint
* Volledige output krijgen als de dataset

Door middel van de if statement die ik gister heb gemaakt hoef ik alleen nog de parseint aan toe te voegen dat de value wordt aangepast. Als het niet mogelijk is om de value parseINT dan krijg ik de output isNaN. Als dit de uitkomst is geef ik hetzelfde terug als de input en wordt er niks mee gedaan. Als het niet zo is dan wordt de value wel parseINT en wordt het antwoord verandert naar het getal. Aan de if statement van de question key moest ik wel nog een else toevoegen als de question key false is zodat de overige vragen ook worden meegenomen naar de nieuwe dataset object Temp.

```js
const temp = {};
  for (let [key, value] of Object.entries(obj)) {
    if (key === questionKey) {
      if (isNaN(parseInt(value))) {
        temp[key] = value;
      } else {
        temp[key] = parseInt(value);
      }
    } else {
      temp[key] = value;
    }
```

## Dag 4

* De objects in een array stoppen net als een Json.

In de foreach wordt alles meegegeven aan het object temp dit push ik door naar de array newJson.

```js
var questionKey = ["Op welke verdieping van het TTH studeer je het liefst?"];
const result = data.map((e) => {
  const obj = {};
  keys_to_keep.forEach((k) => (obj[k] = e[k]));
  return obj;
});
const newJson = [];
data.forEach((obj) => {
  const temp = {};
  for (let [key, value] of Object.entries(obj)) {
    if (key === questionKey) {
      if (isNaN(parseInt(value))) {
        temp[key] = value;
      } else {
        temp[key] = parseInt(value);
      }
    } else {
      temp[key] = value;
    }
  }

  newJson.push(temp);
});

console.log(newJson);
```

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/push

## Dag 5

* Functies schrijven

Dit vond ik best lastig omdat het natuurlijk best nieuw is. Ik heb daarom op codeacedemy een snelle course gevolgd om functions aan te maken dit heeft me best goed geholpen.

Ik heb mijn [code](https://github.com/jabirtisou/Functional-Programming/blob/main/Week1/script.js) verdeeld over 5 functies + ik heb nog een extra functie toegevoegd als er een lege antwoord dat er 'no awnser' wordt ingevuld. :

https://www.codecademy.com/learn/introduction-to-javascript/modules/learn-javascript-functions

