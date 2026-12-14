# Listen rendern

In JSX gibt es keine `for`-Schleife. Listen zeigst du stattdessen mit der Array-Methode **`map()`** an: Sie wandelt jedes Element des Arrays in ein JSX-Element um.

```jsx
const fruechte = ['Apfel', 'Birne', 'Banane'];

function FruitList() {
  return (
    <ul>
      {fruechte.map((frucht) => (
        <li key={frucht}>{frucht}</li>
      ))}
    </ul>
  );
}
```

Ergebnis im Browser:

* Apfel
* Birne
* Banane

## Das Attribut key

Jedes Element einer Liste braucht ein Attribut **`key`**. Damit kann React die Elemente auseinanderhalten, wenn sich die Liste ändert (Element hinzugefügt, gelöscht oder umsortiert).

{% hint style="warning" %}
Der `key` muss innerhalb der Liste **eindeutig** sein und darf sich nicht ändern. Am besten eignet sich eine **id** aus den Daten. Fehlt der `key`, erscheint in der Browser-Konsole eine Warnung.
{% endhint %}

## Listen von Objekten

Meistens sind die Daten Objekte mit einer eindeutigen `id`:

```jsx
const expenses = [
  { id: 1, title: 'Kino', amount: 18 },
  { id: 2, title: 'Pizza', amount: 22.5 },
  { id: 3, title: 'Handy-Abo', amount: 29.9 },
];

function ExpenseList() {
  return (
    <ul>
      {expenses.map((e) => (
        <li key={e.id}>
          {e.title}: CHF {e.amount.toFixed(2)}
        </li>
      ))}
    </ul>
  );
}
```

## Listen mit Komponenten

Statt `li` kannst du auch eigene Komponenten erzeugen. Der `key` gehört dann auf die Komponente:

```jsx
{expenses.map((e) => (
  <ExpenseCard key={e.id} title={e.title} amount={e.amount} date={e.date} />
))}
```

{% hint style="info" %}
Woher kommt eine eindeutige id für neue Einträge? Für Übungen genügt oft `Date.now()` (die aktuelle Zeit in Millisekunden). Moderne Browser bieten auch `crypto.randomUUID()`.
{% endhint %}
