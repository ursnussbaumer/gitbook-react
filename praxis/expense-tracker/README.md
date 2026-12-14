---
description: >-
  Praxisaufgabe: Einnahmen und Ausgaben erfassen, zusammenfassen, filtern und
  sortieren.
icon: person-digging
---

# Expense Tracker

## Aufgabe

Programmiere mit React und Vite eine Web-App, mit der du deine **Einnahmen und Ausgaben** (Transaktionen) erfassen kannst. Die App zeigt eine Zusammenfassung mit den Totalen und dem Saldo an. Die Transaktionen lassen sich nach Kategorie filtern und nach Datum sortieren.

In dieser Aufgabe setzt du alles um, was du in den Theorie-Kapiteln gelernt hast: Komponenten, Props, State, Listen, Formulare und bedingtes Rendern.

### Anforderungen

Achte bei der Programmierung darauf, dass folgende Anforderungen erfüllt sind:

* [ ] Die App ist ein **React-Projekt, das mit Vite** erstellt wurde (👉 [Projekt aufsetzen](../../theorie/projekt-aufsetzen/vite-projekt-erstellen.md)).
* [ ] Der Benutzer kann über ein Formular eine neue **Transaktion** erfassen: Titel, Betrag, Typ (Einnahme oder Ausgabe), Kategorie und Datum (👉 [Formulare](../../theorie/events-und-formulare/formulare.md)).
* [ ] Unvollständige Eingaben (kein Titel, Betrag nicht grösser als 0, kein Datum) werden nicht übernommen.
* [ ] Alle Transaktionen werden in einer **Liste** angezeigt. Neue Einträge erscheinen sofort, ohne dass die Seite neu geladen wird (👉 [Listen rendern](../../theorie/state-und-listen/listen-rendern.md)).
* [ ] Eine **Zusammenfassung** zeigt das Total der Einnahmen, das Total der Ausgaben und den Saldo (Einnahmen minus Ausgaben). Die Werte aktualisieren sich automatisch (👉 [Abgeleitete Werte](../../theorie/events-und-formulare/abgeleitete-werte.md)).
* [ ] Die Liste kann nach **Kategorie gefiltert** werden. Die Auswahl «Alle» zeigt wieder alle Transaktionen.
* [ ] Die Liste ist nach **Transaktionsdatum sortierbar** (neueste zuerst / älteste zuerst).
* [ ] Ist die (gefilterte) Liste leer, erscheint der Hinweis «Noch keine Einträge.» (👉 [Bedingtes Rendern](../../theorie/bedingtes-rendern/bedingungen-in-jsx.md)).
* [ ] Die App ist in **mehrere Komponenten** aufgeteilt, die Daten über Props erhalten.

### Benutzeroberfläche

Wenn du möchtest, kannst du dich bei der Gestaltung der Benutzeroberfläche an folgendem Design orientieren. Aber natürlich kannst du das GUI auch komplett anders und ganz nach deinem Geschmack gestalten; die Hauptsache ist, dass deine Lösung die [Anforderungen](./#anforderungen) erfüllt.

<div align="left"><figure><img src="../../.gitbook/assets/expense-tracker-gui.png" alt="" width="563"><figcaption><p>Vorschlag für die Benutzeroberfläche</p></figcaption></figure></div>

## Hilfestellungen

### Projekt erstellen

```bash
npm create vite@latest expense-tracker -- --template react
cd expense-tracker
npm install
npm run dev
```

### Datenmodell

Eine Transaktion ist ein Objekt mit folgenden Eigenschaften:

```javascript
{
  id: 1765700000000,        // eindeutige id, z.B. Date.now()
  title: "Lehrlingslohn",   // Text
  amount: 850,              // Zahl, immer positiv
  type: "income",           // "income" (Einnahme) oder "expense" (Ausgabe)
  category: "Lohn",         // eine der Kategorien
  date: "2026-12-01"        // Datum im Format JJJJ-MM-TT (aus <input type="date">)
}
```

Als Kategorien kannst du z.B. folgende verwenden:

```javascript
const CATEGORIES = ['Lohn', 'Essen', 'Wohnen', 'Freizeit', 'Transport', 'Sonstiges']
```

{% hint style="info" %}
Lege dir zu Beginn zwei bis drei Transaktionen als Startwert in den State. So siehst du sofort, ob Liste, Zusammenfassung, Filter und Sortierung funktionieren.
{% endhint %}

### Komponenten

So könnte die App in Komponenten aufgeteilt werden:

```
App                  ← State: transactions, categoryFilter, sortOrder
├── Summary          ← Props: transactions
├── TransactionForm  ← Props: onAdd
├── FilterBar        ← Props: category, onCategoryChange, sortOrder, onSortOrderChange
└── TransactionList  ← Props: transactions (gefiltert und sortiert)
    └── TransactionItem  ← Props: transaction
```

### Vorgehen

Gehe Schritt für Schritt vor und teste nach jedem Schritt im Browser:

1. Projekt erstellen und `App.jsx` aufräumen.
2. State `transactions` mit Startwerten anlegen und als einfache Liste anzeigen.
3. Liste in die Komponenten `TransactionList` und `TransactionItem` auslagern.
4. Komponente `Summary` mit Einnahmen, Ausgaben und Saldo.
5. Komponente `TransactionForm`, die über `onAdd` neue Transaktionen meldet.
6. Komponente `FilterBar` mit Kategorie-Filter, danach die Sortierung.
7. Hinweis bei leerer Liste, Styling.

## Zusatzaufgaben

* Transaktionen können **gelöscht** werden.
* Die Transaktionen werden im **localStorage** gespeichert und sind nach einem Neuladen der Seite noch da (👉 [useEffect](../../fortgeschrittene-themen/useeffect.md)).
* Neben dem Filter zeigt die App das **Total der gefilterten** Transaktionen an.
* Bestehende Transaktionen können **bearbeitet** werden.
