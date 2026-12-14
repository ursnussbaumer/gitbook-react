---
description: >-
  Diese Kursunterlagen wurden erstellt für das Basislehrjahr von
  ICT-Berufsbildung Zentralschweiz.
---

# Intro

## Einstieg in React

Die Lernenden kennen HTML, CSS und JavaScript und haben damit bereits kleinere Browseranwendungen programmiert. Mit React lernen sie nun eine der meistverwendeten Bibliotheken kennen, mit der heute moderne Benutzeroberflächen im Web gebaut werden.

Statt wie bisher den DOM-Baum Schritt für Schritt selbst zu verändern, beschreiben die Lernenden mit React, **wie** die Oberfläche aussehen soll – React kümmert sich darum, dass der Browser immer das Richtige anzeigt.

## Auftrag

Die Lernenden werden zu Beginn von ihrem Ausbilder begleitet und in die [Theorie](theorie/ubersicht.md) eingeführt. Jedes Theorie-Kapitel endet mit einer geführten Aufgabe oder einem «Teste dich». Nach vier bis fünf Tagen setzen die Lernenden das Gelernte in der [Praxisaufgabe Expense Tracker](praxis/expense-tracker/) selbständig um. Danach folgen die [fortgeschrittenen Themen](fortgeschrittene-themen/useeffect.md).

### Alternative: Selbststudium

Alternativ können die Inhalte durch die Lernenden auch im Selbststudium erarbeitet werden. Dieses GitBook ist entsprechend aufgebaut und so strukturiert, dass es sich dafür eignet.

### Zeitplan

| Tag   | Inhalt                                                                |
| ----- | --------------------------------------------------------------------- |
| 1     | React einordnen, JavaScript für React, Projekt mit Vite aufsetzen     |
| 2     | Komponenten und JSX, Props                                            |
| 3     | State und Listen, Events und Formulare                                |
| 4     | Bedingtes Rendern, Start Praxisaufgabe Expense Tracker                |
| 5     | Praxisaufgabe Expense Tracker                                         |
| 6 – 7 | Fortgeschrittene Themen (useEffect, Daten laden, eigene Hooks, Build) |

## Zielgruppe

Lernende der Informatik mit Schwerpunkt Applikationsentwicklung im 1. Lehrjahr.

### Voraussetzungen

1. Die Lernenden kennen **HTML und CSS** und können diese beiden Technologien selbständig anwenden (GitBook «HTML & CSS»).
2. Die Lernenden kennen die **Grundlagen von JavaScript** (Variablen, Arrays, Funktionen, Objekte und JSON, DOM, Ereignisbehandlung) und haben die Aufgaben des GitBooks «JavaScript» gelöst.
3. Auf dem Rechner sind **Node.js** (Version 20.19 oder neuer) und ein Code-Editor (z.B. Visual Studio Code) installiert.

## Lernziele

* **LZ1 – Frontend-Frameworks unterscheiden:** Die Lernenden können nach dem Durcharbeiten der Vergleichstabelle (Bedingung) mindestens drei gängige Frontend-Technologien (React, Angular, Vue, Svelte) nennen und für jede in 2–3 Sätzen den Ansatz beschreiben.
* **LZ2 – React korrekt einordnen:** Die Lernenden können erklären, warum React streng genommen eine Bibliothek (View-Layer) und kein vollständiges Framework ist (Bedingung: anhand eines schematischen Stack-Diagramms; Kriterium: mindestens zwei zutreffende Argumente, z.B. fehlende mitgelieferte Router-/State-Lösung, Ökosystem ergänzt den Rest).
* **LZ3 – Ökosystem skizzieren:** Die Lernenden können den typischen React-Stack benennen und zuordnen (z.B. Vite als Build-Tool, React Router, npm als Paketmanager).
* **LZ4 – Einsatzgebiete benennen:** Die Lernenden können mindestens drei typische Einsatzbereiche von React nennen (z.B. Single-Page-Applications, Dashboards, E-Commerce-Frontends, React Native für Mobile; Kriterium: mit je einem Beispiel aus der Praxis).
* **LZ5 – Ein React-Projekt aufsetzen:** Die Lernenden können mit Vite ein neues React-Projekt erstellen, im Editor öffnen und den Dev-Server starten (Bedingung: Terminal und offizielle Doku; Kriterium: laufende App unter localhost, Änderung im Code ist im Browser sichtbar).
* **LZ6 – Komponenten und JSX verwenden:** Die Lernenden können eine eigene Funktionskomponente mit JSX schreiben und in `App.jsx` einbinden.
* **LZ7 – Props verwenden:** Die Lernenden können Daten über Props an eine Kindkomponente weitergeben (z.B. eine `ExpenseCard`, die Titel, Betrag und Datum anzeigt).
* **LZ8 – State und Listen rendern:** Die Lernenden können mit `useState` einen Zustand verwalten und eine Liste mit `map()` und `key` rendern (Kriterium: In der Einkaufsliste erscheinen neue Einträge ohne Seitenreload, siehe Aufgabe Einkaufsliste).
* **LZ9 – Interaktion mit Events:** Die Lernenden können Formulareingaben mit Event-Handlern (`onChange`, `onSubmit`) verarbeiten und einen neuen Eintrag zur Liste hinzufügen (Kriterium: In der Einkaufsliste wird ein neues Produkt über das Formular hinzugefügt und das Total aktualisiert sich automatisch und korrekt, siehe Aufgabe Einkaufsliste Teil 2).
* **LZ10 – Bedingtes Rendern:** Die Lernenden können Elemente bedingt anzeigen oder ausblenden (z.B. Hinweis «Noch keine Einträge» bei leerer Liste, erledigte Einträge durchgestrichen anzeigen).
* **LZ11 – Abgeleitete Werte berechnen:** Die Lernenden können aus dem State abgeleitete Werte berechnen – Summen mit `reduce()`, gefilterte Listen mit `filter()` und sortierte Listen mit `sort()` –, ohne dafür zusätzlichen State anzulegen (Kriterium: Zusammenfassung, Kategorie-Filter und Sortierung nach Datum im Expense Tracker funktionieren korrekt und aktualisieren sich automatisch).
