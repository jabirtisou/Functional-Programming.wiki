Ik heb de dataset van de Enquête met behulp van mijn geschreven code kunnen cleanen hoe ik het wilde. Ik heb de input van de Json file kunnen ophalen. Met parseInt heb ik ervoor gezorgd dat de int uit de string gehaald wordt en overblijft.

Input 
```js
{
    "Wat is je favoriete soort huisdier?": "Hond",
    "Wat is je oogkleur?": "Blauw",
    "Wat is je favoriete windrichting?": "Noord",
    "Op een schaal van 1 tot 10, hoeveel zin heb je in de Tech Track?": 6,
    "Kies zelf of je deze vraag beantwoord.": "Misschien",
    "Wat is je favoriete datum?": "24/11/2000",
    "Wat is je favoriete datum, maar nu in tekst!": "vierentwintig-elf-tweeduizend",
    "Wat is je favoriete zuivelproduct?": "Kaas",
    "Welke kleur kledingstukken heb je aan vandaag? (Meerdere antwoorden mogelijk natuurlijk...)": "Groen, Zwart, Wit",
    "Op welke verdieping van het TTH studeer je het liefst?": "3e", //String
    "Wat wil je worden als je groot bent?": "succesvol",
    "Wat wilde je later worden als je groot bent, maar nu toen je zelf 8 jaar was.": "Astronaut",
    "Kaas is ook een zoogdier?": "Toffe dingen bouwen",
    "Als je later een auto zou kopen, van welk merk zou deze dan zijn?": "Geen idee"
  },
```

Output 
```js
{
    "Wat is je favoriete soort huisdier?": "Hond",
    "Wat is je oogkleur?": "Blauw",
    "Wat is je favoriete windrichting?": "Noord",
    "Op een schaal van 1 tot 10, hoeveel zin heb je in de Tech Track?": 6,
    "Kies zelf of je deze vraag beantwoord.": "Misschien",
    "Wat is je favoriete datum?": "24/11/2000",
    "Wat is je favoriete datum, maar nu in tekst!": "vierentwintig-elf-tweeduizend",
    "Wat is je favoriete zuivelproduct?": "Kaas",
    "Welke kleur kledingstukken heb je aan vandaag? (Meerdere antwoorden mogelijk natuurlijk...)": "Groen, Zwart, Wit",
    "Op welke verdieping van het TTH studeer je het liefst?": 3, //Int
    "Wat wil je worden als je groot bent?": "succesvol",
    "Wat wilde je later worden als je groot bent, maar nu toen je zelf 8 jaar was.": "Astronaut",
    "Kaas is ook een zoogdier?": "Toffe dingen bouwen",
    "Als je later een auto zou kopen, van welk merk zou deze dan zijn?": "Geen idee"
  },
```