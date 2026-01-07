<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Boutique de Parfums</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      background-color: #f5f5f5;
    }
    header {
      background-color: #111;
      color: #fff;
      padding: 20px;
      text-align: center;
    }
    .container {
      padding: 20px;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
    }
    .product {
      background: #fff;
      border-radius: 8px;
      box-shadow: 0 2px 6px rgba(0,0,0,0.1);
      padding: 15px;
      text-align: center;
    }
    .product img {
      width: 100%;
      height: 220px;
      object-fit: cover;
      border-radius: 6px;
    }
    .product h3 {
      margin: 10px 0 5px;
    }
    .price {
      color: #c0392b;
      font-weight: bold;
      font-size: 18px;
      margin-bottom: 10px;
    }
    .btn {
      display: inline-block;
      margin-top: 10px;
      padding: 10px 15px;
      background-color: #25D366;
      color: #fff;
      text-decoration: none;
      border-radius: 5px;
      font-weight: bold;
    }
    footer {
      text-align: center;
      padding: 15px;
      background: #111;
      color: #fff;
      margin-top: 20px;
    }
  </style>
</head>
<body>

<header>
  <h1>Boutique de Parfums</h1>
  <p>Commandez vos parfums préférés facilement via WhatsApp</p>
</header>

<div class="container">

  <!-- Produit 1 -->
  <div class="product">
    <img src="https://images.unsplash.com/photo-1523293182086-7651a899d37f" alt="Parfum 1">
    <h3>Parfum Élégance</h3>
    <p class="price">350 MAD</p>
    <a class="btn" href="https://wa.me/212707924181?text=Bonjour%2C%20je%20souhaite%20commander%20le%20Parfum%20Élégance" target="_blank">Commander sur WhatsApp</a>
  </div>

  <!-- Produit 2 -->
  <div class="product">
    <img src="https://images.unsplash.com/photo-1519669011783-4eaa95fa1b7d" alt="Parfum 2">
    <h3>Parfum Prestige</h3>
    <p class="price">420 MAD</p>
    <a class="btn" href="https://wa.me/212707924181?text=Bonjour%2C%20je%20souhaite%20commander%20le%20Parfum%20Prestige" target="_blank">Commander sur WhatsApp</a>
  </div>

  <!-- Produit 3 -->
  <div class="product">
    <img src="https://images.unsplash.com/photo-1500835556837-99ac94a94552" alt="Parfum 3">
    <h3>Parfum Luxe</h3>
    <p class="price">500 MAD</p>
    <a class="btn" href="https://wa.me/212707924181?text=Bonjour%2C%20je%20souhaite%20commander%20le%20Parfum%20Luxe" target="_blank">Commander sur WhatsApp</a>
  </div>

</div>

<footer>
  <p>Confirmation de commande via WhatsApp : <strong>0707924181</strong></p>
</footer>

</body>
</html>
