# NIKE-STORV
<!DOCTYPE html>
<html lang="pl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>NIKE STORE</title>
<style>
*{margin:0;padding:0;box-sizing:border-box}
body{font-family:Arial;background:#080808;color:white}
header{padding:25px 8%;display:flex;justify-content:space-between;align-items:center}
.logo{font-size:35px;font-weight:900;font-style:italic}
nav a{color:white;text-decoration:none;margin-left:25px}
.hero{text-align:center;padding:120px 20px;background:linear-gradient(120deg,#222,#050505)}
.hero h1{font-size:85px;font-weight:900}
.hero p{color:#aaa;margin:20px}
button{background:white;color:black;border:0;padding:14px 28px;border-radius:30px;font-weight:bold;cursor:pointer}
.products{padding:70px 8%}
.products h2{font-size:35px;margin-bottom:30px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(230px,1fr));gap:25px}
.card{background:#171717;border-radius:15px;overflow:hidden}
.card img{width:100%;height:230px;object-fit:cover}
.info{padding:20px}
.info h3{margin-bottom:10px}
.price{font-size:22px;font-weight:bold;margin:15px 0}
.card button{width:100%}
footer{text-align:center;padding:30px;background:#111;color:#888}
</style>
</head>
<body>

<header>
<div class="logo">NIKE.</div>
<nav>
<a href="#">HOME</a>
<a href="#buty">BUTY</a>
</nav>
</header>

<div class="hero">
<h1>JUST DO IT.</h1>
<p>DISCOVER YOUR STYLE</p>
<button onclick="location.href='#buty'">SHOP NOW</button>
</div>

<section class="products" id="buty">
<h2>NEW COLLECTION</h2>
<div class="grid">

<div class="card">
<img src="https://images.unsplash.com/photo-1542291026-7eec264c27ff?w=600">
<div class="info">
<h3>Nike Air Max</h3>
<p>Sportowy styl.</p>
<div class="price">499 zł</div>
<button onclick="buy('Nike Air Max')">BUY NOW</button>
</div>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1552346154-21d32810aba3?w=600">
<div class="info">
<h3>Nike Air Force 1</h3>
<p>Klasyczny design.</p>
<div class="price">449 zł</div>
<button onclick="buy('Nike Air Force 1')">BUY NOW</button>
</div>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1600185365483-26d7a4cc7519?w=600">
<div class="info">
<h3>Nike Dunk</h3>
<p>Styl na każdy dzień.</p>
<div class="price">529 zł</div>
<button onclick="buy('Nike Dunk')">BUY NOW</button>
</div>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1460353581641-37baddab0fa2?w=600">
<div class="info">
<h3>Nike Running</h3>
<p>Wygoda i szybkość.</p>
<div class="price">399 zł</div>
<button onclick="buy('Nike Running')">BUY NOW</button>
</div>
</div>

</div>
</section>

<footer>
NIKE STORE © 2026
</footer>

<script>
function buy(name){
alert("Wybrano: "+name);
}
</script>

</body>
</html>
