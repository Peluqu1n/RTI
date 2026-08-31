<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#8b4bc4">
  <meta name="description" content="RTI Creaciones — accesorios elegantes, delicados y únicos.">
  <title>RTI Creaciones | Accesorios</title>
  <link rel="icon" type="image/png" href="assets/logo.png">
  <link rel="apple-touch-icon" href="assets/logo.png">
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div class="topbar">✨ Envíos a todo el país · Atención personalizada · Pedidos por WhatsApp</div>

  <header class="site-header">
    <a class="logo-link" href="#inicio"><img src="assets/logo.png" alt="RTI Creaciones"></a>
    <nav class="nav" id="nav">
      <a href="#inicio">Inicio</a>
      <a href="#coleccion">Colección</a>
      <a href="#nosotros">Nosotros</a>
      <a href="#contacto">Contacto</a>
    </nav>
    <button class="icon-btn menu-btn" id="menuBtn" aria-label="Abrir menú">☰</button>
    <button class="cart-btn" id="cartBtn" aria-label="Abrir carrito">
      <span>🛍</span><span>Carrito</span><b id="cartBadge">0</b>
    </button>
  </header>

  <main>
    <section class="hero" id="inicio">
      <div class="hero-content">
        <span class="kicker">RTI CREACIONES</span>
        <h1>Accesorios que<br><i>hablan de vos.</i></h1>
        <p>Diseños delicados, modernos y con personalidad. Descubrí una colección creada para acompañar tus mejores momentos.</p>
        <div class="hero-actions">
          <a class="btn btn-primary" href="#coleccion">Ver colección <span>→</span></a>
          <a class="btn btn-outline" href="#contacto">Hacer una consulta</a>
        </div>
        <div class="trust-row">
          <div><strong>100%</strong><span>seleccionado<br>con amor</span></div>
          <div class="line"></div>
          <div><strong>♡</strong><span>atención<br>personalizada</span></div>
        </div>
      </div>
      <div class="hero-visual">
        <div class="orb orb-a"></div><div class="orb orb-b"></div>
        <div class="hero-ring"></div>
        <div class="hero-card">
          <span class="mini-label">NUEVA COLECCIÓN</span>
          <strong>Detalles que<br>brillan.</strong>
          <span class="heart">♥</span>
        </div>
        <img src="assets/logo.png" alt="Logo RTI Creaciones" class="hero-logo">
      </div>
    </section>

    <section class="benefits">
      <div><span class="benefit-icon">✦</span><div><b>Diseños únicos</b><small>Elegidos para destacar tu estilo</small></div></div>
      <div><span class="benefit-icon">♡</span><div><b>Atención personalizada</b><small>Te ayudamos a elegir tu favorito</small></div></div>
      <div><span class="benefit-icon">↗</span><div><b>Envíos a todo el país</b><small>Coordinamos tu entrega</small></div></div>
    </section>

    <section class="collection section" id="coleccion">
      <div class="section-top">
        <div>
          <span class="kicker">NUESTRA COLECCIÓN</span>
          <h2>Encontrá tu <i>favorito.</i></h2>
          <p>Una selección de accesorios para completar cualquier look.</p>
        </div>
        <div class="filters" id="filters">
          <button class="filter active" data-category="todos">Todos</button>
          <button class="filter" data-category="collares">Collares</button>
          <button class="filter" data-category="pulseras">Pulseras</button>
          <button class="filter" data-category="aros">Aros</button>
          <button class="filter" data-category="anillos">Anillos</button>
        </div>
      </div>
      <div class="products" id="products"></div>
    </section>

    <section class="editorial section">
      <div class="editorial-image">
        <div class="editorial-circle"></div>
        <img src="assets/logo.png" alt="">
        <span>RTI</span>
      </div>
      <div class="editorial-copy">
        <span class="kicker">EL DETALLE IMPORTA</span>
        <h2>Tu estilo,<br><i>tu esencia.</i></h2>
        <p>En RTI Creaciones creemos que un accesorio puede transformar un look y, sobre todo, hacerte sentir especial. Por eso buscamos piezas con una estética delicada, femenina y atemporal.</p>
        <a href="#contacto" class="text-link">Conocé más sobre RTI Creaciones <span>→</span></a>
      </div>
    </section>

    <section class="about section" id="nosotros">
      <div class="about-copy">
        <span class="kicker">SOBRE NOSOTROS</span>
        <h2>Creado para<br><i>momentos especiales.</i></h2>
        <p>Somos RTI Creaciones, una propuesta de accesorios pensada para quienes disfrutan de los pequeños detalles. Nuestro objetivo es ofrecer una experiencia simple, linda y personalizada desde que elegís tu accesorio hasta que llega a tus manos.</p>
      </div>
      <div class="about-stats">
        <div><strong>01</strong><span>Estilo<br>delicado</span></div>
        <div><strong>02</strong><span>Atención<br>cercana</span></div>
        <div><strong>03</strong><span>Calidad<br>y detalle</span></div>
      </div>
    </section>

    <section class="contact section" id="contacto">
      <div>
        <span class="kicker">CONTACTO</span>
        <h2>¿Buscás algo <i>especial?</i></h2>
        <p>Escribinos para consultar productos, precios, disponibilidad, medios de pago y envíos.</p>
      </div>
      <a class="btn btn-dark" href="https://wa.me/?text=Hola%20RTI%20Creaciones%2C%20quiero%20hacer%20una%20consulta." target="_blank" rel="noopener">💬 Escribir por WhatsApp</a>
    </section>
  </main>

  <footer>
    <div class="footer-brand"><img src="assets/logo.png" alt="RTI Creaciones"><span>Accesorios que hablan de vos.</span></div>
    <div class="footer-links"><a href="#inicio">Inicio</a><a href="#coleccion">Colección</a><a href="#contacto">Contacto</a></div>
    <small>© 2026 RTI Creaciones · Todos los derechos reservados</small>
  </footer>

  <div class="modal-backdrop" id="backdrop"></div>
  <aside class="cart-panel" id="cartPanel" aria-label="Carrito de compras">
    <div class="cart-head"><div><span class="kicker">RTI CREACIONES</span><h3>Tu carrito</h3></div><button class="close" id="closeCart">×</button></div>
    <div class="cart-body" id="cartBody"></div>
    <div class="cart-footer">
      <div class="cart-total"><span>Total</span><strong id="cartTotal">$0</strong></div>
      <button class="btn btn-primary full" id="checkout">Finalizar pedido</button>
      <small>Tu pedido se coordina por WhatsApp.</small>
    </div>
  </aside>

  <div class="toast" id="toast">Agregado al carrito ♡</div>
  <script src="script.js"></script>
</body>
</html>
