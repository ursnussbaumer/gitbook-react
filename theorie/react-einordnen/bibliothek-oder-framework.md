# Bibliothek oder Framework?

Oft hört man «das React-Framework». Streng genommen ist React aber keine Framework, sondern eine **Bibliothek**, oder genauer: Der **View-Layer** einer Anwendung.

## Was ist der Unterschied?

| Bibliothek                                             | Framework                                                      |
| ------------------------------------------------------ | -------------------------------------------------------------- |
| Löst eine bestimmte Aufgabe.                           | Gibt die Struktur der ganzen Anwendung vor.                    |
| **Du** rufst die Bibliothek auf, wenn du sie brauchst. | Das Framework ruft **deinen** Code auf (es hat die Kontrolle). |
| Du wählst die übrigen Werkzeuge selbst.                | Die meisten Werkzeuge sind bereits im Framework eingebaut.     |

## React im Stack

Das Diagramm zeigt, welcher Teil einer typischen Web-App von React abdeckt wird und welche Teile von Zusatzbibliotheken aus dem Ökosystem ergänzt werden.

<div align="left"><figure><img src="../../.gitbook/assets/react-stack.png" alt="Schematisches Stack-Diagramm einer Web-App mit React"><figcaption><p>React ist nur der View-Layer</p></figcaption></figure></div>

## Warum React eine Bibliothek ist

1. **Nur die Darstellung:** React kümmert sich um Komponenten und darum, dass der Browser immer die aktuellen Daten anzeigt. Mehr nicht.
2. **Kein mitgeliefertes Routing:** Wenn deine Web-App mehrere "Seiten" hat, brauchst du für das Routing eine Zusatzbibliothek wie _React Router_.
3. **Keine mitgelieferte globale State-Lösung:** Für Daten, die von mehreren Komponenten gemeinsam genutzt werden, greift man oft zu Bibliotheken wie _Redux_ oder _Zustand_.
4. **Kein Build-Tool, kein Projektgerüst:** Um ein Projekt aufzusetzen, braucht es ein separates Werkzeug wie _Vite_.
5. **Das Ökosystem ergänzt den Rest:** Du stellst dir deinen «Werkzeugkasten» selbst zusammen.

{% hint style="info" %}
Es gibt Frameworks, die auf React aufbauen und die fehlenden Teile mitbringen, z.B. **Next.js** oder **React Router** im Framework-Modus. Die offizielle React-Dokumentation empfiehlt solche Frameworks für grosse Produktions-Apps. Zum Lernen ist ein schlankes Vite-Projekt, wie wir es in diesen Kursunterlagen machen, ideal, weil du so siehst, was React selbst kann.
{% endhint %}
