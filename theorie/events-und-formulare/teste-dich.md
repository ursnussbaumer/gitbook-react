---
description: >-
  Lernzielkontrolle (Events, Formulare, State nach oben heben, abgeleitete
  Werte).
icon: golf-flag-hole
---

# Teste dich

## Aufgabe 1

{% tabs %}
{% tab title="Aufgabe" %}
Der folgende Button soll beim Klicken die Ausgabe mit der id `5` löschen. Stattdessen wird die Ausgabe schon beim Laden der Seite gelöscht und in der Konsole erscheint der Fehler «Too many re-renders». Finde und korrigiere den Fehler.

```jsx
<button onClick={deleteExpense(5)}>Löschen</button>
```
{% endtab %}

{% tab title="Lösung" %}
`deleteExpense(5)` wird sofort beim Rendern aufgerufen. Das ändert den State, was ein erneutes Rendern auslöst, das wieder `deleteExpense(5)` aufruft – eine Endlosschleife. Es muss eine Funktion übergeben werden:

```jsx
<button onClick={() => deleteExpense(5)}>Löschen</button>
```
{% endtab %}
{% endtabs %}

## Aufgabe 2

{% tabs %}
{% tab title="Frage" %}
Ein Lernender beschwert sich: «Wenn ich im Formular auf _Hinzufügen_ klicke, blinkt die Seite kurz und meine Liste ist wieder leer.» Was hat er vergessen?
{% endtab %}

{% tab title="Antwort" %}
`event.preventDefault()` in der `onSubmit`-Funktion. Ohne diesen Aufruf lädt der Browser die Seite neu und der gesamte State geht verloren.
{% endtab %}
{% endtabs %}

## Aufgabe 3

{% tabs %}
{% tab title="Aufgabe" %}
Vervollständige das kontrollierte Eingabefeld an den Stellen mit ✍️TODO.

```jsx
const [title, setTitle] = useState('');

<input value={✍️TODO} onChange={(e) => ✍️TODO} />
```
{% endtab %}

{% tab title="Lösung" %}
```jsx
<input value={title} onChange={(e) => setTitle(e.target.value)} />
```
{% endtab %}
{% endtabs %}

## Aufgabe 4

Gegeben ist folgender State:

```jsx
const [transactions, setTransactions] = useState([
  { id: 1, title: 'Lohn', amount: 850, type: 'income', date: '2026-12-01' },
  { id: 2, title: 'Kino', amount: 18, type: 'expense', date: '2026-12-10' },
  { id: 3, title: 'Pizza', amount: 22, type: 'expense', date: '2026-12-05' },
]);
```

{% tabs %}
{% tab title="Aufgabe" %}
Berechne als abgeleiteten Wert `balance`: alle Einnahmen minus alle Ausgaben.
{% endtab %}

{% tab title="Lösung" %}
```jsx
const income = transactions
  .filter((t) => t.type === 'income')
  .reduce((summe, t) => summe + t.amount, 0);

const expenses = transactions
  .filter((t) => t.type === 'expense')
  .reduce((summe, t) => summe + t.amount, 0);

const balance = income - expenses; // 810
```
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Aufgabe" %}
Erstelle eine Liste `sortiert`, in der die Transaktionen nach Datum sortiert sind – die älteste zuerst. Der State darf dabei nicht verändert werden.
{% endtab %}

{% tab title="Lösung" %}
```jsx
const sortiert = [...transactions].sort((a, b) => a.date.localeCompare(b.date));
// Lohn (01.12.), Pizza (05.12.), Kino (10.12.)
```
{% endtab %}
{% endtabs %}

## Aufgabe 5

{% tabs %}
{% tab title="Frage" %}
Die Komponenten `ExpenseForm` und `ExpenseList` brauchen beide Zugriff auf die Liste der Ausgaben. Wo gehört der State hin, und wie kann `ExpenseForm` einen neuen Eintrag hinzufügen?
{% endtab %}

{% tab title="Antwort" %}
Der State gehört in die gemeinsame Elternkomponente (z.B. `App`). `App` gibt die Liste als Prop an `ExpenseList` und eine Funktion (z.B. `onAdd`) als Prop an `ExpenseForm`. Das Formular ruft `onAdd(neueAusgabe)` auf, und `App` aktualisiert den State.
{% endtab %}
{% endtabs %}
