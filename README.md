[Uploading index.html.html…]()
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Правильный уход за зубами — залог здоровья всего организма</title>
<style>
  :root{
    --blue:#1e5fa8; --blue2:#2e86de; --cyan:#0aa7c4; --mint:#12b886;
    --dark:#0b2a4a; --light:#f2f9ff; --white:#ffffff; --accent:#ffb703;
  }
  *{margin:0;padding:0;box-sizing:border-box}
  html{scroll-behavior:smooth}
  body{font-family:'Segoe UI',Arial,sans-serif;background:var(--light);color:#123;line-height:1.75}

  /* ПРЕЛОАДЕР */
  #loader{position:fixed;inset:0;background:linear-gradient(135deg,#0b2a4a,#1e5fa8);display:flex;
    flex-direction:column;align-items:center;justify-content:center;z-index:9999;transition:opacity .8s}
  #loader .tooth{font-size:120px;animation:pulse 1.1s infinite}
  #loader p{color:#fff;font-size:30px;margin-top:24px;letter-spacing:2px}
  @keyframes pulse{0%,100%{transform:scale(1)}50%{transform:scale(1.25)}}

  /* МЕНЮ */
  nav{position:fixed;top:0;left:0;right:0;background:rgba(11,42,74,.94);backdrop-filter:blur(8px);
    z-index:1000;box-shadow:0 4px 18px rgba(0,0,0,.25)}
  nav ul{list-style:none;display:flex;justify-content:center;flex-wrap:wrap;padding:14px 8px;gap:6px}
  nav a{color:#fff;text-decoration:none;font-size:22px;font-weight:600;padding:8px 18px;border-radius:30px;
    transition:all .3s}
  nav a:hover{background:var(--cyan);transform:translateY(-2px)}

  /* HERO */
  header{min-height:100vh;background:linear-gradient(135deg,#0b2a4a 0%,#1e5fa8 55%,#0aa7c4 100%);
    display:flex;align-items:center;justify-content:center;text-align:center;padding:120px 20px 60px;
    position:relative;overflow:hidden}
  .bubble{position:absolute;border-radius:50%;background:rgba(255,255,255,.08);animation:float linear infinite}
  @keyframes float{from{transform:translateY(110vh)}to{transform:translateY(-20vh)}}
  .hero-inner{position:relative;z-index:2;animation:heroIn 1.4s ease}
  @keyframes heroIn{from{opacity:0;transform:translateY(60px)}to{opacity:1;transform:translateY(0)}}
  .hero-tooth{font-size:130px;display:inline-block;animation:bob 3s ease-in-out infinite}
  @keyframes bob{0%,100%{transform:translateY(0) rotate(-4deg)}50%{transform:translateY(-26px) rotate(4deg)}}
  h1{font-size:clamp(44px,7vw,84px);color:#fff;font-weight:900;margin:24px 0;text-shadow:0 6px 30px rgba(0,0,0,.4)}
  .hero-sub{font-size:32px;color:#cfe8ff;max-width:1000px;margin:0 auto 20px}
  .hero-author{font-size:26px;color:#fff;background:rgba(255,255,255,.14);display:inline-block;
    padding:14px 34px;border-radius:40px;border:2px solid rgba(255,255,255,.35)}
  .hypo{font-size:27px;color:var(--accent);margin-top:26px;font-weight:700}
  .scroll-cue{position:absolute;bottom:26px;left:50%;transform:translateX(-50%);color:#fff;
    font-size:24px;animation:down 1.6s infinite;z-index:2}
  @keyframes down{0%,100%{transform:translate(-50%,0)}50%{transform:translate(-50%,14px)}}

  /* СЕКЦИИ */
  section{padding:90px 24px;max-width:1250px;margin:0 auto}
  h2{font-size:clamp(38px,5vw,58px);color:var(--dark);text-align:center;margin-bottom:16px;font-weight:900;position:relative}
  h2::after{content:'';display:block;width:130px;height:7px;border-radius:4px;margin:18px auto 0;
    background:linear-gradient(90deg,var(--blue2),var(--mint))}
  .lead{font-size:30px;max-width:1050px;margin:0 auto 34px;text-align:center;color:#22405e}
  p{font-size:27px;margin-bottom:22px}
  .card{background:#fff;border-radius:26px;padding:42px;box-shadow:0 12px 40px rgba(30,95,168,.13);
    margin:26px 0;transition:transform .35s,box-shadow .35s}
  .card:hover{transform:translateY(-8px);box-shadow:0 22px 55px rgba(30,95,168,.24)}
  .tagline{display:inline-block;background:linear-gradient(90deg,var(--blue2),var(--cyan));color:#fff;
    font-size:24px;font-weight:700;padding:10px 26px;border-radius:30px;margin-bottom:18px}
  b{color:var(--blue)}

  /* Слои зуба */
  .layers{display:flex;flex-wrap:wrap;gap:20px;justify-content:center;margin:34px 0}
  .layer-btn{font-size:26px;font-weight:700;padding:18px 34px;border:none;border-radius:40px;cursor:pointer;
    color:#fff;transition:transform .25s,box-shadow .25s}
  .layer-btn:hover{transform:scale(1.1);box-shadow:0 10px 26px rgba(0,0,0,.25)}
  .layer-btn.active{transform:scale(1.12);outline:5px solid var(--accent)}
  .lb1{background:#e9eef5;color:#334!important;border:3px solid #9fb3c8}
  .lb2{background:#f3d9a4;color:#5a4218!important;border:3px solid #c9a25f}
  .lb3{background:#e0457b}
  .lb4{background:#8d6e63}
  #layer-info{min-height:120px;background:#eef7ff;border-left:10px solid var(--blue2);border-radius:0 22px 22px 0;
    padding:30px 34px;font-size:27px;animation:fadeIn .5s}
  @keyframes fadeIn{from{opacity:0;transform:translateX(-24px)}to{opacity:1;transform:none}}

  /* Типы зубов */
  .grid3{display:grid;grid-template-columns:repeat(auto-fit,minmax(300px,1fr));gap:26px}
  .mini{background:#fff;border-radius:24px;padding:34px;text-align:center;box-shadow:0 10px 30px rgba(30,95,168,.12);
    transition:transform .3s;cursor:default}
  .mini:hover{transform:translateY(-10px) scale(1.02)}
  .mini .emo{font-size:70px;margin-bottom:10px}
  .mini h3{font-size:30px;color:var(--blue);margin-bottom:12px}
  .mini p{font-size:24px}

  /* Стадии кариеса */
  .stages{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:24px;margin:30px 0}
  .stage{background:#fff;border-radius:22px;padding:30px;position:relative;overflow:hidden;
    box-shadow:0 10px 30px rgba(30,95,168,.12)}
  .stage .num{width:64px;height:64px;border-radius:50%;background:linear-gradient(135deg,var(--blue2),var(--cyan));
    color:#fff;font-size:32px;font-weight:900;display:flex;align-items:center;justify-content:center;margin-bottom:16px}
  .stage h4{font-size:28px;color:var(--dark);margin-bottom:10px}
  .stage p{font-size:23px}
  .bar{height:14px;border-radius:8px;background:#e3edf6;margin-top:16px;overflow:hidden}
  .bar i{display:block;height:100%;width:0;border-radius:8px;transition:width 1.6s ease}
  .stage:hover .bar i{width:100%!important}

  .two{display:grid;grid-template-columns:repeat(auto-fit,minmax(320px,1fr));gap:26px}
  .warn{background:#fff3f0;border-left:10px solid #e0523f}
  .ok{background:#eefaf3;border-left:10px solid var(--mint)}
  .danger-title{color:#c0392b}

  /* Счётчики */
  .stats{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:26px;margin:40px 0}
  .stat{background:linear-gradient(135deg,#0b2a4a,#1e5fa8);border-radius:26px;padding:40px 26px;text-align:center;color:#fff}
  .stat .num{font-size:62px;font-weight:900;color:var(--accent)}
  .stat .lbl{font-size:24px;margin-top:10px}

  /* Памятка */
  .tips{display:grid;grid-template-columns:repeat(auto-fit,minmax(320px,1fr));gap:26px}
  .tip{background:#fff;border-radius:24px;padding:34px;box-shadow:0 10px 30px rgba(30,95,168,.12);
    transition:transform .3s,box-shadow .3s;position:relative}
  .tip:hover{transform:translateY(-8px) rotate(-1deg);box-shadow:0 18px 44px rgba(30,95,168,.22)}
  .tip h4{font-size:29px;color:var(--blue);margin:12px 0 10px}
  .tip p{font-size:24px}
  .tip .emo{font-size:58px}

  ul.checks{font-size:26px;padding-left:34px}
  ul.checks li{margin-bottom:14px}

  footer{background:var(--dark);color:#cfe8ff;text-align:center;padding:50px 20px;font-size:24px}

  /* Появление при скролле */
  .reveal{opacity:0;transform:translateY(50px);transition:opacity .9s ease,transform .9s ease}
  .reveal.show{opacity:1;transform:translateY(0)}

  /* Кнопка наверх */
  #top-btn{position:fixed;bottom:30px;right:30px;width:64px;height:64px;border-radius:50%;border:none;
    background:var(--blue2);color:#fff;font-size:30px;cursor:pointer;opacity:0;pointer-events:none;
    transition:opacity .4s;z-index:999;box-shadow:0 8px 22px rgba(0,0,0,.3)}
  #top-btn.on{opacity:1;pointer-events:auto}

  @media(max-width:700px){
    nav a{font-size:16px;padding:6px 10px}
    p{font-size:23px}.lead{font-size:25px}
    section{padding:64px 16px}
  }
</style>
</head>
<body>

<div id="loader">
  <div class="tooth">🦷</div>
  <p>ЗАГРУЗКА…</p>
</div>

<nav>
  <ul>
    <li><a href="#hero">Начало</a></li>
    <li><a href="#intro">Введение</a></li>
    <li><a href="#structure">Строение</a></li>
    <li><a href="#diseases">Заболевания</a></li>
    <li><a href="#danger">Последствия</a></li>
    <li><a href="#paste">Пасты</a></li>
    <li><a href="#stats">Цифры</a></li>
    <li><a href="#memo">Памятка</a></li>
  </ul>
</nav>

<header id="hero">
  <div class="bubble" style="width:70px;height:70px;left:8%;animation-duration:11s"></div>
  <div class="bubble" style="width:110px;height:110px;left:75%;animation-duration:14s"></div>
  <div class="bubble" style="width:45px;height:45px;left:50%;animation-duration:9s"></div>
  <div class="bubble" style="width:90px;height:90px;left:30%;animation-duration:16s"></div>
  <div class="hero-inner">
    <span class="hero-tooth">🦷</span>
    <h1>ПРАВИЛЬНЫЙ УХОД ЗА ЗУБАМИ —<br>ЗАЛОГ ЗДОРОВЬЯ ВСЕГО ОРГАНИЗМА</h1>
    <p class="hero-sub">Проектная работа ученицы 9 «Г» класса Кадыковой Серафимы.<br>
    Школа № 25, Владивосток. Руководитель: Бонч-Бруевич П. В.</p>
    <p class="hypo">Гипотеза: регулярный уход и правильная зубная паста сохраняют здоровье зубов ✨</p>
  </div>
  <div class="scroll-cue">▼ ПРОКРУТИТЕ ВНИЗ</div>
</header>

<section id="intro" class="reveal">
  <h2>Введение</h2>
  <p class="lead">Зубы человека — это жемчужины в жемчужнице улыбки.</p>
  <div class="card">
    <span class="tagline">Зачем это знать?</span>
    <p>Зубы придают лицу выразительность и уникальность: гладкая белизна эмали, ровные резцы,
    выразительные клыки и гармоничные моляры. Но кроме красоты, зубы выполняют огромное количество
    жизненно важных функций в нашем организме.</p>
    <p>Наш организм — одна большая взаимосвязанная система. Если какая-то её часть работает плохо,
    страдает всё целое. Нездоровые зубы отражаются на <b>пищеварительной</b>, <b>выделительной</b>
    и <b>кровеносной</b> системах. Поэтому так важно научиться правильно ухаживать за полостью рта.</p>
  </div>
  <div class="card">
    <span class="tagline">💡 Актуальность</span>
    <p>По данным ВОЗ, нелеченый кариес — <b>самое распространённое заболевание в мире</b>: им страдает
    почти 2,5 миллиарда человек. Значит, многие люди либо не знают правил ухода за зубами,
    либо не соблюдают их, не понимая последствий.</p>
  </div>
  <div class="card">
    <span class="tagline">🎯 Цель и задачи</span>
    <p><b>Проблема:</b> недостаток знаний о правильном уходе за полостью рта приводит к распространению
    заболеваний зубов и дёсен.</p>
    <p><b>Цель:</b> составить рекомендации по уходу и поддержанию здоровья зубов.</p>
    <p><b>Задачи:</b></p>
    <ul class="checks">
      <li>изучить строение зуба и заболевания зубов, их причины и последствия;</li>
      <li>сравнить профилактическую и лечебную зубные пасты;</li>
      <li>проанализировать данные о заболеваемости разных возрастных групп;</li>
      <li>разработать памятку по уходу за полостью рта.</li>
    </ul>
  </div>
</section>

<section id="structure" class="reveal">
  <h2>Строение зуба</h2>
  <p class="lead">Зуб состоит из трёх частей: <b>коронка</b> — видимая часть над десной,
  <b>шейка</b> — переходная зона под десной и <b>корень</b>, сидящий в ячейке челюстной кости — альвеоле.</p>
  <div class="card">
    <p>Кликните на слой зуба, чтобы узнать о нём подробнее 👇</p>
    <div class="layers">
      <button class="layer-btn lb1" data-layer="0">Эмаль</button>
      <button class="layer-btn lb2" data-layer="1">Дентин</button>
      <button class="layer-btn lb3" data-layer="2">Пульпа</button>
      <button class="layer-btn lb4" data-layer="3">Цемент</button>
    </div>
    <div id="layer-info">👆 Выберите слой зуба, и здесь появится его описание.</div>
  </div>
  <div class="card">
    <p>📅 <b>Развитие зубов.</b> Зачатки зубов формируются ещё внутриутробно. Первые зубы прорезываются
    в 6–8 месяцев, к 2 годам у ребёнка все 20 молочных зубов: 8 резцов, 4 клыка и 8 моляров.
    Смена на коренные начинается в 5–8 лет и заканчивается к 12–13 годам.</p>
    <p>У взрослого человека 28–32 зуба. Последними прорезываются зубы мудрости — обычно в 17–25 лет.
    Рекорд позднего прорезывания — в 94 года, он занесён в книгу рекордов Гиннеса!</p>
  </div>
  <div class="grid3">
    <div class="mini reveal"><div class="emo">😊</div><h3>Резцы</h3>
      <p>Долотообразная форма с острым краем. Откусывают пищу — не зря называются «резцами». Один корень.</p></div>
    <div class="mini reveal"><div class="emo">🧛</div><h3>Клыки</h3>
      <p>Конус с острой верхушкой. Разрывают и удерживают пищу. Один корень.</p></div>
    <div class="mini reveal"><div class="emo">🔨</div><h3>Премоляры и моляры</h3>
      <p>Самые большие зубы с буграми и фиссурами. Перетирают и пережёвывают пищу. У моляров — 3–4 корня.</p></div>
  </div>
</section>

<section id="diseases" class="reveal">
  <h2>Заболевания полости рта</h2>
  <p class="lead">Во рту живут бактерии — это нормально. Но вместе с сахаром из пищи они образуют
  кислоту, которая растворяет эмаль. Так начинается кариес.</p>

  <h3 style="font-size:36px;color:var(--dark);text-align:center;margin:40px 0 10px">Стадии кариеса</h3>
  <div class="stages">
    <div class="stage reveal"><div class="num">1</div><h4>Пятно</h4>
      <p>Маленькое тёмное или белое пятнышко. Лучший момент для лечения: можно обойтись
      реминерализацией без сверления!</p>
      <div class="bar"><i style="background:#12b886" data-w="25%"></i></div></div>
    <div class="stage reveal"><div class="num">2</div><h4>Поверхностный</h4>
      <p>Затрагивает эмаль. Появляется шероховатость, зуб реагирует на горячее, холодное,
      кислое и сладкое.</p>
      <div class="bar"><i style="background:#f4a325" data-w="50%"></i></div></div>
    <div class="stage reveal"><div class="num">3</div><h4>Средний</h4>
      <p>Поражается дентин. Возникают болезненные ощущения при еде и сами по себе.</p>
      <div class="bar"><i style="background:#f0654a" data-w="75%"></i></div></div>
    <div class="stage reveal"><div class="num">4</div><h4>Глубокий</h4>
      <p>Если не посетить стоматолога, кариес доходит до пульпы — возникает пульпит.</p>
      <div class="bar"><i style="background:#c0392b" data-w="100%"></i></div></div>
  </div>

  <div class="two">
    <div class="card warn reveal">
      <h3 class="danger-title" style="font-size:32px">🔥 Пульпит</h3>
      <p>Воспаление пульпы из-за проникновения бактерий. Сопровождается очень сильной болью.
      Врач вынужден депульпировать зуб. Без лечения воспаление выходит за пределы зуба —
      на верхушке корня образуется мешочек с гноем, который называется <b>киста</b>.</p>
    </div>
    <div class="card warn reveal">
      <h3 class="danger-title" style="font-size:32px">🩸 Пародонтоз</h3>
      <p>Поражает ткани, окружающие и поддерживающие зубы: кровоточивость и отёк дёсен (гингивит),
      боль, неприятный запах. В тяжёлой форме десна отслаивается от зуба, зубы расшатываются
      и выпадают. Факторы риска — плохая гигиена и курение.</p>
    </div>
  </div>
</section>

<section id="danger" class="reveal">
  <h2>Чем опасны больные зубы для организма</h2>
  <p class="lead">Зубы — не только про улыбку. От их состояния зависит работа целых систем органов.</p>
  <div class="grid3">
    <div class="mini reveal"><div class="emo">🍽️</div><h3>ЖКТ</h3>
      <p>Плохо пережёванная пища плохо усваивается: гастрит, язва, изжога, нарушение стула, колит.</p></div>
    <div class="mini reveal"><div class="emo">❤️</div><h3>Сердце</h3>
      <p>Бактерии из больных зубов попадают в кровоток, воспаляются стенки сосудов,
      растёт риск инфаркта, тромбов и повышения давления.</p></div>
    <div class="mini reveal"><div class="emo">🤒</div><h3>Иммунитет</h3>
      <p>Организм тратит все силы на очаг инфекции и становится уязвим к ангинам и простудам.</p></div>
    <div class="mini reveal"><div class="emo">🫁</div><h3>Лёгкие</h3>
      <p>Бактерии изо рта попадают в дыхательные пути и могут вызвать пневмонию —
      особенно опасно для пожилых людей.</p></div>
  </div>
</section>

<section id="paste" class="reveal">
  <h2>Зубные пасты: какую выбрать?</h2>
  <p class="lead">Выделяют два вида паст. Разница между ними — принципиальная.</p>
  <div class="two">
    <div class="card reveal">
      <h3 style="font-size:32px;color:#7a8a99">🧴 Гигиенические</h3>
      <ul class="checks">
        <li>Только абразивы и связующие вещества</li>
        <li>Нет фторидов и активных компонентов</li>
        <li>Не защищают от кариеса, не укрепляют эмаль</li>
        <li>Убирают налёт и освежают дыхание</li>
        <li>Примеры: «Колгейт», «Лакалют», «Блендамед»</li>
      </ul>
    </div>
    <div class="card ok reveal">
      <h3 style="font-size:32px;color:var(--mint)">💪 Лечебно-профилактические</h3>
      <ul class="checks">
        <li>Антисептическое действие</li>
        <li>Противовоспалительный эффект</li>
        <li>Подходят для ежедневной чистки</li>
        <li>Профилактика кариеса, гингивита, пародонтита</li>
        <li>Примеры: «Семейная», «Жемчуг», «Хвойная»</li>
      </ul>
    </div>
  </div>
  <div class="card">
    <p>🧑‍⚕️ При чувствительных зубах или воспалении дёсен лучше проконсультироваться
    со стоматологом — он подберёт пасту под вашу ситуацию.</p>
  </div>
</section>

<section id="stats" class="reveal">
  <h2>Заболевания в цифрах</h2>
  <p class="lead">По данным ВОЗ, состояние полости рта сильно различается по возрастным группам.</p>
  <div class="stats">
    <div class="stat reveal"><div class="num" data-target="2500000000">0</div>
      <div class="lbl">человек в мире страдают нелеченым кариесом</div></div>
    <div class="stat reveal"><div class="num" data-target="90" data-suffix="%">0</div>
      <div class="lbl">детей 5 лет могут иметь кариес временных зубов</div></div>
    <div class="stat reveal"><div class="num" data-target="19" data-suffix="%">0</div>
      <div class="lbl">взрослых 35–44 лет страдают тяжёлым пародонтитом</div></div>
    <div class="stat reveal"><div class="num" data-target="1000000000" data-compact="1">0</div>
      <div class="lbl">случаев тяжёлых заболеваний пародонта в мире</div></div>
  </div>
  <div class="card">
    <p><b>Факторы риска:</b> плохая гигиена полости рта, избыток сахара, курение,
    недостаточный доступ к стоматологической помощи.</p>
    <p><b>Профилактика:</b> чистка дважды в день, зубная нить и ирригатор, сбалансированное питание,
    ограничение сахара, регулярные визиты к стоматологу.</p>
  </div>
</section>

<section id="memo" class="reveal">
  <h2>Памятка по уходу за полостью рта</h2>
  <p class="lead">Продукт проекта — памятка, которая помогает сохранить зубы здоровыми.</p>
  <div class="tips">
    <div class="tip reveal"><div class="emo">🪥</div><h4>Чистка 2 раза в день</h4>
      <p>Утром и вечером, не менее 2 минут. Держите щётку под углом 45° к десне.</p></div>
    <div class="tip reveal"><div class="emo">🧵</div><h4>Зубная нить и ирригатор</h4>
      <p>Чистите промежутки между зубами — щётка туда не достаёт.</p></div>
    <div class="tip reveal"><div class="emo">🍬</div><h4>Меньше сахара</h4>
      <p>Бактерии питаются углеводами и выделяют кислоту, разрушающую эмаль.</p></div>
    <div class="tip reveal"><div class="emo">🦷</div><h4>Правильная паста</h4>
      <p>Выбирайте лечебно-профилактическую пасту под свои зубы и дёсны.</p></div>
    <div class="tip reveal"><div class="emo">👨‍⚕️</div><h4>Стоматолог 2 раза в год</h4>
      <p>Кариес на стадии пятна лечится без сверления — не тяните до боли.</p></div>
    <div class="tip reveal"><div class="emo">🥗</div><h4>Здоровое питание</h4>
      <p>Овощи, фрукты и молочные продукты укрепляют эмаль минералами.</p></div>
  </div>
</section>

<section id="conclusion" class="reveal">
  <h2>Заключение</h2>
  <div class="card">
    <p>Ежедневная чистка зубов держит бактерии под контролем. Без ухода бактерии объединяются
    с сахаром из пищи, образуя кислоты, которые вызывают кариес, болезни дёсен, пульпит и кисты —
    а инфекции могут распространяться на другие части тела.</p>
    <p><b>Цель проекта достигнута:</b> составлены рекомендации по уходу за зубами. Все задачи выполнены,
    гипотеза подтвердилась: правильный и регулярный уход, подходящая паста и гигиенические правила
    действительно сохраняют здоровье зубов и предотвращают заболевания.</p>
    <p style="text-align:center;font-size:32px">Улыбайтесь смело — и берегите свои «жемчужины»! 😁✨</p>
  </div>
</section>

<footer>
  Проект «Правильный уход за зубами — залог здоровья всего организма» • Кадыкова Серафима, 9 «Г» • Школа № 25, Владивосток • 2027
</footer>

<button id="top-btn" onclick="window.scrollTo({top:0,behavior:'smooth'})">↑</button>

<script>
// Прелоадер
window.addEventListener('load', function(){
  setTimeout(function(){
    var l = document.getElementById('loader');
    l.style.opacity = 0;
    setTimeout(function(){ l.style.display = 'none'; }, 800);
  }, 1200);
});

// Пузырьки на первом экране
(function(){
  var header = document.querySelector('header');
  for(var i=0;i<6;i++){
    var b = document.createElement('div');
    b.className = 'bubble';
    var s = 30 + Math.random()*90;
    b.style.width = s+'px'; b.style.height = s+'px';
    b.style.left = (Math.random()*95)+'%';
    b.style.animationDuration = (9+Math.random()*12)+'s';
    b.style.animationDelay = (-Math.random()*12)+'s';
    header.appendChild(b);
  }
})();

// Слои зуба
var layers = [
  '<b>Эмаль</b> — самая твёрдая ткань человеческого организма, по прочности сравнима с кварцем. Покрывает коронку зуба, выполняет защитную функцию: служит барьером для микробов и блокирует температурные перепады.',
  '<b>Дентин</b> — составляет большую часть зуба. Ткань рыхлая, но достаточно твёрдая, пронизана трубочками, по которым к эмали доставляются минеральные вещества. Защищает пульпу от микробов и уберегает зуб от перегрузок.',
  '<b>Пульпа</b> — «сердце» зуба: мягкая соединительная ткань с кровеносными сосудами и нервами. Питает зуб, сигналит болью, если начался кариес, и участвует в образовании дентина.',
  '<b>Цемент</b> — вещество, обволакивающее корень зуба. Плотно удерживает зуб в кости и защищает корень.'
];
document.querySelectorAll('.layer-btn').forEach(function(btn){
  btn.addEventListener('click', function(){
    document.querySelectorAll('.layer-btn').forEach(function(b){b.classList.remove('active')});
    btn.classList.add('active');
    var info = document.getElementById('layer-info');
    info.innerHTML = layers[btn.dataset.layer];
    info.style.animation = 'none'; void info.offsetWidth; info.style.animation = 'fadeIn .5s';
  });
});

// Появление секций и счётчики
var counted = false;
function animateCount(el){
  var target = +el.dataset.target, suffix = el.dataset.suffix || '', compact = el.dataset.compact;
  var start = performance.now(), dur = 2200;
  function step(t){
    var p = Math.min((t - start)/dur, 1);
    p = 1 - Math.pow(1-p, 3);
    var val = Math.floor(target * p);
    var text;
    if(compact){ text = (val/1e9).toFixed(1).replace('.',',') + ' млрд'; }
    else{ text = val.toLocaleString('ru-RU') + suffix; }
    el.textContent = text;
    if(p < 1) requestAnimationFrame(step);
  }
  requestAnimationFrame(step);
}
window.addEventListener('scroll', function(){
  document.querySelectorAll('.reveal').forEach(function(el){
    var r = el.getBoundingClientRect();
    if(r.top < window.innerHeight - 60){ el.classList.add('show');
      el.querySelectorAll('.bar i').forEach(function(b){ if(!b.dataset.done){ b.style.width = b.dataset.w; b.dataset.done = 1; }});
      el.querySelectorAll('.num').forEach(function(n){ if(!n.dataset.done){ n.dataset.done = 1; animateCount(n); }});
    }
  });
  document.getElementById('top-btn').classList.toggle('on', window.scrollY > 500);
});
window.dispatchEvent(new Event('scroll'));
</script>
</body>
</html>
