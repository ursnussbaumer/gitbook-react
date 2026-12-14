# Arrow Functions vs klassische Funktionen

Du kennst die Syntax von Arrow Functions bereits. Jetzt geht es darum, wann welche Form sinnvoll ist. Arrow Functions sind nicht einfach eine Kurzschreibweise: **Sie verhalten sich in einigen Punkten grundlegend anders als klassische Funktionen.**

## Unterschied 1: Die Bindung von this

Bei **klassischen Funktionen** hängt `this` davon ab, _wie_ die Funktion aufgerufen wird. Wird sie als Methode eines Objekts aufgerufen, zeigt `this` auf dieses Objekt. Eine **Arrow Function** hingegen hat kein eigenes `this`. Sie übernimmt es lexikalisch von der Umgebung, in der sie _definiert_ wurde. Das ist praktisch für Funktionen innerhalb von Methoden, aber ungeeignet als Objektmethode selbst.

```javascript
const counter = {
  count: 0,
  // Classic function: this is the object counter
  incrementClassic: function () {
    this.count++;
    return this.count;
  },
  // Arrow function: this comes from the surrounding scope, not from counter
  incrementArrow: () => {
    return this.count; // this is NOT counter here
  },
  // Arrow function inside a method keeps this of the method
  incrementLater() {
    [1, 2, 3].forEach(() => {
      this.count++; // works: this is counter
    });
    return this.count;
  }
};

console.log(counter.incrementClassic()); // 1
console.log(counter.incrementLater());   // 4
```

{% hint style="info" %}
Verwende Arrow Functions nicht als Objektmethoden und nicht als Event-Handler, wenn du `this` auf das Objekt bzw. Element brauchst. Dort bekommst du das `this` der Umgebung, im Modul-Scope ist das meist `undefined`.
{% endhint %}

## Unterschied 2: Hoisting

Eine **Function Declaration** (`function name() { … }`) wird bei Ausführung des Programms samt Funktionskörper nach oben gezogen (_Hoisting_): **Die Funktion kann deshalb vor ihrer Definition aufgerufen werden**. Arrow Functions sind immer Ausdrücke, meist einer Variablen zugewiesen oder direkt als Argument übergeben. Bei `const` oder `let` gilt die _Temporal Dead Zone_: **Ein Zugriff vor der Zeile mit der Zuweisung löst einen `ReferenceError` aus**.

```javascript
console.log(square(4)); // 16 - declaration is hoisted

function square(x) {
  return x * x;
}

try {
  console.log(double(4));
} catch (err) {
  console.log(err.name); // ReferenceError - const is not usable yet
}

const double = (x) => x * 2;
```

Dasselbe gilt für eine **Function Expression**, also eine klassische Funktion, die einer Variablen zugewiesen wird: `const formatTemp = function (c) { … };`. Gehoistet wird nur die Variable, nicht die Funktion. Mit `const` oder `let` löst ein Aufruf vor dieser Zeile einen `ReferenceError` aus. Mit `var` existiert die Variable zwar schon, hat aber noch den Wert `undefined` – der Aufruf scheitert mit einem `TypeError` («… is not a function»).

```javascript
try {
  formatTemp(18);
} catch (err) {
  console.log(err.name); // ReferenceError - const is not usable yet
}

const formatTemp = function (c) {
  return `${c} °C`;
};

try {
  formatWind(12);
} catch (err) {
  console.log(err.name, err.message); // TypeError formatWind is not a function
}

var formatWind = function (kmh) {
  return `${kmh} km/h`;
};
```

## Unterschiede im Überblick

| Merkmal               | Klassische Funktion                                | Arrow Function                                      |
| --------------------- | -------------------------------------------------- | --------------------------------------------------- |
| `this`                | Abhängig vom Aufruf                                | Lexikalisch von der Umgebung geerbt                 |
| Hoisting              | Declaration: vollständig gehoistet                 | Nicht nutzbar vor der Zuweisung (`const`)           |
| `arguments`-Objekt    | Vorhanden                                          | Nicht vorhanden (Rest-Parameter `...args` nutzen)   |
| Konstruktor mit `new` | Möglich                                            | Nicht möglich (`TypeError`)                         |
| Typischer Einsatz     | Objektmethoden, Konstruktoren, benannte Funktionen | Kurze Funktionen, Callbacks, Funktionen in Methoden |

{% hint style="info" %}
**Faustregel:** Arrow Function für kurze, anonyme Hilfsfunktionen und Callbacks. Klassische Funktion verwendest du für Objektmethoden, Konstruktoren und überall, wo du ein eigenes `this` oder `arguments` brauchst.

* Brauche ich ein eigenes `this`? Dann klassische Funktion bzw. Methodenschreibweise.
* Soll die Funktion vor ihrer Definition aufrufbar sein? Dann Function Declaration.
* Ist es ein kurzer Ausdruck, der z. B. an eine andere Funktion übergeben wird? Dann Arrow Function.
{% endhint %}

## Übungsaufgaben

### Übung 1

{% tabs %}
{% tab title="Aufgabe" %}
Was wird in der Console ausgegeben? Begründe deine Antwort.

```javascript
console.log(typeof greet); 
const greet = () => 'Hi'
```
{% endtab %}

{% tab title="Lösung" %}
Es wird ein **ReferenceError** verursacht.&#x20;

```
ReferenceError: Cannot access 'greet' before initialization
```

Variablen, die mit `const` oder `let` deklariert werden, werden zwar gehoistet, aber nicht initialisiert. Bis zur Initialisierung befinden sie sich in der sogenannten **Temporal Dead Zone (TDZ)**. Innerhalb dieser Zone ist kein Zugriff auf die Variable erlaubt, auch nicht mit dem Operator `typeof`.
{% endtab %}
{% endtabs %}

### Übung 2

{% tabs %}
{% tab title="Aufgabe" %}
Ein Objekt `user` hat die Eigenschaft `name: 'Mara'` und eine Methode `sayName()`, die `this.name` ausgeben soll.&#x20;

Welche Funktionsform wählst du und warum? Schreibe die Methode.
{% endtab %}

{% tab title="Lösung" %}
Wähle eine klassische Funktion, keine Arrow Function. Hier in der **Methodenschreibweise** `sayName() { … }`, der Kurzform von `sayName: function () { … }`. Bezüglich `this` verhält sie sich genau gleich wie eine klassische Funktion:&#x20;

```javascript
const user = {
    name: 'Mara',
    sayName() {
        console.log(this.name);
    }
};
user.sayName(); // Mara
```

**Begründung:** Bei einer klassischen Funktion wird `this` durch die Art des Aufrufs bestimmt. Bei `user.sayName()` verweist `this` auf das Objekt `user` (eine Arrow Function besitzt kein eigenes `this`, sondern übernimmt es aus ihrem umgebenden Gültigkeitsbereich). Die klassische Funktion ist hier die richtige Wahl, da `this.name` beim Aufruf über `user` auf die Eigenschaft `name` des Objekts zugreift und somit `"Mara"` ausgegeben wird.
{% endtab %}
{% endtabs %}
