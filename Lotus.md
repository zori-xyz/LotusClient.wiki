<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>EvolveApp — Wiki</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;600;700;900&family=JetBrains+Mono:wght@300;400;500;700&family=Syne:wght@400;600;700;800&display=swap" rel="stylesheet">
<style>
  :root {
    --bg:        #0a0a0c;
    --bg-base:   #0d0d10;
    --bg-card:   #111115;
    --bg-hover:  #16161c;
    --border:    #1a1a1f;
    --border-mid:#252530;
    --accent:    #7F77DD;
    --accent-dim:#534AB7;
    --accent-bg: #0f0d1a;
    --accent-brd:#2d2742;
    --text-pri:  #e8e8f0;
    --text-sec:  #888895;
    --text-dim:  #44445a;
    --text-dimmer:#2a2a38;
    --green:     #1D9E75;
    --green-bg:  #061a12;
    --amber:     #BA7517;
    --red:       #E24B4A;
    --sidebar-w: 260px;
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }

  html { scroll-behavior: smooth; }

  body {
    background: var(--bg);
    color: var(--text-pri);
    font-family: 'Syne', sans-serif;
    font-size: 14px;
    line-height: 1.7;
    display: flex;
    min-height: 100vh;
  }

  /* ── Sidebar ── */
  .sidebar {
    width: var(--sidebar-w);
    background: var(--bg-base);
    border-right: 1px solid var(--border);
    position: fixed;
    top: 0; left: 0; bottom: 0;
    overflow-y: auto;
    display: flex;
    flex-direction: column;
    z-index: 100;
  }

  .sidebar::-webkit-scrollbar { width: 4px; }
  .sidebar::-webkit-scrollbar-track { background: transparent; }
  .sidebar::-webkit-scrollbar-thumb { background: var(--border-mid); border-radius: 2px; }

  .sidebar-header {
    padding: 28px 24px 20px;
    border-bottom: 1px solid var(--border);
  }

  .logo {
    display: flex;
    align-items: center;
    gap: 10px;
    margin-bottom: 6px;
  }

  .logo-icon {
    width: 34px; height: 34px;
    background: var(--accent-bg);
    border: 1px solid var(--accent-brd);
    border-radius: 8px;
    display: flex; align-items: center; justify-content: center;
  }

  .logo-icon svg { width: 18px; height: 18px; }

  .logo-text {
    font-family: 'Orbitron', monospace;
    font-size: 13px;
    font-weight: 700;
    color: var(--text-pri);
    letter-spacing: 1px;
  }

  .logo-ver {
    font-family: 'JetBrains Mono', monospace;
    font-size: 10px;
    color: var(--text-dimmer);
    margin-left: 44px;
  }

  .nav-section {
    padding: 16px 16px 4px;
  }

  .nav-section-label {
    font-family: 'JetBrains Mono', monospace;
    font-size: 8px;
    color: var(--text-dimmer);
    letter-spacing: 2px;
    padding: 0 8px;
    margin-bottom: 4px;
  }

  .nav-link {
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 7px 10px;
    border-radius: 6px;
    color: var(--text-dim);
    text-decoration: none;
    font-size: 13px;
    font-weight: 600;
    transition: all 0.15s;
    margin-bottom: 1px;
  }

  .nav-link:hover {
    background: var(--bg-hover);
    color: var(--text-sec);
  }

  .nav-link.active {
    background: var(--accent-bg);
    color: var(--accent);
    border: 1px solid var(--accent-brd);
  }

  .nav-link .dot {
    width: 5px; height: 5px;
    border-radius: 50%;
    background: currentColor;
    opacity: 0.5;
    flex-shrink: 0;
  }

  .nav-link.active .dot { opacity: 1; }

  .sidebar-footer {
    margin-top: auto;
    padding: 16px;
    border-top: 1px solid var(--border);
  }

  .badge {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    background: var(--green-bg);
    border: 1px solid var(--green);
    border-radius: 4px;
    padding: 4px 10px;
    font-family: 'JetBrains Mono', monospace;
    font-size: 9px;
    color: var(--green);
    letter-spacing: 1px;
  }

  /* ── Main content ── */
  .main {
    margin-left: var(--sidebar-w);
    flex: 1;
    max-width: 860px;
    padding: 60px 64px;
  }

  /* ── Hero ── */
  .hero {
    margin-bottom: 64px;
    position: relative;
  }

  .hero::before {
    content: '';
    position: absolute;
    top: -20px; left: -30px;
    width: 300px; height: 200px;
    background: radial-gradient(ellipse, rgba(127,119,221,0.08) 0%, transparent 70%);
    pointer-events: none;
  }

  .hero-eyebrow {
    font-family: 'JetBrains Mono', monospace;
    font-size: 10px;
    color: var(--accent);
    letter-spacing: 3px;
    margin-bottom: 12px;
  }

  .hero-title {
    font-family: 'Orbitron', monospace;
    font-size: 42px;
    font-weight: 900;
    color: var(--text-pri);
    line-height: 1.1;
    letter-spacing: -1px;
    margin-bottom: 16px;
  }

  .hero-title span { color: var(--accent); }

  .hero-sub {
    font-size: 16px;
    color: var(--text-sec);
    max-width: 520px;
    line-height: 1.6;
    margin-bottom: 24px;
  }

  .hero-tags {
    display: flex;
    gap: 8px;
    flex-wrap: wrap;
  }

  .tag {
    font-family: 'JetBrains Mono', monospace;
    font-size: 10px;
    padding: 4px 10px;
    border-radius: 4px;
    border: 1px solid var(--border-mid);
    color: var(--text-dim);
    letter-spacing: 0.5px;
  }

  .tag.accent { border-color: var(--accent-brd); color: var(--accent); background: var(--accent-bg); }
  .tag.green  { border-color: var(--green); color: var(--green); background: var(--green-bg); }

  /* ── Sections ── */
  section {
    margin-bottom: 56px;
    scroll-margin-top: 32px;
  }

  .section-label {
    font-family: 'JetBrains Mono', monospace;
    font-size: 9px;
    color: var(--accent);
    letter-spacing: 3px;
    margin-bottom: 8px;
  }

  h2 {
    font-family: 'Orbitron', monospace;
    font-size: 22px;
    font-weight: 700;
    color: var(--text-pri);
    margin-bottom: 20px;
    letter-spacing: -0.3px;
  }

  h3 {
    font-family: 'Syne', sans-serif;
    font-size: 15px;
    font-weight: 700;
    color: var(--text-pri);
    margin-bottom: 10px;
    margin-top: 24px;
  }

  p {
    color: var(--text-sec);
    margin-bottom: 12px;
    line-height: 1.75;
  }

  /* ── Divider ── */
  .divider {
    height: 1px;
    background: var(--border);
    margin-bottom: 40px;
  }

  /* ── Cards ── */
  .card {
    background: var(--bg-card);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 20px 24px;
    margin-bottom: 12px;
  }

  .card-title {
    font-family: 'Syne', sans-serif;
    font-size: 14px;
    font-weight: 700;
    color: var(--text-pri);
    margin-bottom: 6px;
    display: flex;
    align-items: center;
    gap: 8px;
  }

  .card-title .icon {
    width: 20px; height: 20px;
    background: var(--accent-bg);
    border: 1px solid var(--accent-brd);
    border-radius: 4px;
    display: flex; align-items: center; justify-content: center;
    font-size: 10px;
    color: var(--accent);
    flex-shrink: 0;
  }

  /* ── Code blocks ── */
  pre {
    background: var(--bg-base);
    border: 1px solid var(--border-mid);
    border-radius: 8px;
    padding: 16px 20px;
    overflow-x: auto;
    margin: 16px 0;
  }

  pre::-webkit-scrollbar { height: 4px; }
  pre::-webkit-scrollbar-thumb { background: var(--border-mid); border-radius: 2px; }

  code {
    font-family: 'JetBrains Mono', monospace;
    font-size: 12px;
    line-height: 1.8;
    color: var(--text-sec);
  }

  code .k  { color: var(--accent); }
  code .s  { color: var(--green); }
  code .c  { color: var(--text-dimmer); }
  code .v  { color: var(--amber); }
  code .f  { color: #7EC8DD; }

  .inline-code {
    font-family: 'JetBrains Mono', monospace;
    font-size: 12px;
    background: var(--bg-base);
    border: 1px solid var(--border-mid);
    border-radius: 4px;
    padding: 1px 6px;
    color: var(--accent);
  }

  /* ── Grid ── */
  .grid-2 {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 12px;
    margin-bottom: 16px;
  }

  /* ── Timeline ── */
  .timeline {
    position: relative;
    padding-left: 24px;
  }

  .timeline::before {
    content: '';
    position: absolute;
    left: 5px; top: 6px; bottom: 6px;
    width: 1px;
    background: var(--border-mid);
  }

  .timeline-item {
    position: relative;
    margin-bottom: 20px;
  }

  .timeline-item::before {
    content: '';
    position: absolute;
    left: -19px; top: 6px;
    width: 8px; height: 8px;
    border-radius: 50%;
    background: var(--accent);
    border: 2px solid var(--accent-bg);
  }

  .timeline-item .t-label {
    font-family: 'JetBrains Mono', monospace;
    font-size: 10px;
    color: var(--accent);
    letter-spacing: 1px;
    margin-bottom: 3px;
  }

  .timeline-item .t-title {
    font-weight: 700;
    color: var(--text-pri);
    margin-bottom: 3px;
  }

  .timeline-item .t-desc {
    font-size: 13px;
    color: var(--text-dim);
  }

  /* ── Sequence viz ── */
  .seq {
    display: flex;
    align-items: center;
    gap: 10px;
    background: var(--bg-base);
    border: 1px solid var(--border-mid);
    border-radius: 8px;
    padding: 14px 18px;
    margin: 16px 0;
  }

  .seq-key {
    font-family: 'JetBrains Mono', monospace;
    font-size: 13px;
    font-weight: 700;
    padding: 8px 14px;
    border-radius: 6px;
  }

  .seq-key.jump {
    color: var(--accent);
    background: var(--accent-bg);
    border: 1px solid var(--accent-brd);
  }

  .seq-key.crouch {
    color: var(--green);
    background: var(--green-bg);
    border: 1px solid var(--green);
  }

  .seq-key.glide {
    color: var(--accent);
    background: var(--accent-bg);
    border: 1px solid var(--accent-brd);
    letter-spacing: 1px;
    font-size: 11px;
  }

  .seq-delay {
    font-family: 'JetBrains Mono', monospace;
    font-size: 10px;
    color: var(--text-dimmer);
    background: var(--bg-card);
    border: 1px solid var(--border);
    padding: 3px 8px;
    border-radius: 4px;
  }

  .seq-arrow {
    color: var(--text-dimmer);
    font-size: 16px;
  }

  /* ── Table ── */
  table {
    width: 100%;
    border-collapse: collapse;
    margin: 16px 0;
    font-size: 13px;
  }

  th {
    font-family: 'JetBrains Mono', monospace;
    font-size: 9px;
    letter-spacing: 1.5px;
    color: var(--text-dimmer);
    text-align: left;
    padding: 8px 12px;
    border-bottom: 1px solid var(--border);
  }

  td {
    padding: 10px 12px;
    border-bottom: 1px solid var(--border);
    color: var(--text-sec);
    vertical-align: top;
  }

  tr:last-child td { border-bottom: none; }
  tr:hover td { background: var(--bg-hover); }

  td:first-child {
    font-family: 'JetBrains Mono', monospace;
    font-size: 12px;
    color: var(--accent);
  }

  /* ── Callout ── */
  .callout {
    display: flex;
    gap: 12px;
    padding: 14px 16px;
    border-radius: 8px;
    margin: 16px 0;
    font-size: 13px;
  }

  .callout.info {
    background: var(--accent-bg);
    border: 1px solid var(--accent-brd);
    color: var(--accent);
  }

  .callout.warn {
    background: #1a1200;
    border: 1px solid #3a2800;
    color: var(--amber);
  }

  .callout.tip {
    background: var(--green-bg);
    border: 1px solid var(--green);
    color: var(--green);
  }

  .callout-icon { font-size: 14px; flex-shrink: 0; margin-top: 1px; }
  .callout-text { line-height: 1.6; }
  .callout-text strong { font-weight: 700; }

  /* ── File tree ── */
  .tree {
    background: var(--bg-base);
    border: 1px solid var(--border-mid);
    border-radius: 8px;
    padding: 16px 20px;
    font-family: 'JetBrains Mono', monospace;
    font-size: 12px;
    line-height: 2;
    margin: 16px 0;
  }

  .tree .dir  { color: var(--text-sec); }
  .tree .file { color: var(--text-dim); }
  .tree .hl   { color: var(--accent); }
  .tree .cm   { color: var(--text-dimmer); margin-left: 12px; }

  /* ── Steps ── */
  .steps { counter-reset: step; }
  .step {
    counter-increment: step;
    display: flex;
    gap: 16px;
    margin-bottom: 20px;
  }

  .step-num {
    width: 28px; height: 28px;
    border-radius: 50%;
    background: var(--accent-bg);
    border: 1px solid var(--accent-brd);
    color: var(--accent);
    font-family: 'Orbitron', monospace;
    font-size: 11px;
    font-weight: 700;
    display: flex; align-items: center; justify-content: center;
    flex-shrink: 0;
    margin-top: 2px;
  }

  .step-content .step-title {
    font-weight: 700;
    color: var(--text-pri);
    margin-bottom: 4px;
  }

  .step-content p {
    margin: 0;
    font-size: 13px;
  }

  /* ── Scrollbar global ── */
  ::-webkit-scrollbar { width: 6px; }
  ::-webkit-scrollbar-track { background: var(--bg); }
  ::-webkit-scrollbar-thumb { background: var(--border-mid); border-radius: 3px; }

  /* ── Active nav highlight ── */
  @media (max-width: 768px) {
    .sidebar { display: none; }
    .main { margin-left: 0; padding: 32px 24px; }
  }
</style>
</head>
<body>

<!-- SIDEBAR -->
<nav class="sidebar">
  <div class="sidebar-header">
    <div class="logo">
      <div class="logo-icon">
        <svg viewBox="0 0 18 18" fill="none">
          <polygon points="9,1 16,5 16,13 9,17 2,13 2,5" stroke="#7F77DD" stroke-width="1.2"/>
          <ellipse cx="6.5" cy="8.5" rx="1.5" ry="1.8" fill="#7F77DD"/>
          <ellipse cx="11.5" cy="8.5" rx="1.5" ry="1.8" fill="#7F77DD"/>
          <path d="M6 12 Q9 10.5 12 12" stroke="#534AB7" stroke-width="1" fill="none" stroke-linecap="round"/>
          <path d="M5.5 5 L3.5 2 L6 4" stroke="#7F77DD" stroke-width="1" fill="none"/>
          <path d="M12.5 5 L14.5 2 L12 4" stroke="#7F77DD" stroke-width="1" fill="none"/>
        </svg>
      </div>
      <span class="logo-text">EVOLVEAPP</span>
    </div>
    <div class="logo-ver">Documentation v0.2.0</div>
  </div>

  <div class="nav-section">
    <div class="nav-section-label">OVERVIEW</div>
    <a href="#intro"    class="nav-link active"><span class="dot"></span>Введение</a>
    <a href="#install"  class="nav-link"><span class="dot"></span>Установка</a>
    <a href="#structure" class="nav-link"><span class="dot"></span>Структура проекта</a>
  </div>

  <div class="nav-section">
    <div class="nav-section-label">МОДУЛИ</div>
    <a href="#superglide" class="nav-link"><span class="dot"></span>Superglide</a>
    <a href="#engine"     class="nav-link"><span class="dot"></span>Macro Engine</a>
    <a href="#dualkey"    class="nav-link"><span class="dot"></span>Dual Key</a>
  </div>

  <div class="nav-section">
    <div class="nav-section-label">НАСТРОЙКИ</div>
    <a href="#themes"   class="nav-link"><span class="dot"></span>Темы</a>
    <a href="#hotkeys"  class="nav-link"><span class="dot"></span>Горячие клавиши</a>
    <a href="#settings" class="nav-link"><span class="dot"></span>Settings панель</a>
  </div>

  <div class="nav-section">
    <div class="nav-section-label">РАЗРАБОТКА</div>
    <a href="#add-macro"  class="nav-link"><span class="dot"></span>Добавить макрос</a>
    <a href="#build"      class="nav-link"><span class="dot"></span>Сборка EXE</a>
    <a href="#changelog"  class="nav-link"><span class="dot"></span>Changelog</a>
  </div>

  <div class="sidebar-footer">
    <div class="badge">✓ PyQt6 · Python 3.10+</div>
  </div>
</nav>

<!-- MAIN -->
<main class="main">

  <!-- HERO -->
  <div class="hero">
    <div class="hero-eyebrow">DOCUMENTATION</div>
    <h1 class="hero-title">Evolve<span>App</span></h1>
    <p class="hero-sub">Gaming macro suite для Windows. Frame-perfect timing, тёмный UI, расширяемая архитектура под любые инструменты.</p>
    <div class="hero-tags">
      <span class="tag accent">PyQt6</span>
      <span class="tag accent">pynput</span>
      <span class="tag">Python 3.10+</span>
      <span class="tag">Windows</span>
      <span class="tag green">v0.2.0</span>
    </div>
  </div>

  <div class="divider"></div>

  <!-- INTRO -->
  <section id="intro">
    <div class="section-label">OVERVIEW</div>
    <h2>Что такое EvolveApp</h2>
    <p>EvolveApp — десктоп приложение для Windows, которое автоматизирует сложные игровые действия требующие идеального тайминга. Первый модуль — <strong>Superglide</strong> для Apex Legends.</p>

    <div class="grid-2">
      <div class="card">
        <div class="card-title"><span class="icon">⚡</span>Frame-perfect timing</div>
        <p style="margin:0;font-size:13px;color:var(--text-dim)">Busy-wait sleep вместо time.sleep() даёт точность менее 0.1ms. Защита от race condition через threading.Event.</p>
      </div>
      <div class="card">
        <div class="card-title"><span class="icon">◆</span>Расширяемость</div>
        <p style="margin:0;font-size:13px;color:var(--text-dim)">Каждый инструмент — отдельный модуль в <span class="inline-code">macros/</span>. Добавить новый макрос = создать папку с <span class="inline-code">panel.py</span>.</p>
      </div>
      <div class="card">
        <div class="card-title"><span class="icon">🎨</span>Темизация</div>
        <p style="margin:0;font-size:13px;color:var(--text-dim)">8 встроенных пресетов. Смена темы через <span class="inline-code">app.setStyleSheet(qss)</span> — всё меняется мгновенно без перезапуска.</p>
      </div>
      <div class="card">
        <div class="card-title"><span class="icon">⌨</span>Global hotkeys</div>
        <p style="margin:0;font-size:13px;color:var(--text-dim)">Arm/Disarm работает через pynput listener в отдельном потоке — срабатывает даже когда окно свёрнуто.</p>
      </div>
    </div>
  </section>

  <!-- INSTALL -->
  <section id="install">
    <div class="section-label">GETTING STARTED</div>
    <h2>Установка</h2>

    <div class="steps">
      <div class="step">
        <div class="step-num">1</div>
        <div class="step-content">
          <div class="step-title">Установи Python 3.10+</div>
          <p>Скачай с <strong>python.org</strong>. При установке обязательно поставь галку <strong>"Add Python to PATH"</strong>.</p>
        </div>
      </div>
      <div class="step">
        <div class="step-num">2</div>
        <div class="step-content">
          <div class="step-title">Установи зависимости</div>
          <pre><code><span class="k">pip</span> install PyQt6 pynput pyinstaller</code></pre>
        </div>
      </div>
      <div class="step">
        <div class="step-num">3</div>
        <div class="step-content">
          <div class="step-title">Запусти приложение</div>
          <pre><code><span class="k">cd</span> EvolveApp
<span class="k">python</span> main.py</code></pre>
        </div>
      </div>
      <div class="step">
        <div class="step-num">4</div>
        <div class="step-content">
          <div class="step-title">Собери .exe (опционально)</div>
          <p>Двойной клик на <span class="inline-code">build_exe.bat</span> — установщик сам всё сделает. Готовый файл в <span class="inline-code">dist/EvolveApp.exe</span>.</p>
        </div>
      </div>
    </div>

    <div class="callout warn">
      <span class="callout-icon">⚠</span>
      <div class="callout-text"><strong>macOS:</strong> pynput требует права Accessibility для отправки клавиш в другие приложения. На Windows всё работает без настройки.</div>
    </div>
  </section>

  <!-- STRUCTURE -->
  <section id="structure">
    <div class="section-label">ARCHITECTURE</div>
    <h2>Структура проекта</h2>

    <div class="tree">
<span class="dir">EvolveApp/</span>
├── <span class="hl">main.py</span>          <span class="cm">← точка входа, загрузка шрифтов, тема</span>
├── <span class="hl">app.py</span>           <span class="cm">← главное окно, навигация, statusbar</span>
├── <span class="hl">constants.py</span>     <span class="cm">← цвета, шрифты, размеры</span>
├── <span class="hl">theme.py</span>         <span class="cm">← пресеты, QSS генератор, settings.json</span>
├── <span class="dir">assets/</span>
│   ├── <span class="dir">fonts/</span>       <span class="cm">← Orbitron, JetBrains Mono, Syne (.ttf)</span>
│   └── <span class="dir">icons/</span>       <span class="cm">← SVG иконки (24x24, currentColor)</span>
├── <span class="dir">widgets/</span>
│   ├── <span class="file">sidebar.py</span>   <span class="cm">← QPainter иконки, навигация</span>
│   ├── <span class="file">toast.py</span>     <span class="cm">← уведомления поверх окон</span>
│   └── <span class="file">__init__.py</span>
├── <span class="dir">macros/</span>
│   ├── <span class="dir">superglide/</span>
│   │   ├── <span class="hl">engine.py</span>   <span class="cm">← логика макроса, threading, timing</span>
│   │   ├── <span class="file">panel.py</span>    <span class="cm">← Qt UI панель</span>
│   │   └── <span class="file">__init__.py</span>
│   ├── <span class="dir">dualkey/</span>     <span class="cm">← в разработке</span>
│   └── <span class="file">__init__.py</span>
└── <span class="file">settings.json</span>    <span class="cm">← сохранённые настройки (автогенерируется)</span>
    </div>
  </section>

  <!-- SUPERGLIDE -->
  <section id="superglide">
    <div class="section-label">MODULES</div>
    <h2>Superglide — Apex Legends</h2>

    <p>Суперглайд — техника в Apex Legends: нужно нажать Jump и Crouch с разницей ровно в 1 игровой фрейм во время манта. Окно — последние ~150мс.</p>

    <div class="callout tip">
      <span class="callout-icon">◆</span>
      <div class="callout-text"><strong>Окно срабатывания:</strong> нажимай trigger в последние ~150мс манта, пока держишь W для набора скорости.</div>
    </div>

    <h3>Последовательность входов</h3>
    <div class="seq">
      <div class="seq-key jump">SPACE</div>
      <div class="seq-delay">6.94ms</div>
      <div class="seq-key crouch">CTRL</div>
      <div class="seq-arrow">→</div>
      <div class="seq-key glide">GLIDE ✓</div>
    </div>

    <h3>Настройки</h3>
    <table>
      <tr><th>ПАРАМЕТР</th><th>ОПИСАНИЕ</th><th>ПО УМОЛЧАНИЮ</th></tr>
      <tr>
        <td>Jump key</td>
        <td>Клавиша прыжка — должна совпадать с биндом в игре</td>
        <td>Space</td>
      </tr>
      <tr>
        <td>Crouch key</td>
        <td>Клавиша приседания — должна совпадать с биндом в игре</td>
        <td>Ctrl</td>
      </tr>
      <tr>
        <td>Trigger</td>
        <td>Кнопка запуска макроса. Рекомендуется боковая кнопка мыши</td>
        <td>Mouse 4 (X1)</td>
      </tr>
      <tr>
        <td>FPS</td>
        <td>Частота кадров в игре — влияет на авто-расчёт задержки</td>
        <td>144</td>
      </tr>
      <tr>
        <td>Auto delay</td>
        <td>1 фрейм = 1000 / FPS мс. Автоматически пересчитывается</td>
        <td>6.94ms</td>
      </tr>
      <tr>
        <td>Manual delay</td>
        <td>Ручная задержка 1–50ms. Используй если авто не работает</td>
        <td>—</td>
      </tr>
      <tr>
        <td>Random jitter</td>
        <td>±15% случайный сдвиг задержки. Повышает консистенси на большинстве клавиатур</td>
        <td>Вкл</td>
      </tr>
      <tr>
        <td>Sound feedback</td>
        <td>Короткий beep при срабатывании (880Hz, 40ms). Windows only</td>
        <td>Вкл</td>
      </tr>
    </table>
  </section>

  <!-- ENGINE -->
  <section id="engine">
    <div class="section-label">INTERNALS</div>
    <h2>Macro Engine</h2>

    <p>Движок находится в <span class="inline-code">macros/superglide/engine.py</span> и не зависит от UI — его можно тестировать отдельно.</p>

    <h3>Точный timing</h3>
    <pre><code><span class="k">def</span> <span class="f">_precise_sleep</span>(self, seconds):
    <span class="c"># Busy-wait вместо time.sleep() — точность &lt;0.1ms</span>
    deadline = time.perf_counter() + seconds
    slack = deadline - time.perf_counter() - <span class="v">0.001</span>
    <span class="k">if</span> slack > <span class="v">0</span>:
        time.sleep(slack)
    <span class="k">while</span> time.perf_counter() < deadline:
        <span class="k">pass</span></code></pre>

    <h3>Race condition защита</h3>
    <pre><code><span class="k">def</span> <span class="f">fire</span>(self):
    <span class="c"># threading.Event не даёт двум потокам стрелять одновременно</span>
    <span class="k">if</span> self._firing.is_set():
        <span class="k">return</span>
    threading.Thread(target=self._fire_thread, daemon=<span class="k">True</span>).start()</code></pre>

    <div class="callout info">
      <span class="callout-icon">◆</span>
      <div class="callout-text"><strong>Random jitter</strong> — ±15% от base delay снижает вероятность попасть в тот же polling-фрейм клавиатуры что и предыдущий инпут. Значительно повышает консистенси на 144Hz.</div>
    </div>
  </section>

  <!-- DUALKEY -->
  <section id="dualkey">
    <div class="section-label">MODULES</div>
    <h2>Dual Key Trigger</h2>
    <div class="callout warn">
      <span class="callout-icon">⚠</span>
      <div class="callout-text"><strong>В разработке.</strong> Модуль позволит нажимать две клавиши одновременно с настраиваемой задержкой между ними.</div>
    </div>
    <p>Запланированные функции: биндинг двух клавиш, настраиваемая задержка 0–200ms, триггер кнопка, статистика срабатываний.</p>
  </section>

  <!-- THEMES -->
  <section id="themes">
    <div class="section-label">SETTINGS</div>
    <h2>Темы</h2>

    <p>Все пресеты хранятся в <span class="inline-code">theme.py</span>. При смене темы вызывается <span class="inline-code">app.setStyleSheet(build_qss())</span> — всё приложение перекрашивается за один вызов.</p>

    <table>
      <tr><th>ПРЕСЕТ</th><th>ЦВЕТ</th><th>ОПИСАНИЕ</th></tr>
      <tr><td>Phantom</td><td style="color:#7F77DD">■ #7F77DD</td><td>Фиолетовый. Тёмный и загадочный. По умолчанию.</td></tr>
      <tr><td>Matrix</td><td style="color:#1D9E75">■ #1D9E75</td><td>Зелёный. Чисто как в терминале.</td></tr>
      <tr><td>Inferno</td><td style="color:#E24B4A">■ #E24B4A</td><td>Красный. Агрессивно и fast.</td></tr>
      <tr><td>Arctic</td><td style="color:#378ADD">■ #378ADD</td><td>Голубой. Холодный и точный.</td></tr>
      <tr><td>Gold</td><td style="color:#EF9F27">■ #EF9F27</td><td>Золотой. Премиум статус.</td></tr>
      <tr><td>Sakura</td><td style="color:#D4537E">■ #D4537E</td><td>Розовый. Нежно, но смертоносно.</td></tr>
      <tr><td>Void</td><td style="color:#c8c8d8">■ #c8c8d8</td><td>Белый на чёрном. Максимальный контраст.</td></tr>
      <tr><td>Toxic</td><td style="color:#7EC800">■ #7EC800</td><td>Кислотный. Для тех кто не спит ночью.</td></tr>
    </table>

    <h3>Добавить свой пресет</h3>
    <pre><code><span class="c"># theme.py — добавь в словарь PRESETS</span>
PRESETS[<span class="s">"my_theme"</span>] = {
    <span class="s">"name"</span>:       <span class="s">"My Theme"</span>,
    <span class="s">"desc"</span>:       <span class="s">"Описание"</span>,
    <span class="s">"accent"</span>:     <span class="s">"#FF6B6B"</span>,
    <span class="s">"accent_dim"</span>: <span class="s">"#CC4444"</span>,
    <span class="s">"accent_bg"</span>:  <span class="s">"#1a0808"</span>,
    <span class="s">"accent_brd"</span>: <span class="s">"#3d1515"</span>,
    <span class="s">"preview"</span>:    [<span class="s">"#FF6B6B"</span>, <span class="s">"#CC4444"</span>, <span class="s">"#1a0808"</span>],
}</code></pre>
  </section>

  <!-- HOTKEYS -->
  <section id="hotkeys">
    <div class="section-label">SETTINGS</div>
    <h2>Горячие клавиши</h2>

    <p>Глобальный Arm/Disarm биндинг устанавливается в Settings панели. Работает через pynput listener в отдельном потоке — срабатывает даже когда EvolveApp свёрнут.</p>

    <table>
      <tr><th>ДЕЙСТВИЕ</th><th>ГДЕ ЗАДАТЬ</th><th>ОПИСАНИЕ</th></tr>
      <tr>
        <td>Trigger (Superglide)</td>
        <td>Superglide → Trigger</td>
        <td>Запускает макрос. Рекомендуется Mouse 4 или Mouse 5.</td>
      </tr>
      <tr>
        <td>Arm / Disarm</td>
        <td>Settings → Global Hotkeys</td>
        <td>Включает/выключает все макросы. Работает глобально.</td>
      </tr>
      <tr>
        <td>Jump bind</td>
        <td>Superglide → Jump</td>
        <td>Должен совпадать с клавишей прыжка в настройках игры.</td>
      </tr>
      <tr>
        <td>Crouch bind</td>
        <td>Superglide → Crouch</td>
        <td>Должен совпадать с клавишей приседания в настройках игры.</td>
      </tr>
    </table>

    <div class="callout tip">
      <span class="callout-icon">◆</span>
      <div class="callout-text"><strong>Совет:</strong> вынеси Arm/Disarm на удобную клавишу чтобы быстро отключать макрос во время обычного геймплея.</div>
    </div>
  </section>

  <!-- SETTINGS PANEL -->
  <section id="settings">
    <div class="section-label">SETTINGS</div>
    <h2>Settings панель</h2>

    <p>Настройки сохраняются в <span class="inline-code">settings.json</span> рядом с <span class="inline-code">main.py</span> и автоматически загружаются при старте.</p>

    <table>
      <tr><th>НАСТРОЙКА</th><th>ОПИСАНИЕ</th></tr>
      <tr><td>theme</td><td>Текущий пресет темы</td></tr>
      <tr><td>run_on_startup</td><td>Автозапуск через реестр Windows (HKCU\...\Run)</td></tr>
      <tr><td>notifications</td><td>Toast уведомления при арме/дизарме</td></tr>
      <tr><td>minimize_to_tray</td><td>Сворачивать в системный трей вместо закрытия</td></tr>
      <tr><td>arm_bind</td><td>Глобальный биндинг Arm/Disarm</td></tr>
    </table>
  </section>

  <!-- ADD MACRO -->
  <section id="add-macro">
    <div class="section-label">DEVELOPMENT</div>
    <h2>Добавить новый макрос</h2>

    <div class="steps">
      <div class="step">
        <div class="step-num">1</div>
        <div class="step-content">
          <div class="step-title">Создай папку модуля</div>
          <pre><code>macros/
└── mymacro/
    ├── __init__.py   <span class="c"># пустой</span>
    ├── engine.py     <span class="c"># логика</span>
    └── panel.py      <span class="c"># Qt UI</span></code></pre>
        </div>
      </div>
      <div class="step">
        <div class="step-num">2</div>
        <div class="step-content">
          <div class="step-title">Зарегистрируй в app.py</div>
          <pre><code>PAGES = {
    ...
    <span class="s">"mymacro"</span>: {
        <span class="s">"badge"</span>: <span class="s">"MY MACRO"</span>,
        <span class="s">"title"</span>: <span class="s">"My Macro"</span>,
        <span class="s">"sub"</span>:   <span class="s">"Описание"</span>,
    },
}</code></pre>
        </div>
      </div>
      <div class="step">
        <div class="step-num">3</div>
        <div class="step-content">
          <div class="step-title">Добавь иконку в sidebar</div>
          <p>В <span class="inline-code">widgets/sidebar.py</span> добавь запись в <span class="inline-code">NAV_ITEMS</span> и нарисуй иконку через <span class="inline-code">QPainter</span> в методе <span class="inline-code">paintEvent</span>.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- BUILD -->
  <section id="build">
    <div class="section-label">DEPLOYMENT</div>
    <h2>Сборка EXE</h2>

    <p>Запусти <span class="inline-code">build_exe.bat</span> — красивый установщик сделает всё автоматически. Или вручную:</p>

    <pre><code>pyinstaller \
  --onefile \
  --windowed \
  --name EvolveApp \
  --add-data <span class="s">"assets;assets"</span> \
  --add-data <span class="s">"macros;macros"</span> \
  --add-data <span class="s">"widgets;widgets"</span> \
  --hidden-import <span class="s">"pynput.keyboard._win32"</span> \
  --hidden-import <span class="s">"pynput.mouse._win32"</span> \
  main.py</code></pre>

    <div class="callout warn">
      <span class="callout-icon">⚠</span>
      <div class="callout-text"><strong>Антивирус:</strong> PyInstaller сборки часто ложно помечаются как угроза. Добавь <span class="inline-code">dist/EvolveApp.exe</span> в исключения.</div>
    </div>
  </section>

  <!-- CHANGELOG -->
  <section id="changelog">
    <div class="section-label">HISTORY</div>
    <h2>Changelog</h2>

    <div class="timeline">
      <div class="timeline-item">
        <div class="t-label">v0.2.0 — CURRENT</div>
        <div class="t-title">Переезд на PyQt6</div>
        <div class="t-desc">Полный рефакторинг UI с customtkinter на PyQt6. QSS темизация, нативные виджеты, нормальный скролл. Иконки через QPainter.</div>
      </div>
      <div class="timeline-item">
        <div class="t-label">v0.1.5</div>
        <div class="t-title">Code review fixes</div>
        <div class="t-desc">Race condition fix в engine через threading.Event. MouseWheel bind исправлен. Defaults в load_settings(). Sound feedback через winsound.</div>
      </div>
      <div class="timeline-item">
        <div class="t-label">v0.1.0</div>
        <div class="t-title">Первый релиз</div>
        <div class="t-desc">Superglide макрос, 8 тем, Settings панель, Toast уведомления, Global arm/disarm bind. customtkinter UI.</div>
      </div>
    </div>
  </section>

</main>

<script>
  // Active nav on scroll
  const sections = document.querySelectorAll('section[id]');
  const links    = document.querySelectorAll('.nav-link');

  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        links.forEach(l => l.classList.remove('active'));
        const active = document.querySelector(`.nav-link[href="#${entry.target.id}"]`);
        if (active) active.classList.add('active');
      }
    });
  }, { threshold: 0.3, rootMargin: '-20% 0px -60% 0px' });

  sections.forEach(s => observer.observe(s));
</script>

</body>
</html>