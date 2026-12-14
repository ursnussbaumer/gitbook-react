# Formulare

## Kontrollierte Eingabefelder

In React speichert man den Inhalt eines Eingabefelds im **State**. Das Feld zeigt immer den State-Wert an (`value`) und meldet jede Änderung zurück (`onChange`). So ein Feld heisst **kontrolliertes Eingabefeld** (*controlled input*).

```jsx
function NameInput() {
  const [name, setName] = useState('');

  return (
    <>
      <input value={name} onChange={(e) => setName(e.target.value)} />
      <p>Hallo {name}</p>
    </>
  );
}
```

Bei jedem Tastendruck passiert Folgendes:

1. `onChange` wird ausgelöst.
2. `setName()` speichert den neuen Text im State.
3. Die Komponente wird neu gerendert und zeigt den neuen Text im Feld **und** im Absatz.

## Verschiedene Feldtypen

Das Prinzip ist bei allen Feldtypen gleich:

```jsx
const [betrag, setBetrag] = useState('');
const [kategorie, setKategorie] = useState('Essen');
const [datum, setDatum] = useState('');

<input type="number" value={betrag} onChange={(e) => setBetrag(e.target.value)} />

<select value={kategorie} onChange={(e) => setKategorie(e.target.value)}>
  <option value="Essen">Essen</option>
  <option value="Freizeit">Freizeit</option>
</select>

<input type="date" value={datum} onChange={(e) => setDatum(e.target.value)} />
```

{% hint style="warning" %}
`e.target.value` ist **immer ein String** – auch bei `type="number"`. Zum Rechnen musst du den Wert umwandeln, z.B. mit `Number(betrag)`.
{% endhint %}

{% hint style="info" %}
Ein `<input type="date">` liefert das Datum im Format `"JJJJ-MM-TT"`, z.B. `"2026-12-14"`. Dieses Format lässt sich sehr einfach sortieren.
{% endhint %}

## Formular absenden

Packe die Felder in ein `<form>` und reagiere mit `onSubmit`. Das hat einen Vorteil: Das Formular wird auch mit der {Enter}-Taste abgeschickt.

```jsx
function AddForm() {
  const [text, setText] = useState('');

  function handleSubmit(event) {
    event.preventDefault();          // Seite nicht neu laden!
    if (text.trim() === '') return;  // leere Eingabe ignorieren
    console.log('Neuer Eintrag:', text);
    setText('');                     // Feld leeren
  }

  return (
    <form onSubmit={handleSubmit}>
      <input value={text} onChange={(e) => setText(e.target.value)} />
      <button type="submit">Hinzufügen</button>
    </form>
  );
}
```

{% hint style="warning" %}
Ohne `event.preventDefault()` lädt der Browser beim Absenden die ganze Seite neu – und der gesamte State geht verloren.
{% endhint %}
