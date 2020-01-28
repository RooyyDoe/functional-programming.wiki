# Wat zijn ES6 Modules?
Een module is niets meer dan een stuk JavaScript-code (die een eigen bestand heeft). Deze javascript code kan je dan exporteren en importeren in een andere file.

Je kan een import op verschillende manieren doen. Om de hele file te importeren in een andere file doe je dat op deze manier: `import * from './example/path.js'`. Nu kan je alles wat er in deze file staat gebruiken in de file waar je de import aanroept. Imports worden meestal boven aan een file gezet. 

Als je bijvoorbeeld maar één functie wil importeren van een file dan kan dat op deze manier:

`import functionExample from './example/path.js'`

Als een javascript file maar één functie heeft die je wilt exporteren moet er `export default` voor worden gezet en dan kan die worden opgevraagd in een import.

Er kunnen ook meerdere functies staan in een javascript file. Wanneer je deze wilt exporteren moet je er alleen `export` voorzetten en dan boven aan deze javascript file moet je ze dan definiëren.

```javascript

export default {
   functionExample,
   functionExample2
}

```

# Waarom heb ik dit gebruikt?

Als er modules worden gebruikt, wordt de code opgesplitst in verschillende bestanden. Op deze manier kan de code op elke gewenste manier gescheiden worden. Een groot deel van front-end ontwikkelaars zal dit gebruiken om dingen overzichtelijk te houden en hun code gemakkelijk te onderhouden te maken. Het geeft een overzichtelijk structuur in de code en als er ergens wat moet worden aangepast is dit makkelijk te verwerken.
