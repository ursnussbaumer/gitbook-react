---
description: Seiteneffekte ausführen und Daten im localStorage speichern.
---

# useEffect

Eine Komponente soll eigentlich nur eines tun: aus Props und State das passende JSX berechnen. Manchmal muss sie aber auch etwas **ausserhalb** von React tun, z.B. Daten im *Web Storage* speichern, Daten von einem Server laden oder einen Timer starten. Solche Aktionen heissen **Seiteneffekte** (*side effects*). Dafür gibt es den Hook `useEffect`.

## Aufbau

```jsx
import { useEffect } from 'react';

useEffect(() => {
  // Code, der NACH dem Rendern ausgeführt wird
}, [abhaengigkeiten]);
```

Das zweite Argument, das **Abhängigkeits-Array**, bestimmt, **wann** der Effekt ausgeführt wird:

| Abhängigkeits-Array    | Der Effekt läuft …                                                |
| ---------------------- | ----------------------------------------------------------------- |
| `[]` (leer)            | nur einmal, nachdem die Komponente das erste Mal angezeigt wurde.  |
| `[count]`              | beim ersten Mal und immer dann, wenn sich `count` geändert hat.     |
| weggelassen            | nach **jedem** Rendern (selten sinnvoll).                          |

## Beispiel: Titel des Browser-Tabs

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    document.title = `${count} Klicks`;
  }, [count]);

  return <button onClick={() => setCount(count + 1)}>Klick</button>;
}
```

## Daten im localStorage speichern

Im GitBook «JavaScript» hast du im Kapitel *Web Storage* gelernt, wie man mit `localStorage` Daten im Browser speichert. In React kombinierst du das so:

1. **Laden:** Beim ersten Rendern liest du die Daten aus dem `localStorage` als Startwert für den State.
2. **Speichern:** Mit `useEffect` speicherst du die Daten jedes Mal, wenn sich der State ändert.

```jsx
const [transactions, setTransactions] = useState(() => {
  const gespeichert = localStorage.getItem('transactions');
  return gespeichert ? JSON.parse(gespeichert) : [];
});

useEffect(() => {
  localStorage.setItem('transactions', JSON.stringify(transactions));
}, [transactions]);
```

{% hint style="info" %}
Übergibt man `useState` eine **Funktion** statt eines Werts, ruft React sie nur beim allerersten Rendern auf. So wird der `localStorage` nicht bei jedem Rendern unnötig gelesen.
{% endhint %}

{% hint style="warning" %}
Im Entwicklungsmodus führt React jeden Effekt beim Start **zweimal** aus (wegen `<StrictMode>` in `main.jsx`). Das ist Absicht und hilft, Fehler zu finden. In der fertigen App (`npm run build`) passiert das nicht.
{% endhint %}

## Aufgabe: Expense Tracker speichern

✅ Öffne dein Projekt `expense-tracker` und importiere in `App.jsx` zusätzlich `useEffect`:

```jsx
import { useState, useEffect } from 'react'
```

✅ Ersetze den bisherigen `useState` für die Transaktionen durch die Variante, die aus dem `localStorage` liest (siehe oben). Als Rückfallwert kannst du deine bisherigen Startdaten verwenden.

✅ Ergänze den `useEffect`, der die Transaktionen bei jeder Änderung speichert.

✅ Teste: Füge eine Transaktion hinzu und lade die Seite neu. Ist sie noch da? Kontrolliere den Inhalt auch in den Entwicklertools des Browsers (Register *Speicher* bzw. *Application* → *Local Storage*).

{% tabs %}
{% tab title="⁉️Frage" %}
Was würde passieren, wenn du beim `useEffect` das Abhängigkeits-Array `[transactions]` durch ein leeres Array `[]` ersetzt?
{% endtab %}

{% tab title="Antwort" %}
Der Effekt würde nur einmal beim Start ausgeführt. Neue oder gelöschte Transaktionen würden nicht mehr gespeichert und wären nach einem Neuladen der Seite verloren.
{% endtab %}
{% endtabs %}
