---
description: Elemente bedingt anzeigen, Einträge löschen und abhaken.
icon: cart-shopping
---

# Aufgabe Einkaufsliste Teil 3

Zum Abschluss der Einkaufsliste kommen drei Funktionen dazu: Bei einer leeren Liste erscheint ein Hinweis, Einträge können gelöscht werden, und gekaufte Produkte lassen sich abhaken.

<div align="left"><figure><img src="../../.gitbook/assets/einkaufsliste-3.png" alt="" width="400"><figcaption><p>Die fertige Einkaufsliste</p></figcaption></figure></div>

## Ausgangslage

Du arbeitest mit der Komponente `ShoppingList` aus der [Aufgabe Einkaufsliste Teil 2](../events-und-formulare/aufgabe-einkaufsliste-teil-2.md).

## Schritt 1: Hinweis bei leerer Liste

✅ Ersetze die Liste `<ul>...</ul>` durch eine Bedingung mit dem ternären Operator: Ist die Liste leer, erscheint ein Hinweis, sonst die Liste.

```jsx
{items.length === 0 ? (
  <p className="empty">Noch keine Einträge.</p>
) : (
  <ul>
    {items.map((item) => (
      <li key={item.id}>
        {item.name} – CHF {item.price.toFixed(2)}
      </li>
    ))}
  </ul>
)}
```

✅ Ändere zum Testen den Startwert auf `useState([])`. Erscheint der Hinweis? Setze den Startwert danach wieder zurück.

## Schritt 2: Einträge löschen

✅ Schreibe in der Komponente eine Funktion, die einen Eintrag anhand seiner `id` entfernt:

```jsx
function deleteItem(id) {
  setItems(items.filter((item) => item.id !== id))
}
```

✅ Ergänze jedes `li` mit einem Löschen-Button:

```jsx
<button onClick={() => deleteItem(item.id)}>✕</button>
```

Lösche alle Einträge. Nach dem letzten erscheint automatisch der Hinweis «Noch keine Einträge.»

## Schritt 3: Einträge abhaken

✅ Ergänze die Startdaten mit einer Eigenschaft `done`, z.B. `{ id: 1, name: 'Brot', price: 3.5, done: false }`. Setze `done: false` auch in `handleSubmit()` beim neuen Eintrag.

✅ Schreibe eine Funktion, die `done` eines Eintrags umschaltet:

```jsx
function toggleItem(id) {
  setItems(
    items.map((item) => (item.id === id ? { ...item, done: !item.done } : item))
  )
}
```

✅ Füge in jedem `li` vor dem Namen eine Checkbox ein und streiche erledigte Einträge mit einer bedingten CSS-Klasse durch:

```jsx
<li key={item.id} className={item.done ? 'done' : ''}>
  <input type="checkbox" checked={item.done} onChange={() => toggleItem(item.id)} />
  {item.name} – CHF {item.price.toFixed(2)}
  <button onClick={() => deleteItem(item.id)}>✕</button>
</li>
```

✅ Ergänze in `App.css`:

```css
.done {
  text-decoration: line-through;
  color: #999;
}

.empty {
  color: #777;
  font-style: italic;
}
```

## Schritt 4: Erfolgsmeldung

✅ Zeige mit dem Operator `&&` eine Meldung an, sobald alle Produkte abgehakt sind (und die Liste nicht leer ist):

```jsx
{items.length > 0 && items.every((item) => item.done) && (
  <p>🎉 Alles eingekauft!</p>
)}
```

* Beantworte zum Abschluss die folgenden Fragen.

{% tabs %}
{% tab title="⁉️Frage 1" %}
Weshalb braucht es in Schritt 4 die Bedingung `items.length > 0`? Was würde ohne sie bei einer leeren Liste passieren?
{% endtab %}

{% tab title="Antwort" %}
`every()` gibt bei einem **leeren** Array immer `true` zurück (es gibt kein Element, das die Bedingung verletzt). Ohne die zusätzliche Bedingung würde bei leerer Liste «Alles eingekauft!» erscheinen.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="⁉️Frage 2" %}
Beim Löschen verwenden wir `filter()`, beim Abhaken `map()`. Weshalb?
{% endtab %}

{% tab title="Antwort" %}
`filter()` liefert ein neues Array **ohne** bestimmte Elemente – ideal zum Entfernen. `map()` liefert ein neues Array mit **gleich vielen** Elementen, in dem einzelne ersetzt werden können – ideal zum Ändern.
{% endtab %}
{% endtabs %}

## Zusatzaufgabe

Zeige das Total nur für die Produkte an, die **noch nicht** abgehakt sind («Noch zu bezahlen: CHF ...»).
