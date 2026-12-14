# useState

## Warum reicht eine normale Variable nicht?

Versuchen wir, einen Zähler mit einer normalen Variable zu bauen:

```jsx
function Counter() {
  let count = 0;

  return (
    <button onClick={() => { count = count + 1; }}>
      Geklickt: {count} Mal
    </button>
  );
}
```

Der Button zeigt immer `0` an. Warum?

1. Eine Änderung an einer normalen Variable bekommt React **nicht mit** und zeigt die Komponente deshalb nicht neu an.
2. Selbst wenn React neu anzeigen würde: Die Funktion `Counter` läuft dann von vorne, und `count` wäre wieder `0`.

## Der Hook useState

Für Werte, die sich ändern und angezeigt werden sollen, gibt es den **Hook** `useState`:

```jsx
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(count + 1)}>
      Geklickt: {count} Mal
    </button>
  );
}
```

`useState(0)` gibt ein Array mit **zwei** Elementen zurück, die wir mit Destructuring auspacken:

| Teil       | Bedeutung                                                         |
| ---------- | ----------------------------------------------------------------- |
| `count`    | der aktuelle Wert des State                                        |
| `setCount` | die Funktion, mit der man den State ändert                         |
| `0`        | der Startwert, der beim allerersten Anzeigen verwendet wird        |

## Was passiert bei einem Klick?

1. `setCount(count + 1)` setzt den neuen Wert.
2. React merkt sich den neuen Wert und ruft die Funktion `Counter` **erneut auf** (man sagt: die Komponente wird *neu gerendert*).
3. Diesmal liefert `useState` den neuen Wert, z.B. `1`.
4. React vergleicht das neue JSX mit dem alten und ändert im DOM nur, was nötig ist.

{% hint style="info" %}
Funktionen, die mit `use` beginnen, heissen **Hooks**. Sie dürfen nur **zuoberst** in einer Komponente aufgerufen werden – nicht in `if`-Blöcken, Schleifen oder verschachtelten Funktionen.
{% endhint %}

## Mehrere State-Variablen

Eine Komponente darf beliebig viele State-Variablen haben:

```jsx
const [name, setName] = useState('');
const [lehrjahr, setLehrjahr] = useState(1);
const [istAktiv, setIstAktiv] = useState(true);
```

## Jede Komponente hat ihren eigenen State

Verwendest du `<Counter />` zweimal, zählt jeder Zähler unabhängig. Der State gehört immer der **einzelnen** Komponente.
