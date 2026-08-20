<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <meta name="description" content="Customizaê — transforme suas roupas em peças únicas. Patches, pinturas, bordados e customização sustentável.">
  <meta name="theme-color" content="#0a0a0a">

  <title>Customizaê — Sua roupa. Seu estilo. Sua identidade.</title>

  <!-- Google Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Anton&family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">

  <style>

    /* =========================================================
       RESET
    ========================================================= */

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: "Inter", sans-serif;
      background: #0a0a0a;
      color: #f5f5f5;
      overflow-x: hidden;
    }

    img {
      max-width: 100%;
      display: block;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    button,
    input,
    textarea,
    select {
      font: inherit;
    }

    button {
      cursor: pointer;
    }

    :root {
      --black: #080808;
      --dark: #101010;
      --dark-2: #171717;
      --white: #f5f5f5;
      --gray: #a5a5a5;
      --border: rgba(255,255,255,.1);
      --lime: #d7ff00;
      --pink: #ff3cac;
      --purple: #784cff;
      --max: 1200px;
    }

    .container {
      width: min(92%, var(--max));
      margin: auto;
    }

    .accent {
      color: var(--lime);
    }

    /* =========================================================
       SCROLLBAR
    ========================================================= */

    ::-webkit-scrollbar {
      width: 8px;
    }

    ::-webkit-scrollbar-track {
      background: #080808;
    }

    ::-webkit-scrollbar-thumb {
      background: #333;
      border-radius: 20px;
    }

    ::-webkit-scrollbar-thumb:hover {
      background: var(--lime);
    }

    /* =========================================================
       HEADER
    ========================================================= */

    header {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      z-index: 1000;
      background: rgba(8,8,8,.82);
      backdrop-filter: blur(16px);
      border-bottom: 1px solid rgba(255,255,255,.06);
    }

    .nav {
      height: 78px;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .logo {
      display: flex;
      flex-direction: column;
      line-height: .9;
    }

    .logo strong {
      font-family: "Anton", sans-serif;
      font-size: 28px;
      letter-spacing: 1px;
    }

    .logo span {
      font-size: 8px;
      letter-spacing: 2px;
      color: #aaa;
      margin-top: 6px;
    }

    .nav-links {
      display: flex;
      gap: 28px;
      align-items: center;
      list-style: none;
    }

    .nav-links a {
      color: #ccc;
      font-size: 13px;
      font-weight: 700;
      transition: .25s;
    }

    .nav-links a:hover {
      color: var(--lime);
    }

    .nav-cta {
      padding: 12px 18px;
      background: var(--lime);
      color: #000 !important;
      border-radius: 6px;
    }

    .menu-button {
      display: none;
      border: 0;
      background: transparent;
      color: white;
      font-size: 28px;
    }

    /* =========================================================
       HERO
    ========================================================= */

    .hero {
      min-height: 100vh;
      display: flex;
      align-items: center;
      position: relative;
      overflow: hidden;
      padding-top: 80px;
      background:
        radial-gradient(circle at 80% 20%, rgba(120,76,255,.25), transparent 30%),
        radial-gradient(circle at 10% 80%, rgba(215,255,0,.08), transparent 25%),
        #080808;
    }

    .hero::before {
      content: "";
      position: absolute;
      inset: 0;
      opacity: .08;
      background-image:
        linear-gradient(#fff 1px, transparent 1px),
        linear-gradient(90deg, #fff 1px, transparent 1px);
      background-size: 50px 50px;
      mask-image: linear-gradient(to bottom, black, transparent);
    }

    .hero-content {
      position: relative;
      z-index: 2;
      width: 58%;
    }

    .eyebrow {
      display: inline-flex;
      align-items: center;
      gap: 9px;
      padding: 8px 12px;
      border: 1px solid var(--border);
      background: rgba(255,255,255,.04);
      border-radius: 30px;
      color: #ccc;
      font-size: 11px;
      font-weight: 800;
      text-transform: uppercase;
      letter-spacing: 1px;
      margin-bottom: 24px;
    }

    .eyebrow i {
      width: 7px;
      height: 7px;
      background: var(--lime);
      border-radius: 50%;
      box-shadow: 0 0 12px var(--lime);
    }

    .hero h1 {
      font-family: "Anton", sans-serif;
      text-transform: uppercase;
      font-size: clamp(65px, 9vw, 125px);
      line-height: .88;
      letter-spacing: -2px;
      max-width: 850px;
    }

    .hero h1 span {
      color: var(--lime);
      display: block;
    }

    .hero p {
      max-width: 650px;
      color: #aaa;
      font-size: 17px;
      line-height: 1.7;
      margin: 30px 0;
    }

    .hero-buttons {
      display: flex;
      gap: 12px;
      flex-wrap: wrap;
    }

    .btn {
      display: inline-flex;
      justify-content: center;
      align-items: center;
      gap: 8px;
      min-height: 52px;
      padding: 0 24px;
      border-radius: 6px;
      font-size: 13px;
      font-weight: 800;
      border: 1px solid transparent;
      transition: .25s;
    }

    .btn-primary {
      background: var(--lime);
      color: #000;
    }

    .btn-primary:hover {
      transform: translateY(-3px);
      box-shadow: 0 10px 30px rgba(215,255,0,.2);
    }

    .btn-outline {
      border-color: #333;
      color: #fff;
      background: rgba(255,255,255,.03);
    }

    .btn-outline:hover {
      border-color: var(--lime);
      color: var(--lime);
    }

    /* HERO VISUAL */

    .hero-visual {
      position: absolute;
      right: 5%;
      top: 18%;
      width: 38%;
      height: 65%;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .clothing-card {
      width: min(420px, 90%);
      height: 500px;
      border-radius: 18px;
      position: relative;
      overflow: hidden;
      transform: rotate(5deg);
      background:
        linear-gradient(145deg, rgba(255,255,255,.1), transparent),
        linear-gradient(135deg, #242424, #080808);
      border: 1px solid rgba(255,255,255,.12);
      box-shadow: 30px 40px 100px rgba(0,0,0,.8);
    }

    .clothing-card::before {
      content: "CUSTOMIZAÊ";
      position: absolute;
      font-family: "Anton";
      font-size: 60px;
      color: rgba(255,255,255,.04);
      transform: rotate(-20deg);
      top: 120px;
      left: -40px;
      white-space: nowrap;
    }

    .shirt-shape {
      position: absolute;
      width: 210px;
      height: 280px;
      left: 50%;
      top: 50%;
      transform: translate(-50%,-50%);
      background: #151515;
      clip-path: polygon(
        20% 0,
        35% 10%,
        50% 13%,
        65% 10%,
        80% 0,
        100% 18%,
        85% 35%,
        75% 25%,
        75% 100%,
        25% 100%,
        25% 25%,
        15% 35%,
        0 18%
      );
      border: 1px solid #444;
    }

    .shirt-print {
      position: absolute;
      left: 50%;
      top: 48%;
      transform: translate(-50%,-50%) rotate(-5deg);
      font-family: "Anton";
      font-size: 40px;
      color: var(--lime);
      white-space: nowrap;
    }

    .floating-tag {
      position: absolute;
      bottom: 20px;
      left: 20px;
      background: var(--lime);
      color: #000;
      padding: 10px 15px;
      font-weight: 900;
      font-size: 11px;
      transform: rotate(-5deg);
    }

    /* =========================================================
       MARQUEE
    ========================================================= */

    .marquee {
      overflow: hidden;
      background: var(--lime);
      color: #000;
      border-top: 1px solid #000;
      border-bottom: 1px solid #000;
    }

    .marquee-track {
      display: flex;
      width: max-content;
      animation: marquee 18s linear infinite;
    }

    .marquee span {
      font-family: "Anton";
      font-size: 24px;
      padding: 14px 25px;
      text-transform: uppercase;
    }

    @keyframes marquee {
      to {
        transform: translateX(-50%);
      }
    }

    /* =========================================================
       SECTION
    ========================================================= */

    section {
      padding: 110px 0;
    }

    .section-header {
      margin-bottom: 55px;
    }

    .section-label {
      color: var(--lime);
      font-size: 11px;
      text-transform: uppercase;
      letter-spacing: 2px;
      font-weight: 900;
      margin-bottom: 12px;
    }

    .section-title {
      font-family: "Anton";
      text-transform: uppercase;
      font-size: clamp(42px, 6vw, 75px);
      line-height: .95;
    }

    .section-description {
      max-width: 600px;
      color: #888;
      line-height: 1.7;
      margin-top: 18px;
    }

    /* =========================================================
       PROBLEM
    ========================================================= */

    .problem {
      background: #0d0d0d;
    }

    .problem-grid {
      display: grid;
      grid-template-columns: repeat(3,1fr);
      gap: 15px;
    }

    .problem-card {
      min-height: 280px;
      padding: 30px;
      border: 1px solid var(--border);
      background: #121212;
      position: relative;
      overflow: hidden;
      transition: .3s;
    }

    .problem-card:hover {
      transform: translateY(-7px);
      border-color: rgba(215,255,0,.35);
    }

    .problem-number {
      font-family: "Anton";
      font-size: 70px;
      color: #242424;
      position: absolute;
      right: 15px;
      top: 5px;
    }

    .problem-icon {
      font-size: 28px;
      margin-bottom: 45px;
    }

    .problem-card h3 {
      font-size: 21px;
      margin-bottom: 12px;
    }

    .problem-card p {
      color: #888;
      font-size: 14px;
      line-height: 1.6;
    }

    /* =========================================================
       HOW IT WORKS
    ========================================================= */

    .steps {
      display: grid;
      grid-template-columns: repeat(4,1fr);
      gap: 15px;
    }

    .step {
      border-top: 1px solid #333;
      padding-top: 25px;
    }

    .step-number {
      font-family: "Anton";
      color: var(--lime);
      font-size: 50px;
      margin-bottom: 25px;
    }

    .step h3 {
      font-size: 18px;
      margin-bottom: 10px;
    }

    .step p {
      color: #777;
      font-size: 14px;
      line-height: 1.6;
    }

    /* =========================================================
       SERVICES
    ========================================================= */

    .services {
      background: #f2f2f2;
      color: #080808;
    }

    .services .section-description {
      color: #666;
    }

    .price-grid {
      display: grid;
      grid-template-columns: repeat(4,1fr);
      gap: 12px;
    }

    .price-card {
      background: white;
      padding: 28px;
      min-height: 260px;
      border: 1px solid #ddd;
      position: relative;
      transition: .3s;
    }

    .price-card:hover {
      transform: translateY(-7px);
      box-shadow: 0 20px 40px rgba(0,0,0,.1);
    }

    .price-card.featured {
      background: #080808;
      color: white;
      transform: scale(1.03);
    }

    .price-card.featured:hover {
      transform: scale(1.03) translateY(-7px);
    }

    .price-card small {
      text-transform: uppercase;
      font-size: 9px;
      font-weight: 900;
      letter-spacing: 1.5px;
      color: #888;
    }

    .price-card h3 {
      margin-top: 25px;
      font-size: 18px;
    }

    .price {
      font-family: "Anton";
      font-size: 42px;
      margin: 25px 0 12px;
    }

    .price-card p {
      color: #777;
      font-size: 12px;
      line-height: 1.5;
    }

    .price-card.featured p {
      color: #aaa;
    }

    /* =========================================================
       GALLERY
    ========================================================= */

    .gallery {
      background: #080808;
    }

    .gallery-grid {
      display: grid;
      grid-template-columns: repeat(3,1fr);
      gap: 15px;
    }

    .gallery-card {
      min-height: 500px;
      background: #151515;
      border: 1px solid var(--border);
      overflow: hidden;
      position: relative;
    }

    .gallery-image {
      height: 390px;
      position: relative;
      overflow: hidden;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .gallery-image.before {
      background:
        linear-gradient(135deg, #222, #555);
    }

    .gallery-image.process {
      background:
        radial-gradient(circle at 30% 30%, var(--pink), transparent 25%),
        linear-gradient(135deg, #111, #302050);
    }

    .gallery-image.after {
      background:
        radial-gradient(circle at 70% 30%, var(--lime), transparent 25%),
        linear-gradient(135deg, #111, #252525);
    }

    .gallery-image::after {
      content: attr(data-label);
      position: absolute;
      top: 15px;
      left: 15px;
      background: #000;
      padding: 7px 10px;
      font-size: 9px;
      font-weight: 900;
      letter-spacing: 1px;
    }

    .mock-shirt {
      width: 170px;
      height: 220px;
      background: #171717;
      clip-path: polygon(
        20% 0,
        35% 10%,
        50% 13%,
        65% 10%,
        80% 0,
        100% 18%,
        85% 35%,
        75% 25%,
        75% 100%,
        25% 100%,
        25% 25%,
        15% 35%,
        0 18%
      );
      position: relative;
    }

    .process .mock-shirt {
      background: #252525;
    }

    .after .mock-shirt {
      background: #101010;
    }

    .shirt-art {
      position: absolute;
      inset: 50px 20px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-family: "Anton";
      font-size: 24px;
      color: var(--lime);
      text-align: center;
    }

    .gallery-info {
      padding: 22px;
    }

    .gallery-info h3 {
      font-size: 17px;
      margin-bottom: 8px;
    }

    .gallery-info p {
      color: #777;
      font-size: 12px;
      line-height: 1.5;
    }

    /* =========================================================
       SUSTAINABILITY
    ========================================================= */

    .sustainability {
      background:
        linear-gradient(rgba(8,8,8,.85),rgba(8,8,8,.95)),
        radial-gradient(circle at 70% 50%, #333, #080808);
      position: relative;
      overflow: hidden;
    }

    .sustainability-content {
      max-width: 850px;
    }

    .sustainability h2 {
      font-family: "Anton";
      font-size: clamp(50px,8vw,100px);
      text-transform: uppercase;
      line-height: .9;
    }

    .sustainability h2 span {
      color: var(--lime);
    }

    .sustainability p {
      color: #999;
      max-width: 650px;
      line-height: 1.8;
      margin: 30px 0;
    }

    .impact {
      display: flex;
      gap: 50px;
      flex-wrap: wrap;
    }

    .impact strong {
      font-family: "Anton";
      font-size: 45px;
      display: block;
      color: var(--lime);
    }

    .impact span {
      color: #777;
      font-size: 11px;
      text-transform: uppercase;
      letter-spacing: 1px;
    }

    /* =========================================================
       CONTACT
    ========================================================= */

    .contact {
      background: #111;
    }

    .contact-grid {
      display: grid;
      grid-template-columns: .8fr 1.2fr;
      gap: 60px;
      align-items: start;
    }

    .contact-info h2 {
      font-family: "Anton";
      font-size: 70px;
      line-height: .9;
      text-transform: uppercase;
    }

    .contact-info p {
      color: #888;
      line-height: 1.7;
      margin: 25px 0;
    }

    .social-link {
      display: inline-block;
      color: var(--lime);
      font-weight: 800;
    }

    .form {
      background: #171717;
      padding: 30px;
      border: 1px solid var(--border);
    }

    .form-row {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
    }

    .field {
      margin-bottom: 13px;
    }

    .field label {
      display: block;
      font-size: 10px;
      text-transform: uppercase;
      letter-spacing: 1px;
      font-weight: 800;
      color: #888;
      margin-bottom: 7px;
    }

    .field input,
    .field textarea,
    .field select {
      width: 100%;
      border: 1px solid #292929;
      background: #0d0d0d;
      color: white;
      padding: 14px;
      outline: none;
      border-radius: 4px;
    }

    .field input:focus,
    .field textarea:focus,
    .field select:focus {
      border-color: var(--lime);
    }

    .field textarea {
      min-height: 120px;
      resize: vertical;
    }

    .form button {
      width: 100%;
      border: none;
    }

    /* =========================================================
       FOOTER
    ========================================================= */

    footer {
      background: #050505;
      border-top: 1px solid var(--border);
      padding: 50px 0 25px;
    }

    .footer-grid {
      display: grid;
      grid-template-columns: 1.5fr 1fr 1fr 1fr;
      gap: 30px;
      padding-bottom: 50px;
    }

    footer .logo {
      margin-bottom: 18px;
    }

    footer p {
      color: #666;
      max-width: 280px;
      font-size: 12px;
      line-height: 1.7;
    }

    .footer-column h4 {
      font-size: 11px;
      text-transform: uppercase;
      letter-spacing: 1px;
      margin-bottom: 18px;
    }

    .footer-column a {
      display: block;
      color: #777;
      font-size: 12px;
      margin-bottom: 10px;
      transition: .2s;
    }

    .footer-column a:hover {
      color: var(--lime);
    }

    .copyright {
      padding-top: 25px;
      border-top: 1px solid var(--border);
      display: flex;
      justify-content: space-between;
      gap: 20px;
      color: #555;
      font-size: 10px;
    }

    /* =========================================================
       ANIMATIONS
    ========================================================= */

    .reveal {
      opacity: 0;
      transform: translateY(35px);
      transition: opacity .7s ease, transform .7s ease;
    }

    .reveal.active {
      opacity: 1;
      transform: translateY(0);
    }

    /* =========================================================
       TOAST
    ========================================================= */

    .toast {
      position: fixed;
      bottom: 25px;
      right: 25px;
      background: var(--lime);
      color: #000;
      padding: 15px 20px;
      border-radius: 6px;
      font-size: 13px;
      font-weight: 800;
      z-index: 9999;
      transform: translateY(150px);
      opacity: 0;
      transition: .3s;
    }

    .toast.show {
      transform: translateY(0);
      opacity: 1;
    }

    /* =========================================================
       RESPONSIVE
    ========================================================= */

    @media (max-width: 1000px) {

      .hero-content {
        width: 65%;
      }

      .hero-visual {
        opacity: .45;
        width: 50%;
      }

      .price-grid {
        grid-template-columns: repeat(2,1fr);
      }

      .footer-grid {
        grid-template-columns: repeat(2,1fr);
      }
    }

    @media (max-width: 760px) {

      section {
        padding: 80px 0;
      }

      .nav {
        height: 68px;
      }

      .menu-button {
        display: block;
      }

      .nav-links {
        position: fixed;
        top: 68px;
        right: 0;
        width: 100%;
        height: calc(100vh - 68px);
        background: rgba(8,8,8,.98);
        flex-direction: column;
        justify-content: center;
        gap: 25px;
        transform: translateX(100%);
        transition: .3s;
      }

      .nav-links.open {
        transform: translateX(0);
      }

      .nav-links a {
        font-size: 18px;
      }

      .hero {
        min-height: 850px;
      }

      .hero-content {
        width: 100%;
      }

      .hero h1 {
        font-size: clamp(58px, 17vw, 100px);
      }

      .hero p {
        font-size: 15px;
      }

      .hero-visual {
        opacity: .18;
        width: 100%;
        right: -20%;
        top: 30%;
      }

      .problem-grid,
      .steps,
      .gallery-grid {
        grid-template-columns: 1fr;
      }

      .price-grid {
        grid-template-columns: 1fr;
      }

      .price-card.featured {
        transform: none;
      }

      .price-card.featured:hover {
        transform: translateY(-7px);
      }

      .contact-grid {
        grid-template-columns: 1fr;
        gap: 35px;
      }

      .contact-info h2 {
        font-size: 55px;
      }

      .form-row {
        grid-template-columns: 1fr;
      }

      .footer-grid {
        grid-template-columns: 1fr 1fr;
      }

      .copyright {
        flex-direction: column;
      }
    }

    @media (max-width: 450px) {

      .footer-grid {
        grid-template-columns: 1fr;
      }

      .hero-buttons .btn {
        width: 100%;
      }

      .impact {
        gap: 25px;
      }

      .impact strong {
        font-size: 35px;
      }
    }

  </style>
</head>

<body>

  <!-- =======================================================
       HEADER
  ======================================================== -->

  <header>
    <div class="container nav">

      <a href="#inicio" class="logo">
        <strong>CUSTOMIZAÊ</strong>
        <span>SUA ROUPA. SEU ESTILO. SUA IDENTIDADE.</span>
      </a>

      <button class="menu-button" id="menuButton" aria-label="Abrir menu">
        ☰
      </button>

      <nav>
        <ul class="nav-links" id="navLinks">
          <li><a href="#inicio">Início</a></li>
          <li><a href="#como-funciona">Como Funciona</a></li>
          <li><a href="#servicos">Serviços & Preços</a></li>
          <li><a href="#galeria">Galeria</a></li>
          <li><a href="#contato" class="nav-cta">Fazer Orçamento</a></li>
        </ul>
      </nav>

    </div>
  </header>


  <!-- =======================================================
       HERO
  ======================================================== -->

  <main>

    <section class="hero" id="inicio">

      <div class="container">

        <div class="hero-content reveal">

          <div class="eyebrow">
            <i></i>
            CUSTOMIZAÇÃO SUSTENTÁVEL
          </div>

          <h1>
            Transforme
            o que você
            <span>já tem.</span>
          </h1>

          <p>
            Não compre outra roupa nova. Dê uma nova vida àquela peça
            esquecida no armário com patches, pinturas, bordados e muito mais.
          </p>

          <div class="hero-buttons">

            <a href="#contato" class="btn btn-primary">
              Fazer um Orçamento →
            </a>

            <a href="#galeria" class="btn btn-outline">
              Ver Exemplos
            </a>

          </div>

        </div>

        <div class="hero-visual">

          <div class="clothing-card">

            <div class="shirt-shape"></div>

            <div class="shirt-print">
              BE YOUR<br>
              OWN STYLE
            </div>

            <div class="floating-tag">
              01 / CUSTOMIZAÇÃO
            </div>

          </div>

        </div>

      </div>

    </section>


    <!-- =====================================================
         MARQUEE
    ====================================================== -->

    <div class="marquee">
      <div class="marquee-track">
        <span>PATCHES ✦ BORDADOS ✦ PINTURAS ✦ STREETWEAR ✦ CUSTOMIZAÇÃO ✦</span>
        <span>PATCHES ✦ BORDADOS ✦ PINTURAS ✦ STREETWEAR ✦ CUSTOMIZAÇÃO ✦</span>
      </div>
    </div>


    <!-- =====================================================
         PROBLEMA / SOLUÇÃO
    ====================================================== -->

    <section class="problem">

      <div class="container">

        <div class="section-header reveal">

          <div class="section-label">
            POR QUE CUSTOMIZAR?
          </div>

          <h2 class="section-title">
            Menos consumo.<br>
            <span class="accent">Mais identidade.</span>
          </h2>

          <p class="section-description">
            Sua roupa não precisa ser descartada só porque você cansou dela.
            A Customizaê transforma peças que você já possui em algo novo,
            exclusivo e com a sua personalidade.
          </p>

        </div>

        <div class="problem-grid">

          <article class="problem-card reveal">

            <div class="problem-number">01</div>

            <div class="problem-icon">♻</div>

            <h3>Sustentabilidade</h3>

            <p>
              Dê uma nova vida para peças que poderiam ficar esquecidas
              ou acabar no lixo.
            </p>

          </article>


          <article class="problem-card reveal">

            <div class="problem-number">02</div>

            <div class="problem-icon">↘</div>

            <h3>Economia</h3>

            <p>
              Em vez de comprar uma peça nova, transforme aquela que você
              já tem e economize.
            </p>

          </article>


          <article class="problem-card reveal">

            <div class="problem-number">03</div>

            <div class="problem-icon">✦</div>

            <h3>Exclusividade</h3>

            <p>
              Sua roupa deixa de ser igual às outras. Cada customização
              é criada para ter identidade própria.
            </p>

          </article>

        </div>

      </div>

    </section>


    <!-- =====================================================
         COMO FUNCIONA
    ====================================================== -->

    <section id="como-funciona">

      <div class="container">

        <div class="section-header reveal">

          <div class="section-label">
            COMO FUNCIONA
          </div>

          <h2 class="section-title">
            Do seu armário<br>
            <span class="accent">para a rua.</span>
          </h2>

        </div>


        <div class="steps">

          <article class="step reveal">
            <div class="step-number">01</div>

            <h3>Escolha a peça</h3>

            <p>
              Camiseta, jaqueta, calça, boné, moletom ou qualquer outra
              peça que você queira transformar.
            </p>
          </article>


          <article class="step reveal">
            <div class="step-number">02</div>

            <h3>Escolha a personalização</h3>

            <p>
              Defina a arte, patches, pintura, bordado ou combine diferentes
              técnicas.
            </p>
          </article>


          <article class="step reveal">
            <div class="step-number">03</div>

            <h3>Receba seu orçamento</h3>

            <p>
              Envie as informações da peça e receba uma estimativa
              personalizada.
            </p>
          </article>


          <article class="step reveal">
            <div class="step-number">04</div>

            <h3>Produção & entrega</h3>

            <p>
              A peça é transformada e retorna para você pronta para
              ganhar as ruas novamente.
            </p>
          </article>

        </div>

      </div>

    </section>


    <!-- =====================================================
         SERVIÇOS
    ====================================================== -->

    <section class="services" id="servicos">

      <div class="container">

        <div class="section-header reveal">

          <div class="section-label">
            SERVIÇOS & PREÇOS
          </div>

          <h2 class="section-title">
            Escolha seu<br>
            <span>upgrade.</span>
          </h2>

          <p class="section-description">
            Valores médios para você ter uma ideia. O orçamento final pode
            variar de acordo com a peça e a complexidade da customização.
          </p>

        </div>


        <div class="price-grid">

          <article class="price-card reveal">

            <small>01 / DETALHE</small>

            <h3>Patch Simples</h3>

            <div class="price">R$ 10</div>

            <p>
              Aplicação de patch simples em uma peça.
            </p>

          </article>


          <article class="price-card reveal">

            <small>02 / BORDADO</small>

            <h3>Bordado</h3>

            <div class="price">R$ 25</div>

            <p>
              Bordado personalizado para adicionar identidade à peça.
            </p>

          </article>


          <article class="price-card featured reveal">

            <small>03 / ARTE</small>

            <h3>Pintura Personalizada</h3>

            <div class="price">R$ 40</div>

            <p>
              Pintura artística feita especialmente para sua peça.
            </p>

          </article>


          <article class="price-card reveal">

            <small>04 / FULL CUSTOM</small>

            <h3>Customização de Jaqueta</h3>

            <div class="price">R$ 80–120</div>

            <p>
              Projeto completo com diferentes elementos e técnicas.
            </p>

          </article>

        </div>

      </div>

    </section>


    <!-- =====================================================
         GALERIA
    ====================================================== -->

    <section class="gallery" id="galeria">

      <div class="container">

        <div class="section-header reveal">

          <div class="section-label">
            ANTES → PROCESSO → DEPOIS
          </div>

          <h2 class="section-title">
            Veja a<br>
            <span class="accent">transformação.</span>
          </h2>

          <p class="section-description">
            A ideia é mostrar cada peça como uma pequena história:
            o que era, o processo criativo e o resultado final.
          </p>

        </div>


        <div class="gallery-grid">

          <article class="gallery-card reveal">

            <div class="gallery-image before" data-label="ANTES">

              <div class="mock-shirt">
                <div class="shirt-art">BÁSICA</div>
              </div>

            </div>

            <div class="gallery-info">

              <h3>Do básico ao diferente.</h3>

              <p>
                Uma camiseta esquecida ganha uma nova proposta visual.
              </p>

            </div>

          </article>


          <article class="gallery-card reveal">

            <div class="gallery-image process" data-label="PROCESSO">

              <div class="mock-shirt">
                <div class="shirt-art">WORK<br>IN<br>PROGRESS</div>
              </div>

            </div>

            <div class="gallery-info">

              <h3>Ideia saindo do papel.</h3>

              <p>
                Patches, tinta e criatividade entrando em ação.
              </p>

            </div>

          </article>


          <article class="gallery-card reveal">

            <div class="gallery-image after" data-label="DEPOIS">

              <div class="mock-shirt">
                <div class="shirt-art">CUSTOM<br>STYLE</div>
              </div>

            </div>

            <div class="gallery-info">

              <h3>Agora ela tem identidade.</h3>

              <p>
                Uma peça antiga transformada em uma peça única.
              </p>

            </div>

          </article>

        </div>

      </div>

    </section>


    <!-- =====================================================
         SUSTENTABILIDADE
    ====================================================== -->

    <section class="sustainability">

      <div class="container">

        <div class="sustainability-content reveal">

          <div class="section-label">
            NOSSO MANIFESTO
          </div>

          <h2>
            Não compre outra.<br>
            <span>Transforme</span><br>
            a que você já tem.
          </h2>

          <p>
            A indústria da moda produz uma quantidade enorme de roupas
            que acabam sendo descartadas mesmo quando ainda podem ser
            utilizadas. A Customizaê acredita em outro caminho:
            transformar, reutilizar e criar novas histórias para peças
            que já existem.
          </p>

          <div class="impact">

            <div>
              <strong>01</strong>
              <span>Peça reutilizada</span>
            </div>

            <div>
              <strong>+</strong>
              <span>Criatividade</span>
            </div>

            <div>
              <strong>∞</strong>
              <span>Possibilidades</span>
            </div>

          </div>

        </div>

      </div>

    </section>


    <!-- =====================================================
         CONTATO
    ====================================================== -->

    <section class="contact" id="contato">

      <div class="container">

        <div class="contact-grid">

          <div class="contact-info reveal">

            <div class="section-label">
              VAMOS CRIAR?
            </div>

            <h2>
              Sua peça.<br>
              Sua ideia.<br>
              <span class="accent">Nosso trabalho.</span>
            </h2>

            <p>
              Conte para a gente qual peça você quer transformar,
              qual estilo imagina e o que gostaria de personalizar.
            </p>

            <a
              class="social-link"
              href="https://instagram.com/customizae"
              target="_blank"
              rel="noopener"
            >
              @customizae ↗
            </a>

          </div>


          <form class="form reveal" id="budgetForm">

            <div class="form-row">

              <div class="field">
                <label for="name">Seu nome</label>
                <input
                  id="name"
                  type="text"
                  placeholder="Como podemos te chamar?"
                  required
                >
              </div>

              <div class="field">
                <label for="contact">WhatsApp / contato</label>
                <input
                  id="contact"
                  type="text"
                  placeholder="(00) 00000-0000"
                  required
                >
              </div>

            </div>


            <div class="field">

              <label for="piece">Qual peça?</label>

              <select id="piece" required>

                <option value="">Selecione uma opção</option>
                <option>Camiseta</option>
                <option>Jaqueta</option>
                <option>Calça</option>
                <option>Boné</option>
                <option>Moletom</option>
                <option>Outra peça</option>

              </select>

            </div>


            <div class="field">

              <label for="service">Tipo de customização</label>

              <select id="service" required>

                <option value="">Selecione uma opção</option>
                <option>Patch</option>
                <option>Bordado</option>
                <option>Pintura</option>
                <option>Customização completa</option>
                <option>Ainda não sei</option>

              </select>

            </div>


            <div class="field">

              <label for="message">Conte sua ideia</label>

              <textarea
                id="message"
                placeholder="Ex: Tenho uma jaqueta preta e gostaria de colocar patches e uma arte nas costas..."
                required
              ></textarea>

            </div>


            <button type="submit" class="btn btn-primary">
              Solicitar Orçamento →
            </button>

          </form>

        </div>

      </div>

    </section>

  </main>


  <!-- =======================================================
       FOOTER
  ======================================================== -->

  <footer>

    <div class="container">

      <div class="footer-grid">

        <div>

          <a href="#inicio" class="logo">
            <strong>CUSTOMIZAÊ</strong>
            <span>SUA ROUPA. SEU ESTILO.</span>
          </a>

          <p>
            Transformando roupas que já existem em peças únicas,
            criativas e cheias de identidade.
          </p>

        </div>


        <div class="footer-column">

          <h4>Navegação</h4>

          <a href="#inicio">Início</a>
          <a href="#como-funciona">Como Funciona</a>
          <a href="#servicos">Serviços</a>
          <a href="#galeria">Galeria</a>

        </div>


        <div class="footer-column">

          <h4>Serviços</h4>

          <a href="#servicos">Patches</a>
          <a href="#servicos">Bordados</a>
          <a href="#servicos">Pinturas</a>
          <a href="#servicos">Customização</a>

        </div>


        <div class="footer-column">

          <h4>Social</h4>

          <a
            href="https://instagram.com/customizae"
            target="_blank"
            rel="noopener"
          >
            Instagram
          </a>

          <a href="#contato">Orçamento</a>
          <a href="mailto:contato@customizae.com">
            E-mail
          </a>

        </div>

      </div>


      <div class="copyright">

        <span>
          © <span id="year"></span> Customizaê. Todos os direitos reservados.
        </span>

        <span>
          SUA ROUPA. SEU ESTILO. SUA IDENTIDADE.
        </span>

      </div>

    </div>

  </footer>


  <!-- TOAST -->

  <div class="toast" id="toast">
    Orçamento preparado! 🚀
  </div>


  <!-- =======================================================
       JAVASCRIPT
  ======================================================== -->

  <script>

    /* =======================================================
       MENU MOBILE
    ======================================================== */

    const menuButton = document.getElementById("menuButton");
    const navLinks = document.getElementById("navLinks");

    menuButton.addEventListener("click", () => {

      navLinks.classList.toggle("open");

      if (navLinks.classList.contains("open")) {
        menuButton.textContent = "×";
      } else {
        menuButton.textContent = "☰";
      }

    });


    /* Fecha o menu ao clicar em um link */

    document.querySelectorAll(".nav-links a").forEach(link => {

      link.addEventListener("click", () => {

        navLinks.classList.remove("open");
        menuButton.textContent = "☰";

      });

    });


    /* =======================================================
       ANIMAÇÃO AO ROLAR
    ======================================================== */

    const revealElements = document.querySelectorAll(".reveal");

    const revealObserver = new IntersectionObserver(

      entries => {

        entries.forEach(entry => {

          if (entry.isIntersecting) {

            entry.target.classList.add("active");

            revealObserver.unobserve(entry.target);

          }

        });

      },

      {
        threshold: 0.12
      }

    );


    revealElements.forEach(element => {

      revealObserver.observe(element);

    });


    /* =======================================================
       FORMULÁRIO
    ======================================================== */

    const form = document.getElementById("budgetForm");
    const toast = document.getElementById("toast");

    form.addEventListener("submit", event => {

      event.preventDefault();

      const name = document.getElementById("name").value;
      const contact = document.getElementById("contact").value;
      const piece = document.getElementById("piece").value;
      const service = document.getElementById("service").value;
      const message = document.getElementById("message").value;

      /*
        Aqui você pode conectar posteriormente com:
        - WhatsApp
        - Formspree
        - EmailJS
        - Supabase
        - Firebase
        - Seu próprio backend
      */

      const whatsappNumber = "5500000000000";

      const text =
        `Olá, Customizaê!%0A%0A` +
        `Quero fazer um orçamento.%0A%0A` +
        `Nome: ${name}%0A` +
        `Contato: ${contact}%0A` +
        `Peça: ${piece}%0A` +
        `Customização: ${service}%0A` +
        `Ideia: ${message}`;

      /*
        Para ativar o envio automático para WhatsApp,
        substitua o número acima pelo número comercial.
      */

      if (whatsappNumber !== "5500000000000") {

        window.open(
          `https://wa.me/${whatsappNumber}?text=${text}`,
          "_blank"
        );

      } else {

        toast.classList.add("show");

        setTimeout(() => {

          toast.classList.remove("show");

        }, 3500);

      }

    });


    /* =======================================================
       ANO AUTOMÁTICO
    ======================================================== */

    document.getElementById("year").textContent =
      new Date().getFullYear();


    /* =======================================================
       HEADER AO ROLAR
    ======================================================== */

    let lastScroll = 0;

    window.addEventListener("scroll", () => {

      const currentScroll = window.scrollY;

      const header = document.querySelector("header");

      if (currentScroll > 100) {

        header.style.background = "rgba(5,5,5,.96)";

      } else {

        header.style.background = "rgba(8,8,8,.82)";

      }

      lastScroll = currentScroll;

    });

  </script>

</body>
</html>