---
description: Daten von einer API laden und anzeigen.
---

# Daten laden

Im GitBook «JavaScript» hast du im Kapitel *Asynchrone Programmierung* Daten mit `fetch()` von einer API geladen, z.B. für die *Abfahrtstafel*. In React lädst du Daten in einem `useEffect` und speicherst das Ergebnis im State.

## Drei Zustände

Beim Laden von Daten gibt es immer drei mögliche Zustände, die du dem Benutzer anzeigen solltest:

| Zustand    | Anzeige                            |
| ---------- | ---------------------------------- |
| Lädt …     | «Daten werden geladen …»           |
| Fehler     | Eine verständliche Fehlermeldung   |
| Erfolg     | Die Daten                          |

## Beispiel: Abfahrtstafel

Die Komponente lädt die nächsten Abfahrten einer Haltestelle von [transport.opendata.ch](https://transport.opendata.ch/).

{% code title="src/components/Departures.jsx" lineNumbers="true" %}
```jsx
import { useState, useEffect } from 'react'

function Departures({ station }) {
  const [departures, setDepartures] = useState([])
  const [loading, setLoading] = useState(true)
  const [error, setError] = useState(null)

  useEffect(() => {
    let ignore = false

    async function loadDepartures() {
      setLoading(true)
      setError(null)
      try {
        const url = `https://transport.opendata.ch/v1/stationboard?station=${encodeURIComponent(station)}&limit=8`
        const response = await fetch(url)
        if (!response.ok) {
          throw new Error(`HTTP-Fehler ${response.status}`)
        }
        const data = await response.json()
        if (!ignore) {
          setDepartures(data.stationboard)
        }
      } catch (err) {
        if (!ignore) {
          setError(err.message)
        }
      } finally {
        if (!ignore) {
          setLoading(false)
        }
      }
    }

    loadDepartures()

    return () => {
      ignore = true
    }
  }, [station])

  if (loading) return <p>Abfahrten werden geladen …</p>
  if (error) return <p>Fehler beim Laden: {error}</p>

  return (
    <ul>
      {departures.map((d) => (
        <li key={d.name + d.stop.departure}>
          {new Date(d.stop.departure).toLocaleTimeString('de-CH', {
            hour: '2-digit',
            minute: '2-digit',
          })}{' '}
          {d.category} {d.number} nach {d.to}
        </li>
      ))}
    </ul>
  )
}

export default Departures
```
{% endcode %}

Verwendung: `<Departures station="Luzern" />`

## Was passiert hier?

* **Zeile 40:** Der Effekt hängt von `station` ab. Ändert sich die Haltestelle, werden die Daten neu geladen.
* **Zeile 11:** `useEffect` selbst darf keine `async`-Funktion sein. Deshalb wird darin eine eigene `async`-Funktion definiert und auf Zeile 35 aufgerufen.
* **Zeilen 9 und 37–39:** Die **Aufräumfunktion** (`return () => {...}`) wird ausgeführt, bevor der Effekt erneut läuft. Sie setzt `ignore` auf `true`, damit eine veraltete Antwort (z.B. für die vorherige Haltestelle) den State nicht mehr überschreibt.

## Aufgabe

✅ Baue die Komponente `Departures` in dein Übungsprojekt ein und zeige die Abfahrten deines Lehrorts an.

✅ Ergänze in `App` ein `select`, mit dem man zwischen drei Haltestellen wählen kann. Die gewählte Haltestelle wird als Prop an `Departures` übergeben.

{% tabs %}
{% tab title="⁉️Frage" %}
Weshalb wird beim Wechsel der Haltestelle kurz «Abfahrten werden geladen …» angezeigt?
{% endtab %}

{% tab title="Antwort" %}
Weil sich `station` ändert, läuft der Effekt erneut. Als erstes ruft `loadDepartures()` die Funktion `setLoading(true)` auf. Die Komponente wird neu gerendert und zeigt den Lade-Hinweis, bis die neue Antwort da ist.
{% endtab %}
{% endtabs %}
