---
description: Die fertige App bauen und auf einem Webserver veröffentlichen.
---

# App veröffentlichen

Solange der Dev-Server läuft, ist deine App nur auf deinem Rechner unter `localhost` erreichbar. Um sie zu veröffentlichen, erstellst du mit Vite einen **Build**.

## Build erstellen

```bash
npm run build
```

Vite übersetzt JSX in normales JavaScript, fasst alle Dateien zusammen, verkleinert sie und legt das Ergebnis im Ordner **`dist`** ab:

```
dist/
├── index.html
└── assets/
    ├── index-a1b2c3.js
    └── index-d4e5f6.css
```

Die zufälligen Zeichen im Dateinamen ändern sich bei jedem Build. So lädt der Browser nach einer Änderung sicher die neue Version und nicht eine alte aus dem Cache.

## Build lokal testen

```bash
npm run preview
```

Startet einen kleinen Webserver, der den Inhalt von `dist` ausliefert – so, wie es später ein echter Webserver tut.

## Veröffentlichen

Der Ordner `dist` enthält nur noch HTML, CSS und JavaScript. Er kann auf **jeden** Webserver kopiert werden, der statische Dateien ausliefert, z.B.:

* den Webserver deiner Schule oder deines Lehrbetriebs,
* Dienste wie **Netlify**, **Vercel** oder **GitHub Pages**.

{% hint style="warning" %}
Liegt die App auf dem Server nicht im Hauptverzeichnis, sondern in einem Unterordner (z.B. `https://example.ch/expense-tracker/`), musst du Vite den Pfad in `vite.config.js` mitteilen:

```javascript
export default defineConfig({
  plugins: [react()],
  base: '/expense-tracker/',
})
```
{% endhint %}

## Aufgabe

✅ Erstelle einen Build deines Expense Trackers und teste ihn mit `npm run preview`.

✅ Öffne die Datei `dist/index.html` in einem Texteditor. Welche Dateien werden darin geladen?

✅ Veröffentliche die App auf einem Webserver deiner Wahl und teile den Link mit deinem Ausbildner.
