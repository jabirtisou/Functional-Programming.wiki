## Dag 1

* Api zoeken
* Api Fetch

In week1 heb ik node gebruikt om het json bestand op te halen met FS alleen kan ik dit niet gebruiken voor API. Hiervoor moet ik fetch gebruiken. Om Fetch te gebruiken in node moest ik een module installeren genaamd [Node-Fetch](https://www.npmjs.com/package/node-fetch).
Ik heb geen interessante bruikbare api kunnen vinden wat ik leuk vond om het te gaan gebruiken als visualisatie in week3. Ik had wel een vlieg api gevonden waarmee ik bekende vlieg routes zou kunnen ophalen maar het bleek dat ik ervoor moest betalen. Na lang zoeken kwam ik op het idee om een api te gaan zoeken waar ik wereldwijd bigmac prijzen kan ophalen om dit geografisch te gaan visualiseren wat ik best interessant vind. Ik heb alleen een csv kunnen vinden op [GitHub](https://github.com/TheEconomist/big-mac-data) die goed up-to-date was. Het komt af van de magazine The economist. Ik heb dit [geconvert](https://csvjson.com/csv2json) naar een json bestand en [online](https://jsonbin.io) gezet om dit als api te fetchen.

```js
import fetch from 'node-fetch'; // Importing node-fetch

fetch('https://api.jsonbin.io/b/617fc7b54a82881d6c688213')
  .then(function (response) {
    // The JSON data will arrive here
    return response.json();
  })
  .then(function (data) {
    console.log(data);
  })
  .catch(function (err) {
    console.log(err);
  });
```

### Bronnen
https://github.com/TheEconomist/big-mac-data <br/>
https://csvjson.com/csv2json <br/>
https://jsonbin.io <br/>

## Dag 2

* Hoe ga ik mijn BigmacINDEX cleanen?
* Laatste jaar ophalen onderzoeken
* Prijs afronden naar 2 decimalen onderzoeken

In week1 heb ik de dataset gecleaned op string naar int maar dat is niet meer bruikbaar op deze api dus heb ik nieuwe functies bedacht hoe ik deze api ga cleanen. Deze dataset bestaat uit heel veel data namelijk sinds het jaar 2001. Ik ga proberen om alleen van het jaar 2021 op te halen. En om de dollar_price af te ronden naar 2 decimalen.

Om een bepaald jaargetal op te halen 

### Bronnen
## Dag 1

* Api zoeken
* Api Fetch

In week1 heb ik node gebruikt om het json bestand op te halen met FS alleen kan ik dit niet gebruiken voor API. Hiervoor moet ik fetch gebruiken. Om Fetch te gebruiken in node moest ik een module installeren genaamd [Node-Fetch](https://www.npmjs.com/package/node-fetch).
Ik heb geen interessante bruikbare api kunnen vinden wat ik leuk vond om het te gaan gebruiken als visualisatie in week3. Ik had wel een vlieg api gevonden waarmee ik bekende vlieg routes zou kunnen ophalen maar het bleek dat ik ervoor moest betalen. Na lang zoeken kwam ik op het idee om een api te gaan zoeken waar ik wereldwijd bigmac prijzen kan ophalen om dit geografisch te gaan visualiseren wat ik best interessant vind. Ik heb alleen een csv kunnen vinden op [GitHub](https://github.com/TheEconomist/big-mac-data) die goed up-to-date was. Het komt af van de magazine The economist. Ik heb dit [geconvert](https://csvjson.com/csv2json) naar een json bestand en [online](https://jsonbin.io) gezet om dit als api te fetchen.

```js
import fetch from 'node-fetch'; // Importing node-fetch

fetch('https://api.jsonbin.io/b/617fc7b54a82881d6c688213')
  .then(function (response) {
    // The JSON data will arrive here
    return response.json();
  })
  .then(function (data) {
    console.log(data);
  })
  .catch(function (err) {
    console.log(err);
  });
```

### Bronnen
https://github.com/TheEconomist/big-mac-data <br/>
https://csvjson.com/csv2json <br/>
https://jsonbin.io <br/>

## Dag 2

* Hoe ga ik mijn BigmacINDEX cleanen?
* Laatste jaar ophalen onderzoeken
* Prijs afronden naar 2 decimalen onderzoeken

In week1 heb ik de dataset gecleaned op string naar int maar dat is niet meer bruikbaar op deze api dus heb ik nieuwe functies bedacht hoe ik deze api ga cleanen. Deze dataset bestaat uit heel veel data namelijk sinds het jaar 2001. Ik ga proberen om alleen van het jaar 2021 op te halen. En om de dollar_price af te ronden naar 2 decimalen.

Om een bepaald jaargetal op te halen is er een methode voor genaamd `getFullYear()`. Deze methode zorgt ervoor dat alleen jaartal uit een hele datum opgehaald wordt.

Om een getal af te ronden naar 2 decimalen ga ik .toFixed(2); gebruiken. Alleen wordt dit dan wel een string maar dit ga ik parseFLoat zodat het een getal wordt.

### Bronnen
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/getFullYear
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/parseFloat

## Dag 3
* Laatste jaar data ophalen
* afronden 2 decimalen.


Ik activeer de functie [in](https://github.com/jabirtisou/Functional-Programming/blob/main/Week2/script.js) fetch en waar de functie gebruikt moet worden dus data. Dit zet ik in een forLoop en geef ik het een nieuwe variabel genaamd data. De date constructur link ik met de datum uit de dataset uit het variabel data. Daarna gebruik ik een if statement of het jaar 2021 die de uitkomst is als de methode getfullyear wordt gebruikt. ALs dit true is push ik dit naar een nieuwe array genaamd final data en return ik dit.

```js
function parseOnlyLatestDate(datas) {
  // Function to parse only if the year is 2021
  let finalData = [];
  for (let i = 0; i < datas.length; i++) {
    let data = datas[i];
    let date = new Date(data.date); // Date() constructor
    if (date.getFullYear() == '2021') {
      // getFullYear() method returns the year
      finalData.push(data);
    }
  }
  return finalData;
}
```

Ik doe hier precies hetzelfde als bij de parseOnlyLatestDate(). Ik gebruik hier een for loop en ik geef de dataset een nieuw variable. Ook geef ik de dollar_price in de dataset een variabel. Die verander ik naar 2 decimale met behulp van toFixed(). Maar ik kwam erachter dat de uitkomst een string was dus gebruik ik parseFloat om dit te veranderen naar een getal.

```js
function parseDecimals(datas) {
  let finalData = [];
  for (let i = 0; i < datas.length; i++) {
    let data = datas[i];
    let dollar_price = data.dollar_price.toFixed(2); // parsing to 2 decimal
    data.dollar_price = parseFloat(dollar_price); // Convert from string to float and sending new values to data
    finalData.push(data);
  }
  return finalData;
}

```
