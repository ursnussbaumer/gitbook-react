---
icon: book-open-lines
---

# Übersicht

React ist eine JavaScript-Bibliothek zum Bauen von Benutzeroberflächen. Sie wurde von Facebook (heute Meta) entwickelt und 2013 als Open Source veröffentlicht. Heute ist React eine der meistverwendeten Technologien für Web-Frontends.

## Vom DOM zu React

Im GitBook «JavaScript» hast du gelernt, wie man mit `document.createElement()`, `appendChild()` und `innerHTML` den DOM-Baum verändert. Das funktioniert gut, wird aber schnell unübersichtlich: Bei jeder Änderung musst du selbst herausfinden, **welche** Elemente angepasst werden müssen.

React dreht den Spiess um:

| Ohne React (imperativ)                                     | Mit React (deklarativ)                                         |
| ---------------------------------------------------------- | -------------------------------------------------------------- |
| «Erstelle ein `li`, setze den Text, hänge es an die `ul`.» | «So soll die Liste aussehen, wenn diese Daten vorhanden sind.» |
| Du änderst den DOM Schritt für Schritt selbst.             | Du änderst nur die **Daten**. React aktualisiert den DOM.      |

{% hint style="info" %}
**Deklarativ** heisst: Du beschreibst das gewünschte Ergebnis – nicht den Weg dorthin.
{% endhint %}

## Ein erster Blick

So sieht eine kleine React-Komponente aus. Sie zeigt einen Zähler an, der sich bei jedem Klick erhöht:

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(count + 1)}>
      Geklickt: {count} Mal
    </button>
  );
}
```

**Hinweis: Array-Destrukturierung**

Das Konstrukt `const [count, setCount]` ist nicht etwa die Deklaration eines mehrdimensionalen Arrays sondern es ist ein eindimensionales Array, dessen Elemente in einer Zeile auf zwei Variablen verteilt werden. Die Zeile `const [count, setCount] = useState(0);` ist exakt dasselbe wie:

```javascript
const state = useState(0);
const count = state[0];     // aktueller Zustandswert (startet bei 0)
const setCount = state[1];  // Funktion, um den Wert zu ändern
```

☝️Das kann mit jedem Array gemacht werden: `const [a, b] = [10, 20]; // a = 10, b = 20`

{% hint style="info" %}
Aber keine Sorge, wenn du das noch nicht alles verstehst. In den nächsten Kapiteln lernst du jeden Teil davon kennen: Komponenten, JSX, Events und State.
{% endhint %}

## Wichtige Eigenschaften von React

* **Komponenten:** Die Oberfläche wird aus kleinen, wiederverwendbaren Bausteinen zusammengesetzt.
* **JSX:** HTML-ähnliche Syntax direkt im JavaScript-Code.
* **Deklarativ:** Die Oberfläche ergibt sich aus den Daten (dem _State_).
* **Nur die View:** React kümmert sich um die Darstellung. Für andere Aufgaben (z.B. Routing) gibt es ergänzende Bibliotheken.
