# Kapitel 09 – Fragen und Antworten

Übungsfragen zum Projekt. Die Antworten sind kurz gehalten und zum **laut Sprechen** gedacht.

* * *

## Zum Projekt

### 1. Kurz erklären, was das Projekt macht.

Grocery Bud ist eine Einkaufsliste. Man kann Artikel hinzufügen, bearbeiten, einzeln löschen oder alle auf einmal leeren. Die Liste wird im `localStorage` des Browsers gespeichert und bleibt nach dem Neuladen erhalten. Es wurde mit HTML, CSS und vanilla JavaScript gebaut, nach einem Code-Along-Tutorial, und anschließend selbst getestet und Fehler behoben.

### 2. Was war der schwierigste Teil?

Ein guter Kandidat ist der Bearbeiten-Modus: Er braucht zusätzlichen Zustand (`editFlag`, `editID`, `editElement`), und `addItem` muss je nach Zustand etwas anderes tun. Auch der `localStorage` muss immer synchron zum DOM bleiben.

### 3. Welche Fehler gab es und wie wurden sie gefunden?

Es gab Tippfehler (`innterHTML`, `submitNtm`), falsche Klammern, einen falschen Klassennamen im Template-String und einen falschen Dateipfad. Es wurde die Konsole und der Network-Tab benutzt und der eigene Code mit der Lösung verglichen. Manche Fehler zeigen keine Meldung (zum Beispiel `innterHTML`), man muss das Verhalten testen.

* * *

## HTML und CSS

### 4. Warum steht das `<script>` am Ende des `<body>`?

Damit das HTML schon geladen ist, wenn das Skript läuft. Sonst würden `querySelector`-Aufrufe `null` liefern.

### 5. Was ist der Unterschied zwischen `id` und `class`?

Eine `id` ist eindeutig und kommt nur einmal pro Seite vor, eine Klasse kann mehrfach verwendet werden. Im CSS: `#id` und `.klasse`.

### 6. Wie funktionieren CSS-Variablen?

Man definiert sie in `:root` mit `--name: wert` und benutzt sie mit `var(--name)`. So ändert man Farben und Abstände an einer Stelle.

### 7. Was macht `flex: 1 0 auto` beim Eingabefeld?

Das Feld darf wachsen (`1`), nicht schrumpfen (`0`) und startet mit seiner natürlichen Größe (`auto`). Es füllt den Platz neben dem Button.

### 8. Was ist der Unterschied zwischen `visibility: hidden` und `display: none`?

Bei `visibility: hidden` ist das Element unsichtbar, nimmt aber weiter Platz ein. Bei `display: none` ist es auch aus dem Layout entfernt.

* * *

## JavaScript

### 9. Was ist das DOM?

Eine Baumstruktur, die der Browser aus dem HTML erzeugt. JavaScript kann damit Elemente finden, ändern, hinzufügen und entfernen.

### 10. Was ist der Unterschied zwischen `querySelector` und `querySelectorAll`?

`querySelector` gibt das erste passende Element zurück (oder `null`), `querySelectorAll` eine `NodeList` mit allen passenden Elementen.

### 11. Warum `e.preventDefault()`?

Ein Formular lädt beim Absenden standardmäßig die Seite neu. `preventDefault()` verhindert das, damit JavaScript die Eingabe selbst verarbeiten kann.

### 12. Warum schreibe ich `addEventListener("submit", addItem)` und nicht `addItem()`?

Mit Klammern würde die Funktion sofort ausgeführt. Ohne Klammern übergebe ich sie als Callback, und der Browser ruft sie auf, wenn das Ereignis eintritt.

### 13. Was ist der Unterschied zwischen `e.target` und `e.currentTarget`?

`target` ist das Element, auf das geklickt wurde (zum Beispiel das Icon), `currentTarget` ist das Element, an dem der Listener hängt (der Button).

### 14. Warum werden die Listener für Edit und Delete in `createListItem` gesetzt?

Die Buttons gibt es beim Start noch nicht. Sie werden erst beim Erzeugen eines Eintrags erstellt, also müssen die Listener direkt danach gesetzt werden. Alternativ könnte man Event Delegation nutzen.

### 15. Wie findet `deleteItem` den richtigen Eintrag?

Über `e.currentTarget.parentElement.parentElement` kommt man vom Button zum `<article>`. Dort steht die ID im Attribut `data-id`, auf das man mit `dataset.id` zugreift.

### 16. Was ist der Unterschied zwischen `let`, `const` und `var`?

`const` kann nicht neu zugewiesen werden, `let` schon. Beide sind blockbezogen. `var` ist funktionsbezogen und wird heute kaum noch genutzt.

### 17. Was ist ein Template-String?

Ein String in Backticks, in den man mit `${...}` Variablen und Ausdrücke einfügt. Er kann auch über mehrere Zeilen gehen.

### 18. Was bedeutet `if (value && !editFlag)`?

`value` ist truthy, wenn der String nicht leer ist, und `!editFlag` ist wahr, wenn man sich nicht im Bearbeiten-Modus befindet. Beides zusammen heißt: Es wurde etwas eingegeben und es ist ein neuer Eintrag.

### 19. Warum kann man Funktionen aufrufen, bevor sie im Code stehen?

Wegen Hoisting. Funktionsdeklarationen werden vor der Ausführung nach oben gezogen.

### 20. Was macht `setTimeout`?

Führt eine Funktion einmal nach einer bestimmten Zeit in Millisekunden aus. Man nutzt es, um den Alert nach einer Sekunde wieder zu entfernen.

* * *

## localStorage

### 21. Was ist `localStorage` und welche Grenzen hat es?

Ein Schlüssel-Wert-Speicher im Browser, der dauerhaft bleibt. Er speichert nur Strings, ist auf etwa 5 MB begrenzt, ist nicht für sensible Daten geeignet und gilt nur für diesen Browser auf diesem Gerät.

### 22. Warum braucht man `JSON.stringify` und `JSON.parse`?

Weil `localStorage` nur Text speichert. Mit `stringify` wandelt man Arrays und Objekte in Text um, mit `parse` wieder zurück.

### 23. Was ist der Unterschied zwischen `localStorage` und `sessionStorage`?

`localStorage` bleibt auch nach dem Schließen des Browsers, `sessionStorage` nur bis der Tab geschlossen wird.

### 24. Was ist der Unterschied zwischen `filter` und `map`?

`filter` gibt nur die Elemente zurück, die eine Bedingung erfüllen (das Array wird kürzer). `map` wandelt jedes Element um (das Array bleibt gleich lang).

### 25. Warum war ein gelöschter Eintrag nach dem Neuladen wieder da?

Weil er nur aus dem DOM entfernt wurde, nicht aus dem `localStorage`. `setupItems` hat ihn beim Laden wieder aufgebaut. Man muss immer beide Orte aktualisieren.

* * *

## Verbesserung und Ausblick

### 26. Was könnte man verbessern?

- Eingabe mit `trim()` prüfen und Duplikate verhindern.
- `textContent` statt `innerHTML` für Nutzereingaben verwenden (Schutz vor XSS).
- `dataset.id` statt `createAttribute` benutzen.
- Ein `<label>` und `aria-label` für Barrierefreiheit ergänzen.
- Event Delegation statt vieler einzelner Listener.
- Den Code in kleinere Module aufteilen.

### 27. Was kommt nach `localStorage`?

Ein Backend mit Datenbank. Dann liegen die Daten auf einem Server, sind von jedem Gerät erreichbar und können von mehreren Nutzern geteilt werden. 
