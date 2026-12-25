<!DOCTYPE html>
<html lang="ru" data-theme="dark">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GH://PAGES OS — свой сайт на GitHub за 15 минут</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Handjet:wght@400;700;900&family=IBM+Plex+Mono:wght@400;600;700&display=swap" rel="stylesheet">
<style>
/* ============ ТЕМЫ ============ */
:root, :root[data-theme="dark"]{
  --bg:#060a0d; --bg2:#0a1115; --panel:#0e171d; --panel2:#13232b;
  --ink:#cfe9d6; --dim:#7d968f;
  --acc:#41ff86; --acc2:#54d9ff; --pink:#ff6ad5;
  --ok:#41ff86; --err:#ff6b6b; --warn:#ffb454;
  --line:#22463a; --shadow:#000; --bar:#0c3d2a; --bar-ink:#d7ffe6;
  --scan:rgba(0,0,0,.20); --glow:0 0 10px rgba(65,255,134,.35);
  --live:#12331f; --live-ink:#8affb0;
}
:root[data-theme="light"]{
  --bg:#e8e1c6; --bg2:#ded5b4; --panel:#f6efda; --panel2:#ece2c2;
  --ink:#241f12; --dim:#6d6248;
  --acc:#0f7a3d; --acc2:#17618f; --pink:#b3471e;
  --ok:#0f7a3d; --err:#b03a2e; --warn:#a15c00;
  --line:#a99a6f; --shadow:rgba(70,55,20,.45); --bar:#2e6b45; --bar-ink:#f4ecd4;
  --scan:rgba(80,60,20,.06); --glow:none;
  --live:#d9ecd2; --live-ink:#144d2a;
}
/* ============ БАЗА ============ */
*{box-sizing:border-box; margin:0; padding:0}
html{scrollbar-color:var(--acc) var(--bg2)}
body{
  background:var(--bg); color:var(--ink);
  font-family:'IBM Plex Mono','Courier New',monospace; font-size:16px; line-height:1.55;
  min-height:100vh; transition:background .35s,color .35s;
}
h1,h2,h3,.disp{font-family:'Handjet','Courier New',monospace; text-transform:uppercase; letter-spacing:.04em}
::selection{background:var(--acc); color:var(--bg)}
/* сканлайны CRT */
body::after{content:""; position:fixed; inset:0; pointer-events:none; z-index:60;
  background:repeating-linear-gradient(0deg,var(--scan) 0 1px,transparent 1px 3px);}
:root[data-theme="dark"] body::before{content:""; position:fixed; inset:0; pointer-events:none; z-index:59;
  background:radial-gradient(ellipse at center,transparent 55%,rgba(0,0,0,.55) 100%);
  animation:flick 4s infinite;}
@keyframes flick{0%,100%{opacity:.9}50%{opacity:1}92%{opacity:.75}}
/* ============ ХЭДЕР / ФУТЕР ============ */
.hud{position:sticky; top:0; z-index:40; display:flex; align-items:center; gap:14px;
  padding:10px 18px; background:var(--bg2); border-bottom:3px solid var(--acc);}
.hud .logo{font-family:'Handjet'; font-weight:900; font-size:24px; color:var(--acc); text-shadow:var(--glow); white-space:nowrap}
.hud .logo b{color:var(--ink)}
.hud .sp{flex:1}
.counter{font-size:13px; color:var(--dim); letter-spacing:.12em; white-space:nowrap}
.btn{cursor:pointer; font-family:'Handjet'; font-weight:700; font-size:19px; letter-spacing:.06em;
  color:var(--ink); background:var(--panel2); border:3px solid var(--ink); padding:5px 16px;
  box-shadow:4px 4px 0 var(--shadow); transition:transform .08s;}
.btn:hover{color:var(--acc)}
.btn:active{transform:translate(3px,3px); box-shadow:1px 1px 0 var(--shadow)}
.btn.on{background:var(--acc); color:var(--bg); border-color:var(--acc)}
.foot{position:sticky; bottom:0; z-index:40; background:var(--bg2); border-top:3px solid var(--acc);
  padding:10px 18px 14px; display:flex; flex-direction:column; gap:8px; align-items:center}
.progress{width:100%; height:8px; background:var(--panel2); border:2px solid var(--line)}
.progress i{display:block; height:100%; background:var(--acc); width:0; transition:width .4s steps(12)}
.navrow{display:flex; align-items:center; gap:16px; flex-wrap:wrap; justify-content:center}
.dots{display:flex; gap:7px; flex-wrap:wrap; justify-content:center}
.dot{width:15px; height:15px; border:2px solid var(--ink); background:transparent; cursor:pointer; padding:0}
.dot.active{background:var(--acc); box-shadow:var(--glow)}
.hint{color:var(--dim); font-size:12px; letter-spacing:.1em}
/* ============ СЛАЙДЫ ============ */
main{max-width:1080px; margin:0 auto; padding:26px 20px 30px}
.slide{display:none}
.slide.active{display:block; animation:pop .4s ease-out}
@keyframes pop{from{opacity:0; transform:translateY(14px)}to{opacity:1; transform:none}}
.kicker{color:var(--pink); font-size:13px; letter-spacing:.35em; margin-bottom:6px}
.slide h2{font-size:clamp(34px,5vw,54px); font-weight:900; line-height:1.02; color:var(--acc); text-shadow:3px 3px 0 var(--shadow), var(--glow); margin-bottom:4px}
.slide .sub{color:var(--dim); margin-bottom:22px; font-size:15px}
.cols{display:grid; gap:18px}
@media(min-width:860px){.c2{grid-template-columns:1fr 1fr}.c21{grid-template-columns:1.15fr .85fr}.c12{grid-template-columns:.85fr 1.15fr}}
p,li{margin-bottom:8px}
ul{list-style:none}
ul li::before{content:"▸ "; color:var(--acc); font-weight:bold}
ul.x li::before{content:"✕ "; color:var(--err)}
ul.g li::before{content:"✔ "; color:var(--ok)}
b{color:var(--acc2)} .hl{color:var(--warn); font-weight:bold} .bad{color:var(--err); font-weight:bold} .good{color:var(--ok); font-weight:bold}
kbd{border:2px solid var(--line); border-bottom-width:4px; padding:0 7px; font-size:12px; background:var(--panel2); border-radius:2px}
.tag{display:inline-block; border:2px solid var(--acc); color:var(--acc); padding:1px 9px; font-size:12px; letter-spacing:.15em; margin:2px 4px 2px 0}
/* ============ ОКНА / МОКИ ============ */
.win{border:3px solid var(--ink); background:var(--panel); box-shadow:6px 6px 0 var(--shadow); margin-bottom:16px}
.win-bar{display:flex; align-items:center; gap:10px; background:var(--bar); color:var(--bar-ink);
  padding:5px 12px; font-family:'Handjet'; font-weight:700; font-size:17px; letter-spacing:.05em; border-bottom:3px solid var(--ink)}
.win-bar .dots3 i{display:inline-block; width:10px; height:10px; margin-right:4px; border:2px solid var(--bar-ink); background:transparent}
.win-bar .dots3 i:first-child{background:var(--bar-ink)}
.win-body{padding:16px}
.mock{font-size:14px}
.mock-row{display:flex; align-items:center; gap:10px; flex-wrap:wrap; padding:7px 0; border-bottom:1px dashed var(--line)}
.mock-row:last-child{border-bottom:none}
.lbl{color:var(--dim); min-width:130px; font-size:13px}
.fake-input{background:var(--bg2); border:2px solid var(--line); color:var(--ink); padding:4px 10px; min-width:210px; font-family:inherit}
.fake-input.sel{border-color:var(--acc)}
.pill{border:2px solid var(--line); padding:3px 12px; background:var(--panel2)}
.radio{border:2px solid var(--line); padding:3px 10px; margin-right:6px}
.radio.on{border-color:var(--acc); color:var(--acc)}
.btn-g{display:inline-block; font-family:'Handjet'; font-weight:900; font-size:19px; letter-spacing:.05em;
  background:var(--live); color:var(--live-ink); border:3px solid var(--acc); padding:6px 16px; box-shadow:4px 4px 0 var(--shadow)}
.live{margin-top:12px; padding:9px 14px; border:2px solid var(--acc); background:var(--live); color:var(--live-ink); font-weight:bold}
.note{margin-top:10px; padding:10px 14px; border-left:6px solid var(--warn); background:var(--panel2); font-size:14px}
.note.red{border-left-color:var(--err)} .note.grn{border-left-color:var(--acc)}
.mono-sm{font-size:13px; color:var(--dim)}
/* терминал */
.term{background:#00000026; border:3px solid var(--line); padding:12px 14px; font-size:14px; color:var(--acc2)}
:root[data-theme="light"] .term{background:#fffdf0; color:#123}
.term .p{color:var(--acc); font-weight:bold}
/* дерево файлов */
.tree{font-size:15px; line-height:1.9}
.tree .d{color:var(--warn)} .tree .f{color:var(--ink)} .tree .key{color:var(--acc); font-weight:bold; border:2px dashed var(--acc); padding:0 6px}
/* таблицы */
table.dns{width:100%; border-collapse:collapse; font-size:13px}
.dns th,.dns td{border:2px solid var(--line); padding:5px 8px; text-align:left}
.dns th{background:var(--panel2); color:var(--acc); font-family:'Handjet'; font-size:16px; letter-spacing:.08em}
.dns tr.hl td{color:var(--acc); font-weight:bold}
/* карточки ошибок / списки */
.err-grid{display:grid; gap:14px}
@media(min-width:860px){.err-grid{grid-template-columns:1fr 1fr}}
.err{border:3px solid var(--line); background:var(--panel); padding:12px 14px; box-shadow:5px 5px 0 var(--shadow)}
.err h3{font-size:21px; color:var(--err); display:flex; gap:8px; align-items:center}
.err h3 .num{background:var(--err); color:var(--bg); font-size:15px; padding:0 8px; min-width:34px; text-align:center}
.err .fix{color:var(--ok); font-size:14px; margin-top:4px}
.pc h3{font-size:26px}
.pc.plus{border-color:var(--ok)} .pc.plus h3{color:var(--ok)}
.pc.minus{border-color:var(--err)} .pc.minus h3{color:var(--err)}
.mini{display:grid; gap:10px; grid-template-columns:repeat(auto-fit,minmax(210px,1fr))}
.mini .win-body{padding:12px}
.mini h3{font-size:20px; color:var(--acc); margin-bottom:6px}
/* заголовок-слайд 1 */
.title-center{text-align:center; padding-top:4vh}
.title-center h1{font-family:'Handjet'; font-weight:900; font-size:clamp(44px,8vw,96px); color:var(--acc);
  line-height:.95; text-shadow:5px 5px 0 var(--shadow), var(--glow); margin:14px 0}
.title-center h1 span{color:var(--ink)}
.blink{animation:bl 1s steps(2) infinite} @keyframes bl{50%{opacity:0}}
.cat{display:inline-block; color:var(--pink)}
/* чек-лист */
.check li{font-size:16px; padding:3px 0}
.check li input{width:19px; height:19px; margin-right:10px; accent-color:var(--acc)}
/* ============ BOOT ============ */
#boot{position:fixed; inset:0; z-index:100; background:var(--bg); display:flex; flex-direction:column;
  align-items:center; justify-content:center; gap:18px; text-align:center; transition:opacity .6s}
#boot.gone{opacity:0; pointer-events:none}
#boot .ascii{font-size:13px; color:var(--acc); white-space:pre; line-height:1.1; text-shadow:var(--glow)}
#boot .loadbar{width:320px; max-width:80vw; height:18px; border:3px solid var(--acc)}
#boot .loadbar i{display:block; height:100%; background:var(--acc); width:0; animation:load 2.2s steps(30) forwards}
@keyframes load{to{width:100%}}
#boot .press{margin-top:10px; font-family:'Handjet'; font-size:30px; color:var(--ink); letter-spacing:.2em}
#boot .sub2{color:var(--dim); font-size:13px}
@media(max-width:700px){ .lbl{min-width:100%} .hud .logo{font-size:19px} }
</style>
</head>
<body>

<!-- ================= BOOT SCREEN ================= -->
<div id="boot">
  <div class="ascii">┌──────────────────────────┐
│  ▓▓  GH://PAGES  OS  v1.0 │
│  static hosting · 0 ₽ ·88 │
└──────────────────────────┘</div>
  <div class="loadbar"><i></i></div>
  <div class="press">LOADING MANUAL<span class="blink">█</span></div>
  <button class="btn" id="startBtn">► PRESS START</button>
  <div class="sub2">Как правильно сделать свой сайт на GitHub Pages · лекция + гайд</div>
</div>

<!-- ================= HUD ================= -->
<header class="hud">
  <div class="logo">GH://<b>PAGES</b></div>
  <div class="sp"></div>
  <div class="counter" id="counter">SLIDE 01/15</div>
  <button class="btn" id="themeBtn" type="button">☀ LIGHT</button>
</header>

<main id="deck">

<!-- ===== SLIDE 1 — TITLE ===== -->
<section class="slide title-center active">
  <div class="kicker">RETRO MANUAL · UPDATED 2026</div>
  <h1>СВОЙ САЙТ<br>НА <span>GITHUB</span><br>PAGES</h1>
  <p class="sub" style="font-size:18px">за 15 минут · <span class="good">0 ₽/мес</span> · хостинг + HTTPS + домен <i>username.github.io</i> в комплекте</p>
  <svg class="cat" width="72" height="72" viewBox="0 0 16 16" fill="currentColor" aria-hidden="true">
    <path d="M3 1h2v2H3zM11 1h2v2h-2zM2 3h12v8H2zM2 11h2v2H2zM4 13h2v2H4zM6 11h4v2H6zM10 13h2v2h-2zM12 11h2v2h-2z"/>
    <rect x="5" y="6" width="2" height="2" fill="var(--bg)"/><rect x="9" y="6" width="2" height="2" fill="var(--bg)"/>
    <rect x="7" y="8" width="2" height="1" fill="var(--bg)"/>
  </svg>
  <p class="mono-sm" style="margin-top:18px">Листай стрелками <kbd>→</kbd> <kbd>←</kbd>, кнопками внизу или свайпом.<br>Тема: кнопка справа сверху. Погнали!</p>
</section>

<!-- ===== SLIDE 2 — ЧТО ЭТО ===== -->
<section class="slide">
  <div class="kicker">СЛАЙД 02 · РАЗМИНКА</div>
  <h2>Что такое GitHub Pages?</h2>
  <p class="sub">GitHub отдаёт статический контент прямо из репозитория: положил файлы — сайт опубликовался автоматически.</p>
  <div class="cols c2">
    <div class="win"><div class="win-bar"><span class="dots3"><i></i><i></i><i></i></span> USER SITE</div>
      <div class="win-body"><h3 style="color:var(--acc)">username.github.io</h3>
      <ul><li>Репозиторий обязан называться <b>в точности</b> как логин: <i>exolve/exolve.github.io</i></li>
      <li>Не более <b>одного</b> такого сайта на аккаунт</li>
      <li>Идеально для персонального портфолио/резюме</li></ul></div></div>
    <div class="win"><div class="win-bar"><span class="dots3"><i></i><i></i><i></i></span> PROJECT SITE</div>
      <div class="win-body"><h3 style="color:var(--acc)">username.github.io/имя-репо</h3>
      <ul><li>Любой публичный репозиторий, любое имя (строчные буквы, без пробелов)</li>
      <li>Таких сайтов может быть <b>неограниченно</b></li>
      <li>Удобно для лендингов, документов проекта, игр на JS</li></ul></div></div>
  </div>
  <div class="note">⚠ Статический = <b>HTML, CSS, JS</b>. PHP, Node-бэкенд, базы данных на Pages <span class="bad">не работают</span>: сервер тут нет, файлы просто раздаются по HTTPS.</div>
</section>

<!-- ===== SLIDE 3 — ЧТО НУЖНО ===== -->
<section class="slide">
  <div class="kicker">СЛАЙД 03 · ПОДГОТОВКА</div>
  <h2>Что понадобится?</h2>
  <p class="sub">Спойлер: покупать хостинг и ставить git — не нужно.</p>
  <div class="cols c2">
    <div class="win"><div class="win-bar"><span class="dots3"><i></i><i></i><i></i></span> МИНИМУМ</div>
      <div class="win-body"><ul class="g">
        <li>Бесплатный аккаунт на <b>github.com</b> (подтвердите e-mail)</li>
        <li>Готовые файлы сайта: <span class="hl">index.html</span>, style.css, картинки</li>
        <li>Браузер — всё можно загрузить через веб-интерфейс, без командной строки</li>
      </ul></div></div>
    <div class="win"><div class="win-bar"><span class="dots3"><i></i><i></i><i></i></span> ПО ЖЕЛАНИЮ</div>
      <div class="win-body"><ul>
        <li>Git + редактор (VS Code) — удобнее обновлять сайт</li>
        <li>Свой домен (reg.ru, namesilo…) — для красоты, необязателен</li>
        <li>Готовый шаблон сайта с index.html в корне</li>
      </ul></div></div>
  </div>
  <div class="note grn">💾 Если кода нет — можно выбрать тему Jekyll прямо в настройках Pages и писать контент на Markdown. Про альтернативы — слайд 09.</div>
</section>

<!-- ===== SLIDE 4 — ШАГ 1 РЕПО ===== -->
<section class="slide">
  <div class="kicker">СЛАЙД 04 · ШАГ 1/4</div>
  <h2>Создаём репозиторий</h2>
  <p class="sub">Кнопка <b>“+” → New repository</b> (или зайдите на github.com/new).</p>
  <div class="cols c21">
    <div class="win"><div class="win-bar"><span class="dots3"><i></i><i></i><i></i></span> github.com — New repository</div>
      <div class="win-body mock">
        <div class="mock-row"><span class="lbl">Owner</span><span class="pill">exolve ▾</span></div>
        <div class="mock-row"><span class="lbl">Repository name</span>
          <span class="fake-input sel">my-first-site</span><span class="good">✓ name is available</span></div>
        <div class="mock-row"><span class="lbl">Description</span><span class="fake-input">Мой первый сайт</span></div>
        <div class="mock-row"><span class="lbl">Visibility</span><span class="radio on">◉ Public</span><span class="radio">○ Private</span></div>
        <div class="mock-row"><button class="btn-g" type="button">＋ Create repository</button></div>
      </div></div>
    <div>
      <ul>
        <li>Для сайта-визитки <b>username.github.io</b> — имя репо = ваш логин + <span class="hl">.github.io</span>, иначе сайт не откроется!</li>
        <li>Для проекта — любое имя: строчные буквы, дефисы вместо пробелов</li>
        <li>Ставьте <b>Public</b> (на бесплатном тарифе Pages работает только с публичными репо)</li>
        <li>«Add a README» — по желанию, на сайт не влияет</li>
      </ul>
      <div class="note red">🚫 <b>Ошибка №1 сразу:</b> репо назван <i>MySite</i> с заглавной/с пробелом, а ждут адрес <i>username.github.io</i>. GitHub чувствителен к правилам именования — 404 на старте.</div>
    </div>
  </div>
</section>

<!-- ===== SLIDE 5 — ШАГ 2 ФАЙЛЫ ===== -->
<section class="slide">
  <div class="kicker">СЛАЙД 05 · ШАГ 2/4</div>
  <h2>Загружаем файлы сайта</h2>
  <p class="sub">Главное правило: <span class="hl">index.html лежит в корне репозитория</span> и имя — строго в нижнем регистре.</p>
  <div class="cols c2">
    <div class="win"><div class="win-bar"><span class="dots3"><i></i><i></i><i></i></span> Структура проекта</div>
      <div class="win-body">
        <div class="tree">my-first-site/<br>
        ├─ <span class="key">index.html</span> &nbsp;← главная страница<br>
        ├─ <span class="d">css/</span> → <span class="f">style.css</span><br>
        ├─ <span class="d">js/</span> &nbsp;→ <span class="f">main.js</span><br>
        ├─ <span class="d">img/</span> → <span class="f">logo.png, photo.webp</span><br>
        └─ <span class="f">README.md</span> <span class="mono-sm">(не обязателен)</span></div>
        <div class="note grn">📁 В веб-интерфейсе: <b>Add file ▾ → Upload files</b> → перетащите папки → <b>Commit changes</b>. Файлы &gt;25 МБ так не загрузятся — используйте git.</div>
      </div></div>
    <div class="win"><div class="win-bar"><span class="dots3"><i></i><i></i><i></i></span> Альтернатива: через git</div>
      <div class="win-body">
        <div class="term">
          <span class="p">$</span> git init<br>
          <span class="p">$</span> git add .<br>
          <span class="p">$</span> git commit -m "первый деплой"<br>
          <span class="p">$</span> git branch -M main<br>
          <span class="p">$</span> git remote add origin https://github.com/exolve/my-first-site.git<br>
          <span class="p">$</span> git push -u origin main
        </div>
        <p class="mono-sm" style="margin-top:10px">Дальше любой <b>push</b> в ветку main автоматически пересобирает и обновляет сайт — это кайф.</p>
      </div></div>
  </div>
</section>

<!-- ===== SLIDE 6 — ШАГ 3 PAGES ===== -->
<section class="slide">
  <div class="kicker">СЛАЙД 06 · ШАГ 3/4</div>
  <h2>Включаем Pages</h2>
  <p class="sub">Settings → (левое меню) <b>Pages</b> → Build and deployment → <b>Deploy from a branch</b>.</p>
  <div class="cols c21">
    <div class="win"><div class="win-bar"><span class="dots3"><i></i><i></i><i></i></span> Repository → Settings → Pages</div>
      <div class="win-body mock">
        <div class="mock-row"><span class="pill side" style="opacity:.55">General</span><span class="pill" style="border-color:var(--acc);color:var(--acc)">Pages ✔</span><span class="pill" style="opacity:.55">Actions</span></div>
        <div class="mock-row"><span class="lbl">Source</span><span class="fake-input sel">Deploy from a branch ▾</span></div>
        <div class="mock-row"><span class="lbl">Branch</span><span class="fake-input sel">main ▾</span><span class="fake-input sel">/(root) ▾</span><button class="btn-g" type="button">Save</button></div>
        <div class="live">✔ Your site is live at https://exolve.github.io/my-first-site/</div>
      </div></div>
    <div>
      <ul>
        <li><b>Branch</b> — обычно <span class="hl">main</span>; <b>folder</b> — <span class="hl">/(root)</span>, либо <b>/docs</b>, если файлы сайта лежат в подпапке docs</li>
        <li>После Save сайт собирается 1–10 минут; там же появится статус «about 1 minute ago»</li>
        <li>Источник <b>GitHub Actions</b> выбирают генераторы (Hugo, Vite…) — см. слайд 09</li>
      </ul>
      <div class="note">🔎 Ничего не изменилось? Откройте вкладку <b>Actions</b> в репо: там видно сборку <i>pages-build-deployment</i> — зелёная галочка = успех.</div>
    </div>
  </div>
</section>

<!-- ===== SLIDE 7 — ШАГ 4 ПРОВЕРКА ===== -->
<section class="slide">
  <div class="kicker">СЛАЙД 07 · ШАГ 4/4</div>
  <h2>Открываем и проверяем</h2>
  <div class="cols c2">
    <div class="win"><div class="win-bar"><span class="dots3"><i></i><i></i><i></i></span> Браузер</div>
      <div class="win-body mock">
        <div class="mock-row"><span class="lbl">Адрес</span><span class="fake-input" style="min-width:340px">🔒 https://exolve.github.io/my-first-site/</span></div>
        <div class="mock-row" style="display:block">
          <div style="border:2px solid var(--line); padding:18px; text-align:center; background:var(--bg2)">
            <div class="disp" style="font-size:34px; color:var(--acc)">ПРИВЕТ, МИР!</div>
            <div class="mono-sm">мой сайт на GitHub Pages · 2026</div></div>
        </div>
        <div class="mock-row"><span class="lbl">Проверка</span><span class="good">✔ HTML подключен</span><span class="good">✔ CSS подключен</span><span class="bad" style="border:2px solid var(--err);padding:1px 8px">✕ 404 на картинках → путь неверный!</span></div>
      </div></div>
    <div>
      <ul>
        <li>Проверьте всё: ссылки, картинки, формы, мобильную версию (F12 → режим телефона)</li>
        <li><b>Ctrl+F5</b> — принудительно сбросить кэш, если показывает старую версию</li>
        <li>Ссылка на репо = ссылка на сайт. Портфолио готово, можно делиться</li>
      </ul>
      <div class="note grn">🎉 База готова. Дальше — кастомный домен, плюсы/минусы и грабли ошибок.</div>
    </div>
  </div>
</section>

<!-- ===== SLIDE 8 — ДОМЕН ===== -->
<section class="slide">
  <div class="kicker">СЛАЙД 08 · БОНУС-УРОВЕНЬ</div>
  <h2>Свой домен: exolve.ru</h2>
  <p class="sub">Купить домен → прописать 3 настройки. DNS обновляется до 24 часов.</p>
  <div class="cols c2">
    <div class="win"><div class="win-bar"><span class="dots3"><i></i><i></i><i></i></span> 1+3 · GitHub → Settings → Pages</div>
      <div class="win-body mock">
        <div class="mock-row"><span class="lbl">Custom domain</span><span class="fake-input sel">exolve.ru</span><button class="btn-g" type="button">Save</button></div>
        <div class="mock-row"><span class="lbl">→ GitHub создаст</span><span class="pill">файл CNAME в корне ветки</span></div>
        <div class="mock-row"><span class="lbl">Enforce HTTPS</span><span class="radio on">✔ включить</span><span class="mono-sm">(появится после выпуска сертификата, до 24 ч)</span></div>
      </div></div>
    <div class="win"><div class="win-bar"><span class="dots3"><i></i><i></i><i></i></span> 2 · DNS у регистратора</div>
      <div class="win-body mock">
        <table class="dns">
          <tr><th>Тип</th><th>Имя</th><th>Значение</th></tr>
          <tr><td>A</td><td>@</td><td>185.199.108.153</td></tr>
          <tr><td>A</td><td>@</td><td>185.199.109.153</td></tr>
          <tr><td>A</td><td>@</td><td>185.199.110.153</td></tr>
          <tr><td>A</td><td>@</td><td>185.199.111.153</td></tr>
          <tr class="hl"><td>CNAME</td><td>www</td><td>exolve.github.io</td></tr>
        </table>
      </div></div>
  </div>
  <div class="note red">⚠️ Порядок важен: сначала добавьте домен в настройках Pages, потом правьте DNS — иначе домен могут «подхватить» (takeover). В CNAME <b>не пишите имя репозитория</b> и лишнего /: значение — только <i>username.github.io</i>. Удалите «автозаписи» регистратора (парковку, переадресацию), иначе будет конфликт записей.</div>
</section>

<!-- ===== SLIDE 9 — АЛЬТЕРНАТИВЫ ===== -->
<section class="slide">
  <div class="kicker">СЛАЙД 09 · ПРОЙДЕНО ПРОЧЬ</div>
  <h2>Другие пути деплоя</h2>
  <div class="mini">
    <div class="win"><div class="win-bar"><span class="dots3"><i></i><i></i><i></i></span> JEKYLL</div><div class="win-body">
      <h3>Без кода</h3><p class="mono-sm">В Pages нажмите «Choose a theme» — GitHub сам соберёт сайт на Jekyll. Контент пишется на Markdown. Папки/файлы с <b>_, ., #</b> Jekyll игнорирует.</p></div></div>
    <div class="win"><div class="win-bar"><span class="dots3"><i></i><i></i><i></i></span> ACTIONS</div><div class="win-body">
      <h3>Генераторы</h3><p class="mono-sm">Hugo, Vite/Vue, React, Astro: собирайте сайт workflow'ом, Source = GitHub Actions. Лимит 10 сборок/час на этот способ не действует.</p></div></div>
    <div class="win"><div class="win-bar"><span class="dots3"><i></i><i></i><i></i></span> /docs ИЛИ gh-pages</div><div class="win-body">
      <h3>Код проекта рядом</h3><p class="mono-sm">Документацию держите в папке <b>/docs</b> той же ветки main и укажите её в Source — репо не засоряется сборкой.</p></div></div>
    <div class="win"><div class="win-bar"><span class="dots3"><i></i><i></i><i></i></span> ШАБЛОНЫ</div><div class="win-body">
      <h3>С чего начать</h3><p class="mono-sm">Вбейте в поиск GitHub «portfolio template github pages», нажмите <b>Use this template</b>. Правьте index.html и цвета в style.css.</p></div></div>
  </div>
  <div class="note">🧩 Для SPA (React/Vue без генерации статики) обязательно укажите базовый путь: Vite — <b>base:'/имя-репо/'</b>, Vue CLI — <b>publicPath</b>, Angular — <b>--base-href</b>. Без этого — белая страница и 404 на ресурсах.</div>
</section>

<!-- ===== SLIDE 10 — ПЛЮСЫ ===== -->
<section class="slide">
  <div class="kicker">СЛАЙД 10 · БАЛАНС</div>
  <h2>Плюсы «+</h2>
  <p class="sub">За что Pages любят разработчики и фрилансеры.</p>
  <div class="win pc plus"><div class="win-bar"><span class="dots3"><i></i><i></i><i></i></span> ADVANTAGES.LOG</div>
    <div class="win-body cols c2"><ul class="g">
      <li><b>Полностью бесплатно</b> для публичных репо: хостинг, SSL-сертификат и CDN-раздача уже включены</li>
      <li><b>Скорость запуска:</b> домен username.github.io выдаётся мгновенно, деплой — за минуты после push</li>
      <li><b>Гит как суперсила:</b> история изменений, откат любой версии, совместная работа, pull request'ы</li>
      <li><b>Автоматия:</b> обновление сайта = обычный коммит; можно прикрутить CI через Actions</li>
      <li><b>HTTPS из коробки</b> и Enforce HTTPS одной галочкой</li>
      <li><b>Свой домен</b> подключается без серверов, с авто-редиректом apex ↔ www</li>
      <li><b>Портфолио в одном месте:</b> код и сайт в одном репо — работодателю сразу видно всё</li>
      <li><b>Стабильно и надолго:</b> не нужно продлевать хостинг, сайт живёт пока жив репозиторий</li>
    </ul></div></div>
</section>

<!-- ===== SLIDE 11 — МИНУСЫ ===== -->
<section class="slide">
  <div class="kicker">СЛАЙД 11 · БАЛАНС</div>
  <h2>Минусы и лимиты «−»</h2>
  <div class="cols c2">
    <div class="win pc minus"><div class="win-bar"><span class="dots3"><i></i><i></i><i></i></span> DISADVANTAGES.LOG</div>
      <div class="win-body"><ul class="x">
        <li><b>Только статика:</b> нет PHP, бэкенда, баз данных; формы — лишь через сторонние сервисы</li>
        <li>Нельзя платные/коммерческие сайты: e-commerce и SaaS запрещены условиями GitHub</li>
        <li>Не для конфиденциальных данных (пароли, карты) и не для нагруженных сервисов</li>
        <li>Приватный репозиторий с сайтом — только на платном GitHub Pro</li>
        <li>SPA без пред-сборки плохо индексируется поисковиками</li>
        <li>Аналитика, e-mail на домене, бэкапы «в один клик» — не встроены</li>
      </ul></div></div>
    <div class="win"><div class="win-bar"><span class="dots3"><i></i><i></i><i></i></span> LIMITS.SYS · Free</div>
      <div class="win-body">
        <table class="dns">
          <tr><th>Ресурс</th><th>Лимит</th></tr>
          <tr><td>Размер опубликованного сайта</td><td class="hl">≤ 1 ГБ</td></tr>
          <tr><td>Исходный репозиторий</td><td>≈ 1 ГБ (рекоменд.)</td></tr>
          <tr><td>Трафик</td><td>100 ГБ/мес (soft)</td></tr>
          <tr><td>Сборки классиком</td><td>10/час (soft)</td></tr>
          <tr><td>Таймаут деплоя</td><td>10 минут</td></tr>
          <tr><td>Файл в репо</td><td>≤ 100 МБ</td></tr>
          <tr><td>User-сайтов на аккаунт</td><td>1 (+ проекты без лимита)</td></tr>
        </table>
        <p class="mono-sm">Превысили — сайт не «умирает» мгновенно: GitHub сначала пришлёт письмо с просьбой разгрузить серверы (CDN, releases, смена хостинга).</p>
      </div></div>
  </div>
</section>

<!-- ===== SLIDE 12 — ОШИБКИ 404 ===== -->
<section class="slide">
  <div class="kicker">СЛАЙД 12 · БОСС 1/2</div>
  <h2>Ошибки: сайт не открывается</h2>
  <p class="sub">Все «404 / белая страница» — вот их источники.</p>
  <div class="err-grid">
    <div class="err"><h3><span class="num">01</span>Нет index.html в корне</h3><p>Или он называется <i>Index.html / index.HTM / main.html</i> — регистр чувствителен! Или файл лежит в подпапке.</p><p class="fix">✔ index.html строго в корне публикуемой папки/ветки.</p></div>
    <div class="err"><h3><span class="num">02</span>Неверное имя user-репо</h3><p>Ждут <i>vasya.github.io</i>, а создали <i>MyPortfolio</i>.</p><p class="fix">✔ Переименуйте репо в <i>username.github.io</i> (Settings → Rename) либо используйте адрес проекта /repo.</p></div>
    <div class="err"><h3><span class="num">03</span>Не та ветка/папка в Source</h3><p>Публикуете main, а файлы закоммичены в gh-pages; или стоит /docs, а файлы в корне.</p><p class="fix">✔ Проверьте пару Branch+Folder в Settings → Pages.</p></div>
    <div class="err"><h3><span class="num">04</span>Приватный репо без Pro</h3><p>На Free приватный сайт → 404.</p><p class="fix">✔ Сделайте Public или оплатите Pro/отдельный статик-хостинг.</p></div>
    <div class="err"><h3><span class="num">05</span>Забывают push/commit</h3><p>Локально всё есть, на GitHub — пусто. Или залили, но «Commit changes» не нажали.</p><p class="fix">✔ git push / финальный коммит в веб-форме; дождитесь зелёной сборки в Actions.</p></div>
    <div class="err"><h3><span class="num">06</span>Домен: DNS не сошёлся</h3><p>CNAME указывает на <i>user.github.io/repo</i> (нельзя имя репо!), записи-дубли от регистратора, DNS ещё «разъезжается» (до 24 ч).</p><p class="fix">✔ CNAME → только <i>username.github.io</i>; A ×4 на IP Pages; удалите парковочные записи.</p></div>
  </div>
</section>

<!-- ===== SLIDE 13 — ОШИБКИ 2 ===== -->
<section class="slide">
  <div class="kicker">СЛАЙД 13 · БОСС 2/2</div>
  <h2>Ошибки: контент и безопасность</h2>
  <div class="err-grid">
    <div class="err"><h3><span class="num">07</span>Абсолютные пути</h3><p>Локально <i>/css/style.css</i> и <i>file:///C:/...</i> работают, на сервере — 404 (сайт живёт в /repo/).</p><p class="fix">✔ Всегда относительные пути: <b>./css/style.css</b>, <b>img/logo.png</b>.</p></div>
    <div class="err"><h3><span class="num">08</span>Не указан base у генератора</h3><p>React/Vue собираются с корнем «/» — на Pages ресурсы ищутся не там → белая страница.</p><p class="fix">✔ Vite: base:'/repo/', Vue: publicPath, Angular: --base-href. После домена — поправить заново.</p></div>
    <div class="err"><h3><span class="num">09</span>Jekyll съел файлы</h3><p>Папки _site, .hidden и т.п. исчезли: Jekyll их игнорирует по умолчанию.</p><p class="fix">✔ Не используете Jekyll — добавьте в корень пустой файл <b>.nojekyll</b> и пересоберите.</p></div>
    <div class="err"><h3><span class="num">10</span>Тяжёлые картинки</h3><p>Фото по 5–10 МБ: трафик 100 ГБ улетает, сайт грузится вечно.</p><p class="fix">✔ WebP/AVIF, размер ≤ 200–300 КБ, lazy-loading, сжатие.</p></div>
    <div class="err"><h3><span class="num">11</span>Секреты в коде</h3><p>Токены/API-ключи в репо публичны для интернета — навсегда в истории коммитов.</p><p class="fix">✔ Никогда не коммитить ключи; при утечке — отозвать и удалить из истории (filter-repo/BFG).</p></div>
    <div class="err"><h3><span class="num">12</span>Чужой контент и «мелочи»</h3><p>Картинки с чужих сайтов — риск DMCA-страйпа; нет favicon/og-тегов — ссылка безликая; не сбросили кэш после фикса (Ctrl+F5).</p><p class="fix">✔ Свои/свободные ассеты, meta-теги, sitemap + robots.txt.</p></div>
  </div>
</section>

<!-- ===== SLIDE 14 — ЧЕКЛИСТ ===== -->
<section class="slide">
  <div class="kicker">СЛАЙД 14 · ФИНАЛЬНЫЙ БОСС — ПРОВЕРЬ СЕБЯ</div>
  <h2>Чек-лист перед публикацией</h2>
  <div class="cols c2">
    <div class="win"><div class="win-bar"><span class="dots3"><i></i><i></i><i></i></span> CHECKLIST.TXT</div>
      <div class="win-body"><ul class="check">
        <li><input type="checkbox">index.html в корне, имя в нижнем регистре</li>
        <li><input type="checkbox">Репо Public (или есть Pro для приватного)</li>
        <li><input type="checkbox">Branch+folder в Pages совпадают с реальностью</li>
        <li><input type="checkbox">Все пути в коде относительные (./) </li>
        <li><input type="checkbox">Картинки сжаты (WebP), есть favicon</li>
        <li><input type="checkbox">Ссылки кликабельны, форм-обработчик внешний есть</li>
        <li><input type="checkbox">.nojekyll добавлен (если не Jekyll)</li>
        <li><input type="checkbox">В Actions сборка зелёная; сайт открыт с телефона</li>
        <li><input type="checkbox">Домен: сначала Pages-настройка, потом DNS, потом HTTPS</li>
        <li><input type="checkbox">В репо нет секретов, токенов и чужих ассетов</li>
      </ul></div></div>
    <div class="win"><div class="win-bar"><span class="dots3"><i></i><i></i><i></i></span> WHERE TO LOOK</div>
      <div class="win-body">
        <ul>
          <li><b>docs.github.com/pages</b> — официальный гайд: quickstart, лимиты, домены, траблшутинг 404</li>
          <li><b>exolve.ru/blog → guide-github-pages</b> — русскоязычный разбор со скриншотами</li>
          <li><b>github.com/orgs/community/discussions</b> — живые решения ошибок</li>
        </ul>
        <div class="note grn">🏁 Итог: GitHub Pages — лучший бесплатный старт для портфолио, резюме и статичных проектов. Не хватает динамики — генератор + Actions или другой хостинг, а домен уже ваш!</div>
      </div></div>
  </div>
</section>

<!-- ===== SLIDE 15 — КОНЕЦ ===== -->
<section class="slide title-center">
  <div class="kicker">СЛАЙД 15 · ТИТРЫ</div>
  <h1 style="font-size:clamp(40px,7vw,84px)">GAME<span style="color:var(--acc)"> OVER?</span><br>NO — <span class="hl">GG!</span></h1>
  <p class="sub" style="font-size:17px">Ваш сайт на <b>username.github.io</b> уже должен быть жив.<br>Вставьте ссылку в резюме — она навсегда бесплатна.</p>
  <svg class="cat" width="84" height="84" viewBox="0 0 16 16" fill="currentColor"><path d="M3 1h2v2H3zM11 1h2v2h-2zM2 3h12v8H2zM2 11h2v2H2zM4 13h2v2H4zM6 11h4v2H6zM10 13h2v2h-2zM12 11h2v2h-2z"/><rect x="5" y="6" width="2" height="2" fill="var(--bg)"/><rect x="9" y="6" width="2" height="2" fill="var(--bg)"/><rect x="7" y="8" width="2" height="1" fill="var(--bg)"/></svg>
  <p class="mono-sm blink" style="margin-top:20px; font-size:20px; font-family:'Handjet'">PRESS ► TO RESTART DECK</p>
</section>

</main>

<!-- ================= ФУТЕР ================= -->
<footer class="foot">
  <div class="progress"><i id="bar"></i></div>
  <div class="navrow">
    <button class="btn" id="prevBtn" type="button">◄ PREV</button>
    <div class="dots" id="dots"></div>
    <button class="btn" id="nextBtn" type="button">NEXT ►</button>
  </div>
  <div class="hint">← → · SPACE · HOME/END · свайп · клик по точкам</div>
</footer>

<script>
(function(){
  var slides=[].slice.call(document.querySelectorAll('.slide')),
      i=0,n=slides.length,
      dotsBox=document.getElementById('dots'),
      counter=document.getElementById('counter'),
      bar=document.getElementById('bar');

  slides.forEach(function(_,k){
    var d=document.createElement('button');
    d.className='dot'; d.type='button';
    d.setAttribute('aria-label','Слайд '+(k+1));
    d.onclick=function(){go(k)};
    dotsBox.appendChild(d);
  });
  var dots=[].slice.call(dotsBox.children);

  function pad(x){return (x<10?'0':'')+x}
  function render(){
    slides.forEach(function(s,k){s.classList.toggle('active',k===i)});
    dots.forEach(function(d,k){d.classList.toggle('active',k===i)});
    counter.textContent='SLIDE '+pad(i+1)+'/'+pad(n);
    bar.style.width=(n>1? i/(n-1)*100 : 0)+'%';
    document.getElementById('prevBtn').classList.toggle('on',i>0);
    document.getElementById('nextBtn').classList.toggle('on',i<n-1);
    window.scrollTo({top:0,behavior:'smooth'});
    history.replaceState(null,'','#'+(i+1));
  }
  function go(k){ i=Math.max(0,Math.min(n-1,k)); render(); }
  window.next=function(){go(i+1)}; window.prev=function(){go(i-1)};

  document.getElementById('nextBtn').onclick=next;
  document.getElementById('prevBtn').onclick=prev;
  document.addEventListener('keydown',function(e){
    if(document.getElementById('boot').classList.contains('gone')===false){
      if(e.key==='Enter'||e.key===' ')start(); return;
    }
    if(['ArrowRight','PageDown',' '].includes(e.key)){e.preventDefault();next();}
    if(['ArrowLeft','PageUp'].includes(e.key)){e.preventDefault();prev();}
    if(e.key==='Home')go(0); if(e.key==='End')go(n-1);
  });
  var tx=null;
  document.addEventListener('touchstart',function(e){tx=e.changedTouches[0].clientX},{passive:true});
  document.addEventListener('touchend',function(e){
    if(tx===null)return; var dx=e.changedTouches[0].clientX-tx;
    if(Math.abs(dx)>60){dx<0?next():prev();} tx=null;
  },{passive:true});

  var m=location.hash.match(/^#(\d+)$/); if(m)go(parseInt(m[1],10)-1); else render();

  /* тема */
  var tBtn=document.getElementById('themeBtn');
  function setTheme(t){
    document.documentElement.setAttribute('data-theme',t);
    localStorage.setItem('retro-pages-theme',t);
    tBtn.textContent=t==='dark'?'☀ LIGHT':'☾ DARK';
  }
  tBtn.onclick=function(){
    setTheme(document.documentElement.getAttribute('data-theme')==='dark'?'light':'dark');
  };
  setTheme(localStorage.getItem('retro-pages-theme')||'dark');

  /* boot */
  var boot=document.getElementById('boot');
  function start(){boot.classList.add('gone');}
  window.start=start;
  document.getElementById('startBtn').onclick=start;
})();
</script>
</body>
</html>
