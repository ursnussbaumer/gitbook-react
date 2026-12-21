# Vite-Projekt erstellen

## Voraussetzung: Node.js

Vite braucht **Node.js in Version 20.19 oder neuer** (bzw. 22.12 oder neuer). Prüfe im Terminal, welche Version installiert ist:

```bash
node -v
```

Erscheint eine Fehlermeldung oder eine ältere Version, installiere die aktuelle LTS-Version von [nodejs.org](https://nodejs.org/). Mit Node.js wird automatisch auch **npm** installiert.

## Projekt erstellen

Öffne ein Terminal in dem Ordner, in dem dein Projekt liegen soll, und gib folgenden Befehl ein:

```bash
npm create vite@latest mein-projekt -- --template react
```

| Teil                     | Bedeutung                                                     |
| ------------------------ | ------------------------------------------------------------- |
| `npm create vite@latest` | Startet das Projekt-Werkzeug von Vite in der neusten Version. |
| `mein-projekt`           | Name des Projektordners, der erstellt wird.                   |
| `-- --template react`    | Vorlage: React mit JavaScript.                                |

{% hint style="info" %}
Lässt du `-- --template react` weg, fragt Vite dich interaktiv nach dem Framework (**React**) und der Variante (**JavaScript**). Wähle die Einträge mit den Pfeiltasten und bestätige mit {Enter}.
{% endhint %}

### Pakete installieren und Dev-Server starten

Vite zeigt nach dem Erstellen selbst an, wie es weitergeht:

```bash
cd mein-projekt
npm install
npm run dev
```

1. `cd mein-projekt` wechselt in den neuen Projektordner.
2. `npm install` lädt alle benötigten Pakete (u.a. React) in den Ordner `node_modules` herunter. <mark style="color:$warning;">Das ist nur einmal nötig.</mark>
3. `npm run dev` startet den **Dev-Server**.

Im Terminal erscheint eine Adresse wie `http://localhost:5173/`. Öffne sie im Browser – deine erste React-App läuft! 🎉

{% hint style="info" %}
Der Dev-Server läuft, solange das Terminal offen ist. Mit {Ctrl}+{C} beendest du ihn.
{% endhint %}

### Der Ordner "node\_modules"

Der Ordner `node_modules` enthält die Werkzeuge und Pakete für die **Entwicklung**: Vite, ESLint, React im Quellformat und so weiter und ist oft mehrere hundert MB gross. Er **gehört nicht ins Git-Repo**. Im Vite-Projekt steht er bereits in der Datei `.gitignore`. Bei Bedarf lässt er sich jederzeit mit `npm install` neu erzeugen, da alle dafür nötigen Angaben in `package.json` und `package-lock.json` stehen.&#x20;

{% hint style="danger" %}
Ändere nie etwas von Hand im Ordner node\_modules.
{% endhint %}

## Projektordner im Editor öffnen

Öffne den Projektordner in Visual Studio Code, z.B. direkt aus dem Terminal:

```bash
code .
```

### Hot Module Replacement (HMR)

Ändere in der Datei `src/App.jsx` einen Text und speichere. Der Browser zeigt die Änderung sofort an, ohne dass du die Seite neu laden musst. Diese Funktion heisst _Hot Module Replacement_ und ist einer der Gründe, weshalb Vite so beliebt ist.

## Die wichtigsten npm-Befehle

| Befehl            | Wirkung                                                                       |
| ----------------- | ----------------------------------------------------------------------------- |
| `npm install`     | Installiert alle Pakete aus der `package.json`.                               |
| `npm run dev`     | Startet den Dev-Server mit HMR.                                               |
| `npm run build`   | Erstellt die fertige App im Ordner `dist` (für das Deploy auf den Webserver). |
| `npm run preview` | Zeigt die fertige App aus `dist` lokal an.                                    |

{% hint style="info" %}
Weitere Informationen findest du in der offiziellen Dokumentation: [vite.dev/guide](https://vite.dev/guide/).
{% endhint %}
