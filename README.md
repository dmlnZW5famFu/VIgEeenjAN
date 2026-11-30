<!DOCTYPE html>
<html lang="hy">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Vigen Galstyan // Cyber Terminal</title>
  <style>
    :root {
      --bg: #05080f;
      --panel: #0b111e;
      --panel-2: #0f172a;
      --border: #1e293b;
      --green: #00ff41;
      --cyan: #00d9ff;
      --purple: #bd00ff;
      --text: #e2e8f0;
      --muted: #94a3b8;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      background:
        radial-gradient(circle at 15% 15%, rgba(0, 255, 65, 0.08), transparent 35%),
        radial-gradient(circle at 85% 10%, rgba(0, 217, 255, 0.09), transparent 40%),
        var(--bg);
      color: var(--text);
      font-family: "JetBrains Mono", "Fira Code", ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
      line-height: 1.65;
      padding: 2rem 1rem 4rem;
    }

    .wrap {
      max-width: 920px;
      margin: 0 auto;
    }

    /* Top bar */
    .topbar {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 1rem;
      background: var(--panel);
      border: 1px solid var(--border);
      border-left: 4px solid var(--green);
      border-radius: 10px;
      padding: 0.9rem 1.2rem;
      margin-bottom: 1.5rem;
    }

    .prompt {
      color: var(--green);
      font-size: 0.92rem;
      word-break: break-word;
    }

    .prompt span.cyan {
      color: var(--cyan);
    }

    .lang-group {
      display: flex;
      gap: 0.45rem;
    }

    .lang-btn {
      background: var(--panel-2);
      color: var(--muted);
      border: 1px solid var(--border);
      padding: 0.42rem 0.85rem;
      border-radius: 6px;
      font-family: inherit;
      font-size: 0.82rem;
      font-weight: 700;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .lang-btn:hover {
      color: var(--text);
      border-color: var(--cyan);
    }

    .lang-btn.active {
      color: #05080f;
      background: var(--green);
      border-color: var(--green);
      box-shadow: 0 0 14px rgba(0, 255, 65, 0.35);
    }

    /* Hero */
    .hero {
      background: linear-gradient(135deg, rgba(11, 17, 30, 0.96), rgba(15, 23, 42, 0.92));
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 2rem;
      margin-bottom: 1.5rem;
      position: relative;
      overflow: hidden;
    }

    .hero::after {
      content: "";
      position: absolute;
      inset: 0;
      background: repeating-linear-gradient(
        to bottom,
        transparent 0px,
        transparent 3px,
        rgba(0, 217, 255, 0.025) 4px
      );
      pointer-events: none;
    }

    .tag-line {
      color: var(--cyan);
      font-size: 0.82rem;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      margin-bottom: 0.5rem;
    }

    h1 {
      font-size: clamp(1.7rem, 4vw, 2.6rem);
      color: var(--green);
      text-shadow: 0 0 18px rgba(0, 255, 65, 0.25);
      margin-bottom: 0.45rem;
    }

    .role {
      color: var(--cyan);
      font-size: 1rem;
      margin-bottom: 1rem;
    }

    .bio {
      color: var(--text);
      font-size: 0.96rem;
      max-width: 78ch;
    }

    .cursor {
      display: inline-block;
      width: 9px;
      height: 1.1em;
      background: var(--green);
      vertical-align: text-bottom;
      margin-left: 4px;
      animation: blink 1s infinite;
    }

    @keyframes blink {
      0%, 49% { opacity: 1; }
      50%, 100% { opacity: 0; }
    }

    /* Stack chips */
    .stack {
      display: flex;
      flex-wrap: wrap;
      gap: 0.55rem;
      margin-top: 1.4rem;
    }

    .chip {
      background: rgba(5, 8, 15, 0.75);
      border: 1px solid rgba(0, 217, 255, 0.35);
      color: var(--cyan);
      padding: 0.35rem 0.75rem;
      border-radius: 6px;
      font-size: 0.8rem;
    }

    /* Sections */
    .card {
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 1.6rem;
      margin-bottom: 1.5rem;
    }

    .section-title {
      font-size: 1.15rem;
      color: var(--green);
      margin-bottom: 1.1rem;
      padding-bottom: 0.5rem;
      border-bottom: 1px solid var(--border);
    }

    .exp-list {
      list-style: none;
      display: grid;
      gap: 0.9rem;
    }

    .exp-item {
      background: var(--panel-2);
      border: 1px solid rgba(30, 41, 59, 0.9);
      border-left: 3px solid var(--cyan);
      border-radius: 8px;
      padding: 0.95rem 1.1rem;
    }

    .exp-head {
      color: var(--green);
      font-weight: 700;
      font-size: 0.92rem;
      margin-bottom: 0.3rem;
    }

    .exp-desc {
      color: var(--muted);
      font-size: 0.9rem;
    }

    .exp-desc strong {
      color: var(--text);
    }

    /* Projects grid */
    .projects-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 1rem;
    }

    .proj {
      background: var(--panel-2);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 1.15rem;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      transition: transform 0.2s ease, border-color 0.2s ease;
    }

    .proj:hover {
      transform: translateY(-3px);
      border-color: var(--green);
    }

    .proj h3 {
      color: var(--cyan);
      font-size: 1rem;
      margin-bottom: 0.5rem;
    }

    .proj p {
      color: var(--muted);
      font-size: 0.88rem;
      margin-bottom: 0.9rem;
    }

    .proj-meta {
      display: flex;
      flex-wrap: wrap;
      gap: 0.4rem;
    }

    .mini-tag {
      font-size: 0.75rem;
      padding: 0.2rem 0.55rem;
      border-radius: 4px;
      background: rgba(0, 255, 65, 0.08);
      color: var(--green);
      border: 1px solid rgba(0, 255, 65, 0.25);
    }

    /* Footer / Contact */
    .footer {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 1rem;
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 1.2rem 1.6rem;
    }

    .footer-label {
      color: var(--muted);
      font-size: 0.88rem;
    }

    .actions {
      display: flex;
      flex-wrap: wrap;
      gap: 0.75rem;
    }

    .btn {
      display: inline-block;
      text-decoration: none;
      font-size: 0.85rem;
      font-weight: 700;
      padding: 0.55rem 1rem;
      border-radius: 7px;
      border: 1px solid var(--cyan);
      color: var(--cyan);
      background: rgba(0, 217, 255, 0.07);
      transition: all 0.2s ease;
    }

    .btn:hover {
      background: var(--cyan);
      color: var(--bg);
    }

    .btn.primary {
      border-color: var(--green);
      color: var(--green);
      background: rgba(0, 255, 65, 0.08);
    }

    .btn.primary:hover {
      background: var(--green);
      color: var(--bg);
    }
  </style>
</head>
<body>
  <div class="wrap">
    <header class="topbar">
      <div class="prompt">
        root@bagrevand:<span class="cyan">~/sys-profile</span>$ ./init.sh
      </div>
      <div class="lang-group" role="group" aria-label="Language switcher">
        <button class="lang-btn active" data-lang="hy">ՀԱՅ</button>
        <button class="lang-btn" data-lang="ru">РУС</button>
        <button class="lang-btn" data-lang="en">ENG</button>
      </div>
    </header>

    <section class="hero">
      <div class="tag-line" data-i18n="tag">// SYSTEMS & SECURITY LOG</div>
      <h1 data-i18n="name">Վիգեն Գալստյան</h1>
      <div class="role">
        <span data-i18n="role">Linux From Scratch (LFS/BLFS) • C/C++/Bash • Raspberry Pi & Cameras • CTF</span><span class="cursor"></span>
      </div>
      <p class="bio" data-i18n="bio">
        Համակարգային ծրագրավորող և կիբերանվտանգության էնտուզիաստ։ Սիրում եմ կառուցել համակարգերը զրոյից՝ միջուկի (kernel) և սկզբնական կոդից կոմպիլյացիայի մակարդակով, աշխատել IP տեսախցիկների ու Raspberry Pi-ի վրա և մասնակցել CTF մրցույթների։
      </p>

      <div class="stack">
        <span class="chip">LFS / BLFS</span>
        <span class="chip">Raspberry Pi</span>
        <span class="chip">IP Cameras / RTSP / FFmpeg</span>
        <span class="chip">C / C++</span>
        <span class="chip">Bash</span>
        <span class="chip">CTF / Security</span>
      </div>
    </section>

    <section class="card">
      <h2 class="section-title" data-i18n="exp_title">[01] Փորձ և Հմտություններ</h2>
      <ul class="exp-list">
        <li class="exp-item">
          <div class="exp-head" data-i18n="exp1_head">[0x01] Linux From Scratch (LFS) & Beyond Linux From Scratch (BLFS)</div>
          <p class="exp-desc" data-i18n="exp1_desc">
            Սեփական Linux համակարգերի հավաքում և կարգավորում զրոյից՝ սկզբնական կոդից (from source), առանց ավելորդ շերտերի։
          </p>
        </li>
        <li class="exp-item">
          <div class="exp-head" data-i18n="exp2_head">[0x02] IP տեսախցիկներ և Raspberry Pi</div>
          <p class="exp-desc" data-i18n="exp2_desc">
            Գործնական փորձ <strong>IP տեսախցիկների</strong>, <strong>RTSP</strong> հոսքերի, <strong>FFmpeg</strong>-ի և <strong>Raspberry Pi</strong>-ի վրա ավտոմատ սթրիմինգի ու ձայնագրման լուծումների կառուցման մեջ։
          </p>
        </li>
        <li class="exp-item">
          <div class="exp-head" data-i18n="exp3_head">[0x03] C, C++ և Bash համակարգային ծրագրավորում</div>
          <p class="exp-desc" data-i18n="exp3_desc">
            Ցածր մակարդակի գործիքների, ցանցային լուծումների և համակարգային ավտոմատացման սկրիպտների մշակում <strong>C</strong>, <strong>C++</strong> և <strong>Bash</strong> լեզուներով։
          </p>
        </li>
        <li class="exp-item">
          <div class="exp-head" data-i18n="exp4_head">[0x04] Capture The Flag (CTF) մրցույթներ</div>
          <p class="exp-desc" data-i18n="exp4_desc">
            Մասնակցություն <strong>CTF</strong> մրցույթների՝ խնդիրների լուծում Web, Reverse Engineering, Forensics, Pwn և ցանցային անվտանգության ուղղություններով։
          </p>
        </li>
      </ul>
    </section>

    <section class="card">
      <h2 class="section-title" data-i18n="proj_title">[02] Նախագծեր</h2>
      <div class="projects-grid">
        <article class="proj">
          <div>
            <h3>Custom LFS / BLFS Build</h3>
            <p data-i18n="p1_desc">Սեփական Linux միջավայր՝ հավաքված զրոյից և օպտիմիզացված համակարգային խնդիրների համար։</p>
          </div>
          <div class="proj-meta">
            <span class="mini-tag">LFS</span>
            <span class="mini-tag">BLFS</span>
            <span class="mini-tag">Bash</span>
          </div>
        </article>

        <article class="proj">
          <div>
            <h3>Pi Camera RTSP Pipeline</h3>
            <p data-i18n="p2_desc">IP տեսախցիկների հոսքերի մշակում, սթրիմինգ և ավտոմատ ձայնագրում Raspberry Pi-ի վրա։</p>
          </div>
          <div class="proj-meta">
            <span class="mini-tag">Raspberry Pi</span>
            <span class="mini-tag">RTSP</span>
            <span class="mini-tag">FFmpeg</span>
          </div>
        </article>

        <article class="proj">
          <div>
            <h3>Sys & CTF Toolkit</h3>
            <p data-i18n="p3_desc">Համակարգային օգտակար ծրագրեր և սկրիպտներ C, C++ և Bash լեզուներով՝ առօրյա և CTF խնդիրների համար։</p>
          </div>
          <div class="proj-meta">
            <span class="mini-tag">C / C++</span>
            <span class="mini-tag">Bash</span>
            <span class="mini-tag">CTF</span>
          </div>
        </article>
      </div>
    </section>

    <footer class="footer">
      <div class="footer-label" data-i18n="footer_txt">// Կապ և ռեպոզիտորիաներ</div>
      <div class="actions">
        <a class="btn primary" href="https://github.com/yourusername" target="_blank" rel="noopener noreferrer">GitHub</a>
        <a class="btn" href="mailto:you@example.com">Email</a>
      </div>
    </footer>
  </div>

  <script>
    const i18n = {
      hy: {
        tag: "// SYSTEMS & SECURITY LOG",
        name: "Վիգեն Գալստյան",
        role: "Linux From Scratch (LFS/BLFS) • C/C++/Bash • Raspberry Pi & Cameras • CTF",
        bio: "Համակարգային ծրագրավորող և կիբերանվտանգության էնտուզիաստ։ Սիրում եմ կառուցել համակարգերը զրոյից՝ միջուկի (kernel) և սկզբնական կոդից կոմպիլյացիայի մակարդակով, աշխատել IP տեսախցիկների ու Raspberry Pi-ի վրա և մասնակցել CTF մրցույթների։",
        exp_title: "[01] Փորձ և Հմտություններ",
        exp1_head: "[0x01] Linux From Scratch (LFS) & Beyond Linux From Scratch (BLFS)",
        exp1_desc: "Սեփական Linux համակարգերի հավաքում և կարգավորում զրոյից՝ սկզբնական կոդից (from source), առանց ավելորդ շերտերի։",
        exp2_head: "[0x02] IP տեսախցիկներ և Raspberry Pi",
        exp2_desc: "Գործնական փորձ <strong>IP տեսախցիկների</strong>, <strong>RTSP</strong> հոսքերի, <strong>FFmpeg</strong>-ի և <strong>Raspberry Pi</strong>-ի վրա ավտոմատ սթրիմինգի ու ձայնագրման լուծումների կառուցման մեջ։",
        exp3_head: "[0x03] C, C++ և Bash համակարգային ծրագրավորում",
        exp3_desc: "Ցածր մակարդակի գործիքների, ցանցային լուծումների և համակարգային ավտոմատացման սկրիպտների մշակում <strong>C</strong>, <strong>C++</strong> և <strong>Bash</strong> լեզուներով։",
        exp4_head: "[0x04] Capture The Flag (CTF) մրցույթներ",
        exp4_desc: "Մասնակցություն <strong>CTF</strong> մրցույթների՝ խնդիրների լուծում Web, Reverse Engineering, Forensics, Pwn և ցանցային անվտանգության ուղղություններով։",
        proj_title: "[02] Նախագծեր",
        p1_desc: "Սեփական Linux միջավայր՝ հավաքված զրոյից և օպտիմիզացված համակարգային խնդիրների համար։",
        p2_desc: "IP տեսախցիկների հոսքերի մշակում, սթրիմինգ և ավտոմատ ձայնագրում Raspberry Pi-ի վրա։",
        p3_desc: "Համակարգային օգտակար ծրագրեր և սկրիպտներ C, C++ և Bash լեզուներով՝ առօրյա և CTF խնդիրների համար։",
        footer_txt: "// Կապ և ռեպոզիտորիաներ"
      },
      ru: {
        tag: "// SYSTEMS & SECURITY LOG",
        name: "Виген Галстян",
        role: "Linux From Scratch (LFS/BLFS) • C/C++/Bash • Raspberry Pi & Cameras • CTF",
        bio: "Системный разработчик и энтузиаст кибербезопасности. Предпочитаю собирать системы с нуля — от ядра и компиляции из исходников до работы с IP-камерами на Raspberry Pi и участия в соревнованиях CTF.",
        exp_title: "[01] Опыт и Навыки",
        exp1_head: "[0x01] Linux From Scratch (LFS) & Beyond Linux From Scratch (BLFS)",
        exp1_desc: "Сборка и настройка собственных систем Linux с нуля из исходного кода (from source) без лишних абстракций.",
        exp2_head: "[0x02] IP-камеры и Raspberry Pi",
        exp2_desc: "Практический опыт работы с <strong>IP-камерами</strong>, потоками <strong>RTSP</strong>, <strong>FFmpeg</strong> и развертывания систем стриминга и записи на базе <strong>Raspberry Pi</strong>.",
        exp3_head: "[0x03] Системное программирование на C, C++ и Bash",
        exp3_desc: "Разработка низкоуровневых утилит, сетевых инструментов и скриптов автоматизации на <strong>C</strong>, <strong>C++</strong> и <strong>Bash</strong>.",
        exp4_head: "[0x04] Соревнования Capture The Flag (CTF)",
        exp4_desc: "Участие в <strong>CTF</strong>-соревнованиях и решение задач по направлениям Web, Reverse Engineering, Forensics, Pwn и сетевой безопасности.",
        proj_title: "[02] Проекты",
        p1_desc: "Собственное окружение Linux, собранное с нуля и оптимизированное под системные задачи.",
        p2_desc: "Обработка потоков IP-камер, стриминг и автоматическая запись на базе Raspberry Pi.",
        p3_desc: "Системные утилиты и скрипты на C, C++ и Bash для повседневных и CTF-задач.",
        footer_txt: "// Контакты и репозитории"
      },
      en: {
        tag: "// SYSTEMS & SECURITY LOG",
        name: "Vigen Galstyan",
        role: "Linux From Scratch (LFS/BLFS) • C/C++/Bash • Raspberry Pi & Cameras • CTF",
        bio: "Systems programmer and cybersecurity enthusiast. I enjoy building systems from scratch — from kernel and source builds to IP camera pipelines on Raspberry Pi and competitive CTF challenges.",
        exp_title: "[01] Experience & Skills",
        exp1_head: "[0x01] Linux From Scratch (LFS) & Beyond Linux From Scratch (BLFS)",
        exp1_desc: "Building and configuring custom Linux systems from source with minimal overhead and full control.",
        exp2_head: "[0x02] IP Cameras & Raspberry Pi",
        exp2_desc: "Hands-on experience with <strong>IP cameras</strong>, <strong>RTSP</strong> streams, <strong>FFmpeg</strong>, and automated streaming/recording workflows on <strong>Raspberry Pi</strong>.",
        exp3_head: "[0x03] Systems Programming in C, C++ & Bash",
        exp3_desc: "Developing low-level tools, network utilities, and automation scripts in <strong>C</strong>, <strong>C++</strong>, and <strong>Bash</strong>.",
        exp4_head: "[0x04] Capture The Flag (CTF)",
        exp4_desc: "Competing in <strong>CTF</strong> challenges across Web, Reverse Engineering, Forensics, Pwn, and network security.",
        proj_title: "[02] Projects",
        p1_desc: "Custom Linux environment built from source and tuned for low-level system tasks.",
        p2_desc: "IP camera stream handling, live delivery, and automated recording on Raspberry Pi.",
        p3_desc: "Systems utilities and scripts written in C, C++, and Bash for daily and CTF workflows.",
        footer_txt: "// Contact & Repositories"
      }
    };

    function applyLang(lang) {
      document.documentElement.lang = lang;
      localStorage.setItem("lang", lang);

      document.querySelectorAll("[data-i18n]").forEach((el) => {
        const key = el.getAttribute("data-i18n");
        if (i18n[lang] && i18n[lang][key] !== undefined) {
          el.innerHTML = i18n[lang][key];
        }
      });

      document.querySelectorAll(".lang-btn").forEach((btn) => {
        btn.classList.toggle("active", btn.getAttribute("data-lang") === lang);
      });
    }

    document.querySelectorAll(".lang-btn").forEach((btn) => {
      btn.addEventListener("click", () => applyLang(btn.getAttribute("data-lang")));
    });

    applyLang(localStorage.getItem("lang") || "hy");
  </script>
</body>
</html>
