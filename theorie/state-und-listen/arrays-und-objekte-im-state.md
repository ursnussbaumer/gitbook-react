# Arrays und Objekte im State

Ein Array oder Objekt im State darfst du **nie direkt verändern**. Stattdessen erstellst du eine **neue Kopie** mit den Änderungen und übergibst sie der Setter-Funktion.

{% hint style="warning" %}
Verändert man ein Array direkt (z.B. mit `push()`), bemerkt React die Änderung nicht, weil es immer noch **dasselbe** Array ist. Die Anzeige wird dann nicht aktualisiert.
{% endhint %}

## Element hinzufügen

```jsx
const [items, setItems] = useState(['Brot', 'Milch']);

// ❌ falsch
items.push('Käse');

// ✅ richtig: neues Array mit Spread
setItems([...items, 'Käse']);
```

## Element entfernen

Zum Entfernen eignet sich `filter()`: Es liefert ein neues Array ohne das gewünschte Element.

```jsx
// alle ausser dem Element mit der id 2
setExpenses(expenses.filter((e) => e.id !== 2));
```

## Element ändern

Zum Ändern eignet sich `map()`: Es liefert ein neues Array, in dem nur das gewünschte Element ersetzt wird.

```jsx
setExpenses(
  expenses.map((e) => (e.id === 2 ? { ...e, amount: 25 } : e))
);
```

## Objekte im State

Auch bei Objekten erstellst du mit Spread eine Kopie und überschreibst nur die geänderte Eigenschaft:

```jsx
const [person, setPerson] = useState({ name: 'Lea', lehrjahr: 1 });

setPerson({ ...person, lehrjahr: 2 });
```

## Übersicht

| Was?          | Methode                     | Beispiel                                   |
| ------------- | --------------------------- | ------------------------------------------ |
| hinzufügen    | Spread `[...]`              | `setItems([...items, neu])`                |
| entfernen     | `filter()`                  | `setItems(items.filter((i) => i.id !== id))` |
| ändern        | `map()` und Spread `{...}`  | `setItems(items.map((i) => i.id === id ? {...i, x: 1} : i))` |
