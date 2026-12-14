# Bibliothek oder Framework?

Oft hört man «das React-Framework». Streng genommen ist React aber eine **Bibliothek** – genauer: der **View-Layer** einer Anwendung.

## Was ist der Unterschied?

| Bibliothek                                            | Framework                                                  |
| ----------------------------------------------------- | ---------------------------------------------------------- |
| Löst eine bestimmte Aufgabe.                           | Gibt die Struktur der ganzen Anwendung vor.                |
| **Du** rufst die Bibliothek auf, wenn du sie brauchst. | Das Framework ruft **deinen** Code auf (es hat die Kontrolle). |
| Du wählst die übrigen Werkzeuge selbst.                | Viele Werkzeuge sind bereits eingebaut.                    |

## React im Stack

Das folgende Diagramm zeigt, welchen Teil einer typischen Web-App React abdeckt – und welche Teile aus dem Ökosystem ergänzt werden.

<div align="left"><figure><img src="../../.gitbook/assets/react-stack.png" alt="Schematisches Stack-Diagramm einer Web-App mit React"><figcaption><p>React ist nur der View-Layer</p></figcaption></figure></div>

## Argumente: Warum React eine Bibliothek ist

1. **Nur die Darstellung:** React kümmert sich um Komponenten und darum, dass der Browser immer die aktuellen Daten anzeigt. Mehr nicht.
2. **Kein mitgeliefertes Routing:** Für mehrere «Seiten» in einer App braucht es eine Zusatzbibliothek wie *React Router*.
3. **Keine mitgelieferte globale State-Lösung:** Für Daten, die viele Komponenten gemeinsam nutzen, greift man oft zu Bibliotheken wie *Redux* oder *Zustand*.
4. **Kein Build-Tool, kein Projektgerüst:** Um ein Projekt aufzusetzen, braucht es ein separates Werkzeug wie *Vite*.
5. **Das Ökosystem ergänzt den Rest:** Du stellst dir deinen «Werkzeugkasten» selbst zusammen.

{% hint style="info" %}
Es gibt Frameworks, die auf React aufbauen und die fehlenden Teile mitbringen, z.B. **Next.js** oder **React Router** im Framework-Modus. Die offizielle React-Dokumentation empfiehlt solche Frameworks für grosse Produktions-Apps. Zum Lernen ist ein schlankes Vite-Projekt ideal, weil du so siehst, was React selbst kann.
{% endhint %}
