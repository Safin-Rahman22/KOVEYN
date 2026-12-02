KOVEYN/
│
├── index.html   
<!DOCTYPE html>
<html lang="en">
<head>
<meta name="google-site-verification" content="4acStBmGM6rAEhqe3Izr4OHuIIS4tT5RQx945jBo49w" />

<title>KOVEYN Luxury Underwear</title>

<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
}

body{
background:#0b0b0b;
color:#fff;
font-family:'Inter',sans-serif;
overflow-x:hidden;
}

.navbar{
position:fixed;
top:0;
width:100%;
padding:25px 7%;
display:flex;
justify-content:space-between;
background:rgba(0,0,0,.6);
backdrop-filter:blur(15px);
z-index:999;
}

.logo{
font-family:'Playfair Display',serif;
font-size:32px;
letter-spacing:5px;
color:#d4af37;
}

.nav-links{
display:flex;
gap:30px;
}

.nav-links a{
text-decoration:none;
color:white;
font-size:15px;
}

.hero{
min-height:100vh;
display:flex;
align-items:center;
justify-content:center;
padding:120px 8%;
}

.hero-content{
display:grid;
grid-template-columns:1fr 1fr;
gap:60px;
align-items:center;
width:100%;
max-width:1400px;
}

.viewer-container{
position:relative;
}

.viewer{
width:100%;
max-width:700px;
margin:auto;
cursor:grab;
user-select:none;
}

.viewer img{
width:100%;
display:block;
pointer-events:none;
filter:drop-shadow(0 0 50px rgba(212,175,55,.15));
}

.drag-indicator{
position:absolute;
bottom:20px;
left:50%;
transform:translateX(-50%);
background:rgba(255,255,255,.08);
padding:12px 20px;
border-radius:30px;
backdrop-filter:blur(10px);
font-size:14px;
}

.content h1{
font-family:'Playfair Display',serif;
font-size:76px;
line-height:1;
margin-bottom:25px;
}

.gold{
color:#d4af37;
}

.content p{
font-size:18px;
line-height:1.7;
opacity:.8;
max-width:500px;
margin-bottom:30px;
}

.price{
font-size:34px;
margin-bottom:30px;
font-weight:600;
}

.btn{
display:inline-block;
padding:16px 40px;
background:#d4af37;
color:#000;
font-weight:700;
text-decoration:none;
border-radius:50px;
transition:.3s;
}

.btn:hover{
transform:translateY(-3px);
box-shadow:0 15px 30px rgba(212,175,55,.3);
}

.features{
display:flex;
gap:20px;
margin-top:50px;
flex-wrap:wrap;
}

.feature{
background:#151515;
padding:15px 20px;
border-radius:12px;
}

.section{
padding:100px 8%;
text-align:center;
}

.section h2{
font-family:'Playfair Display',serif;
font-size:55px;
margin-bottom:50px;
}

.cards{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
gap:30px;
}

.card{
background:#121212;
padding:40px;
border-radius:20px;
transition:.3s;
}

.card:hover{
transform:translateY(-10px);
border:1px solid #d4af37;
}

footer{
padding:40px;
text-align:center;
border-top:1px solid #222;
}

@media(max-width:900px){

.hero-content{
grid-template-columns:1fr;
}

.content{
text-align:center;
}

.content h1{
font-size:52px;
}

.features{
justify-content:center;
}

}
</style>
</head>

<body>

<nav class="navbar">
<div class="logo">KOVEYN</div>

<div class="nav-links">
<a href="#">Home</a>
<a href="#">Collection</a>
<a href="#">About</a>
<a href="#">Contact</a>
</div>
</nav>

<section class="hero">

<div class="hero-content">

<div class="viewer-container">

<div class="viewer">
<img id="product-image" src="images/1.webp">
</div>

<div class="drag-indicator">
← Drag to Rotate 360°
</div>

</div>

<div class="content">

<h1>
Luxury<br>
<span class="gold">Redefined.</span>
</h1>

<p>
KOVEYN delivers premium comfort engineered from
ultra-soft fabrics and crafted with a tailored fit
for everyday confidence.
</p>

<div class="price">$39.99</div>

<a href="#" class="btn">
SHOP NOW
</a>

<div class="features">

<div class="feature">Premium Cotton</div>

<div class="feature">Breathable Fabric</div>

<div class="feature">4-Way Stretch</div>

<div class="feature">Luxury Fit</div>

</div>

</div>

</div>

</section>

<section class="section">

<h2>Why KOVEYN</h2>

<div class="cards">

<div class="card">
<h3>Maximum Comfort</h3>
<p>Ultra-soft premium materials made for all-day wear.</p>
</div>

<div class="card">
<h3>Luxury Design</h3>
<p>Minimalist styling with premium detailing.</p>
</div>

<div class="card">
<h3>Performance Fit</h3>
<p>Engineered support with unrestricted movement.</p>
</div>

</div>

</section>

<footer>
© 2026 KOVEYN. Crafted for Confidence.
</footer>

<script>

const totalFrames = 36;

const frames = [];

for(let i=1;i<=totalFrames;i++){

frames.push(`images/${i}.webp`);

}

const image = document.getElementById('product-image');

let currentFrame = 0;
let isDragging = false;
let startX = 0;

function updateFrame(index){

index = (index + totalFrames) % totalFrames;

currentFrame = index;

image.src = frames[currentFrame];
}

const viewer = document.querySelector('.viewer');

viewer.addEventListener('mousedown',(e)=>{

isDragging=true;
startX=e.clientX;

});

window.addEventListener('mouseup',()=>{

isDragging=false;

});

window.addEventListener('mousemove',(e)=>{

if(!isDragging) return;

const diff=e.clientX-startX;

if(Math.abs(diff)>10){

if(diff>0){

updateFrame(currentFrame+1);

}else{

updateFrame(currentFrame-1);

}

startX=e.clientX;

}

});

viewer.addEventListener('touchstart',(e)=>{

startX=e.touches[0].clientX;

});

viewer.addEventListener('touchmove',(e)=>{

const diff=e.touches[0].clientX-startX;

if(Math.abs(diff)>10){

if(diff>0){

updateFrame(currentFrame+1);

}else{

updateFrame(currentFrame-1);

}

startX=e.touches[0].clientX;

}

});

</script>

</body>
</html>

├── cart.html           
├── checkout.html      
│
├── css/
│   └── style.css
│.sizes{
display:flex;
gap:12px;
margin:15px 0 30px;
}

.size-btn{
padding:12px 20px;
background:#171717;
border:1px solid #333;
color:white;
cursor:pointer;
border-radius:10px;
}

.size-btn.active{
background:#d4af37;
color:black;
}

.colors{
display:flex;
gap:15px;
margin:15px 0 35px;
}

.color{
width:35px;
height:35px;
border-radius:50%;
cursor:pointer;
transition:.3s;
}

.color.active{
transform:scale(1.2);
box-shadow:0 0 20px #d4af37;
}

.cart-button{
cursor:pointer;
font-size:18px;
}

#cart-count{
background:#d4af37;
color:black;
padding:3px 8px;
border-radius:20px;
margin-left:8px;
font-weight:bold;
}

.cart-drawer{
position:fixed;
right:-420px;
top:0;
width:420px;
height:100%;
background:#111;
z-index:9999;
transition:.4s;
display:flex;
flex-direction:column;
}

.cart-drawer.open{
right:0;
}

.cart-header{
padding:25px;
display:flex;
justify-content:space-between;
border-bottom:1px solid #333;
}

.cart-item{
padding:20px;
border-bottom:1px solid #222;
}

.cart-footer{
margin-top:auto;
padding:25px;
}

.checkout-btn{
width:100%;
padding:15px;
background:#d4af37;
border:none;
font-weight:bold;
cursor:pointer;
}
├── js/
│   └── store.js
│<script>

let selectedSize = "S";
let selectedColor = "Black";

const cart = [];

document.querySelectorAll('.size-btn').forEach(btn=>{

btn.addEventListener('click',()=>{

document.querySelectorAll('.size-btn')
.forEach(b=>b.classList.remove('active'));

btn.classList.add('active');

selectedSize = btn.innerText;

});

});

document.querySelectorAll('.color').forEach(color=>{

color.addEventListener('click',()=>{

document.querySelectorAll('.color')
.forEach(c=>c.classList.remove('active'));

color.classList.add('active');

selectedColor = color.dataset.color;

});

});

function updateCart(){

let html = '';
let total = 0;

cart.forEach(item=>{

total += item.price;

html += `
<div class="cart-item">

<h3>${item.name}</h3>

<p>
Size: ${item.size}
</p>

<p>
Color: ${item.color}
</p>

<p>
$${item.price}
</p>

</div>
`;

});

document.getElementById('cartItems').innerHTML=html;

document.getElementById('cartTotal').textContent=
total.toFixed(2);

document.getElementById('cart-count').textContent=
cart.length;

}

document.getElementById('addToCart')
.addEventListener('click',()=>{

cart.push({

name:'KOVEYN Luxury Boxer',

price:39.99,

size:selectedSize,

color:selectedColor

});

updateCart();

document.getElementById('cartDrawer')
.classList.add('open');

});

document.querySelector('.cart-button')
.addEventListener('click',()=>{

document.getElementById('cartDrawer')
.classList.add('open');

});

document.getElementById('closeCart')
.addEventListener('click',()=>{

document.getElementById('cartDrawer')
.classList.remove('open');

});

</script>
└── images/
    ├── 1.webp
    ├── 2.webp
    ├── ...
    └── 36.web
</body>
</html>
