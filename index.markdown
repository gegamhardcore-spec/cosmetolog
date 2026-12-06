---
layout: page
---

<style>
  .lusi-container {
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Arial, sans-serif;
    color: #2c2827;
    line-height: 1.5;
  }
  .lusi-hero {
    background: linear-gradient(135deg, #fbf6f4 0%, #f3e7e3 100%);
    border-radius: 16px;
    padding: 36px 24px;
    text-align: center;
    margin-bottom: 28px;
    border: 1px solid #eadad5;
  }
  .lusi-subtitle {
    text-transform: uppercase;
    letter-spacing: 2px;
    font-size: 13px;
    color: #8c6d65;
    margin-bottom: 8px;
    font-weight: 600;
  }
  .lusi-title {
    font-size: 30px;
    font-weight: 700;
    margin: 0 0 10px 0;
    color: #2c2827;
  }
  .lusi-tagline {
    font-size: 16px;
    color: #5c524f;
    margin: 0 0 24px 0;
  }
  .lusi-buttons {
    display: flex;
    flex-wrap: wrap;
    gap: 12px;
    justify-content: center;
  }
  .lusi-btn-primary {
    background-color: #9e6b60;
    color: #ffffff !important;
    text-decoration: none !important;
    padding: 13px 24px;
    border-radius: 30px;
    font-weight: 600;
    font-size: 15px;
    display: inline-block;
  }
  .lusi-btn-primary:hover {
    background-color: #85564c;
  }
  .lusi-btn-secondary {
    background-color: #ffffff;
    color: #2c2827 !important;
    text-decoration: none !important;
    padding: 12px 22px;
    border-radius: 30px;
    font-weight: 600;
    font-size: 15px;
    border: 1px solid #d8c3bc;
    display: inline-block;
  }
  .lusi-btn-secondary:hover {
    background-color: #faf5f3;
  }
  .lusi-features {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 14px;
    margin-bottom: 36px;
  }
  .lusi-feature-card {
    background: #ffffff;
    border: 1px solid #efe4e0;
    border-radius: 12px;
    padding: 16px;
    text-align: center;
    font-size: 14px;
    font-weight: 600;
    color: #5c4b46;
  }
  .lusi-section-title {
    font-size: 24px;
    font-weight: 700;
    text-align: center;
    margin: 36px 0 20px 0;
    color: #2c2827;
  }
  .lusi-price-category {
    background: #ffffff;
    border: 1px solid #efe4e0;
    border-radius: 14px;
    padding: 20px 22px;
    margin-bottom: 18px;
    box-shadow: 0 2px 8px rgba(0,0,0,0.02);
  }
  .lusi-category-header {
    font-size: 18px;
    font-weight: 700;
    color: #8c5a4f;
    margin: 0 0 14px 0;
    padding-bottom: 8px;
    border-bottom: 1px solid #f3e9e6;
    text-transform: uppercase;
    letter-spacing: 0.5px;
  }
  .lusi-price-row {
    display: flex;
    justify-content: space-between;
    align-items: baseline;
    padding: 7px 0;
    border-bottom: 1px dashed #f0e6e3;
    font-size: 15px;
    gap: 12px;
  }
  .lusi-price-row:last-child {
    border-bottom: none;
  }
  .lusi-service-name {
    color: #332e2d;
  }
  .lusi-service-price {
    font-weight: 700;
    color: #2c2827;
    white-space: nowrap;
  }
  .lusi-location-box {
    background: #fbf6f4;
    border: 1px solid #eadad5;
    border-radius: 16px;
    padding: 26px 24px;
    margin-top: 36px;
  }
  .lusi-note {
    background: #ffffff;
    border-left: 4px solid #9e6b60;
    padding: 12px 16px;
    border-radius: 6px;
    font-size: 14px;
    color: #4a4240;
    margin: 16px 0;
  }
</style>

<div class="lusi-container">

  <!-- Приветственный блок -->
  <div class="lusi-hero">
    <div class="lusi-subtitle">Студия эстетики • Косметология | Массаж</div>
    <h1 class="lusi-title">Lusi_beaut.y</h1>
    <p class="lusi-tagline">Красота • Забота • Уверенность</p>
    <div class="lusi-buttons">
      <a href="tel:+79268187722" class="lusi-btn-primary">📞 Позвонить: +7 (926) 818-77-22</a>
      <a href="https://t.me" target="_blank" class="lusi-btn-secondary">✈️ Написать в Telegram</a>
      <a href="https://wa.me" target="_blank" class="lusi-btn-secondary">💬 Написать в WhatsApp</a>
      <a href="https://yandex.ru/maps/org/x_style_studio/59521626890/" target="_blank" class="lusi-btn-secondary">📍 Адрес и как добраться</a>
    </div>
  </div>

  <!-- Преимущества -->
  <div class="lusi-features">
    <div class="lusi-feature-card">✨ Современные методики</div>
    <div class="lusi-feature-card">🛡️ Безопасность и стерильность</div>
    <div class="lusi-feature-card">🤍 Индивидуальный подход</div>
  </div>

  <!-- Прайс-лист -->
  <h2 class="lusi-section-title">Прайс-лист на услуги</h2>

  <!-- Уход за лицом -->
  <div class="lusi-price-category">
    <h3 class="lusi-category-header">Уход за лицом</h3>
    <div class="lusi-price-row"><span class="lusi-service-name">Комбинированная чистка лица</span><span class="lusi-service-price">3 000 ₽</span></div>
    <div class="lusi-price-row"><span class="lusi-service-name">Механическая чистка лица</span><span class="lusi-service-price">2 500 ₽</span></div>
    <div class="lusi-price-row"><span class="lusi-service-name">Чистка спины</span><span class="lusi-service-price">4 500 ₽</span></div>
    <div class="lusi-price-row"><span class="lusi-service-name">Уход с пилингом PRX-t33</span><span class="lusi-service-price">4 000 ₽</span></div>
    <div class="lusi-price-row"><span class="lusi-service-name">Уход с пилингом BioRePeel</span><span class="lusi-service-price">4 000 ₽</span></div>
    <div class="lusi-price-row"><span class="lusi-service-name">Уход с пилингом Anti-Age EGIA</span><span class="lusi-service-price">4 500 ₽</span></div>
    <div class="lusi-price-row"><span class="lusi-service-name">Экспресс уход</span><span class="lusi-service-price">2 500 ₽</span></div>
    <div class="lusi-price-row"><span class="lusi-service-name">Микротоковая терапия</span><span class="lusi-service-price">3 500 ₽</span></div>
    <div class="lusi-price-row"><span class="lusi-service-name">Вакуумный гидропилинг HydraFacial</span><span class="lusi-service-price">3 000 ₽</span></div>
    <div class="lusi-price-row"><span class="lusi-service-name">Массаж лица + декольте</span><span class="lusi-service-price">1 500 ₽</span></div>
  </div>

  <!-- Инъекции -->
  <div class="lusi-price-category">
    <h3 class="lusi-category-header">Инъекции</h3>
    <div class="lusi-price-row"><span class="lusi-service-name">Ботокс 1 единица</span><span class="lusi-service-price">350 ₽</span></div>
    <div class="lusi-price-row"><span class="lusi-service-name">Ботокс 3-х зон (лоб, межбровка, глаза)</span><span class="lusi-service-price">9 500 ₽</span></div>
    <div class="lusi-price-row"><span class="lusi-service-name">Ботокс Full Face</span><span class="lusi-service-price">15 000 ₽</span></div>
    <div class="lusi-price-row"><span class="lusi-service-name">Ботокс межбровка</span><span class="lusi-service-price">4 000 ₽</span></div>
    <div class="lusi-price-row"><span class="lusi-service-name">Ботокс Full Face + шея</span><span class="lusi-service-price">20 000 ₽</span></div>
    <div class="lusi-price-row"><span class="lusi-service-name">Биоревитализация Revi Strong</span><span class="lusi-service-price">15 000 ₽</span></div>
    <div class="lusi-price-row"><span class="lusi-service-name">Биоревитализация Revi Eye</span><span class="lusi-service-price">11 000 ₽</span></div>
    <div class="lusi-price-row"><span class="lusi-service-name">Биоревитализация Veluderm</span><span class="lusi-service-price">8 000 ₽</span></div>
    <div class="lusi-price-row"><span class="lusi-service-name">Заполнение кисетных морщин</span><span class="lusi-service-price">12 000 ₽</span></div>
    <div class="lusi-price-row"><span class="lusi-service-name">Заполнение носогубных складок</span><span class="lusi-service-price">10 000 ₽</span></div>
    <div class="lusi-price-row"><span class="lusi-service-name">Увеличение губ Medeyra</span><span class="lusi-service-price">от 10 000 ₽</span></div>
    <div class="lusi-price-row"><span class="lusi-service-name">Увеличение губ Neuramis / Tesoro</span><span class="lusi-service-price">от 14 000 ₽</span></div>
    <div class="lusi-price-row"><span class="lusi-service-name">Увеличение губ Reluma Kiss</span><span class="lusi-service-price">от 15 000 ₽</span></div>
    <div class="lusi-price-row"><span class="lusi-service-name">Увеличение губ Stylage M</span><span class="lusi-service-price">от 18 000 ₽</span></div>
    <div class="lusi-price-row"><span class="lusi-service-name">Увеличение губ коллагеном</span><span class="lusi-service-price">от 8 000 ₽</span></div>
    <div class="lusi-price-row"><span class="lusi-service-name">Липолитики Dr.Lipo лицо</span><span class="lusi-service-price">от 7 500 ₽</span></div>
    <div class="lusi-price-row"><span class="lusi-service-name">Липолитики Light Fit лицо</span><span class="lusi-service-price">от 8 500 ₽</span></div>
    <div class="lusi-price-row"><span class="lusi-service-name">Липолитики тело</span><span class="lusi-service-price">от 7 500 ₽</span></div>
    <div class="lusi-price-row"><span class="lusi-service-name">Мезо под глаза Plinest / Revi Eye (PDRN)</span><span class="lusi-service-price">от 9 000 ₽</span></div>
    <div class="lusi-price-row"><span class="lusi-service-name">Мезококтейль Dermaheal HR от пигментации</span><span class="lusi-service-price">от 6 500 ₽</span></div>
    <div class="lusi-price-row"><span class="lusi-service-name">Мезотерапия Hydro Line Peptide</span><span class="lusi-service-price">от 13 000 ₽</span></div>
  </div>

  <!-- Брови и Ламинирование -->
  <div class="lusi-price-category">
    <h3 class="lusi-category-header">Брови и ламинирование</h3>
    <div class="lusi-price-row"><span class="lusi-service-name">Оформление бровей</span><span class="lusi-service-price">500 ₽</span></div>
    <div class="lusi-price-row"><span class="lusi-service-name">Покраска хной</span><span class="lusi-service-price">600 ₽</span></div>
    <div class="lusi-price-row"><span class="lusi-service-name">Ламинирование бровей</span><span class="lusi-service-price">2 500 ₽</span></div>
    <div class="lusi-price-row"><span class="lusi-service-name">Ламинирование ресниц</span><span class="lusi-service-price">2 500 ₽</span></div>
  </div>

  <!-- Эпиляция воском / Шугаринг -->
  <div class="lusi-price-category">
