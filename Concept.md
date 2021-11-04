Om te bedenken wat ik precies ga cleanen uit de dataset ben ik eerst kritisch naar de antwoorden gaan kijken. Ik ben naar problemen gaan zoeken die ik eventueel graag wil oplossen. De problemen die ik tegen ben gekomen:

Wel/geen hoofdletter,<br/>
lege antwoorden,<br/>
'3de verdieping' of letterlijk '3', <br/>
zelfde beroep maar anders geschreven (Frontend of Front-end). <br/>

Ik heb gekozen om de antwoorden van de vraag '_Op welke verdieping van het TTH studeer je het liefst?_' te gaan cleanen. Enkele antwoorden bestaan alleen uit een getal bijv: 3 of 2. Maar andere antwoorden zijn letterlijk geschreven zoals 2de verdieping of 3de verdieping.
Ik wil de antwoorden die letterlijk geschreven zijn veranderen naar een getal.

Van 
```js
"Op welke verdieping van het TTH studeer je het liefst?": "3e verdieping"
```
Naar 
```js
"Op welke verdieping van het TTH studeer je het liefst?": 3
```

Ik wil de antwoorden die een cijfer bevatten veranderen van een String naar een INT.
