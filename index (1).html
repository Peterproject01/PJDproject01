<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Blogr — A Modern Publishing Platform</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Overpass:wght@300;600&family=Ubuntu:wght@400;500;700&display=swap" rel="stylesheet" />
  <style>
    /* ── CSS Reset & Variables ── */
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --clr-red-light: hsl(356, 100%, 66%);
      --clr-red-vlight: hsl(355, 100%, 74%);
      --clr-blue-dark: hsl(208, 49%, 24%);
      --clr-white: hsl(0, 0%, 100%);
      --clr-footer-bg: hsl(240, 10%, 16%);
      --clr-footer-text: hsl(240, 2%, 79%);
      --clr-body-copy: hsl(207, 13%, 34%);
      --clr-headings: hsl(208, 49%, 24%);
      --gradient-hero: linear-gradient(135deg, hsl(13, 100%, 72%), hsl(353, 100%, 62%));
      --gradient-body: linear-gradient(135deg, hsl(237, 17%, 21%), hsl(237, 23%, 32%));
      --font-overpass: 'Overpass', sans-serif;
      --font-ubuntu: 'Ubuntu', sans-serif;
      --transition: 0.25s ease;
      --max-w: 1110px;
    }

    html { scroll-behavior: smooth; }

    body {
      font-family: var(--font-overpass);
      font-size: 1rem;
      color: var(--clr-body-copy);
      line-height: 1.7;
      overflow-x: hidden;
    }

    img { display: block; max-width: 100%; }
    a { text-decoration: none; color: inherit; }
    ul { list-style: none; }

    .container {
      width: min(var(--max-w), 100% - 3rem);
      margin-inline: auto;
    }

    /* ── HEADER / NAV ── */
    header {
      background: var(--gradient-hero);
      border-radius: 0 0 0 6rem;
      overflow: visible;
      position: relative;
    }

    .nav-bar {
      display: flex;
      align-items: center;
      gap: 3rem;
      padding: 3.5rem 0 0;
    }

    .nav-logo {
      font-family: var(--font-ubuntu);
      font-size: 1.75rem;
      font-weight: 700;
      color: var(--clr-white);
      letter-spacing: -1px;
      flex-shrink: 0;
    }
    .nav-logo span { color: var(--clr-red-vlight); }

    /* Desktop nav */
    .nav-links {
      display: flex;
      align-items: center;
      gap: 2rem;
      flex: 1;
    }

    .nav-group {
      position: relative;
    }

    .nav-group-btn {
      background: none;
      border: none;
      cursor: pointer;
      font-family: var(--font-overpass);
      font-size: 0.9375rem;
      font-weight: 600;
      color: hsla(0,0%,100%,0.75);
      display: flex;
      align-items: center;
      gap: 0.4rem;
      transition: color var(--transition);
      padding: 0;
    }
    .nav-group-btn:hover { color: var(--clr-white); }

    .nav-group-btn .chevron {
      width: 10px;
      height: 7px;
      transition: transform var(--transition);
    }
    .nav-group.open .chevron { transform: rotate(180deg); }

    .dropdown {
      position: absolute;
      top: calc(100% + 1rem);
      left: 50%;
      transform: translateX(-50%);
      background: var(--clr-white);
      border-radius: 0.3rem;
      padding: 1.5rem;
      min-width: 160px;
      box-shadow: 0 20px 40px rgba(0,0,0,0.2);
      opacity: 0;
      pointer-events: none;
      transform: translateX(-50%) translateY(-8px);
      transition: opacity var(--transition), transform var(--transition);
      z-index: 100;
    }
    .nav-group.open .dropdown {
      opacity: 1;
      pointer-events: all;
      transform: translateX(-50%) translateY(0);
    }
    .dropdown li + li { margin-top: 0.75rem; }
    .dropdown a {
      font-size: 0.875rem;
      font-weight: 600;
      color: var(--clr-headings);
      white-space: nowrap;
      transition: color var(--transition);
    }
    .dropdown a:hover { color: var(--clr-red-light); }

    .nav-auth {
      margin-left: auto;
      display: flex;
      align-items: center;
      gap: 1.5rem;
    }

    .btn-login {
      font-family: var(--font-ubuntu);
      font-weight: 700;
      font-size: 0.9375rem;
      color: var(--clr-white);
      transition: color var(--transition);
    }
    .btn-login:hover { color: rgba(255,255,255,0.7); }

    .btn-signup {
      font-family: var(--font-ubuntu);
      font-weight: 700;
      font-size: 0.9375rem;
      background: var(--clr-white);
      color: var(--clr-red-light);
      padding: 0.75rem 1.75rem;
      border-radius: 2rem;
      transition: background var(--transition), color var(--transition);
    }
    .btn-signup:hover {
      background: var(--clr-red-vlight);
      color: var(--clr-white);
    }

    /* Hamburger */
    .hamburger {
      display: none;
      background: none;
      border: none;
      cursor: pointer;
      margin-left: auto;
      padding: 0.25rem;
    }
    .hamburger span {
      display: block;
      width: 28px;
      height: 3px;
      background: var(--clr-white);
      border-radius: 2px;
      transition: transform var(--transition), opacity var(--transition);
    }
    .hamburger span + span { margin-top: 5px; }
    .hamburger.open span:nth-child(1) { transform: rotate(45deg) translate(5px, 5.5px); }
    .hamburger.open span:nth-child(2) { opacity: 0; }
    .hamburger.open span:nth-child(3) { transform: rotate(-45deg) translate(5px, -5.5px); }

    /* Mobile menu */
    .mobile-menu {
      display: none;
      position: absolute;
      top: 5.5rem;
      left: 1.5rem;
      right: 1.5rem;
      background: var(--clr-white);
      border-radius: 0.5rem;
      padding: 2rem;
      box-shadow: 0 20px 40px rgba(0,0,0,0.25);
      z-index: 200;
      text-align: center;
    }
    .mobile-menu.open { display: block; }

    .mobile-group-btn {
      background: none;
      border: none;
      cursor: pointer;
      font-family: var(--font-overpass);
      font-size: 1.125rem;
      font-weight: 600;
      color: var(--clr-headings);
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 0.4rem;
      width: 100%;
      padding: 0.75rem 0;
    }
    .mobile-group-btn .chevron { transition: transform var(--transition); }
    .mobile-group.open .mobile-group-btn .chevron { transform: rotate(180deg); }

    .mobile-dropdown {
      background: hsl(0,0%,96%);
      border-radius: 0.3rem;
      padding: 1rem;
      margin-bottom: 0.5rem;
      display: none;
    }
    .mobile-group.open .mobile-dropdown { display: block; }
    .mobile-dropdown a {
      display: block;
      padding: 0.4rem 0;
      font-size: 0.9375rem;
      font-weight: 600;
      color: var(--clr-body-copy);
    }

    .mobile-divider {
      border: none;
      border-top: 1px solid hsl(0,0%,88%);
      margin: 1.25rem 0;
    }

    .mobile-auth { display: flex; flex-direction: column; align-items: center; gap: 1rem; }
    .mobile-auth .btn-login { color: var(--clr-headings); font-size: 1.125rem; }
    .mobile-auth .btn-signup-mobile {
      font-family: var(--font-ubuntu);
      font-weight: 700;
      font-size: 1.125rem;
      background: var(--gradient-hero);
      color: var(--clr-white);
      padding: 0.9rem 3rem;
      border-radius: 2rem;
    }

    /* ── HERO ── */
    .hero {
      text-align: center;
      padding: 6rem 0 10rem;
      color: var(--clr-white);
    }

    .hero-welcome-label {
      display: inline-block;
      font-family: var(--font-ubuntu);
      font-size: 0.8rem;
      font-weight: 700;
      letter-spacing: 0.18em;
      text-transform: uppercase;
      color: rgba(255,255,255,0.75);
      background: rgba(255,255,255,0.12);
      border: 1px solid rgba(255,255,255,0.25);
      border-radius: 2rem;
      padding: 0.35rem 1.1rem;
      margin-bottom: 1.25rem;
      animation: fadeUp 0.6s ease both;
    }

    .hero h1 {
      font-family: var(--font-overpass);
      font-size: clamp(2.2rem, 5vw, 4rem);
      font-weight: 300;
      line-height: 1.2;
      margin-bottom: 1.25rem;
      animation: fadeUp 0.8s ease both;
    }

    .hero-note {
      font-size: 0.85rem;
      font-weight: 300;
      letter-spacing: 0.06em;
      color: rgba(255,255,255,0.65);
      margin-bottom: 2.5rem;
      animation: fadeUp 0.8s 0.25s ease both;
    }

    .hero-btns {
      display: flex;
      justify-content: center;
      gap: 1rem;
      flex-wrap: wrap;
      animation: fadeUp 0.8s 0.3s ease both;
    }

    .btn-start {
      font-family: var(--font-ubuntu);
      font-weight: 700;
      font-size: 1rem;
      background: var(--clr-white);
      color: var(--clr-red-light);
      padding: 0.9rem 1.75rem;
      border-radius: 2rem;
      transition: background var(--transition), color var(--transition);
    }
    .btn-start:hover { background: var(--clr-red-vlight); color: var(--clr-white); }

    .btn-learn {
      font-family: var(--font-ubuntu);
      font-weight: 700;
      font-size: 1rem;
      border: 2px solid var(--clr-white);
      color: var(--clr-white);
      padding: 0.9rem 1.75rem;
      border-radius: 2rem;
      transition: background var(--transition), color var(--transition);
    }
    .btn-learn:hover { background: var(--clr-white); color: var(--clr-red-light); }

    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(24px); }
      to   { opacity: 1; transform: translateY(0); }
    }

    /* ── SECTION: DESIGNED FOR THE FUTURE ── */
    .section-future {
      padding: 9rem 0 9rem;
      position: relative;
      overflow: hidden;
    }

    .section-future h2 {
      font-family: var(--font-overpass);
      font-size: clamp(1.6rem, 3vw, 2.5rem);
      font-weight: 600;
      color: var(--clr-headings);
      text-align: center;
      margin-bottom: 5rem;
    }

    .future-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      align-items: center;
      gap: 2rem;
    }

    .future-text { padding-right: 2rem; }

    .feature-block + .feature-block { margin-top: 2.5rem; }

    .feature-block h3 {
      font-family: var(--font-overpass);
      font-size: 1.4rem;
      font-weight: 600;
      color: var(--clr-headings);
      margin-bottom: 0.75rem;
    }

    .feature-block p {
      font-size: 1rem;
      line-height: 1.75;
      color: var(--clr-body-copy);
    }

    .future-illustration {
      position: relative;
    }

    /* SVG-based illustration placeholder with real visual */
    .illus-phone {
      width: 100%;
      max-width: 480px;
      margin-left: auto;
    }

    /* ── SECTION: STATE OF THE ART (dark) ── */
    .section-state {
      background: var(--gradient-body);
      border-radius: 0 6rem 0 6rem;
      padding: 8rem 0;
      color: var(--clr-white);
      position: relative;
      overflow: hidden;
    }

    .state-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      align-items: center;
      gap: 4rem;
    }

    .state-illustration {
      position: relative;
    }

    .state-text h2 {
      font-family: var(--font-overpass);
      font-size: clamp(1.6rem, 3vw, 2.25rem);
      font-weight: 600;
      margin-bottom: 1.5rem;
    }

    .state-text p { opacity: 0.85; line-height: 1.75; }

    /* ── SECTION: SIMPLE & FREE ── */
    .section-simple {
      padding: 9rem 0;
      position: relative;
      overflow: hidden;
    }

    .simple-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      align-items: center;
      gap: 4rem;
    }

    .simple-text h2 {
      font-family: var(--font-overpass);
      font-size: clamp(1.6rem, 3vw, 2.25rem);
      font-weight: 600;
      color: var(--clr-headings);
      margin-bottom: 1.5rem;
    }

    .simple-text p { color: var(--clr-body-copy); line-height: 1.75; }
    .simple-text p + p { margin-top: 1.5rem; }

    .simple-illustration {
      position: relative;
    }

    /* ── Inline SVG illustrations ── */
    .illus-svg {
      width: 100%;
      height: auto;
      border-radius: 0.5rem;
    }

    /* ── FOOTER ── */
    footer {
      background: var(--clr-footer-bg);
      border-radius: 0 6rem 0 0;
      padding: 4.5rem 0;
      color: var(--clr-footer-text);
    }

    .footer-grid {
      display: grid;
      grid-template-columns: auto 1fr 1fr 1fr;
      gap: 4rem;
      align-items: start;
    }

    .footer-logo {
      font-family: var(--font-ubuntu);
      font-size: 1.75rem;
      font-weight: 700;
      color: var(--clr-white);
      letter-spacing: -1px;
    }
    .footer-logo span { color: var(--clr-red-light); }

    .footer-col h4 {
      font-family: var(--font-ubuntu);
      font-size: 0.875rem;
      font-weight: 700;
      color: var(--clr-white);
      text-transform: capitalize;
      margin-bottom: 1.25rem;
    }

    .footer-col a {
      display: block;
      font-size: 0.875rem;
      color: var(--clr-footer-text);
      margin-bottom: 0.6rem;
      transition: color var(--transition);
    }
    .footer-col a:hover { color: var(--clr-white); }

    /* ── Responsive ── */
    @media (max-width: 960px) {
      .future-grid,
      .state-grid,
      .simple-grid { grid-template-columns: 1fr; }

      .future-text { padding-right: 0; order: 2; }
      .future-illustration { order: 1; margin-bottom: 3rem; }
      .illus-phone { margin: 0 auto; }

      .state-illustration { order: 2; }
      .state-text { order: 1; }

      .simple-illustration { order: 1; margin-bottom: 2rem; }
      .simple-text { order: 2; }

      .footer-grid {
        grid-template-columns: 1fr 1fr;
        gap: 2.5rem;
      }
      .footer-logo { grid-column: 1 / -1; }
    }

    @media (max-width: 640px) {
      .nav-links, .nav-auth { display: none; }
      .hamburger { display: flex; flex-direction: column; }

      header { border-radius: 0 0 0 4rem; }
      .section-state { border-radius: 0 4rem 0 4rem; }
      footer { border-radius: 0 4rem 0 0; }

      .hero { padding: 4rem 0 8rem; }

      .section-future,
      .section-simple { padding: 6rem 0; }

      .section-future h2 { margin-bottom: 3rem; }

      .footer-grid { grid-template-columns: 1fr; text-align: center; }
      .footer-logo { grid-column: auto; }

      .state-grid { gap: 3rem; }
    }

    /* ── Scroll reveal ── */
    .reveal {
      opacity: 0;
      transform: translateY(30px);
      transition: opacity 0.65s ease, transform 0.65s ease;
    }
    .reveal.visible {
      opacity: 1;
      transform: translateY(0);
    }
  </style>
</head>
<body>

<!-- ════════════════════════════════
     HEADER
════════════════════════════════ -->
<header>
  <div class="container">
    <nav class="nav-bar" aria-label="Main navigation">

      <!-- Logo -->
      <a href="#" class="nav-logo" aria-label="Blogr home">Bl<span>o</span>gr</a>

      <!-- Desktop nav groups -->
      <ul class="nav-links" role="menubar">
        <li class="nav-group" role="none">
          <button class="nav-group-btn" role="menuitem" aria-haspopup="true" aria-expanded="false">
            Product
            <svg class="chevron" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 10 7" fill="none">
              <path d="M1 1l4 4 4-4" stroke="#fff" stroke-width="2" stroke-linecap="round"/>
            </svg>
          </button>
          <ul class="dropdown" role="menu" aria-label="Product">
            <li><a href="#" role="menuitem">Overview</a></li>
            <li><a href="#" role="menuitem">Pricing</a></li>
            <li><a href="#" role="menuitem">Marketplace</a></li>
            <li><a href="#" role="menuitem">Features</a></li>
            <li><a href="#" role="menuitem">Integrations</a></li>
          </ul>
        </li>
        <li class="nav-group" role="none">
          <button class="nav-group-btn" role="menuitem" aria-haspopup="true" aria-expanded="false">
            Company
            <svg class="chevron" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 10 7" fill="none">
              <path d="M1 1l4 4 4-4" stroke="#fff" stroke-width="2" stroke-linecap="round"/>
            </svg>
          </button>
          <ul class="dropdown" role="menu" aria-label="Company">
            <li><a href="#" role="menuitem">About</a></li>
            <li><a href="#" role="menuitem">Team</a></li>
            <li><a href="#" role="menuitem">Blog</a></li>
            <li><a href="#" role="menuitem">Careers</a></li>
          </ul>
        </li>
        <li class="nav-group" role="none">
          <button class="nav-group-btn" role="menuitem" aria-haspopup="true" aria-expanded="false">
            Connect
            <svg class="chevron" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 10 7" fill="none">
              <path d="M1 1l4 4 4-4" stroke="#fff" stroke-width="2" stroke-linecap="round"/>
            </svg>
          </button>
          <ul class="dropdown" role="menu" aria-label="Connect">
            <li><a href="#" role="menuitem">Contact</a></li>
            <li><a href="#" role="menuitem">Newsletter</a></li>
            <li><a href="#" role="menuitem">LinkedIn</a></li>
          </ul>
        </li>
      </ul>

      <!-- Desktop auth -->
      <div class="nav-auth">
        <button class="btn-login" id="loginBtn" onclick="openModal()">Login</button>
      </div>

      <!-- Hamburger (mobile) -->
      <button class="hamburger" id="hamburger" aria-label="Toggle navigation" aria-expanded="false">
        <span></span><span></span><span></span>
      </button>
    </nav>

    <!-- Mobile menu -->
    <nav class="mobile-menu" id="mobileMenu" aria-label="Mobile navigation" aria-hidden="true">
      <ul>
        <li class="mobile-group">
          <button class="mobile-group-btn" aria-expanded="false">
            Product
            <svg class="chevron" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 10 7" fill="none" width="10">
              <path d="M1 1l4 4 4-4" stroke="#FF525D" stroke-width="2" stroke-linecap="round"/>
            </svg>
          </button>
          <ul class="mobile-dropdown">
            <li><a href="#">Overview</a></li>
            <li><a href="#">Pricing</a></li>
            <li><a href="#">Marketplace</a></li>
            <li><a href="#">Features</a></li>
            <li><a href="#">Integrations</a></li>
          </ul>
        </li>
        <li class="mobile-group">
          <button class="mobile-group-btn" aria-expanded="false">
            Company
            <svg class="chevron" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 10 7" fill="none" width="10">
              <path d="M1 1l4 4 4-4" stroke="#FF525D" stroke-width="2" stroke-linecap="round"/>
            </svg>
          </button>
          <ul class="mobile-dropdown">
            <li><a href="#">About</a></li>
            <li><a href="#">Team</a></li>
            <li><a href="#">Blog</a></li>
            <li><a href="#">Careers</a></li>
          </ul>
        </li>
        <li class="mobile-group">
          <button class="mobile-group-btn" aria-expanded="false">
            Connect
            <svg class="chevron" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 10 7" fill="none" width="10">
              <path d="M1 1l4 4 4-4" stroke="#FF525D" stroke-width="2" stroke-linecap="round"/>
            </svg>
          </button>
          <ul class="mobile-dropdown">
            <li><a href="#">Contact</a></li>
            <li><a href="#">Newsletter</a></li>
            <li><a href="#">LinkedIn</a></li>
          </ul>
        </li>
      </ul>
      <hr class="mobile-divider" />
      <div class="mobile-auth">
        <button class="btn-login" onclick="openModal(); document.getElementById('hamburger').click()">Login</button>
      </div>
    </nav>

    <!-- Hero content -->
    <div class="hero">
      <p class="hero-welcome-label">Welcome to Blogr</p>
      <h1>Your story deserves<br>to be heard</h1>
      <p class="hero-note">✦ No experience needed. No cost. Just you and your words. ✦</p>

    </div>
  </div>
</header>


<!-- ════════════════════════════════
     SECTION: DESIGNED FOR THE FUTURE
════════════════════════════════ -->
<section class="section-future" aria-labelledby="future-heading">
  <div class="container">
    <h2 id="future-heading" class="reveal">Designed for the future</h2>
    <div class="future-grid">

      <div class="future-text">
        <div class="feature-block reveal">
          <h3>Introducing an extensible editor</h3>
          <p>Blogr features an exceedingly intuitive interface which lets you focus on one thing: creating content. The editor supports management of multiple blogs and makes it easy for you to apply unique settings to each.</p>
        </div>
        <div class="feature-block reveal">
          <h3>Robust content management</h3>
          <p>Flexible content management enables users to easily move through posts. Increase the usability of your blog by adding customized categories, sections, format, or flow. No matter how you want to organise your blog, it's your call.</p>
        </div>
      </div>

      <div class="future-illustration reveal">
        <!-- Inline SVG illustration: editor mockup -->
        <svg class="illus-svg illus-phone" viewBox="0 0 540 430" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
          <defs>
            <linearGradient id="gEditor" x1="0" y1="0" x2="1" y2="1">
              <stop offset="0%" stop-color="hsl(13,100%,72%)" stop-opacity="0.15"/>
              <stop offset="100%" stop-color="hsl(353,100%,62%)" stop-opacity="0.08"/>
            </linearGradient>
            <filter id="shadow1">
              <feDropShadow dx="0" dy="8" stdDeviation="20" flood-color="rgba(0,0,0,0.12)"/>
            </filter>
          </defs>
          <!-- Main card -->
          <rect x="60" y="20" width="420" height="390" rx="16" fill="white" filter="url(#shadow1)"/>
          <!-- Top bar -->
          <rect x="60" y="20" width="420" height="52" rx="16" fill="hsl(208,49%,24%)"/>
          <rect x="60" y="52" width="420" height="20" fill="hsl(208,49%,24%)"/>
          <!-- Dots -->
          <circle cx="94" cy="46" r="6" fill="hsl(356,100%,66%)"/>
          <circle cx="114" cy="46" r="6" fill="hsl(50,100%,60%)"/>
          <circle cx="134" cy="46" r="6" fill="hsl(140,60%,55%)"/>
          <!-- URL bar -->
          <rect x="160" y="34" width="220" height="24" rx="12" fill="rgba(255,255,255,0.15)"/>
          <text x="270" y="50" font-size="10" fill="rgba(255,255,255,0.7)" text-anchor="middle" font-family="Ubuntu, sans-serif">blogr.app/editor</text>
          <!-- Toolbar -->
          <rect x="60" y="72" width="420" height="40" fill="hsl(0,0%,97%)"/>
          <rect x="80" y="84" width="30" height="16" rx="4" fill="hsl(208,49%,24%)"/>
          <text x="95" y="95" font-size="9" fill="white" text-anchor="middle" font-weight="bold" font-family="Ubuntu,sans-serif">B</text>
          <rect x="118" y="84" width="30" height="16" rx="4" fill="hsl(0,0%,90%)"/>
          <text x="133" y="95" font-size="9" fill="#666" text-anchor="middle" font-family="Ubuntu,sans-serif" font-style="italic">I</text>
          <rect x="156" y="84" width="30" height="16" rx="4" fill="hsl(0,0%,90%)"/>
          <text x="171" y="95" font-size="9" fill="#666" text-anchor="middle" font-family="Ubuntu,sans-serif">U̲</text>
          <line x1="200" y1="82" x2="200" y2="100" stroke="hsl(0,0%,80%)" stroke-width="1"/>
          <rect x="210" y="84" width="30" height="16" rx="4" fill="hsl(0,0%,90%)"/>
          <text x="225" y="95" font-size="8" fill="#666" text-anchor="middle" font-family="Ubuntu,sans-serif">H1</text>
          <rect x="248" y="84" width="30" height="16" rx="4" fill="hsl(0,0%,90%)"/>
          <text x="263" y="95" font-size="8" fill="#666" text-anchor="middle" font-family="Ubuntu,sans-serif">H2</text>
          <!-- Editor content area -->
          <rect x="80" y="130" width="300" height="14" rx="3" fill="hsl(208,49%,24%)" opacity="0.85"/>
          <rect x="80" y="158" width="360" height="8" rx="2" fill="hsl(0,0%,82%)"/>
          <rect x="80" y="174" width="340" height="8" rx="2" fill="hsl(0,0%,82%)"/>
          <rect x="80" y="190" width="355" height="8" rx="2" fill="hsl(0,0%,82%)"/>
          <rect x="80" y="206" width="280" height="8" rx="2" fill="hsl(0,0%,82%)"/>
          <!-- Section break -->
          <rect x="80" y="230" width="380" height="1" fill="hsl(0,0%,90%)"/>
          <!-- Image placeholder -->
          <rect x="80" y="248" width="170" height="100" rx="8" fill="url(#gEditor)" stroke="hsl(0,0%,88%)" stroke-width="1"/>
          <text x="165" y="303" font-size="11" fill="hsl(208,49%,24%)" text-anchor="middle" opacity="0.5" font-family="Ubuntu,sans-serif">📷 image</text>
          <!-- Text beside image -->
          <rect x="264" y="254" width="176" height="8" rx="2" fill="hsl(0,0%,82%)"/>
          <rect x="264" y="270" width="160" height="8" rx="2" fill="hsl(0,0%,82%)"/>
          <rect x="264" y="286" width="172" height="8" rx="2" fill="hsl(0,0%,82%)"/>
          <rect x="264" y="302" width="140" height="8" rx="2" fill="hsl(0,0%,82%)"/>
          <rect x="264" y="318" width="168" height="8" rx="2" fill="hsl(0,0%,82%)"/>
          <!-- Cursor -->
          <rect x="265" y="334" width="2" height="16" rx="1" fill="hsl(356,100%,66%)">
            <animate attributeName="opacity" values="1;0;1" dur="1s" repeatCount="indefinite"/>
          </rect>
          <!-- Bottom publish bar -->
          <rect x="60" y="370" width="420" height="40" rx="0" fill="hsl(0,0%,97%)"/>
          <rect x="60" y="370" width="420" height="2" fill="hsl(0,0%,90%)"/>
          <rect x="60" y="382" width="420" height="28" rx="0" fill="hsl(0,0%,97%)"/>
          <rect x="370" y="378" width="90" height="24" rx="12" fill="hsl(356,100%,66%)"/>
          <text x="415" y="393" font-size="10" fill="white" text-anchor="middle" font-family="Ubuntu,sans-serif" font-weight="700">Publish</text>
        </svg>
      </div>
    </div>
  </div>
</section>


<!-- ════════════════════════════════
     SECTION: STATE OF THE ART (dark)
════════════════════════════════ -->
<section class="section-state" aria-labelledby="state-heading">
  <div class="container">
    <div class="state-grid">

      <div class="state-illustration reveal">
        <!-- SVG: glowing orb / circles illustration -->
        <svg viewBox="0 0 540 430" xmlns="http://www.w3.org/2000/svg" aria-hidden="true" class="illus-svg">
          <defs>
            <radialGradient id="gOrb" cx="50%" cy="50%" r="50%">
              <stop offset="0%" stop-color="hsl(356,100%,66%)" stop-opacity="0.6"/>
              <stop offset="60%" stop-color="hsl(237,23%,32%)" stop-opacity="0.3"/>
              <stop offset="100%" stop-color="transparent"/>
            </radialGradient>
            <radialGradient id="gOrb2" cx="50%" cy="50%" r="50%">
              <stop offset="0%" stop-color="hsl(208,49%,40%)" stop-opacity="0.5"/>
              <stop offset="100%" stop-color="transparent"/>
            </radialGradient>
          </defs>
          <!-- Outer rings -->
          <circle cx="270" cy="215" r="180" fill="none" stroke="rgba(255,255,255,0.05)" stroke-width="1"/>
          <circle cx="270" cy="215" r="140" fill="none" stroke="rgba(255,255,255,0.07)" stroke-width="1"/>
          <circle cx="270" cy="215" r="100" fill="none" stroke="rgba(255,255,255,0.1)" stroke-width="1"/>
          <!-- Glow -->
          <circle cx="270" cy="215" r="160" fill="url(#gOrb)"/>
          <circle cx="180" cy="130" r="80" fill="url(#gOrb2)" opacity="0.5"/>
          <!-- Core -->
          <circle cx="270" cy="215" r="55" fill="hsl(356,100%,66%)" opacity="0.15"/>
          <circle cx="270" cy="215" r="35" fill="hsl(356,100%,66%)" opacity="0.25"/>
          <circle cx="270" cy="215" r="18" fill="hsl(356,100%,66%)" opacity="0.9"/>
          <!-- Orbiting dots -->
          <circle cx="155" cy="215" r="7" fill="white" opacity="0.7">
            <animateTransform attributeName="transform" type="rotate" from="0 270 215" to="360 270 215" dur="8s" repeatCount="indefinite"/>
          </circle>
          <circle cx="380" cy="215" r="5" fill="hsl(356,100%,66%)" opacity="0.8">
            <animateTransform attributeName="transform" type="rotate" from="180 270 215" to="540 270 215" dur="12s" repeatCount="indefinite"/>
          </circle>
          <circle cx="270" cy="100" r="4" fill="white" opacity="0.5">
            <animateTransform attributeName="transform" type="rotate" from="90 270 215" to="450 270 215" dur="6s" repeatCount="indefinite"/>
          </circle>
          <!-- Stats cards -->
          <rect x="30" y="50" width="140" height="60" rx="10" fill="rgba(255,255,255,0.08)" stroke="rgba(255,255,255,0.12)" stroke-width="1"/>
          <text x="100" y="74" font-size="11" fill="rgba(255,255,255,0.5)" text-anchor="middle" font-family="Ubuntu,sans-serif">Monthly Readers</text>
          <text x="100" y="96" font-size="20" fill="white" font-weight="700" text-anchor="middle" font-family="Ubuntu,sans-serif">2.4M</text>

          <rect x="370" y="290" width="140" height="60" rx="10" fill="rgba(255,255,255,0.08)" stroke="rgba(255,255,255,0.12)" stroke-width="1"/>
          <text x="440" y="314" font-size="11" fill="rgba(255,255,255,0.5)" text-anchor="middle" font-family="Ubuntu,sans-serif">Articles Published</text>
          <text x="440" y="336" font-size="20" fill="white" font-weight="700" text-anchor="middle" font-family="Ubuntu,sans-serif">58K+</text>
        </svg>
      </div>

      <div class="state-text">
        <h2 id="state-heading" class="reveal">State of the Art Infrastructure</h2>
        <p class="reveal">With reliability and speed in mind, worldwide data centres ensure your blog is always going to be as fast as possible. We take care of all server maintenance so you can focus on your blog and your customers.</p>
        <br>
        <p class="reveal">Unlimited storage and bandwidth — free forever. Scale to millions of readers without worrying about hosting costs, uptime, or configuration. Blogr handles it all so you never have to.</p>
      </div>

    </div>
  </div>
</section>


<!-- ════════════════════════════════
     SECTION: SIMPLE & FREE (light)
════════════════════════════════ -->
<section class="section-simple" aria-labelledby="simple-heading">
  <div class="container">
    <div class="simple-grid">

      <div class="simple-illustration reveal">
        <!-- SVG: laptop / screens illustration -->
        <svg viewBox="0 0 540 400" xmlns="http://www.w3.org/2000/svg" aria-hidden="true" class="illus-svg">
          <defs>
            <linearGradient id="gScreen" x1="0" y1="0" x2="0" y2="1">
              <stop offset="0%" stop-color="hsl(13,100%,72%)" stop-opacity="0.25"/>
              <stop offset="100%" stop-color="hsl(353,100%,62%)" stop-opacity="0.05"/>
            </linearGradient>
            <filter id="shadow2">
              <feDropShadow dx="0" dy="10" stdDeviation="18" flood-color="rgba(0,0,0,0.1)"/>
            </filter>
          </defs>
          <!-- Laptop body -->
          <rect x="80" y="60" width="380" height="240" rx="12" fill="hsl(208,49%,22%)" filter="url(#shadow2)"/>
          <!-- Screen bezel -->
          <rect x="96" y="74" width="348" height="210" rx="6" fill="hsl(237,17%,14%)"/>
          <!-- Screen content -->
          <rect x="96" y="74" width="348" height="210" rx="6" fill="url(#gScreen)"/>
          <!-- Blog header bar -->
          <rect x="96" y="74" width="348" height="36" rx="6" fill="hsl(208,49%,24%)"/>
          <rect x="96" y="96" width="348" height="14" fill="hsl(208,49%,24%)"/>
          <!-- Nav items on screen -->
          <rect x="110" y="83" width="40" height="10" rx="2" fill="rgba(255,255,255,0.6)"/>
          <rect x="158" y="83" width="30" height="10" rx="2" fill="rgba(255,255,255,0.3)"/>
          <rect x="196" y="83" width="30" height="10" rx="2" fill="rgba(255,255,255,0.3)"/>
          <!-- Hero area on screen -->
          <rect x="140" y="125" width="260" height="14" rx="3" fill="rgba(255,255,255,0.8)"/>
          <rect x="170" y="145" width="200" height="8" rx="2" fill="rgba(255,255,255,0.4)"/>
          <rect x="190" y="158" width="160" height="8" rx="2" fill="rgba(255,255,255,0.3)"/>
          <!-- CTA buttons on screen -->
          <rect x="165" y="176" width="70" height="20" rx="10" fill="hsl(356,100%,66%)"/>
          <rect x="245" y="176" width="70" height="20" rx="10" fill="none" stroke="rgba(255,255,255,0.6)" stroke-width="1.5"/>
          <!-- Cards row on screen -->
          <rect x="106" y="212" width="104" height="62" rx="6" fill="rgba(255,255,255,0.07)" stroke="rgba(255,255,255,0.1)" stroke-width="1"/>
          <rect x="218" y="212" width="104" height="62" rx="6" fill="rgba(255,255,255,0.07)" stroke="rgba(255,255,255,0.1)" stroke-width="1"/>
          <rect x="330" y="212" width="104" height="62" rx="6" fill="rgba(255,255,255,0.07)" stroke="rgba(255,255,255,0.1)" stroke-width="1"/>
          <!-- Laptop base -->
          <ellipse cx="270" cy="310" rx="240" ry="14" fill="hsl(208,49%,18%)"/>
          <rect x="170" y="296" width="200" height="14" rx="2" fill="hsl(208,49%,20%)"/>
          <!-- Laptop hinge -->
          <rect x="220" y="300" width="100" height="6" rx="3" fill="hsl(0,0%,20%)"/>
          <!-- Phone floater -->
          <rect x="390" y="130" width="80" height="150" rx="14" fill="white" filter="url(#shadow2)"/>
          <rect x="395" y="143" width="70" height="124" rx="4" fill="hsl(237,17%,14%)"/>
          <rect x="395" y="143" width="70" height="124" rx="4" fill="url(#gScreen)"/>
          <!-- Phone notch -->
          <rect x="418" y="134" width="24" height="8" rx="4" fill="hsl(208,49%,22%)"/>
          <!-- Phone content -->
          <rect x="402" y="152" width="56" height="8" rx="2" fill="rgba(255,255,255,0.7)"/>
          <rect x="402" y="166" width="56" height="5" rx="2" fill="rgba(255,255,255,0.3)"/>
          <rect x="402" y="176" width="45" height="5" rx="2" fill="rgba(255,255,255,0.3)"/>
          <rect x="402" y="192" width="56" height="30" rx="6" fill="rgba(255,255,255,0.07)"/>
          <rect x="402" y="230" width="56" height="30" rx="6" fill="rgba(255,255,255,0.07)"/>
        </svg>
      </div>

      <div class="simple-text">
        <h2 id="simple-heading" class="reveal">Free, open, simple</h2>
        <p class="reveal">Blogr is a free and open source application backed by a large community of helpful developers. It supports everything bloggers need and nothing they don't. No hidden charges. No "freemium" tiers. No ad-based model.</p>
        <p class="reveal">Start by creating your free account and spend a few minutes setting up your content categories. From there you can write, publish, schedule posts, and grow your audience — all from one clean dashboard built for the modern web.</p>
      </div>

    </div>
  </div>
</section>


<!-- ════════════════════════════════
     FOOTER
════════════════════════════════ -->
<footer>
  <div class="container">
    <div class="footer-grid">
      <div>
        <p class="footer-logo">Bl<span>o</span>gr</p>
      </div>

      <div class="footer-col">
        <h4>Product</h4>
        <a href="#">Overview</a>
        <a href="#">Pricing</a>
        <a href="#">Marketplace</a>
        <a href="#">Features</a>
        <a href="#">Integrations</a>
      </div>

      <div class="footer-col">
        <h4>Company</h4>
        <a href="#">About</a>
        <a href="#">Team</a>
        <a href="#">Blog</a>
        <a href="#">Careers</a>
      </div>

      <div class="footer-col">
        <h4>Connect</h4>
        <a href="#">Contact</a>
        <a href="#">Newsletter</a>
        <a href="#">LinkedIn</a>
      </div>
    </div>
  </div>
</footer>


<!-- ════════════════════════════════
     LOGIN / CONTACT MODAL
════════════════════════════════ -->
<div class="modal-overlay" id="modalOverlay" role="dialog" aria-modal="true" aria-labelledby="modalTitle" aria-hidden="true">
  <div class="modal-card">
    <button class="modal-close" onclick="closeModal()" aria-label="Close">&times;</button>
    <div class="modal-header">
      <p class="modal-tag">Student Submission</p>
      <h2 id="modalTitle">Login to Blogr</h2>
      <p class="modal-subtitle">Fill in your details below to continue</p>
    </div>
    <div class="modal-body">
      <div class="form-group">
        <label for="fullName">FULL NAME:</label>
        <input type="text" id="fullName" placeholder="e.g. John Doe" autocomplete="name" />
      </div>
      <div class="form-group">
        <label for="matricNo">MATRIC NUMBER:</label>
        <input type="text" id="matricNo" placeholder="e.g. FE24/017" autocomplete="off" />
      </div>
      <div class="form-group">
        <label for="emailAddr">EMAIL ADDRESS:</label>
        <input type="email" id="emailAddr" placeholder="e.g. johndoe@gmail.com" autocomplete="email" />
      </div>
      <button class="modal-submit" onclick="handleSubmit()">Submit</button>
      <p class="modal-footer-note">Your information is used for identification purposes only.</p>
    </div>
  </div>
</div>

<style>
  /* ── Modal styles ── */
  .modal-overlay {
    position: fixed;
    inset: 0;
    background: rgba(10, 15, 30, 0.65);
    backdrop-filter: blur(6px);
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 1000;
    opacity: 0;
    pointer-events: none;
    transition: opacity 0.3s ease;
    padding: 1rem;
  }
  .modal-overlay.open {
    opacity: 1;
    pointer-events: all;
  }

  .modal-card {
    background: var(--clr-white);
    border-radius: 1rem;
    width: min(480px, 100%);
    padding: 2.5rem 2.5rem 2rem;
    position: relative;
    box-shadow: 0 32px 64px rgba(0,0,0,0.25);
    transform: translateY(20px) scale(0.97);
    transition: transform 0.3s ease;
  }
  .modal-overlay.open .modal-card {
    transform: translateY(0) scale(1);
  }

  .modal-close {
    position: absolute;
    top: 1rem;
    right: 1.25rem;
    background: none;
    border: none;
    font-size: 1.6rem;
    color: var(--clr-body-copy);
    cursor: pointer;
    line-height: 1;
    transition: color var(--transition);
  }
  .modal-close:hover { color: var(--clr-red-light); }

  .modal-header { margin-bottom: 1.75rem; }

  .modal-tag {
    display: inline-block;
    font-family: var(--font-ubuntu);
    font-size: 0.7rem;
    font-weight: 700;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--clr-red-light);
    background: hsl(356, 100%, 96%);
    border-radius: 2rem;
    padding: 0.25rem 0.85rem;
    margin-bottom: 0.75rem;
  }

  .modal-header h2 {
    font-family: var(--font-overpass);
    font-size: 1.6rem;
    font-weight: 600;
    color: var(--clr-headings);
    margin-bottom: 0.3rem;
  }

  .modal-subtitle {
    font-size: 0.875rem;
    color: var(--clr-body-copy);
    opacity: 0.75;
  }

  .form-group {
    margin-bottom: 1.25rem;
  }

  .form-group label {
    display: block;
    font-family: var(--font-ubuntu);
    font-size: 0.8rem;
    font-weight: 700;
    letter-spacing: 0.08em;
    color: var(--clr-headings);
    margin-bottom: 0.45rem;
  }

  .form-group input {
    width: 100%;
    padding: 0.75rem 1rem;
    border: 1.5px solid hsl(0,0%,88%);
    border-radius: 0.5rem;
    font-family: var(--font-overpass);
    font-size: 0.9375rem;
    color: var(--clr-headings);
    outline: none;
    transition: border-color var(--transition), box-shadow var(--transition);
    background: hsl(0,0%,99%);
  }
  .form-group input:focus {
    border-color: var(--clr-red-light);
    box-shadow: 0 0 0 3px hsl(356,100%,92%);
  }
  .form-group input::placeholder { color: hsl(0,0%,72%); }

  .modal-submit {
    width: 100%;
    padding: 0.9rem;
    background: var(--gradient-hero);
    color: var(--clr-white);
    font-family: var(--font-ubuntu);
    font-weight: 700;
    font-size: 1rem;
    border: none;
    border-radius: 2rem;
    cursor: pointer;
    margin-top: 0.5rem;
    transition: opacity var(--transition), transform var(--transition);
  }
  .modal-submit:hover { opacity: 0.88; transform: translateY(-1px); }
  .modal-submit:active { transform: translateY(0); }

  .modal-footer-note {
    text-align: center;
    font-size: 0.78rem;
    color: var(--clr-body-copy);
    opacity: 0.6;
    margin-top: 1rem;
  }

  /* Make login button a real button in nav */
  button.btn-login {
    background: none;
    border: none;
    cursor: pointer;
  }
</style>

<script>
  function openModal() {
    const overlay = document.getElementById('modalOverlay');
    overlay.classList.add('open');
    overlay.setAttribute('aria-hidden', 'false');
    document.getElementById('fullName').focus();
    document.body.style.overflow = 'hidden';
  }

  function closeModal() {
    const overlay = document.getElementById('modalOverlay');
    overlay.classList.remove('open');
    overlay.setAttribute('aria-hidden', 'true');
    document.body.style.overflow = '';
  }

  // Close on overlay click
  document.getElementById('modalOverlay').addEventListener('click', function(e) {
    if (e.target === this) closeModal();
  });

  // Close on Escape key
  document.addEventListener('keydown', function(e) {
    if (e.key === 'Escape') closeModal();
  });

  function handleSubmit() {
    const name = document.getElementById('fullName').value.trim();
    const matric = document.getElementById('matricNo').value.trim();
    const email = document.getElementById('emailAddr').value.trim();
    if (!name || !matric || !email) {
      alert('Please fill in all fields before submitting.');
      return;
    }
    // Success feedback
    const card = document.querySelector('.modal-card');
    card.innerHTML = `
      <div style="text-align:center; padding: 2rem 1rem;">
        <div style="font-size:3rem; margin-bottom:1rem;">✅</div>
        <h2 style="font-family:var(--font-overpass);font-size:1.5rem;font-weight:600;color:var(--clr-headings);margin-bottom:0.5rem;">Submitted!</h2>
        <p style="color:var(--clr-body-copy);font-size:0.95rem;margin-bottom:0.25rem;"><strong>${name}</strong></p>
        <p style="color:var(--clr-body-copy);font-size:0.9rem;opacity:0.75;">${matric} &nbsp;·&nbsp; ${email}</p>
        <button onclick="closeModal()" style="margin-top:1.75rem;padding:0.75rem 2.5rem;background:var(--gradient-hero);color:white;border:none;border-radius:2rem;font-family:var(--font-ubuntu);font-weight:700;font-size:1rem;cursor:pointer;">Close</button>
      </div>
    `;
  }

  // ── Desktop dropdown toggles ──
  document.querySelectorAll('.nav-group-btn').forEach(btn => {
    btn.addEventListener('click', (e) => {
      e.stopPropagation();
      const group = btn.closest('.nav-group');
      const isOpen = group.classList.contains('open');
      // Close all
      document.querySelectorAll('.nav-group').forEach(g => {
        g.classList.remove('open');
        g.querySelector('.nav-group-btn').setAttribute('aria-expanded', 'false');
      });
      if (!isOpen) {
        group.classList.add('open');
        btn.setAttribute('aria-expanded', 'true');
      }
    });
  });

  // Close dropdowns on outside click
  document.addEventListener('click', () => {
    document.querySelectorAll('.nav-group').forEach(g => {
      g.classList.remove('open');
      g.querySelector('.nav-group-btn').setAttribute('aria-expanded', 'false');
    });
  });

  // ── Mobile menu toggle ──
  const hamburger = document.getElementById('hamburger');
  const mobileMenu = document.getElementById('mobileMenu');

  hamburger.addEventListener('click', () => {
    const isOpen = hamburger.classList.toggle('open');
    mobileMenu.classList.toggle('open', isOpen);
    hamburger.setAttribute('aria-expanded', isOpen);
    mobileMenu.setAttribute('aria-hidden', !isOpen);
  });

  // ── Mobile group toggles ──
  document.querySelectorAll('.mobile-group-btn').forEach(btn => {
    btn.addEventListener('click', () => {
      const group = btn.closest('.mobile-group');
      const isOpen = group.classList.toggle('open');
      btn.setAttribute('aria-expanded', isOpen);
    });
  });

  // ── Scroll reveal ──
  const revealEls = document.querySelectorAll('.reveal');
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('visible');
        observer.unobserve(entry.target);
      }
    });
  }, { threshold: 0.12 });

  revealEls.forEach(el => observer.observe(el));
</script>

</body>
</html>
