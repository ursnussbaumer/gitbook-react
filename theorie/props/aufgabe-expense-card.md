---
description: Daten über Props an eine Kindkomponente weitergeben.
icon: credit-card-front
---

# Aufgabe ExpenseCard

In dieser Aufgabe baust du eine Komponente `ExpenseCard`, die eine Ausgabe mit **Titel**, **Betrag** und **Datum** anzeigt. Die Daten erhält sie über Props von `App`. Die Komponente ist ein erster Baustein für den Expense Tracker.

<div align="left"><figure><img src="../../.gitbook/assets/expense-cards.png" alt="" width="400"><figcaption><p>Drei ExpenseCards mit unterschiedlichen Daten</p></figcaption></figure></div>

## Ausgangslage

Du arbeitest weiter im Projekt `react-uebungen`. Starte den Dev-Server mit `npm run dev`.

## Schritt 1: Komponente erstellen

✅ Erstelle die Datei `src/components/ExpenseCard.jsx`. Die Komponente erwartet die drei Props `title`, `amount` und `date`.

{% code title="src/components/ExpenseCard.jsx" lineNumbers="true" %}
```jsx
import './ExpenseCard.css'

function ExpenseCard({ title, amount, date }) {
  return (
    <div className="expense-card">
      <div>
        <strong>{title}</strong>
        <small>{date}</small>
      </div>
      <span className="expense-amount">CHF {amount.toFixed(2)}</span>
    </div>
  )
}

export default ExpenseCard
```
{% endcode %}

## Schritt 2: Styling

✅ Erstelle die Datei `src/components/ExpenseCard.css`:

{% code title="src/components/ExpenseCard.css" %}
```css
.expense-card {
  display: flex;
  justify-content: space-between;
  align-items: center;
  max-width: 360px;
  padding: 0.6rem 1rem;
  margin-bottom: 0.5rem;
  border-left: 4px solid #c62828;
  border-radius: 4px;
  background: #f6f6f6;
  text-align: left;
}

.expense-card div {
  display: flex;
  flex-direction: column;
}

.expense-amount {
  color: #c62828;
  font-weight: bold;
}
```
{% endcode %}

## Schritt 3: Props übergeben

✅ Verwende die Komponente in `App.jsx` dreimal mit unterschiedlichen Daten.

{% code title="src/App.jsx" lineNumbers="true" %}
```jsx
import ExpenseCard from './components/ExpenseCard.jsx'
import './App.css'

function App() {
  return (
    <main>
      <h1>Meine Ausgaben</h1>
      <ExpenseCard title="Kino" amount={18} date="10.12.2026" />
      <ExpenseCard title="Pizza" amount={22.5} date="12.12.2026" />
      <ExpenseCard title="Handy-Abo" amount={29.9} date="15.12.2026" />
    </main>
  )
}

export default App
```
{% endcode %}

{% hint style="info" %}
Beachte: `amount={18}` übergibt eine **Zahl**. Würdest du `amount="18"` schreiben, wäre es ein String – und `toFixed()` würde einen Fehler auslösen, weil Strings diese Methode nicht kennen.
{% endhint %}

## Schritt 4: Ein Objekt übergeben

In der Praxis liegen die Daten meist als Objekt vor.

✅ Lege in `App.jsx` oberhalb von `return` ein Objekt an und übergib seine Eigenschaften als Props:

```jsx
const velo = { title: 'Velo-Service', amount: 85, date: '18.12.2026' }

// im JSX:
<ExpenseCard title={velo.title} amount={velo.amount} date={velo.date} />
```

* Beantworte zum Abschluss die folgenden Fragen.

{% tabs %}
{% tab title="⁉️Frage 1" %}
Was wird angezeigt, wenn du `<ExpenseCard title="Kino" date="10.12.2026" />` ohne `amount` verwendest? Probiere es aus und erkläre.
{% endtab %}

{% tab title="Antwort" %}
Die App stürzt ab (weisse Seite, Fehler in der Konsole). `amount` ist `undefined` und `undefined.toFixed(2)` ist nicht möglich. Abhilfe schafft ein Standardwert: `function ExpenseCard({ title, amount = 0, date })`.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="⁉️Frage 2" %}
Darf die Komponente `ExpenseCard` den Wert von `amount` verändern, z.B. mit `amount = amount * 2`?
{% endtab %}

{% tab title="Antwort" %}
Nein. Props sind nur lesbar (_read-only_). Sie gehören der Elternkomponente. Werte, die sich ändern, gehören in den State.
{% endtab %}
{% endtabs %}

## Zusatzaufgabe

Ergänze die Komponente um ein Prop `type` mit den Werten `"expense"` oder `"income"`. Bei Einnahmen sollen der Rand und der Betrag grün statt rot sein.

{% hint style="info" %}
Tipp: Mit einem Template Literal kannst du die CSS-Klasse abhängig vom Prop setzen:\
``className={`expense-card ${type}`}``
{% endhint %}
