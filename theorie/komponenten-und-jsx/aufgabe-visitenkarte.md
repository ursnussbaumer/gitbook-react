---
description: Eine eigene Komponente mit JSX schreiben und in App.jsx einbinden.
icon: address-card
---

# Aufgabe Visitenkarte

In dieser Aufgabe baust du eine Komponente `BusinessCard`, die eine digitale Visitenkarte von dir anzeigt, und bindest sie in `App.jsx` ein.

<div align="left"><figure><img src="../../.gitbook/assets/visitenkarte.png" alt="" width="400"><figcaption><p>So könnte deine Visitenkarte aussehen</p></figcaption></figure></div>

## Ausgangslage

Du arbeitest im Projekt `react-uebungen` aus der [Aufgabe Hallo React](../projekt-aufsetzen/aufgabe-hallo-react.md). Starte den Dev-Server mit `npm run dev`.

## Schritt 1: Ordner und Datei anlegen

✅ Erstelle im Ordner `src` einen neuen Ordner `components` und darin die Datei `BusinessCard.jsx`.

## Schritt 2: Komponente schreiben

✅ Schreibe die Komponente. Ersetze die Platzhalter durch deine eigenen Angaben.

{% code title="src/components/BusinessCard.jsx" lineNumbers="true" %}
```jsx
import './BusinessCard.css'

function BusinessCard() {
  const name = 'Lea Muster'
  const beruf = 'Applikationsentwicklerin EFZ in Ausbildung'
  const lehrjahr = 1

  return (
    <div className="business-card">
      <h2>{name}</h2>
      <p>{beruf}</p>
      <p>{lehrjahr}. Lehrjahr</p>
    </div>
  )
}

export default BusinessCard
```
{% endcode %}

## Schritt 3: Styling ergänzen

✅ Erstelle daneben die Datei `BusinessCard.css`:

{% code title="src/components/BusinessCard.css" %}
```css
.business-card {
  max-width: 320px;
  padding: 1rem 1.5rem;
  border-radius: 12px;
  border-left: 6px solid #0aa5c9;
  background: #f4fbfd;
  text-align: left;
}

.business-card h2 {
  margin: 0 0 0.5rem;
}
```
{% endcode %}

## Schritt 4: In App.jsx einbinden

✅ Importiere die Komponente in `App.jsx` und setze sie unter die Überschrift.

{% code title="src/App.jsx" lineNumbers="true" %}
```jsx
import BusinessCard from './components/BusinessCard.jsx'
import './App.css'

function App() {
  return (
    <main>
      <h1>Hallo React!</h1>
      <BusinessCard />
    </main>
  )
}

export default App
```
{% endcode %}

Im Browser erscheint jetzt deine Visitenkarte.

## Schritt 5: Ausdrücke verwenden

✅ Ergänze die Visitenkarte mit einer Zeile, die dein Lehrabschluss-Jahr berechnet. Füge in der Komponente die Variable `startJahr` hinzu und zeige mit `{ }` an, wann deine Lehre endet:

```jsx
const startJahr = 2026
// ...
<p>Lehrabschluss: {startJahr + 4}</p>
```

* Beantworte zum Abschluss die folgenden Fragen.

{% tabs %}
{% tab title="⁉️Frage 1" %}
Was passiert, wenn du die Komponente `businessCard` (mit kleinem «b») nennst und in `App.jsx` als `<businessCard />` verwendest?
{% endtab %}

{% tab title="Antwort" %}
React hält `<businessCard />` für ein (unbekanntes) HTML-Element und zeigt die Komponente nicht an. Komponentennamen müssen deshalb immer mit einem **Grossbuchstaben** beginnen.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="⁉️Frage 2" %}
Weshalb steht in der Komponente `className="business-card"` und nicht `class="business-card"`?
{% endtab %}

{% tab title="Antwort" %}
JSX ist JavaScript und `class` ist in JavaScript ein reserviertes Wort (für Klassen). Deshalb heisst das Attribut in JSX `className`.
{% endtab %}
{% endtabs %}

## Zusatzaufgabe

Setze die Visitenkarte in `App.jsx` dreimal ein. Was fällt dir auf? Im nächsten Kapitel lernst du, wie jede Karte andere Daten anzeigen kann.
