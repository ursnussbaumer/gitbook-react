---
description: Wiederverwendbare Logik in eigene Hooks auslagern.
---

# Eigene Hooks

Merkst du, dass du dieselbe Kombination aus `useState` und `useEffect` in mehreren Komponenten brauchst? Dann kannst du sie in einen **eigenen Hook** auslagern.

Ein eigener Hook ist eine ganz normale Funktion, deren Name mit **`use`** beginnt und die selbst andere Hooks verwendet.

## Beispiel: useLocalStorage

Im Kapitel [useEffect](useeffect.md) hast du den State mit dem `localStorage` verbunden. Diese Logik lässt sich als Hook verpacken, der sich genau wie `useState` verwenden lässt:

{% code title="src/hooks/useLocalStorage.js" lineNumbers="true" %}
```javascript
import { useState, useEffect } from 'react'

function useLocalStorage(key, startwert) {
  const [value, setValue] = useState(() => {
    const gespeichert = localStorage.getItem(key)
    return gespeichert ? JSON.parse(gespeichert) : startwert
  })

  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value))
  }, [key, value])

  return [value, setValue]
}

export default useLocalStorage
```
{% endcode %}

## Verwendung

Statt `useState` verwendest du nun `useLocalStorage` und gibst zusätzlich einen Schlüssel an:

```jsx
import useLocalStorage from './hooks/useLocalStorage.js'

function App() {
  const [transactions, setTransactions] = useLocalStorage('transactions', [])
  const [sortOrder, setSortOrder] = useLocalStorage('sortOrder', 'newest')
  // ...
}
```

Jetzt merkt sich die App auch die gewählte Sortierung – mit einer einzigen Zeile.

{% hint style="info" %}
Jede Komponente, die einen eigenen Hook verwendet, bekommt ihren **eigenen** State. Hooks teilen Logik, nicht Daten.
{% endhint %}

## Aufgabe

✅ Erstelle den Hook `useLocalStorage` in deinem Expense Tracker und ersetze damit den `useState` und den `useEffect` aus der vorherigen Aufgabe.

✅ Speichere zusätzlich den gewählten Kategorie-Filter mit `useLocalStorage`.

{% tabs %}
{% tab title="⁉️Frage" %}
Weshalb gibt `useLocalStorage` ein Array `[value, setValue]` zurück und kein Objekt?
{% endtab %}

{% tab title="Antwort" %}
So funktioniert der Hook genau wie `useState`: Beim Aufruf kann man die beiden Elemente mit Array-Destructuring beliebig benennen, z.B. `[transactions, setTransactions]` oder `[sortOrder, setSortOrder]`.
{% endtab %}
{% endtabs %}
