# Die Projektstruktur

## Verzeichnisstruktur eines Vite-Projekts

Ein frisch erstelltes Vite-Projekt sieht etwa so aus:

```
mein-projekt/
├── node_modules/      ← installierte Pakete (nie von Hand ändern)
├── public/            ← Dateien, die unverändert ausgeliefert werden (z.B. favicon.svg)
├── src/               ← DEIN Code
│   ├── assets/        ← Bilder, die im Code importiert werden
│   ├── App.css
│   ├── App.jsx        ← Hauptkomponente
│   ├── index.css      ← globale Styles
│   └── main.jsx       ← Einstiegspunkt
├── index.html         ← die einzige HTML-Seite
├── package.json       ← Projektinfos, Pakete und npm-Befehle
└── vite.config.js     ← Konfiguration von Vite
```

## Wie startet die App?

Die App wird in drei Schritten aufgebaut:

**1. `index.html`** – enthält ein leeres `div` und lädt `main.jsx`:

```html
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
```

**2. `src/main.jsx`** – sucht das `div` mit der id `root` und lässt React darin die Komponente `App` anzeigen:

```jsx
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import './index.css'
import App from './App.jsx'

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <App />
  </StrictMode>,
)
```

**3. `src/App.jsx`** – die Hauptkomponente. Hier beginnt deine eigentliche Arbeit.

## .jsx Dateien

Dateien, die JSX enthalten (HTML-ähnlichen Code), haben die Endung `.jsx`. Reine JavaScript-Dateien ohne JSX enden auf `.js`.

## React übernimmt das DOM

Erinnerst du dich an `document.getElementById()` aus dem DOM-Kapitel im JavaScript-GitBook? In `index.html` eines React-Projekts steht nur ein einziges, leeres Element: `<div id="root">`. Alle Elemente, die du in `App.jsx` und den anderen Komponenten als JSX schreibst, erzeugt React und fügt sie in dieses Element ein.

Im Browser sieht der DOM dann zum Beispiel so aus:

```html
<div id="root">
  <!-- alles hier drin hat React aus dem JSX erzeugt -->
  <main>
    <h1>Hallo React!</h1>
    <p>Mein erstes React-Projekt.</p>
  </main>
</div>
```

Das heisst, dass du das DOM **nie mehr selbst mit `createElement()` oder `appendChild()` verändern musst.** Du beschreibst stattdessen einfach mit JSX, wie die Oberfläche aussehen soll, und änderst dann nur noch die Daten und React sorgt dafür, dass der DOM im Browser immer dazu passt.

### Beispiel

Ein neuer Eintrag soll in einer Liste erscheinen.

{% tabs %}
{% tab title="JavaScript (DOM)" %}
Du erstellst das Element selbst und hängst es an der richtigen Stelle ein:

```javascript
const li = document.createElement("li");
li.textContent = "Käse";
document.getElementById("liste").appendChild(li);
```
{% endtab %}

{% tab title="React" %}
Du fügst den Eintrag nur zu den Daten hinzu. Die Liste im JSX zeigt automatisch alle Einträge an:

```jsx
setItems([...items, "Käse"]);
```

```jsx
<ul>
  {items.map((item) => <li key={item}>{item}</li>)}
</ul>
```

{% hint style="info" %}
Wie das mit `useState` und `map()` genau funktioniert, lernst du im Kapitel [State und Listen](../state-und-listen/).
{% endhint %}
{% endtab %}
{% endtabs %}
