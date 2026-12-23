# Module: import und export

Ein React-Projekt besteht aus vielen kleinen Dateien. Damit eine Datei Code aus einer anderen Datei verwenden kann, gibt es **Module** mit `export` und `import`.

## Default-Export

Eine Datei kann **einen** Hauptwert exportieren. In React ist das meistens die Komponente.

```javascript
// Datei: Greeting.jsx
function Greeting() {
  return <h1>Hallo!</h1>;
}

export default Greeting;
```

```javascript
// Datei: App.jsx
import Greeting from './Greeting.jsx';
```

## Benannte Exporte

Eine Datei kann zusätzlich beliebig viele **benannte** Werte exportieren. Beim Import stehen diese in **geschweiften Klammern {}** und müssen genau gleich heissen.

```javascript
// Datei: categories.js
export const CATEGORIES = ["Lohn", "Essen", "Freizeit"];
export function istGueltig(kategorie) {
  return CATEGORIES.includes(kategorie);
}
```

```javascript
// Datei: App.jsx
import { CATEGORIES, istGueltig } from './categories.js';
```

## Pakete importieren

Pakete, die mit npm installiert wurden, importierst du ohne Pfad – nur mit dem Paketnamen:

```javascript
import { useState } from 'react';
```

{% hint style="info" %}
**Faustregel:** Beginnt der import-Pfad mit `./` oder `../`, ist es eine eigene Datei, sonst ist es ein installiertes Paket.
{% endhint %}

## Import ohne from: Dateien nur einbinden

In einem React-Projekt findest du auch Imports ohne Namen und ohne `from`, z.B. in `main.jsx`:

```javascript
import './index.css';
```

Hier wird nichts übernommen, es entsteht also keine Variable. Die Datei wird nur **eingebunden**. Man spricht von einem _Side-Effect-Import_ (Import wegen seiner Wirkung).

Bei CSS-Dateien sorgt **Vite** dafür, dass die Styles in die Seite eingefügt werden – ähnlich wie mit `<link rel="stylesheet">` im HTML, nur aus dem JavaScript heraus. So kann jede Komponente ihre eigene CSS-Datei importieren:

```javascript
// Datei: BusinessCard.jsx
import './BusinessCard.css';
```

{% hint style="info" %}
Dass man CSS-Dateien so importieren kann, ist eine Funktion von **Vite**. Reines JavaScript im Browser kann das nicht ohne Weiteres.
{% endhint %}

### Mit oder ohne from?

| Du willst …                                             | Schreibweise                                           |
| ------------------------------------------------------- | ------------------------------------------------------ |
| Einen Wert verwenden (Komponente, Funktion, Variable).  | `import Name from '…'` oder `import { name } from '…'` |
| Eine Datei nur einbinden (z.B. CSS)                     | `import '…'`                                           |

{% hint style="info" %}
`from` brauchst du also immer dann, wenn du aus der anderen Datei **etwas übernehmen** willst. Vor `from` steht dann der Name, unter dem der Wert in deiner Datei verfügbar ist.
{% endhint %}

### Bilder importieren

Bilder importierst du **mit** `from`. &#x20;

```jsx
import logo from './assets/logo.png';
```

In `logo` steht dann die Adresse des Bildes, die du in `<img src={logo} />` verwenden kannst.
