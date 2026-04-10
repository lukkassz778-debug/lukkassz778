# <!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Portfolio</title>
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet" />
    <style>
      :root {
        --ctp-rosewater: #f5e0dc;
        --ctp-flamingo:  #f2cdcd;
        --ctp-pink:      #f5c2e7;
        --ctp-mauve:     #cba6f7;
        --ctp-red:       #f38ba8;
        --ctp-maroon:    #eba0ac;
        --ctp-peach:     #fab387;
        --ctp-yellow:    #f9e2af;
        --ctp-green:     #a6e3a1;
        --ctp-teal:      #94e2d5;
        --ctp-sky:       #89dceb;
        --ctp-sapphire:  #74c7ec;
        --ctp-blue:      #89b4fa;
        --ctp-lavender:  #b4befe;
        --ctp-text:      #cdd6f4;
        --ctp-subtext1:  #bac2de;
        --ctp-subtext0:  #a6adc8;
        --ctp-overlay2:  #9399b2;
        --ctp-overlay1:  #7f849c;
        --ctp-overlay0:  #6c7086;
        --ctp-surface2:  #585b70;
        --ctp-surface1:  #45475a;
        --ctp-surface0:  #313244;
        --ctp-base:      #1e1e2e;
        --ctp-mantle:    #181825;
        --ctp-crust:     #11111b;
      }

      *, *::before, *::after {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
      }

      html {
        scroll-behavior: smooth;
      }

      body {
        font-family: 'Inter', sans-serif;
        background-color: var(--ctp-base);
        color: var(--ctp-text);
        line-height: 1.6;
        min-height: 100vh;
      }

      a {
        color: var(--ctp-mauve);
        text-decoration: none;
        transition: color 0.25s;
      }

      a:hover {
        color: var(--ctp-pink);
      }

      /* ── Nav ────────────────────────────────── */

      nav {
        position: fixed;
        inset: 0 0 auto 0;
        z-index: 100;
        background-color: rgba(30, 30, 46, 0.88);
        backdrop-filter: blur(14px);
        border-bottom: 1px solid var(--ctp-surface0);
      }

      .nav-inner {
        max-width: 800px;
        margin: 0 auto;
        padding: 1.1rem 2rem;
        display: flex;
        justify-content: space-between;
        align-items: center;
      }

      .logo {
        font-family: 'JetBrains Mono', monospace;
        font-size: 1rem;
        color: var(--ctp-mauve);
      }

      .nav-links {
        list-style: none;
        display: flex;
        gap: 2.25rem;
      }

      .nav-links a {
        color: var(--ctp-subtext0);
        font-size: 0.875rem;
      }

      .nav-links a:hover {
        color: var(--ctp-text);
      }

      .hamburger {
        display: none;
        flex-direction: column;
        gap: 5px;
        background: none;
        border: none;
        cursor: pointer;
        padding: 4px;
      }

      .hamburger span {
        display: block;
        width: 22px;
        height: 2px;
        background-color: var(--ctp-subtext0);
        transition: all 0.3s;
      }

      /* ── Main / Sections ────────────────────── */

      main {
        max-width: 800px;
        margin: 0 auto;
        padding: 0 2rem;
      }

      section {
        padding: 5.5rem 0;
        opacity: 0;
        transform: translateY(22px);
        transition: opacity 0.6s ease, transform 0.6s ease;
      }

      section.visible {
        opacity: 1;
        transform: none;
      }

      /* ── CORREÇÃO 1: Hero separado das outras sections ── */
      /* O hero tem animações próprias nos filhos, não precisa do observer */
      .hero {
        opacity: 1;
        transform: none;
        min-height: 100vh;
        display: flex;
        flex-direction: column;
        justify-content: center;
        padding-top: 5rem;
      }

      .hero .greeting {
        font-family: 'JetBrains Mono', monospace;
        font-size: 0.875rem;
        color: var(--ctp-mauve);
        margin-bottom: 1rem;
        letter-spacing: 0.05em;
        opacity: 0;
        animation: rise 0.7s 0.1s ease forwards;
      }

      .hero h1 {
        font-size: clamp(2rem, 5vw, 3.2rem);
        font-weight: 600;
        color: var(--ctp-text);
        line-height: 1.15;
        margin-bottom: 1.5rem;
        opacity: 0;
        animation: rise 0.7s 0.25s ease forwards;
      }

      .hero h1 .accent {
        color: var(--ctp-lavender);
      }

      .hero .tagline {
        font-size: 1.05rem;
        color: var(--ctp-subtext0);
        max-width: 500px;
        line-height: 1.75;
        margin-bottom: 2.5rem;
        opacity: 0;
        animation: rise 0.7s 0.4s ease forwards;
      }

      .cta-row {
        display: flex;
        gap: 1rem;
        flex-wrap: wrap;
        opacity: 0;
        animation: rise 0.7s 0.55s ease forwards;
      }

      .btn-primary {
        display: inline-block;
        padding: 0.7rem 1.6rem;
        background-color: var(--ctp-mauve);
        color: var(--ctp-crust);
        font-weight: 500;
        font-size: 0.875rem;
        border-radius: 8px;
        transition: background-color 0.25s, transform 0.15s;
      }

      .btn-primary:hover {
        background-color: var(--ctp-pink);
        color: var(--ctp-crust);
        transform: translateY(-2px);
      }

      .btn-ghost {
        display: inline-block;
        padding: 0.7rem 1.6rem;
        color: var(--ctp-subtext1);
        font-size: 0.875rem;
        font-weight: 500;
        border-radius: 8px;
        border: 1px solid var(--ctp-surface1);
        transition: border-color 0.25s, color 0.25s;
      }

      .btn-ghost:hover {
        border-color: var(--ctp-overlay0);
        color: var(--ctp-text);
      }

      /* ── Section labels ─────────────────────── */

      .label {
        font-family: 'JetBrains Mono', monospace;
        font-size: 0.7rem;
        color: var(--ctp-mauve);
        text-transform: uppercase;
        letter-spacing: 0.12em;
        margin-bottom: 0.9rem;
      }

      .section-title {
        font-size: 1.7rem;
        font-weight: 600;
        margin-bottom: 0.85rem;
      }

      .section-desc {
        color: var(--ctp-subtext0);
        max-width: 500px;
        margin-bottom: 2.5rem;
        line-height: 1.75;
      }

      .divider {
        border: none;
        border-top: 1px solid var(--ctp-surface0);
      }

      /* ── About ──────────────────────────────── */

      .about-grid {
        display: grid;
        grid-template-columns: 1fr 1fr;
        gap: 3rem;
        align-items: start;
      }

      .about-text p {
        color: var(--ctp-subtext1);
        margin-bottom: 1rem;
        line-height: 1.75;
      }

      .tech-list {
        list-style: none;
        display: grid;
        grid-template-columns: 1fr 1fr;
        gap: 0.4rem 0;
      }

      .tech-list li {
        color: var(--ctp-subtext0);
        font-size: 0.875rem;
        padding-left: 1.1rem;
        position: relative;
      }

      .tech-list li::before {
        content: '';
        position: absolute;
        left: 0;
        top: 50%;
        transform: translateY(-50%);
        width: 5px;
        height: 5px;
        border-radius: 50%;
        background-color: var(--ctp-mauve);
        opacity: 0.55;
      }

      /* ── Projects ───────────────────────────── */

      .projects-grid {
        display: grid;
        gap: 1.25rem;
      }

      .card {
        background-color: var(--ctp-surface0);
        border: 1px solid var(--ctp-surface1);
        border-radius: 12px;
        padding: 1.6rem;
        transition: border-color 0.25s, transform 0.2s;
      }

      .card:hover {
        border-color: var(--ctp-overlay0);
        transform: translateY(-2px);
      }

      .card-header {
        display: flex;
        justify-content: space-between;
        align-items: flex-start;
        margin-bottom: 0.6rem;
      }

      .card h3 {
        font-size: 1.05rem;
        font-weight: 500;
      }

      .card-links {
        display: flex;
        gap: 0.75rem;
      }

      .card-links a {
        color: var(--ctp-overlay1);
      }

      .card-links a:hover {
        color: var(--ctp-mauve);
      }

      .card-links svg {
        width: 17px;
        height: 17px;
        display: block;
      }

      .card p {
        color: var(--ctp-subtext0);
        font-size: 0.9rem;
        margin-bottom: 1rem;
        line-height: 1.65;
      }

      .tags {
        display: flex;
        flex-wrap: wrap;
        gap: 0.4rem;
      }

      .tag {
        font-family: 'JetBrains Mono', monospace;
        font-size: 0.68rem;
        color: var(--ctp-mauve);
        background-color: rgba(203, 166, 247, 0.1);
        padding: 0.2rem 0.65rem;
        border-radius: 99px;
      }

      /* ── Contact ────────────────────────────── */

      .contact-center {
        text-align: center;
        max-width: 480px;
        margin: 0 auto;
      }

      .contact-center .section-desc {
        margin: 0 auto 2rem;
      }

      .social-row {
        display: flex;
        justify-content: center;
        gap: 1.25rem;
        margin-top: 2rem;
      }

      .social-btn {
        display: flex;
        align-items: center;
        justify-content: center;
        width: 42px;
        height: 42px;
        border-radius: 10px;
        border: 1px solid var(--ctp-surface1);
        color: var(--ctp-subtext0);
        transition: border-color 0.25s, color 0.25s, transform 0.2s;
      }

      .social-btn:hover {
        border-color: var(--ctp-mauve);
        color: var(--ctp-mauve);
        transform: translateY(-2px);
      }

      .social-btn svg {
        width: 17px;
        height: 17px;
      }

      /* ── Footer ─────────────────────────────── */

      footer {
        text-align: center;
        padding: 2.5rem 2rem;
        border-top: 1px solid var(--ctp-surface0);
      }

      footer p {
        font-family: 'JetBrains Mono', monospace;
        font-size: 0.72rem;
        color: var(--ctp-overlay0);
      }

      /* ── Animations ─────────────────────────── */

      @keyframes rise {
        from { opacity: 0; transform: translateY(18px); }
        to   { opacity: 1; transform: none; }
      }

      /* ── CORREÇÃO 4: Respeitar prefers-reduced-motion ── */
      @media (prefers-reduced-motion: reduce) {
        *, *::before, *::after {
          animation: none !important;
          transition: none !important;
        }

        .hero .greeting,
        .hero h1,
        .hero .tagline,
        .cta-row {
          opacity: 1;
        }
      }

      /* ── Responsive ─────────────────────────── */

      @media (max-width: 640px) {
        .about-grid {
          grid-template-columns: 1fr;
          gap: 2rem;
        }

        .nav-links {
          display: none;
          position: absolute;
          top: 100%;
          left: 0;
          right: 0;
          flex-direction: column;
          padding: 1rem 2rem;
          gap: 0.75rem;
          background-color: rgba(30, 30, 46, 0.97);
          backdrop-filter: blur(14px);
          border-bottom: 1px solid var(--ctp-surface0);
        }

        .nav-links.open {
          display: flex;
        }

        .hamburger {
          display: flex;
        }

        section {
          padding: 4rem 0;
        }
      }
    </style>
  </head>
  <body>

    <!-- Nav -->
    <nav>
      <div class="nav-inner">
        <span class="logo">~/portfolio</span>
        <ul class="nav-links" id="navLinks">
          <li><a href="#about"    onclick="closeMenu()">About</a></li>
          <li><a href="#projects" onclick="closeMenu()">Projects</a></li>
          <li><a href="#contact"  onclick="closeMenu()">Contact</a></li>
        </ul>
        <!-- CORREÇÃO 2: aria-expanded adicionado ao hamburger -->
        <button
          class="hamburger"
          id="hamburger"
          onclick="toggleMenu()"
          aria-label="Toggle menu"
          aria-expanded="false"
          aria-controls="navLinks"
        >
          <span></span><span></span><span></span>
        </button>
      </div>
    </nav>

    <main>

      <!-- Hero -->
      <!-- CORREÇÃO 1: Removido class="visible" — o hero tem opacity:1 via CSS próprio -->
      <section class="hero" id="hero">
        <p class="greeting">Hello, I'm</p>
        <h1>Lucas Santos<span class="accent">.</span></h1>
        <p class="tagline">
          A developer who crafts clean, thoughtful digital experiences.
          I enjoy turning ideas into elegant, functional code.
        </p>
        <div class="cta-row">
          <a href="#projects" class="btn-primary">View my work</a>
          <a href="#contact"  class="btn-ghost">Get in touch</a>
        </div>
      </section>

      <hr class="divider" />

      <!-- About -->
      <section id="about">
        <p class="label">About</p>
        <h2 class="section-title">A bit about me</h2>
        <div class="about-grid">
          <div class="about-text">
            <p>
              I'm a software developer passionate about building things that live
              on the web. I focus on creating accessible, performant, and visually
              polished applications.
            </p>
            <p>
              When I'm not coding, you can find me reading, exploring new music,
              or experimenting with design tools.
            </p>
          </div>
          <div>
            <p class="label" style="margin-top:0">Technologies</p>
            <ul class="tech-list">
              <li>JavaScript</li>
              <li>TypeScript</li>
              <li>React</li>
              <li>Node.js</li>
              <li>Python</li>
              <li>PostgreSQL</li>
              <li>Git</li>
              <li>Figma</li>
            </ul>
          </div>
        </div>
      </section>

      <hr class="divider" />

      <!-- Projects -->
      <section id="projects">
        <p class="label">Projects</p>
        <h2 class="section-title">Things I've built</h2>
        <p class="section-desc">A selection of projects I've worked on. Each one taught me something new.</p>

        <div class="projects-grid">

          <div class="card">
            <div class="card-header">
              <h3>Task Flow</h3>
              <div class="card-links">
                <a href="https://github.com/lukkassz778-debug" target="_blank" rel="noopener noreferrer" aria-label="GitHub">
                  <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M9 19c-5 1.5-5-2.5-7-3m14 6v-3.87a3.37 3.37 0 0 0-.94-2.61c3.14-.35 6.44-1.54 6.44-7A5.44 5.44 0 0 0 20 4.77 5.07 5.07 0 0 0 19.91 1S18.73.65 16 2.48a13.38 13.38 0 0 0-7 0C6.27.65 5.09 1 5.09 1A5.07 5.07 0 0 0 5 4.77a5.44 5.44 0 0 0-1.5 3.78c0 5.42 3.3 6.61 6.44 7A3.37 3.37 0 0 0 9 18.13V22"/></svg>
                </a>
                <!-- CORREÇÃO 3: Link "live site" sem URL real removido -->
              </div>
            </div>
            <p>A minimal task management app with drag-and-drop boards, real-time sync, and keyboard shortcuts for power users.</p>
            <div class="tags">
              <span class="tag">React</span>
              <span class="tag">TypeScript</span>
              <span class="tag">PostgreSQL</span>
            </div>
          </div>

          <div class="card">
            <div class="card-header">
              <h3>Palette Lab</h3>
              <div class="card-links">
                <a href="https://github.com/lukkassz778-debug" target="_blank" rel="noopener noreferrer" aria-label="GitHub">
                  <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M9 19c-5 1.5-5-2.5-7-3m14 6v-3.87a3.37 3.37 0 0 0-.94-2.61c3.14-.35 6.44-1.54 6.44-7A5.44 5.44 0 0 0 20 4.77 5.07 5.07 0 0 0 19.91 1S18.73.65 16 2.48a13.38 13.38 0 0 0-7 0C6.27.65 5.09 1 5.09 1A5.07 5.07 0 0 0 5 4.77a5.44 5.44 0 0 0-1.5 3.78c0 5.42 3.3 6.61 6.44 7A3.37 3.37 0 0 0 9 18.13V22"/></svg>
                </a>
                <!-- CORREÇÃO 3: Link "live site" sem URL real removido -->
              </div>
            </div>
            <p>A color palette generator that creates harmonious schemes from images using k-means clustering.</p>
            <div class="tags">
              <span class="tag">Python</span>
              <span class="tag">Canvas API</span>
              <span class="tag">WebAssembly</span>
            </div>
          </div>

          <div class="card">
            <div class="card-header">
              <h3>Whisper Notes</h3>
              <div class="card-links">
                <a href="https://github.com/lukkassz778-debug" target="_blank" rel="noopener noreferrer" aria-label="GitHub">
                  <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M9 19c-5 1.5-5-2.5-7-3m14 6v-3.87a3.37 3.37 0 0 0-.94-2.61c3.14-.35 6.44-1.54 6.44-7A5.44 5.44 0 0 0 20 4.77 5.07 5.07 0 0 0 19.91 1S18.73.65 16 2.48a13.38 13.38 0 0 0-7 0C6.27.65 5.09 1 5.09 1A5.07 5.07 0 0 0 5 4.77a5.44 5.44 0 0 0-1.5 3.78c0 5.42 3.3 6.61 6.44 7A3.37 3.37 0 0 0 9 18.13V22"/></svg>
                </a>
              </div>
            </div>
            <p>A distraction-free markdown note-taking app with local-first storage and instant search across all notes.</p>
            <div class="tags">
              <span class="tag">JavaScript</span>
              <span class="tag">IndexedDB</span>
              <span class="tag">Markdown</span>
            </div>
          </div>

        </div>
      </section>

      <hr class="divider" />

      <!-- Contact -->
      <section id="contact">
        <div class="contact-center">
          <p class="label">Contact</p>
          <h2 class="section-title">Let's connect</h2>
          <p class="section-desc">
            I'm always open to new opportunities and interesting conversations.
            Feel free to reach out.
          </p>
          <a href="mailto:lukkassz778@gmail.com" class="btn-primary">Say hello</a>

          <div class="social-row">
            <a href="https://github.com/lukkassz778-debug" target="_blank" rel="noopener noreferrer" class="social-btn" aria-label="GitHub">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M9 19c-5 1.5-5-2.5-7-3m14 6v-3.87a3.37 3.37 0 0 0-.94-2.61c3.14-.35 6.44-1.54 6.44-7A5.44 5.44 0 0 0 20 4.77 5.07 5.07 0 0 0 19.91 1S18.73.65 16 2.48a13.38 13.38 0 0 0-7 0C6.27.65 5.09 1 5.09 1A5.07 5.07 0 0 0 5 4.77a5.44 5.44 0 0 0-1.5 3.78c0 5.42 3.3 6.61 6.44 7A3.37 3.37 0 0 0 9 18.13V22"/></svg>
            </a>
            <!-- CORREÇÃO 3: Links de redes sem URL real removidos — adicione quando tiver -->
            <!-- <a href="#" class="social-btn" aria-label="LinkedIn">...</a> -->
            <!-- <a href="#" class="social-btn" aria-label="X / Twitter">...</a> -->
            <a href="mailto:lukkassz778@gmail.com" class="social-btn" aria-label="Email">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="4" width="20" height="16" rx="2"/><path d="m22 7-8.97 5.7a1.94 1.94 0 0 1-2.06 0L2 7"/></svg>
            </a>
          </div>
        </div>
      </section>

    </main>

    <footer>
      <p>Built with care &middot; 2025</p>
    </footer>

    <script>
      // ── CORREÇÃO 2: toggleMenu atualiza aria-expanded ──
      function toggleMenu() {
        const nav = document.getElementById('navLinks');
        const btn = document.getElementById('hamburger');
        const isOpen = nav.classList.toggle('open');
        btn.setAttribute('aria-expanded', isOpen ? 'true' : 'false');
      }

      function closeMenu() {
        document.getElementById('navLinks').classList.remove('open');
        document.getElementById('hamburger').setAttribute('aria-expanded', 'false');
      }

      // ── CORREÇÃO 4: Fechar menu ao clicar fora ──
      document.addEventListener('click', function (e) {
        const nav = document.querySelector('nav');
        const navLinks = document.getElementById('navLinks');
        if (!nav.contains(e.target) && navLinks.classList.contains('open')) {
          closeMenu();
        }
      });

      // ── CORREÇÃO 1: Observer ignora o hero (já visível via CSS) ──
      const observer = new IntersectionObserver(
        (entries) => entries.forEach(e => {
          if (e.isIntersecting) e.target.classList.add('visible');
        }),
        { threshold: 0.15 }
      );

      document.querySelectorAll('section:not(.hero)').forEach(s => observer.observe(s));
    </script>

  </body>
</html>
