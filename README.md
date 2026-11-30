# muhammedali

<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Saha Günlüğü & Bitki Koruma Gözlemleri | Ziraat Teknikeri Portfolyosu</title>
  <meta name="description" content="Saha gözlemleri, sera ve arazi zararlı/hastalık teşhis notları ve mesleki yetkinlik belgeleri." />

  <style>
    /* ==========================================================================
       1. RENK PALETİ VE TEMEL DEĞİŞKENLER (TARIM & SAHA TEMASI)
       ========================================================================== */
    :root {
      --bg-page: #f6f7f2;          /* Açık doğal zemin */
      --bg-card: #ffffff;          /* Kart yüzeyi */
      --bg-subtle: #eef1e6;        /* İkincil vurgu yüzeyi */
      --primary-dark: #1f3a29;     /* Derin yaprak yeşili */
      --primary-main: #2f593f;     /* Ana saha yeşili */
      --primary-light: #e3ece5;    /* Yumuşak yeşil rozet zemini */
      --earth-accent: #8c6239;     /* Toprak / ahşap tonu */
      --earth-light: #f4ede6;      /* Açık toprak zemini */
      --olive-muted: #5a6650;      /* Zeytin gri-yeşil */
      --text-main: #1e241f;        /* Yüksek kontrastlı koyu metin */
      --text-muted: #556057;       /* İkincil açıklama metni */
      --border-color: #d7dfd3;     /* İnce çerçeve rengi */

      /* Kategori Renkleri */
      --cat-pest-bg: #fdf0ec;
      --cat-pest-text: #9e331b;
      --cat-disease-bg: #f3effa;
      --cat-disease-text: #563487;
      --cat-physio-bg: #fef7e6;
      --cat-physio-text: #8a5a00;

      --radius-sm: 6px;
      --radius-md: 12px;
      --radius-lg: 16px;
      --shadow-sm: 0 2px 8px rgba(31, 58, 41, 0.06);
      --shadow-md: 0 8px 24px rgba(31, 58, 41, 0.10);
      --transition: 0.2s ease;
    }

    /* ==========================================================================
       2. GENEL SIFIRLAMA VE TİPOGRAFİ
       ========================================================================== */
    *, *::before, *::after {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
      font-size: 16px;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
      background-color: var(--bg-page);
      color: var(--text-main);
      line-height: 1.65;
      -webkit-font-smoothing: antialiased;
    }

    img {
      max-width: 100%;
      display: block;
    }

    a {
      color: var(--primary-main);
      text-decoration: none;
    }

    .container {
      width: 100%;
      max-width: 1120px;
      margin: 0 auto;
      padding: 0 1.25rem;
    }

    /* ==========================================================================
       3. ÜST GEZİNTİ ÇUBUĞU (NAVBAR)
       ========================================================================== */
    .topbar {
      background-color: var(--primary-dark);
      color: #ffffff;
      position: sticky;
      top: 0;
      z-index: 50;
      border-bottom: 1px solid rgba(255, 255, 255, 0.12);
    }

    .topbar-inner {
      display: flex;
      align-items: center;
      justify-content: space-between;
      min-height: 60px;
      gap: 1rem;
      flex-wrap: wrap;
      padding: 0.5rem 0;
    }

    .brand {
      font-weight: 700;
      font-size: 1.05rem;
      letter-spacing: 0.2px;
      color: #ffffff;
      display: flex;
      align-items: center;
      gap: 0.5rem;
    }

    .brand-dot {
      width: 10px;
      height: 10px;
      border-radius: 50%;
      background-color: #96c78c;
      display: inline-block;
    }

    .nav-links {
      display: flex;
      gap: 1.25rem;
      list-style: none;
      font-size: 0.92rem;
    }

    .nav-links a {
      color: #e4ede6;
      font-weight: 500;
      transition: color var(--transition);
    }

    .nav-links a:hover {
      color: #ffffff;
      text-decoration: underline;
      text-underline-offset: 4px;
    }

    /* ==========================================================================
       4. ÜST BİLGİ / PROFİL VE MESLEKİ KİMLİK (HERO)
       ========================================================================== */
    .hero {
      background: linear-gradient(180deg, #e8efe5 0%, var(--bg-page) 100%);
      border-bottom: 1px solid var(--border-color);
      padding: 2.75rem 0 2.5rem;
    }

    .hero-grid {
      display: grid;
      grid-template-columns: 1.55fr 1fr;
      gap: 2rem;
      align-items: center;
    }

    .role-kicker {
      display: inline-block;
      background-color: var(--primary-light);
      color: var(--primary-dark);
      font-weight: 600;
      font-size: 0.82rem;
      padding: 0.3rem 0.75rem;
      border-radius: 999px;
      border: 1px solid #c3d6c7;
      margin-bottom: 0.85rem;
    }

    .hero h1 {
      font-size: clamp(1.75rem, 3vw, 2.35rem);
      line-height: 1.2;
      color: var(--primary-dark);
      margin-bottom: 0.5rem;
    }

    .hero-meta {
      display: flex;
      flex-wrap: wrap;
      gap: 0.75rem 1.25rem;
      font-size: 0.92rem;
      color: var(--olive-muted);
      font-weight: 500;
      margin-bottom: 1rem;
    }

    .hero-bio {
      color: var(--text-main);
      font-size: 1rem;
      max-width: 64ch;
      margin-bottom: 1.35rem;
    }

    /* Öne Çıkan Yetkinlik Rozetleri */
    .badge-list {
      display: flex;
      flex-wrap: wrap;
      gap: 0.5rem;
      margin-bottom: 1.5rem;
    }

    .skill-badge {
      background-color: var(--bg-card);
      border: 1px solid var(--border-color);
      color: var(--primary-dark);
      font-size: 0.82rem;
      font-weight: 600;
      padding: 0.35rem 0.75rem;
      border-radius: var(--radius-sm);
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 0.75rem;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 0.45rem;
      padding: 0.65rem 1.2rem;
      border-radius: var(--radius-sm);
      font-weight: 600;
      font-size: 0.92rem;
      cursor: pointer;
      border: 1px solid transparent;
      transition: all var(--transition);
    }

    .btn-primary {
      background-color: var(--primary-main);
      color: #ffffff;
    }

    .btn-primary:hover {
      background-color: var(--primary-dark);
    }

    .btn-outline {
      background-color: var(--bg-card);
      color: var(--primary-dark);
      border-color: var(--border-color);
    }

    .btn-outline:hover {
      border-color: var(--primary-main);
      background-color: var(--primary-light);
    }

    /* Profil / Saha Görseli Yer Tutucu Çerçevesi */
    .hero-media-card {
      background-color: var(--bg-card);
      border: 1px solid var(--border-color);
      border-radius: var(--radius-lg);
      padding: 0.9rem;
      box-shadow: var(--shadow-sm);
    }

    .photo-placeholder {
      width: 100%;
      aspect-ratio: 4 / 3;
      background-color: var(--bg-subtle);
      border: 1.5px dashed #aebca8;
      border-radius: var(--radius-md);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 1.25rem;
      color: var(--olive-muted);
      overflow: hidden;
      position: relative;
    }

    .photo-placeholder img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      border-radius: calc(var(--radius-md) - 2px);
    }

    .placeholder-title {
      font-weight: 600;
      font-size: 0.9rem;
      color: var(--primary-dark);
      margin-bottom: 0.25rem;
    }

    .placeholder-hint {
      font-size: 0.8rem;
      line-height: 1.4;
    }

    .hero-caption {
      margin-top: 0.65rem;
      font-size: 0.82rem;
      color: var(--text-muted);
      display: flex;
      justify-content: space-between;
      gap: 0.5rem;
    }

    /* ==========================================================================
       5. BÖLÜM BAŞLIKLARI VE ORTAK YAPI
       ========================================================================== */
    section {
      padding: 3rem 0;
    }

    .section-header {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: flex-end;
      gap: 1rem;
      margin-bottom: 1.75rem;
      border-bottom: 1px solid var(--border-color);
      padding-bottom: 1rem;
    }

    .section-header h2 {
      font-size: 1.55rem;
      color: var(--primary-dark);
      line-height: 1.25;
    }

    .section-header p {
      color: var(--text-muted);
      font-size: 0.95rem;
      margin-top: 0.25rem;
    }

    /* ==========================================================================
       6. FİLTRE VE ARAMA ÇUBUĞU (SAHA TEŞHİS YAZILARI)
       ========================================================================== */
    .filter-toolbar {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 1rem;
      margin-bottom: 1.5rem;
    }

    .filter-buttons {
      display: flex;
      flex-wrap: wrap;
      gap: 0.5rem;
    }

    .filter-btn {
      background-color: var(--bg-card);
      border: 1px solid var(--border-color);
      color: var(--text-main);
      padding: 0.45rem 0.95rem;
      border-radius: 999px;
      font-size: 0.88rem;
      font-weight: 600;
      cursor: pointer;
      transition: all var(--transition);
    }

    .filter-btn:hover {
      border-color: var(--primary-main);
    }

    .filter-btn.active {
      background-color: var(--primary-dark);
      color: #ffffff;
      border-color: var(--primary-dark);
    }

    .search-box {
      flex: 1 1 240px;
      max-width: 320px;
    }

    .search-box input {
      width: 100%;
      padding: 0.5rem 0.85rem;
      border: 1px solid var(--border-color);
      border-radius: var(--radius-sm);
      background-color: var(--bg-card);
      font-size: 0.9rem;
      color: var(--text-main);
    }

    .search-box input:focus {
      outline: 2px solid var(--primary-main);
      border-color: transparent;
    }

    /* ==========================================================================
       7. SAHA TEŞHİS KARTLARI (GRID)
       ========================================================================== */
    .records-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(330px, 1fr));
      gap: 1.5rem;
    }

    .record-card {
      background-color: var(--bg-card);
      border: 1px solid var(--border-color);
      border-radius: var(--radius-md);
      box-shadow: var(--shadow-sm);
      display: flex;
      flex-direction: column;
      overflow: hidden;
      transition: transform var(--transition), box-shadow var(--transition);
    }

    .record-card:hover {
      transform: translateY(-2px);
      box-shadow: var(--shadow-md);
    }

    .record-card.hidden {
      display: none;
    }

    .card-media {
      padding: 0.85rem 0.85rem 0;
    }

    .card-media .photo-placeholder {
      aspect-ratio: 16 / 10;
    }

    .card-body {
      padding: 1.15rem 1.25rem 1.25rem;
      display: flex;
      flex-direction: column;
      flex: 1;
    }

    .card-top-meta {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 0.5rem;
      margin-bottom: 0.65rem;
      flex-wrap: wrap;
    }

    .cat-tag {
      font-size: 0.76rem;
      font-weight: 700;
      padding: 0.22rem 0.6rem;
      border-radius: 4px;
      text-transform: uppercase;
      letter-spacing: 0.3px;
    }

    .cat-zararli {
      background-color: var(--cat-pest-bg);
      color: var(--cat-pest-text);
    }

    .cat-hastalik {
      background-color: var(--cat-disease-bg);
      color: var(--cat-disease-text);
    }

    .cat-fizyolojik {
      background-color: var(--cat-physio-bg);
      color: var(--cat-physio-text);
    }

    .record-date {
      font-size: 0.82rem;
      color: var(--text-muted);
    }

    .record-title {
      font-size: 1.15rem;
      line-height: 1.35;
      color: var(--primary-dark);
      margin-bottom: 0.4rem;
    }

    .record-location {
      font-size: 0.85rem;
      color: var(--earth-accent);
      font-weight: 600;
      margin-bottom: 0.9rem;
    }

    /* Yapılandırılmış Teşhis Alanları */
    .diag-fields {
      display: flex;
      flex-direction: column;
      gap: 0.6rem;
      background-color: var(--bg-page);
      border: 1px solid #e4eae0;
      border-radius: var(--radius-sm);
      padding: 0.85rem;
      margin-bottom: 0.95rem;
      font-size: 0.88rem;
    }

    .diag-row strong {
      color: var(--primary-dark);
      display: block;
      font-size: 0.8rem;
      text-transform: uppercase;
      letter-spacing: 0.25px;
      margin-bottom: 0.1rem;
    }

    .record-summary {
      font-size: 0.92rem;
      color: var(--text-main);
      margin-bottom: 1.1rem;
      flex: 1;
    }

    .card-footer {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding-top: 0.85rem;
      border-top: 1px solid #edf1ea;
    }

    .read-more-btn {
      background: none;
      border: none;
      color: var(--primary-main);
      font-weight: 700;
      font-size: 0.9rem;
      cursor: pointer;
      padding: 0.25rem 0;
      display: inline-flex;
      align-items: center;
      gap: 0.35rem;
    }

    .read-more-btn:hover {
      color: var(--primary-dark);
      text-decoration: underline;
    }

    .no-results {
      display: none;
      text-align: center;
      padding: 2.5rem 1rem;
      background-color: var(--bg-card);
      border: 1px dashed var(--border-color);
      border-radius: var(--radius-md);
      color: var(--text-muted);
    }

    /* ==========================================================================
       8. DETAY OKUMA MODALI (AÇILIR PENCERE)
       ========================================================================== */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background-color: rgba(20, 34, 25, 0.65);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 1rem;
      z-index: 100;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal-dialog {
      background-color: var(--bg-card);
      border-radius: var(--radius-lg);
      max-width: 720px;
      width: 100%;
      max-height: 88vh;
      overflow-y: auto;
      box-shadow: 0 20px 45px rgba(0, 0, 0, 0.25);
      border: 1px solid var(--border-color);
    }

    .modal-header {
      position: sticky;
      top: 0;
      background-color: var(--bg-card);
      padding: 1.1rem 1.5rem;
      border-bottom: 1px solid var(--border-color);
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 1rem;
    }

    .modal-close {
      background-color: var(--bg-subtle);
      border: 1px solid var(--border-color);
      color: var(--text-main);
      width: 34px;
      height: 34px;
      border-radius: 50%;
      font-size: 1.2rem;
      cursor: pointer;
      display: grid;
      place-items: center;
    }

    .modal-close:hover {
      background-color: var(--primary-dark);
      color: #ffffff;
    }

    .modal-body {
      padding: 1.5rem;
    }

    .modal-body h3 {
      font-size: 1.45rem;
      color: var(--primary-dark);
      margin: 0.5rem 0 0.35rem;
    }

    .modal-full-text p {
      margin-bottom: 1rem;
      font-size: 0.98rem;
      line-height: 1.75;
    }

    /* ==========================================================================
       9. SERTİFİKALAR VE EĞİTİMLER BÖLÜMÜ
       ========================================================================== */
    .cert-section {
      background-color: #eef2e9;
      border-top: 1px solid var(--border-color);
      border-bottom: 1px solid var(--border-color);
    }

    .cert-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(310px, 1fr));
      gap: 1.25rem;
    }

    .cert-card {
      background-color: var(--bg-card);
      border: 1px solid var(--border-color);
      border-left: 4px solid var(--primary-main);
      border-radius: var(--radius-md);
      padding: 1.25rem;
      display: flex;
      flex-direction: column;
      gap: 0.75rem;
      box-shadow: var(--shadow-sm);
    }

    .cert-header {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 0.75rem;
    }

    .cert-title {
      font-size: 1.05rem;
      font-weight: 700;
      color: var(--primary-dark);
      line-height: 1.35;
    }

    .cert-status {
      font-size: 0.75rem;
      font-weight: 700;
      background-color: var(--primary-light);
      color: var(--primary-dark);
      padding: 0.2rem 0.55rem;
      border-radius: 4px;
      white-space: nowrap;
    }

    .cert-issuer {
      font-size: 0.88rem;
      font-weight: 600;
      color: var(--earth-accent);
    }

    .cert-desc {
      font-size: 0.9rem;
      color: var(--text-muted);
      flex: 1;
    }

    .cert-preview-box {
      background-color: var(--bg-page);
      border: 1px dashed #b9c5b4;
      border-radius: var(--radius-sm);
      padding: 0.65rem 0.85rem;
      font-size: 0.8rem;
      color: var(--olive-muted);
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 0.5rem;
    }

    .cert-preview-box a {
      font-weight: 600;
      text-decoration: underline;
    }

    /* ==========================================================================
       10. SAHA NOTU PAYLAŞIMI VE İLETİŞİM FORMU
       ========================================================================== */
    .contact-grid {
      display: grid;
      grid-template-columns: 1fr 1.25fr;
      gap: 2rem;
      align-items: start;
    }

    .contact-info-box {
      background-color: var(--primary-dark);
      color: #f1f6f2;
      border-radius: var(--radius-md);
      padding: 1.75rem;
    }

    .contact-info-box h3 {
      font-size: 1.25rem;
      margin-bottom: 0.75rem;
      color: #ffffff;
    }

    .contact-info-box p {
      font-size: 0.93rem;
      color: #d6e4d9;
      margin-bottom: 1.25rem;
    }

    .info-list {
      list-style: none;
      display: flex;
      flex-direction: column;
      gap: 0.75rem;
      font-size: 0.9rem;
    }

    .info-list li strong {
      color: #a3d19a;
      display: block;
      font-size: 0.78rem;
      text-transform: uppercase;
      letter-spacing: 0.3px;
    }

    .contact-form {
      background-color: var(--bg-card);
      border: 1px solid var(--border-color);
      border-radius: var(--radius-md);
      padding: 1.75rem;
      box-shadow: var(--shadow-sm);
    }

    .form-row {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 1rem;
    }

    .form-group {
      margin-bottom: 1rem;
    }

    .form-group label {
      display: block;
      font-size: 0.86rem;
      font-weight: 600;
      color: var(--primary-dark);
      margin-bottom: 0.35rem;
    }

    .form-group input,
    .form-group select,
    .form-group textarea {
      width: 100%;
      padding: 0.6rem 0.8rem;
      border: 1px solid var(--border-color);
      border-radius: var(--radius-sm);
      font-family: inherit;
      font-size: 0.92rem;
      background-color: var(--bg-page);
      color: var(--text-main);
    }

    .form-group input:focus,
    .form-group select:focus,
    .form-group textarea:focus {
      outline: 2px solid var(--primary-main);
      background-color: #ffffff;
      border-color: transparent;
    }

    .form-feedback {
      margin-top: 0.85rem;
      font-size: 0.88rem;
      font-weight: 600;
      color: var(--primary-main);
      display: none;
    }

    /* ==========================================================================
       11. ALT BİLGİ (FOOTER)
       ========================================================================== */
    footer {
      background-color: var(--primary-dark);
      color: #c5d4c8;
      padding: 1.75rem 0;
      font-size: 0.86rem;
      text-align: center;
    }

    /* ==========================================================================
       12. RESPONSIVE DÜZENLEMELER
       ========================================================================== */
    @media (max-width: 860px) {
      .hero-grid,
      .contact-grid {
        grid-template-columns: 1fr;
      }
    }

    @media (max-width: 560px) {
      .form-row {
        grid-template-columns: 1fr;
      }

      .records-grid,
      .cert-grid {
        grid-template-columns: 1fr;
      }
    }

    /* ==========================================================================
       13. YAZDIRMA STİLİ (@media print)
       ========================================================================== */
    @media print {
      body {
        background: #ffffff;
        color: #000000;
        font-size: 11pt;
      }

      .topbar,
      .filter-toolbar,
      .hero-actions,
      .read-more-btn,
      #iletisim,
      .modal-backdrop {
        display: none !important;
      }

      .hero,
      .cert-section {
        background: #ffffff !important;
        border: none;
        padding: 0.5rem 0;
      }

      .record-card,
      .cert-card {
        break-inside: avoid;
        box-shadow: none;
        border: 1px solid #999999;
        margin-bottom: 1rem;
      }

      .records-grid,
      .cert-grid {
        display: block;
      }

      /* Yazdırma sırasında gizli detay metinlerini görünür yap */
      .full-article-content {
        display: block !important;
        margin-top: 0.75rem;
        padding-top: 0.75rem;
        border-top: 1px solid #cccccc;
        font-size: 10pt;
      }
    }
  </style>
</head>
<body>

  <!-- ========================================================================
       ÜST GEZİNTİ MENÜSÜ
       ======================================================================== -->
  <header class="topbar">
    <div class="container topbar-inner">
      <a href="#ust" class="brand">
        <span class="brand-dot" aria-hidden="true"></span>
        <span>Saha Gözlem &amp; Teşhis Günlüğü</span>
      </a>
      <nav aria-label="Ana menü">
        <ul class="nav-links">
          <li><a href="#teshisler">Saha Teşhisleri</a></li>
          <li><a href="#sertifikalar">Sertifikalar</a></li>
          <li><a href="#iletisim">Saha Notu / İletişim</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <main id="ust">
    <!-- ======================================================================
         1. BÖLÜM: ÜST BİLGİ (PROFİL VE MESLEKİ KİMLİK)
         ====================================================================== -->
    <section class="hero" aria-labelledby="profile-heading">
      <div class="container hero-grid">
        <div>
          <!-- Unvan / Uzmanlık Etiketi -->
          <span class="role-kicker">Ziraat Teknikeri • Bitki Koruma &amp; Saha Gözlemi</span>

          <!-- Ad Soyad -->
          <h1 id="profile-heading">Adınız Soyadınız</h1>

          <!-- Faaliyet Bölgesi ve Odak -->
          <div class="hero-meta">
            <span>📍 Faaliyet Bölgesi: Kumluca / Antalya ve Çevresi</span>
            <span>🌱 Uzmanlık: Örtüaltı Sebze Yetiştiriciliği &amp; Zararlı/Hastalık Teşhisi</span>
          </div>

          <!-- Kısa Mesleki Tanıtım -->
          <p class="hero-bio">
            Sera ve açık alan üretim parsellerinde zararlı popülasyon takibi, fungal/bakteriyel hastalıkların
            erken dönem belirti okuması, faydalı böceklerle uyumlu entegre mücadele (IPM) ve bitki besleme
            dengesizlikleri üzerine saha gözlemlerimi ve teknik teşhis notlarımı bu sayfada derliyorum.
          </p>

          <!-- Öne Çıkan Sertifika ve Yetkinlik Rozetleri -->
          <div class="badge-list" aria-label="Öne çıkan yetkinlikler">
            <span class="skill-badge">Bitki Koruma Ön Lisans</span>
            <span class="skill-badge">Sera Zararlı &amp; Hastalık Teşhisi</span>
            <span class="skill-badge">Biyolojik Mücadele &amp; IPM</span>
            <span class="skill-badge">Foliar &amp; Damla Gübreleme Takibi</span>
          </div>

          <!-- Hızlı Geçiş Butonları -->
          <div class="hero-actions">
            <a href="#teshisler" class="btn btn-primary">Saha Teşhis Yazılarını İncele</a>
            <a href="#sertifikalar" class="btn btn-outline">Sertifikalar &amp; Eğitimler ↓</a>
          </div>
        </div>

        <!-- Profil veya Saha Notu Görseli Yer Tutucusu -->
        <aside class="hero-media-card" aria-label="Profil veya saha fotoğrafı alanı">
          <div class="photo-placeholder">
            <!-- Görsel eklemek için aşağıdaki yorumu açıp src yolunu girin, placeholder metnini silin:
            <img src="gorseller/profil-saha.jpg" alt="Sera saha kontrolü sırasında çekilmiş fotoğraf" />
            -->
            <span class="placeholder-title">[Profil veya Saha Kontrol Görseli]</span>
            <span class="placeholder-hint">
              Önerilen boyut: 800×600 px (4:3)<br />
              Sera içi inceleme, lup gözlemi veya portre fotoğrafınızı buraya ekleyebilirsiniz.
            </span>
          </div>
          <div class="hero-caption">
            <span>Saha Kayıt Arşivi</span>
            <span>Güncelleme: 2026</span>
          </div>
        </aside>
      </div>
    </section>

    <!-- ======================================================================
         2. BÖLÜM: AÇIKLAMALI SAHA TEŞHİS VE ZARARLI / HASTALIK YAZILARI
         ====================================================================== -->
    <section id="teshisler" aria-labelledby="diagnoses-heading">
      <div class="container">
        <div class="section-header">
          <div>
            <h2 id="diagnoses-heading">Saha Teşhisleri ve Gözlem Yazıları</h2>
            <p>Arazi ve sera kontrollerinde kaydedilen belirtiler, etmen ayrımı ve saha değerlendirmeleri.</p>
          </div>
        </div>

        <!-- Kategori Filtreleri ve Arama -->
        <div class="filter-toolbar">
          <div class="filter-buttons" role="group" aria-label="Teşhis kategorisi filtreleri">
            <button type="button" class="filter-btn active" data-filter="all">Tümü</button>
            <button type="button" class="filter-btn" data-filter="zararli">Zararlı</button>
            <button type="button" class="filter-btn" data-filter="hastalik">Hastalık</button>
            <button type="button" class="filter-btn" data-filter="fizyolojik">Eksiklik / Fizyolojik</button>
          </div>

          <div class="search-box">
            <label for="record-search" class="sr-only" style="position:absolute;left:-9999px;">Kayıtlarda ara</label>
            <input type="search" id="record-search" placeholder="Ürün, belirti veya etmen ara (örn. trips, biber)..." />
          </div>
        </div>

        <!-- Saha Kayıtları Listesi -->
        <div class="records-grid" id="records-container">

          <!-- ================================================================
               ÖRNEK KAYIT 1 (ZARARLI) - Çoğaltmak için <article> bloğunu kopyalayın
               data-category değerleri: "zararli", "hastalik", "fizyolojik"
               ================================================================ -->
          <article class="record-card" data-category="zararli">
            <div class="card-media">
              <div class="photo-placeholder">
                <!-- <img src="gorseller/trips-biber.jpg" alt="Biber yaprağında trips gümüşlenme belirtisi" /> -->
                <span class="placeholder-title">[Saha Fotoğrafı: Biber Yaprak Altı &amp; Çiçek İçi]</span>
                <span class="placeholder-hint">Yaprak alt yüzeyindeki gümüşi emgi lekeleri ve siyah dışkı noktaları</span>
              </div>
            </div>

            <div class="card-body">
              <div class="card-top-meta">
                <span class="cat-tag cat-zararli">Zararlı</span>
                <span class="record-date">14 Kasım 2026</span>
              </div>

              <h3 class="record-title">Sera Biberinde Çiçek Tripsi Popülasyon Artışı ve Erken Emgi Belirtileri</h3>
              <div class="record-location">📍 Kumluca / Örtüaltı Sivri &amp; Kapya Biber • Çiçeklenme – Meyve Tutum Dönemi</div>

              <div class="diag-fields">
                <div class="diag-row">
                  <strong>Görülen Belirti (Organ &amp; Bulgu)</strong>
                  <span>Genç yaprak alt yüzeylerinde gümüşi-sedefimsi lekelenmeler, yaprak kenarlarında hafif yukarı kıvrılma ve çiçek taç yapraklarında kahverengileşme.</span>
                </div>
                <div class="diag-row">
                  <strong>Muhtemel Teşhis / Etmen &amp; Ayırt Edici Nokta</strong>
                  <span><em>Frankliniella occidentalis</em> (Batı Çiçek Tripsi). Kırmızı örümcek emgisinden farklı olarak yaprak altında ağ görülmez; gümüşi doku üzerinde toplu iğne ucu büyüklüğünde siyah dışkı benekleri ayırt edicidir.</span>
                </div>
              </div>

              <p class="record-summary">
                Sera yan havalandırma tülündeki yırtılmalar ve gündüz sıcaklığının 26°C üzerine çıkmasıyla çiçek içi ergin sayısında artış gözlendi. Faydalı avcı akar salımı öncesi yoğunluk haritası çıkarıldı.
              </p>

              <!-- Modal içinde ve yazdırmada açılacak detaylı saha yorumu -->
              <div class="full-article-content" hidden>
                <p>
                  <strong>Saha Gözlem Detayı:</strong> Parsel genelinde 20 bitkide yapılan çiçek silkeleme kontrolünde çiçek başına ortalama 4–6 ergin ve larva tespit edildi. Yoğunluğun özellikle güney cephedeki giriş kapısına yakın ilk 4 sırada kümelendiği görüldü.
                </p>
                <p>
                  <strong>Ayırt Edici Saha Notu:</strong> Meyve sapı çanağı altında başlayan erken dönem gümüşlenme ve mantarımsı doku oluşumu (bronzlaşma), ilerleyen haftalarda pazar değerini düşüren şekil bozukluklarına yol açmaktadır. Virüs vektörlüğü (TSWV) riski nedeniyle yabancı ot temizliği ve mavi yapışkan tuzak kontrolleri sıklaştırılmalıdır.
                </p>
                <p>
                  <strong>Değerlendirme:</strong> <em>Orius laevigatus</em> ve <em>Amblyseius swirskii</em> popülasyonunu baskılamayacak seçici etki mekanizmalı (IRAC rotasyonuna uygun) müdahale planlandı.
                </p>
              </div>

              <div class="card-footer">
                <span style="font-size:0.8rem; color:var(--text-muted);">Kayıt No: #SH-01</span>
                <button type="button" class="read-more-btn" onclick="openRecordModal(this)">
                  Detaylı Saha Yorumunu Oku →
                </button>
              </div>
            </div>
          </article>

          <!-- ================================================================
               ÖRNEK KAYIT 2 (HASTALIK)
               ================================================================ -->
          <article class="record-card" data-category="hastalik">
            <div class="card-media">
              <div class="photo-placeholder">
                <!-- <img src="gorseller/kursuni-kuf.jpg" alt="Gövde budama yarasında kurşuni küf miselyumu" /> -->
                <span class="placeholder-title">[Saha Fotoğrafı: Gövde Budama Yarası &amp; Meyve Çanağı]</span>
                <span class="placeholder-hint">Yüksek nem sonrası budama noktasında gri-kahverengi spor tabakası</span>
              </div>
            </div>

            <div class="card-body">
              <div class="card-top-meta">
                <span class="cat-tag cat-hastalik">Hastalık</span>
                <span class="record-date">22 Kasım 2026</span>
              </div>

              <h3 class="record-title">Gece Nem Yükselmesine Bağlı Gövde Kaynaklı Kurşuni Küf Başlangıcı</h3>
              <div class="record-location">📍 Mavikent / Yüksek Tünel Domates • Hasat Dönemi</div>

              <div class="diag-fields">
                <div class="diag-row">
                  <strong>Görülen Belirti (Organ &amp; Bulgu)</strong>
                  <span>Alt yaprak budama yaralarında ıslak görünümlü kahverengi çöküntü, gövdeyi çevrelemeye başlayan lezyonlar ve üzerinde gri tozlu spor örtüsü.</span>
                </div>
                <div class="diag-row">
                  <strong>Muhtemel Teşhis / Etmen &amp; Ayırt Edici Nokta</strong>
                  <span><em>Botrytis cinerea</em> (Kurşuni Küf). Gövde zamklanması veya bakteriyel kanserden farklı olarak lezyon yüzeyine dokunulduğunda duman şeklinde gri konidi sporları dağılır.</span>
                </div>
              </div>

              <p class="record-summary">
                Sabah erken saatlerde sera içi bağıl nemin %90 üzerinde kalması ve çiğ damlalarının yaprak/gövde üzerinde kurumaması enfeksiyonu tetiklemiş. Budama zamanlaması ve havalandırma rejimi gözden geçirildi.
              </p>

              <div class="full-article-content" hidden>
                <p>
                  <strong>Saha Gözlem Detayı:</strong> Bulutlu ve yağışlı geçen 3 günün ardından yapılan yaprak alma işlemi sonrası, yara dokuları kurumadan gece neminin yükselmesiyle gövde boğumlarında enfeksiyon odakları oluştuğu saptandı.
                </p>
                <p>
                  <strong>Ayırt Edici Saha Notu:</strong> Meyve uçlarında görülen "hayalet leke" (ghost spot) halkaları da aynı serada etmenin aktif sporulasyon yaptığının erken göstergesidir. Gövdeyi tamamen saran lezyonlar üst aksamda ani solgunluğa neden olur.
                </p>
                <p>
                  <strong>Değerlendirme:</strong> Budama işlemlerinin sabah güneş yükselip nem düştükten sonra yapılması, hastalıklı bitki artıklarının kapalı torba ile sera dışına çıkarılması ve kalsiyum dengesinin korunması önerildi.
                </p>
              </div>

              <div class="card-footer">
                <span style="font-size:0.8rem; color:var(--text-muted);">Kayıt No: #SH-02</span>
                <button type="button" class="read-more-btn" onclick="openRecordModal(this)">
                  Detaylı Saha Yorumunu Oku →
                </button>
              </div>
            </div>
          </article>

          <!-- ================================================================
               ÖRNEK KAYIT 3 (EKSİKLİK / FİZYOLOJİK)
               ================================================================ -->
          <article class="record-card" data-category="fizyolojik">
            <div class="card-media">
              <div class="photo-placeholder">
                <!-- <img src="gorseller/magnezyum-noksanligi.jpg" alt="Yaşlı yapraklarda damar arası sararma" /> -->
                <span class="placeholder-title">[Saha Fotoğrafı: Alt &amp; Orta Kat Yaprak Dokusu]</span>
                <span class="placeholder-hint">Ana damarlar yeşil kalırken damar aralarında simetrik sararma</span>
              </div>
            </div>

            <div class="card-body">
              <div class="card-top-meta">
                <span class="cat-tag cat-fizyolojik">Eksiklik / Fizyolojik</span>
                <span class="record-date">28 Kasım 2026</span>
              </div>

              <h3 class="record-title">Yoğun Meyve Yükü Döneminde Yaşlı Yapraklarda Magnezyum Noksanlığı</h3>
              <div class="record-location">📍 Beykonak / Sera Patlıcan &amp; Biber • 3. ve 4. Kırım Dönemi</div>

              <div class="diag-fields">
                <div class="diag-row">
                  <strong>Görülen Belirti (Organ &amp; Bulgu)</strong>
                  <span>Önce yaşlı (alt) yapraklarda başlayan, ana ve yan damarların yeşil kalıp damar aralarının açık sarı-portakal tonuna döndüğü kloroz.</span>
                </div>
                <div class="diag-row">
                  <strong>Muhtemel Teşhis / Etmen &amp; Ayırt Edici Nokta</strong>
                  <span>Magnezyum (Mg) Noksanlığı / Potasyum Antagonizması. Demir eksikliğinden en net farkı belirtinin tepe sürgünlerinde değil, yaşlı yapraklarda başlamasıdır.</span>
                </div>
              </div>

              <p class="record-summary">
                Meyve irileştirme amacıyla potasyum ağırlıklı gübrelemeye geçilmesiyle kök bölgesinde K–Mg rekabeti oluşmuş. Kök sıcaklığının düşmesi de alımı yavaşlatmış durumda.
              </p>

              <div class="full-article-content" hidden>
                <p>
                  <strong>Saha Gözlem Detayı:</strong> Bitki üzerinde eşzamanlı meyve yükünün arttığı dönemde, alt yapraklardaki hareketli magnezyumun genç meyvelere taşınması nedeniyle yaşlı yapraklarda tipik "balıksırtı" görünümünde damar arası sararma gözlemlendi.
                </p>
                <p>
                  <strong>Ayırt Edici Saha Notu:</strong> Yaprak altında herhangi bir zararlı emgisi veya sporulasyon bulunmamaktadır. Sararan dokular zamanla nekrotik kahverengi lekelere dönüşerek fotosentez alanını daraltır.
                </p>
                <p>
                  <strong>Değerlendirme:</strong> Damla sulama programındaki K:Mg oranının dengelenmesi ve gece soğuklarında kök alımı kısıtlı olduğu için yapraktan magnezyum takviyesi ile desteklenmesi değerlendirildi.
                </p>
              </div>

              <div class="card-footer">
                <span style="font-size:0.8rem; color:var(--text-muted);">Kayıt No: #SH-03</span>
                <button type="button" class="read-more-btn" onclick="openRecordModal(this)">
                  Detaylı Saha Yorumunu Oku →
                </button>
              </div>
            </div>
          </article>

        </div>

        <!-- Arama/filtre sonucunda eşleşme bulunmazsa gösterilir -->
        <div class="no-results" id="no-results-msg">
          Seçili kategori veya arama kriterine uygun saha kaydı bulunamadı.
        </div>
      </div>
    </section>

    <!-- ======================================================================
         3. BÖLÜM: SERTİFİKALAR VE EĞİTİMLER
         ====================================================================== -->
    <section id="sertifikalar" class="cert-section" aria-labelledby="certs-heading">
      <div class="container">
        <div class="section-header">
          <div>
            <h2 id="certs-heading">Sertifikalar, Eğitimler ve Mesleki Yetkinlikler</h2>
            <p>Tarım, bitki koruma ve saha uygulamaları kapsamında tamamlanan eğitim ve belgeler.</p>
          </div>
        </div>

        <!-- ==================================================================
             YENİ SERTİFİKA EKLEME NOTU:
             Aşağıdaki <article class="cert-card"> bloklarından birini kopyalayıp
             yapıştırarak başlık, veren kurum, tarih ve açıklama alanlarını güncelleyin.
             ================================================================== -->
        <div class="cert-grid">

          <!-- Sertifika Kartı 1 -->
          <article class="cert-card">
            <div class="cert-header">
              <h3 class="cert-title">Bitki Koruma Ön Lisans Diploması</h3>
              <span class="cert-status">Mezun • Belgelendirildi</span>
            </div>
            <div class="cert-issuer">Mehmet Akif Ersoy Üniversitesi • Ziraat Teknikeri</div>
            <p class="cert-desc">
              Entomoloji, fitopatoloji, herboloji, tarımsal mücadele yöntemleri ve bitki koruma ürünleri
              uygulama teknikleri üzerine yükseköğretim uzmanlığı.
            </p>
            <div class="cert-preview-box">
              <span>Belge / Doğrulama Notu: E-Devlet Mezuniyet Belgesi</span>
              <!-- Belge görseli veya PDF linki eklemek için href="#" kısmını güncelleyin -->
              <a href="#sertifikalar" onclick="alert('Buraya sertifika görselinizin veya PDF dosyanızın bağlantısını ekleyebilirsiniz.'); return false;">Önizleme</a>
            </div>
          </article>

          <!-- Sertifika Kartı 2 -->
          <article class="cert-card">
            <div class="cert-header">
              <h3 class="cert-title">Sürdürülebilir Bitki Koruma ve Entegre Mücadele (IPM)</h3>
              <span class="cert-status">2026 • Tamamlandı</span>
            </div>
            <div class="cert-issuer">FAO eLearning Academy / Tarımsal Eğitim Programı</div>
            <p class="cert-desc">
              Zararlı ekonomik zarar eşiği takibi, biyolojik mücadele etmenlerinin korunması ve
              direnç yönetimi (IRAC/FRAC) odaklı saha uygulamaları.
            </p>
            <div class="cert-preview-box">
              <span>Sertifika Kodu: [Belge No / Doğrulama Kodu]</span>
              <a href="#sertifikalar" onclick="alert('Sertifika görseli yer tutucusu: gorseller/sertifika-ipm.jpg'); return false;">Belge Görseli</a>
            </div>
          </article>

          <!-- Sertifika Kartı 3 -->
          <article class="cert-card">
            <div class="cert-header">
              <h3 class="cert-title">Tarımsal Yayım, Üretici İletişimi ve Saha Danışmanlığı</h3>
              <span class="cert-status">2026 • Tamamlandı</span>
            </div>
            <div class="cert-issuer">HEMBA / e-Yaygın &amp; BTK Akademi Sertifika Programları</div>
            <p class="cert-desc">
              Üretici saha ziyaretlerinde etkili teknik iletişim, kayıt tutma ve tarımsal
              bilgilendirme süreçlerine yönelik mesleki gelişim sertifikaları.
            </p>
            <div class="cert-preview-box">
              <span>Belge Durumu: Dijital Doğrulanabilir Sertifika</span>
              <a href="#sertifikalar" onclick="alert('Sertifika görseli yer tutucusu: gorseller/sertifika-iletisim.jpg'); return false;">Belge Görseli</a>
            </div>
          </article>

        </div>
      </div>
    </section>

    <!-- ======================================================================
         4. BÖLÜM: SAHA NOTU PAYLAŞIMI VE İLETİŞİM ALANI
         ====================================================================== -->
    <section id="iletisim" aria-labelledby="contact-heading">
      <div class="container">
        <div class="section-header">
          <div>
            <h2 id="contact-heading">Saha Gözlemi Paylaş &amp; İletişime Geç</h2>
            <p>Üreticiler ve meslektaşlar için saha bulgusu bildirme veya teknik görüş alışverişi formu.</p>
          </div>
        </div>

        <div class="contact-grid">
          <!-- Sol Bilgi Kartı -->
          <div class="contact-info-box">
            <h3>Saha Notu ve Gözlem İletişimi</h3>
            <p>
              Arazinizde veya seranızda karşılaştığınız sıra dışı yaprak, gövde, kök ya da meyve
              belirtilerini kısaca paylaşabilir; bölgesel zararlı yoğunlukları hakkında bilgi alışverişinde bulunabilirsiniz.
            </p>
            <ul class="info-list">
              <li>
                <strong>Çalışma Alanı</strong>
                Antalya / Kumluca ve çevresi örtüaltı &amp; açık alan üretimi
              </li>
              <li>
                <strong>E-Posta İletişimi</strong>
                ornek.ziraat@eposta.com
              </li>
              <li>
                <strong>Not</strong>
                Bu sayfadaki yazılar saha gözlemi ve mesleki bilgi paylaşımı niteliğindedir.
              </li>
            </ul>
          </div>

          <!-- Sağ Form İskeleti (Statik / İstemci Taraflı Önizleme) -->
          <form class="contact-form" id="field-contact-form">
            <div class="form-row">
              <div class="form-group">
                <label for="sender-name">Ad Soyad / Üretici veya Meslektaş</label>
                <input type="text" id="sender-name" name="name" placeholder="Örn. Ahmet Yılmaz" required />
              </div>
              <div class="form-group">
                <label for="sender-contact">E-Posta veya Telefon</label>
                <input type="text" id="sender-contact" name="contact" placeholder="ornek@mail.com" required />
              </div>
            </div>

            <div class="form-row">
              <div class="form-group">
                <label for="crop-info">Ürün ve Yetiştirme Ortamı</label>
                <input type="text" id="crop-info" name="crop" placeholder="Örn. Sera Kapya Biber / Domates" required />
              </div>
              <div class="form-group">
                <label for="obs-type">Gözlem Konusu</label>
                <select id="obs-type" name="type">
                  <option value="Zararlı Gözlemi">Zararlı Gözlemi</option>
                  <option value="Hastalık Belirtisi">Hastalık Belirtisi</option>
                  <option value="Beslenme / Fizyolojik Durum">Beslenme / Fizyolojik Durum</option>
                  <option value="Genel Mesleki İletişim">Genel Mesleki İletişim</option>
                </select>
              </div>
            </div>

            <div class="form-group">
              <label for="obs-notes">Saha Belirtisi ve Gözlem Notu</label>
              <textarea id="obs-notes" name="notes" rows="4" placeholder="Belirtinin bitkinin hangi bölümünde (alt/üst yaprak, gövde, çiçek, meyve) görüldüğünü ve başlangıç zamanını yazınız..." required></textarea>
            </div>

            <button type="submit" class="btn btn-primary">Saha Notunu Gönder / Hazırla</button>
            <div class="form-feedback" id="form-feedback" role="status"></div>
          </form>
        </div>
      </div>
    </section>
  </main>

  <!-- ========================================================================
       DETAYLI SAHA YAZISI OKUMA MODALI
       ======================================================================== -->
  <div class="modal-backdrop" id="record-modal" role="dialog" aria-modal="true" aria-labelledby="modal-title">
    <div class="modal-dialog">
      <div class="modal-header">
        <span id="modal-category-badge" class="cat-tag">Kategori</span>
        <button type="button" class="modal-close" id="modal-close-btn" aria-label="Pencereyi kapat">&times;</button>
      </div>
      <div class="modal-body">
        <div id="modal-date" class="record-date"></div>
        <h3 id="modal-title"></h3>
        <div id="modal-location" class="record-location" style="margin-top:0.35rem;"></div>
        <div id="modal-diag-box" class="diag-fields"></div>
        <div id="modal-full-text" class="modal-full-text"></div>
      </div>
    </div>
  </div>

  <!-- ========================================================================
       ALT BİLGİ (FOOTER)
       ======================================================================== -->
  <footer>
    <div class="container">
      <p>© 2026 Adınız Soyadınız — Saha Gözlem, Bitki Koruma Teşhis Notları ve Mesleki Portfolyo</p>
    </div>
  </footer>

  <!-- ========================================================================
       KOPYALA-YAPIŞTIR HAZIR HTML BLOK ŞABLONLARI (YORUM İÇİNDE)
       ========================================================================

  1) YENİ SAHA TEŞHİS YAZISI EKLEMEK İÇİN AŞAĞIDAKİ BLOĞU #records-container İÇİNE YAPIŞTIRIN:
  (data-category için "zararli", "hastalik" veya "fizyolojik" yazın)

  <article class="record-card" data-category="zararli">
    <div class="card-media">
      <div class="photo-placeholder">
        <span class="placeholder-title">[Saha Fotoğrafı Başlığı]</span>
        <span class="placeholder-hint">Görüntü açıklaması buraya yazılır</span>
      </div>
    </div>
    <div class="card-body">
      <div class="card-top-meta">
        <span class="cat-tag cat-zararli">Zararlı</span>
        <span class="record-date">GG Ay 2026</span>
      </div>
      <h3 class="record-title">Teşhis Yazısı Başlığı</h3>
      <div class="record-location">📍 Konum / Ürün • Gelişme Dönemi</div>
      <div class="diag-fields">
        <div class="diag-row">
          <strong>Görülen Belirti (Organ &amp; Bulgu)</strong>
          <span>Yaprak, gövde, kök veya meyvede gözlenen bulgular.</span>
        </div>
        <div class="diag-row">
          <strong>Muhtemel Teşhis / Etmen &amp; Ayırt Edici Nokta</strong>
          <span>Zararlı veya hastalık etmeni ve benzerlerinden ayıran temel özellik.</span>
        </div>
      </div>
      <p class="record-summary">
        Kart üzerinde görünecek kısa saha özeti.
      </p>
      <div class="full-article-content" hidden>
        <p><strong>Saha Gözlem Detayı:</strong> Detaylı açıklama paragrafı.</p>
        <p><strong>Ayırt Edici Saha Notu:</strong> Ek teknik değerlendirme.</p>
      </div>
      <div class="card-footer">
        <span style="font-size:0.8rem; color:var(--text-muted);">Kayıt No: #SH-04</span>
        <button type="button" class="read-more-btn" onclick="openRecordModal(this)">
          Detaylı Saha Yorumunu Oku →
        </button>
      </div>
    </div>
  </article>

  2) YENİ SERTİFİKA KARTI EKLEMEK İÇİN AŞAĞIDAKİ BLOĞU .cert-grid İÇİNE YAPIŞTIRIN:

  <article class="cert-card">
    <div class="cert-header">
      <h3 class="cert-title">Sertifika veya Eğitim Adı</h3>
      <span class="cert-status">2026 • Tamamlandı</span>
    </div>
    <div class="cert-issuer">Veren Kurum Adı</div>
    <p class="cert-desc">
      Eğitimin kapsamı ve kazandırdığı mesleki yetkinlik hakkında kısa açıklama.
    </p>
    <div class="cert-preview-box">
      <span>Belge / Doğrulama Notu: ...</span>
      <a href="gorseller/sertifika.pdf" target="_blank" rel="noopener">Belgeyi Aç</a>
    </div>
  </article>

  ========================================================================== -->

  <!-- ========================================================================
       MİNİMAL JAVASCRIPT (FİLTRELEME, ARAMA, DETAY MODALI VE FORM ÖNİZLEME)
       ======================================================================== -->
  <script>
    (function () {
      const filterButtons = document.querySelectorAll('.filter-btn');
      const searchInput = document.getElementById('record-search');
      const cards = document.querySelectorAll('.record-card');
      const noResultsMsg = document.getElementById('no-results-msg');

      let activeCategory = 'all';

      function filterRecords() {
        const query = searchInput.value.trim().toLowerCase();
        let visibleCount = 0;

        cards.forEach((card) => {
          const cardCat = card.getAttribute('data-category');
          const textContent = card.textContent.toLowerCase();

          const matchesCategory = activeCategory === 'all' || cardCat === activeCategory;
          const matchesSearch = query === '' || textContent.includes(query);

          if (matchesCategory && matchesSearch) {
            card.classList.remove('hidden');
            visibleCount++;
          } else {
            card.classList.add('hidden');
          }
        });

        noResultsMsg.style.display = visibleCount === 0 ? 'block' : 'none';
      }

      filterButtons.forEach((btn) => {
        btn.addEventListener('click', () => {
          filterButtons.forEach((b) => b.classList.remove('active'));
          btn.classList.add('active');
          activeCategory = btn.getAttribute('data-filter');
          filterRecords();
        });
      });

      searchInput.addEventListener('input', filterRecords);

      // Modal İşlemleri
      const modal = document.getElementById('record-modal');
      const closeModalBtn = document.getElementById('modal-close-btn');

      window.openRecordModal = function (buttonEl) {
        const card = buttonEl.closest('.record-card');
        if (!card) return;

        const badge = card.querySelector('.cat-tag');
        const modalBadge = document.getElementById('modal-category-badge');
        modalBadge.textContent = badge.textContent;
        modalBadge.className = badge.className;

        document.getElementById('modal-date').textContent = card.querySelector('.record-date').textContent;
        document.getElementById('modal-title').textContent = card.querySelector('.record-title').textContent;
        document.getElementById('modal-location').textContent = card.querySelector('.record-location').textContent;
        document.getElementById('modal-diag-box').innerHTML = card.querySelector('.diag-fields').innerHTML;

        const summaryHtml = '<p>' + card.querySelector('.record-summary').textContent + '</p>';
        const fullHtml = card.querySelector('.full-article-content').innerHTML;
        document.getElementById('modal-full-text').innerHTML = summaryHtml + fullHtml;

        modal.classList.add('open');
        document.body.style.overflow = 'hidden';
      };

      function closeModal() {
        modal.classList.remove('open');
        document.body.style.overflow = '';
      }

      closeModalBtn.addEventListener('click', closeModal);
      modal.addEventListener('click', (e) => {
        if (e.target === modal) closeModal();
      });
      document.addEventListener('keydown', (e) => {
        if (e.key === 'Escape' && modal.classList.contains('open')) closeModal();
      });

      // İletişim Formu İstemci Taraflı Bildirim
      const contactForm = document.getElementById('field-contact-form');
      const formFeedback = document.getElementById('form-feedback');

      contactForm.addEventListener('submit', function (e) {
        e.preventDefault();
        const name = document.getElementById('sender-name').value.trim();
        const crop = document.getElementById('crop-info').value.trim();

        formFeedback.style.display = 'block';
        formFeedback.textContent =
          'Teşekkürler ' + name + '. "' + crop + '" için saha gözlem notunuz hazırlandı. ' +
          '(Canlı yayında bu formu Formspree veya e-posta bağlantısına yönlendirebilirsiniz.)';
        contactForm.reset();
      });
    })();
  </script>
</body>
</html>
