# Abgeleitete Werte: Summen, Filter, Sortierung

Nicht alles, was eine App anzeigt, muss im State gespeichert werden. Vieles lässt sich bei jedem Rendern aus dem vorhandenen State **berechnen**. Solche Werte heissen **abgeleitete Werte**.

{% hint style="info" %}
**Faustregel:** Wenn sich ein Wert aus anderem State oder aus Props berechnen lässt, speichere ihn **nicht** in einem eigenen State. Berechne ihn einfach im Code der Komponente.
{% endhint %}

## Summen

```jsx
function ExpenseTotal({ expenses }) {
  const total = expenses.reduce((summe, e) => summe + e.amount, 0);

  return <p>Total: CHF {total.toFixed(2)}</p>;
}
```

Kommt eine neue Ausgabe dazu, wird die Komponente neu gerendert – und `total` wird automatisch neu berechnet. Es gibt keinen zweiten State, der «vergessen» werden könnte.

## Filtern

Für einen Filter speicherst du nur die **Auswahl** des Benutzers im State. Die gefilterte Liste wird daraus berechnet:

```jsx
const [kategorie, setKategorie] = useState('Alle');

const sichtbar = expenses.filter(
  (e) => kategorie === 'Alle' || e.category === kategorie
);
```

```jsx
<select value={kategorie} onChange={(e) => setKategorie(e.target.value)}>
  <option value="Alle">Alle</option>
  <option value="Essen">Essen</option>
  <option value="Freizeit">Freizeit</option>
</select>

<ul>
  {sichtbar.map((e) => <li key={e.id}>{e.title}</li>)}
</ul>
```

## Sortieren

Auch für die Sortierung speicherst du nur die gewählte **Reihenfolge**:

```jsx
const [reihenfolge, setReihenfolge] = useState('neueste');

const sortiert = [...expenses].sort((a, b) =>
  reihenfolge === 'neueste'
    ? b.date.localeCompare(a.date)
    : a.date.localeCompare(b.date)
);
```

{% hint style="warning" %}
Denk an die Kopie `[...expenses]`! `sort()` verändert sonst das Array im State direkt.
{% endhint %}

## Filtern und sortieren kombinieren

Weil `filter()` bereits ein **neues** Array liefert, kannst du danach direkt sortieren:

```jsx
const sichtbar = expenses
  .filter((e) => kategorie === 'Alle' || e.category === kategorie)
  .sort((a, b) => b.date.localeCompare(a.date));
```
