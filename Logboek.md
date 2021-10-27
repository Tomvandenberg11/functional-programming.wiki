### Maandag 25 oktober
We begonnen met een introductie over het vak. Daarna hebben we de vragenlijst voor de dataset ingevuld. We kregen de groepjes en daarna was het de bedoeling om de dataset op te schonen en bruikbare dingen te zoeken. Aan het einde van de dag sloten we af met een check-out, waarbij ieder lid van de supportgroep zei wat zij/hij vandaag gedaan had.

### Dinsdag 26 oktober
Vandaag begon de dag met theorie. We kregen een recap van blok-tech waarbij we uitleg kregen over onder andere het werken met Git.

Daarna gingen we door met zelfstandig werken. Ik ben begonnen met het opzetten van een project met Node en Express.js. Dit zodat ik mijn code kan tonen in de browser. Daarna ging ik door met het omzetten van de dataset naar oogkleuren. Dit lukte nog niet. Ik heb onderzoek gedaan naar verschillende packages om de data, zoals: [Color string](https://www.npmjs.com/package/color-string), [Translate](https://www.npmjs.com/package/translate) en [Google Translate](https://www.npmjs.com/package/google-translate).

### Woensdag 27 oktober
We begonnen

Na de research van gisteren kwam ik er achter dat ik niet vond wat ik kon gebruiken om de oogkleuren om te zetten naar het Engels. Ik heb besloten om de ingevoerde kleuren in een switch te zetten zodat de kleuren omgzet worden naar Engels.

``` javascript
const getColor = function (color) {
    switch (color) {
        case 'bruin':
            return 'sienna'
        case 'blauw':
            return 'deepskyblue'
        case 'grijs':
            return 'gray'
        case 'groen':
            return 'green'
        case 'donkerbruin':
            return 'saddlebrown'
        case 'groen - grijs':
            return 'darkseagreen'
        case 'groen-grijs':
            return 'darkseagreen'
        case 'groen-blauw':
            return 'mediumaquamarine'
    }
}
```

Hierdoor worden de kleuren omgezet naar Engels, waarna ik ze omzet naar een nieuwe array, welke wordt doorgestuurd naar de homepage.
Vervolgens is het mogelijk om de array om te zetten naar rgb kleuren met de plugin: https://www.npmjs.com/package/color-string. Dit heb ik voor nu niet nodig omdat ik de kleuren heb omgezet naar kleuren welke css herkent.

```javascript
const arrayLength = color.length;

  function translateColor(item) {
    return getColor(item)
  }

  const rgb = []

  for ( let i = 0; i < arrayLength; i++) {
    rgb.push(translateColor(color[i]))
  }

  app.get('/', (req, res) => res.render('index.ejs', {
    data: rgb,
  }))
```

### Bronnen:
- https://stackoverflow.com/questions/38179077/what-is-the-proper-way-to-loop-through-an-array-in-an-ejs-template-after-an-ajax
- https://varietyscript.wordpress.com/2013/05/18/switch-versus-object-with-forin-loop-in-javascript/
- https://www.w3schools.com/js/js_switch.asp
- https://drafts.csswg.org/css-color/#named-colors
- https://github.com/Qix-/color-string