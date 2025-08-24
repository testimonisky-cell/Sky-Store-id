GNU nano 8.6                                                                       index.html                                                                                  <!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Sky Store - Stylish Shop</title>
<style>
/* ===== RESET & BODY ===== */
* { margin:0; padding:0; box-sizing:border-box; font-family: Arial, sans-serif; }
body { background:#f0f2f5; color:#333; scroll-behavior:smooth; }

/* ===== NAVBAR ===== */
.navbar { background:#111; color:gold; padding:15px 30px; display:flex; justify-content:space-between; align-items:center; position:sticky; top:0; z-index:1000; }
.navbar h1 { cursor:pointer; font-size:24px; }
.navbar nav a { color:gold; margin-left:15px; text-decoration:none; font-weight:bold; transition:0.3s; }
.navbar nav a:hover { color:#00ffcc; }

/* ===== CATEGORY FILTER ===== */
.category-filter { display:flex; justify-content:center; gap:15px; margin:20px 0; flex-wrap:wrap; }
.category-filter button { padding:8px 16px; border:none; border-radius:6px; cursor:pointer; background:gold; font-weight:bold; transition:0.3s; }
.category-filter button:hover { background:#00bfa5; color:white; }

/* ===== SLIDER ===== */
.slider-container { position:relative; width:90%; max-width:700px; overflow:hidden; border-radius:12px; margin:20px auto; }
.slides { display:flex; transition:0.5s; }
.slides img { width:100%; border-radius:12px; }
.slider-container button { position:absolute; top:50%; transform:translateY(-50%); background:rgba(0,0,0,0.5); color:white; font-size:24px; padding:10px; border:none; cursor:po>
.slider-container .prev { left:10px; }
.slider-container .next { right:10px; }

/* ===== PRODUCT GRID ===== */
.product-grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(250px,1fr)); gap:20px; padding:20px; }
.product-card { background:white; border-radius:10px; padding:15px; text-align:center; box-shadow:0 4px 12px rgba(0,0,0,0.15); transition:transform 0.3s, box-shadow 0.3s; }
.product-card:hover { transform:translateY(-5px); box-shadow:0 8px 20px rgba(0,0,0,0.2); }
.product-card img { width:100%; border-radius:8px; }
.price { color:green; font-weight:bold; margin:10px 0; }
.button-group { display:flex; justify-content:center; gap:10px; margin-top:10px; }
.button-group button { padding:8px 12px; border:none; border-radius:8px; cursor:pointer; background:gold; font-weight:bold; transition:0.3s; }
.button-group button:hover { background:#00bfa5; color:white; }

/* ===== SECTIONS ===== */
section { padding:50px 20px; max-width:1000px; margin:auto; opacity:0; transform:translateY(50px); transition:0.8s; }
section.visible { opacity:1; transform:translateY(0); }
h2.section-title { text-align:center; margin-bottom:30px; font-size:28px; color:#00796b; }

/* ===== CART POPUP ===== */
.cart-popup { position:fixed; top:80px; right:30px; background:white; padding:20px; border-radius:10px; box-shadow:0 4px 12px rgba(0,0,0,0.3); display:none; z-index:2000; max-w>

/* ===== BACK TO TOP ===== */
#backToTop { position:fixed; bottom:30px; right:30px; padding:10px 15px; background:#00796b; color:white; border:none; border-radius:8px; cursor:pointer; display:none; }

/* ===== FOOTER ===== */
footer { text-align:center; padding:20px; background:#111; color:gold; margin-top:40px; }

/* ===== HOVER & TRANSITION ===== */
button, .category-filter button { transition: all 0.3s ease; }
</style>
</head>
<body>

<!-- NAVBAR -->
<header class="navbar">
  <h1 onclick="window.scrollTo(0,0)">✧Sky Store✧</h1>
  <nav><a href="#" onclick="toggleCart()">🛒 Keranjang</a></nav>
</header>

<!-- CATEGORY FILTER -->                                                                                                                                                         <div class="category-filter">                                                                                                                                                      <button onclick="filterCategory('all')">Semua</button>
  <button onclick="filterCategory('Baju')">Baju</button>                                                                                                                           <button onclick="filterCategory('Kaos')">Kaos</button>                                                                                                                           <button onclick="filterCategory('Jaket')">Jaket</button>
</div>

<!-- SLIDER -->
<div class="slider-container">
  <div class="slides">
    <img src="https://raw.githubusercontent.com/NdikzDatabase/Database/main/Database/1755612729218-tdft7y.jpg" alt="Promo 1">
    <img src="https://raw.githubusercontent.com/NdikzDatabase/Database/main/Database/1755612711971-5jl9vx.jpg" alt="Promo 2">
    <img src="https://raw.githubusercontent.com/NdikzDatabase/Database/main/Database/1755612697709-w04mvm.jpg" alt="Promo 3">
  </div>
  <button class="prev" onclick="prevSlide()">‹</button>
  <button class="next" onclick="nextSlide()">›</button>
</div>

<!-- PRODUCT GRID -->
<main class="product-grid" id="productGrid">
  <div class="product-card" data-category="Baju">
    <img src="https://raw.githubusercontent.com/NdikzDatabase/Database/main/Database/1755612684556-1lmqsu.jpg" alt="Baju Keren">
    <h2>Baju Keren</h2>
    <p class="price">Rp 150.000</p>
    <div class="button-group">
      <button onclick="addToCart('Baju Keren',150000)">Tambah ke Keranjang</button>
      <button onclick="buyNow('Baju Keren',150000)">Beli Sekarang</button>
    </div>
  </div>
  <div class="product-card" data-category="Kaos">
    <img src="https://files.catbox.moe/ff65du.jpg" alt="Kaos Stylish">
    <h2>Kaos Stylish</h2>
    <p class="price">Rp 100.000</p>
    <div class="button-group">
      <button onclick="addToCart('Kaos Stylish',100000)">Tambah ke Keranjang</button>
      <button onclick="buyNow('Kaos Stylish',100000)">Beli Sekarang</button>
    </div>
  </div>
  <div class="product-card" data-category="Jaket">
    <img src="https://files.catbox.moe/glf9th.jpg" alt="Jaket Trendy">
    <h2>Jaket Trendy</h2>
    <p class="price">Rp 250.000</p>
    <div class="button-group">
      <button onclick="addToCart('Jaket Trendy',250000)">Tambah ke Keranjang</button>
      <button onclick="buyNow('Jaket Trendy',250000)">Beli Sekarang</button>
    </div>
  </div>
</main>

<!-- CART POPUP -->
<div class="cart-popup" id="cartPopup"></div>

<!-- BACK TO TOP -->
<button id="backToTop" onclick="window.scrollTo({top:0, behavior:'smooth'})">↑ Atas</button>

<!-- FOOTER -->
<footer>&copy; 2025 Sky Store | Kontak: 085211069474 | IG: @vynxsky</footer>

<script>
// ===== KERANJANG =====
let cart = [];
function addToCart(name, price){ cart.push({name,price,qty:1}); alert(name+" ditambahkan ke keranjang!"); updateCartPopup(); }
function toggleCart(){ const popup=document.getElementById('cartPopup'); if(!popup) return; popup.style.display = popup.style.display==='block'?'none':'block'; updateCartPopup(>
function updateCartPopup(){
  const popup=document.getElementById('cartPopup');
  if(!popup) return;
  if(cart.length===0){ popup.innerHTML='Keranjang kosong'; return; }
  let html='<strong>Keranjang:</strong><br>';
  let total=0;
  cart.forEach((item,i)=>{
    html+=`${i+1}. ${item.name} - Rp ${item.price} x ${item.qty}
      <button onclick="changeQty(${i},1)">+</button>
      <button onclick="changeQty(${i},-1)">-</button>
      <button onclick="removeFromCart(${i})">Hapus</button><br>`;
    total+=item.price*item.qty;
  });
  html+=`<br><strong>Total: Rp ${total}</strong>`;
  popup.innerHTML=html;
}

// ===== KERANJANG LANJUTAN =====
function removeFromCart(index){ cart.splice(index,1); updateCartPopup(); }
function changeQty(index, delta){ if(cart[index]){ cart[index].qty+=delta; if(cart[index].qty<1) cart[index].qty=1; updateCartPopup(); } }

// ===== FILTER KATEGORI =====
function filterCategory(category){
  document.querySelectorAll('.product-card').forEach(p=>{
    p.style.display = (category==='all' || p.dataset.category===category)? 'block':'none';
  });
}

// ===== SLIDER =====
let slideIndex = 0;
const slides = document.querySelector('.slides');
function showSlide(n){
  if(!slides) return;
  if(n >= slides.children.length) slideIndex=0;
  if(n < 0) slideIndex=slides.children.length-1;
  slides.style.transform = `translateX(${-slideIndex*100}%)`;
}
function nextSlide(){ slideIndex++; showSlide(slideIndex); }
function prevSlide(){ slideIndex--; showSlide(slideIndex); }
// otomatis slider + pause saat hover
let sliderInterval;
function startSlider(){ sliderInterval=setInterval(()=>{ slideIndex++; showSlide(slideIndex); },5000); }
function stopSlider(){ clearInterval(sliderInterval); }
const sliderContainer=document.querySelector('.slider-container');
if(sliderContainer){
  sliderContainer.addEventListener('mouseenter', stopSlider);
  sliderContainer.addEventListener('mouseleave', startSlider);
}
startSlider();

// ===== BUY VIA WHATSAPP =====
function buyNow(name, price){
  const phone="6285211069474"; // ganti nomor WA toko
  if(confirm(`Apakah kamu yakin ingin membeli ${name} seharga Rp ${price}?`)){
    const message=`Halo, saya ingin membeli ${name} seharga Rp ${price}`;
    window.open(`https://wa.me/${phone}?text=${encodeURIComponent(message)}`,"_blank");
  }
}
                                                                                                                                                                                 // ===== BACK TO TOP =====
const backBtn=document.getElementById('backToTop');                                                                                                                              window.addEventListener('scroll', ()=>{
  if(backBtn) backBtn.style.display=window.scrollY>300?'block':'none';
});
if(backBtn){
  backBtn.addEventListener('click', ()=>{ window.scrollTo({top:0, behavior:'smooth'}); });
}

// ===== ANIMASI SECTION SAAT SCROLL =====
document.querySelectorAll('section').forEach(section=>{
  const observer=new IntersectionObserver(entries=>{
    entries.forEach(entry=>{
      if(entry.isIntersecting) entry.target.classList.add('visible');
    });
  },{threshold:0.1});
  observer.observe(section);
});

// ===== FALLBACK GAMBAR =====
document.querySelectorAll('.product-card img, .slides img').forEach(img=>{
  img.onerror=()=>{ img.src='https://via.placeholder.com/300x300?text=No+Image'; };
});
</script>
</body>
</html>
