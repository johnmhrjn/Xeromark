# Xeromark

An invoicing web app for small businesses, intended for xeromark.com.au.

## Current prototype

`index.html` is a self-contained, client-side invoice editor. It supports business and client details, AUD line items, an optional tax rate, a live preview and browser print/PDF output.

Open `index.html` in a modern browser. No build step or server is needed for the prototype.

## Data and limitations

One draft is stored in the browser on the current device. A new draft replaces it, and clearing browser data can remove it. There is no account, cloud backup, invoice history, sending or payment integration. Review invoice details and applicable requirements before use.

## Repository layout

`index.html` contains the prototype interface, styles and behaviour. `README.md` contains the overview and setup.

As the app grows, application source, assets, tests and documentation can be separated into `src/`, `public/`, `tests/` and `docs/`.
