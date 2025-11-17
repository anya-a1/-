<!doctype html>
<html lang="uk">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Книжковий Рай — бібліотека</title>
  <meta name="description" content="Книжковий Рай — презентація бібліотеки, огляд колекції книг та підписка на новини" />

  <style>
    /* Простий сучасний стиль — можна змінювати */
    :root{
      --accent:#2f855a;
      --accent-2:#1f6f5b;
      --bg:#f7fafc;
      --card:#ffffff;
      --muted:#6b7280;
      --maxw:1000px;
      font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    }
    *{box-sizing:border-box}
    body{
      margin:0;
      background:linear-gradient(180deg,#f3faf4 0%,var(--bg) 100%);
      color:#0f172a;
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
    }
    .wrap{max-width:var(--maxw);margin:32px auto;padding:20px;}
    header{
      display:flex;gap:16px;align-items:center;margin-bottom:20px;
    }
    .logo{
      width:84px;height:84px;border-radius:10px;background:linear-gradient(135deg,var(--accent),var(--accent-2));
      display:flex;align-items:center;justify-content:center;color:white;font-weight:700;font-size:18px;
      box-shadow:0 6px 18px rgba(31,111,91,0.18)
    }
    .site-title h1{margin:0;font-size:20px}
    .site-title p{margin:4px 0 0;color:var(--muted);font-size:14px}
    nav{margin-left:auto}
    nav a{margin-left:12px;text-decoration:none;color:var(--accent);font-weight:600}
    main{display:grid;grid-template-columns:1fr 340px;gap:20px;align-items:start}
    @media(max-width:900px){ main{grid-template-columns:1fr} .right-col{order:2} }
    .card{background:var(--card);border-radius:12px;padding:18px;box-shadow:0 6px 20px rgba(15,23,42,0.06)}
    .hero{
      display:flex;gap:18px;align-items:center;margin-bottom:16px;
    }
    .hero img{width:140px;height:140px;object-fit:cover;border-radius:8px}
    .hero h2{margin:0;font-size:18px}
    .hero p{margin:6px 0 0;color:var(--muted)}
    .section-title{font-size:16px;margin:0 0 12px}
    /* Картки книг */
    .books-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:12px}
    @media(max-width:420px){.books-grid{grid-template-columns:1fr}}
    .book{
      display:flex;gap:10px;align-items:flex-start;padding:8px;border-radius:8px;background:linear-gradient(180deg,#fff,#fbfffd);
      border:1px solid rgba(31,111,91,0.06);
    }
    .book img{width:52px;height:72px;object-fit:cover;border-radius:4px}
    .book .meta{font-size:13px}
    .book .meta h4{margin:0;font-size:14px}
    .book .meta p{margin:6px 0 0;color:var(--muted);font-size:12px}
    .book button{margin-top:8px;padding:6px 8px;border-radius:6px;border:none;background:var(--accent);color:white;font-weight:600;cursor:pointer}
    .view-more{display:inline-block;margin-top:10px;color:var(--accent);cursor:pointer}
    /* Підписка та контакти */
    .subscribe form{display:flex;flex-direction:column;gap:8px}
    .subscribe input[type="email"]{padding:10px;border-radius:8px;border:1px solid #e5e7eb}
    .subscribe button{padding:10px;border-radius:8px;border:none;background:var(--accent);color:white;font-weight:700;cursor:pointer}
    .contact p{margin:6px 0;color:var(--muted);font-size:14px}
    footer{margin-top:18px;text-align:center;color:var(--muted);font-size:13px}
    /* Модаль */
    .modal-backdrop{position:fixed;inset:0;background:rgba(2,6,23,0.45);display:none;align-items:center;justify-content:center;padding:20px;z-index:60}
    .modal{background:white;padding:18px;border-radius:10px;max-width:560px;width:100%}
    .modal h3{margin:0}
    .close-btn{float:right;border:none;background:transparent;font-size:20px;cursor:pointer}
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <div class="logo">КР</div>
      <div class="site-title">
        <h1>Книжковий Рай</h1>
        <p>Бібліотека — колекція, заходи, підписка на новини</p>
      </div>
      <nav>
        <a href="#about">Про бібліотеку</a>
        <a href="#books">Колекція</a>
        <a href="#subscribe">Підписка</a>
      </nav>
    </header>

    <main>
      <!-- Ліва колонка -->
      <section>
        <div class="card hero" id="about">
          <img src="data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='280' height='280'><rect width='100%' height='100%' fill='%232f855a'/><text x='50%' y='55%' font-size='36' text-anchor='middle' fill='white' font-family='Arial'>Книжковий Рай</text></svg>" alt="логотип">
          <div>
            <h2>Ласкаво просимо до «Книжкового Раю»</h2>
            <p>Наш портал дозволяє користувачам ознайомитися з бібліотекою, переглянути добірки книг та підписатися на розсилку новин і заходів.</p>
            <p style="margin-top:10px;color:var(--muted)"><strong>Цільова аудиторія:</strong> бібліофіли, учні й студенти, місцеві жителі.</p>
          </div>
        </div>

        <div class="card" style="margin-top:16px">
          <h3 class="section-title">Рекомендовані книги</h3>
          <div class="books-grid" id="books">
            <!-- Книга 1 -->
            <div class="book">
              <img src="https://via.placeholder.com/52x72?text=Book" alt="book1">
              <div class="meta">
                <h4>Назва книги 1</h4>
                <p>Автор: Ім'я Прізвище</p>
                <button data-title="Назва книги 1" data-desc="Короткий опис книги 1">Деталі</button>
              </div>
            </div>
            <!-- Книга 2 -->
            <div class="book">
              <img src="https://via.placeholder.com/52x72?text=Book" alt="book2">
              <div class="meta">
                <h4>Назва книги 2</h4>
                <p>Автор: Інший Автор</p>
                <button data-title="Назва книги 2" data-desc="Короткий опис книги 2">Деталі</button>
              </div>
            </div>
            <!-- Книга 3 -->
            <div class="book">
              <img src="https://via.placeholder.com/52x72?text=Book" alt="book3">
              <div class="meta">
                <h4>Назва книги 3</h4>
                <p>Автор: Автор Три</p>
                <button data-title="Назва книги 3" data-desc="Короткий опис книги 3">Деталі</button>
              </div>
            </div>
            <!-- Книга 4 -->
            <div class="book">
              <img src="https://via.placeholder.com/52x72?text=Book" alt="book4">
              <div class="meta">
                <h4>Назва книги 4</h4>
                <p>Автор: Четвертий</p>
                <button data-title="Назва книги 4" data-desc="Короткий опис книги 4">Деталі</button>
              </div>
            </div>
          </div>

          <a class="view-more" href="#books" onclick="alert('Можна додати сторінку з повною колекцією')">Переглянути більше →</a>
        </div>

        <div class="card" style="margin-top:16px">
          <h3 class="section-title">Мета проекту</h3>
          <p style="color:var(--muted)">Створити привабливий та функціональний веб-сайт для книжкової бібліотеки, що дозволяє користувачам ознайомитися з бібліотекою, переглядати колекцію книг і підписатися на розсилку новин.</p>
        </div>

      </section>

      <!-- Права колонка -->
      <aside class="right-col">
        <div class="card subscribe" id="subscribe">
          <h3 class="section-title">Підписатися на новини</h3>
          <!-- Змінити action на ваш endpoint (Formspree, Mailchimp API) -->
          <form id="subscribeForm" action="https://formspree.io/f/your-id" method="POST" onsubmit="return handleSubscribe(event)">
            <label style="font-size:13px;color:var(--muted)">Електронна пошта</label>
            <input type="email" name="email" id="email" placeholder="твій.email@example.com" required>
            <button type="submit">Підписатися</button>
            <small id="subMessage" style="color:var(--muted)"></small>
          </form>
          <p style="margin-top:10px;color:var(--muted)">Після підписки ви будете отримувати повідомлення про нові надходження та заходи бібліотеки.</p>
        </div>

        <div class="card contact" style="margin-top:14px">
          <h3 class="section-title">Контакти</h3>
          <p><strong>Адреса:</strong> вул. Центральна, 1, Місто</p>
          <p><strong>Телефон:</strong> +380 (00) 000-00-00</p>
          <p><strong>Пошта:</strong> info@bookhaven.example</p>
          <p style="margin-top:8px;color:var(--muted)">Для замовлення книжок або організації заходів зв'яжіться з нами.</p>
        </div>

        <div class="card" style="margin-top:14px">
          <h3 class="section-title">Форма зворотного зв'язку</h3>
          <form onsubmit="event.preventDefault(); alert('Дякуємо! Ми отримали ваше повідомлення (це демо).');">
            <input type="text" placeholder="Ваше ім'я" required style="padding:8px;border-radius:8px;border:1px solid #e5e7eb;width:100%;margin-bottom:8px">
            <input type="text" placeholder="Повідомлення" required style="padding:8px;border-radius:8px;border:1px solid #e5e7eb;width:100%;margin-bottom:8px">
            <button style="width:100%;padding:10px;border-radius:8px;border:none;background:var(--accent);color:white;font-weight:700;cursor:pointer">Відправити</button>
          </form>
        </div>
      </aside>
    </main>

    <footer>
      © <span id="year"></span> Книжковий Рай — Всі права захищені.
    </footer>
  </div>

  <!-- Модаль для деталей книги -->
  <div id="modalBackdrop" class="modal-backdrop" role="dialog" aria-hidden="true">
    <div class="modal" role="document">
      <button class="close-btn" onclick="closeModal()" aria-label="Закрити">&times;</button>
      <h3 id="modalTitle">Назва</h3>
      <p id="modalDesc" style="color:var(--muted);margin-top:8px">Опис книги...</p>
      <div style="margin-top:12px">
        <button onclick="closeModal()" style="padding:8px 10px;border-radius:8px;border:none;background:#efefef;cursor:pointer">Закрити</button>
      </div>
    </div>
  </div>

  <script>
    // Простий JS: модаль та підписка
    document.getElementById('year').textContent = new Date().getFullYear();

    // Відкриття модалі з даними з кнопки
    document.querySelectorAll('.book button').forEach(btn=>{
      btn.addEventListener('click', e=>{
        const title = btn.dataset.title || 'Книга';
        const desc = btn.dataset.desc || 'Опис відсутній.';
        document.getElementById('modalTitle').textContent = title;
        document.getElementById('modalDesc').textContent = desc;
        openModal();
      });
    });

    function openModal(){
      const b = document.getElementById('modalBackdrop');
      b.style.display = 'flex';
      b.setAttribute('aria-hidden','false');
    }
    function closeModal(){
      const b = document.getElementById('modalBackdrop');
      b.style.display = 'none';
      b.setAttribute('aria-hidden','true');
    }

    // Простий обробник підписки (демо). Замініть action на Formspree/Mailchimp.
    function handleSubscribe(e){
      e.preventDefault();
      const email = document.getElementById('email').value.trim();
      const msg = document.getElementById('subMessage');
      if(!email || !email.includes('@')){
        msg.textContent = 'Будь ласка, введіть дійсну електронну адресу.';
        return false;
      }
      // Тут можна відправити POST запит на ваш API/сервіс розсилки.
      // Демонстрація:
      msg.textContent = 'Дякуємо! Ви підписані (демо).';
      // Очистити поле:
      document.getElementById('email').value = '';
      return false;
    }

    // Закрити модаль по бекдропу
    document.getElementById('modalBackdrop').addEventListener('click', function(e){
      if(e.target === this) closeModal();
    });

  </script>
</body>
</html>
