# Das React-Ökosystem

Weil React nur die Darstellung übernimmt, arbeitet es in der Praxis immer mit weiteren Werkzeugen zusammen. Diese Werkzeuge bilden zusammen den sogenannten **Stack**.

## Der typische React-Stack

| Aufgabe                        | Werkzeug (Beispiel)        | Wofür?                                                                                  |
| ------------------------------ | -------------------------- | --------------------------------------------------------------------------------------- |
| **Laufzeitumgebung**           | Node.js                    | Führt JavaScript ausserhalb des Browsers aus – nötig für alle Entwicklungswerkzeuge.     |
| **Paketmanager**               | npm                        | Installiert Bibliotheken (Pakete) wie React und verwaltet sie in der `package.json`.    |
| **Build-Tool & Dev-Server**    | Vite                       | Startet einen lokalen Entwicklungsserver und erstellt die fertige App für den Webserver. |
| **View-Layer**                 | React                      | Baut die Benutzeroberfläche aus Komponenten.                                             |
| **Routing**                    | React Router               | Mehrere Seiten (URLs) in einer Single-Page-App.                                          |
| **Globaler State**             | Zustand, Redux             | Daten, die viele Komponenten gemeinsam brauchen.                                         |
| **Styling**                    | CSS, CSS Modules, Tailwind | Gestaltung der Komponenten.                                                              |
| **Code-Qualität**              | Linter (z.B. Oxlint, ESLint) | Findet Fehler und Stilprobleme im Code.                                                |

{% hint style="info" %}
In diesem Modul brauchst du nur **Node.js, npm, Vite und React**. Die anderen Werkzeuge solltest du kennen und zuordnen können.
{% endhint %}

## Wie hängt das zusammen?

1. Mit **npm** wird ein neues Projekt erstellt und React installiert.
2. Während der Entwicklung startet **Vite** einen Dev-Server. Speicherst du eine Datei, siehst du die Änderung sofort im Browser.
3. Am Schluss erstellt **Vite** mit `npm run build` aus deinem Code die fertigen HTML-, CSS- und JavaScript-Dateien, die auf einen Webserver kommen.
