<!doctype html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>С днём рождения, мама!</title>

  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Manrope:wght@400;500;600&family=Playfair+Display:ital,wght@0,600;1,600&display=swap" rel="stylesheet">

  <style>
    :root {
      --ink: #493b38;
      --muted: #806f69;
      --glass: rgba(255, 255, 255, .48);
      --glass-border: rgba(255, 255, 255, .78);
      --rose: #bd7f76;
    }

    * { box-sizing: border-box; }

    html {
      scroll-behavior: smooth;
    }

    body {
      margin: 0;
      overflow-x: hidden;
      color: var(--ink);
      font-family: "Manrope", sans-serif;
      background:
        radial-gradient(circle at 10% 8%, rgba(244, 183, 150, .58), transparent 28rem),
        radial-gradient(circle at 91% 16%, rgba(210, 198, 224, .58), transparent 26rem),
        radial-gradient(circle at 55% 82%, rgba(246, 210, 184, .52), transparent 32rem),
        #faf4ec;
      cursor: none;
    }

    .ambient {
      position: fixed;
      inset: -15%;
      z-index: -1;
      background:
        radial-gradient(circle at 25% 40%, rgba(255, 255, 255, .28), transparent 22%);
      animation: atmosphere 12s ease-in-out infinite alternate;
      pointer-events: none;
    }

    @keyframes atmosphere {
      to { transform: translate3d(3%, 2%, 0) scale(1.07); }
    }

    .cursor,
    .cursor-dot {
      position: fixed;
      z-index: 100;
      left: 0;
      top: 0;
      border-radius: 50%;
      pointer-events: none;
      transform: translate(-50%, -50%);
    }

    .cursor {
      width: 36px;
      height: 36px;
      border: 1px solid rgba(117, 81, 73, .46);
      transition: width .25s, height .25s, background .25s;
    }

    .cursor-dot {
      width: 5px;
      height: 5px;
      background: #9d6c63;
    }

    .cursor.active {
      width: 62px;
      height: 62px;
      background: rgba(255, 255, 255, .28);
    }

    .page {
      width: min(1120px, calc(100% - 48px));
      margin: auto;
    }

    .topbar {
      height: 92px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      color: var(--muted);
      font-size: 12px;
      letter-spacing: .13em;
      text-transform: uppercase;
    }

    .topbar__brand {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .topbar__mark {
      color: var(--rose);
      font-size: 18px;
    }

    .hero {
      min-height: 650px;
      display: grid;
      place-items: center;
      text-align: center;
      position: relative;
    }

    .hero__inner {
      max-width: 900px;
    }

    .eyebrow {
      display: inline-flex;
      align-items: center;
      gap: 12px;
      margin-bottom: 23px;
      color: #a27a71;
      font-size: 12px;
      letter-spacing: .16em;
      text-transform: uppercase;
    }

    .eyebrow::before,
    .eyebrow::after {
      content: "";
      width: 25px;
      height: 1px;
      background: #d5a99f;
    }

    h1,
    h2,
    h3,
    p {
      margin-top: 0;
    }

    h1 {
      margin-bottom: 20px;
      font-family: "Playfair Display", serif;
      font-size: clamp(58px, 9vw, 118px);
      line-height: .96;
      letter-spacing: -.055em;
      font-weight: 600;
    }

    h1 em {
      color: var(--rose);
      font-weight: 600;
    }

    .hero__copy {
      max-width: 560px;
      margin: 0 auto 34px;
      color: var(--muted);
      font-size: 17px;
      line-height: 1.75;
    }

    .button {
      position: relative;
      min-height: 56px;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      padding: 0 26px;
      border: 1px solid var(--glass-border);
      border-radius: 999px;
      background: var(--glass);
      backdrop-filter: blur(14px);
      box-shadow: 0 12px 35px rgba(91, 65, 55, .08);
      text-decoration: none;
      cursor: none;
      overflow: hidden;
      will-change: transform;
      transition: background .25s, box-shadow .25s;
    }

    .button:hover {
      background: rgba(255, 255, 255, .75);
      box-shadow: 0 16px 40px rgba(91, 65, 55, .13);
    }

    .hero__seal {
      position: absolute;
      width: 118px;
      height: 118px;
      display: grid;
      place-items: center;
      border: 1px solid var(--glass-border);
      border-radius: 50%;
      background: rgba(255, 255, 255, .34);
      backdrop-filter: blur(12px);
      color: #977169;
      font-family: "Playfair Display", serif;
      font-style: italic;
      font-size: 16px;
      box-shadow: 0 14px 40px rgba(91, 65, 55, .06);
    }

    .seal-left {
      left: 2%;
      top: 23%;
      transform: rotate(-9deg);
    }

    .seal-right {
      right: 1%;
      bottom: 19%;
      transform: rotate(10deg);
    }

    .section {
      padding: 64px 0 110px;
    }

    .section-heading {
      display: flex;
      align-items: end;
      justify-content: space-between;
      gap: 28px;
      margin-bottom: 30px;
    }

    .kicker {
      margin-bottom: 10px;
      color: #a47d74;
      font-size: 12px;
      letter-spacing: .16em;
      text-transform: uppercase;
    }

    h2 {
      margin-bottom: 0;
      font-family: "Playfair Display", serif;
      font-size: clamp(36px, 5vw, 58px);
      line-height: 1.08;
      letter-spacing: -.04em;
    }

    .section-aside {
      max-width: 290px;
      margin: 0 0 4px;
      color: var(--muted);
      font-size: 14px;
      line-height: 1.7;
    }

    .bento {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      grid-auto-rows: 205px;
      gap: 16px;
    }

    .card {
      position: relative;
      overflow: hidden;
      border: 1px solid var(--glass-border);
      border-radius: 29px;
      background: var(--glass);
      backdrop-filter: blur(16px);
      box-shadow: 0 18px 48px rgba(91, 65, 55, .07);
      transform-style: preserve-3d;
      transition: box-shadow .3s, border-color .3s;
      will-change: transform;
    }

    .card:hover {
      border-color: rgba(255, 255, 255, .98);
      box-shadow: 0 24px 55px rgba(91, 65, 55, .12);
    }

    .card-quote {
      grid-column: span 2;
      grid-row: span 2;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      padding: 38px;
      background:
        radial-gradient(circle at 82% 18%, rgba(255,255,255,.7), transparent 9rem),
        linear-gradient(145deg, rgba(235, 192, 178, .58), rgba(255, 255, 255, .42));
    }

    .card-quote blockquote {
      margin: auto 0;
      font-family: "Playfair Display", serif;
      font-size: clamp(34px, 4vw, 48px);
      line-height: 1.12;
      letter-spacing: -.035em;
    }

    .card-quote blockquote em {
      color: #ae756d;
    }

    .card-meta {
      color: var(--muted);
      font-size: 12px;
      letter-spacing: .12em;
      text-transform: uppercase;
    }

    .card-days {
      grid-column: span 2;
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 30px 34px;
    }

    .days-number {
      font-family: "Playfair Display", serif;
      font-size: 78px;
      line-height: 1;
      color: #a76f65;
    }

    .days-label {
      max-width: 150px;
      color: var(--muted);
      line-height: 1.5;
    }

    .card-small {
      padding: 27px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    .card-small h3 {
      margin-bottom: 8px;
      font-family: "Playfair Display", serif;
      font-size: 24px;
      font-weight: 600;
    }

    .card-small p {
      color: var(--muted);
      font-size: 13px;
      line-height: 1.55;
    }

    .icon {
      width: 44px;
      height: 44px;
      display: grid;
      place-items: center;
      border-radius: 50%;
      background: rgba(255, 255, 255, .58);
      color: #a7746b;
      font-size: 19px;
    }

    .flip-card {
      cursor: pointer;
      perspective: 1000px;
    }

    .flip-inner {
      width: 100%;
      height: 100%;
      position: relative;
      transition: transform .7s cubic-bezier(.2,.7,.2,1);
      transform-style: preserve-3d;
    }

    .flip-card.flipped .flip-inner {
      transform: rotateY(180deg);
    }

    .flip-face {
      position: absolute;
      inset: 0;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      padding: 27px;
      backface-visibility: hidden;
    }

    .flip-back {
      transform: rotateY(180deg);
      background: linear-gradient(145deg, rgba(213, 198, 218, .62), rgba(255,255,255,.5));
      font-family: "Playfair Display", serif;
      font-size: 21px;
      line-height: 1.35;
    }

    .moments {
      display: grid;
      grid-template-columns: 1.25fr .75fr;
      gap: 16px;
    }

    .moment-main,
    .moment-side {
      min-height: 440px;
      position: relative;
      border: 1px solid var(--glass-border);
      border-radius: 30px;
      background: var(--glass);
      backdrop-filter: blur(15px);
      overflow: hidden;
      box-shadow: 0 18px 48px rgba(91, 65, 55, .07);
    }

    .moment-main {
      display: grid;
      place-items: center;
      text-align: center;
      background:
        radial-gradient(circle at 18% 20%, rgba(245, 193, 164, .55), transparent 13rem),
        radial-gradient(circle at 82% 75%, rgba(208, 196, 219, .58), transparent 14rem),
        rgba(255, 255, 255, .38);
    }

    .moment-main::before,
    .moment-main::after {
      content: "";
      position: absolute;
      width: 150px;
      height: 150px;
      border: 1px solid rgba(255,255,255,.7);
      border-radius: 50%;
    }

    .moment-main::before { left: -55px; top: -65px; }
    .moment-main::after { right: -40px; bottom: -70px; }

    .moment-message {
      max-width: 470px;
      padding: 35px;
      position: relative;
      z-index: 1;
    }

    .moment-message span {
      color: #a87a71;
      font-size: 12px;
      letter-spacing: .13em;
      text-transform: uppercase;
    }

    .moment-message h3 {
      margin: 16px 0 12px;
      font-family: "Playfair Display", serif;
      font-size: clamp(38px, 5vw, 58px);
      line-height: 1.05;
    }

    .moment-message p {
      color: var(--muted);
      line-height: 1.7;
    }

    .moment-side {
      display: grid;
      grid-template-rows: 1fr 1fr;
      gap: 16px;
      padding: 16px;
      background: transparent;
      border: 0;
      box-shadow: none;
    }

    .mini-moment {
      border: 1px solid var(--glass-border);
      border-radius: 28px;
      display: flex;
      align-items: end;
      padding: 26px;
      background: rgba(255, 255, 255, .44);
      backdrop-filter: blur(14px);
      box-shadow: 0 14px 38px rgba(91, 65, 55, .06);
      transition: transform .3s;
    }

    .mini-moment:first-child {
      background:
        linear-gradient(145deg, rgba(242, 208, 190, .58), rgba(255,255,255,.48));
    }

    .mini-moment:last-child {
      background:
        linear-gradient(145deg, rgba(210, 199, 220, .56), rgba(255,255,255,.48));
    }

    .mini-moment:hover { transform: translateY(-5px); }

    .mini-moment strong {
      display: block;
      font-family: "Playfair Display", serif;
      font-size: 24px;
      margin-bottom: 6px;
    }

    .mini-moment span {
      color: var(--muted);
      font-size: 13px;
    }

    .letter {
      min-height: 560px;
      display: grid;
      grid-template-columns: .75fr 1.25fr;
      align-items: stretch;
      border: 1px solid var(--glass-border);
      border-radius: 32px;
      background: rgba(255, 255, 255, .42);
      backdrop-filter: blur(18px);
      overflow: hidden;
      box-shadow: 0 20px 55px rgba(91, 65, 55, .08);
    }

    .letter-art {
      display: grid;
      place-items: center;
      position: relative;
      background:
        radial-gradient(circle at 50% 50%, rgba(255,255,255,.72), transparent 8rem),
        linear-gradient(145deg, rgba(232, 190, 169, .45), rgba(210, 199, 220, .42));
    }

    .flower {
      width: 210px;
      height: 210px;
      position: relative;
      animation: flowerFloat 6s ease-in-out infinite;
    }

    @keyframes flowerFloat {
      50% { transform: translateY(-10px) rotate(4deg); }
    }

    .petal {
      position: absolute;
      left: 80px;
      top: 20px;
      width: 70px;
      height: 110px;
      border: 1px solid rgba(255,255,255,.9);
      border-radius: 70% 70% 50% 50%;
      background: rgba(244, 193, 180, .44);
      transform-origin: 50% 85px;
    }

    .petal:nth-child(2) { transform: rotate(60deg); }
    .petal:nth-child(3) { transform: rotate(120deg); }
    .petal:nth-child(4) { transform: rotate(180deg); }
    .petal:nth-child(5) { transform: rotate(240deg); }
    .petal:nth-child(6) { transform: rotate(300deg); }

    .letter-core {
      display: flex;
      flex-direction: column;
      justify-content: center;
      padding: 65px;
    }

    .letter-core .kicker { margin-bottom: 18px; }

    .letter-text {
      min-height: 270px;
      font-family: "Playfair Display", serif;
      font-size: clamp(25px, 3vw, 36px);
      line-height: 1.46;
      letter-spacing: -.02em;
    }

    .letter-sign {
      margin-top: 26px;
      color: var(--muted);
      font-size: 14px;
    }

    .finale {
      min-height: 520px;
      display: grid;
      place-items: center;
      text-align: center;
      position: relative;
    }

    .finale-card {
      max-width: 720px;
      position: relative;
      z-index: 2;
    }

    .finale h2 {
      margin: 10px 0 18px;
    }

    .finale p {
      max-width: 480px;
      margin: 0 auto 28px;
      color: var(--muted);
      line-height: 1.7;
    }

    #wishButton {
      min-height: 64px;
      padding: 0 30px;
      border: 0;
      border-radius: 999px;
      background: linear-gradient(135deg, #dcaaa0, #c48c82);
      color: white;
      box-shadow: 0 18px 45px rgba(164, 106, 96, .24);
      font-weight: 600;
      cursor: none;
    }

    #wishButton.done {
      background: linear-gradient(135deg, #aa9ab9, #c69d97);
    }

    .petal-particle {
      position: fixed;
      z-index: 99;
      left: 50%;
      top: 70%;
      width: 15px;
      height: 20px;
      border-radius: 80% 20% 70% 30%;
      pointer-events: none;
      will-change: transform, opacity;
    }

    .reveal {
      opacity: 0;
      transform: translateY(35px) scale(.985);
      transition:
        opacity .9s cubic-bezier(.2,.7,.2,1),
        transform .9s cubic-bezier(.2,.7,.2,1);
    }

    .reveal.visible {
      opacity: 1;
      transform: translateY(0) scale(1);
    }

    @media (max-width: 900px) {
      body { cursor: auto; }
      .cursor, .cursor-dot { display: none; }
      .button, #wishButton { cursor: pointer; }

      .bento {
        grid-template-columns: repeat(2, 1fr);
        grid-auto-rows: 210px;
      }

      .letter {
        grid-template-columns: 1fr;
      }

      .letter-art {
        min-height: 300px;
      }

      .hero__seal { display: none; }
    }

    @media (max-width: 640px) {
      .page {
        width: min(100% - 28px, 1120px);
      }

      .topbar {
        height: 72px;
      }

      .topbar__date {
        display: none;
      }

      .hero {
        min-height: 590px;
      }

      h1 {
        font-size: clamp(48px, 17vw, 72px);
      }

      .section-heading {
        display: block;
      }

      .section-aside {
        margin-top: 14px;
      }

      .bento {
        grid-template-columns: 1fr;
        grid-auto-rows: auto;
      }

      .card {
        min-height: 190px;
      }

      .card-quote {
        grid-column: auto;
        grid-row: auto;
        min-height: 380px;
      }

      .card-days {
        grid-column: auto;
        min-height: 180px;
      }

      .days-number {
        font-size: 62px;
      }

      .moments {
        grid-template-columns: 1fr;
      }

      .moment-main {
        min-height: 400px;
      }

      .moment-side {
        grid-template-columns: 1fr 1fr;
        grid-template-rows: none;
        min-height: 190px;
      }

      .letter {
        min-height: auto;
      }

      .letter-art {
        min-height: 250px;
      }

      .flower {
        transform: scale(.78);
      }

      .letter-core {
        padding: 38px 25px 42px;
      }

      .letter-text {
        min-height: 290px;
        font-size: 25px;
      }

      .finale {
        min-height: 460px;
      }
    }

    @media (prefers-reduced-motion: reduce) {
      html { scroll-behavior: auto; }
      *, *::before, *::after {
        animation-duration: .01ms !important;
        animation-iteration-count: 1 !important;
        transition-duration: .01ms !important;
      }
    }
  </style>
</head>

<body>
  <div class="ambient"></div>
  <div class="cursor"></div>
  <div class="cursor-dot"></div>

  <main class="page">
    <header class="topbar">
      <div class="topbar__brand">
        <span class="topbar__mark">✿</span>
        <span>Для самой любимой</span>
      </div>
      <div class="topbar__date">Сегодня — твой день</div>
    </header>

    <section class="hero">
      <div class="hero__seal seal-left">тёплый как дом</div>
      <div class="hero__seal seal-right">с любовью</div>

      <div class="hero__inner reveal">
        <div class="eyebrow">с Днём рождения</div>
        <h1>С Днём рождения,<br><em>Мама!</em></h1>
        <p class="hero__copy">
          Пусть этот день будет таким же нежным, красивым и светлым,
          как всё тепло, которое ты даришь нам каждый день.
        </p>
        <a class="button magnetic" href="#love">
          Открыть поздравление
          <span>↓</span>
        </a>
      </div>
    </section>

    <section class="section" id="love">
      <div class="section-heading reveal">
        <div>
          <div class="kicker">маленькая история о большом сердце</div>
          <h2>За что мы тебя любим</h2>
        </div>
        <p class="section-aside">
          За тысячи незаметных дел, объятий и слов,
          которые стали самой надёжной частью нашей жизни.
        </p>
      </div>

      <div class="bento">
        <article class="card card-quote reveal">
          <div class="card-meta">Главное качество</div>
          <blockquote>
            Рядом с тобой даже самые обычные моменты становятся
            <em>особенными.</em>
          </blockquote>
          <div class="card-meta">и делаем это с лёгкостью</div>
        </article>

        <article class="card card-days reveal">
          <div class="days-number" data-count="365">365</div>
          <div class="days-label">
            поводов быть благодарными за один лишь год рядом с тобой
          </div>
        </article>

        <article class="card card-small reveal">
          <div class="icon">☼</div>
          <div>
            <h3>Сила</h3>
            <p>Спокойная и настоящая. Та, рядом с которой всё становится легче.</p>
          </div>
        </article>

        <article class="card card-small reveal">
          <div class="icon">♡</div>
          <div>
            <h3>Забота</h3>
            <p>В каждой мелочи, которую мы замечаем и бережём всем сердцем.</p>
          </div>
        </article>

        <article class="card flip-card reveal">
          <div class="flip-inner">
            <div class="flip-face flip-front">
              <div class="icon">✦</div>
              <div>
                <h3>Нажми сюда</h3>
                <p>Наш маленький секрет</p>
              </div>
            </div>
            <div class="flip-face flip-back">
              <div class="icon">♡</div>
              <div>Дом — это не место. Это ты.</div>
            </div>
          </div>
        </article>

        <article class="card card-small reveal">
          <div class="icon">☾</div>
          <div>
            <h3>Мудрость</h3>
            <p>В твоих советах всегда есть тёплый свет и верный путь.</p>
          </div>
        </article>
      </div>
    </section>

    <section class="section">
      <div class="section-heading reveal">
        <div>
          <div class="kicker">такие разные и такие родные</div>
          <h2>Тёплые моменты</h2>
        </div>
      </div>

      <div class="moments reveal">
        <article class="moment-main">
          <div class="moment-message">
            <span>то, что остаётся навсегда</span>
            <h3>Счастье в мелочах</h3>
            <p>
              В общем смехе, долгих разговорах, тихих вечерах
              и ощущении, что рядом есть тот, кто всегда поймёт.
            </p>
          </div>
        </article>

        <div class="moment-side">
          <article class="mini-moment">
            <div>
              <strong>Твои объятия</strong>
              <span>всегда значат больше, чем слова</span>
            </div>
          </article>
          <article class="mini-moment">
            <div>
              <strong>Твой голос</strong>
              <span>самое главное наше “всё будет хорошо”</span>
            </div>
          </article>
        </div>
      </div>
    </section>

    <section class="section">
      <div class="letter reveal">
        <div class="letter-art">
          <div class="flower" aria-hidden="true">
            <span class="petal"></span>
            <span class="petal"></span>
            <span class="petal"></span>
            <span class="petal"></span>
            <span class="petal"></span>
            <span class="petal"></span>
          </div>
        </div>

        <div class="letter-core">
          <div class="kicker">наше главное письмо</div>
          <div class="letter-text" id="letterText"></div>
          <div class="letter-sign">— твои самые любящие люди</div>
        </div>
      </div>
    </section>

    <section class="finale reveal" id="wish">
      <div class="finale-card">
        <div class="kicker">пусть всё, о чём мечтаешь, сбудется</div>
        <h2>Загадай самое красивое желание</h2>
        <p>
          Закрой глаза на секунду, представь своё самое доброе желание —
          и пусть оно обязательно найдёт тебя.
        </p>
        <button class="magnetic" id="wishButton">Задуть свечи ✨</button>
      </div>
    </section>
  </main>

  <script>
    const cursor = document.querySelector(".cursor");
    const dot = document.querySelector(".cursor-dot");

    let mouseX = 0;
    let mouseY = 0;
    let cursorX = 0;
    let cursorY = 0;

    if (window.matchMedia("(pointer:fine)").matches) {
      window.addEventListener("mousemove", (event) => {
        mouseX = event.clientX;
        mouseY = event.clientY;
        dot.style.transform =
          `translate(${mouseX - 2.5}px, ${mouseY - 2.5}px)`;
      });

      function animateCursor() {
        cursorX += (mouseX - cursorX) * .16;
        cursorY += (mouseY - cursorY) * .16;
        cursor.style.transform =
          `translate(${cursorX - 18}px, ${cursorY - 18}px)`;
        requestAnimationFrame(animateCursor);
      }
      animateCursor();

      document.querySelectorAll("a, button, .card, .mini-moment").forEach((el) => {
        el.addEventListener("mouseenter", () => cursor.classList.add("active"));
        el.addEventListener("mouseleave", () => cursor.classList.remove("active"));
      });
    }

    document.querySelectorAll(".magnetic").forEach((button) => {
      button.addEventListener("mousemove", (event) => {
        const rect = button.getBoundingClientRect();
        const x = event.clientX - rect.left - rect.width / 2;
        const y = event.clientY - rect.top - rect.height / 2;
        button.style.transform = `translate(${x * .12}px, ${y * .16}px)`;
      });

      button.addEventListener("mouseleave", () => {
        button.style.transform = "translate(0, 0)";
      });
    });

    document.querySelectorAll(".card:not(.flip-card)").forEach((card) => {
      card.addEventListener("mousemove", (event) => {
        if (window.innerWidth < 900) return;
        const rect = card.getBoundingClientRect();
        const x = (event.clientX - rect.left) / rect.width - .5;
        const y = (event.clientY - rect.top) / rect.height - .5;
        card.style.transform =
          `translateY(-5px) perspective(800px) rotateX(${-y * 4}deg) rotateY(${x * 4}deg)`;
      });

      card.addEventListener("mouseleave", () => {
        card.style.transform = "";
      });
    });

    document.querySelectorAll(".flip-card").forEach((card) => {
      card.addEventListener("click", () => card.classList.toggle("flipped"));
    });

    const revealObserver = new IntersectionObserver((entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          entry.target.classList.add("visible");
          revealObserver.unobserve(entry.target);
        }
      });
    }, { threshold: .12 });

    document.querySelectorAll(".reveal").forEach((el, index) => {
      el.style.transitionDelay = `${Math.min(index % 5, 4) * 70}ms`;
      revealObserver.observe(el);
    });

    const letterText =
      "Мама, спасибо тебе за твою нежность, терпение и бесконечную любовь. " +
      "Ты научила нас видеть красоту в простых вещах и верить в себя даже тогда, " +
      "когда всё кажется непростым. Пусть вокруг тебя всегда будет столько же тепла, " +
      "сколько ты даришь другим.";

    const letterElement = document.querySelector("#letterText");
    let letterStarted = false;

    const letterObserver = new IntersectionObserver((entries) => {
      if (entries[0].isIntersecting && !letterStarted) {
        letterStarted = true;
        typeLetter();
      }
    }, { threshold: .35 });

    letterObserver.observe(letterElement);

    let letterIndex = 0;
    function typeLetter() {
      if (letterIndex < letterText.length) {
        letterElement.textContent += letterText.charAt(letterIndex);
        letterIndex++;
        setTimeout(typeLetter, 22);
      }
    }

    const wishButton = document.querySelector("#wishButton");

    wishButton.addEventListener("click", () => {
      wishButton.classList.add("done");
      wishButton.textContent = "Желание отправлено 💗";

      for (let i = 0; i < 48; i++) {
        const petal = document.createElement("span");
        petal.className = "petal-particle";

        const colors = ["#f2b7a6", "#dcc8df", "#f1d0a7", "#e8aaa0", "#fff4df"];
        petal.style.background = colors[Math.floor(Math.random() * colors.length)];
        petal.style.width = `${8 + Math.random() * 10}px`;
        petal.style.height = `${12 + Math.random() * 14}px`;

        document.body.appendChild(petal);

        const x = (Math.random() - .5) * 520;
        const y = -(180 + Math.random() * 500);
        const rotation = Math.random() * 900 - 450;
        const duration = 1300 + Math.random() * 1500;

        const animation = petal.animate([
          {
            transform: "translate(-50%, 0) rotate(0deg)",
            opacity: 1
          },
          {
            transform: `translate(calc(-50% + ${x}px), ${y}px) rotate(${rotation}deg)`,
            opacity: 0
          }
        ], {
          duration,
          easing: "cubic-bezier(.18,.61,.34,1)",
          fill: "forwards"
        });

        animation.finished.then(() => petal.remove());
      }
    });
  </script>
</body>
</html>
