# Mobile App Template: Coffee Shop

Mola Coffee: a small ordering app for a coffee shop, made with basic.js and OzdenUI. A menu with a search and
categories, a drink with its size and milk, a cart, a demo order and a loyalty card with stamps. The texts of the app are
in Turkish. It runs without a server: the data is saved on the device, so you can try every step.

It is built on the frame of `../starter`. `../shop` is a full store; this one is the small one.

Open `index.html` with a web server (the VS Code Live Server extension).

## The design: 390 px

The app is drawn 390 px wide and fitted to the screen (`page.fit(390, 480)`, `App.fitPage()` in `app/app.js`): every
size is a px of that design. A smaller phone shows the same layout a little smaller, with the same lines of text. On a
screen wider than 480 px it is a column of 480 px in the middle.

## The pages

| Page | What it does |
|---|---|
| Keşfet: home (tab) | The brand, the coffee of the day, a summary of the loyalty card, a suggestion. |
| Menü: the menu (tab) | Six drinks, the categories, a search that knows the Turkish and the English I, an empty state. |
| A drink | The size, the milk, the count and the price as you choose. The add button stays in a fixed footer. |
| Sepet: the cart (tab) | Lines with the same choices are one line; the count, removing a line at zero, the total, the demo order. |
| Mola Club: the loyalty card (tab) | A card of eight stamps, the gifts won, the last five orders. |

## Make it your shop

| File | Change |
|---|---|
| `app/settings.js` | The name, the colors, the tabs, the font of the titles (`headingFont`), the key of the saved data (`storageKey`). |
| `app/store.js` | The drinks, the prices, the cart, the orders and the saved data. |
| `components/coffee-ui.js` | The parts of the pages: the header, buttons, choices, the count, the stamps, the product card, the empty states. |
| `pages/*.js` | One file per page. |
| `app/app.js` | The frame of the app. `App.createFooter(view, height, createContent)` makes the fixed footer of a page; the `create` function of a page gets `view` as its third param. |
| `assets/` | The drawings of the drinks and the tab icons (credits: `assets/credits.txt`), the font of the titles (`assets/fonts/gelasio.ttf`: Gelasio, SIL OFL 1.1, as wide as Georgia, which Android does not have). |

The text of the search box is 16 px: Safari on an iPhone zooms the page when a field with a smaller text is tapped.

## Before it takes real orders

This is a demo: **no order is sent and no payment is taken**. The brand, the branch, the prices and the drinks are
samples. A real app needs a server for the menu and the orders, accounts, a payment service, and a server that keeps the
stamps and the gifts. The cart and the orders are saved only in this browser (`mola-coffee-v1-*`).

## Checked

Chrome: the prices, lines with the same choices, the demo order and its stamps, the saved data after a reload, the search
and the categories; at 375 x 844 and on a wide screen, and with phone emulation (390 x 844, a notch, touch). Not checked
on a real phone.
