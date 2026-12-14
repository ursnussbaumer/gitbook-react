# Frontend-Frameworks im Vergleich

React ist nicht die einzige Technologie, mit der man Benutzeroberflächen im Web baut. Die vier bekanntesten sind **React**, **Angular**, **Vue** und **Svelte**. Alle vier setzen auf **Komponenten**, unterscheiden sich aber im Ansatz.

## Vergleichstabelle

|                       | React                          | Angular                                | Vue                                                 | Svelte                                 |
| --------------------- | ------------------------------ | -------------------------------------- | --------------------------------------------------- | -------------------------------------- |
| **Entwickelt von**    | Meta (Facebook)                | Google                                 | Evan You und Community                              | Rich Harris und Community              |
| **Art**               | Bibliothek (nur View)          | Komplettes Framework                   | «Progressives» Framework                            | Compiler mit Framework                 |
| **Sprache**           | JavaScript mit JSX             | TypeScript mit HTML-Templates          | JavaScript mit HTML-Templates                       | JavaScript mit HTML-Templates          |
| **Mitgeliefert**      | Nur die Darstellung            | Routing, Formulare, HTTP-Client, Tests | Kern klein, offizielle Zusatzpakete (Router, Pinia) | Kern klein, SvelteKit für Routing usw. |
| **Lernkurve**         | mittel                         | eher steil                             | eher flach                                          | eher flach                             |
| **Typischer Einsatz** | Sehr breit, grösstes Ökosystem | Grosse Unternehmensanwendungen         | Kleine bis grosse Web-Apps                          | Schnelle, schlanke Web-Apps            |

## Die Ansätze in Kürze

### React

React kümmert sich nur um die Darstellung (die _View_). Die Oberfläche wird mit Komponenten in JSX beschrieben – also HTML-ähnlichem Code direkt im JavaScript. Für alles Weitere (Routing, Datenhaltung) gibt es Bibliotheken aus dem [Ökosystem](okosystem.md).

### Angular

Angular ist ein vollständiges Framework «aus einem Guss». Es verwendet TypeScript und bringt von Haus aus alles mit, was eine grosse Anwendung braucht: Routing, Formulare, HTTP-Zugriff und Test-Werkzeuge. Allerdings gibt es dadurch mehr Konzepte, die man lernen muss, bis man Angular beherrscht.

### Vue

Vue bezeichnet sich als «progressives» Framework. Progressiv bedeutet, dass du das Framework schrittweise an die Grösse und Komplexität deines Projekts anpassen kannst, d.h. man kann klein anfangen und bei Bedarf offizielle Zusatzpakete wie Router oder State-Verwaltung ergänzen. Komponenten werden typischerweise in einer Datei mit HTML-Template, JavaScript und CSS geschrieben (_Single File Component_).

### Svelte

Svelte ist ein Compiler: Der Komponenten-Code wird beim Build in schlankes, reines JavaScript übersetzt. Im Browser läuft also kaum noch «Framework-Code» mit, was Svelte-Apps klein und schnell macht. Für Routing und ganze Anwendungen gibt es SvelteKit.

{% hint style="info" %}
Es gibt kein «bestes» Framework. Wer eines der vier hier vorgestellten gut kennt, findet sich auch in den anderen schnell zurecht – die Grundideen (Komponenten, Props, State) sind überall ähnlich.
{% endhint %}
