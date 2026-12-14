# Bedingungen in JSX

In `{ }` darf kein `if` stehen. Für Bedingungen gibt es drei Möglichkeiten.

## 1. Früher return mit if

Ausserhalb des JSX kannst du ein ganz normales `if` verwenden. Ist die Bedingung erfüllt, gibt die Komponente frühzeitig etwas anderes zurück:

```jsx
function ExpenseList({ expenses }) {
  if (expenses.length === 0) {
    return <p>Noch keine Einträge.</p>;
  }

  return (
    <ul>
      {expenses.map((e) => <li key={e.id}>{e.title}</li>)}
    </ul>
  );
}
```

**Geeignet, wenn:** die ganze Komponente je nach Situation völlig anders aussieht.

## 2. Der Operator && – «anzeigen oder nichts»

`bedingung && <Element />` zeigt das Element nur an, wenn die Bedingung `true` ist. Sonst wird nichts angezeigt.

```jsx
{fehler && <p className="fehler">{fehler}</p>}

{items.length > 10 && <p>Wow, das ist ein grosser Einkauf!</p>}
```

{% hint style="warning" %}
Achtung bei Zahlen: `{items.length && <p>...</p>}` zeigt bei einer leeren Liste eine **0** an! Vergleiche deshalb immer ausdrücklich: `items.length > 0 && ...`
{% endhint %}

## 3. Der ternäre Operator ? : – «entweder oder»

`bedingung ? A : B` zeigt `A`, wenn die Bedingung `true` ist, sonst `B`.

```jsx
<p>{balance >= 0 ? 'Im Plus 😀' : 'Im Minus 😬'}</p>
```

Damit lassen sich auch CSS-Klassen bedingt setzen:

```jsx
<span className={balance >= 0 ? 'positiv' : 'negativ'}>
  CHF {balance.toFixed(2)}
</span>
```

## Übersicht

| Situation                             | Schreibweise                        |
| ------------------------------------- | ----------------------------------- |
| Ganze Komponente anders               | `if (...) { return ... }`           |
| Element anzeigen oder nicht           | `{bedingung && <Element />}`         |
| Entweder das eine oder das andere     | `{bedingung ? <A /> : <B />}`        |
