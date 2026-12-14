# JSX

JSX sieht aus wie HTML, ist aber JavaScript. Vite übersetzt JSX beim Ausführen automatisch in normale JavaScript-Funktionsaufrufe.

```jsx
const element = <h1 className="titel">Hallo React</h1>;
```

## JavaScript in JSX: geschweifte Klammern

Innerhalb von JSX kannst du mit `{ }` jeden JavaScript-**Ausdruck** einfügen: Variablen, Berechnungen, Funktionsaufrufe.

```jsx
const name = "Lea";
const jahr = 2026;

return (
  <p>
    Hallo {name}, du wirst dieses Jahr {jahr - 2010} Jahre alt.
    Heute ist {new Date().toLocaleDateString('de-CH')}.
  </p>
);
```

{% hint style="warning" %}
In `{ }` darf nur ein **Ausdruck** stehen, also etwas, das einen Wert ergibt. Anweisungen wie `if` oder `for` funktionieren dort nicht. Wie man trotzdem Bedingungen und Listen darstellt, lernst du in den Kapiteln *State und Listen* sowie *Bedingtes Rendern*.
{% endhint %}

## Die JSX-Regeln

JSX ist strenger als HTML. Diese vier Regeln musst du kennen:

### 1. Nur ein äusseres Element

Eine Komponente darf nur **ein** Element zurückgeben. Brauchst du mehrere, packst du sie in ein `div` oder in ein leeres **Fragment** `<> </>`:

```jsx
return (
  <>
    <h1>Titel</h1>
    <p>Text</p>
  </>
);
```

### 2. Alle Tags schliessen

Auch Elemente ohne Inhalt müssen geschlossen werden: `<img />`, `<br />`, `<input />`.

### 3. className statt class

`class` ist in JavaScript ein reserviertes Wort. In JSX schreibst du deshalb `className`:

```jsx
<p className="hinweis">Achtung!</p>
```

### 4. camelCase für Attribute

Attribute mit Bindestrich oder Events werden in camelCase geschrieben, z.B. `onClick` statt `onclick` oder `htmlFor` statt `for`.

## Kommentare

Kommentare in JSX stehen in geschweiften Klammern:

```jsx
{/* Das ist ein Kommentar */}
```
