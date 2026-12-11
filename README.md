- install libraries required
npm install
- run the server
node app.js
## Shop and cart

- Products are in `data/products.json`. Edit this file to use your own products and images (put images in `public/images/products/`).
- `/shop` lists every product, `/product/1` shows one product, `/cart` shows the cart, `/checkout` is yours to design.
- The cart is saved in the browser's localStorage by `public/js/cart.js`. Any button with `data-add-to-cart="ID"` adds that product.
- To restyle the cart rows, edit `cartItemHTML()` at the top of `cart.js` or style its class names in your CSS.
# Tool Hub Pro

A simple e-commerce website prototype for construction tools and machinery built with Node.js, Express, Handlebars, and Bootstrap 5.3.

how to run

1. Install the packages:
   bash
   npm install

   node app.js

   Open http://localhost:3000 in your browser

    Home page with featured and most selling products

/shop - Full product catalogue

/product/:id - Individual product page

/cart - Shopping cart (saved in browser localStorage)

/checkout - Delivery checkout form (prototype only, no card details)

/contact - Contact form

/about - About Us page

/login and /register - Prototype account forms

/api/products - Product data in JSON format


Author
Ahmad Din (ATU Sligo - Web Design & Development 2026)

