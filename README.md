# Product Inventory Table Demo

A small static web page that reads product records from a JSON file and displays them in an HTML table.

## Data fields

The browser script reads products.json and renders each product's image, name, price, inventory quantity, and product code.

## Project files

- index.html — product table structure.
- script.js — fetches products.json and renders the rows.
- products.json — product catalogue data.
- styles.css — table styling.
- product-images/ — product image assets.

## Run locally

Because the page fetches a JSON file, serve the repository over HTTP:

~~~bash
python -m http.server 8000
~~~

Open http://localhost:8000.

## Limitations

This is a front-end display demo. It does not provide a secure admin editor, database, stock movement history, order processing, or authentication. Treat displayed inventory as sample data until a backend is added.
