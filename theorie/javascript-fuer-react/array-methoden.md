# Array-Methoden map, filter, sort, reduce

In React verarbeitest du Listen fast nie mit `for`-Schleifen, sondern mit Array-Methoden:&#x20;

* `map()`
* `filter()`
* `sort()`
* `reduce()`

Alle vier Methoden erhalten eine Funktion (meist eine Arrow Function) als Parameter.

## map(): Elemente umwandeln

`map()` erstellt ein **neues Array** gleicher Länge, in dem jedes Element durch die übergebene Arrow Function umgewandelt wurde.

```javascript
const preise = [10, 20, 30];
const doppelt = preise.map((p) => p * 2);
console.log(doppelt); // [20, 40, 60]
```

<details>

<summary>So sähe das gleiche Ergebnis mit einer klassischen Zählschleife programmiert aus:</summary>

<pre class="language-javascript"><code class="lang-javascript"><strong>const doppelt = [];
</strong>for (let i = 0; i &#x3C; preise.length; i++) {
    doppelt.push(preise[i] * 2);
}
console.log(doppelt);   // [20, 40, 60]
</code></pre>

</details>

## filter(): Elemente auswählen

`filter()` erstellt ein **neues Array** mit allen Elementen, für welche die Funktion `true` zurückgibt.

```javascript
const ausgaben = [
  { title: "Kino", amount: 18, category: "Freizeit" },
  { title: "Pizza", amount: 22, category: "Essen" },
  { title: "Bowling", amount: 15, category: "Freizeit" },
];

const freizeit = ausgaben.filter((a) => a.category === "Freizeit");
console.log(freizeit); // Kino und Bowling
```

<details>

<summary>So sähe das gleiche Ergebnis mit einer klassischen Zählschleife programmiert aus:</summary>

```javascript
const freizeit = [];
for (let i = 0; i < ausgaben.length; i++) {
  if (ausgaben[i].category === "Freizeit") {
    freizeit.push(ausgaben[i]);
  }
}
console.log(freizeit);
```

</details>

## sort(): Elemente sortieren

`sort()` sortiert ein Array mit Hilfe einer Vergleichsfunktion. Gibt sie eine negative Zahl zurück, kommt `a` vor `b`.

```javascript
const zahlen = [10, 8, 1, 3];
zahlen.sort((a, b) => a - b); // [1, 3, 8, 10]
```

**Erklärung:** Die `sort()`-Methode übergibt jeweils zwei Elemente des Arrays als Parameter an die Vergleichsfunktion, wobei das Vorzeichen des Ergebnisses der Subtraktion über deren Reihenfolge entscheidet, bis der interne Sortieralgorithmus die Sortierung abgeschlossen hat.  Die Callback-Funktion verschiebt also selbst keine Elemente. Sie liefert lediglich einen Rückgabewert, anhand dessen `sort()` die Reihenfolge bestimmt.

<table><thead><tr><th width="195.39996337890625">Resultat der Subtraktion</th><th>Bedeutung</th></tr></thead><tbody><tr><td>Negativ (&#x3C; 0)</td><td>a kommt vor b</td></tr><tr><td>Null (= 0)</td><td>Reihenfolge bleibt erhalten</td></tr><tr><td>Positiv (> 0)</td><td>b kommt vor a</td></tr></tbody></table>

Ein vereinfachter Ablauf als Animation:&#x20;

<div align="left"><figure><img src="../../.gitbook/assets/sort-beispiel.gif" alt="" width="300"><figcaption></figcaption></figure></div>

{% hint style="warning" %}
**Beachte**: `sort()` **verändert das** **ursprüngliche** **Array!** In React sortiert man darum eine Kopie: `const sortiert = [...zahlen].sort((a, b) => a - b);`
{% endhint %}

### localeCompare(): Texte vergleichen&#x20;

Texte vergleicht man am einfachsten mit `localeCompare()`. Das funktioniert auch für Datumswerte im Format `"JJJJ-MM-TT"`:

```javascript
const daten = ["2026-12-10", "2026-12-01", "2026-12-05"];
daten.sort((a, b) => a.localeCompare(b)); // älteste zuerst
```

## reduce(): zu einem Wert zusammenfassen

`reduce()` fasst alle Elemente zu **einem einzigen Wert** zusammen, z.B. einer Summe. Der zweite Parameter (`0`) ist der Startwert.

<pre class="language-javascript"><code class="lang-javascript">const ausgaben = [
  { title: "Kino", amount: 18, category: "Freizeit" },
  { title: "Pizza", amount: 22, category: "Essen" },
  { title: "Bowling", amount: 15, category: "Freizeit" },
];
const total = ausgaben.reduce((summe, a) => summe + a.amount, 0);
<strong>console.log(total); // 0 + 18 + 22 + 15 = 55
</strong></code></pre>

## Methoden verketten

Weil `filter()` und `map()` neue Arrays liefern, kann man sie direkt hintereinander aufrufen:

```javascript
const totalFreizeit = ausgaben
  .filter((a) => a.category === "Freizeit")
  .reduce((summe, a) => summe + a.amount, 0);
// 33
```
