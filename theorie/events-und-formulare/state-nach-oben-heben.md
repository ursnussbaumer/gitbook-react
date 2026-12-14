# State nach oben heben

Props fliessen nur von oben nach unten. Was aber, wenn eine **Kindkomponente** (z.B. ein Formular) etwas in der Liste der **Elternkomponente** ändern soll?

## Die Lösung: Funktionen als Props

1. Der State liegt in der **gemeinsamen Elternkomponente** (meist `App`).
2. Die Elternkomponente schreibt eine Funktion, die den State ändert.
3. Diese Funktion gibt sie als Prop an das Kind weiter.
4. Das Kind ruft die Funktion auf, wenn etwas passiert.

```
           App  (State: expenses)
          /    \
  onAdd ↓        ↓ expenses
ExpenseForm    ExpenseList
```

## Beispiel

{% code title="App.jsx" %}
```jsx
function App() {
  const [expenses, setExpenses] = useState([]);

  function addExpense(expense) {
    setExpenses([...expenses, expense]);
  }

  return (
    <>
      <ExpenseForm onAdd={addExpense} />
      <ExpenseList expenses={expenses} />
    </>
  );
}
```
{% endcode %}

{% code title="ExpenseForm.jsx" %}
```jsx
function ExpenseForm({ onAdd }) {
  const [title, setTitle] = useState('');

  function handleSubmit(event) {
    event.preventDefault();
    onAdd({ id: Date.now(), title: title });  // Funktion der Elternkomponente aufrufen
    setTitle('');
  }

  return (
    <form onSubmit={handleSubmit}>
      <input value={title} onChange={(e) => setTitle(e.target.value)} />
      <button type="submit">Hinzufügen</button>
    </form>
  );
}
```
{% endcode %}

Das Formular weiss nicht, **wo** die Ausgaben gespeichert werden. Es meldet nur: «Hier ist eine neue Ausgabe.» Die Liste bekommt die aktualisierten Daten automatisch über Props.

{% hint style="info" %}
**Faustregel:** Lege den State in die **unterste** Komponente, die ihn mit allen Komponenten teilt, die ihn brauchen.
{% endhint %}
