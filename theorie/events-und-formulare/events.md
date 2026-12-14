# Events behandeln

Im GitBook «JavaScript» hast du Ereignisse mit `addEventListener()` behandelt. In React schreibst du den **Event-Handler** direkt als Attribut ins JSX.

| JavaScript (DOM)                                    | React                                  |
| --------------------------------------------------- | -------------------------------------- |
| `btn.addEventListener("click", speichern);`         | `<button onClick={speichern}>`          |
| `input.addEventListener("input", pruefen);`         | `<input onChange={pruefen} />`          |
| `form.addEventListener("submit", absenden);`        | `<form onSubmit={absenden}>`            |

## Handler übergeben

Einem Event-Attribut übergibst du eine **Funktion** – entweder ihren Namen oder eine Arrow Function:

```jsx
function LikeButton() {
  function handleClick() {
    alert('Danke für dein Like!');
  }

  return <button onClick={handleClick}>👍</button>;
}
```

Willst du dem Handler einen Wert mitgeben, verwendest du eine Arrow Function:

```jsx
<button onClick={() => deleteItem(item.id)}>Löschen</button>
```

{% hint style="warning" %}
Häufiger Fehler: `onClick={deleteItem(item.id)}` ruft die Funktion **sofort** beim Anzeigen auf – und nicht erst beim Klick. Richtig ist `onClick={() => deleteItem(item.id)}`.
{% endhint %}

## Das Event-Objekt

Wie in JavaScript erhält der Handler ein **Event-Objekt**. Am häufigsten brauchst du:

* `event.target` – das Element, das den Event ausgelöst hat.
* `event.target.value` – der aktuelle Wert eines Eingabefelds.
* `event.preventDefault()` – verhindert das Standardverhalten des Browsers (z.B. das Neuladen der Seite beim Absenden eines Formulars).

```jsx
<input onChange={(event) => console.log(event.target.value)} />
```

## Namenskonvention

Event-Handler heissen üblicherweise `handle` + Ereignis, z.B. `handleClick`, `handleChange`, `handleSubmit`. Props, die einen Handler entgegennehmen, beginnen mit `on`, z.B. `onAdd`, `onDelete`.
