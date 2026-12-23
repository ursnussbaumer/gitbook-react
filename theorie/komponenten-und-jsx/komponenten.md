# Komponenten erstellen

Eine **Komponente** ist eine JavaScript-Funktion, die JSX zurückgibt.

```jsx
function Greeting() {
  return <h2>Willkommen im Kurs!</h2>;
}
```

{% hint style="warning" %}
Der Name einer Komponente muss mit einem **Grossbuchstaben** beginnen: `Greeting`, nicht `greeting`. Nur so erkennt React, dass es sich um eine Komponente und nicht um ein HTML-Element handelt.
{% endhint %}

## Komponenten verwenden

Eine Komponente verwendest du in JSX wie ein HTML-Element. Du kannst sie beliebig oft einsetzen:

```jsx
function App() {
  return (
    <main>
      <Greeting />
      <Greeting />
    </main>
  );
}
```

## Komponenten in eigene Dateien auslagern

Jede Komponente kommt üblicherweise in eine eigene Datei, die gleich heisst wie die Komponente. Komponenten sammelt man im Ordner `src/components`.

{% code title="src/components/Greeting.jsx" %}
```jsx
function Greeting() {
  return <h2>Willkommen im Kurs!</h2>;
}

export default Greeting;
```
{% endcode %}

{% code title="src/App.jsx" %}
```jsx
import Greeting from './components/Greeting.jsx';

function App() {
  return (
    <main>
      <Greeting />
    </main>
  );
}

export default App;
```
{% endcode %}

## Komponenten-Baum

Komponenten können andere Komponenten enthalten. So entsteht – ähnlich wie beim DOM – ein **Baum**. Die oberste Komponente ist `App`.

```
App
├── Header
├── ExpenseList
│   ├── ExpenseCard
│   └── ExpenseCard
└── Footer
```

## Komponenten stylen

Normale CSS-Dateien kannst du direkt in eine Komponente importieren. Die Klassen vergibst du mit `className`.

{% code title="src/components/Greeting.jsx" %}
```jsx
import './Greeting.css';

function Greeting() {
  return <h2 className="greeting">Willkommen im Kurs!</h2>;
}
```
{% endcode %}

{% code title="src/components/Greeting.css" %}
```css
.greeting {
  color: magenta;
}
```
{% endcode %}

{% hint style="danger" %}
Achtung: Eine importierte CSS-Datei gilt für die **ganze** App, nicht nur für die Komponente. Verwende deshalb eindeutige Klassennamen.
{% endhint %}
