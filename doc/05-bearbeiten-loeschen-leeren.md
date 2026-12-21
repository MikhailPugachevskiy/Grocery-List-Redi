# Kapitel 05 – Bearbeiten, Löschen und Leeren

## Das Problem: Welches Element ist gemeint?

Es gibt viele Einträge, aber jeder hat dieselben Buttons. Wenn der Nutzer auf einen Mülleimer klickt, muss JavaScript herausfinden, **zu welchem Eintrag** dieser Button gehört. Dafür nutzen wir das Event-Objekt `e` und die Baumstruktur des DOM.

```
article.grocery-item  (data-id="1734700000000")      ← das wollen wir
├── p.title                                          ← Titel
└── div.btn-container                                ← Eltern-Element des Buttons
    ├── button.edit-btn                              ← hier wurde geklickt
    └── button.delete-btn
```

* * *

## `e.currentTarget` und `e.target`

| | Bedeutung |
| - | --------- |
| `e.target` | das Element, auf das **tatsächlich** geklickt wurde (kann das Icon `<i>` im Button sein) |
| `e.currentTarget` | das Element, an dem der **Listener hängt** (immer der Button) |

Weil in den Buttons ein Icon liegt, wäre `e.target` unzuverlässig. Mit `currentTarget` ist es immer der Button.

* * *

## Löschen: `deleteItem`

```js
function deleteItem(e) {
    const element = e.currentTarget.parentElement.parentElement;
    const id = element.dataset.id;
    list.removeChild(element);
    if (list.children.length === 0) {
        container.classList.remove("show-container");
    }
    displayAlert("item removed", "danger");
    setBackToDefault();
    removeFromLocalStorage(id);
}
```

| Zeile | Erklärung |
| ----- | --------- |
| `e.currentTarget.parentElement.parentElement` | Button, dann `btn-container`, dann `article`. Zwei Ebenen nach oben. |
| `element.dataset.id` | Liest das Attribut `data-id` des Artikels. |
| `list.removeChild(element)` | Entfernt den Eintrag aus der Seite. |
| `list.children.length === 0` | War es der letzte Eintrag? Dann wird der Container wieder versteckt. |
| `setBackToDefault()` | Falls gerade bearbeitet wurde, wird der Bearbeiten-Modus beendet. |
| `removeFromLocalStorage(id)` | Entfernt den Eintrag auch aus dem Speicher (siehe Kapitel 07). |

**Wichtig:** Ohne den letzten Aufruf wäre der Eintrag nur aus der Seite verschwunden und käme nach dem Neuladen zurück (siehe Kapitel 08).

* * *

## Bearbeiten: `editItem`

```js
function editItem(e) {
    const element = e.currentTarget.parentElement.parentElement;
    editElement = e.currentTarget.parentElement.previousElementSibling;
    grocery.value = editElement.innerHTML;
    editFlag = true;
    editID = element.dataset.id;
    submitBtn.textContent = "edit";
}
```

Der Klick auf das Stift-Icon **ändert noch nichts am Eintrag**. Er versetzt die App nur in den Bearbeiten-Modus:

1. `element` ist der ganze Artikel (für die `id`).
2. `editElement` ist das `<p class="title">`. Es ist das **vorherige Geschwister-Element** (`previousElementSibling`) des `btn-container`.
3. Der aktuelle Text wird ins Eingabefeld geschrieben.
4. `editFlag = true`, `editID` merkt sich den Eintrag, und der Button heißt jetzt "edit".

Der eigentliche Austausch passiert danach in `addItem` im zweiten Zweig (Kapitel 04):

```js
editElement.innerHTML = value;
editLocalStorage(editID, value);
setBackToDefault();
```

```mermaid
sequenceDiagram
    participant N as Nutzer
    participant E as editItem
    participant A as addItem
    N->>E: Klick auf Stift
    E->>E: editFlag = true, Text ins Feld
    N->>A: Text ändern, submit
    A->>A: Titel ersetzen, localStorage aktualisieren
    A->>A: setBackToDefault
```

* * *

## Zurücksetzen: `setBackToDefault`

```js
function setBackToDefault() {
    grocery.value = "";
    editFlag = false;
    editID = "";
    submitBtn.textContent = "submit";
}
```

Setzt Eingabefeld, Zustand und Buttontext zurück. Wird nach jeder Aktion aufgerufen, damit die App sauber im Normalzustand ist.

* * *

## Alles leeren: `clearItems`

```js
function clearItems() {
    const items = document.querySelectorAll(".grocery-item");

    if (items.length > 0) {
        items.forEach(function (item) {
            list.removeChild(item);
        });
    }
    container.classList.remove("show-container");
    displayAlert("empty list", "danger");
    setBackToDefault();
    localStorage.removeItem("list");
}
```

- `querySelectorAll` liefert eine **NodeList** mit allen Einträgen. Darauf kann man `forEach` aufrufen.
- Jeder Eintrag wird aus der Liste entfernt.
- `localStorage.removeItem("list")` löscht die gesamte gespeicherte Liste auf einmal (der Schlüssel ist `"list"`).
- Kürzere Alternative: `list.innerHTML = "";`
