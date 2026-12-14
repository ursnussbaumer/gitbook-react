---
description: Lernzielkontrolle (Destructuring, Spread, Array-Methoden, Module).
icon: golf-flag-hole
---

# Teste dich

## Aufgabe 1

Zum Aufwärmen.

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

## Aufgabe 2

{% tabs %}
{% tab title="Aufgabe" %}
Was steht nach dem Ausführen in `a` und in `b`?

```javascript
const a = ["x", "y"];
const b = [...a, "z"];
```
{% endtab %}

{% tab title="Lösung" %}
`a` ist unverändert `["x", "y"]`.\
`b` ist ein neues Array `["x", "y", "z"]`.
{% endtab %}
{% endtabs %}

## Aufgabe 3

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

## Aufgabe 4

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

## Aufgabe 5

{% tabs %}
{% tab title="Frage" %}
Weshalb schreibt man in React `[...liste].sort(...)` statt nur `liste.sort(...)`?
{% endtab %}

{% tab title="Antwort" %}
`sort()` verändert das ursprüngliche Array. In React darf der State aber nicht direkt verändert werden. Mit `[...liste]` wird zuerst eine Kopie erstellt, die dann gefahrlos sortiert werden kann.
{% endtab %}
{% endtabs %}

## Aufgabe 6

{% tabs %}
{% tab title="Frage" %}
Die Datei `Summary.jsx` enthält `export default Summary;`. Die Datei `utils.js` enthält `export function formatChf(betrag) {...}`.\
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
