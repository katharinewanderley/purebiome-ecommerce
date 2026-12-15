#PureBiome — Full-Stack E-Commerce

A full-stack e-commerce web application for gut-health and probiotic nutrition products, built with HTML/CSS/JavaScript, Node.js (Express), and MySQL.

#Features:
Product Catalog: Browse probiotic and lactose/sugar-free products (products.json / MySQL products table).
Shopping Cart API: Add, list, and remove cart items persisted in MySQL (cart table joined with products).
Multi-Page Storefront: Home (index.html), catalog (products.html), cart (cart.html), and checkout (checkout.html).
Environment Security: Database credentials managed via .env (dotenv).

#API Endpoints:
GET /api/products — Retrieve all products
GET /api/products/:id — Retrieve a single product by ID
GET /api/cart — Retrieve all items in the cart with product details
POST /api/cart/add — Add a product to the cart
DELETE /api/cart/remove/:id — Remove an item from the cart

#Tech Stack:
Frontend: HTML5, CSS3, Vanilla JavaScript
Backend: Node.js, Express, CORS, dotenv
Database: MySQL (mysql2)

#How to Run Locally:
Install dependencies:
bash
npm install
Create a .env file in the root folder with your MySQL credentials:
env
DB_HOST=localhost
DB_USER=your_user
DB_PASS=your_password
DB_NAME=your_database
Start the server:
bash
npm start
Open http://localhost:3000 in your browser.
