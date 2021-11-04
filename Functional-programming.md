Er wordt van ons verwacht dat we code schrijven volgens het functional programming. Functional programming houdt in dat de gecodeerde functies maar 1 functie mogen hebben.
Zo worden er geen loops (for, while, etc.) gebruikt en geen variabelen binnen de functies gebruikt. 

Functional programming houdt in dat er pure functies gebruikt worden. Hierdoor is het debuggen van de functies een stuk makkelijker, omdat de rest van de functies gewoon hun taak blijven uitvoeren.
De functies in functional programming zijn herbruikbaar. 

Bij de modules in dit project is gebruik gemaakt van functional programming. De functies zijn namelijk herbruikbaar en hebben maar 1 taak. 

```javascript
module.exports = data => data.map(item => item.replace('FC', '').trim())
```

#### Bronnen
* Banz Feed, M. (z.d.). An introduction to functional programming in JavaScript. Opensource.Com. Geraadpleegd op 4 november 2021, van https://opensource.com/article/17/6/functional-javascript