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
**Faustregel:** Beginnt der import-Pfad mit `./` oder `../`, ist es eine eigene Datei,  sonst ist es ein installiertes Paket.
{% endhint %}
