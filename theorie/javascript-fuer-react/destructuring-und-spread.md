# Destructuring und Spread

## Destructuring: Werte "auspacken"

Mit Destructuring holst du Werte aus einem Objekt oder Array direkt in Variablen.

### Objekte

```javascript
const expense = { title: "Kino", amount: 18, date: "2026-12-10" };

// ohne Destructuring:
// const title = expense.title;
// const amount = expense.amount;

// mit Destructuring – eine Zeile genügt:
const { title, amount } = expense;
console.log(title);  // "Kino"
```

### Arrays

Hinweis: Bei Arrays entscheidet die Position, nicht der Name.

```javascript
const farben = ["rot", "grün"];
const [erste, zweite] = farben;
console.log(zweite); // "grün"
```

{% hint style="info" %}
Array-Destructuring wirst du in React bei **jedem** `useState` sehen:\
`const [count, setCount] = useState(0);`
{% endhint %}

## Spread: Werte "ausbreiten"

Die drei Punkte `...` kopieren alle Elemente eines Arrays oder alle Eigenschaften eines Objekts in ein **neues** Array bzw. Objekt.

```javascript
const liste = ["Brot", "Milch"];
const neueListe = [...liste, "Käse"];
// ["Brot", "Milch", "Käse"] – liste selbst bleibt unverändert!

const expense = { title: "Kino", amount: 18 };
const korrigiert = { ...expense, amount: 20 };
// { title: "Kino", amount: 20 }
```

{% hint style="warning" %}
In React darf man Arrays und Objekte im State **nicht direkt verändern** (z.B. mit `push()`). Stattdessen erstellt man mit Spread eine neue Kopie. Mehr dazu im Kapitel [_State und Listen_](../state-und-listen/).
{% endhint %}
