# Das React-Ökosystem

Weil React nur die Darstellung übernimmt, arbeitet es in der Praxis stets mit weiteren Werkzeugen und Bibliotheken zusammen. Diese Werkzeuge bilden zusammen den sogenannten **Stack**.

## Der typische React-Stack

<table data-search="false"><thead><tr><th width="214.01666259765625">Aufgabe</th><th width="232.29998779296875">Werkzeug (Beispiel)</th><th>Wofür?</th></tr></thead><tbody><tr><td><strong>Laufzeitumgebung</strong></td><td>Node.js</td><td>Führt JavaScript ausserhalb des Browsers aus – nötig für alle Entwicklungswerkzeuge.</td></tr><tr><td><strong>Paketmanager</strong></td><td>npm</td><td>Installiert Bibliotheken (Pakete) wie React und verwaltet sie in der <code>package.json</code>.</td></tr><tr><td><strong>Build-Tool &#x26; Dev-Server</strong></td><td>Vite</td><td>Startet einen lokalen Entwicklungsserver und erstellt die fertige App für den Webserver.</td></tr><tr><td><strong>View-Layer</strong></td><td>React</td><td>Baut die Benutzeroberfläche aus Komponenten.</td></tr><tr><td><strong>Routing</strong></td><td>React Router</td><td>Mehrere Seiten (URLs) in einer Single-Page-App.</td></tr><tr><td><strong>Globaler State</strong></td><td>Zustand, Redux</td><td>Daten, die viele Komponenten gemeinsam brauchen.</td></tr><tr><td><strong>Styling</strong></td><td>CSS, CSS Modules, Tailwind, ...</td><td>Gestaltung der Komponenten.</td></tr><tr><td><strong>Code-Qualität</strong></td><td>Linter (z.B. Oxlint, ESLint)</td><td>Findet Fehler und Stilprobleme im Code.</td></tr></tbody></table>

{% hint style="info" %}
In diesem Modul brauchst du lediglich **Node.js, npm, Vite und React**. Die anderen Werkzeuge solltest du einfach schon mal kennen und zuordnen können.
{% endhint %}

### Wie hängt das alles zusammen?

1. Mit **npm** wird ein neues Projekt erstellt und React installiert.
2. Während der Entwicklung startet **Vite** einen Dev-Server. Speicherst du eine Datei, siehst du die Änderung sofort im Browser.
3. Am Schluss erstellt **Vite** mit `npm run build` aus deinem Code die fertigen HTML-, CSS- und JavaScript-Dateien, die auf den Webserver kommen.

