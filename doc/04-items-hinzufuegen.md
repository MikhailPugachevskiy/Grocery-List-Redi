# Kapitel 04 – Items hinzufügen

## Die Funktion `addItem`

```js
function addItem(e) {
    e.preventDefault();
    const value = grocery.value;

    const id = new Date().getTime().toString();
    if (value && !editFlag) {
        createListItem(id, value)
        displayAlert("item added to the list", "success");
        container.classList.add("show-container");
        addToLocalStorage(id, value);
        setBackToDefault();
    } else if (value && editFlag) {
        editElement.innerHTML = value;
        displayAlert("value changed", "success");
        editLocalStorage(editID, value);
        setBackToDefault();
    } else {
        displayAlert("please enter value", "danger");
    }
}
```

* * *

## Ablauf als Diagramm

```mermaid
flowchart TD
    A["Formular wird abgeschickt"] --> B["e.preventDefault"]
    B --> C{"Ist ein Wert eingegeben?"}
    C -- "nein" --> D["Alert: please enter value"]
    C -- "ja" --> E{"Ist editFlag true?"}
    E -- "nein" --> F["Neues Item: erstellen, anzeigen, speichern"]
    E -- "ja" --> G["Titel ändern und localStorage aktualisieren"]
```

* * *

## Zeile für Zeile

### `e.preventDefault()`

Ein Formular lädt beim Absenden standardmäßig die Seite neu. Das wollen wir nicht, denn dann wäre alles weg, was JavaScript gerade gemacht hat. `preventDefault()` verhindert dieses Standardverhalten.

### `const value = grocery.value`

Liest den aktuellen Text aus dem Eingabefeld.

### `const id = new Date().getTime().toString()`

- `getTime()` liefert die Millisekunden seit dem 1.1.1970, zum Beispiel `1734700000000`.
- `toString()` macht daraus einen Text.
- Das ergibt eine **eindeutige ID** für jeden Eintrag (solange nicht zwei Einträge in derselben Millisekunde entstehen). Mit dieser ID finden wir den Eintrag später zum Löschen oder Bearbeiten wieder.

### `if (value && !editFlag)`

`value` ist ein String. Ein **leerer String ist "falsy"**, ein String mit Inhalt ist "truthy". Die Bedingung bedeutet also: "Es wurde etwas eingegeben **und** wir sind nicht im Bearbeiten-Modus."

### Die drei Zweige

| Bedingung | Bedeutung | Ergebnis |
| --------- | --------- | -------- |
| `value && !editFlag` | neuer Eintrag | erstellen, speichern, Alert grün |
| `value && editFlag` | Eintrag wurde bearbeitet | Text ändern, Speicher aktualisieren, Alert grün |
| sonst | leere Eingabe | Alert rot |

* * *

## Die Funktion `createListItem`

Sie erzeugt das HTML für **einen** Eintrag. Sie wird an zwei Stellen gebraucht: beim Hinzufügen und beim Laden der Seite (`setupItems`). Darum ist sie eine eigene Funktion und wird nicht doppelt geschrieben (**DRY**: Don't Repeat Yourself).

```js
function createListItem(id, value) {
    const element = document.createElement('article');
    element.classList.add("grocery-item");
    const attr = document.createAttribute("data-id");
    attr.value = id;
    element.setAttributeNode(attr);
    element.innerHTML = `<p class="title">${value}</p>
        <div class="btn-container">
            <button type="button" class="edit-btn"><i class="fas fa-edit"></i></button>
            <button type="button" class="delete-btn"><i class="fas fa-trash"></i></button>
        </div>`;
    const deleteBtn = element.querySelector(".delete-btn");
    const editBtn = element.querySelector(".edit-btn");
    deleteBtn.addEventListener("click", deleteItem);
    editBtn.addEventListener("click", editItem);
    list.appendChild(element);
}
```

| Schritt | Erklärung |
| ------- | --------- |
| `createElement('article')` | Erzeugt ein neues Element im Speicher, noch nicht auf der Seite. |
| `classList.add("grocery-item")` | Fügt die CSS-Klasse hinzu, damit das Styling greift. |
| `createAttribute` und `setAttributeNode` | Setzt `data-id="..."`. Kürzer geht es mit `element.dataset.id = id`. |
| ``innerHTML = `...` `` | Füllt das Element mit HTML aus einem **Template-String** (Backticks, `${...}` fügt Variablen ein). |
| `element.querySelector(...)` | Sucht die Buttons **innerhalb** dieses einen Elements. |
| `addEventListener` | Verbindet die Buttons mit den Funktionen. |
| `list.appendChild(element)` | Hängt das fertige Element in die Seite ein. Jetzt erst ist es sichtbar. |

### Warum werden die Listener hier gesetzt?

Die Buttons existieren beim Start der Seite noch nicht. Sie werden erst **später** erzeugt. Deshalb kann man die Listener nicht oben bei den anderen setzen, sondern direkt nach dem Erzeugen der Buttons.

Eine Alternative ist **Event Delegation**: ein einziger Listener auf der Liste, der prüft, welcher Button geklickt wurde.

* * *

## `container.classList.add("show-container")`

Macht die Liste samt "clear items"-Button sichtbar (siehe `visibility` in Kapitel 02). Bei jedem Hinzufügen wird die Klasse gesetzt. Doppeltes Hinzufügen schadet nicht, denn `classList.add` fügt eine Klasse nie zweimal hinzu.

* * *

## Verbesserungsideen (nicht im Tutorial)

- `grocery.value.trim()` verwenden, damit Eingaben nur aus Leerzeichen als leer gelten.
- `innerHTML` mit Nutzereingaben ist ein Sicherheitsrisiko (**XSS**): Gibt jemand `<img src=x onerror=...>` ein, würde das als HTML ausgeführt. Sicherer ist es, den Titel mit `textContent` zu setzen.
- Doppelte Einträge verhindern.
