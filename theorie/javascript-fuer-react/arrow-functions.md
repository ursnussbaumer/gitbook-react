# Arrow Functions

In diesem Abschnitt lernst du die Schreibweise von _Arrow Functions_ in JavaScript kennen, einschliesslich verkürzter Formen mit implizitem Rückgabewert und mit einem oder mehreren Parametern.

## Syntax&#x20;

Eine _**Arrow Function**_ ist eine kompakte Schreibweise für Funktionen in JavaScript. Sie verwendet den Pfeil `=>` zwischen Parameterliste und Funktionskörper.&#x20;

Zum Vergleich eine klassische Funktion und ihre Arrow-Variante. Beide berechnen den Preis inklusive Mehrwertsteuer.

```javascript
// classic function expression
const addVat = function (price) {
  return price * 1.081;
};
// arrow function with block body
const addVatArrow = (price) => {
  return price * 1.081;
};
console.log(addVat(100));      // 108.1
console.log(addVatArrow(100)); // 108.1
```

## Parameter: Keiner, einer oder mehrere

Die Klammern um die Parameter richten sich nach deren Anzahl.&#x20;

* Ohne Parameter sind leere Klammern Pflicht.&#x20;
* Bei genau einem einfachen Parameter dürfen sie entfallen.&#x20;
* Bei zwei oder mehr Parametern sind sie immer nötig.

<table><thead><tr><th width="181.7667236328125">Parameter</th><th>Schreibweise</th><th>Beispiel</th></tr></thead><tbody><tr><td>Keiner</td><td><code>() => ...</code></td><td><code>() => 42</code></td></tr><tr><td>Einer</td><td><code>x => ...</code> oder <code>(x) => ...</code></td><td><code>x => x * 2</code></td></tr><tr><td>Mehrere</td><td><code>(a, b) => ...</code></td><td><code>(a, b) => a + b</code></td></tr><tr><td>Mit Standardwert</td><td><code>(x = 1) => ...</code></td><td><code>(city = "Bern") => city</code></td></tr></tbody></table>

💡Viele Teams setzen die Klammern auch bei einem Parameter immer. Das ist einheitlich und vermeidet Fehler, sobald später ein zweiter Parameter oder ein Standardwert dazukommt.

## Implizite Rückgabe

Wenn der Funktionskörper aus genau einem Ausdruck besteht, kannst du die geschweiften Klammern sowie `return` weglassen. Der Wert des Ausdrucks wird dann automatisch zurückgegeben, das nennt sich: Implizite Rückgabe oder auf englisch _**implicit return**_. Verwendest du geschweifte Klammern, brauchst du `return` immer, sonst erhältst du `undefined`.

```javascript
// implicit return: one expression, no braces, no return
const square = (n) => n * n;
const greet = () => "Hello!";
const add = (a, b) => a + b;

// block body: several statements, explicit return
const describeTemp = (celsius) => {
  const rounded = Math.round(celsius);
  return `${rounded} °C`;
};

// common mistake: braces without return
const broken = (n) => { n * n };

console.log(square(4));         // 16
console.log(add(2, 3));         // 5
console.log(describeTemp(21.6)); // "22 °C"
console.log(broken(4));         // undefined
```

{% hint style="warning" %}
Geschweifte Klammern ohne `return` sind der häufigste Anfängerfehler: Die Funktion läuft, liefert aber `undefined` zurück.
{% endhint %}

### Objekte zurückgeben

Bei einer Kurzform, die ein Objekt-Literal zurückgibt, entsteht ein Problem: JavaScript deutet die geschweiften Klammern als Funktionskörper. Mit einer einzigen Eigenschaft wird `city:` dann als Label gelesen, und die Funktion liefert `undefined`. Mit mehreren Eigenschaften gibt es sogar einen `SyntaxError` – der ganze Code läuft dann nicht. Setze das Objekt deshalb in runde Klammern.

```javascript
// wrong: braces are read as a function body, not as an object
const wrong = (city) => { city: city }; // undefined: "city:" is read as a label
// with two properties, (city, temp) => { city: city, temp: temp } is a SyntaxError

// correct: wrap the object literal in parentheses
const makeReading = (city, temp) => ({ city: city, temp: temp });

console.log(wrong("Zurich"));           // undefined
console.log(makeReading("Zurich", 18)); // { city: "Zurich", temp: 18 }
```

## Übungsaufgaben

### Übung 1

{% tabs %}
{% tab title="Aufgabe" %}
Schreibe `function double(x) { return x * 2; }` als Arrow Function in der kürzestmöglichen Form.
{% endtab %}

{% tab title="Lösung" %}
```javascript
const double = x => x * 2;
```
{% endtab %}
{% endtabs %}

### Übung 2

{% tabs %}
{% tab title="Aufgabe" %}
Schreibe eine Arrow Function `toFahrenheit`, die Grad Celsius umrechnet (Formel: c \* 9 / 5 + 32). Sie soll ein Objekt `{ celsius, fahrenheit }` zurückgeben. Welche Klammern brauchst du?
{% endtab %}

{% tab title="Lösung" %}
```javascript
const toFahrenheit = c => ({ celsius: c, fahrenheit: c * 9 / 5 + 32 });
```

Runde Klammern um das Objekt sind zwingend nötig. Ohne sie würde `{ celsius: ...}` als Funktionskörper interpretiert werden.
{% endtab %}
{% endtabs %}

### Übung 3

{% tabs %}
{% tab title="Aufgabe" %}
Warum liefert `const f = (x) => { x + 1 };` beim Aufruf `f(2)` den Wert `undefined`?
{% endtab %}

{% tab title="Lösung" %}
Weil `return` fehlt. `{}` verlangt ein explizites `return`.

Richtig wären:&#x20;

* `const f = (x) => { return x + 1; };`&#x20;
* `const f = (x) => x + 1;`
{% endtab %}
{% endtabs %}
