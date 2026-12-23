# JSX

JSX sieht aus wie HTML, ist aber JavaScript. Vite übersetzt JSX beim Ausführen automatisch in normale JavaScript-Funktionsaufrufe.

```jsx
const element = <h1 className="titel">Hallo React</h1>;
```

## JavaScript in JSX: geschweifte Klammern

Innerhalb von JSX kannst du mit `{ }` jeden JavaScript-**Ausdruck** einfügen: Variablen, Berechnungen, Funktionsaufrufe.

{% code title="App.jsx" %}
```jsx
import './App.css'

function App() 
{
  const titel = 'Hallo Lea!'; 
  const jahr = 2027; 
  
  return (
    <main>
      <h1>{titel}</h1>
      <p>Heute ist der {new Date().toLocaleDateString('de-CH')}.</p>
      <p>Du wirst dieses Jahr {jahr - 2010} Jahre alt.</p>
    </main>
  )
}
export default App
```
{% endcode %}

{% hint style="info" %}
In `{ }` darf nur ein **Ausdruck** stehen, also **etwas, das einen Wert ergibt**. Anweisungen wie `if` oder `for` funktionieren dort nicht. Wie man trotzdem Bedingungen und Listen darstellt, lernst du in den Kapiteln _State und Listen_ sowie _Bedingtes Rendern_.
{% endhint %}

## Die JSX-Regeln

JSX ist strenger als HTML. Diese vier Regeln musst du kennen:

### 1. Nur ein äusseres Element

☝️Eine Komponente darf nur **ein** Element zurückgeben. Brauchst du mehrere, packst du sie in ein `div` , `<main>` (wie im Beispiel oben) oder aber in ein leeres **Fragment** `<> </>`:

```jsx
return (
  <>
    <h1>Titel</h1>
    <p>Text</p>
  </>
);
```

### 2. Alle Tags schliessen

☝️Auch Elemente ohne Inhalt müssen geschlossen werden: `<img />`, `<br />`, `<input />`.

### 3. className und htmlFor

☝️`class` und `for` sind in JavaScript reservierte Wörter (für Klassen bzw. die `for`-Schleife). In JSX heissen die beiden Attribute deshalb `className` und `htmlFor`:

```jsx
<p className="hinweis">Achtung!</p>

<label htmlFor="email">E-Mail</label>
<input id="email" />
```

### 4. camelCase für Attribute

☝️Attribute, die in HTML aus mehreren Wörtern bestehen, werden in JSX in camelCase geschrieben. Das betrifft:

* **Events:** `onClick` statt `onclick`, `onChange` statt `onchange`
* **zusammengesetzte Attribute:** `tabIndex` statt `tabindex`, `maxLength` statt `maxlength`, `readOnly` statt `readonly`

```jsx
<input maxLength={20} readOnly onChange={handleChange} />
```

Ausnahme: Attribute, die mit `aria-` (Barrierefreiheit) oder `data-` (eigene Daten) beginnen, schreibst du wie in HTML mit Bindestrich, z.B. `aria-label` oder `data-id`.

## Kommentare

☝️Kommentare in JSX stehen in geschweiften Klammern:

```jsx
{/* Das ist ein Kommentar */}
```
