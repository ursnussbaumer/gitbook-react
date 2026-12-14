# Callbacks

Funktionen sind in JavaScript Werte. Das heisst, man kann sie wie Zahlen oder Texte in Variablen ablegen, in Objekten speichern und anderen Funktionen übergeben.

```javascript
const greet = (name) => `Hello, ${name}!`;

// function stored in an object
const tools = { greet: greet };

// function stored in an array
const list = [greet, (n) => n.toUpperCase()];

console.log(tools.greet('Anna'));   // Hello, Anna!
console.log(list[1]('anna'));       // ANNA
```

## Funktionen als Argument übergeben

Eine Funktion, die eine andere Funktion als Argument erhält (oder zurückgibt), heisst _**Higher-Order Function**_. Die übergebene Funktion nennt man _**Callback.**_&#x20;

Die aufgerufene Funktion ruft die Callback-Funktion auf, wenn sie es für richtig hält (sie "ruft zurück").

```javascript
const repeat = (times, action) => {
  for (let i = 0; i < times; i++) {
    action(i);
  }
};

repeat(3, (i) => console.log(`Round ${i + 1}`));
// Round 1
// Round 2
// Round 3
```

Die Higher-Order Funktion (`repeat`) entscheidet, _wann_ der Callback (`action`) aufgerufen wird und mit welchem Argument. Der Aufrufer bestimmt mit dem Parameter `times`, _wie oft_, und mit dem Callback, _was_ passiert.&#x20;

⛔️**Achtung:** Immer die **Referenz** übergeben, nicht die Funktion aufrufen:&#x20;

* Bei `repeat(3, log)` wird die Funktion selbst übergeben (als Referenz).&#x20;
* Bei `repeat(3, log())` hingegen wird `log` sofort aufgerufen und nur deren Rückgabewert (oft `undefined`) übergeben.

```javascript
const log = (i) => console.log('Step', i);
repeat(2, log);    // correct: passes the function
repeat(2, log());  // wrong: calls log() immediately (prints "Step undefined"),
                   // then passes its return value undefined
                   // -> TypeError: action is not a function
```

{% hint style="info" %}
**Beachte:** Auch die in React wichtigen Array-Methoden `map` , `filter` , `sort` und `reduce`, die wir später anschauen,  sind nichts anderes als Higher-Order Functions mit Callbacks.
{% endhint %}

## Übungsaufgaben

### Übung 1

{% tabs %}
{% tab title="Aufgabe" %}
Verwende die Funktion `repeat` von oben und rufe sie so auf, dass dreimal `Hallo` in der Console ausgegeben wird. Übergib den Callback als Arrow Function.
{% endtab %}

{% tab title="Lösung" %}
```javascript
repeat(3, () => console.log('Hallo'));
```

Der Callback braucht den Parameter `i` nicht, deshalb bleiben die Klammern leer.
{% endtab %}
{% endtabs %}

### Übung 2

{% tabs %}
{% tab title="Aufgabe" %}
Schreibe eine Higher-Order Function `applyTwice(fn, value)`, die den Callback `fn` zweimal hintereinander auf `value` anwendet und das Ergebnis zurückgibt.

Was ergibt `applyTwice((x) => x + 3, 1)`?
{% endtab %}

{% tab title="Lösung" %}
```javascript
const applyTwice = (fn, value) => fn(fn(value));

console.log(applyTwice((x) => x + 3, 1));       // 7
console.log(applyTwice((s) => s + '!', 'Hallo')); // Hallo!!
```

Zuerst wird `fn(1)` berechnet (= 4), dann `fn(4)` (= 7).
{% endtab %}
{% endtabs %}

### Übung 3: Callbacks in React

In React übergibst du Event-Handler als Callbacks an Elemente wie `<button>`. React ruft sie auf, sobald der Event eintritt.

{% tabs %}
{% tab title="Aufgabe" %}
Der folgende Button soll beim Klicken `Geklickt!` in der Console ausgeben. Stattdessen erscheint die Meldung schon beim Anzeigen der Seite, und ein Klick bewirkt gar nichts. Finde und korrigiere den Fehler.

```jsx
function handleClick() {
  console.log('Geklickt!');
}

<button onClick={handleClick()}>Klick mich</button>
```
{% endtab %}

{% tab title="Lösung" %}
Mit `handleClick()` wird die Funktion **sofort beim Anzeigen** aufgerufen. An `onClick` wird nur ihr Rückgabewert `undefined` übergeben, der Button hat also keinen Event-Handler. Richtig ist die **Referenz** auf die Funktion:

```jsx
<button onClick={handleClick}>Klick mich</button>
```

Muss der Funktion ein Argument mitgegeben werden, verpackst du den Aufruf in eine Arrow Function:

```jsx
<button onClick={() => handleClick(5)}>Klick mich</button>
```
{% endtab %}
{% endtabs %}
