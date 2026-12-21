# Kapitel 03 – JavaScript-Grundgerüst

Die `app.js` ist in Abschnitte unterteilt:

```
// ****** SELECT ITEMS **********    Elemente auswählen
// ****** EVENT LISTENERS **********  Ereignisse verbinden
// ****** FUNCTIONS **********        Die Funktionen der App
// ****** LOCAL STORAGE **********    Speichern im Browser
// ****** SETUP ITEMS **********      Liste beim Laden aufbauen
```

* * *

## 1. Elemente auswählen

```js
const alert = document.querySelector(".alert");
const form = document.querySelector(".grocery-form");
const grocery = document.getElementById("grocery");
const submitBtn = document.querySelector(".submit-btn");
const container = document.querySelector(".grocery-container");
const list = document.querySelector(".grocery-list");
const clearBtn = document.querySelector(".clear-btn");
```

| Methode | Auswahl | Rückgabe |
| ------- | ------- | -------- |
| `document.querySelector(".x")` | CSS-Selektor, **erstes** passendes Element | ein Element oder `null` |
| `document.getElementById("x")` | nach `id` | ein Element oder `null` |
| `document.querySelectorAll(".x")` | CSS-Selektor, **alle** passenden Elemente | eine `NodeList` |

- Warum `const`? Die Variable zeigt immer auf dasselbe Element. Der Inhalt des Elements kann sich ändern, die Variable selbst nicht.
- Hinweis: `const alert` überschreibt im Projekt den eingebauten Browser-Befehl `window.alert()`. Es funktioniert, weil man ihn nicht braucht, ein Name wie `alertEl` wäre aber sauberer.

* * *

## 2. Zustand (State) für den Bearbeiten-Modus

```js
let editElement;
let editFlag = false;
let editID = "";
```

Diese drei Variablen merken sich, ob der Nutzer gerade einen Eintrag **bearbeitet**:

| Variable | Bedeutung |
| -------- | --------- |
| `editFlag` | `true` = Bearbeiten-Modus, `false` = normales Hinzufügen |
| `editElement` | das `<p class="title">`, dessen Text geändert wird |
| `editID` | die `id` des Eintrags (für den localStorage) |

Hier wird `let` verwendet, weil sich die Werte später ändern.

* * *

## 3. Event Listener

```js
form.addEventListener("submit", addItem);
clearBtn.addEventListener("click", clearItems);
window.addEventListener("DOMContentLoaded", setupItems);
```

Schema: `element.addEventListener("ereignis", funktion)`.

| Ereignis | Wann | Funktion |
| -------- | ---- | -------- |
| `submit` am Formular | Klick auf submit **oder** Enter | `addItem` |
| `click` am Clear-Button | Klick | `clearItems` |
| `DOMContentLoaded` | HTML ist vollständig geladen | `setupItems` |

**Wichtig:** Man schreibt `addItem` und **nicht** `addItem()`. Mit Klammern würde die Funktion sofort aufgerufen. Ohne Klammern wird sie nur **übergeben** und der Browser ruft sie auf, wenn das Ereignis eintritt (Callback).

Der Browser übergibt der Funktion automatisch ein **Event-Objekt** `e` (daher `function addItem(e)`).

* * *

## 4. Warum funktioniert der Aufruf vor der Definition?

Die Listener stehen oben, die Funktionen weiter unten. Das klappt wegen **Hoisting**: Normale Funktionsdeklarationen (`function addItem() {...}`) werden vom JavaScript-Interpreter vor der Ausführung "nach oben gezogen".

Bei `const`-Variablen funktioniert das nicht: Man muss sie vor der Benutzung definieren.

* * *

## 5. Was passiert beim Start der Seite?

```mermaid
flowchart TD
    A["Browser lädt index.html"] --> B["app.js wird ausgeführt"]
    B --> C["Elemente werden ausgewählt"]
    C --> D["Event Listener werden registriert"]
    D --> E["HTML fertig geladen: DOMContentLoaded"]
    E --> F["setupItems liest localStorage und baut die Liste auf"]
    F --> G["Nutzer kann die App benutzen"]
```

Danach wartet die App: Es passiert nur etwas, wenn der Nutzer das Formular abschickt oder auf einen Button klickt. Das nennt man **ereignisgesteuert** (event-driven).
