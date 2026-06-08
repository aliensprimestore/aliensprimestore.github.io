# aliensprimestore.github.io
Tienda Virtual
index.html
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Aliens Store</title>

<style>
body{
    font-family: Arial, sans-serif;
    margin:0;
    background:#f5f5f5;
}

header{
    background:#000;
    color:white;
    text-align:center;
    padding:20px;
}

.hero{
    text-align:center;
    padding:40px;
}

.productos{
    display:flex;
    flex-wrap:wrap;
    justify-content:center;
    gap:20px;
    padding:20px;
}

.producto{
    background:white;
    width:250px;
    border-radius:10px;
    padding:15px;
    box-shadow:0 0 10px rgba(0,0,0,0.1);
}

.producto img{
    width:100%;
    border-radius:10px;
}

.boton{
    display:inline-block;
    background:#25D366;
    color:white;
    text-decoration:none;
    padding:10px 15px;
    border-radius:5px;
}

footer{
    text-align:center;
    padding:20px;
}
</style>
</head>

<body>

<header>
    <h1>ALIENS STORE</h1>
    <p>Ropa al por menor</p>
</header>

<section class="hero">
    <h2>Bienvenido a nuestra tienda</h2>
    <p>Moda y estilo al mejor precio.</p>
</section>

<section class="productos">

    <div class="producto">
        <img src="https://via.placeholder.com/250x300" alt="Producto">
        <h3>Camiseta</h3>
        <p>$20</p>
        <a class="boton" href="#">Comprar</a>
    </div>

    <div class="producto">
        <img src="https://via.placeholder.com/250x300" alt="Producto">
        <h3>Sudadera</h3>
        <p>$35</p>
        <a class="boton" href="#">Comprar</a>
    </div>

</section>

<footer>
    <p>© 2026 Aliens Store</p>
</footer>

</body>
</html>
