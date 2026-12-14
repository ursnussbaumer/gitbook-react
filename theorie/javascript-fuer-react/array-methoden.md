# Array-Methoden map, filter, sort, reduce

In React verarbeitest du Listen fast nie mit `for`-Schleifen, sondern mit Array-Methoden. Alle vier Methoden erhalten eine Funktion (meist eine Arrow Function) als Parameter.

## map: jedes Element umwandeln

`map()` erstellt ein **neues Array** gleicher Länge, in dem jedes Element umgewandelt wurde.

```javascript
const preise = [10, 20, 30];
const doppelt = preise.map((p) => p * 2);
// [20, 40, 60]
```

## filter: Elemente auswählen

`filter()` erstellt ein **neues Array** mit allen Elementen, für welche die Funktion `true` zurückgibt.

```javascript
const ausgaben = [
  { title: "Kino", amount: 18, category: "Freizeit" },
  { title: "Pizza", amount: 22, category: "Essen" },
  { title: "Bowling", amount: 15, category: "Freizeit" },
];

const freizeit = ausgaben.filter((a) => a.category === "Freizeit");
// Kino und Bowling
```

## sort: Elemente sortieren

`sort()` sortiert ein Array mit Hilfe einer Vergleichsfunktion (siehe «Teste dich» im GitBook JavaScript). Gibt sie eine negative Zahl zurück, kommt `a` vor `b`.

```javascript
const zahlen = [10, 8, 1, 3];
zahlen.sort((a, b) => a - b); // [1, 3, 8, 10]
```

Texte vergleicht man am einfachsten mit `localeCompare()`. Das funktioniert auch für Datumswerte im Format `"JJJJ-MM-TT"`:

```javascript
const daten = ["2026-12-10", "2026-12-01", "2026-12-05"];
daten.sort((a, b) => a.localeCompare(b)); // älteste zuerst
```

{% hint style="warning" %}
`sort()` verändert das **ursprüngliche** Array! In React sortiert man deshalb eine Kopie: `[...liste].sort(...)`.
{% endhint %}

## reduce: zu einem Wert zusammenfassen

`reduce()` fasst alle Elemente zu **einem einzigen Wert** zusammen, z.B. einer Summe. Der zweite Parameter (`0`) ist der Startwert.

```javascript
const total = ausgaben.reduce((summe, a) => summe + a.amount, 0);
// 0 + 18 + 22 + 15 = 55
```

## Methoden verketten

Weil `filter()` und `map()` neue Arrays liefern, kann man sie direkt hintereinander aufrufen:

```javascript
const totalFreizeit = ausgaben
  .filter((a) => a.category === "Freizeit")
  .reduce((summe, a) => summe + a.amount, 0);
// 33
```
