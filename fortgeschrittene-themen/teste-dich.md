---
description: Lernzielkontrolle (useEffect, Daten laden, eigene Hooks, Build).
icon: golf-flag-hole
---

# Teste dich

## Aufgabe 1

{% tabs %}
{% tab title="Frage" %}
Wann wird der folgende Effekt ausgeführt?

```jsx
useEffect(() => {
  console.log('Filter geändert');
}, [categoryFilter]);
```
{% endtab %}

{% tab title="Antwort" %}
Einmal nach dem ersten Rendern und danach jedes Mal, wenn sich `categoryFilter` geändert hat.
{% endtab %}
{% endtabs %}

## Aufgabe 2

{% tabs %}
{% tab title="Frage" %}
Weshalb ist der folgende Code ungünstig? Wie geht es besser?

```jsx
const [total, setTotal] = useState(0);

useEffect(() => {
  setTotal(expenses.reduce((s, e) => s + e.amount, 0));
}, [expenses]);
```
{% endtab %}

{% tab title="Antwort" %}
`total` ist ein **abgeleiteter Wert** und braucht weder einen eigenen State noch einen Effekt. Der Code führt zu einem unnötigen zweiten Rendern. Besser:

```jsx
const total = expenses.reduce((s, e) => s + e.amount, 0);
```
{% endtab %}
{% endtabs %}

## Aufgabe 3

{% tabs %}
{% tab title="Frage" %}
Nenne die drei Zustände, die eine Komponente beim Laden von Daten von einer API anzeigen sollte.
{% endtab %}

{% tab title="Antwort" %}
1. Laden (z.B. «Daten werden geladen …»)
2. Fehler (verständliche Fehlermeldung)
3. Erfolg (die Daten)
{% endtab %}
{% endtabs %}

## Aufgabe 4

{% tabs %}
{% tab title="Frage" %}
Woran erkennt man einen Hook? Welche Regel gilt für den Aufruf von Hooks?
{% endtab %}

{% tab title="Antwort" %}
Sein Name beginnt mit `use` (z.B. `useState`, `useEffect`, `useLocalStorage`). Hooks dürfen nur **zuoberst** in einer Komponente oder in einem anderen Hook aufgerufen werden – nicht in Bedingungen, Schleifen oder verschachtelten Funktionen.
{% endtab %}
{% endtabs %}

## Aufgabe 5

{% tabs %}
{% tab title="Frage" %}
Welcher Befehl erstellt die fertige Version deiner App und in welchem Ordner liegt das Ergebnis?
{% endtab %}

{% tab title="Antwort" %}
`npm run build` – das Ergebnis liegt im Ordner `dist`.
{% endtab %}
{% endtabs %}
