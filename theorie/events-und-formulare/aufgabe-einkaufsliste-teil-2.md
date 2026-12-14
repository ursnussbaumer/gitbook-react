---
description: Formulareingaben mit onChange und onSubmit verarbeiten.
icon: cart-shopping
---

# Aufgabe Einkaufsliste Teil 2

Die Einkaufsliste aus dem letzten Kapitel fügt bisher nur zufällige Produkte hinzu. Jetzt soll der Benutzer selbst ein Produkt **und** dessen Preis eingeben können. Unter der Liste wird das Total angezeigt, das sich automatisch aktualisiert.

<div align="left"><figure><img src="../../.gitbook/assets/einkaufsliste-2.png" alt="" width="400"><figcaption><p>Einkaufsliste mit Formular und Total</p></figcaption></figure></div>

## Ausgangslage

Du arbeitest mit der Komponente `ShoppingList` aus der [Aufgabe Einkaufsliste](../state-und-listen/aufgabe-einkaufsliste.md).

## Schritt 1: Preise ergänzen

✅ Ergänze die Startdaten im State mit einem Preis:

```jsx
const [items, setItems] = useState([
  { id: 1, name: 'Brot', price: 3.5 },
  { id: 2, name: 'Milch', price: 1.8 },
])
```

✅ Zeige den Preis in der Liste an:

```jsx
<li key={item.id}>
  {item.name} – CHF {item.price.toFixed(2)}
</li>
```

✅ Entferne den Button «Zufälliges Produkt hinzufügen», die Funktion `addRandomItem()` und das Array `PRODUKTE`.

## Schritt 2: State für die Eingabefelder

✅ Lege unter dem State `items` zwei weitere State-Variablen für die Eingabefelder an:

```jsx
const [name, setName] = useState('')
const [price, setPrice] = useState('')
```

## Schritt 3: Formular einbauen

✅ Füge oberhalb der Liste ein Formular mit zwei kontrollierten Eingabefeldern ein:

```jsx
<form onSubmit={handleSubmit}>
  <input
    placeholder="Produkt"
    value={name}
    onChange={(e) => setName(e.target.value)}
  />
  <input
    type="number"
    step="0.05"
    placeholder="Preis"
    value={price}
    onChange={(e) => setPrice(e.target.value)}
  />
  <button type="submit">Hinzufügen</button>
</form>
```

## Schritt 4: Formular verarbeiten

✅ Schreibe die Funktion `handleSubmit()`. Sie verhindert das Neuladen der Seite, prüft die Eingaben, fügt das Produkt hinzu und leert die Felder.

{% code lineNumbers="true" %}
```jsx
function handleSubmit(event) {
  event.preventDefault()

  if (name.trim() === '' || Number(price) <= 0) {
    alert('Bitte Produkt und einen Preis grösser als 0 eingeben.')
    return
  }

  const newItem = { id: Date.now(), name: name.trim(), price: Number(price) }
  setItems([...items, newItem])

  setName('')
  setPrice('')
}
```
{% endcode %}

Probiere es aus: Gib ein Produkt ein und drücke {Enter}. Das funktioniert, weil das Formular dank `onSubmit` auch mit der {Enter}-Taste abgeschickt wird.

## Schritt 5: Total berechnen

✅ Berechne das Total als **abgeleiteten Wert** direkt unter den `useState`-Zeilen:

```jsx
const total = items.reduce((summe, item) => summe + item.price, 0)
```

✅ Zeige das Total unter der Liste an:

```jsx
<p><strong>Total: CHF {total.toFixed(2)}</strong></p>
```

Füge ein neues Produkt hinzu: Das Total aktualisiert sich automatisch.

* Beantworte zum Abschluss die folgenden Fragen.

{% tabs %}
{% tab title="⁉️Frage 1" %}
Weshalb steht auf Zeile 9 `Number(price)` und nicht einfach `price`?
{% endtab %}

{% tab title="Antwort" %}
Der Wert eines Eingabefelds ist immer ein **String**, auch bei `type="number"`. Ohne Umwandlung würde `reduce()` die Preise als Text aneinanderhängen (z.B. `"03.51.8"`) statt sie zu addieren, und `toFixed()` würde einen Fehler auslösen.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="⁉️Frage 2" %}
Weshalb speichern wir `total` nicht in einem eigenen State mit `useState`?
{% endtab %}

{% tab title="Antwort" %}
`total` lässt sich jederzeit aus `items` berechnen. Ein eigener State müsste bei jeder Änderung von Hand mitgeführt werden – vergisst man das einmal, stimmt die Anzeige nicht mehr. Ein abgeleiteter Wert ist dagegen immer korrekt.
{% endtab %}
{% endtabs %}

## Zusatzaufgabe

Lagere das Formular in eine eigene Komponente `AddItemForm` aus. Sie erhält von `ShoppingList` eine Funktion `onAdd` als Prop (siehe [State nach oben heben](state-nach-oben-heben.md)).
