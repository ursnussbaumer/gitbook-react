# Die Projektstruktur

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

{% hint style="info" %}
Erinnerst du dich an `document.getElementById()` aus dem DOM-Kapitel im JavaScrit-GitBook? In `index.html` steht nur ein einziges, leeres Element: `<div id="root">`. Alle Elemente, die du in `App.jsx` und den anderen Komponenten als JSX schreibst, erzeugt React und fügt sie in dieses Element ein. Du musst den DOM nie mehr selbst mit `createElement()` oder `appendChild()` verändern.
{% endhint %}

**3. `src/App.jsx`** – die Hauptkomponente. Hier beginnt deine eigentliche Arbeit.

## Dateiendung .jsx

Dateien, die JSX enthalten (also HTML-ähnlichen Code), haben die Endung `.jsx`. Reine JavaScript-Dateien ohne JSX enden auf `.js`.
