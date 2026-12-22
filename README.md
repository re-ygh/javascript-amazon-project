# Amazon Shopping Project

An educational e-commerce project built with vanilla JavaScript, demonstrating a multi-page shopping flow and a lightweight local API. Not affiliated with Amazon.

**Stack:** JavaScript · HTML · CSS · Node.js · Express · Jasmine

## Features

- Product browsing, search, cart and quantity updates.
- Checkout, order history and delivery tracking UI.
- Local Express order endpoints and browser-based Jasmine tests.

## Run locally

Requires Node.js and npm.

```bash
npm ci
npm start
```

Open [http://localhost:3000](http://localhost:3000) in a browser (or the configured `PORT`).

## Testing

While the server is running, open [http://localhost:3000/tests/test.html](http://localhost:3000/tests/test.html) to use the browser-based Jasmine runner. The package's `npm test` script is a placeholder, not a working test command.

## Project structure

| Path | Purpose |
| --- | --- |
| [amazon.html](amazon.html), [checkout.html](checkout.html), [orders.html](orders.html), [tracking.html](tracking.html) | Shopping pages |
| [scripts/](scripts/) | UI logic and utility modules |
| [data/](data/), [backend/](backend/) | Product and cart data |
| [server.js](server.js) | Express server and order routes |
| [tests/](tests/) | Jasmine test runner and specs |

**Scope:** a learning project, not a production storefront. The local API stores orders in memory and does not provide production authentication or real payment processing.

[Engineering portfolio](https://rezayaghoubi.site/)
