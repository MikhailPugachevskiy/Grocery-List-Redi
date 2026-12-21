# Grocery Bud – Lernmaterialien

Diese Dokumente erklären das Projekt **Grocery Bud** (Einkaufsliste mit vanilla JavaScript) Schritt für Schritt auf Deutsch. Sie sind als Lernhilfe gedacht.

Das Projekt ist ein Code-Along nach dem Tutorial von John Smilga (Coding Addict). Alle Code-Beispiele stammen aus der fertigen, funktionierenden Version dieses Projekts.

* * *

## Inhaltsverzeichnis

| Kapitel | Thema | Kernfrage |
| ------- | ----- | --------- |
| [00](00-projektueberblick.md) | Projektüberblick | Was macht die App und wie hängen die Dateien zusammen? |
| [01](01-html-struktur.md) | HTML-Struktur | Warum ist die Seite so aufgebaut? |
| [02](02-css-aufbau.md) | CSS-Aufbau | Wie funktionieren Variablen, Flexbox und die Klassen für Alerts und Container? |
| [03](03-javascript-grundgeruest.md) | JavaScript-Grundgerüst | Wie werden Elemente ausgewählt und Events verbunden? |
| [04](04-items-hinzufuegen.md) | Items hinzufügen | Wie entsteht ein Listeneintrag im DOM? |
| [05](05-bearbeiten-loeschen-leeren.md) | Bearbeiten, Löschen, Leeren | Wie finde ich das richtige Element und wie ändere ich es? |
| [06](06-alerts.md) | Alerts | Wie funktionieren Hinweismeldungen mit `setTimeout`? |
| [07](07-localstorage.md) | localStorage | Wie bleibt die Liste nach einem Neuladen erhalten? |
| [08](08-fehler-und-debugging.md) | Fehler und Debugging | Welche Fehler sind passiert und wie findet man sie? |
| [09](09-fragen-und-antworten.md) | Fragen und Antworten | Was könnte mich jemand fragen? |

* * *

## Empfohlene Reihenfolge

1. Kapitel 00 bis 02 lesen, um Struktur und Aussehen zu verstehen.
2. Kapitel 03 bis 07 lesen und den Code dabei parallel in `app.js` anschauen.
3. Kapitel 08 durcharbeiten (hier stehen die echten Fehler aus dem Prework).
4. Kapitel 09 laut beantworten, ohne nachzuschauen.

* * *

## Die wichtigsten Begriffe in einem Satz

- **DOM**: Die Baumstruktur der Seite, die JavaScript lesen und verändern kann.
- **Event Listener**: Eine Funktion, die ausgeführt wird, wenn etwas passiert (Klick, Absenden, Seite geladen).
- **`localStorage`**: Ein kleiner Speicher im Browser, der Text dauerhaft behält, auch nach dem Schließen der Seite.
- **JSON**: Textformat, mit dem man Arrays und Objekte als String speichern kann.
- **State**: Der aktuelle Zustand der App, hier `editFlag`, `editID` und `editElement`.
