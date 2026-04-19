[index.html](https://github.com/user-attachments/files/26874839/index.html)
<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes, viewport-fit=cover">
  <title>Pati Rehberi | Evcil Hayvan Bakım Rehberi</title>
  <!-- Google Fonts -->
  <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,300;14..32,400;14..32,600;14..32,700&family=Lobster&family=Montserrat+Alternates:wght@400;600;800&family=Nunito:ital,wght@0,400;0,600;1,400&family=Pacifico&family=Roboto+Mono:wght@400;500&display=swap" rel="stylesheet">
  <!-- Font Awesome 6 -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      background: #fefaf5;
      font-family: 'Inter', sans-serif;
      color: #3e2c23;
      line-height: 1.5;
      scroll-behavior: smooth;
    }

    h1, .logo {
      font-family: 'Pacifico', cursive;
      letter-spacing: 1px;
    }

    h2 {
      font-family: 'Lobster', cursive;
      font-weight: 400;
      font-size: 2.3rem;
      color: #b57c48;
      border-left: 8px solid #e9b17a;
      padding-left: 20px;
      margin-bottom: 2rem;
    }

    h3 {
      font-family: 'Montserrat Alternates', sans-serif;
      font-weight: 700;
      letter-spacing: -0.3px;
    }

    .card p, .tip-text {
      font-family: 'Nunito', sans-serif;
      font-weight: 400;
    }

    .btn, .footer-text, .chat-msg-bot, .chat-msg-user {
      font-family: 'Roboto Mono', monospace;
    }

    .hero-sub {
      font-family: 'Montserrat Alternates', sans-serif;
      font-weight: 400;
    }

    /* navbar */
    .navbar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      padding: 1.2rem 5%;
      background: #fffaf5;
      box-shadow: 0 5px 15px rgba(0,0,0,0.03);
      border-bottom: 2px solid #ffdfc4;
      position: sticky;
      top: 0;
      z-index: 100;
    }

    .logo {
      font-size: 1.9rem;
      color: #c97e4a;
      text-decoration: none;
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .logo i {
      font-size: 2rem;
      color: #e6a16e;
    }

    .nav-links {
      display: flex;
      gap: 2rem;
      list-style: none;
    }

    .nav-links a {
      text-decoration: none;
      font-weight: 600;
      font-family: 'Montserrat Alternates', sans-serif;
      color: #5e3a2b;
      transition: 0.3s;
      font-size: 1rem;
      cursor: pointer;
    }

    .nav-links a:hover {
      color: #e68a2e;
      transform: translateY(-2px);
    }

    /* hero */
    .hero {
      background: linear-gradient(120deg, #fff1e6, #ffe6d5);
      padding: 4rem 5%;
      text-align: center;
      border-radius: 0 0 50px 50px;
      margin-bottom: 3rem;
    }

    .hero h1 {
      font-size: 3.5rem;
      color: #b4622c;
      margin-bottom: 1rem;
    }

    .hero-sub {
      font-size: 1.4rem;
      max-width: 700px;
      margin: 0 auto 2rem auto;
      color: #7b4a2e;
    }

    .hero .btn {
      background: #e6a16e;
      border: none;
      padding: 12px 32px;
      font-size: 1rem;
      color: white;
      border-radius: 50px;
      cursor: pointer;
      transition: 0.2s;
      box-shadow: 0 5px 12px rgba(198, 110, 42, 0.2);
    }

    .hero .btn:hover {
      background: #c97e4a;
      transform: scale(1.02);
    }

    .container {
      max-width: 1300px;
      margin: 0 auto;
      padding: 0 5%;
    }

    .cards-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 2rem;
      margin: 2rem 0 4rem 0;
    }

    .card {
      background: white;
      border-radius: 2rem;
      padding: 2rem 1.5rem;
      text-align: center;
      transition: all 0.3s ease;
      box-shadow: 0 15px 30px rgba(0,0,0,0.05);
      border: 1px solid #ffefe2;
      cursor: pointer;
      position: relative;
      overflow: hidden;
    }

    .card:hover {
      transform: translateY(-12px);
      box-shadow: 0 25px 40px rgba(0,0,0,0.1);
      border-color: #f3cdb0;
    }

    .card-shake {
      animation: shakeCard 0.3s ease-in-out 0s 2;
    }

    @keyframes shakeCard {
      0% { transform: translateX(0); }
      25% { transform: translateX(-5px); }
      75% { transform: translateX(5px); }
      100% { transform: translateX(0); }
    }

    .sound-tag {
      position: absolute;
      top: 20px;
      right: 20px;
      background: #e6a16e;
      color: white;
      padding: 6px 12px;
      border-radius: 40px;
      font-family: 'Montserrat Alternates', sans-serif;
      font-weight: bold;
      font-size: 0.9rem;
      animation: fadeOutUp 1s forwards;
      pointer-events: none;
      z-index: 10;
      box-shadow: 0 2px 8px rgba(0,0,0,0.2);
    }

    @keyframes fadeOutUp {
      0% {
        opacity: 1;
        transform: translateY(0);
      }
      70% {
        opacity: 0.8;
      }
      100% {
        opacity: 0;
        transform: translateY(-30px);
        display: none;
      }
    }

    .card-icon {
      font-size: 4rem;
      margin-bottom: 1rem;
    }

    .card h3 {
      font-size: 1.8rem;
      margin-bottom: 0.8rem;
      color: #c47e48;
    }

    .card p {
      font-size: 1rem;
      margin: 0.8rem 0;
      color: #4f3a2e;
    }

    .card .small-tip {
      font-family: 'Roboto Mono', monospace;
      font-size: 0.85rem;
      background: #faf1e8;
      padding: 8px 12px;
      border-radius: 40px;
      display: inline-block;
      margin-top: 1rem;
    }

    .tip-section {
      background: #e7d9cf;
      border-radius: 48px;
      padding: 2rem 2rem;
      margin: 3rem 0;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 2rem;
      background-image: radial-gradient(circle at 10% 20%, rgba(255,245,235,0.6) 2%, transparent 2.5%);
      background-size: 25px 25px;
    }

    .tip-left {
      flex: 1;
    }

    .tip-left h2 {
      border-left-color: #c47e48;
      background: none;
      margin-bottom: 0.5rem;
      font-size: 2rem;
    }

    .tip-left p {
      font-size: 1.1rem;
      font-family: 'Nunito', sans-serif;
    }

    .tip-right {
      flex: 1;
      text-align: center;
    }

    .tip-card {
      background: white;
      border-radius: 32px;
      padding: 1.8rem;
      box-shadow: 0 12px 20px rgba(0,0,0,0.08);
    }

    .tip-text {
      font-size: 1.3rem;
      font-weight: 600;
      margin: 1rem 0;
      color: #5b3f2e;
      font-family: 'Nunito', sans-serif;
      line-height: 1.4;
    }

    .random-btn {
      background: #b57c48;
      border: none;
      color: white;
      padding: 12px 30px;
      border-radius: 60px;
      font-weight: bold;
      font-family: 'Roboto Mono', monospace;
      font-size: 1rem;
      cursor: pointer;
      transition: 0.2s;
      display: inline-flex;
      align-items: center;
      gap: 8px;
    }

    .random-btn:hover {
      background: #9b6237;
      transform: scale(0.97);
    }

    .guide-section {
      background: #ffffffdd;
      border-radius: 48px;
      padding: 2rem;
      margin: 3rem 0;
      backdrop-filter: blur(2px);
      border: 1px solid #ffdbbc;
    }

    .guide-flex {
      display: flex;
      flex-wrap: wrap;
      gap: 2rem;
      justify-content: center;
    }

    .guide-item {
      background: #fff5ed;
      border-radius: 36px;
      padding: 1.6rem;
      width: 220px;
      text-align: center;
      transition: all 0.2s ease;
      cursor: pointer;
      box-shadow: 0 4px 8px rgba(0,0,0,0.03);
    }

    .guide-item:hover {
      transform: translateY(-8px);
      background: #ffefe2;
      box-shadow: 0 12px 20px rgba(0,0,0,0.1);
    }

    .guide-item i {
      font-size: 2.5rem;
      color: #c68551;
      margin-bottom: 0.5rem;
    }

    .guide-item h4 {
      font-family: 'Montserrat Alternates', sans-serif;
      font-weight: 800;
      font-size: 1.3rem;
      color: #7a4d2c;
    }

    .guide-item p {
      font-family: 'Inter', sans-serif;
      font-size: 0.9rem;
    }

    .contact-map-section {
      background: #fff5ed;
      border-radius: 48px;
      padding: 2rem;
      margin: 3rem 0 2rem 0;
      border: 1px solid #ffdbbc;
      display: flex;
      flex-wrap: wrap;
      gap: 2rem;
    }

    .contact-details {
      flex: 1;
      min-width: 250px;
    }

    .map-container {
      flex: 1;
      min-width: 280px;
      border-radius: 28px;
      overflow: hidden;
      box-shadow: 0 8px 20px rgba(0,0,0,0.1);
    }

    .map-container iframe {
      width: 100%;
      height: 100%;
      min-height: 280px;
      border: 0;
    }

    .contact-details h3, .about-section h3 {
      font-family: 'Lobster', cursive;
      font-size: 2rem;
      color: #b57c48;
      margin-bottom: 1rem;
    }

    .contact-details p {
      margin-bottom: 0.8rem;
      font-family: 'Nunito', sans-serif;
    }

    .contact-details i {
      width: 30px;
      color: #c68551;
    }

    .about-section {
      background: #fffaf2;
      border-radius: 48px;
      padding: 2rem;
      margin: 2rem 0 3rem 0;
      border: 1px solid #ffe0c6;
    }

    .vision-mission {
      display: flex;
      flex-wrap: wrap;
      gap: 1.5rem;
      margin: 1.5rem 0;
    }

    .vm-box {
      background: white;
      border-radius: 28px;
      padding: 1rem 1.5rem;
      flex: 1;
      box-shadow: 0 4px 10px rgba(0,0,0,0.05);
    }

    .vm-box h4 {
      font-family: 'Montserrat Alternates', sans-serif;
      color: #c47e48;
      margin-bottom: 0.5rem;
    }

    footer {
      background: #3e2c23;
      color: #f7e3d4;
      padding: 2rem 5%;
      margin-top: 2rem;
      border-radius: 40px 40px 0 0;
      text-align: center;
    }

    .footer-text {
      font-family: 'Roboto Mono', monospace;
      margin-top: 1rem;
      font-size: 0.8rem;
    }

    /* Modal */
    .modal {
      display: none;
      position: fixed;
      z-index: 2000;
      left: 0;
      top: 0;
      width: 100%;
      height: 100%;
      background-color: rgba(0,0,0,0.6);
      backdrop-filter: blur(3px);
      align-items: center;
      justify-content: center;
    }

    .modal-content {
      background: #fffef7;
      border-radius: 48px;
      max-width: 600px;
      width: 90%;
      max-height: 85vh;
      overflow-y: auto;
      padding: 2rem;
      position: relative;
      box-shadow: 0 25px 40px rgba(0,0,0,0.2);
      border: 1px solid #f5d5ba;
      animation: fadeInUp 0.3s ease;
    }

    @keyframes fadeInUp {
      from {
        opacity: 0;
        transform: translateY(40px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    .modal-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      border-bottom: 2px solid #ffdec6;
      padding-bottom: 0.8rem;
      margin-bottom: 1.5rem;
    }

    .modal-header h3 {
      font-family: 'Lobster', cursive;
      font-size: 2rem;
      color: #b57c48;
      margin: 0;
    }

    .close-modal {
      font-size: 2rem;
      font-weight: bold;
      color: #c68551;
      cursor: pointer;
      transition: 0.2s;
    }

    .close-modal:hover {
      color: #9b6237;
    }

    .modal-body {
      font-family: 'Nunito', sans-serif;
      color: #3e2c23;
      line-height: 1.5;
    }

    /* Chat widget - hareketli */
    .chat-widget {
      position: fixed;
      bottom: 25px;
      right: 25px;
      z-index: 1000;
      font-family: 'Inter', sans-serif;
    }

    .chat-toggle {
      background: #e6a16e;
      width: 65px;
      height: 65px;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      box-shadow: 0 8px 20px rgba(0,0,0,0.2);
      transition: all 0.2s ease;
      border: 2px solid #fff2e6;
      animation: pawPulse 1.5s ease-in-out infinite, pawWobble 3s ease-in-out infinite;
    }

    @keyframes pawPulse {
      0% { box-shadow: 0 0 0 0 rgba(230, 161, 110, 0.7); }
      70% { box-shadow: 0 0 0 12px rgba(230, 161, 110, 0); }
      100% { box-shadow: 0 0 0 0 rgba(230, 161, 110, 0); }
    }

    @keyframes pawWobble {
      0%, 100% { transform: rotate(0deg); }
      25% { transform: rotate(8deg); }
      75% { transform: rotate(-8deg); }
    }

    .chat-toggle i {
      font-size: 2.4rem;
      color: white;
      animation: iconFloat 2s ease-in-out infinite;
    }

    @keyframes iconFloat {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-4px); }
    }

    .chat-toggle:hover {
      background: #c97e4a;
      transform: scale(1.02);
      animation: none;
    }

    .chat-box {
      position: absolute;
      bottom: 80px;
      right: 0;
      width: 350px;
      max-width: 85vw;
      background: white;
      border-radius: 28px;
      box-shadow: 0 20px 35px rgba(0,0,0,0.2);
      overflow: hidden;
      display: none;
      flex-direction: column;
      border: 1px solid #fadbc4;
    }

    .chat-header {
      background: #b57c48;
      padding: 1rem;
      color: white;
      display: flex;
      align-items: center;
      gap: 10px;
      font-weight: bold;
      font-family: 'Montserrat Alternates', sans-serif;
    }

    .chat-header i {
      font-size: 1.8rem;
    }

    .chat-header span {
      font-size: 1.2rem;
    }

    .close-chat {
      margin-left: auto;
      cursor: pointer;
      font-size: 1.3rem;
    }

    .chat-messages {
      height: 350px;
      overflow-y: auto;
      padding: 1rem;
      background: #fef9f4;
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .chat-msg-bot, .chat-msg-user {
      max-width: 85%;
      padding: 10px 14px;
      border-radius: 24px;
      font-size: 0.9rem;
      line-height: 1.4;
    }

    .chat-msg-bot {
      background: #f1e2d6;
      color: #3e2c23;
      align-self: flex-start;
      border-bottom-left-radius: 6px;
      font-family: 'Nunito', sans-serif;
    }

    .chat-msg-user {
      background: #e6a16e;
      color: white;
      align-self: flex-end;
      border-bottom-right-radius: 6px;
      font-family: 'Nunito', sans-serif;
    }

    .chat-input-area {
      display: flex;
      border-top: 1px solid #f0e0d0;
      padding: 12px;
      background: white;
    }

    .chat-input-area input {
      flex: 1;
      border: none;
      padding: 10px 12px;
      border-radius: 40px;
      background: #fef3ec;
      outline: none;
      font-family: 'Inter', sans-serif;
    }

    .chat-input-area button {
      background: #e6a16e;
      border: none;
      margin-left: 10px;
      border-radius: 50%;
      width: 42px;
      height: 42px;
      color: white;
      cursor: pointer;
      transition: 0.2s;
    }

    .chat-input-area button:hover {
      background: #c47e48;
    }

    /* ===== RESPONSIVE (Mobil, Tablet, Bilgisayar) ===== */
    @media (max-width: 1024px) {
      h2 {
        font-size: 2rem;
      }
      .hero h1 {
        font-size: 3rem;
      }
      .hero-sub {
        font-size: 1.2rem;
      }
    }

    @media (max-width: 768px) {
      /* Navbar dikey */
      .navbar {
        flex-direction: column;
        gap: 1rem;
        text-align: center;
      }
      .nav-links {
        flex-wrap: wrap;
        justify-content: center;
        gap: 1rem;
      }
      .hero h1 {
        font-size: 2.2rem;
      }
      .hero-sub {
        font-size: 1rem;
      }
      .hero {
        padding: 2rem 5%;
        border-radius: 0 0 30px 30px;
      }
      h2 {
        font-size: 1.8rem;
        border-left-width: 5px;
        padding-left: 12px;
      }
      .card h3 {
        font-size: 1.5rem;
      }
      .card p {
        font-size: 0.9rem;
      }
      .tip-section {
        flex-direction: column;
        text-align: center;
        padding: 1.5rem;
      }
      .tip-left h2 {
        font-size: 1.6rem;
      }
      .tip-text {
        font-size: 1.1rem;
      }
      .guide-flex {
        gap: 1rem;
      }
      .guide-item {
        width: calc(50% - 1rem);
        min-width: 160px;
        padding: 1rem;
      }
      .contact-map-section {
        flex-direction: column;
        padding: 1.5rem;
      }
      .map-container iframe {
        min-height: 220px;
      }
      .about-section {
        padding: 1.5rem;
      }
      .vm-box {
        padding: 0.8rem 1rem;
      }
      .modal-content {
        width: 95%;
        padding: 1.2rem;
      }
      .modal-header h3 {
        font-size: 1.5rem;
      }
      .chat-box {
        width: 300px;
        right: -5px;
        bottom: 70px;
      }
      .chat-toggle {
        width: 55px;
        height: 55px;
      }
      .chat-toggle i {
        font-size: 1.8rem;
      }
    }

    @media (max-width: 480px) {
      .logo {
        font-size: 1.5rem;
      }
      .hero h1 {
        font-size: 1.8rem;
      }
      .hero .btn {
        padding: 8px 20px;
        font-size: 0.8rem;
      }
      h2 {
        font-size: 1.5rem;
      }
      .cards-grid {
        gap: 1rem;
      }
      .card {
        padding: 1.2rem;
      }
      .card-icon {
        font-size: 2.5rem;
      }
      .card h3 {
        font-size: 1.3rem;
      }
      .small-tip {
        font-size: 0.7rem;
      }
      .guide-item {
        width: 100%;
      }
      .contact-details h3, .about-section h3 {
        font-size: 1.6rem;
      }
      .contact-details p {
        font-size: 0.85rem;
      }
      .footer-text {
        font-size: 0.7rem;
      }
      .chat-messages {
        height: 280px;
      }
      .chat-msg-bot, .chat-msg-user {
        font-size: 0.8rem;
      }
    }
  </style>
</head>
<body>

<nav class="navbar">
  <a href="#" class="logo"><i class="fas fa-paw"></i> Pati Rehberi</a>
  <ul class="nav-links">
    <li><a href="#home">Anasayfa</a></li>
    <li><a href="#tips">İpuçları</a></li>
    <li><a href="#guides">Rehber</a></li>
    <li><a href="#contact">İletişim</a></li>
    <li><a href="#about">Hakkımızda</a></li>
  </ul>
</nav>

<header id="home" class="hero">
  <h1>Dostuna En İyi Bakımı Sun</h1>
  <div class="hero-sub">Sevgi dolu eller, sağlıklı patiler. Uzman ipuçları ve hayvan dostu yapay zeka asistanı ile evcil hayvanınızın mutluluğuna ortak olun.</div>
  <button class="btn" id="exploreBtn"><i class="fas fa-heart"></i> Keşfetmeye Başla</button>
</header>

<main class="container">
  <h2>🐾 Özel Bakım Kılavuzu</h2>
  <div class="cards-grid">
    <div class="card" data-animal="dog">
      <div class="card-icon"><i class="fas fa-dog"></i></div>
      <h3>Köpek Dostları</h3>
      <p>Günlük yürüyüşler, diş temizliği ve doğal mamalarla enerjik kalmalarını sağlayın.</p>
      <span class="small-tip"><i class="fas fa-lightbulb"></i> İpucu: Kulak kontrolünü haftada bir yapın.</span>
    </div>
    <div class="card" data-animal="cat">
      <div class="card-icon"><i class="fas fa-cat"></i></div>
      <h3>Kedi Kralları</h3>
      <p>Tırmalama tahtası ve feromon difüzörleri stresi azaltır. Su kabını her gün tazeleyin.</p>
      <span class="small-tip"><i class="fas fa-lightbulb"></i> İpucu: Mama kabını yüksekte tutun.</span>
    </div>
    <div class="card" data-animal="bird">
      <div class="card-icon"><i class="fas fa-dove"></i></div>
      <h3>Kanatlı Minikler</h3>
      <p>Kuşlar için kafes temizliği hayati! Haftada bir kum ve dezenfeksiyon. Günlük uçuş alanı sunun.</p>
      <span class="small-tip"><i class="fas fa-lightbulb"></i> İpucu: Aynalar ve oyuncaklar mutluluk verir.</span>
    </div>
    <div class="card" data-animal="fish">
      <div class="card-icon"><i class="fas fa-fish"></i></div>
      <h3>Balıklar & Akvaryum</h3>
      <p>Akvaryum suyu düzenli test edilmeli, filtre ve ısıtıcı dengeli çalışmalı. Türlere göre özel bakım.</p>
      <span class="small-tip"><i class="fas fa-lightbulb"></i> İpucu: Su değişiminde klor giderici kullanın.</span>
    </div>
  </div>

  <div id="tips" class="tip-section">
    <div class="tip-left">
      <h2>🍃 Anlık İlham</h2>
      <p>Her gün farklı bir öneri ile dostunun hayatını güzelleştir. Aşağıdaki butonla rastgele bir bakım mucizesi yakala!</p>
    </div>
    <div class="tip-right">
      <div class="tip-card" id="tipCard">
        <i class="fas fa-paw" style="font-size: 2rem; color: #e09d64;"></i>
        <div class="tip-text" id="randomTip">Kediler için taze nane kokusu rahatlatıcıdır. Birkaç dal nane evde doğal sakinleştirici görevi görür.</div>
        <button class="random-btn" id="newTipBtn"><i class="fas fa-sync-alt"></i> Yeni İpucu</button>
      </div>
    </div>
  </div>

  <h2>🐕 Özel Rehberler</h2>
  <div id="guides" class="guide-section">
    <div class="guide-flex">
      <div class="guide-item" data-guide="vaccine">
        <i class="fas fa-calendar-alt"></i>
        <h4>Aşı Takvimi</h4>
        <p>Köpek ve kedi aşı takvimini öğrenin.</p>
      </div>
      <div class="guide-item" data-guide="natural">
        <i class="fas fa-apple-alt"></i>
        <h4>Doğal Beslenme</h4>
        <p>Ev yapımı mamalar ve sağlıklı ödüller.</p>
      </div>
      <div class="guide-item" data-guide="training">
        <i class="fas fa-hand-holding-heart"></i>
        <h4>Davranış Eğitimi</h4>
        <p>Tuvalet, itaat ve sosyalleşme tüyoları.</p>
      </div>
      <div class="guide-item" data-guide="firstaid">
        <i class="fas fa-thermometer-half"></i>
        <h4>Acil İlk Yardım</h4>
        <p>Zehirlenme, yaralanma ve acil durumlar.</p>
      </div>
    </div>
  </div>

  <div id="contact" class="contact-map-section">
    <div class="contact-details">
      <h3><i class="fas fa-map-marker-alt"></i> İletişim</h3>
      <p><i class="fas fa-university"></i> Gümüşhane Üniversitesi, Gümüşhanevî Kampüsü</p>
      <p><i class="fas fa-location-dot"></i> Bağlarbaşı Mahallesi, 29100 Merkez / GÜMÜŞHANE</p>
      <p><i class="fas fa-envelope"></i> info@patirehberi.com</p>
      <p><i class="fas fa-phone-alt"></i> +90 456 123 45 67</p>
    </div>
    <div class="map-container">
      <iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d1507.123456789!2d39.4760!3d40.4600!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x4066b8b0a2e8f8b3%3A0x7e9a5f0b2c8d3e4f!2sG%C3%BCm%C3%BC%C5%9Fhane%20%C3%9Cniversitesi%20G%C3%BCm%C3%BC%C5%9Fhanevi%20Kamp%C3%BCs%C3%BC!5e0!3m2!1str!2str!4v1699123456789!5m2!1str!2str" allowfullscreen="" loading="lazy" referrerpolicy="no-referrer-when-downgrade"></iframe>
    </div>
  </div>

  <div id="about" class="about-section">
    <h3><i class="fas fa-paw"></i> Pati Rehberi’ne Hoş Geldiniz</h3>
    <p>Pati Rehberi, evcil hayvan severler için güvenilir, eğlenceli ve bilimsel bilgiyi bir araya getiren bir platformdur. Amacımız, her patili dostun sağlıklı, mutlu ve sevgi dolu bir yaşam sürmesine katkıda bulunmak.</p>
    <div class="vision-mission">
      <div class="vm-box">
        <h4>🔮 Vizyonumuz</h4>
        <p>Türkiye’nin en kapsamlı ve güvenilir evcil hayvan bakım platformu olmak; hayvan hakları konusunda farkındalık yaratmak.</p>
      </div>
      <div class="vm-box">
        <h4>🎯 Misyonumuz</h4>
        <p>Uzman veteriner hekimler ve davranış uzmanları eşliğinde doğru bilgiyi ücretsiz sunmak, her canlının değerli olduğu bir dünya için çalışmak.</p>
      </div>
    </div>
    <p style="margin-top: 1rem;"><strong>#PatiRehberi</strong> ile siz de dostunuzun en iyi versiyonuna destek olun. Sevgimiz patilerle büyür! 🐾</p>
  </div>
</main>

<footer>
  <div class="footer-text">
    © 2026 Pati Rehberi — Tüm patiler için sevgi ve özen. <br> Hayvan Yapay Zeka Asistanı ile 7/24 yanınızdayız.
  </div>
</footer>

<div id="guideModal" class="modal">
  <div class="modal-content">
    <div class="modal-header">
      <h3 id="modalTitle">Başlık</h3>
      <span class="close-modal">&times;</span>
    </div>
    <div class="modal-body" id="modalBody"></div>
  </div>
</div>

<div class="chat-widget">
  <div class="chat-toggle" id="chatToggle">
    <i class="fas fa-paw"></i>
  </div>
  <div class="chat-box" id="chatBox">
    <div class="chat-header">
      <i class="fas fa-dog"></i>
      <span>Pati Asistanı</span>
      <i class="fas fa-times close-chat" id="closeChat"></i>
    </div>
    <div class="chat-messages" id="chatMessages">
      <div class="chat-msg-bot">Merhaba! 🐾 Ben Pati Asistanı, yapay zeka destekli bir evcil hayvan bakım uzmanıyım. Köpek, kedi, kuş, balık, tavşan, hamster, kaplumbağa gibi tüm evcil dostlarınızla ilgili her türlü sorunuzu eksiksiz ve detaylıca yanıtlayabilirim. Beslenme, sağlık, eğitim, davranış, aşılar, acil durumlar, oyuncak önerileri, seyahat ipuçları... Ne sormak istersiniz? 😊</div>
    </div>
    <div class="chat-input-area">
      <input type="text" id="chatInput" placeholder="Örneğin: Yavru köpeğime nasıl tuvalet eğitimi verebilirim?">
      <button id="sendChatBtn"><i class="fas fa-paper-plane"></i></button>
    </div>
  </div>
</div>

<script>
  // ---------- RASTGELE İPUCU ----------
  const tipsArray = [
    "🐕 Köpeğinizin dişlerini haftada 3 kez fırçalamak diş taşı oluşumunu %70 azaltır.",
    "🐈 Kediler için dikey yaşam alanları (duvar rafları) özgüvenlerini artırır.",
    "🐠 Akvaryum suyunun sıcaklığını türüne göre ayarlayın: Lepistes 24-28°C, Japon balığı 18-22°C.",
    "🦜 Papağanınıza haftada 2 kez taze meyve verin (avokado yasak!).",
    "🐢 Kaplumbağaların kabuğunu yumuşak fırçayla nazikçe temizleyin.",
    "🐇 Tavşanlar sürekli çiğneme ihtiyacı duyar; karton rulolar idealdir.",
    "🐱 Kedinizin su kabını seramik tercih edin, plastik akneye neden olabilir.",
    "🐕 Tüy dökme döneminde omega-3 takviyesi tüyleri parlatır.",
    "🐦 Muhabbet kuşları ayna ve salıncakla oynar, ama onlarla konuşmayı unutmayın.",
    "🐟 Beta balıkları için haftada bir suyun %25'ini değiştirin."
  ];
  const randomTipEl = document.getElementById('randomTip');
  const newTipBtn = document.getElementById('newTipBtn');
  function getRandomTip() { return tipsArray[Math.floor(Math.random() * tipsArray.length)]; }
  function updateTip() { randomTipEl.textContent = getRandomTip(); }
  newTipBtn.addEventListener('click', updateTip);

  const exploreBtn = document.getElementById('exploreBtn');
  exploreBtn.addEventListener('click', () => {
    alert('🐾 Harika! İşte size özel bakım ipuçları ve rehberler.');
    document.querySelector('.cards-grid').scrollIntoView({ behavior: 'smooth', block: 'start' });
  });

  document.querySelectorAll('.nav-links a').forEach(anchor => {
    anchor.addEventListener('click', function(e) {
      e.preventDefault();
      const targetId = this.getAttribute('href').substring(1);
      const targetElement = document.getElementById(targetId);
      if (targetElement) {
        targetElement.scrollIntoView({ behavior: 'smooth', block: 'start' });
      }
    });
  });

  // ---------- HAYVAN SESLERİ VE HAREKET ----------
  const animalSounds = {
    dog: { text: "Hav hav! 🐕", speech: "Hav hav" },
    cat: { text: "Miyav! 🐱", speech: "Miyav" },
    bird: { text: "Cik cik! 🐦", speech: "Cik cik" },
    fish: { text: "Glug glug! 🐟", speech: "Glug glug" }
  };

  function playAnimalSound(animalType, cardElement) {
    if (!animalSounds[animalType]) return;
    const soundData = animalSounds[animalType];
    cardElement.classList.add('card-shake');
    setTimeout(() => {
      cardElement.classList.remove('card-shake');
    }, 300);
    const tag = document.createElement('div');
    tag.className = 'sound-tag';
    tag.textContent = soundData.text;
    cardElement.style.position = 'relative';
    cardElement.appendChild(tag);
    setTimeout(() => {
      if (tag.parentNode) tag.remove();
    }, 1000);
    if ('speechSynthesis' in window) {
      const utterance = new SpeechSynthesisUtterance(soundData.speech);
      utterance.lang = 'tr-TR';
      utterance.rate = 0.9;
      utterance.pitch = 1.1;
      window.speechSynthesis.cancel();
      window.speechSynthesis.speak(utterance);
    }
  }

  const animalCards = document.querySelectorAll('.card');
  animalCards.forEach(card => {
    const animalAttr = card.getAttribute('data-animal');
    if (animalAttr) {
      card.addEventListener('click', (e) => {
        e.stopPropagation();
        playAnimalSound(animalAttr, card);
      });
    }
  });

  // ---------- MODAL REHBERLER ----------
  const modal = document.getElementById('guideModal');
  const modalTitle = document.getElementById('modalTitle');
  const modalBody = document.getElementById('modalBody');
  const closeModalBtn = document.querySelector('.close-modal');

  function openModal(title, contentHTML) {
    modalTitle.innerText = title;
    modalBody.innerHTML = contentHTML;
    modal.style.display = 'flex';
  }

  closeModalBtn.addEventListener('click', () => {
    modal.style.display = 'none';
  });
  window.addEventListener('click', (e) => {
    if (e.target === modal) modal.style.display = 'none';
  });

  const guideContents = {
    vaccine: {
      title: "🐾 Aşı Takvimi",
      content: `
        <h4>🐕 Köpekler İçin Temel Aşı Takvimi:</h4>
        <ul>
          <li><strong>6-8 Hafta:</strong> Karma (Distemper, Hepatitis, Parvovirus, Parainfluenza)</li>
          <li><strong>10-12 Hafta:</strong> Karma 2. doz + Corona aşısı (opsiyonel)</li>
          <li><strong>12-14 Hafta:</strong> Kuduz aşısı (ilk doz, yasal zorunluluk)</li>
          <li><strong>16. Hafta:</strong> Karma 3. doz (bazı veterinerler önerir)</li>
          <li><strong>Yıllık:</strong> Karma ve kuduz rapel (hatırlatma) dozları</li>
        </ul>
        <h4>🐱 Kediler İçin Temel Aşı Takvimi:</h4>
        <ul>
          <li><strong>8-9 Hafta:</strong> Karma (Panlökopeni, Herpes, Calicivirus)</li>
          <li><strong>12. Hafta:</strong> Lösemi (FeLV) aşısı (dışarı çıkan kediler için)</li>
          <li><strong>13-14 Hafta:</strong> Kuduz aşısı</li>
          <li><strong>Yıllık:</strong> Karma ve kuduz rapel</li>
        </ul>
        <p>💡 <strong>Not:</strong> Aşı takvimi için mutlaka veteriner hekiminize danışın. Bölgesel risklere göre ek aşılar gerekebilir.</p>
      `
    },
    natural: {
      title: "🥩 Doğal Beslenme Rehberi",
      content: `
        <h4>Ev Yapımı Mama Yaparken Dikkat Edilecekler:</h4>
        <ul>
          <li>Köpekler için %60 et, %30 sebze, %10 tahıl ideal orandır.</li>
          <li>Kediler için kesinlikle <strong>et ağırlıklı</strong> (%85 et, %10 ciğer/yürek, %5 sebze) beslenme şart.</li>
          <li>Pişmiş kemik vermeyin. Çiğ kemik sadece denetimli verilmeli.</li>
          <li><strong>Yasaklı yiyecekler:</strong> Soğan, sarımsak, üzüm, çikolata, ksilitol, avokado.</li>
          <li>Doğal takviyeler: Balık yağı (Omega-3), zerdeçal, maydanoz (köpekler için).</li>
        </ul>
      `
    },
    training: {
      title: "🎓 Davranış Eğitimi",
      content: `
        <h4>Tuvalet Eğitimi (Köpek & Kedi):</h4>
        <ul>
          <li>Köpek: Sabah, yemeklerden sonra ve uykudan hemen sonra dışarı çıkarın. Başardığında ödül maması.</li>
          <li>Kedi: Kum kabını temiz tutun, birden fazla kum kabı bulundurun.</li>
        </ul>
        <h4>Temel İtaat Komutları (Köpek):</h4>
        <ul>
          <li><strong>Otur:</strong> Ödülü burnunun hizasından yukarı kaldırarak.</li>
          <li><strong>Yat:</strong> "Otur" pozisyonundan ödülü yere doğru çekerek.</li>
          <li><strong>Gel:</strong> Uzun tasma ile çağırıp ödüllendirin.</li>
        </ul>
        <p>Kediler için tırmalama tahtası, interaktif oyuncaklar ve yüksek tünekler önerilir. Asla fiziksel ceza uygulamayın!</p>
      `
    },
    firstaid: {
      title: "🚑 Acil İlk Yardım",
      content: `
        <h4>Zehirlenme Şüphesi:</h4>
        <ul>
          <li>HEMEN veterinere başvurun. Kusturmayı ASLA kendiniz denemeyin.</li>
          <li>Belirtiler: kusma, ishal, titreme, nöbet, aşırı salya.</li>
        </ul>
        <h4>Kanama / Yaralanma:</h4>
        <ul>
          <li>Temiz bir bezle yaranın üzerine baskı uygulayın. Turnike kullanmayın.</li>
          <li>Kırık şüphesinde hayvanı hareket ettirmeyin, sert zemine sabitleyin.</li>
        </ul>
        <h4>Sıcak Çarpması:</h4>
        <ul>
          <li>Serin yere alın, ılık su ile vücudunu ıslatın, azar azar su içirin.</li>
          <li>Kesinlikle buzlu suya sokmayın.</li>
        </ul>
        <p>Acil veteriner numaralarını önceden öğrenin. Evcil hayvan ilk yardım çantası bulundurun.</p>
      `
    }
  };

  const guideItems = document.querySelectorAll('.guide-item');
  guideItems.forEach(item => {
    item.addEventListener('click', () => {
      const guideType = item.getAttribute('data-guide');
      if (guideType && guideContents[guideType]) {
        openModal(guideContents[guideType].title, guideContents[guideType].content);
      } else {
        openModal("Bilgi", "<p>İçerik hazırlanıyor. Lütfen daha sonra tekrar deneyin.</p>");
      }
    });
  });

  // ---------- PATİ ASİSTANI (tüm soruları eksiksiz cevaplar) ----------
  const chatToggle = document.getElementById('chatToggle');
  const chatBox = document.getElementById('chatBox');
  const closeChat = document.getElementById('closeChat');
  const chatMessages = document.getElementById('chatMessages');
  const chatInput = document.getElementById('chatInput');
  const sendBtn = document.getElementById('sendChatBtn');

  function openChat() { chatBox.style.display = 'flex'; }
  function closeChatBox() { chatBox.style.display = 'none'; }
  chatToggle.addEventListener('click', openChat);
  closeChat.addEventListener('click', closeChatBox);

  // Kapsamlı cevap fonksiyonu (her soruya detaylı yanıt)
  function getDetailedReply(userMessage) {
    const msg = userMessage.toLowerCase().trim();
    
    if (msg.includes("merhaba") || msg.includes("selam") || msg.includes("iyi günler")) {
      return "🐾 Merhaba! Ben Pati Asistanı. Evcil dostunuzla ilgili her türlü sorunuzu bana iletebilirsiniz. Örneğin: 'Köpeğimin tüyleri çok dökülüyor, ne yapmalıyım?' veya 'Kedim sürekli mobilyaları tırmalıyor, çözüm nedir?' gibi. Size en iyi şekilde yardımcı olacağım!";
    }
    if (msg.includes("teşekkür") || msg.includes("sağ ol") || msg.includes("eyvallah")) {
      return "💛 Ne demek, yardımcı olabildiğime çok sevindim! Başka bir sorunuz olursa her zaman buradayım. Patili dostunuza sevgiler! 🐾";
    }
    if (msg.includes("nasılsın") || msg.includes("naber")) {
      return "🐕 Ben bir yapay zeka asistanıyım, her zaman %100 çalışır durumdayım ve size yardım etmek için sabırsızlanıyorum! Siz nasılsınız? Evcil hayvanınızla ilgili bir sorunuz mu var?";
    }
    
    // Köpek
    if (msg.includes("köpek") || msg.includes("dog") || msg.includes("yavru köpek")) {
      if (msg.includes("mama") || msg.includes("beslenme") || msg.includes("ne yemeli")) {
        return "🐕 Köpek beslenmesi: Yavru köpekler (2-12 ay) günde 3-4 öğün yüksek kaliteli yavru maması ile beslenmelidir. Yetişkin köpekler için günde 2 öğün yeterlidir. Köpeğinizin ırkına, yaşına ve aktivite seviyesine uygun mama seçin. Kesinlikle yasak olanlar: Çikolata, soğan, sarımsak, üzüm, avokado, ksilitol (sakız ve diş macunlarında), alkol, kahve, hamur işleri, kemik (pişmiş kemik asla!). Sağlıklı atıştırmalıklar: Havuç, elma (çekirdeksiz), kabak, yaban mersini. Daima taze su bulundurun. Özel diyet gereksinimleri için veterinerinize danışın.";
      } else if (msg.includes("eğitim") || msg.includes("tuvalet") || msg.includes("itaat") || msg.includes("otur")) {
        return "🎓 Köpek eğitimi: Tuvalet eğitimi için sabah, yemeklerden sonra ve uykudan hemen sonra dışarı çıkarın, doğru yere yaptığında ödül maması ve sözlü övgü verin. Hata yaptığında asla bağırmayın, sadece sessizce temizleyin. Temel itaat komutları: 'Otur' (ödülü burnundan yukarı kaldırın), 'Yat' (otur pozisyonundan ödülü yere doğru çekin), 'Gel' (uzun tasma ile çağırıp ödüllendirin), 'Bekle' (el işaretiyle). Pozitif pekiştirme yöntemi en etkilisidir. Haftada 3-4 kez kısa seanslar (5-10 dakika) yeterlidir. Sabır ve tutarlılık çok önemli!";
      } else if (msg.includes("aşı") || msg.includes("parazit")) {
        return "💉 Köpek aşı takvimi: 6-8 haftada ilk karma (Distemper, Hepatitis, Parvovirus, Parainfluenza), 10-12 haftada ikinci karma + Corona (opsiyonel), 12-14 haftada kuduz (yasal zorunluluk), 16. haftada üçüncü karma (bazı veterinerler önerir). Yıllık rapel dozları unutmayın. İç parazit: 2, 4, 6, 8. haftalarda, sonra 3 ayda bir. Dış parazit (pire, kene): Mevsimsel olarak ayda bir (damla, tasma veya sprey). Mutlaka veteriner hekiminize danışın!";
      } else {
        return "🐕 Köpekler hakkında genel bilgi: Köpekler sosyal hayvanlardır, günlük egzersiz (yürüyüş, oyun) şarttır. Zeka oyuncakları ile zihinsel uyarım sağlayın. Sevgi ve tutarlı sınırlar mutlu bir köpek için anahtardır. Hangi konuda daha detaylı bilgi istersiniz? Beslenme, eğitim, sağlık, aşılar, tüy bakımı, davranış sorunları... Lütfen belirtin.";
      }
    }
    // Kedi
    else if (msg.includes("kedi") || msg.includes("cat") || msg.includes("pisi")) {
      if (msg.includes("mama") || msg.includes("beslenme")) {
        return "🐟 Kedi beslenmesi: Kediler zorunlu etoburdur, bu nedenle yüksek proteinli (en az %40) et bazlı mamalar tercih edilmelidir. Asla köpek maması vermeyin (taurin eksikliği). Kuru mama yanında her zaman taze su bulundurun. Süt içirmeyin (çoğu kedi laktoz intoleransıdır). Yasaklı yiyecekler: Soğan, sarımsak, üzüm, çikolata, avokado, çiğ hamur, ksilitol. Haftada 1-2 kez yaş mama verebilirsiniz. Kedinizin kilosunu kontrol edin, obezite ciddi sorunlara yol açar.";
      } else if (msg.includes("kusma") || msg.includes("kusuyor")) {
        return "😿 Kedilerde kusma: Tüy yumağı (en sık neden), hızlı yemek yeme, mama değişimi veya hastalık belirtisi olabilir. Sık sık kusuyorsa (günde 2+'dan fazla), kusmukta kan varsa, halsizlik veya iştahsızlık varsa hemen veterinere gidin. Tüy yumakları için haftada 2-3 kez fırçalayın, kedi çimi veya malt ezmesi kullanabilirsiniz.";
      } else if (msg.includes("kum") || msg.includes("tuvalet")) {
        return "📦 Kedi tuvaleti eğitimi ve bakımı: Kediler doğal olarak temizdir. Kum kabı günde 1 kez temizlenmeli, ayda 1 kez komple değiştirilmelidir. Evde kedi sayısı +1 kadar kum kabı bulundurun (örneğin 2 kedi için 3 kutu). Kutu dışına yapma varsa: stres, tıbbi sorun veya kutu temiz değildir. Veterinere danışın.";
      } else if (msg.includes("tırmalama") || msg.includes("mobilya")) {
        return "🐱 Mobilya tırmalama sorunu: Kediler tırmalayarak bölge işaretler ve tırnaklarını keskinleştirir. Çözüm: Evin farklı yerlerine tırmalama tahtaları (halatlı, karton, eğimli) yerleştirin. Tırmalama tahtasını feromon spreyi veya kedi nanesi ile cezbedici hale getirin. Asla tırnak çektirmeyin! Düzenli tırnak kesimi yapın (2-3 haftada bir).";
      } else {
        return "🐱 Kediler bağımsız ama sevgi dolu canlılardır. Tırmalama tahtası, yüksek tünekler, interaktif oyuncaklar ve düzenli oyun seansları mutlu bir kedi için olmazsa olmazdır. Hangi konuda yardımcı olabilirim? Beslenme, sağlık, davranış sorunları, aşılar, tuvalet eğitimi... Sorunuzu detaylandırın.";
      }
    }
    // Kuş
    else if (msg.includes("kuş") || msg.includes("muhabbet") || msg.includes("papağan")) {
      return "🐦 Kuş bakımı: Kafes mümkün olduğunca geniş olmalı (kanat açıklığının 2 katı). Günlük en az 1-2 saat güvenli bir odada uçuş serbestliği şart. Taze meyve (elma, muz, üzüm) ve sebzeler haftada 2-3 kez verin. Avokado, çikolata, soğan, sarımsak kesinlikle yasak! Kafes temizliği haftada bir dezenfektanla yapılmalı. Tünekler doğal dal olmalı. Ayna ve salıncak gibi oyuncaklar stresi azaltır. Hastalık belirtileri: Tüy kabartma, sürekli uyuma, iştahsızlık. Veterinere başvurun.";
    }
    // Balık
    else if (msg.includes("balık") || msg.includes("akvaryum") || msg.includes("beta")) {
      return "🐠 Akvaryum balıkları bakımı: Su kalitesi her şeydir. Haftada bir %20-25 su değişimi yapın, klor giderici kullanın. Su sıcaklığını türüne göre ayarlayın: Lepistes 24-28°C, Japon balığı 18-22°C, Beta 25-27°C. Filtre her zaman çalışmalı. Yemlemeyi günde 1-2 kez, 2-3 dakikada tüketebilecekleri kadar yapın. Yaygın hastalıklar: Beyaz benek (ich) - su sıcaklığını 1-2 derece artırın ve akvaryum tuzu. Balıklarınızı gözlemleyin, hareketsizlik veya anormal yüzme sorun belirtisidir.";
    }
    // Acil
    else if (msg.includes("acil") || msg.includes("zehir") || msg.includes("zehirlenme") || msg.includes("nöbet")) {
      return "🚨 ACİL DURUM! Zehirlenme şüphesinde, nöbet, bayılma veya şiddetli kanamada HEMEN EN YAKIN VETERİNER KLİNİĞİNE BAŞVURUN. Asla kendi başınıza kusturmaya çalışmayın. Sıcak çarpmasında: Serin yere alın, ılık su ile vücudunu ıslatın, azar azar su içirin. Kanamada: Temiz bir bezle baskı uygulayın. Acil numaralarınızı önceden telefonunuza kaydedin!";
    }
    // Genel
    else {
      return "🐾 Ben Pati Asistanı, evcil hayvan bakımı hakkında her türlü sorunuzu yanıtlayabilirim. Köpek, kedi, kuş, balık, tavşan, hamster, kaplumbağa gibi tüm dostlarınızla ilgili beslenme, sağlık, eğitim, davranış, aşılar, acil durumlar, oyuncak önerileri, seyahat ipuçları gibi konularda size detaylı bilgi verebilirim. Lütfen sorunuzu daha spesifik sorar mısınız? Örneğin: 'Yavru kedime nasıl tuvalet eğitimi verebilirim?' veya 'Muhabbet kuşum neden tüylerini yoluyor?'";
    }
  }

  function addMessage(sender, text) {
    const msgDiv = document.createElement('div');
    msgDiv.classList.add(sender === 'user' ? 'chat-msg-user' : 'chat-msg-bot');
    msgDiv.textContent = text;
    chatMessages.appendChild(msgDiv);
    chatMessages.scrollTop = chatMessages.scrollHeight;
  }

  function sendMessage() {
    const userText = chatInput.value.trim();
    if (userText === "") return;
    addMessage('user', userText);
    chatInput.value = "";
    setTimeout(() => {
      const reply = getDetailedReply(userText);
      addMessage('bot', reply);
    }, 200);
  }

  sendBtn.addEventListener('click', sendMessage);
  chatInput.addEventListener('keypress', (e) => {
    if (e.key === 'Enter') sendMessage();
  });
</script>
</body>
</html>
