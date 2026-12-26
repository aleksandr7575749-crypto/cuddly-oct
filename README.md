<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>КОЖА & СТИЛЬ — мастерская изделий из кожи</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,600;0,700;1,600&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
<style>
  :root{
    --dark:#2a1c12;
    --coffee:#5c3d2e;
    --tan:#c99a5b;
    --tan-dark:#a9783a;
    --beige:#e8d5b8;
    --beige-light:#f3e7d3;
    --cream:#faf3e8;
    --text-light:#f3e7d3;
    --muted:#8a7560;
  }
  *{margin:0;padding:0;box-sizing:border-box}
  html{scroll-behavior:smooth}
  body{
    font-family:'Inter',sans-serif;
    background:var(--cream);
    color:var(--dark);
    line-height:1.55;
  }
  h1,h2,h3,.serif{font-family:'Playfair Display',serif;font-weight:700;letter-spacing:.02em}
  .container{max-width:1180px;margin:0 auto;padding:0 22px}
  a{text-decoration:none;color:inherit}
  img{display:block}

  /* ===== Шапка ===== */
  header{
    background:var(--dark);
    color:var(--text-light);
    border-bottom:1px solid rgba(201,154,91,.25);
    position:sticky;top:0;z-index:60;
  }
  .header-inner{
    display:flex;align-items:center;justify-content:space-between;
    padding:14px 0;gap:20px;flex-wrap:wrap;
  }
  .brand{line-height:1}
  .brand strong{
    font-family:'Playfair Display',serif;font-size:1.25rem;
    letter-spacing:.06em;display:block;color:#fff;
  }
  .brand small{
    font-size:.6rem;letter-spacing:.28em;text-transform:uppercase;
    color:var(--tan);display:block;margin-top:4px;
  }
  nav ul{display:flex;list-style:none;gap:26px}
  nav a{font-size:.88rem;color:var(--text-light);opacity:.85;transition:.2s}
  nav a:hover{opacity:1;color:var(--tan)}
  .header-icons{display:flex;align-items:center;gap:18px;font-size:1.05rem;color:var(--text-light)}
  .header-icons i{opacity:.85;cursor:pointer;transition:color .2s}
  .header-icons i:hover{color:var(--tan)}

  /* ===== Герой ===== */
  .hero{
    position:relative;
    min-height:520px;
    display:flex;align-items:center;
    background:#1f140d;
    overflow:hidden;
  }
  .hero-bg{
    position:absolute;inset:0;
    background:url('img/hero.jpg') center/cover no-repeat;
    filter:saturate(1.05) contrast(1.02);
  }
  .hero::after{
    content:'';position:absolute;inset:0;
    background:
      linear-gradient(90deg, rgba(26,17,11,.88) 0%, rgba(26,17,11,.6) 42%, rgba(26,17,11,.18) 100%),
      radial-gradient(circle at 70% 40%, rgba(201,154,91,.18), transparent 55%);
  }
  .hero-inner{position:relative;z-index:2;width:100%;padding:60px 0}
  .hero-text{max-width:520px}
  .hero-text h1{
    font-size:3.1rem;line-height:1.02;color:#fff;
    letter-spacing:.04em;margin-bottom:18px;
  }
  .hero-text p{
    font-family:'Playfair Display',serif;font-size:1.45rem;line-height:1.3;
    color:var(--beige);margin-bottom:30px;font-weight:600;
  }
  .btn{
    display:inline-flex;align-items:center;gap:10px;
    background:var(--tan);color:#2a1c12;
    padding:14px 34px;border-radius:8px;
    font-weight:600;font-size:.95rem;letter-spacing:.02em;
    transition:background .2s,transform .2s;
    box-shadow:0 10px 24px -12px rgba(201,154,91,.8);
  }
  .btn:hover{background:#d9aa6c;transform:translateY(-2px)}

  /* ===== Полоса товаров ===== */
  .catalog{
    background:var(--beige);
    padding:56px 0 64px;
  }
  .catalog-head{
    display:flex;align-items:baseline;justify-content:space-between;
    gap:20px;flex-wrap:wrap;margin-bottom:34px;
  }
  .catalog-head h2{font-size:2.4rem;color:var(--dark)}
  .catalog-head a{
    font-size:.9rem;color:var(--coffee);font-weight:500;
    display:inline-flex;align-items:center;gap:8px;
    border-bottom:1px solid rgba(92,61,46,.35);padding-bottom:3px;
  }
  .catalog-grid{
    display:grid;grid-template-columns:repeat(3,1fr);gap:26px;
  }
  .product{
    background:var(--beige-light);
    border-radius:14px;padding:18px;
    display:flex;gap:18px;align-items:center;
    box-shadow:0 16px 30px -24px rgba(42,28,18,.6);
    transition:transform .25s;
  }
  .product:hover{transform:translateY(-5px)}
  .product-thumb{
    width:100px;height:120px;border-radius:10px;flex-shrink:0;
    overflow:hidden;background:#d9b99b;
    box-shadow:inset 0 0 0 2px rgba(255,255,255,.15);
  }
  .product-thumb img{
    width:100%;height:100%;object-fit:cover;
  }
  .product-info h3{font-size:1.25rem;margin-bottom:4px}
  .product-info p{
    font-size:.82rem;color:var(--muted);margin-bottom:14px;line-height:1.4;
  }
  .btn-sm{
    display:inline-block;background:var(--tan);color:#2a1c12;
    padding:9px 22px;border-radius:6px;font-size:.8rem;font-weight:600;
    transition:background .2s;
  }
  .btn-sm:hover{background:var(--tan-dark);color:#fff}

  /* ===== О бренде (split) ===== */
  .about-split{
    display:grid;grid-template-columns:1fr 1fr;
    background:var(--dark);
  }
  .about-photo{
    position:relative;min-height:440px;overflow:hidden;
    background:#1f140d;
  }
  .about-photo img{
    width:100%;height:100%;object-fit:cover;
  }
  .about-photo::after{
    content:'';position:absolute;inset:0;
    background:linear-gradient(90deg, rgba(26,17,11,.15), rgba(26,17,11,.55));
  }
  .about-text{
    padding:64px 6vw 64px 5vw;
    color:var(--text-light);
    display:flex;flex-direction:column;justify-content:center;
  }
  .about-text h2{font-size:2.5rem;color:#fff;margin-bottom:20px}
  .about-text p{
    font-size:1.05rem;color:var(--beige);max-width:440px;margin-bottom:30px;
    line-height:1.65;
  }
  .about-text .btn{align-self:flex-start}

  /* ===== Полоса преимуществ ===== */
  .features{
    background:var(--beige);
    border-top:1px solid rgba(92,61,46,.15);
    border-bottom:1px solid rgba(92,61,46,.15);
  }
  .features-inner{display:grid;grid-template-columns:repeat(3,1fr)}
  .feature{
    display:flex;align-items:center;gap:16px;
    padding:30px 26px;
    border-right:1px solid rgba(92,61,46,.2);
  }
  .feature:last-child{border-right:none}
  .feature i{font-size:1.9rem;color:var(--coffee);flex-shrink:0}
  .feature span{
    font-family:'Playfair Display',serif;font-size:1.25rem;
    color:var(--dark);line-height:1.2;font-weight:600;
  }

  /* ===== Галерея из трёх фото ===== */
  .gallery{display:grid;grid-template-columns:repeat(3,1fr)}
  .gallery-item{
    position:relative;height:340px;overflow:hidden;
    background:#2a1c12;
  }
  .gallery-item img{
    width:100%;height:100%;object-fit:cover;
    transition:transform .5s;
  }
  .gallery-item:hover img{transform:scale(1.05)}
  .gallery-item::after{
    content:'';position:absolute;inset:0;
    background:linear-gradient(180deg, rgba(26,17,11,.05), rgba(26,17,11,.25));
  }

  /* ===== Футер ===== */
  footer{background:var(--dark);color:var(--text-light);padding:26px 0}
  .footer-inner{
    display:flex;align-items:center;justify-content:space-between;
    gap:24px;flex-wrap:wrap;
  }
  .footer-nav{display:flex;gap:22px;font-size:.85rem;opacity:.8}
  .footer-nav a:hover{color:var(--tan)}
  .footer-cta{
    background:var(--tan);color:#2a1c12;
    padding:12px 26px;border-radius:8px;
    font-weight:600;font-size:.88rem;line-height:1.3;
    display:inline-flex;flex-direction:column;align-items:center;
    transition:background .2s;
  }
  .footer-cta:hover{background:#d9aa6c}
  .footer-cta small{font-size:.7rem;font-weight:500;letter-spacing:.05em;opacity:.8}

  /* ===== Адаптив ===== */
  @media(max-width:960px){
    .catalog-grid{grid-template-columns:1fr 1fr}
    .hero-text h1{font-size:2.5rem}
    .hero-text p{font-size:1.25rem}
    .about-split{grid-template-columns:1fr}
    .about-photo{min-height:300px}
    .about-text{padding:48px 28px}
  }
  @media(max-width:680px){
    nav ul{gap:14px;flex-wrap:wrap;justify-content:center}
    .catalog-grid{grid-template-columns:1fr}
    .features-inner{grid-template-columns:1fr}
    .feature{border-right:none;border-bottom:1px solid rgba(92,61,46,.2)}
    .feature:last-child{border-bottom:none}
    .gallery{grid-template-columns:1fr}
    .gallery-item{height:240px}
    .hero-inner{text-align:center}
    .hero-text{max-width:100%}
    .hero-text h1{font-size:2.1rem}
    .footer-inner{flex-direction:column;text-align:center}
    .footer-nav{justify-content:center;flex-wrap:wrap}
  }
</style>
</head>
<body>

<!-- ===== Шапка ===== -->
<header>
  <div class="container header-inner">
    <div class="brand">
      <strong>КОЖА &amp; СТИЛЬ</strong>
      <small>leather workshop</small>
    </div>
    <nav>
      <ul>
        <li><a href="#catalog">Каталог</a></li>
        <li><a href="#about">О бренде</a></li>
        <li><a href="#features">Преимущества</a></li>
        <li><a href="#contacts">Контакты</a></li>
      </ul>
    </nav>
    <div class="header-icons">
      <i class="fas fa-search" aria-label="Поиск"></i>
      <i class="fas fa-shopping-bag" aria-label="Корзина"></i>
    </div>
  </div>
</header>

<!-- ===== Герой ===== -->
<section class="hero">
  <div class="hero-bg"></div>
  <div class="container hero-inner">
    <div class="hero-text">
      <h1>КОЖА &amp; СТИЛЬ</h1>
      <p>Ручная работа<br>для настоящих ценителей кожи</p>
      <a href="#catalog" class="btn">Смотреть</a>
    </div>
  </div>
</section>

<!-- ===== Полоса товаров ===== -->
<section class="catalog" id="catalog">
  <div class="container">
    <div class="catalog-head">
      <h2>Наши изделия</h2>
      <a href="#">Весь каталог <i class="fas fa-arrow-right"></i></a>
    </div>
    <div class="catalog-grid">

      <article class="product">
        <div class="product-thumb">
          <img src="img/bag.jpg" alt="Сумка из кожи">
        </div>
        <div class="product-info">
          <h3>Сумка «Тоскана»</h3>
          <p>Плотный насыщенный цвет и характер</p>
          <a href="#" class="btn-sm">Заказать</a>
        </div>
      </article>

      <article class="product">
        <div class="product-thumb">
          <img src="img/covers.jpg" alt="Обложки из кожи">
        </div>
        <div class="product-info">
          <h3>Обложки «Винтаж»</h3>
          <p>Богатая фактура и мягкость кожи</p>
          <a href="#" class="btn-sm">Заказать</a>
        </div>
      </article>

      <article class="product">
        <div class="product-thumb">
          <img src="img/belts.jpg" alt="Ремни из кожи">
        </div>
        <div class="product-info">
          <h3>Ремень «Классика»</h3>
          <p>Идеален для повседневного стиля</p>
          <a href="#" class="btn-sm">Заказать</a>
        </div>
      </article>

    </div>
  </div>
</section>

<!-- ===== О бренде ===== -->
<section class="about-split" id="about">
  <div class="about-photo">
    <img src="img/master.jpg" alt="Мастер за работой">
  </div>
  <div class="about-text">
    <h2>О бренде</h2>
    <p>КОЖА &amp; СТИЛЬ — это любовь к кожевенному делу, мастерство ручной работы и стремление к совершенству в каждой детали.</p>
    <a href="#" class="btn">Узнать больше</a>
  </div>
</section>

<!-- ===== Преимущества ===== -->
<section class="features" id="features">
  <div class="container features-inner">
    <div class="feature">
      <i class="fas fa-hand-sparkles"></i>
      <span>Ручная<br>работа</span>
    </div>
    <div class="feature">
      <i class="fas fa-layer-group"></i>
      <span>Натуральная<br>кожа</span>
    </div>
    <div class="feature">
      <i class="fas fa-award"></i>
      <span>Гарантия<br>качества</span>
    </div>
  </div>
</section>

<!-- ===== Галерея ===== -->
<section class="gallery">
  <div class="gallery-item">
    <img src="img/gallery-1.jpg" alt="Сумка из кожи">
  </div>
  <div class="gallery-item">
    <img src="img/gallery-2.jpg" alt="Обложки из кожи">
  </div>
  <div class="gallery-item">
    <img src="img/gallery-3.jpg" alt="Ремни из кожи">
  </div>
</section>

<!-- ===== Футер ===== -->
<footer id="contacts">
  <div class="container footer-inner">
    <div class="brand">
      <strong>КОЖА &amp; СТИЛЬ</strong>
      <small>leather workshop</small>
    </div>
    <nav class="footer-nav">
      <a href="#catalog">Каталог</a>
      <a href="#about">О бренде</a>
      <a href="#features">Преимущества</a>
      <a href="#contacts">Контакты</a>
    </nav>
    <a href="#catalog" class="footer-cta">
      Нажимай на ссылку
      <small>Перейти ↓</small>
    </a>
  </div>
</footer>

</body>
</html>
