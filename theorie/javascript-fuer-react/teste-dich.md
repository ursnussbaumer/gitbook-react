---
description: >-
  Lernzielkontrolle (Arrow Functions, Callbacks, Destructuring, Spread,
  Array-Methoden, Module).
icon: golf-flag-hole
---

# Teste dich

## Aufgabe 1

Zum Aufwärmen.

{% tabs %}
{% tab title="Aufgabe" %}
Schreibe die folgende Funktion als Arrow Function in der kürzestmöglichen Form (mit impliziter Rückgabe).

```javascript
function createExpense(title, amount) {
  return { title: title, amount: amount };
}
```
{% endtab %}

{% tab title="Lösung" %}
```javascript
const createExpense = (title, amount) => ({ title: title, amount: amount });

console.log(createExpense("Kino", 18)); // { title: "Kino", amount: 18 }
```

Die runden Klammern um das Objekt sind zwingend. Ohne sie würden die geschweiften Klammern als Funktionskörper gelesen, und es gäbe einen `SyntaxError`.
{% endtab %}
{% endtabs %}

## Aufgabe 2

Gegeben ist die folgende Higher-Order Function. Sie wendet den Callback `fn` auf jeden Preis an und gibt die Ergebnisse als neues Array zurück.

```javascript
const applyToAll = (prices, fn) => {
  const result = [];
  for (const p of prices) {
    result.push(fn(p));
  }
  return result;
};
```

{% tabs %}
{% tab title="Aufgabe" %}
Rufe `applyToAll` mit den Preisen `[20, 50, 8]` so auf, dass alle Preise um 10 % reduziert werden. Übergib den Callback als Arrow Function.
{% endtab %}

{% tab title="Lösung" %}
```javascript
const reduziert = applyToAll([20, 50, 8], (p) => p * 0.9);
console.log(reduziert); // [18, 45, 7.2]
```
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Frage" %}
Weshalb funktioniert der folgende Aufruf nicht? Wie lautet er richtig?

```javascript
const halbieren = (p) => p / 2;
applyToAll([20, 50, 8], halbieren());
```
{% endtab %}

{% tab title="Antwort" %}
Mit `halbieren()` wird die Funktion sofort aufgerufen (ohne Argument, Ergebnis `NaN`). An `applyToAll` wird also nur dieser Wert übergeben und keine Funktion, deshalb folgt der Fehler `TypeError: fn is not a function`. Richtig ist die **Referenz** auf die Funktion:

```javascript
applyToAll([20, 50, 8], halbieren); // [10, 25, 4]
```
{% endtab %}
{% endtabs %}

## Aufgabe 3

{% tabs %}
{% tab title="Aufgabe" %}
Hole mit Destructuring die Eigenschaften `title` und `date` aus dem folgenden Objekt in zwei Variablen.

```javascript
const transaction = { id: 7, title: "Velo-Service", amount: 85, date: "2026-12-02" };
```
{% endtab %}

{% tab title="Lösung" %}
```javascript
const { title, date } = transaction;
```
{% endtab %}
{% endtabs %}

## Aufgabe 4

{% tabs %}
{% tab title="Aufgabe" %}
Was steht nach dem Ausführen in `a` in `b` und in `c`?

```javascript
const a = ["x", "y"];
const b = [...a, "z"];
const c = ["w", ...b]
```
{% endtab %}

{% tab title="Lösung" %}
`a` ist unverändert `["x", "y"]`\
`b` ist ein neues Array `["x", "y", "z"]`\
`c` ist ein neues Array `["w", "x", "y", "z"]`
{% endtab %}
{% endtabs %}

## Aufgabe 5

{% tabs %}
{% tab title="Aufgabe" %}
Erstelle aus dem Array `namen` ein neues Array, in dem alle Namen in Grossbuchstaben stehen.

```javascript
const namen = ["Lea", "Nico", "Mia"];
```
{% endtab %}

{% tab title="Lösung" %}
```javascript
const gross = namen.map((n) => n.toUpperCase());
// ["LEA", "NICO", "MIA"]
```
{% endtab %}
{% endtabs %}

## Aufgabe 6

Gegeben ist folgende Liste von Transaktionen:

```javascript
const transactions = [
  { title: "Lohn", amount: 850, type: "income" },
  { title: "Kino", amount: 18, type: "expense" },
  { title: "Pizza", amount: 22, type: "expense" },
];
```

{% tabs %}
{% tab title="Aufgabe" %}
Berechne mit `filter()` und `reduce()` die Summe aller Ausgaben (`type === "expense"`).
{% endtab %}

{% tab title="Lösung" %}
```javascript
const totalAusgaben = transactions
  .filter((t) => t.type === "expense")
  .reduce((summe, t) => summe + t.amount, 0);
// 40
```
{% endtab %}
{% endtabs %}

## Aufgabe 7

{% tabs %}
{% tab title="Frage" %}
Weshalb schreibt man in React `[...liste].sort(...)` statt nur `liste.sort(...)`?
{% endtab %}

{% tab title="Antwort" %}
`sort()` verändert das ursprüngliche Array. In React darf der State aber nicht direkt verändert werden. Mit `[...liste]` wird zuerst eine Kopie erstellt, die dann gefahrlos sortiert werden kann.&#x20;

Mehr Informationen zum State folgen im Kapitel [State und Listen](../state-und-listen/).
{% endtab %}
{% endtabs %}

## Aufgabe 8

{% tabs %}
{% tab title="Frage" %}
Die Datei `Summary.jsx` enthält `export default Summary;`.&#x20;

Die Datei `utils.js` enthält `export function formatChf(betrag) {...}`.

Wie importierst du beides in `App.jsx`?
{% endtab %}

{% tab title="Antwort" %}
```javascript
import Summary from './Summary.jsx';
import { formatChf } from './utils.js';
```

Der Default-Export wird ohne, der benannte Export mit geschweiften Klammern importiert.
{% endtab %}
{% endtabs %}
