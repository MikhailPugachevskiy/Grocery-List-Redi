# Kapitel 08 – Fehler und Debugging

Beim Prework sind einige Fehler passiert. Dieses Kapitel erklärt jeden Fehler und wie man ihn findet.

* * *

## Die Fehler aus dem Prework

| Nr. | Datei | Fehler | Richtig |
| --- | ----- | ------ | ------- |
| 1 | `app.js` | `alert.textContent = "empty value"` | `alert.textContent = text` |
| 2 | `app.js` | `` `alert - ${action} ` `` (Leerzeichen) | `` `alert-${action}` `` |
| 3 | `app.js` | `` `alert - $(action)` `` (runde Klammern) | `` `alert-${action}` `` |
| 4 | `app.js` | `editElement.innterHTML` | `editElement.innerHTML` |
| 5 | `app.js` | `querySelectorAll()(".grocery-item")` | `querySelectorAll(".grocery-item")` |
| 6 | `app.js` | `submitNtm.textContent` | `submitBtn.textContent` |
| 7 | `app.js` | `removeFromLocal` und Aufruf auskommentiert | `removeFromLocalStorage` und Aufruf aktiv |
| 8 | `index.html` | `css-all.min.css` | `css/all.min.css` |

* * *

## Was die Fehler bewirken

### Fehler 1: falscher Text im Alert

Es kommt **keine Fehlermeldung**, aber die App zeigt immer "empty value" an, egal was passiert. Solche Fehler heißen **logische Fehler**: Der Code läuft, tut aber nicht das Richtige.

### Fehler 2 und 3: Klassennamen

- Mit `alert - success ` (Leerzeichen) wirft der Browser einen Fehler:
  `InvalidCharacterError: The token provided contains HTML space characters`.
  Da `displayAlert` mitten in `addItem` aufgerufen wird, bricht der Rest von `addItem` danach ab. Der Eintrag wird dann nicht gespeichert.
- Mit `$(action)` statt `${action}` gibt es keinen Fehler. Der Text wird einfach wörtlich als `"alert - $(action)"` genommen, die Klasse wird nie entfernt und passt zu keiner CSS-Regel.

### Fehler 4: Tippfehler `innterHTML`

**Kein Fehler im Browser!** JavaScript erlaubt es, jedem Objekt eine neue Eigenschaft zu geben. `innterHTML` wird einfach als neue, nutzlose Eigenschaft angelegt. Der Titel auf der Seite ändert sich beim Bearbeiten aber nicht. Das ist ein typischer **stiller Fehler**, den man nur durch genaues Hinsehen oder durch Testen findet.

### Fehler 5: `querySelectorAll()(...)`

Die Klammern sind falsch gesetzt. Es wird zuerst `querySelectorAll()` ohne Argument aufgerufen. Das ergibt:

```
TypeError: Failed to execute 'querySelectorAll' on 'Document':
1 argument required, but only 0 present.
```

### Fehler 6: `submitNtm`

Die Variable `submitNtm` gibt es nicht. Ergebnis:

```
ReferenceError: submitNtm is not defined
```

`setBackToDefault` wird fast überall aufgerufen, der Fehler tritt also nach jedem Hinzufügen auf.

### Fehler 7: Löschen im Speicher

Der Eintrag verschwindet von der Seite, bleibt aber im `localStorage`. Nach dem Neuladen holt `setupItems` ihn zurück. Wird nur der Aufruf aktiviert, aber die Funktion heißt noch anders, erscheint:

```
ReferenceError: removeFromLocalStorage is not defined
```

### Fehler 8: Pfad zu Font Awesome

Der Browser findet die Datei nicht. Im Reiter **Network** steht die Anfrage dann mit Status **404**. Folge: Die Icons bei Edit und Delete fehlen.

* * *

## Fehlerarten im Überblick

| Art | Beispiel | Wie sichtbar? |
| --- | -------- | ------------- |
| **Syntaxfehler** | fehlende Klammer | Skript läuft gar nicht, rote Meldung in der Konsole |
| **Laufzeitfehler** | `ReferenceError`, `TypeError` | Meldung in der Konsole beim Ausführen |
| **Logischer Fehler** | falscher Text, falscher Name | keine Meldung, falsches Verhalten |

* * *

## Debugging-Werkzeuge

### Browser-Entwicklertools (`F12`)

| Reiter | Wofür |
| ------ | ----- |
| **Console** | Fehlermeldungen lesen, Befehle ausprobieren |
| **Elements** | das aktuelle DOM ansehen: Wurde das Element erzeugt? Welche Klassen hat es? |
| **Network** | Wurden alle Dateien geladen? 404 bedeutet falscher Pfad |
| **Application** | `localStorage` ansehen und löschen |

### `console.log`

```js
console.log(value);
console.log(items);
```

Gibt Werte in der Konsole aus. So kann man prüfen, ob eine Variable den erwarteten Inhalt hat.

### Der Stack-Trace

Eine Fehlermeldung nennt die Datei und die Zeile, zum Beispiel `app.js:112`. Ein Klick darauf öffnet die Stelle im Code.

* * *

## Vorgehen bei Fehlern

1. **Konsole öffnen** und die erste rote Meldung lesen. Oft folgen weitere Fehler als Folge des ersten.
2. **Zeile anschauen**, auf die die Meldung zeigt.
3. **Tippfehler prüfen**: Groß-/Kleinschreibung, Klammern, Backticks.
4. Bei stillen Fehlern: mit `console.log` prüfen, was wirklich in den Variablen steht.
5. **Vergleichen**: den eigenen Code mit der Lösung des Tutorials vergleichen (zum Beispiel mit einem Diff-Tool oder in GitHub Desktop).
6. Nach jeder Änderung **sofort testen**, nicht erst am Schluss.

* * *

## Testliste für Grocery Bud

- [ ] Item hinzufügen: erscheint es, kommt ein grüner Alert, wird das Feld geleert?
- [ ] Leere Eingabe: kommt ein roter Alert?
- [ ] Item bearbeiten: ändert sich der Titel, wird der Button wieder "submit"?
- [ ] Item löschen: verschwindet es und bleibt weg nach `F5`?
- [ ] Letztes Item löschen: verschwindet der Container?
- [ ] "clear items": ist alles weg, auch nach `F5`?
- [ ] Seite neu laden: sind alle Items wieder da?
- [ ] Icons sichtbar?
