# Borrowbox

A library, but for power tools. Choose a project, see what is hanging on the board, and stop owning a drill you use twice.

**Live site:** https://vadym-rogynskyi.github.io/borrowbox-tools/

![Screenshot of Borrowbox](cover.jpg)

> This is a design concept. The company, its products and its prices are fictional, and nothing here takes payment.

## What it does

- Pegboard where borrowed tools leave an outline
- Project helper that packs the right kit
- Loan calendar with real availability
- Own versus borrow calculator
- Beginner notes and safety gear for each tool

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
