# Props verwenden

## Props übergeben

Props übergibst du wie Attribute in HTML. Texte stehen in Anführungszeichen, alle anderen Werte (Zahlen, Variablen, Objekte) in geschweiften Klammern.

```jsx
<Greeting name="Lea" lehrjahr={1} />
<Greeting name="Nico" lehrjahr={2} />
```

## Props empfangen

React sammelt alle Props in **einem Objekt** und übergibt es der Komponente als ersten Parameter:

```jsx
function Greeting(props) {
  return <h2>Hallo {props.name}, {props.lehrjahr}. Lehrjahr</h2>;
}
```

Meist holt man die Props direkt mit **Destructuring** heraus. Das ist kürzer und man sieht sofort, welche Props die Komponente erwartet:

```jsx
function Greeting({ name, lehrjahr }) {
  return <h2>Hallo {name}, {lehrjahr}. Lehrjahr</h2>;
}
```

## Datenfluss von oben nach unten

Props fliessen immer **von der Eltern- zur Kindkomponente**. Die Kindkomponente darf ihre Props nur lesen, aber **nicht verändern**.

```
App  ──name="Lea"──▶  Greeting
```

{% hint style="warning" %}
Props sind *read-only*. Eine Zuweisung wie `name = "Mia"` innerhalb von `Greeting` ist nicht erlaubt. Werte, die sich ändern sollen, gehören in den **State** (nächstes Kapitel).
{% endhint %}

## Standardwerte

Fehlt ein Prop, ist sein Wert `undefined`. Mit einem Standardwert beim Destructuring verhinderst du das:

```jsx
function Greeting({ name = "Unbekannt", lehrjahr = 1 }) {
  // ...
}
```

## Ein Objekt als Prop

Du kannst auch ganze Objekte übergeben:

```jsx
const kino = { title: "Kino", amount: 18 };

<ExpenseCard expense={kino} />
```

```jsx
function ExpenseCard({ expense }) {
  return <p>{expense.title}: {expense.amount} CHF</p>;
}
```

## Das Prop children

Alles, was zwischen dem öffnenden und schliessenden Tag einer Komponente steht, erhält die Komponente im speziellen Prop `children`. So lassen sich z.B. Rahmen- oder Layout-Komponenten bauen:

```jsx
function Box({ children }) {
  return <div className="box">{children}</div>;
}

// Verwendung
<Box>
  <h2>Titel</h2>
  <p>Beliebiger Inhalt</p>
</Box>
```
