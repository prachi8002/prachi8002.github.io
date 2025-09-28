<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>House of Vaaree — Scented Candles & Aroma Lamps</title>
  <meta name="description" content="Beautiful scented candles, aroma lamps & gifts — House of Vaaree style landing store." />
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700&family=Inter:wght@300;400;600&display=swap" rel="stylesheet">
  <style>
    :root{
      --bg:#fffefb; --accent:#b76e79; --muted:#8b7b80; --card:#fff; --glass: rgba(255,255,255,0.6);
      --shadow: 0 8px 30px rgba(20,16,20,0.08);
    }
    *{box-sizing:border-box}
    body{font-family:Inter,system-ui,Segoe UI,Roboto,Arial; margin:0; background:linear-gradient(180deg,#fffefb 0%, #f6f2f3 100%); color:#2b2b2b; -webkit-font-smoothing:antialiased}
    header{display:flex;align-items:center;justify-content:space-between;padding:28px 6%;}
    .brand{display:flex;gap:14px;align-items:center}
    .logo{width:56px;height:56px;border-radius:12px;background:linear-gradient(135deg,var(--accent),#f0a6b0);display:grid;place-items:center;color:white;font-family:Playfair Display;font-size:20px;font-weight:700;box-shadow:var(--shadow)}
    .brand h1{font-family:Playfair Display;margin:0;font-size:20px}
    nav a{margin-left:20px;color:var(--muted);text-decoration:none;font-weight:600}
    .hero{display:grid;grid-template-columns:1fr 460px;gap:48px;align-items:center;padding:0 6% 40px}
    .hero .intro{max-width:720px}
    .kicker{display:inline-block;background:var(--glass);padding:6px 12px;border-radius:999px;font-weight:600;color:var(--accent);backdrop-filter: blur(6px);margin-bottom:18px}
    .hero h2{font-family:Playfair Display;font-size:46px;margin:0 0 16px;line-height:1.02}
    .hero p{color:var(--muted);margin:0 0 20px}
    .cta{display:flex;gap:12px}
    .btn{padding:12px 18px;border-radius:12px;border:0;font-weight:700;cursor:pointer}
    .btn-primary{background:var(--accent);color:white;box-shadow:0 8px 20px rgba(183,110,121,0.18)}
    .btn-ghost{background:transparent;border:1px solid rgba(0,0,0,0.06);color:#333}
    .hero-image{background:linear-gradient(180deg, rgba(247,238,240,0.9), rgba(255,255,255,0.8));border-radius:20px;padding:18px;box-shadow:var(--shadow);display:grid;place-items:center}
    .hero-image img{width:100%;border-radius:12px;display:block}

    /* product grid */
    .section{padding:40px 6%}
    .section h3{font-family:Playfair Display;margin:0 0 18px}
    .grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:20px}
    .card{background:var(--card);border-radius:14px;padding:14px;box-shadow:var(--shadow);display:flex;flex-direction:column}
    .card img{width:100%;border-radius:10px;object-fit:cover;height:200px}
    .card .meta{display:flex;justify-content:space-between;align-items:center;padding-top:10px}
    .price{font-weight:700;color:#222}
    .tag{font-size:12px;color:var(--muted)}

    /* floating cart */
    .cart-btn{position:fixed;right:22px;bottom:22px;background:linear-gradient(135deg,var(--accent),#e2a2b0);border-radius:999px;padding:14px 18px;color:white;font-weight:700;box-shadow:0 12px 30px rgba(183,110,121,0.25);cursor:pointer}
    .cart-panel{position:fixed;right:22px;bottom:80px;width:360px;max-width:calc(100% - 44px);background:var(--card);border-radius:14px;padding:16px;box-shadow:0 24px 60px rgba(20,16,20,0.14);display:none}
    .cart-panel.show{display:block}
    .cart-item{display:flex;gap:12px;align-items:center;border-bottom:1px dashed #eee;padding:12px 0}
    .cart-item img{width:56px;height:56px;border-radius:8px;object-fit:cover}
    .cart-footer{display:flex;justify-content:space-between;align-items:center;padding-top:12px}

    /* product modal */
    .modal{position:fixed;inset:0;background:rgba(10,8,10,0.45);display:none;align-items:center;justify-content:center;padding:22px}
    .modal.show{display:flex}
    .modal-card{background:var(--card);border-radius:12px;max-width:920px;width:100%;display:grid;grid-template-columns:1fr 360px;gap:18px;padding:18px}
    .modal-card img{width:100%;height:420px;object-fit:cover;border-radius:10px}
    .modal-info h4{margin:0 0 8px;font-family:Playfair Display}
    .close{background:transparent;border:0;font-size:20px;cursor:pointer}

    footer{padding:28px 6%;color:var(--muted);display:flex;justify-content:space-between;align-items:center}

    /* responsive */
    @media (max-width:900px){
      .hero{grid-template-columns:1fr;gap:24px}
      .modal-card{grid-template-columns:1fr}
      .hero h2{font-size:32px}
    }

  </style>
</head>
<body>
  <header>
    <div class="brand">
      <div class="logo">HV</div>
      <div>
        <h1>House of Vaaree</h1>
        <div style="font-size:12px;color:var(--muted)">Scented Candles & Aroma Lamps</div>
      </div>
    </div>
    <nav>
      <a href="#products">Shop</a>
      <a href="#about">About</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <section class="hero">
    <div class="intro">
      <div class="kicker">New collection — hand-poured</div>
      <h2>Make every room smell like a warm evening.</h2>
      <p>Designer scented candles, elegant aroma lamps, and carefully curated gift boxes — crafted to bring calm and personality to homes.
      </p>
      <div class="cta">
        <button class="btn btn-primary" onclick="document.getElementById('products').scrollIntoView({behavior:'smooth'})">Shop Collection</button>
        <button class="btn btn-ghost" onclick="openContact()">Contact Us</button>
      </div>
      <div style="margin-top:18px;color:var(--muted);font-size:14px">Free shipping on orders over ₹999 • 7-day returns</div>
    </div>
    <div class="hero-image">
      <img src="https://images.unsplash.com/photo-1556228453-5b8e6a6c87c7?q=80&w=1200&auto=format&fit=crop&ixlib=rb-4.0.3&s=be5e86c3f6e01b2e6f0a3b7dd4f3c7ea" alt="candles"/>
    </div>
  </section>

  <section id="products" class="section">
    <h3>Featured products</h3>
    <div class="grid" id="productGrid">
      <!-- products injected by JS -->
    </div>
  </section>

  <section id="about" class="section">
    <h3>About House of Vaaree</h3>
    <p style="max-width:800px;color:var(--muted)">We hand-pour small-batch candles using natural wax blends and essential oils. Each aroma is crafted to evoke moments — warm spice for cozy nights, floral notes for bright mornings, and wood-smoke for slow afternoons. We also design elegant aroma lamps and gift-ready sets.</p>
  </section>

  <button class="cart-btn" id="cartBtn">Cart (<span id="cartCount">0</span>)</button>
  <div class="cart-panel" id="cartPanel">
    <h4>Your cart</h4>
    <div id="cartItems"></div>
    <div class="cart-footer">
      <div style="font-weight:700">Total: ₹<span id="cartTotal">0</span></div>
      <button class="btn btn-primary" onclick="checkout()">Checkout</button>
    </div>
  </div>

  <div class="modal" id="modal">
    <div class="modal-card">
      <div>
        <img id="modalImg" src="" alt=""/>
      </div>
      <div class="modal-info">
        <div style="display:flex;justify-content:space-between;align-items:center">
          <h4 id="modalTitle">Title</h4>
          <button class="close" onclick="closeModal()">✕</button>
        </div>
        <div id="modalPrice" style="font-weight:700;margin-bottom:8px">₹499</div>
        <div id="modalDesc" style="color:var(--muted);margin-bottom:12px">Description</div>
        <div style="display:flex;gap:8px;align-items:center;margin-bottom:12px">
          <label>Quantity</label>
          <input id="modalQty" type="number" value="1" min="1" style="width:70px;padding:6px;border-radius:8px;border:1px solid #eee" />
        </div>
        <div style="display:flex;gap:8px">
          <button class="btn btn-primary" onclick="addModalToCart()">Add to cart</button>
          <button class="btn btn-ghost" onclick="buyNow()">Buy now</button>
        </div>
      </div>
    </div>
  </div>

  <footer>
    <div>© House of Vaaree • Handcrafted in India</div>
    <div style="display:flex;gap:10px;align-items:center">
      <a href="#contact" style="text-decoration:none;color:var(--muted)">Contact</a>
      <a href="#" style="text-decoration:none;color:var(--muted)">Instagram</a>
    </div>
  </footer>

  <script>
    // Sample product data — replace images/prices/descriptions with your real items
    const products = [
      {id:1,title:'Rose & Sandalwood Candle',price:799,img:'https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?q=80&w=1200&auto=format&fit=crop&ixlib=rb-4.0.3&s=0a6b2b9f2b3ff1e2d6a6b0b8c9d9f111',tag:'Best seller',desc:'Hand-poured soy wax, notes of rose, vanilla and sandalwood. Burns ~40 hrs.'},
      {id:2,title:'Citrus Zest Candle',price:599,img:'https://images.unsplash.com/photo-1558980664-10b610b6d5d7?q=80&w=1200&auto=format&fit=crop&ixlib=rb-4.0.3&s=2e2c9b6a8b1f1d3c5c3a7d5a9b6c5a11',tag:'Fresh',desc:'Bright citrus blend — lemon, bergamot, and a hint of jasmine.'},
      {id:3,title:'Sandalwood Aroma Lamp',price:2299,img:'https://images.unsplash.com/photo-1507668077129-56f2f3b0d0c1?q=80&w=1200&auto=format&fit=crop&ixlib=rb-4.0.3&s=3c1a8d6b7f2c4a8d5c6e7f9a8b1c2d33',tag:'Premium',desc:'Ceramic aroma lamp with wooden base. Perfect for essential oils.'},
      {id:4,title:'Lavender Calm Candle',price:649,img:'https://images.unsplash.com/photo-1506086679527-8f4b2c3d0f7a?q=80&w=1200&auto=format&fit=crop&ixlib=rb-4.0.3&s=6c0f1a2b3d4e5f6a7b8c9d0e1f2a3b44',tag:'Sleep aid',desc:'Relaxing lavender with chamomile notes for restful sleep.'},
      {id:5,title:'Gift Box — Mini Trio',price:1199,img:'https://images.unsplash.com/photo-1616627562690-3f6c9b8e5f8b?q=80&w=1200&auto=format&fit=crop&ixlib=rb-4.0.3&s=8f9e7b6c5d4a3b2c1e0f9a8b7c6d5e44',tag:'Gift',desc:'Three mini candles in a curated gift box — ready to present.'},
      {id:6,title:'Wood & Smoke Candle',price:899,img:'https://images.unsplash.com/photo-1454165804606-c3d57bc86b40?q=80&w=1200&auto=format&fit=crop&ixlib=rb-4.0.3&s=1a2b3c4d5e6f7g8h9i0j1k2l3m4n5o66',tag:'Earthy',desc:'Deep smoky and woody notes for moody evenings.'}
    ];

    const productGrid = document.getElementById('productGrid');
    const cartBtn = document.getElementById('cartBtn');
    const cartPanel = document.getElementById('cartPanel');
    const cartCount = document.getElementById('cartCount');
    const cartItemsEl = document.getElementById('cartItems');
    const cartTotalEl = document.getElementById('cartTotal');

    let cart = JSON.parse(localStorage.getItem('hov_cart') || '[]');

    function renderProducts(){
      productGrid.innerHTML = '';
      products.forEach(p=>{
        const card = document.createElement('div'); card.className='card';
        card.innerHTML = `
          <img src="${p.img}" alt="${p.title}" />
          <div class="meta">
            <div>
              <div style="font-weight:700">${p.title}</div>
              <div class="tag">${p.tag}</div>
            </div>
            <div style="text-align:right">
              <div class="price">₹${p.price}</div>
              <div style="margin-top:8px"><button class="btn btn-ghost" onclick='openModal(${p.id})'>View</button></div>
            </div>
          </div>`;
        productGrid.appendChild(card);
      })
    }

    function openModal(id){
      const p = products.find(x=>x.id===id);
      if(!p) return;
      document.getElementById('modalImg').src = p.img;
      document.getElementById('modalTitle').innerText = p.title;
      document.getElementById('modalPrice').innerText = '₹' + p.price;
      document.getElementById('modalDesc').innerText = p.desc;
      document.getElementById('modalQty').value = 1;
      document.getElementById('modal').classList.add('show');
      document.getElementById('modal').dataset.product = id;
    }
    function closeModal(){ document.getElementById('modal').classList.remove('show'); }

    function addModalToCart(){
      const id = Number(document.getElementById('modal').dataset.product);
      const qty = Number(document.getElementById('modalQty').value) || 1;
      addToCart(id,qty);
      closeModal();
    }

    function addToCart(id,qty=1){
      const p = products.find(x=>x.id===id);
      if(!p) return;
      const existing = cart.find(i=>i.id===id);
      if(existing) existing.qty += qty;
      else cart.push({id:id,qty:qty});
      saveCart();
      renderCart();
    }

    function renderCart(){
      cartCount.innerText = cart.reduce((s,i)=>s+i.qty,0);
      localStorage.setItem('hov_cart',JSON.stringify(cart));
      cartItemsEl.innerHTML = '';
      if(cart.length===0) cartItemsEl.innerHTML = '<div style="color:var(--muted);padding:8px 0">Your cart is empty.</div>';
      let total = 0;
      cart.forEach(item=>{
        const p = products.find(x=>x.id===item.id);
        total += p.price * item.qty;
        const div = document.createElement('div'); div.className='cart-item';
        div.innerHTML = <img src="${p.img}" alt=""/><div style="flex:1"><div style="font-weight:700">${p.title}</div><div style="color:var(--muted);font-size:13px">₹${p.price} × ${item.qty}</div></div><div><button onclick='removeFromCart(${item.id})' style="border:0;background:transparent;cursor:pointer">Remove</button></div>;
        cartItemsEl.appendChild(div);
      });
      cartTotalEl.innerText = total;
    }

    function removeFromCart(id){
      cart = cart.filter(i=>i.id!==id);
      saveCart(); renderCart();
    }

    function saveCart(){ localStorage.setItem('hov_cart',JSON.stringify(cart)); }

    cartBtn.addEventListener('click',()=>{ cartPanel.classList.toggle('show'); renderCart(); })

    function checkout(){
      if(cart.length===0){ alert('Your cart is empty'); return; }
      // Placeholder: integrate payment gateway (Razorpay / Stripe)
      alert('Checkout placeholder. Replace this with payment gateway integration. Total: ₹' + cart.reduce((s,i)=> s + (products.find(p=>p.id===i.id).price * i.qty),0));
    }

    function buyNow(){
      const id = Number(document.getElementById('modal').dataset.product);
      const qty = Number(document.getElementById('modalQty').value) || 1;
      cart = [{id:id,qty:qty}]; saveCart(); renderCart(); closeModal(); cartPanel.classList.add('show');
    }

    function openContact(){ location.hash = '#contact'; document.getElementById('contactSection')?.scrollIntoView({behavior:'smooth'}) }

    // initial render
    renderProducts(); renderCart();

    // simple analytics-friendly: log clicks for you to replace with real analytics
    document.addEventListener('click', (e)=>{
      if(e.target.closest('.btn-primary')){
        // console.log('primary-click');
      }
    })

    // Contact section creation (insert at end of body) — lightweight form
    const contactHTML = `
      <section id="contactSection" style="padding:28px 6%;background:linear-gradient(180deg,#fff 0%, #f8f6f6 100%);">
        <h3 id="contact">Get in touch</h3>
        <p style="color:var(--muted);max-width:800px">Questions about orders, wholesale or custom scents? Drop us a message and we'll reply within 24 hours.</p>
        <form id="contactForm" style="max-width:720px;display:grid;gap:8px;margin-top:12px">
          <input name="name" placeholder="Your name" required style="padding:12px;border-radius:8px;border:1px solid #eee" />
          <input name="email" placeholder="Email" type="email" required style="padding:12px;border-radius:8px;border:1px solid #eee" />
          <textarea name="message" placeholder="Message" required style="padding:12px;border-radius:8px;border:1px solid #eee;min-height:120px"></textarea>
          <div style="display:flex;gap:8px;align-items:center">
            <button class="btn btn-primary" type="submit">Send message</button>
            <div style="color:var(--muted);font-size:13px">Or email: hello@houseofvaaree.com</div>
          </div>
        </form>
      </section>
    `;

    document.body.insertAdjacentHTML('beforeend', contactHTML);
    document.getElementById('contactForm').addEventListener('submit', (e)=>{
      e.preventDefault();
      alert('Thanks — message received. Replace this alert with your form backend (Email or API)');
      e.target.reset();
    });

  </script>
</body>
</html>
