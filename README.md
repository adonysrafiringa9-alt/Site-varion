<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Vaeron Store - T-shirts Madagascar</title>
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600&display=swap" rel="stylesheet">
<style>
    /* === Styles Globaux === */
    * { margin:0; padding:0; box-sizing:border-box; font-family:'Poppins', sans-serif; }
    body { background-color:#f9f9f9; color:#333; line-height:1.6; }

    a { text-decoration:none; color:inherit; }
    img { max-width:100%; border-radius:10px; }

    button { cursor:pointer; border:none; border-radius:5px; padding:10px 20px; background-color:#ff5c5c; color:white; font-weight:600; transition:0.3s; }
    button:hover { background-color:#e04e4e; }

    h1, h2, h3 { margin-bottom:15px; }
    h1 { font-size:2.5rem; }
    h2 { font-size:2rem; }

    section { padding:60px 20px; max-width:1200px; margin:0 auto; }

    /* === Header === */
    header { background-color:#fff; padding:20px 0; box-shadow:0 2px 10px rgba(0,0,0,0.1); position:sticky; top:0; z-index:100; }
    .logo { font-weight:600; font-size:1.8rem; color:#ff5c5c; }
    nav { float:right; }
    nav a { margin-left:20px; font-weight:500; }

    /* === Hero === */
    .hero { display:flex; flex-direction:column; justify-content:center; align-items:center; text-align:center; padding:100px 20px; background-image:url('https://images.unsplash.com/photo-1600180758895-859e771248bc?auto=format&fit=crop&w=1350&q=80'); background-size:cover; background-position:center; color:white; border-radius:10px; }
    .hero h1 { font-size:3rem; margin-bottom:20px; text-shadow: 2px 2px 8px rgba(0,0,0,0.6);}
    .hero p { font-size:1.2rem; margin-bottom:30px; text-shadow: 1px 1px 6px rgba(0,0,0,0.5);}
    .hero button { font-size:1.2rem; }

    /* === Instagram Section === */
    .instagram { text-align:center; }
    .instagram h2 { margin-bottom:40px; }
    .insta-gallery { display:grid; grid-template-columns:repeat(auto-fit, minmax(150px,1fr)); gap:15px; }
    .insta-gallery a img { transition:0.3s; }
    .insta-gallery a img:hover { transform:scale(1.05); }

    /* === Boutique Section === */
    .shop { text-align:center; }
    .products { display:grid; grid-template-columns:repeat(auto-fit, minmax(200px,1fr)); gap:30px; margin-top:40px; }
    .product { background:white; padding:20px; border-radius:10px; box-shadow:0 4px 15px rgba(0,0,0,0.1); transition:0.3s; }
    .product:hover { transform:translateY(-5px); }
    .product h3 { margin-bottom:10px; }
    .product p { margin-bottom:15px; font-weight:600; color:#ff5c5c; }

    /* === Contact / Footer === */
    footer { background-color:#333; color:white; padding:40px 20px; text-align:center; }
    footer a { color:#ff5c5c; font-weight:600; margin:0 10px; }
    footer p { margin-top:15px; font-size:0.9rem; }

    /* === Responsive === */
    @media(max-width:768px){ 
        header nav { float:none; text-align:center; margin-top:15px; }
        .hero h1 { font-size:2rem; }
    }
</style>
</head>
<body>

<!-- Header -->
<header>
    <div class="container">
        <span class="logo">Vaeron Store</span>
        <nav>
            <a href="#shop">Boutique</a>
            <a href="#instagram">Instagram</a>
            <a href="#contact">Contact</a>
        </nav>
    </div>
</header>

<!-- Hero Section -->
<section class="hero">
    <h1>T-shirts inspirés de Madagascar 🇲🇬</h1>
    <p>Découvrez nos designs uniques et originaux, disponibles dès maintenant !</p>
    <button onclick="document.getElementById('shop').scrollIntoView({behavior:'smooth'})">Voir la collection</button>
</section>

<!-- Instagram Section -->
<section class="instagram" id="instagram">
    <h2>Nos dernières photos Instagram 📸</h2>
    <div class="insta-gallery">
        <a href="https://www.instagram.com/vaeron_store" target="_blank"><img src="https://images.unsplash.com/photo-1600180758895-859e771248bc?auto=format&fit=crop&w=400&q=80" alt="T-shirt Madagascar 1"></a>
        <a href="https://www.instagram.com/vaeron_store" target="_blank"><img src="https://images.unsplash.com/photo-1625730454220-3154e0b6d2bb?auto=format&fit=crop&w=400&q=80" alt="T-shirt Madagascar 2"></a>
        <a href="https://www.instagram.com/vaeron_store" target="_blank"><img src="https://images.unsplash.com/photo-1614019436156-74e9ee6a59a1?auto=format&fit=crop&w=400&q=80" alt="T-shirt Madagascar 3"></a>
        <a href="https://www.instagram.com/vaeron_store" target="_blank"><img src="https://images.unsplash.com/photo-1617006116476-3e2c4b69f8f7?auto=format&fit=crop&w=400&q=80" alt="T-shirt Madagascar 4"></a>
    </div>
    <button onclick="window.open('https://www.instagram.com/vaeron_store', '_blank')">Voir Instagram</button>
</section>

<!-- Boutique Section -->
<section class="shop" id="shop">
    <h2>Nos T-shirts 👕</h2>
    <div class="products">
        <div class="product">
            <img src="https://images.unsplash.com/photo-1600180758895-859e771248bc?auto=format&fit=crop&w=400&q=80" alt="T-shirt 1">
            <h3>T-shirt Madagascar 1</h3>
            <p>45 000 Ar</p>
            <button onclick="window.open('https://www.instagram.com/vaeron_store', '_blank')">Commander</button>
        </div>
        <div class="product">
            <img src="https://images.unsplash.com/photo-1625730454220-3154e0b6d2bb?auto=format&fit=crop&w=400&q=80" alt="T-shirt 2">
            <h3>T-shirt Madagascar 2</h3>
            <p>45 000 Ar</p>
            <button onclick="window.open('https://www.instagram.com/vaeron_store', '_blank')">Commander</button>
        </div>
        <div class="product">
            <img src="https://images.unsplash.com/photo-1614019436156-74e9ee6a59a1?auto=format&fit=crop&w=400&q=80" alt="T-shirt 3">
            <h3>T-shirt Madagascar 3</h3>
            <p>45 000 Ar</p>
            <button onclick="window.open('https://www.instagram.com/vaeron_store', '_blank')">Commander</button>
        </div>
    </div>
</section>

<!-- Footer -->
<footer id="contact">
    <p>Suivez-nous sur Instagram :</p>
    <a href="https://www.instagram.com/vaeron_store" target="_blank">@vaeron_store</a>
    <p>Livraison partout à Madagascar • Paiement sécurisé • &copy; 2026 Vaeron Store</p>
</footer>

</body>
</html>
