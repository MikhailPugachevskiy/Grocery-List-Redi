# Kapitel 00 – Projektüberblick

## Was ist Grocery Bud?

Eine einfache Einkaufslisten-App. Du gibst einen Artikel ein, klickst auf **submit** und er erscheint in der Liste. Du kannst Einträge bearbeiten, einzeln löschen oder die ganze Liste leeren. Die Liste bleibt auch nach einem Neuladen der Seite erhalten.

* * *

## Funktionen

- Artikel hinzufügen
- Artikel bearbeiten (Edit-Icon)
- Artikel löschen (Mülleimer-Icon)
- Alle Artikel löschen (**clear items**)
- Hinweismeldungen (Alerts) bei jeder Aktion
- Dauerhaftes Speichern im Browser mit `localStorage`

* * *

## Dateien

```
.
├── index.html     # Struktur der Seite
├── styles.css     # Aussehen
├── app.js         # Logik
└── fontawesome-free-5.12.0-web/   # Icons (nur css/ und webfonts/ nötig)
```

| Datei | Aufgabe |
| ----- | ------- |
| `index.html` | Legt fest, welche Elemente es gibt (Formular, Eingabefeld, Listenbereich, Buttons). |
| `styles.css` | Legt fest, wie die Elemente aussehen (Farben, Abstände, Hover-Effekte). |
| `app.js` | Legt fest, was passiert, wenn der Nutzer etwas tut. |

Eine Faustregel: **HTML = Inhalt, CSS = Aussehen, JavaScript = Verhalten.**

* * *

## Wie hängt alles zusammen?

```mermaid
flowchart LR
    A["Nutzer gibt Text ein"] --> B["Klick auf submit"]
    B --> C["JavaScript: addItem"]
    C --> D["Neues Element im DOM"]
    C --> E["Eintrag im localStorage"]
    F["Seite wird neu geladen"] --> G["setupItems liest localStorage"]
    G --> D
```

Es gibt also **zwei Orte**, an denen die Liste existiert:

1. **Im DOM**: Das sieht der Nutzer gerade auf der Seite.
2. **Im `localStorage`**: Das bleibt dauerhaft im Browser.

Jede Änderung (hinzufügen, bearbeiten, löschen, leeren) muss **beide** Orte aktualisieren. Genau dort passieren auch die typischen Fehler, zum Beispiel wenn ein gelöschter Eintrag nach dem Neuladen wieder auftaucht (siehe Kapitel 08).

* * *

## Was ich bei diesem Projekt lerne

- Elemente mit JavaScript auswählen und erzeugen (DOM)
- Auf Ereignisse reagieren (Events)
- Daten im Browser speichern (`localStorage`, `JSON`)
- Mit Arrays arbeiten (`forEach`, `filter`, `map`)
- Fehler mit der Browser-Konsole finden
