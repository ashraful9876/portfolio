# portfolio
Ashraful Islam’s premium design portfolio — Business cards, branding, and custom illustrations.
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ashraful | Premium Design Portfolio</title>
<style>
:root {
    --bg-color: #0b0b0d;
    --card-bg: #141417;
    --accent: #1dbf73;
    --text-main: #ffffff;
    --text-muted: #94a3b8;
    --font-main: 'Inter', 'Segoe UI', Roboto, sans-serif;
    --border: rgba(255, 255, 255, 0.08);
}
* { box-sizing: border-box; margin:0; padding:0; }
body { background-color: var(--bg-color); color: var(--text-main); font-family: var(--font-main); line-height:1.6; }
a { text-decoration:none; color:inherit; transition:0.3s; }
nav { display:flex; justify-content:space-between; align-items:center; padding:20px 8%; background:rgba(11,11,13,0.95); backdrop-filter: blur(10px); position:sticky; top:0; z-index:1000; border-bottom:1px solid var(--border); }
.logo { font-size:1.4rem; font-weight:800; letter-spacing:-0.5px; }
.logo span { color:var(--accent); }
.nav-links { display:flex; gap:30px; align-items:center; }
.nav-links a { font-size:0.9rem; font-weight:500; color:var(--text-muted); }
.nav-links a:hover { color:var(--accent); }
.cta-btn { background-color:var(--accent); color:#000; padding:10px 24px; border-radius:6px; font-weight:700; font-size:0.85rem; }
.cta-btn:hover { transform:translateY(-2px); box-shadow:0 10px 20px rgba(29,191,115,0.2); }
header { text-align:center; padding:120px 20px; max-width:900px; margin:0 auto; }
header span { color:var(--accent); font-weight:700; font-size:0.8rem; letter-spacing:2px; text-transform:uppercase; }
h1 { font-size:clamp(2.5rem,6vw,4.5rem); margin:20px 0; line-height:1.1; font-weight:800; letter-spacing:-2px; }
.subtitle { font-size:1.2rem; color:var(--text-muted); margin-bottom:40px; max-width:600px; margin-left:auto; margin-right:auto; }
.container { padding:40px 8% 100px; }
.section-header { display:flex; align-items:center; gap:20px; margin:60px 0 30px; }
.section-header h2 { font-size:1.8rem; font-weight:700; }
.line { flex-grow:1; height:1px; background:var(--border); }
.grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(300px,1fr)); gap:30px; }
.card { background:var(--card-bg); border-radius:12px; overflow:hidden; transition:0.4s; border:1px solid var(--border); cursor:pointer; }
.card:hover { transform:translateY(-10px); border-color:var(--accent); }
.card-img { width:100%; height:260px; display:flex; align-items:center; justify-content:center; overflow:hidden; position:relative; }
.card-img img { width:100%; height:100%; object-fit:cover; opacity:0.85; transition:0.5s; position:absolute; top:0; left:0; }
.card-info { padding:25px; }
.card-info h3 { font-size:1.25rem; margin-bottom:8px; }
.card-info p { color:var(--text-muted); font-size:0.9rem; }
.lightbox { display:none; position:fixed; z-index:2000; padding-top:60px; left:0; top:0; width:100%; height:100%; background-color:rgba(0,0,0,0.9); }
.lightbox-content { margin:auto; display:block; max-width:80%; max-height:80%; }
.close-lightbox, .prev, .next { position:absolute; top:50%; color:#fff; font-size:40px; font-weight:bold; cursor:pointer; user-select:none; }
.close-lightbox { top:30px; right:45px; font-size:50px; }
.prev { left:30px; transform:translateY(-50%); }
.next { right:30px; transform:translateY(-50%); }
footer { text-align:center; padding:80px 20px; border-top:1px solid var(--border); color:var(--text-muted); }
.footer-logo { font-size:1.2rem; font-weight:800; color:var(--text-main); margin-bottom:15px; }
@media(max-width:768px){.nav-links{display:none;} header{padding:80px 20px;} h1{font-size:2.8rem;}}
</style>
</head>
<body>

<nav>
<div class="logo">ASHRAFUL<span>.</span></div>
<div class="nav-links">
<a href="#business-cards">Business Cards</a>
<a href="#stationery">Stationery</a>
<a href="#illustrations">Illustrations</a>
</div>
<a href="https://www.fiverr.com/mst_baby" target="_blank" class="cta-btn">Hire Me</a>
</nav>

<header>
<span>Expert Brand Designer</span>
<h1>Minimal, Luxury & Professional <span>Identities</span></h1>
<p class="subtitle">I craft high-end business cards, full brand stationery, and custom vector illustrations for modern brands.</p>
<a href="#business-cards" style="border:1px solid #333;padding:12px 30px;border-radius:50px;font-weight:600;font-size:0.9rem;">View Portfolio</a>
</header>

<div class="container">

<div id="business-cards" class="section-header"><h2>Business Cards</h2><div class="line"></div></div>
<div class="grid">
    <div class="card" onclick="openLightbox(['images/business-card1.jpg','images/business-card1b.jpg'])">
        <div class="card-img"><img src="images/business-card1.jpg" alt="Luxury Gold Concept"></div>
        <div class="card-info"><h3>Luxury Gold Concept</h3><p>Premium matte finish with gold foil accents.</p></div>
    </div>
    <div class="card" onclick="openLightbox(['images/business-card2.jpg','images/business-card2b.jpg','images/business-card2c.jpg'])">
        <div class="card-img"><img src="images/business-card2.jpg" alt="Modern Corporate"></div>
        <div class="card-info"><h3>Modern Corporate</h3><p>Clean, typography-focused professional identity.</p></div>
    </div>
</div>

<div id="stationery" class="section-header"><h2>Stationery</h2><div class="line"></div></div>
<div class="grid">
    <div class="card" onclick="openLightbox(['images/stationery1.jpg','images/stationery1b.jpg'])">
        <div class="card-img"><img src="images/stationery1.jpg" alt="Full Branding Kit"></div>
        <div class="card-info"><h3>Full Branding Kit</h3><p>Matching letterheads, envelopes, and folders.</p></div>
    </div>
</div>

<div id="illustrations" class="section-header"><h2>Illustrations</h2><div class="line"></div></div>
<div class="grid">
    <div class="card" onclick="openLightbox(['images/illustration1.jpg','images/illustration1b.jpg'])">
        <div class="card-img"><img src="images/illustration1.jpg" alt="Custom Vector Art"></div>
        <div class="card-info"><h3>Custom Vector Art</h3><p>Unique character and icon designs for digital use.</p></div>
    </div>
</div>

</div>

<!-- LIGHTBOX -->
<div id="lightbox" class="lightbox">
    <span class="close-lightbox" onclick="closeLightbox()">&times;</span>
    <span class="prev" onclick="prevSlide()">&#10094;</span>
    <span class="next" onclick="nextSlide()">&#10095;</span>
    <img class="lightbox-content" id="lightbox-img">
</div>

<script>
let slides = [];
let currentIndex = 0;

function openLightbox(imgArray){
    slides = imgArray;
    currentIndex = 0;
    document.getElementById('lightbox-img').src = slides[currentIndex];
    document.getElementById('lightbox').style.display = 'block';
}

function closeLightbox(){
    document.getElementById('lightbox').style.display = 'none';
}

function nextSlide(){
    currentIndex = (currentIndex + 1) % slides.length;
    document.getElementById('lightbox-img').src = slides[currentIndex];
}

function prevSlide(){
    currentIndex = (currentIndex - 1 + slides.length) % slides.length;
    document.getElementById('lightbox-img').src = slides[currentIndex];
}
</script>

<footer>
<div class="footer-logo">ASHRAFUL<span>.</span></div>
<p>© 2025 Ashraful Design. All Rights Reserved.</p>
<p style="margin-top:10px;font-size:0.8rem;color:var(--accent);">Exclusively available on Fiverr</p>
</footer>

</body>
</html>