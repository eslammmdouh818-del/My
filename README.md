<!DOCTYPE html>

<html lang="en">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>HANEEN Design House</title>

<style>

body {margin:0;font-family:Arial;background:#f8f8ff;}

header {background:#a7c7e7;padding:20px;text-align:center;color:white;font-size:24px;font-weight:bold;}

.hero {text-align:center;padding:60px 20px;background:linear-gradient(135deg,#a7c7e7,#f7c6d9);color:white;}

.btn {background:white;color:black;padding:10px 20px;border-radius:10px;text-decoration:none;}

.products {display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:20px;padding:20px;}

.card {background:white;padding:15px;border-radius:15px;box-shadow:0 0 10px rgba(0,0,0,0.1);text-align:center;}

.card img {width:100%;border-radius:10px;}

footer {text-align:center;padding:20px;background:#a7c7e7;color:white;}

</style>

</head>

<body>

<header>HANEEN Design House</header>

<section class="hero">

<h1>New Collection 2026</h1>

<p>Stylish Fashion for Men & Women</p>

<a class="btn" href="admin.html">Admin Panel</a>

</section>

<section class="products" id="products"></section>

<footer>© 2026 HANEEN Design House</footer>

<script>

function getProducts(){

return JSON.parse(localStorage.getItem("products") || "[]");

}

function render(){

let container = document.getElementById("products");

container.innerHTML = "";

getProducts().forEach(p=>{

container.innerHTML += `

<div class="card">

<img src="${p.image}">

<h3>${p.name}</h3>

<p>${p.price} EGP</p>

</div>`;

});

}

render();

</script>

</body>

</html>
