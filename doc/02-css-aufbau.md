# Kapitel 02 – CSS-Aufbau

Die `styles.css` ist in Abschnitte gegliedert: Fonts, Variablen, globale Styles und die Styles der Einkaufsliste. Der Großteil (Variablen, Reset, Typografie) ist eine **Vorlage** aus dem Tutorial und wird in vielen Projekten wiederverwendet. Der eigentliche Teil dieses Projekts steht im Abschnitt `Grocery List`.

* * *

## 1. Variablen (Custom Properties)

```css
:root {
    --clr-primary-5: #49a6e9;
    --clr-grey-10: hsl(210, 36%, 96%);
    --radius: 0.5rem;
    --transition: all 0.3s linear;
}
```

- `:root` entspricht dem `<html>`-Element, die Variablen gelten also überall.
- Verwendung mit `var(...)`:

```css
border-radius: var(--radius);
transition: var(--transition);
```

**Vorteil:** Eine Farbe oder ein Radius wird an einer Stelle geändert und gilt überall.

* * *

## 2. Reset

```css
*, ::after, ::before {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
```

- Entfernt die Standardabstände der Browser, die sonst von Browser zu Browser leicht unterschiedlich sind.
- `box-sizing: border-box` bedeutet: Padding und Border zählen **zur angegebenen Breite dazu**. Eine Box mit `width: 100px` bleibt 100px breit.

* * *

## 3. Container: `.section-center`

```css
.section-center {
    width: 90vw;
    margin: 0 auto;
    max-width: 35rem;
    margin-top: 8rem;
    background: var(--clr-white);
    border-radius: var(--radius);
    box-shadow: var(--light-shadow);
    transition: var(--transition);
    padding: 2rem;
}
.section-center:hover {
    box-shadow: var(--dark-shadow);
}
```

- `width: 90vw` plus `max-width: 35rem`: Auf kleinen Bildschirmen 90 % der Breite, auf großen höchstens 35rem.
- `margin: 0 auto` zentriert die Box waagerecht.
- `:hover` verstärkt den Schatten, `transition` macht den Übergang weich.

* * *

## 4. Eingabezeile mit Flexbox

```css
.form-control { display: flex; justify-content: center; }
#grocery { flex: 1 0 auto; ... }
.submit-btn { flex: 0 0 5rem; ... }
```

`flex: wachsen schrumpfen basis`:

| Element | Wert | Bedeutung |
| ------- | ---- | --------- |
| `#grocery` | `1 0 auto` | darf wachsen und füllt den freien Platz, schrumpft nicht |
| `.submit-btn` | `0 0 5rem` | feste Breite von 5rem |

Die Rundungen sind getrennt: Das Eingabefeld ist **links** abgerundet, der Button **rechts**. So sehen beide zusammen wie ein einziges Element aus.

* * *

## 5. Alerts

```css
.alert { height: 1.25rem; display: grid; align-items: center; ... }
.alert-danger  { color: #721c24; background: #f8d7da; }
.alert-success { color: #155724; background: #d4edda; }
```

- `.alert` ist immer da, hat feste Höhe und ist anfangs leer. So springt das Layout nicht, wenn eine Meldung auftaucht.
- JavaScript setzt für kurze Zeit die Klasse `alert-success` oder `alert-danger`. **Der Klassenname im CSS muss exakt zum Namen im JavaScript passen** (siehe Kapitel 06).

* * *

## 6. Liste ein- und ausblenden

```css
.grocery-container { margin-top: 2rem; visibility: hidden; }
.show-container    { visibility: visible; }
```

- Anfangs ist der Container unsichtbar, weil noch keine Items da sind.
- JavaScript fügt die Klasse `show-container` hinzu oder entfernt sie.
- `visibility: hidden` versteckt das Element, **behält aber den Platz**. `display: none` entfernt dagegen auch den Platz.

* * *

## 7. Listeneinträge

```css
.grocery-item {
    display: flex;
    align-items: center;
    justify-content: space-between;
    text-transform: capitalize;
}
.grocery-item:hover { background: var(--clr-grey-10); }
```

- `justify-content: space-between` schiebt den Titel nach links und die Buttons nach rechts.
- `text-transform: capitalize` macht den ersten Buchstaben jedes Wortes groß, **nur in der Anzeige**. Der gespeicherte Text bleibt unverändert.

Buttons mit Farbwechsel beim Hover:

```css
.edit-btn   { color: var(--clr-green-light); }
.edit-btn:hover   { color: var(--clr-green-dark); }
.delete-btn { color: var(--clr-red-light); }
.delete-btn:hover { color: var(--clr-red-dark); }
```

* * *

## Auffälligkeiten (gut zu wissen)

- In `.submit-btn` steht `content: var(--clr-primary-5);`. Diese Zeile hat **keine Wirkung**. `content` funktioniert nur bei `::before` und `::after`. Sie stammt aus der Vorlage.
- Regeln wie `.btn`, `.section`, `main` oder `ul` werden in diesem Projekt gar nicht benutzt. Sie gehören zur wiederverwendbaren Vorlage.
- Die Schriftart wird über `@import url(...)` von Google Fonts geladen. Ohne Internet greift die Fallback-Schrift (`sans-serif`).
