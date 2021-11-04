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
