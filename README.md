# Abhibijloti-
This is my first git repository 
<!-- FULL E-COMMERCE PROJECT BUNDLE (FRONTEND + SAMPLE BACKEND FOR PAYMENTS)

FILES INCLUDED:
- index.html
- product.html
- cart.html
- checkout.html
- admin.html (admin panel to add/edit products saved in localStorage)
- style.css
- script.js
- server/package.json
- server/server.js (Node.js + Express + Razorpay sample)
- README.txt (deployment & setup instructions)
- logo.png (placeholder - add your own image)

NOTE: This is a demo starter project. For production you MUST use a real database, HTTPS, server-side validation and secure payment integration. Do NOT use dummy card details in production.
-->

<!-- FILE: index.html -->
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>MyStore - Home</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header class="site-header">
    <div class="container">
      <div class="brand">
        <img src="logo.png" class="logo" alt="MyStore">
        <h1>MyStore</h1>
      </div>
      <nav class="main-nav">
        <a href="index.html">Home</a>
        <a href="#grocery">Grocery</a>
        <a href="#fashion">Fashion</a>
        <a href="#devices">Devices</a>
        <a href="cart.html" class="cart-link">Cart (<span id="cart-count">0</span>)</a>
        <a href="admin.html" class="admin-link">Admin</a>
      </nav>
    </div>
  </header>

  <main class="container">
    <section class="hero">
      <h2>Shop Grocery • Fashion • Devices</h2>
      <p>Fast delivery • Secure payments • Trusted sellers</p>
    </section>

    <section id="products" class="products-grid" aria-label="Products">
      <!-- products injected by script.js -->
    </section>
  </main>

  <footer class="site-footer">
    <div class="container footer-grid">
      <div>
        <h3>MyStore</h3>
        <p>Your trusted online shopping platform for Grocery, Fashion & Electronics.</p>
      </div>
      <div>
        <h4>Quick Links</h4>
        <ul>
          <li><a href="#">Home</a></li>
          <li><a href="#grocery">Grocery</a></li>
          <li><a href="#fashion">Fashion</a></li>
        </ul>
      </div>
      <div>
        <h4>Contact</h4>
        <p>Email: support@mystore.com</p>
        <p>Phone: +91 9876543210</p>
      </div>
    </div>
    <p class="footer-copy">© 2025 MyStore. All Rights Reserved.</p>
  </footer>

  <script src="script.js"></script>
</body>
</html>


<!-- FILE: product.html -->
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Product - MyStore</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header class="site-header">
    <div class="container">
      <div class="brand">
        <img src="logo.png" class="logo" alt="MyStore">
        <h1>MyStore</h1>
      </div>
      <nav class="main-nav">
        <a href="index.html">Home</a>
        <a href="cart.html">Cart (<span id="cart-count-2">0</span>)</a>
      </nav>
    </div>
  </header>

  <main class="container product-detail" id="product-detail">
    <!-- filled by script.js using ?id= -->
  </main>

  <footer class="site-footer"><p class="footer-copy">© 2025 MyStore. All Rights Reserved.</p></footer>
  <script src="script.js"></script>
</body>
</html>


<!-- FILE: cart.html -->
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Cart - MyStore</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header class="site-header">
    <div class="container">
      <div class="brand">
        <img src="logo.png" class="logo" alt="MyStore">
        <h1>MyStore</h1>
      </div>
      <nav class="main-nav">
        <a href="index.html">Home</a>
        <a href="cart.html">Cart (<span id="cart-count-3">0</span>)</a>
      </nav>
    </div>
  </header>

  <main class="container">
    <h2>Your Cart</h2>
    <div id="cart-items"></div>
    <div class="cart-summary card">
      <p>Total: ₹<span id="cart-total">0</span></p>
      <a href="checkout.html" class="btn primary">Proceed to Checkout</a>
    </div>
  </main>

  <footer class="site-footer"><p class="footer-copy">© 2025 MyStore. All Rights Reserved.</p></footer>
  <script src="script.js"></script>
</body>
</html>


<!-- FILE: checkout.html -->
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Checkout - MyStore</title>
  <link rel="stylesheet" href="style.css">
  <!-- Razorpay checkout script will be loaded by script.js when needed -->
</head>
<body>
  <header class="site-header">
    <div class="container">
      <div class="brand">
        <img src="logo.png" class="logo" alt="MyStore">
        <h1>MyStore</h1>
      </div>
      <nav class="main-nav">
        <a href="index.html">Home</a>
        <a href="cart.html">Cart</a>
      </nav>
    </div>
  </header>

  <main class="container">
    <h2>Checkout</h2>
    <div class="card">
      <h3>Billing & Payment</h3>
      <form id="checkout-form">
        <label>Full name</label>
        <input type="text" id="name" required>
        <label>Address</label>
        <input type="text" id="address" required>
        <p>Total: ₹<span id="checkout-total">0</span></p>
        <button type="submit" class="btn primary">Pay Now</button>
      </form>
      <p id="payment-result" class="muted"></p>
    </div>

    <p class="muted small">Note: This demo uses a sample server for creating an order on Razorpay. For real deployment set your own keys and use HTTPS.</p>
  </main>

  <footer class="site-footer"><p class="footer-copy">© 2025 MyStore. All Rights Reserved.</p></footer>
  <script src="script.js"></script>
</body>
</html>


<!-- FILE: admin.html -->
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Admin - MyStore</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header class="site-header">
    <div class="container">
      <div class="brand">
        <img src="logo.png" class="logo" alt="MyStore">
        <h1>MyStore - Admin</h1>
      </div>
      <nav class="main-nav">
        <a href="index.html">Home</a>
      </nav>
    </div>
  </header>

  <main class="container">
    <h2>Admin Panel (Local)</h2>
    <div class="card">
      <form id="admin-form">
        <label>Title</label>
        <input id="p-title" required>
        <label>Category (grocery / fashion / devices)</label>
        <input id="p-cat" required>
        <label>Price (number)</label>
        <input id="p-price" type="number" required>
        <label>Image URL</label>
        <input id="p-img" placeholder="https://...">
        <button type="submit" class="btn primary">Save Product</button>
      </form>
      <hr>
      <h3>Existing products</h3>
      <div id="admin-list"></div>
    </div>
    <p class="muted small">Products saved here are stored in your browser (localStorage). For a real admin use a secure backend and DB.</p>
  </main>

  <footer class="site-footer"><p class="footer-copy">© 2025 MyStore. All Rights Reserved.</p></footer>
  <script src="script.js"></script>
</body>
</html>


<!-- FILE: style.css -->
:root{--blue:#2b6ef6;--muted:#6b7280}
*{box-sizing:border-box}
body{font-family:Inter,Arial,Helvetica,sans-serif;margin:0;color:#111;background:#f5f7fb}
.container{max-width:1100px;margin:0 auto;padding:20px}
.site-header{background:#fff;border-bottom:1px solid #e6e9ef;position:sticky;top:0;z-index:50}
.site-header .container{display:flex;align-items:center;justify-content:space-between}
.brand{display:flex;align-items:center;gap:12px}
.logo{width:48px;height:48px;object-fit:cover;border-radius:8px}
.main-nav a{margin-left:14px;text-decoration:none;color:var(--muted)}
.hero{background:linear-gradient(90deg,var(--blue),#5aa2ff);color:#fff;padding:40px;border-radius:8px;text-align:center}
.products-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:18px;margin-top:20px}
.card{background:#fff;padding:16px;border-radius:10px;box-shadow:0 6px 18px rgba(20,30,80,0.06)}
.card img{width:100%;height:160px;object-fit:cover;border-radius:8px}
.btn{display:inline-block;padding:10px 14px;border-radius:8px;text-decoration:none;border:none;cursor:pointer}
.primary{background:var(--blue);color:#fff}
.site-footer{background:#111827;color:#d1d5db;padding:30px 0;margin-top:30px}
.footer-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:20px}
.footer-copy{text-align:center;color:#9ca3af;margin-top:18px}
.cart-summary{display:flex;justify-content:space-between;align-items:center;margin-top:18px}
input,textarea,select{width:100%;padding:10px;margin:8px 0;border-radius:8px;border:1px solid #e6e9ef}
.muted{color:#6b7280}
.small{font-size:13px}
@media(max-width:640px){.main-nav{display:none}}

/* product card text */
.card h3{margin:8px 0 4px}
.card p{margin:0}

/* admin list */
.admin-row{display:flex;gap:12px;align-items:center;margin-bottom:10px}
.admin-row img{width:80px;height:60px;object-fit:cover;border-radius:6px}


<!-- FILE: script.js -->
/* Frontend logic for product listing, cart, admin, checkout + Razorpay integration via sample server */
const DEFAULT_PRODUCTS = [
  {id:1,category:'grocery',title:'Basmati Rice 5Kg',price:420, img:'https://via.placeholder.com/400x300?text=Rice'},
  {id:2,category:'grocery',title:'Refined Oil 1L',price:120, img:'https://via.placeholder.com/400x300?text=Oil'},
  {id:3,category:'fashion',title:"Men's Jacket",price:1499, img:'https://via.placeholder.com/400x300?text=Jacket'},
  {id:4,category:'fashion',title:"Women's Handbag",price:799, img:'https://via.placeholder.com/400x300?text=Bag'},
  {id:5,category:'devices',title:'Smartphone',price:12999, img:'https://via.placeholder.com/400x300?text=Phone'},
  {id:6,category:'devices',title:'Bluetooth Earbuds',price:1499, img:'https://via.placeholder.com/400x300?text=Earbuds'}
];

// storage keys
const KEY_PRODUCTS = 'mystore_products_v1';
const KEY_CART = 'mystore_cart_v1';

function getStoredProducts(){
  const raw = localStorage.getItem(KEY_PRODUCTS);
  if(!raw){ localStorage.setItem(KEY_PRODUCTS, JSON.stringify(DEFAULT_PRODUCTS)); return DEFAULT_PRODUCTS.slice(); }
  try{ return JSON.parse(raw);}catch(e){ return DEFAULT_PRODUCTS.slice(); }
}
function saveProducts(list){ localStorage.setItem(KEY_PRODUCTS, JSON.stringify(list)); }

function loadCart(){ const raw = localStorage.getItem(KEY_CART) || '[]'; try{return JSON.parse(raw);}catch(e){return []} }
function saveCart(cart){ localStorage.setItem(KEY_CART, JSON.stringify(cart)); updateCartCount(); }
function updateCartCount(){ const c = loadCart().reduce((s,i)=>s+i.qty,0); document.querySelectorAll('#cart-count, #cart-count-2, #cart-count-3').forEach(el=>{ if(el) el.textContent = c; }); }

// Render index product grid
function renderProducts(){
  const grid = document.getElementById('products'); if(!grid) return;
  const products = getStoredProducts();
  grid.innerHTML = products.map(p=>`
    <article class="card">
      <img src="${p.img}" alt="${p.title}">
      <h3>${p.title}</h3>
      <p>₹${p.price}</p>
      <div style="display:flex;gap:8px;margin-top:8px">
        <a class="btn" href="product.html?id=${p.id}">View</a>
        <button class="btn primary" onclick="addToCart(${p.id})">Add to Cart</button>
      </div>
    </article>
  `).join('');
}

// product detail page
function renderProductDetail(){
  const el = document.getElementById('product-detail'); if(!el) return;
  const params = new URLSearchParams(location.search); const id = parseInt(params.get('id')) || 1;
  const p = getStoredProducts().find(x=>x.id===id);
  if(!p) return el.innerHTML = '<p>Product not found</p>';
  el.innerHTML = `
    <div class="card">
      <div style="display:flex;gap:20px;flex-wrap:wrap">
        <img src="${p.img}" alt="${p.title}" style="width:320px;height:240px;object-fit:cover">
        <div>
          <h2>${p.title}</h2>
          <p class="muted">Category: ${p.category}</p>
          <h3>₹${p.price}</h3>
          <p>Product description goes here. You can add more details about features, size, weight and seller info.</p>
          <div style="display:flex;gap:8px;margin-top:12px">
            <button class="btn primary" onclick="addToCart(${p.id})">Add to Cart</button>
            <a href="checkout.html" class="btn">Buy Now</a>
          </div>
        </div>
      </div>
    </div>
  `;
}

// Cart functions
function addToCart(id){
  const cart = loadCart(); const item = cart.find(c=>c.id===id);
  const p = getStoredProducts().find(x=>x.id===id);
  if(!p) return alert('Product not found');
  if(item) item.qty += 1; else cart.push({id:id,title:p.title,price:p.price,qty:1,img:p.img});
  saveCart(cart); alert('Added to cart');
}
function renderCart(){ const el = document.getElementById('cart-items'); if(!el) return; const cart = loadCart(); if(cart.length===0) return el.innerHTML = '<p>Your cart is empty</p>'; el.innerHTML = cart.map(i=>`
    <div class="card" style="display:flex;gap:12px;align-items:center">
      <img src="${i.img}" style="width:100px;height:80px;object-fit:cover;border-radius:6px">
      <div style="flex:1">
        <h4>${i.title}</h4>
        <p>₹${i.price} × ${i.qty}</p>
        <div style="display:flex;gap:8px;margin-top:6px">
          <button onclick="changeQty(${i.id}, -1)">-</button>
          <button onclick="changeQty(${i.id}, 1)">+</button>
          <button onclick="removeFromCart(${i.id})">Remove</button>
        </div>
      </div>
    </div>
  `).join(''); document.getElementById('cart-total').textContent = cart.reduce((s,i)=>s + i.price*i.qty,0);
}
function changeQty(id,delta){ const cart = loadCart(); const item = cart.find(c=>c.id===id); if(!item) return; item.qty += delta; if(item.qty<1) item.qty = 1; saveCart(cart); renderCart(); }
function removeFromCart(id){ const cart = loadCart().filter(i=>i.id!==id); saveCart(cart); renderCart(); }

// Admin functions (save to localStorage)
function renderAdminList(){ const el = document.getElementById('admin-list'); if(!el) return; const products = getStoredProducts(); el.innerHTML = products.map(p=>`
  <div class="admin-row card">
    <img src="${p.img}" alt="${p.title}">
    <div style="flex:1">
      <b>${p.title}</b>
      <p class="muted">${p.category} • ₹${p.price}</p>
    </div>
    <div style="display:flex;flex-direction:column;gap:6px">
      <button onclick="editProduct(${p.id})">Edit</button>
      <button onclick="deleteProduct(${p.id})">Delete</button>
    </div>
  </div>
`).join(''); }

function adminInit(){ const form = document.getElementById('admin-form'); if(!form) return; form.addEventListener('submit', function(e){ e.preventDefault(); const title = document.getElementById('p-title').value.trim(); const cat = document.getElementById('p-cat').value.trim(); const price = parseFloat(document.getElementById('p-price').value); const img = document.getElementById('p-img').value.trim() || 'https://via.placeholder.com/400x300?text=Product'; const products = getStoredProducts(); const id = Date.now(); products.push({id:id,category:cat,title:title,price:price,img:img}); saveProducts(products); form.reset(); renderAdminList(); renderProducts(); alert('Product added'); }); }

function editProduct(id){ const products = getStoredProducts(); const p = products.find(x=>x.id===id); if(!p) return alert('Not found'); const title = prompt('Title', p.title); if(title===null) return; const cat = prompt('Category', p.category); if(cat===null) return; const price = prompt('Price', p.price); if(price===null) return; p.title = title; p.category = cat; p.price = parseFloat(price); saveProducts(products); renderAdminList(); renderProducts(); }
function deleteProduct(id){ if(!confirm('Delete product?')) return; const products = getStoredProducts().filter(p=>p.id!==id); saveProducts(products); renderAdminList(); renderProducts(); }

// Checkout & payment (Razorpay) - uses sample server
async function setupCheckout(){ const form = document.getElementById('checkout-form'); if(!form) return; const total = loadCart().reduce((s,i)=>s + i.price*i.qty,0); document.getElementById('checkout-total').textContent = total;
  form.addEventListener('submit', async function(e){ e.preventDefault(); if(total<=0) return alert('Cart is empty'); // call sample backend to create order
    try{
      const res = await fetch('/create-order', {method:'POST',headers:{'Content-Type':'application/json'},body:JSON.stringify({amount: total})});
      const data = await res.json(); if(!data || !data.id){ return alert('Failed to create order'); }
      // load Razorpay script dynamically
      if(!window.Razorpay){ const s=document.createElement('script'); s.src='https://checkout.razorpay.com/v1/checkout.js'; document.body.appendChild(s); await new Promise(r=>s.onload=r); }
      const options = {
        key: data.key, // publishable key from server
        amount: data.amount, // in paise
        currency: data.currency,
        name: 'MyStore',
        description: 'Order payment',
        order_id: data.id,
        handler: function(response){ // on payment success, verify on server
          fetch('/verify-payment',{method:'POST',headers:{'Content-Type':'application/json'},body:JSON.stringify(response)})
            .then(r=>r.json()).then(j=>{ if(j.success){ localStorage.removeItem(KEY_CART); updateCartCount(); document.getElementById('payment-result').textContent = 'Payment successful! Order placed.'; document.getElementById('payment-result').style.color='green'; } else { document.getElementById('payment-result').textContent = 'Payment verification failed.'; } });
        },
        prefill: { name: document.getElementById('name').value }
      };
      const rzp = new Razorpay(options); rzp.open();
    }catch(err){ console.error(err); alert('Payment error: '+err.message); }
  });
}

// init
window.addEventListener('DOMContentLoaded', ()=>{ renderProducts(); renderProductDetail(); renderCart(); adminInit(); renderAdminList(); setupCheckout(); updateCartCount(); });

// expose functions
window.addToCart = addToCart; window.changeQty = changeQty; window.removeFromCart = removeFromCart; window.editProduct = editProduct; window.deleteProduct = deleteProduct;


/*
-- SERVER (sample) --
Save server files under folder 'server'.

FILES:
- package.json
- server.js

Run: cd server && npm install && node server.js

This sample uses Razorpay node SDK to create orders and verify payments. Set env vars RAZORPAY_KEY_ID and RAZORPAY_KEY_SECRET before running.
*/


<!-- FILE: server/package.json -->
{ "name": "mystore-server", "version":"1.0.0", "main":"server.js", "dependencies": { "express":"^4.18.2", "body-parser":"^1.20.2", "razorpay":"^2.8.0", "crypto":"^1.0.1" } }


<!-- FILE: server/server.js -->
// Sample Node.js server for creating Razorpay order and verifying payment
const express = require('express');
const bodyParser = require('body-parser');
const Razorpay = require('razorpay');
const crypto = require('crypto');

const app = express();
app.use(bodyParser.json());
app.use(express.static('..')); // serve frontend files from parent folder

const KEY_ID = process.env.RAZORPAY_KEY_ID || 'rzp_test_your_key';
const KEY_SECRET = process.env.RAZORPAY_KEY_SECRET || 'your_secret';
const razorpay = new Razorpay({ key_id: KEY_ID, key_secret: KEY_SECRET });

app.post('/create-order', async (req, res) => {
  const amount = req.body.amount || 100; // rupees
  try{
    const options = { amount: amount * 100, currency: 'INR', receipt: `rcptid_${Date.now()}` };
    const order = await razorpay.orders.create(options);
    res.json({ id: order.id, amount: order.amount, currency: order.currency, key: KEY_ID });
  }catch(err){ console.error(err); res.status(500).json({ error: 'order_failed' }); }
});

app.post('/verify-payment', (req, res) => {
          
