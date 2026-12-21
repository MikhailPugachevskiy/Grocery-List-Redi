# Grocery Bud

A simple grocery list app built with vanilla JavaScript. You can add, edit and delete items, and your list is saved in the browser, so it is still there after a page reload.

This project is a prework for the ReDI School Full-Stack Web Development program. It is built by following the code-along tutorial by John Smilga.

## Features

- Add items to the grocery list
- Edit existing items
- Delete single items
- Clear the whole list with one click
- Alert messages for feedback (item added, value changed, item removed, empty list, empty input)
- The list is saved in the browser's `localStorage` and restored when the page is loaded again

## Built With

- HTML5
- CSS3 (custom properties, flexbox, grid, transitions)
- JavaScript (DOM manipulation, event listeners, `localStorage`)
- [Font Awesome 5.12.0](https://fontawesome.com/) for the edit and delete icons

## Getting Started

1. Clone or download this repository.
2. Make sure the folder `fontawesome-free-5.12.0-web` is in the project folder next to `index.html` (it is needed for the icons).
3. Open `index.html` in your browser.

No installation or build step is needed.

## Project Structure

```
.
├── index.html                     # Page structure
├── styles.css                     # Styling
├── app.js                         # App logic
└── fontawesome-free-5.12.0-web    # Icons (reduced to the files needed)
    ├── css
    │   └── all.min.css
    └── webfonts
        ├── fa-solid-900.woff2
        ├── fa-solid-900.woff
        └── fa-solid-900.ttf
```

## Learning Content

- Selecting and creating DOM elements with JavaScript
- Handling events (form submit, button clicks, page load)
- Saving, reading, updating and deleting data with `localStorage` (including `JSON.stringify` and `JSON.parse`)
- Using template strings to build HTML and dynamic class names
- Debugging JavaScript with the browser console

## Credits

The project is based on the tutorial by John Smilga (Coding Addict):

- Video: [JavaScript Course for Beginners](https://www.youtube.com/watch?v=3PHXvlpOkf4)
- Original code: [javascript-basic-projects / 14-grocery-bud](https://github.com/john-smilga/javascript-basic-projects/tree/master/14-grocery-bud)
