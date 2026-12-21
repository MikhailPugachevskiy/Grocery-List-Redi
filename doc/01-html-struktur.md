# Kapitel 01 – HTML-Struktur

## Der komplette Aufbau

```html
<body>
    <section class="section-center">
        <!-- form -->
        <form class="grocery-form">
            <p class="alert"></p>
            <h3>grocery bud</h3>
            <div class="form-control">
                <input type="text" id="grocery" placeholder="e.g. eggs" />
                <button type="submit" class="submit-btn">submit</button>
            </div>
        </form>
        <!-- list -->
        <div class="grocery-container">
            <div class="grocery-list"></div>
            <button type="button" class="clear-btn">clear items</button>
        </div>
    </section>
    <script src="app.js"></script>
</body>
```

Als Baum dargestellt:

```
section.section-center
├── form.grocery-form
│   ├── p.alert                  ← hier erscheinen die Hinweismeldungen
│   ├── h3
│   └── div.form-control
│       ├── input#grocery        ← Eingabefeld
│       └── button.submit-btn
└── div.grocery-container        ← anfangs unsichtbar
    ├── div.grocery-list         ← hier werden die Items eingefügt
    └── button.clear-btn
```

* * *

## Wichtige Details

### `<head>`: Icons und Styles

```html
<link rel="stylesheet" href="./fontawesome-free-5.12.0-web/css/all.min.css" />
<link rel="stylesheet" href="styles.css" />
```

- Font Awesome liefert die Icons (`fas fa-edit`, `fas fa-trash`).
- Die eigene `styles.css` kommt **danach**, damit sie bei gleichen Regeln Vorrang hat.

### Das `<form>`-Element

- Beim Absenden lädt ein Formular die Seite standardmäßig neu, wenn man nichts dagegen tut. Deshalb steht in `addItem` später `e.preventDefault()` (Kapitel 04).
- Der Button mit `type="submit"` löst das `submit`-Event des Formulars aus. Das funktioniert auch mit der **Enter-Taste**, ohne dass wir dafür Code schreiben müssen. Das ist ein Vorteil, wenn man auf das `submit`-Event des Formulars hört und nicht auf den Klick des Buttons.

### `type="button"` beim Clear-Button

Ein Button in einem Formular ist standardmäßig ein Submit-Button. Der Clear-Button steht außerhalb des Formulars, aber `type="button"` zeigt klar: Dieser Button schickt nichts ab.

### `id` und `class`

| | `id` | `class` |
| - | ---- | ------- |
| Eindeutig? | Ja, nur einmal pro Seite | Nein, beliebig oft |
| CSS-Selektor | `#grocery` | `.grocery-item` |
| JS-Auswahl | `getElementById("grocery")` | `querySelector(".alert")` |

Die Eingabe hat eine `id`, weil es sie nur einmal gibt. Alles andere nutzt Klassen.

### Das Skript steht am Ende

```html
<script src="app.js"></script>
```

Das Skript steht **unten im `<body>`**. Der Browser liest HTML von oben nach unten. Würde das Skript oben stehen, wären Formular und Buttons noch nicht geladen, und `document.querySelector(...)` würde `null` liefern.

* * *

## Was später dazukommt: ein Listeneintrag

Der Container `grocery-list` ist anfangs leer. Für jeden Artikel erzeugt JavaScript dieses Stück HTML:

```html
<article class="grocery-item" data-id="1734700000000">
    <p class="title">eggs</p>
    <div class="btn-container">
        <button type="button" class="edit-btn"><i class="fas fa-edit"></i></button>
        <button type="button" class="delete-btn"><i class="fas fa-trash"></i></button>
    </div>
</article>
```

- `data-id` ist ein eigenes Datenattribut. Damit weiß JavaScript später, **welcher** Eintrag gemeint ist.
- `<article>` ist ein semantisches Element für einen in sich abgeschlossenen Inhalt.

* * *

## Verbesserungsideen (nicht im Tutorial)

- Ein `<label for="grocery">` für das Eingabefeld ergänzen. Ein Platzhalter ersetzt kein Label (Barrierefreiheit).
- `aria-label` für die Icon-Buttons, damit Screenreader sie erklären können.
