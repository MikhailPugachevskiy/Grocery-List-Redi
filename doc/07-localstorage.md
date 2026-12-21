# Kapitel 07 – localStorage

## Was ist `localStorage`?

Ein kleiner Speicher im Browser, in dem Daten **dauerhaft** liegen bleiben, auch wenn man die Seite neu lädt oder den Browser schließt. Die Daten gehören zur jeweiligen Webseite (Domain) und liegen auf dem Gerät des Nutzers, nicht auf einem Server.

| Eigenschaft | Wert |
| ----------- | ---- |
| Speicherform | Schlüssel-Wert-Paare (key, value) |
| Datentyp | **nur Strings (Text)** |
| Größe | etwa 5 MB pro Domain |
| Lebensdauer | bis der Nutzer sie löscht (anders als `sessionStorage`, das beim Schließen des Tabs verschwindet) |

* * *

## Die drei wichtigsten Befehle

```js
localStorage.setItem("schluessel", "wert");   // speichern
localStorage.getItem("schluessel");           // lesen (oder null)
localStorage.removeItem("schluessel");        // löschen
```

* * *

## Problem: Nur Strings

Man soll eine **Liste von Objekten** speichern, zum Beispiel:

```js
[ { id: "1734700000000", value: "eggs" }, { id: "1734700005000", value: "milk" } ]
```

Deshalb wandelt man um:

| Richtung | Befehl | Ergebnis |
| -------- | ------ | -------- |
| Array/Objekt zu Text | `JSON.stringify(items)` | `'[{"id":"1734...","value":"eggs"}, ...]'` |
| Text zu Array/Objekt | `JSON.parse(text)` | wieder ein normales Array |

Ohne `JSON.stringify` würde man `[object Object]` speichern und die Daten wären verloren.

* * *

## Die Funktionen im Projekt

Alle Daten liegen unter **einem** Schlüssel: `"list"`.

### Lesen: `getLocalStorage`

```js
function getLocalStorage() {
    return localStorage.getItem("list")
        ? JSON.parse(localStorage.getItem("list"))
        : [];
}
```

Gibt es schon eine Liste, wird sie in ein Array umgewandelt. Sonst wird ein **leeres Array** zurückgegeben. Das ist wichtig, denn sonst würde `push` bei der ersten Speicherung fehlschlagen (`null` hat kein `push`).

### Hinzufügen: `addToLocalStorage`

```js
function addToLocalStorage(id, value) {
    const grocery = { id, value };
    let items = getLocalStorage();

    items.push(grocery);
    localStorage.setItem("list", JSON.stringify(items));
}
```

Ablauf: lesen, neues Objekt anhängen, wieder als Text speichern. `{ id, value }` ist die Kurzschreibweise für `{ id: id, value: value }`.

Die lokale Variable `grocery` hat denselben Namen wie das Eingabefeld oben. Sie gilt nur **innerhalb der Funktion** und verdeckt dort die äußere Variable (*Variable Shadowing*).

### Löschen eines Eintrags: `removeFromLocalStorage`

```js
function removeFromLocalStorage(id) {
    let items = getLocalStorage();

    items = items.filter(function (item) {
        if (item.id !== id) {
            return item;
        }
    });
    localStorage.setItem("list", JSON.stringify(items));
}
```

`filter` behält alle Einträge, bei denen die Bedingung stimmt, und wirft den Rest weg. Kürzer: `items.filter(item => item.id !== id)`.

### Ändern: `editLocalStorage`

```js
function editLocalStorage(id, value) {
    let items = getLocalStorage();
    items = items.map(function (item) {
        if (item.id === id) {
            item.value = value;
        }
        return item;
    });
    localStorage.setItem("list", JSON.stringify(items));
}
```

`map` geht jeden Eintrag durch und gibt ein neues Array zurück. Beim passenden Eintrag wird der Wert ersetzt.

### Alles löschen

Im `clearItems`: `localStorage.removeItem("list");`

* * *

## Wiederherstellen beim Laden: `setupItems`

```js
function setupItems() {
    let items = getLocalStorage();
    if (items.length > 0) {
        items.forEach(function (item) {
            createListItem(item.id, item.value)
        })
        container.classList.add("show-container")
    }
}
```

Läuft bei `DOMContentLoaded`. Aus jedem gespeicherten Objekt wird mit `createListItem` wieder ein Eintrag auf der Seite.

* * *

## Array-Methoden im Überblick

| Methode | Zweck | Verwendung im Projekt |
| ------- | ----- | --------------------- |
| `forEach` | für jedes Element etwas tun | Items anzeigen, Items entfernen |
| `filter` | nur passende Elemente behalten | einen Eintrag aus dem Speicher löschen |
| `map` | jedes Element umwandeln | einen Eintrag im Speicher ändern |
| `push` | am Ende anhängen | neuen Eintrag speichern |

* * *

## localStorage im Browser ansehen

Chrome oder Edge: `F12`, Reiter **Application**, dann **Local Storage**, dann die Seite auswählen. Dort sieht man den Schlüssel `list` mit dem gespeicherten Text und man kann ihn auch von Hand löschen. Das ist ideal zum Debuggen.

* * *

## Grenzen

- Nur Text, maximal etwa 5 MB.
- Jeder, der Zugriff auf den Browser hat, kann die Daten lesen. Deshalb **keine Passwörter oder sensiblen Daten** speichern.
- Der Speicher gehört zu einem Browser auf einem Gerät. Auf einem anderen Gerät ist die Liste leer. Das ist der Grund, warum echte Apps später ein **Backend mit Datenbank** brauchen.
