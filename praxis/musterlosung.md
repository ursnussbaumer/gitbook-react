---
description: Die Musterlösung zur Praxisaufgabe Expense Tracker.
---

# Musterlösung Expense Tracker

{% hint style="warning" %}
Schau dir die Musterlösung erst an, wenn du die Aufgabe selbst gelöst hast oder wirklich nicht mehr weiterkommst. Es gibt viele richtige Lösungen – deine darf anders aussehen!
{% endhint %}

## Aufbau

```
src/
├── categories.js
├── App.jsx
├── App.css
└── components/
    ├── formatChf.js
    ├── Summary.jsx
    ├── TransactionForm.jsx
    ├── FilterBar.jsx
    ├── TransactionList.jsx
    └── TransactionItem.jsx
```

Die Dateien `main.jsx`, `index.css` und `index.html` bleiben wie von Vite erstellt.

## Die wichtigsten Ideen

* **State** liegt in `App`: die Liste der Transaktionen, der gewählte Kategorie-Filter und die Sortierung.
* **Zusammenfassung, Filter und Sortierung** sind abgeleitete Werte. Sie werden bei jedem Rendern aus dem State berechnet.
* **Formular** und **Löschen-Button** melden Änderungen über Funktionen (`onAdd`, `onDelete`) an `App`.
* Der Hinweis «Noch keine Einträge.» wird mit einem frühen `return` in `TransactionList` angezeigt.

## Code

<details>

<summary>src/categories.js</summary>

{% code title="src/categories.js" lineNumbers="true" %}
```javascript
export const CATEGORIES = ['Lohn', 'Essen', 'Wohnen', 'Freizeit', 'Transport', 'Sonstiges']
```
{% endcode %}

</details>

<details>

<summary>src/App.jsx</summary>

{% code title="src/App.jsx" lineNumbers="true" %}
```jsx
import { useState } from 'react'
import TransactionForm from './components/TransactionForm.jsx'
import Summary from './components/Summary.jsx'
import FilterBar from './components/FilterBar.jsx'
import TransactionList from './components/TransactionList.jsx'
import './App.css'

const START_DATA = [
  { id: 1, title: 'Lehrlingslohn', amount: 850, type: 'income', category: 'Lohn', date: '2026-12-01' },
  { id: 2, title: 'Handy-Abo', amount: 29.9, type: 'expense', category: 'Sonstiges', date: '2026-12-03' },
  { id: 3, title: 'Mittagessen', amount: 14.5, type: 'expense', category: 'Essen', date: '2026-12-05' },
]

function App() {
  const [transactions, setTransactions] = useState(START_DATA)
  const [categoryFilter, setCategoryFilter] = useState('Alle')
  const [sortOrder, setSortOrder] = useState('newest')

  function addTransaction(transaction) {
    setTransactions([...transactions, transaction])
  }

  function deleteTransaction(id) {
    setTransactions(transactions.filter((t) => t.id !== id))
  }

  // Abgeleitete Werte: werden bei jedem Rendern neu berechnet, kein eigener State nötig
  const visibleTransactions = transactions
    .filter((t) => categoryFilter === 'Alle' || t.category === categoryFilter)
    .sort((a, b) =>
      sortOrder === 'newest' ? b.date.localeCompare(a.date) : a.date.localeCompare(b.date)
    )

  return (
    <main className="app">
      <h1>Expense Tracker</h1>
      <Summary transactions={transactions} />
      <TransactionForm onAdd={addTransaction} />
      <FilterBar
        category={categoryFilter}
        onCategoryChange={setCategoryFilter}
        sortOrder={sortOrder}
        onSortOrderChange={setSortOrder}
      />
      <TransactionList transactions={visibleTransactions} onDelete={deleteTransaction} />
    </main>
  )
}

export default App
```
{% endcode %}

</details>

<details>

<summary>src/components/Summary.jsx</summary>

{% code title="src/components/Summary.jsx" lineNumbers="true" %}
```jsx
import { formatChf } from './formatChf.js'

function Summary({ transactions }) {
  const income = transactions
    .filter((t) => t.type === 'income')
    .reduce((sum, t) => sum + t.amount, 0)

  const expenses = transactions
    .filter((t) => t.type === 'expense')
    .reduce((sum, t) => sum + t.amount, 0)

  const balance = income - expenses

  return (
    <section className="summary">
      <div className="summary-box">
        <span>Einnahmen</span>
        <strong className="income">{formatChf(income)}</strong>
      </div>
      <div className="summary-box">
        <span>Ausgaben</span>
        <strong className="expense">{formatChf(expenses)}</strong>
      </div>
      <div className="summary-box">
        <span>Saldo</span>
        <strong className={balance >= 0 ? 'income' : 'expense'}>{formatChf(balance)}</strong>
      </div>
    </section>
  )
}

export default Summary
```
{% endcode %}

</details>

<details>

<summary>src/components/TransactionForm.jsx</summary>

{% code title="src/components/TransactionForm.jsx" lineNumbers="true" %}
```jsx
import { useState } from 'react'
import { CATEGORIES } from '../categories.js'

function TransactionForm({ onAdd }) {
  const [title, setTitle] = useState('')
  const [amount, setAmount] = useState('')
  const [type, setType] = useState('expense')
  const [category, setCategory] = useState(CATEGORIES[1])
  const [date, setDate] = useState('')

  function handleSubmit(event) {
    event.preventDefault()

    if (title.trim() === '' || Number(amount) <= 0 || date === '') {
      alert('Bitte Titel, einen Betrag grösser als 0 und ein Datum erfassen.')
      return
    }

    onAdd({
      id: Date.now(),
      title: title.trim(),
      amount: Number(amount),
      type,
      category,
      date,
    })

    // Formular leeren
    setTitle('')
    setAmount('')
    setDate('')
  }

  return (
    <form className="transaction-form" onSubmit={handleSubmit}>
      <input
        type="text"
        placeholder="Titel"
        value={title}
        onChange={(e) => setTitle(e.target.value)}
      />
      <input
        type="number"
        placeholder="Betrag"
        min="0"
        step="0.05"
        value={amount}
        onChange={(e) => setAmount(e.target.value)}
      />
      <select value={type} onChange={(e) => setType(e.target.value)}>
        <option value="expense">Ausgabe</option>
        <option value="income">Einnahme</option>
      </select>
      <select value={category} onChange={(e) => setCategory(e.target.value)}>
        {CATEGORIES.map((c) => (
          <option key={c} value={c}>{c}</option>
        ))}
      </select>
      <input type="date" value={date} onChange={(e) => setDate(e.target.value)} />
      <button type="submit">Hinzufügen</button>
    </form>
  )
}

export default TransactionForm
```
{% endcode %}

</details>

<details>

<summary>src/components/FilterBar.jsx</summary>

{% code title="src/components/FilterBar.jsx" lineNumbers="true" %}
```jsx
import { CATEGORIES } from '../categories.js'

function FilterBar({ category, onCategoryChange, sortOrder, onSortOrderChange }) {
  return (
    <div className="filter-bar">
      <label>
        Kategorie:{' '}
        <select value={category} onChange={(e) => onCategoryChange(e.target.value)}>
          <option value="Alle">Alle</option>
          {CATEGORIES.map((c) => (
            <option key={c} value={c}>{c}</option>
          ))}
        </select>
      </label>
      <label>
        Sortierung:{' '}
        <select value={sortOrder} onChange={(e) => onSortOrderChange(e.target.value)}>
          <option value="newest">Neueste zuerst</option>
          <option value="oldest">Älteste zuerst</option>
        </select>
      </label>
    </div>
  )
}

export default FilterBar
```
{% endcode %}

</details>

<details>

<summary>src/components/TransactionList.jsx</summary>

{% code title="src/components/TransactionList.jsx" lineNumbers="true" %}
```jsx
import TransactionItem from './TransactionItem.jsx'

function TransactionList({ transactions, onDelete }) {
  if (transactions.length === 0) {
    return <p className="empty">Noch keine Einträge.</p>
  }

  return (
    <ul className="transaction-list">
      {transactions.map((t) => (
        <TransactionItem key={t.id} transaction={t} onDelete={onDelete} />
      ))}
    </ul>
  )
}

export default TransactionList
```
{% endcode %}

</details>

<details>

<summary>src/components/TransactionItem.jsx</summary>

{% code title="src/components/TransactionItem.jsx" lineNumbers="true" %}
```jsx
import { formatChf } from './formatChf.js'

function TransactionItem({ transaction, onDelete }) {
  const { id, title, amount, type, category, date } = transaction
  const sign = type === 'income' ? '+' : '−'

  return (
    <li className={`transaction ${type}`}>
      <div>
        <strong>{title}</strong>
        <small>
          {category} · {new Date(date).toLocaleDateString('de-CH')}
        </small>
      </div>
      <span className="amount">
        {sign} {formatChf(amount)}
      </span>
      <button onClick={() => onDelete(id)} aria-label={`${title} löschen`}>
        ✕
      </button>
    </li>
  )
}

export default TransactionItem
```
{% endcode %}

</details>

<details>

<summary>src/components/formatChf.js</summary>

{% code title="src/components/formatChf.js" lineNumbers="true" %}
```javascript
const formatter = new Intl.NumberFormat('de-CH', { style: 'currency', currency: 'CHF' })

export function formatChf(amount) {
  return formatter.format(amount)
}
```
{% endcode %}

</details>

<details>

<summary>src/App.css</summary>

{% code title="src/App.css" lineNumbers="true" %}
```css
.app {
  max-width: 640px;
  margin: 2rem auto;
  padding: 0 1rem;
  font-family: system-ui, sans-serif;
  text-align: left;
}

.summary {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 0.75rem;
  margin-bottom: 1.5rem;
}

.summary-box {
  display: flex;
  flex-direction: column;
  padding: 0.75rem;
  border: 1px solid #ddd;
  border-radius: 8px;
}

.summary .income,
.transaction.income .amount { color: #1a7f37; }

.summary .expense,
.transaction.expense .amount { color: #c62828; }

.transaction-form,
.filter-bar {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin-bottom: 1rem;
}

.transaction-list {
  list-style: none;
  padding: 0;
}

.transaction {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 0.5rem 0.75rem;
  margin-bottom: 0.5rem;
  border-left: 4px solid;
  background: #f6f6f6;
  border-radius: 4px;
}

.transaction.income { border-color: #1a7f37; }
.transaction.expense { border-color: #c62828; }

.transaction div {
  display: flex;
  flex-direction: column;
  flex: 1;
}

.empty {
  color: #777;
  font-style: italic;
}
```
{% endcode %}

</details>

