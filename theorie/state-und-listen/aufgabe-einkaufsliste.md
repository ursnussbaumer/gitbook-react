---
description: Eine Einkaufsliste mit useState verwalten und mit map() rendern.
icon: cart-shopping
---

# Aufgabe Einkaufsliste

Erinnerst du dich an die _Aufgabe Einkaufsliste_ aus dem GitBook «JavaScript»? Dort hast du jedes `li` mit `createElement()` und `appendChild()` selbst in den DOM eingefügt. Jetzt baust du die Liste mit React – und wirst sehen, wie viel einfacher das geht.

In diesem ersten Teil fügt ein Klick auf einen Button ein zufälliges Produkt hinzu. In den nächsten Kapiteln baust du die Liste weiter aus.

<div align="left"><figure><img src="../../.gitbook/assets/einkaufsliste-1.png" alt="" width="400"><figcaption><p>Die Einkaufsliste nach ein paar Klicks</p></figcaption></figure></div>

## Ausgangslage

Du arbeitest weiter im Projekt `react-uebungen`. Starte den Dev-Server mit `npm run dev`.

## Schritt 1: Komponente anlegen

✅ Erstelle die Datei `src/components/ShoppingList.jsx` mit einer ersten, statischen Liste.

{% code title="src/components/ShoppingList.jsx" lineNumbers="true" %}
```jsx
import { useState } from 'react'

function ShoppingList() {
  const [items, setItems] = useState([
    { id: 1, name: 'Brot' },
    { id: 2, name: 'Milch' },
  ])

  return (
    <section>
      <h2>Einkaufsliste</h2>
      <ul>
        {items.map((item) => (
          <li key={item.id}>{item.name}</li>
        ))}
      </ul>
    </section>
  )
}

export default ShoppingList
```
{% endcode %}

✅ Binde die Komponente in `App.jsx` ein (Import nicht vergessen) und prüfe, ob «Brot» und «Milch» angezeigt werden.

## Schritt 2: Produkt hinzufügen

✅ Ergänze die Komponente oberhalb von `useState` mit einer Liste möglicher Produkte und unterhalb von `useState` mit einer Funktion `addRandomItem()`.

```jsx
const PRODUKTE = ['Äpfel', 'Käse', 'Eier', 'Butter', 'Reis', 'Tomaten']
```

```jsx
function addRandomItem() {
  const zufall = Math.floor(Math.random() * PRODUKTE.length)
  const neuesItem = { id: Date.now(), name: PRODUKTE[zufall] }
  setItems([...items, neuesItem])
}
```

✅ Füge unter der Liste einen Button ein, der beim Klicken die Funktion aufruft:

```jsx
<button onClick={addRandomItem}>Zufälliges Produkt hinzufügen</button>
```

Klicke mehrmals auf den Button. Die Liste wächst bei jedem Klick – ohne dass du ein einziges Mal den DOM angefasst hast.

{% hint style="info" %}
Beachte: Bei `onClick={addRandomItem}` steht **keine** Klammer hinter dem Funktionsnamen. Du übergibst die Funktion, damit React sie beim Klick aufruft. Mit `addRandomItem()` würde sie sofort beim Anzeigen ausgeführt.
{% endhint %}

## Schritt 3: Anzahl anzeigen

✅ Zeige unter der Überschrift an, wie viele Produkte auf der Liste stehen:

```jsx
<p>{items.length} Produkte</p>
```

* Beantworte zum Abschluss die folgenden Fragen.

{% tabs %}
{% tab title="⁉️Frage 1" %}
Ersetze in `addRandomItem()` die Zeile `setItems([...items, neuesItem])` versuchsweise durch `items.push(neuesItem)`. Was passiert beim Klicken und weshalb?
{% endtab %}

{% tab title="Antwort" %}
Die Anzeige ändert sich nicht. `push()` verändert das bestehende Array direkt, und ohne Aufruf von `setItems()` weiss React nicht, dass sich etwas geändert hat. Deshalb wird die Komponente nicht neu gerendert.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="⁉️Frage 2" %}
Weshalb verwenden wir für `key` die `id` und nicht den Namen des Produkts?
{% endtab %}

{% tab title="Antwort" %}
Das gleiche Produkt kann mehrmals auf der Liste stehen (z.B. zweimal «Käse»). Ein `key` muss aber eindeutig sein. Die `id` (hier `Date.now()`) ist für jeden Eintrag anders.
{% endtab %}
{% endtabs %}

## Zusatzaufgabe

Füge einen zweiten Button «Liste leeren» hinzu, der alle Einträge entfernt.
