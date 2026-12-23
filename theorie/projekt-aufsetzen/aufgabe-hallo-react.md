---
description: Das erste eigene React-Projekt erstellen, starten und anpassen.
icon: hand-wave
---

# Aufgabe Hallo React

In dieser Aufgabe erstellst du das Projekt, mit dem du in den nächsten Kapiteln arbeitest. Am Schluss zeigt die App eine persönliche Begrüssung an.

## Schritt 1: Projekt erstellen

✅ Erstelle in deinem Arbeitsordner ein neues Vite-Projekt mit dem Namen `react-uebungen`.

```bash
npm create vite@latest react-uebungen -- --template react
cd react-uebungen
npm install
```

## Schritt 2: Dev-Server starten

✅ Starte den Dev-Server und öffne die angezeigte Adresse im Browser.

```bash
npm run dev
```

Du siehst die Startseite der Vite-Vorlage mit einem Button «Count is 0». Klicke ein paar Mal darauf.

## Schritt 3: Projekt im Editor öffnen

✅ Öffne den Ordner `react-uebungen` in Visual Studio Code. Lass das Terminal mit dem Dev-Server dabei offen.

## Schritt 4: App.jsx aufräumen

✅ Ersetze den gesamten Inhalt von `src/App.jsx` durch folgenden Code und speichere die Datei.

{% code title="src/App.jsx" lineNumbers="true" %}
```jsx
import './App.css'

function App() {
  return (
    <main>
      <h1>Hallo React!</h1>
      <p>Mein erstes React-Projekt.</p>
    </main>
  )
}

export default App
```
{% endcode %}

👀Schau jetzt in den Browser: Die Seite zeigt neu deine Überschrift – ohne dass du den Browserinhalt neu laden musstest.

## Schritt 5:

✅ Lösche den gesamten Inhalt der Datei `src/App.css` (die Datei selbst bleibt bestehen), um Platz für deine eigenen Styles zu schaffen.

{% hint style="info" %}
Im Browser ändert sich dadurch nichts: Die Regeln in `App.css` gehören zur Startseite der Vite-Vorlage, die du eben ersetzt hast. Du räumst sie weg, damit `App.css` leer ist für deine eigenen Styles.
{% endhint %}

## Schritt 6: Persönlich machen

✅ Ändere die Überschrift so, dass dein Vorname darin steht, z.B. «Willkommen auf der Webseite von Lea!».

✅ Füge in der Datei App.css einen Style für die Überschrift ein, z.B.

```css
h1 {
    color: darkcyan;
}
```

## Beantworte zum Abschluss folgende Fragen

{% tabs %}
{% tab title="⁉️Frage 1" %}
Weshalb musstest du den Browser nach dem Speichern nicht neu laden?
{% endtab %}

{% tab title="Antwort" %}
Der Dev-Server von Vite erkennt Änderungen an den Dateien und aktualisiert die Seite im Browser automatisch (_Hot Module Replacement_).
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="⁉️Frage 2" %}
In welcher Datei steht das HTML-Element, in dem React die ganze App einfügt, und wie lautet seine id?
{% endtab %}

{% tab title="Antwort" %}
In der Datei `index.html`. Es ist das Element `<div id="root"></div>`.
{% endtab %}
{% endtabs %}

## Zusatzaufgabe

✅ Erstelle mit `npm run build` die fertige Version deiner App und schau dir den Inhalt des neuen Ordners `dist` an. Starte die App anschliessend mit `npm run preview`.

Nach dem Build liegen im Ordner `dist` folgende Dateien:

| Datei                      | Inhalt                                                                                                                                             |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `assets/index-….js`        | Die ganze App: deine Komponenten **und** React selbst, zusammengefasst und verkleinert. Das JSX ist dabei in normales JavaScript übersetzt worden. |
| `assets/index-….css`       | Alle importierten Styles (`index.css`, `App.css`).                                                                                                 |
| `index.html`               | Die Startseite mit dem leeren `<div id="root">`. Sie lädt die JS- und die CSS-Datei.                                                               |
| `favicon.svg`, `icons.svg` | Unverändert aus dem Ordner `public` kopiert.                                                                                                       |

Die Zeichen nach `index-` sind zufällig und ändern sich bei jedem Build. Die JavaScript-Datei ist rund 200 KB gross, obwohl deine App nur aus ein paar Zeilen besteht – fast alles davon ist React.
