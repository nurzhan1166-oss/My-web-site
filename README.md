<!DOCTYPE html>
<html lang="kk">
<head>
  <meta charset="UTF-8">
  <title>Dream Travel – Армандағы саяхаттар</title>
  <style>
    body {
      font-family: 'Segoe UI', sans-serif;
      margin: 0;
      background-color: #f7f8fa;
      color: #333;
    }

    header {
      background-color: #0077b6;
      color: white;
      padding: 20px;
      text-align: center;
    }

    nav a {
      color: white;
      margin: 0 10px;
      text-decoration: none;
      font-weight: bold;
    }

    nav a:hover, .active {
      text-decoration: underline;
    }

    .hero {
      text-align: center;
      padding: 60px 20px;
      background: url('https://images.unsplash.com/photo-1507525428034-b723cf961d3e') center/cover;
      color: white;
    }

    .hero h2 {
      font-size: 32px;
    }

    .btn {
      display: inline-block;
      background-color: #ffb703;
      color: #000;
      padding: 10px 20px;
      border-radius: 6px;
      text-decoration: none;
      font-weight: bold;
    }

    .turlar {
      text-align: center;
      padding: 40px;
    }

    .tour-card {
      background: white;
      border-radius: 10px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
      display: inline-block;
      margin: 15px;
      padding: 20px;
      width: 250px;
    }

    .tour-card button {
      background-color: #0077b6;
      color: white;
      border: none;
      padding: 8px 12px;
      border-radius: 6px;
      cursor: pointer;
    }

    .contact {
      text-align: center;
      padding: 40px;
    }

    footer {
      text-align: center;
      background-color: #023e8a;
      color: white;
      padding: 10px;
    }
  </style>
</head>
<body>
  <header>
    <h1>Dream Travel</h1>
    <nav>
      <a href="#home">Басты бет</a>
      <a href="#turlar">Турлар</a>
      <a href="#baylanys">Байланыс</a>
    </nav>
  </header>

  <section id="home" class="hero">
    <h2>Армандағы демалыс дәл осы жерде басталады 🌴</h2>
    <p>Біз әлемнің ең әдемі бағыттарына саяхат ұсынатын кәсіби тур агенттігіміз.</p>
    <a class="btn" href="#turlar">Турларды көру</a>
  </section>

  <section id="turlar" class="turlar">
    <h2>Біздің ең танымал турлар</h2>

    <div class="tour-card">
      <h3>🏖️ Түркия</h3>
      <p>Анталия жағалауындағы 7 күндік демалыс, 5 жұлдызды қонақүй.</p>
      <button>Тапсырыс беру</button>
    </div>

    <div class="tour-card">
      <h3>🗻 Швейцария</h3>
      <p>Альпі тауларындағы керемет тур – табиғат пен тыныштық.</p>
      <button>Тапсырыс беру</button>
    </div>

    <div class="tour-card">
      <h3>🏝️ Мальдив аралдары</h3>
      <p>Романтикалық демалыс үшін тамаша таңдау.</p>
      <button>Тапсырыс беру</button>
    </div>
  </section>

  <section id="baylanys" class="contact">
    <h2>Бізбен байланысу</h2>
    <p>Сұрақтарыңыз болса, бізге хабарласыңыз:</p>
    <ul style="list-style:none; padding:0;">
      <li>📞 Телефон: +7 777 123 4567</li>
      <li>📧 Email: dreamtravel@gmail.com</li>
      <li>📍 Мекенжай: Алматы қаласы, Абылай хан көшесі 25</li>
    </ul>
  </section>

  <footer>
    <p>© 2025 Dream Travel | Барлық құқықтар қорғалған</p>
  </footer>
</body>
</html>
