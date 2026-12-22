# Qirsh Wallet prototype

A clickable prototype of the Qirsh mobile wallet: one phone frame with nine linked screens
(home and balance, history, payments, contacts, cards, a PIN pad and more) shown beside a short brief.

It is a single self-contained `index.html` (HTML, CSS and plain JavaScript, Google Fonts only).
There is no build step and no backend; all data on the screens is sample data.

## Run it

Open `index.html` in a browser, or serve the folder:

```
python -m http.server 8000
```

The repo is published with GitHub Pages from `main` (`.nojekyll` keeps Pages from running Jekyll),
so anything merged to `main` goes live.
