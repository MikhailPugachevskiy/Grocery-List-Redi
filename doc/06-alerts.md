# Kapitel 06 – Alerts

Alerts sind die kurzen Hinweismeldungen oberhalb des Formulars ("item added to the list", "item removed" ...). Sie erscheinen für eine Sekunde und verschwinden wieder.

## Die Funktion `displayAlert`

```js
function displayAlert(text, action) {
    alert.textContent = text;
    alert.classList.add(`alert-${action}`);

    setTimeout(function () {
        alert.textContent = "";
        alert.classList.remove(`alert-${action}`);
    }, 1000);
}
```

## Parameter

| Parameter | Bedeutung | Beispiel |
| --------- | --------- | -------- |
| `text` | angezeigte Nachricht | `"item added to the list"` |
| `action` | `"success"` (grün) oder `"danger"` (rot) | `"success"` |

## Schritt für Schritt

1. `alert.textContent = text` schreibt die Nachricht in das `<p class="alert">`.
2. `` `alert-${action}` `` baut den Klassennamen zusammen: aus `"success"` wird `alert-success`. Diese Klasse färbt den Hinweis (siehe Kapitel 02).
3. `setTimeout(funktion, 1000)` führt die Funktion **nach 1000 Millisekunden** einmalig aus.
4. Darin werden Text und Klasse wieder entfernt. Das Element wird also wieder leer und unsichtbar.

## Template-String und Klassenname

Der Klassenname im JavaScript muss **exakt** mit dem im CSS übereinstimmen:

| JavaScript | CSS | Ergebnis |
| ---------- | --- | -------- |
| `` `alert-${action}` `` | `.alert-success` | funktioniert |
| `` `alert - ${action} ` `` | `.alert-success` | **funktioniert nicht** (Leerzeichen im Namen) |

Ein Leerzeichen in `classList.add(...)` ist sogar problematisch: `add` mit Leerzeichen im Wert wirft einen Fehler (`InvalidCharacterError`), denn Klassennamen dürfen kein Leerzeichen enthalten.

## Wo wird welche Meldung angezeigt?

| Funktion | Meldung | Typ |
| -------- | ------- | --- |
| `addItem` | item added to the list | success |
| `addItem` (Bearbeiten) | value changed | success |
| `addItem` (leer) | please enter value | danger |
| `deleteItem` | item removed | danger |
| `clearItems` | empty list | danger |

## Warum eine Funktion für alle Alerts?

Statt den Alert-Code fünfmal zu schreiben, steht er einmal in `displayAlert`. Der Aufruf ist dann kurz: `displayAlert("item removed", "danger")`. Das macht den Code lesbarer und leichter zu ändern.

## Bekannte Schwäche

Klickt man mehrmals schnell hintereinander, überlappen sich die Timer. Ein früherer Timer kann den Alert löschen, obwohl der neue noch angezeigt werden soll. Eine Verbesserung wäre, den Timer zu speichern und mit `clearTimeout` zu löschen.
