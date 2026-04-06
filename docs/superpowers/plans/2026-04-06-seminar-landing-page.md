# Seminar Landing Page Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a complete, single-file Korean AI seminar landing page (`index.html`) for 전북연구원 × 넥스트코웍 2026 세미나, applying Linear design system principles over the existing dark navy theme.

**Architecture:** Single self-contained `index.html` — all CSS in `<style>`, all JS in `<script>`, section HTML inlined (no external includes). Existing section files (`section-*.html`) are disassembled into this file. Linear design improvements applied to token layer first, then propagated to every component.

**Tech Stack:** Vanilla HTML/CSS/JS, Noto Sans KR + Noto Serif KR + Space Mono (Google Fonts), no build tools.

**Design Reference:** `docs/design-refs/linear-DESIGN.md` — key principles:
- `font-feature-settings: 'cv01','ss03'` on all Inter/sans text
- Hero heading letter-spacing: `-1.056px`; section title: `-0.704px`; h3: `-0.24px`
- Card backgrounds: `rgba(255,255,255,0.02)` → `rgba(255,255,255,0.04)` (elevation steps)
- Borders: `1px solid rgba(255,255,255,0.08)` everywhere (no solid navy borders)
- Text: primary `#f7f8f8`, secondary `#d0d6e0`, muted `#8a8f98`
- Buttons: `rgba(255,255,255,0.02)` bg, `rgba(255,255,255,0.08)` border, 6px radius

**Content (from PDF):**
- 기간: 2026년 5월, 매주 금요일 AM 8–9시 (60분)
- W1 5/8: AI 인사이트 - AI가 바꾸는 일의 미래
- W2 5/15: 보고서·정책 브리프 초안 AI 자동생성
- W3 5/22: AI 활용 데이터 분석 + 시각화 고도화
- W4 5/29: NotebookLM 지식관리 시스템 구축
- Tools: ChatGPT, Claude, Gemini, Perplexity, Google NotebookLM
- 강사: 이종찬 대표, 넥스트코웍, ceo@nextcw.com, 010-9765-7749

---

## Page Sections Map

| # | Section | Class | Source |
|---|---------|-------|--------|
| 1 | Nav | `nav` | index-skeleton.html (refine) |
| 2 | Hero | `.hero` | index-skeleton.html (refine) |
| 3 | Why Now (Story) | `.story-section` | section-story.html |
| 4 | Before/After | `.infographic-section` | section-infographic.html |
| 5 | Curriculum | `.overview-section` | section-curriculum.html |
| 6 | Schedule | `.schedule-section` | section-schedule.html |
| 7 | Tools | `.tools-section` | NEW |
| 8 | Instructor | `.instructor-section` | NEW |
| 9 | Benefits | `.benefits-section` | NEW |
| 10 | FAQ | `.faq-section` | NEW |
| 11 | CTA | `.cta-section` | NEW |
| 12 | Footer | `footer` | NEW |

---

## Task 1: CSS Token Layer — Linear Design System

**Files:**
- Create: `index.html` (`:root` token block + base resets)

- [ ] **Step 1: Create `index.html` with updated token layer**

Replace all `--navy-border`, `--glass-bg`, `--glass-border` references with Linear-aligned values. Keep navy backgrounds. Apply `font-feature-settings` globally.

```html
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="전북연구원 × 넥스트코웍 AI 세미나 2026 — 4주, 매주 금요일, 현장에서 바로 쓰는 AI 실무 역량 트레이닝">
<title>실무에서 바로 쓰는 AI 세미나 2026 | 전북연구원</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@300;400;500;700;900&family=Noto+Serif+KR:wght@400;700&family=Space+Mono:wght@400;700&display=swap" rel="stylesheet">
<style>
  /* ─── TOKENS (Linear-aligned) ─── */
  :root {
    /* Backgrounds — luminance stepping */
    --bg-base:    #0B1221;   /* page canvas */
    --bg-mid:     #121C30;   /* mid surface */
    --bg-card:    rgba(255,255,255,0.02);   /* L1 card */
    --bg-card-2:  rgba(255,255,255,0.04);   /* L2 elevated card */
    --bg-card-3:  rgba(255,255,255,0.06);   /* L3 hover/active */

    /* Borders — Linear semi-transparent white */
    --border:     rgba(255,255,255,0.08);   /* standard */
    --border-sub: rgba(255,255,255,0.05);   /* subtle */

    /* Accent palette */
    --accent:  #3B82F6;
    --accent2: #10B981;
    --accent3: #F59E0B;
    --accent4: #8B5CF6;
    --accent-glow: rgba(59,130,246,0.15);

    /* Text — Linear refined */
    --text-1: #f7f8f8;      /* primary */
    --text-2: #d0d6e0;      /* secondary */
    --text-3: #8a8f98;      /* muted/meta */
    --text-4: #62666d;      /* disabled/timestamp */

    /* Week accent colors */
    --w1: #3B82F6;
    --w2: #10B981;
    --w3: #F59E0B;
    --w4: #8B5CF6;

    /* Glass (backdrop) */
    --glass-blur: blur(12px);

    /* Gradients */
    --gradient-text: linear-gradient(90deg, #60a5fa, #a78bfa, #f472b6);
    --orb-blue:   rgba(59,130,246,0.4);
    --orb-purple: rgba(139,92,246,0.35);
    --orb-pink:   rgba(236,72,153,0.3);

    /* Cursor */
    --cursor-size: 8px;
    --cursor-ring-size: 32px;

    /* Typography */
    --serif: 'Noto Serif KR', serif;
    --sans:  'Noto Sans KR', sans-serif;
    --mono:  'Space Mono', monospace;

    /* Animation */
    --reveal-duration: 0.6s;
    --reveal-ease: cubic-bezier(0.16,1,0.3,1);
    --scroll-bar-height: 3px;
  }

  * { margin:0; padding:0; box-sizing:border-box; }
  html { font-feature-settings: 'cv01','ss03'; }
  body {
    font-family: var(--sans);
    background: var(--bg-base);
    color: var(--text-1);
    line-height: 1.7;
    overflow-x: hidden;
    cursor: none;
  }
  @media (hover:none) { body { cursor:auto; } }
</style>
</head>
<body>
<!-- content goes here -->
</body>
</html>
```

- [ ] **Step 2: Commit token layer**
```bash
git add index.html
git commit -m "feat: init index.html with Linear-aligned token layer"
```

---

## Task 2: Global CSS — Keyframes, Scroll Bar, Cursor, Reveal, Layout

**Files:**
- Modify: `index.html` (append to `<style>`)

- [ ] **Step 1: Add keyframes + scroll bar + cursor CSS**

```css
  /* ─── SCROLL PROGRESS ─── */
  #scroll-progress {
    position:fixed; top:0; left:0; height:var(--scroll-bar-height);
    width:0%; z-index:300;
    background: var(--gradient-text);
    background-size:200% 100%;
    animation: gradientShift 4s ease infinite;
    transition: width 0.1s linear;
  }

  /* ─── CURSOR ─── */
  #cursor-dot {
    position:fixed; width:var(--cursor-size); height:var(--cursor-size);
    background:var(--accent); border-radius:50%;
    pointer-events:none; z-index:9999;
    transform:translate(-50%,-50%);
    transition: transform 0.15s ease, background 0.2s;
  }
  #cursor-ring {
    position:fixed; width:var(--cursor-ring-size); height:var(--cursor-ring-size);
    border:1.5px solid rgba(59,130,246,0.5); border-radius:50%;
    pointer-events:none; z-index:9998;
    transform:translate(-50%,-50%);
    transition: left 0.1s ease, top 0.1s ease, width 0.2s, height 0.2s;
  }
  @media (hover:none) { #cursor-dot, #cursor-ring { display:none; } }

  /* ─── KEYFRAMES ─── */
  @keyframes orbFloat {
    0%,100% { transform:translate(0,0) scale(1); }
    33% { transform:translate(30px,-20px) scale(1.05); }
    66% { transform:translate(-20px,15px) scale(0.97); }
  }
  @keyframes gradientShift {
    0%,100% { background-position:0% 50%; }
    50%      { background-position:100% 50%; }
  }
  @keyframes fadeUp {
    from { opacity:0; transform:translateY(20px); }
    to   { opacity:1; transform:translateY(0); }
  }
  @keyframes bounce {
    0%,100% { transform:translateX(-50%) translateY(0); }
    50%     { transform:translateX(-50%) translateY(6px); }
  }
  @keyframes dotPulse {
    0%   { box-shadow:0 0 0 0 rgba(59,130,246,0.4); }
    70%  { box-shadow:0 0 0 10px rgba(59,130,246,0); }
    100% { box-shadow:0 0 0 0 rgba(59,130,246,0); }
  }

  /* ─── REVEAL SYSTEM ─── */
  .reveal, .reveal-left, .reveal-right, .reveal-scale {
    opacity:0;
    transition: opacity var(--reveal-duration) var(--reveal-ease),
                transform var(--reveal-duration) var(--reveal-ease);
  }
  .reveal       { transform:translateY(24px); }
  .reveal-left  { transform:translateX(-30px); }
  .reveal-right { transform:translateX(30px); }
  .reveal-scale { transform:scale(0.95); }
  .reveal.visible,.reveal-left.visible,.reveal-right.visible,.reveal-scale.visible {
    opacity:1; transform:none;
  }
  .stagger-1 { transition-delay:0.1s; }
  .stagger-2 { transition-delay:0.2s; }
  .stagger-3 { transition-delay:0.3s; }
  .stagger-4 { transition-delay:0.4s; }
  .stagger-5 { transition-delay:0.5s; }

  /* ─── UTILITIES ─── */
  .gradient-text {
    background: var(--gradient-text); background-size:200% 100%;
    -webkit-background-clip:text; -webkit-text-fill-color:transparent;
    background-clip:text; animation: gradientShift 4s ease infinite;
  }
  .divider { width:100%; height:1px; background:linear-gradient(90deg, transparent, var(--border), transparent); }

  /* ─── SECTION COMMONS ─── */
  .section-header { text-align:center; margin-bottom:4rem; }
  .section-eyebrow {
    font-family:var(--mono); font-size:12px; letter-spacing:0.12em;
    text-transform:uppercase; margin-bottom:1rem;
  }
  .section-title {
    font-family:var(--serif); font-size:clamp(1.6rem,3vw,2.2rem);
    line-height:1.3; font-weight:700; letter-spacing:-0.704px;
  }
  .eyebrow-blue   { color:var(--accent); }
  .eyebrow-green  { color:var(--accent2); }
  .eyebrow-amber  { color:var(--accent3); }
  .eyebrow-purple { color:var(--accent4); }
```

- [ ] **Step 2: Commit**
```bash
git add index.html
git commit -m "feat: add global CSS (keyframes, cursor, reveal, section commons)"
```

---

## Task 3: Nav + Hero

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Add Nav CSS**

```css
  /* ─── NAV ─── */
  nav {
    position:fixed; top:0; left:0; right:0; z-index:100;
    display:flex; align-items:center; justify-content:space-between;
    padding:1rem 3rem;
    background:rgba(11,18,33,0.85);
    backdrop-filter:blur(20px) saturate(180%);
    border-bottom:1px solid var(--border-sub);
    margin-top:var(--scroll-bar-height);
  }
  .nav-logo { font-family:var(--mono); font-size:13px; color:var(--accent); letter-spacing:0.08em; }
  .nav-links { display:flex; align-items:center; gap:2rem; }
  .nav-link { font-size:13px; color:var(--text-2); text-decoration:none; transition:color 0.2s; }
  .nav-link:hover { color:var(--text-1); }
  .nav-tag {
    font-size:12px; color:var(--text-2);
    background:rgba(255,255,255,0.04); padding:4px 12px;
    border-radius:20px; border:1px solid var(--border);
  }
```

- [ ] **Step 2: Add Hero CSS**

```css
  /* ─── HERO ─── */
  .hero {
    min-height:100vh; background:#000;
    display:flex; flex-direction:column; align-items:center; justify-content:center;
    padding:6rem 2rem 4rem; position:relative; text-align:center; overflow:hidden;
  }
  .hero-orb { position:absolute; border-radius:50%; filter:blur(70px); pointer-events:none; }
  .orb-blue   { width:600px; height:600px; background:var(--orb-blue);   top:-150px; left:-150px; animation:orbFloat 7s ease-in-out infinite; }
  .orb-purple { width:500px; height:500px; background:var(--orb-purple); bottom:-100px; right:-100px; animation:orbFloat 9s ease-in-out infinite; animation-delay:-3s; }
  .orb-pink   { width:350px; height:350px; background:var(--orb-pink);   top:50%; left:45%; animation:orbFloat 11s ease-in-out infinite; animation-delay:-5s; }
  .hero-grid {
    position:absolute; inset:0; z-index:0;
    background-image: linear-gradient(rgba(30,46,74,0.2) 1px, transparent 1px),
                      linear-gradient(90deg, rgba(30,46,74,0.2) 1px, transparent 1px);
    background-size:60px 60px;
    mask-image:radial-gradient(ellipse 80% 80% at 50% 50%, black 20%, transparent 80%);
  }
  .hero-badge {
    font-family:var(--mono); font-size:11px; color:var(--accent);
    background:rgba(59,130,246,0.08); border:1px solid rgba(59,130,246,0.25);
    padding:6px 16px; border-radius:20px; margin-bottom:2rem;
    display:inline-block; position:relative; z-index:1;
    animation:fadeUp 0.6s ease both; letter-spacing:0.06em;
  }
  .hero-title {
    font-family:var(--serif); font-size:clamp(2.2rem,5vw,3.8rem);
    font-weight:700; line-height:1.2; max-width:800px;
    letter-spacing:-1.056px;
    position:relative; z-index:1;
    animation:fadeUp 0.7s 0.1s ease both; margin-bottom:1.5rem;
  }
  .hero-subtitle {
    font-size:1.1rem; color:var(--text-2); max-width:560px;
    position:relative; z-index:1;
    animation:fadeUp 0.7s 0.2s ease both; margin-bottom:3rem; font-weight:300;
  }
  .hero-meta {
    display:flex; gap:2.5rem; justify-content:center; flex-wrap:wrap;
    position:relative; z-index:1;
    animation:fadeUp 0.7s 0.3s ease both; margin-bottom:2.5rem;
  }
  .hero-meta-item { display:flex; flex-direction:column; align-items:center; gap:6px; }
  .hero-meta-label { font-size:10px; color:var(--text-3); font-family:var(--mono); letter-spacing:0.12em; text-transform:uppercase; }
  .hero-meta-value { font-size:15px; font-weight:500; color:var(--text-1); }
  .hero-cta {
    position:relative; z-index:1;
    animation:fadeUp 0.7s 0.35s ease both;
    display:flex; gap:1rem; flex-wrap:wrap; justify-content:center;
  }
  .btn-primary {
    font-family:var(--sans); font-size:14px; font-weight:500;
    padding:10px 24px; border-radius:6px;
    background:var(--accent); color:#fff; border:none; cursor:pointer;
    text-decoration:none; display:inline-block;
    transition:opacity 0.2s, transform 0.2s;
  }
  .btn-primary:hover { opacity:0.9; transform:translateY(-1px); }
  .btn-ghost {
    font-family:var(--sans); font-size:14px; font-weight:500;
    padding:10px 24px; border-radius:6px;
    background:rgba(255,255,255,0.02); color:var(--text-2);
    border:1px solid var(--border); cursor:pointer;
    text-decoration:none; display:inline-block;
    transition:background 0.2s, border-color 0.2s;
  }
  .btn-ghost:hover { background:rgba(255,255,255,0.04); border-color:rgba(255,255,255,0.15); color:var(--text-1); }
  .hero-scroll {
    position:absolute; bottom:2rem; left:50%; transform:translateX(-50%);
    z-index:1; display:flex; flex-direction:column; align-items:center; gap:6px;
    color:var(--text-3); font-size:11px; font-family:var(--mono);
    animation:bounce 2s infinite;
  }
  .hero-scroll-arrow { width:20px; height:20px; border-right:1px solid var(--text-3); border-bottom:1px solid var(--text-3); transform:rotate(45deg); }
```

- [ ] **Step 3: Add Nav + Hero HTML** (inside `<body>`, before closing `</body>`)

```html
<div id="scroll-progress"></div>
<div id="cursor-dot"></div>
<div id="cursor-ring"></div>

<!-- NAV -->
<nav>
  <div class="nav-logo">JBRI × AI SEMINAR 2026</div>
  <div class="nav-links">
    <a href="#curriculum" class="nav-link">커리큘럼</a>
    <a href="#tools" class="nav-link">도구</a>
    <a href="#instructor" class="nav-link">강사</a>
  </div>
  <div class="nav-tag">매주 금요일 AM 8–9시</div>
</nav>

<!-- HERO -->
<section class="hero">
  <div class="hero-orb orb-blue"></div>
  <div class="hero-orb orb-purple"></div>
  <div class="hero-orb orb-pink"></div>
  <div class="hero-grid"></div>
  <div class="hero-badge">전북연구원 × 넥스트코웍 | 2026.05</div>
  <h1 class="hero-title">
    연구의 속도와 깊이를<br>
    <span class="gradient-text">AI로 다시 설계합니다</span>
  </h1>
  <p class="hero-subtitle">
    4주, 매주 금요일 아침 1시간.<br>현장에서 바로 쓰는 AI 실무 역량을 집중 트레이닝합니다.
  </p>
  <div class="hero-meta">
    <div class="hero-meta-item">
      <span class="hero-meta-label">기간</span>
      <span class="hero-meta-value">2026년 5월</span>
    </div>
    <div class="hero-meta-item">
      <span class="hero-meta-label">일정</span>
      <span class="hero-meta-value">매주 금요일</span>
    </div>
    <div class="hero-meta-item">
      <span class="hero-meta-label">시간</span>
      <span class="hero-meta-value">AM 8:00 – 9:00</span>
    </div>
    <div class="hero-meta-item">
      <span class="hero-meta-label">형태</span>
      <span class="hero-meta-value">실습 중심 세미나</span>
    </div>
  </div>
  <div class="hero-cta">
    <a href="#cta" class="btn-primary">신청 안내 보기</a>
    <a href="#curriculum" class="btn-ghost">커리큘럼 살펴보기</a>
  </div>
  <div class="hero-scroll">
    <span>scroll</span>
    <div class="hero-scroll-arrow"></div>
  </div>
</section>
```

- [ ] **Step 4: Commit**
```bash
git add index.html
git commit -m "feat: nav + hero section with Linear typography"
```

---

## Task 4: Story + Infographic Sections

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Add Story + Infographic CSS**

```css
  /* ─── STORY ─── */
  .story-section { padding:7rem 2rem; max-width:900px; margin:0 auto; }
  .story-eyebrow { font-family:var(--mono); font-size:12px; color:var(--accent2); letter-spacing:0.12em; text-transform:uppercase; margin-bottom:1rem; }
  .story-title { font-family:var(--serif); font-size:clamp(1.6rem,3vw,2.4rem); line-height:1.3; margin-bottom:1.5rem; font-weight:700; letter-spacing:-0.704px; }
  .story-body { font-size:1.05rem; color:var(--text-2); line-height:1.9; max-width:720px; }
  .story-body strong { color:var(--text-1); font-weight:500; }
  .stat-row { display:grid; grid-template-columns:repeat(auto-fit,minmax(160px,1fr)); gap:1rem; margin:3.5rem 0; }
  .stat-card {
    background:var(--bg-card); border:1px solid var(--border);
    backdrop-filter:var(--glass-blur); border-radius:12px; padding:1.5rem;
    text-align:center; transition:border-color 0.2s, background 0.2s;
  }
  .stat-card:hover { background:var(--bg-card-2); border-color:rgba(59,130,246,0.35); }
  .stat-num { font-family:var(--mono); font-size:2rem; font-weight:700; color:var(--accent); display:block; margin-bottom:4px; }
  .stat-desc { font-size:13px; color:var(--text-3); }

  /* ─── INFOGRAPHIC ─── */
  .infographic-section { padding:5rem 2rem; max-width:1000px; margin:0 auto; }
  .ba-grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(280px,1fr)); gap:1.5rem; }
  .ba-item {
    background:var(--bg-card); border:1px solid var(--border);
    backdrop-filter:var(--glass-blur); border-radius:16px; padding:2rem;
    display:flex; align-items:center; gap:1.5rem;
    transition:border-color 0.2s, background 0.2s;
  }
  .ba-item:hover { background:var(--bg-card-2); border-color:var(--border); }
  .ba-side { flex:1; text-align:center; }
  .ba-num { display:block; font-family:var(--mono); font-size:2.2rem; font-weight:700; line-height:1; margin-bottom:6px; }
  .ba-num.red   { color:#f87171; }
  .ba-num.green { color:#34d399; }
  .ba-label { font-size:12px; color:var(--text-3); }
  .ba-arrow { font-size:1.5rem; color:var(--text-3); flex-shrink:0; }
```

- [ ] **Step 2: Add Story + Infographic HTML** (after `</section><!-- /hero -->`)

```html
<div class="divider"></div>

<!-- STORY: WHY NOW -->
<section class="story-section">
  <p class="story-eyebrow reveal">왜 지금인가</p>
  <h2 class="story-title reveal">
    리서치와 정책 개발의 판도가<br>빠르게 바뀌고 있습니다
  </h2>
  <p class="story-body reveal">
    ChatGPT, Claude, Gemini — AI 도구는 넘쳐납니다. 하지만
    <strong>"어떻게 연구 업무에 실질적으로 녹여낼 것인가"</strong>는
    여전히 물음표로 남아있습니다.<br><br>
    단순한 AI 도입이 아니라, 연구진이
    <strong>딥리서치를 단 몇 분 안에</strong> 완성하고,
    <strong>보고서 초안을 자동으로</strong> 생성하며,
    <strong>데이터를 설득력 있는 시각자료</strong>로 변환하는 것 —
    이것이 이 세미나가 목표하는 실질적 변화입니다.
  </p>
  <div class="stat-row">
    <div class="stat-card reveal stagger-1">
      <span class="stat-num">4주</span>
      <span class="stat-desc">집중 커리큘럼</span>
    </div>
    <div class="stat-card reveal stagger-2">
      <span class="stat-num">60분</span>
      <span class="stat-desc">실습 중심 세션</span>
    </div>
    <div class="stat-card reveal stagger-3">
      <span class="stat-num">5+</span>
      <span class="stat-desc">핵심 AI 도구 실습</span>
    </div>
    <div class="stat-card reveal stagger-4">
      <span class="stat-num">즉시</span>
      <span class="stat-desc">현업 적용 가능</span>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- INFOGRAPHIC: BEFORE/AFTER -->
<section class="infographic-section">
  <div class="section-header reveal">
    <p class="section-eyebrow eyebrow-green">Impact</p>
    <h2 class="section-title">AI 도입 전 vs 후</h2>
  </div>
  <div class="ba-grid">
    <div class="ba-item reveal stagger-1">
      <div class="ba-side">
        <span class="ba-num red"><span class="counter-num" data-target="3">3</span>일</span>
        <span class="ba-label">보고서 초안 작성</span>
      </div>
      <div class="ba-arrow">→</div>
      <div class="ba-side">
        <span class="ba-num green"><span class="counter-num" data-target="30">30</span>분</span>
        <span class="ba-label">AI 초안 생성</span>
      </div>
    </div>
    <div class="ba-item reveal stagger-2">
      <div class="ba-side">
        <span class="ba-num red"><span class="counter-num" data-target="7">7</span>일</span>
        <span class="ba-label">딥리서치</span>
      </div>
      <div class="ba-arrow">→</div>
      <div class="ba-side">
        <span class="ba-num green"><span class="counter-num" data-target="10">10</span>분</span>
        <span class="ba-label">AI 리서치</span>
      </div>
    </div>
    <div class="ba-item reveal stagger-3">
      <div class="ba-side">
        <span class="ba-num red" style="font-size:1.6rem">반나절</span>
        <span class="ba-label">데이터 시각화</span>
      </div>
      <div class="ba-arrow">→</div>
      <div class="ba-side">
        <span class="ba-num green" style="font-size:1.6rem">즉시</span>
        <span class="ba-label">AI 시각화</span>
      </div>
    </div>
  </div>
</section>
```

- [ ] **Step 3: Commit**
```bash
git add index.html
git commit -m "feat: story + before/after infographic sections"
```

---

## Task 5: Curriculum Timeline

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Add Curriculum CSS**

```css
  /* ─── CURRICULUM ─── */
  .overview-section { padding:6rem 2rem; max-width:1100px; margin:0 auto; }
  .timeline { position:relative; }
  .timeline-line { position:absolute; left:30px; top:0; bottom:0; width:1px; background:var(--border-sub); }
  .timeline-line-fill { position:absolute; top:0; left:0; width:100%; height:0%; background:linear-gradient(180deg, var(--accent), var(--accent4)); transition:height 0.12s linear; }
  .week-card { position:relative; display:grid; grid-template-columns:60px 1fr; gap:2rem; margin-bottom:3rem; }
  .week-dot {
    width:60px; height:60px; border-radius:50%;
    display:flex; align-items:center; justify-content:center;
    font-family:var(--mono); font-size:13px; font-weight:700;
    position:relative; z-index:1; flex-shrink:0; transition:box-shadow 0.3s;
  }
  .week-dot.pulse { animation:dotPulse 0.6s ease; }
  .w1 .week-dot { background:rgba(59,130,246,0.12); color:var(--w1); border:1px solid rgba(59,130,246,0.3); }
  .w2 .week-dot { background:rgba(16,185,129,0.12); color:var(--w2); border:1px solid rgba(16,185,129,0.3); }
  .w3 .week-dot { background:rgba(245,158,11,0.12); color:var(--w3); border:1px solid rgba(245,158,11,0.3); }
  .w4 .week-dot { background:rgba(139,92,246,0.12); color:var(--w4); border:1px solid rgba(139,92,246,0.3); }
  .week-content {
    background:var(--bg-card); border:1px solid var(--border);
    backdrop-filter:var(--glass-blur); border-radius:16px; padding:2rem 2.5rem;
    transition:border-color 0.2s, background 0.2s;
  }
  .w1 .week-content:hover { background:var(--bg-card-2); border-color:rgba(59,130,246,0.35); }
  .w2 .week-content:hover { background:var(--bg-card-2); border-color:rgba(16,185,129,0.35); }
  .w3 .week-content:hover { background:var(--bg-card-2); border-color:rgba(245,158,11,0.35); }
  .w4 .week-content:hover { background:var(--bg-card-2); border-color:rgba(139,92,246,0.35); }
  .week-header { display:flex; align-items:flex-start; justify-content:space-between; margin-bottom:1.2rem; flex-wrap:wrap; gap:1rem; }
  .week-date { font-family:var(--mono); font-size:11px; color:var(--text-3); letter-spacing:0.06em; }
  .week-badge { font-size:11px; padding:3px 10px; border-radius:20px; font-family:var(--mono); letter-spacing:0.04em; }
  .w1 .week-badge { background:rgba(59,130,246,0.08); color:var(--w1); border:1px solid rgba(59,130,246,0.2); }
  .w2 .week-badge { background:rgba(16,185,129,0.08); color:var(--w2); border:1px solid rgba(16,185,129,0.2); }
  .w3 .week-badge { background:rgba(245,158,11,0.08); color:var(--w3); border:1px solid rgba(245,158,11,0.2); }
  .w4 .week-badge { background:rgba(139,92,246,0.08); color:var(--w4); border:1px solid rgba(139,92,246,0.2); }
  .week-title { font-family:var(--serif); font-size:1.4rem; font-weight:700; margin-bottom:0.5rem; line-height:1.3; letter-spacing:-0.24px; }
  .week-tagline { font-size:0.9rem; color:var(--text-2); margin-bottom:1.5rem; font-style:italic; }
  .week-grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(200px,1fr)); gap:1rem; margin:1.5rem 0; }
  .week-box { background:rgba(255,255,255,0.02); border:1px solid var(--border-sub); border-radius:10px; padding:1rem 1.2rem; }
  .week-box-label { font-size:10px; font-family:var(--mono); letter-spacing:0.1em; text-transform:uppercase; color:var(--text-3); margin-bottom:6px; }
  .week-box-content { font-size:13px; color:var(--text-2); line-height:1.65; }
  .week-keywords { display:flex; flex-wrap:wrap; gap:6px; margin-top:1rem; }
  .keyword {
    font-size:11px; padding:3px 10px; border-radius:9999px;
    background:rgba(255,255,255,0.04); color:var(--text-2);
    border:1px solid var(--border-sub); font-family:var(--mono);
  }
  .outcome-bar { margin-top:1.5rem; padding-top:1.5rem; border-top:1px solid var(--border-sub); }
  .outcome-label { font-size:10px; font-family:var(--mono); color:var(--text-3); text-transform:uppercase; letter-spacing:0.1em; margin-bottom:8px; }
  .outcome-text { font-size:13px; color:var(--text-2); line-height:1.75; }
  .outcome-text strong { color:var(--text-1); font-weight:500; }
```

- [ ] **Step 2: Add Curriculum HTML** (after infographic section)

Full week-by-week curriculum content (W1–W4) from section-curriculum.html, wrapped in:
```html
<div class="divider"></div>
<section class="overview-section" id="curriculum">
  <div class="section-header reveal">
    <p class="section-eyebrow eyebrow-amber">4-Week Curriculum</p>
    <h2 class="section-title">커리큘럼 상세 안내</h2>
  </div>
  <div class="timeline">
    <div class="timeline-line"><div class="timeline-line-fill"></div></div>
    <!-- W1 -->
    <div class="week-card w1 reveal stagger-1">
      <div class="week-dot">W1</div>
      <div class="week-content">
        <div class="week-header">
          <div class="week-date">5월 8일 금요일</div>
          <div class="week-badge">AI 리터러시</div>
        </div>
        <h3 class="week-title">AI 인사이트 —<br>AI가 바꾸는 일의 미래</h3>
        <p class="week-tagline">"모르면 불안하고, 알면 기회가 보입니다"</p>
        <div class="week-grid">
          <div class="week-box reveal stagger-1">
            <div class="week-box-label">무엇을 배우나요</div>
            <div class="week-box-content">AI 트렌드 전반을 빠르게 파악하고, 연구직에 적용 가능한 AI 도구의 지도를 그립니다. ChatGPT·Claude·Gemini의 차이와 선택 기준, 생산성 극대화 프레임을 익힙니다.</div>
          </div>
          <div class="week-box reveal stagger-2">
            <div class="week-box-label">왜 필요한가요</div>
            <div class="week-box-content">AI 도구를 도입하려 해도 "무엇부터 시작할지" 모르는 것이 가장 큰 장벽입니다. 1주차는 나머지 3주를 위한 튼튼한 출발선을 만듭니다.</div>
          </div>
          <div class="week-box reveal stagger-3">
            <div class="week-box-label">세션 후 달라지는 것</div>
            <div class="week-box-content">각자의 업무에서 AI를 어디에 먼저 적용할지 명확한 로드맵이 생깁니다. AI에 대한 막연한 두려움이 실용적 호기심으로 전환됩니다.</div>
          </div>
        </div>
        <div class="week-keywords">
          <span class="keyword">AI 리터러시</span>
          <span class="keyword">AI 트렌드 2026</span>
          <span class="keyword">생산성 프레임</span>
          <span class="keyword">도구 선택 기준</span>
          <span class="keyword">연구 업무 적용</span>
        </div>
        <div class="outcome-bar">
          <div class="outcome-label">기대 효과</div>
          <div class="outcome-text">세미나 전체를 관통하는 <strong>AI 사고방식(Mindset)</strong>을 정립합니다. AI를 '쓰는 사람'과 '모르는 사람'의 생산성 격차가 어떻게 벌어지는지 직접 체감하며, <strong>즉시 실천 가능한 첫 AI 루틴</strong>을 설계합니다.</div>
        </div>
      </div>
    </div>
    <!-- W2 -->
    <div class="week-card w2 reveal stagger-2">
      <div class="week-dot">W2</div>
      <div class="week-content">
        <div class="week-header">
          <div class="week-date">5월 15일 금요일</div>
          <div class="week-badge">문서 자동화</div>
        </div>
        <h3 class="week-title">보고서·정책 브리프<br>초안 AI 자동생성</h3>
        <p class="week-tagline">"문서 작성 시간 절반, 내용의 깊이는 두 배로"</p>
        <div class="week-grid">
          <div class="week-box reveal stagger-1">
            <div class="week-box-label">무엇을 배우나요</div>
            <div class="week-box-content">연구 보고서, 정책 브리프, 요약문을 AI가 구조화된 초안으로 자동 생성하는 워크플로우를 익힙니다. 논리 검증, 섹션별 자동 작성, 참고문헌 정리까지 다룹니다.</div>
          </div>
          <div class="week-box reveal stagger-2">
            <div class="week-box-label">왜 필요한가요</div>
            <div class="week-box-content">연구진의 핵심 역량은 '분석과 판단'입니다. 문서 초안 작성에 쏟는 시간을 AI에 위임하면, 연구자는 더 중요한 문제에 집중할 수 있습니다.</div>
          </div>
          <div class="week-box reveal stagger-3">
            <div class="week-box-label">세션 후 달라지는 것</div>
            <div class="week-box-content">보고서 초안 완성 시간이 대폭 단축됩니다. AI가 생성한 골격 위에서 수정·보완하는 방식으로 작업 패러다임이 바뀝니다.</div>
          </div>
        </div>
        <div class="week-keywords">
          <span class="keyword">구조화 프롬프팅</span>
          <span class="keyword">논리 검증</span>
          <span class="keyword">정책 브리프 자동화</span>
          <span class="keyword">컨텍스트 엔지니어링</span>
          <span class="keyword">초안 자동생성</span>
        </div>
        <div class="outcome-bar">
          <div class="outcome-label">기대 효과</div>
          <div class="outcome-text">반복적인 문서 작성 업무에서 해방되어 <strong>연구의 본질적 가치 창출</strong>에 더 많은 시간을 투자할 수 있습니다. <strong>다양한 문서 유형에 즉시 적용</strong> 가능합니다.</div>
        </div>
      </div>
    </div>
    <!-- W3 -->
    <div class="week-card w3 reveal stagger-3">
      <div class="week-dot">W3</div>
      <div class="week-content">
        <div class="week-header">
          <div class="week-date">5월 22일 금요일</div>
          <div class="week-badge">데이터 시각화</div>
        </div>
        <h3 class="week-title">AI 활용 데이터 분석<br>+ 시각화 고도화</h3>
        <p class="week-tagline">"데이터가 이야기하게 만드는 법"</p>
        <div class="week-grid">
          <div class="week-box reveal stagger-1">
            <div class="week-box-label">무엇을 배우나요</div>
            <div class="week-box-content">복잡한 통계·정책 데이터를 AI를 활용해 빠르게 분석하고, 차트·인포그래픽으로 시각화하는 방법을 실습합니다.</div>
          </div>
          <div class="week-box reveal stagger-2">
            <div class="week-box-label">왜 필요한가요</div>
            <div class="week-box-content">아무리 좋은 연구도 '보여지지 않으면' 영향력이 없습니다. 정책 결정자를 설득하려면 데이터를 직관적으로 전달하는 시각화 역량이 필수입니다.</div>
          </div>
          <div class="week-box reveal stagger-3">
            <div class="week-box-label">세션 후 달라지는 것</div>
            <div class="week-box-content">복잡한 데이터셋을 몇 분 안에 시각화할 수 있는 역량이 생깁니다. 발표 자료의 설득력과 전달력이 획기적으로 높아집니다.</div>
          </div>
        </div>
        <div class="week-keywords">
          <span class="keyword">데이터 시각화</span>
          <span class="keyword">차트 자동 생성</span>
          <span class="keyword">인포그래픽</span>
          <span class="keyword">데이터 스토리텔링</span>
          <span class="keyword">정책 커뮤니케이션</span>
        </div>
        <div class="outcome-bar">
          <div class="outcome-label">기대 효과</div>
          <div class="outcome-text">연구 결과를 <strong>시각적 내러티브로 전환</strong>하여 정책 수용도를 높입니다. 디자인 전문가 없이도 <strong>수준 높은 인포그래픽</strong>을 직접 제작할 수 있게 됩니다.</div>
        </div>
      </div>
    </div>
    <!-- W4 -->
    <div class="week-card w4 reveal stagger-4">
      <div class="week-dot">W4</div>
      <div class="week-content">
        <div class="week-header">
          <div class="week-date">5월 29일 금요일</div>
          <div class="week-badge">지식 관리</div>
        </div>
        <h3 class="week-title">NotebookLM으로<br>지식관리 시스템 구축</h3>
        <p class="week-tagline">"연구원 전체의 지식을 하나의 두뇌로"</p>
        <div class="week-grid">
          <div class="week-box reveal stagger-1">
            <div class="week-box-label">무엇을 배우나요</div>
            <div class="week-box-content">Google NotebookLM을 활용해 방대한 연구 자료를 AI 기반 지식 베이스로 구조화합니다. RAG 기반 문서 질의응답, 아이디어 맵핑, 슬라이드 자동 제작까지 실습합니다.</div>
          </div>
          <div class="week-box reveal stagger-2">
            <div class="week-box-label">왜 필요한가요</div>
            <div class="week-box-content">연구원에 쌓인 수백 건의 보고서와 자료들이 '잠자는 지식'으로 남아있습니다. NotebookLM은 이 자산을 즉시 활용 가능한 살아있는 지식으로 깨웁니다.</div>
          </div>
          <div class="week-box reveal stagger-3">
            <div class="week-box-label">세션 후 달라지는 것</div>
            <div class="week-box-content">기존 연구 자료에서 필요한 인사이트를 수초 안에 추출할 수 있습니다. 새 연구 착수 시 선행 연구 검토 시간이 획기적으로 단축됩니다.</div>
          </div>
        </div>
        <div class="week-keywords">
          <span class="keyword">NotebookLM</span>
          <span class="keyword">RAG</span>
          <span class="keyword">지식 베이스</span>
          <span class="keyword">아이디어 맵핑</span>
          <span class="keyword">슬라이드 자동 제작</span>
          <span class="keyword">AI 플레이북</span>
        </div>
        <div class="outcome-bar">
          <div class="outcome-label">기대 효과</div>
          <div class="outcome-text">4주 세미나를 마무리하며 <strong>연구원 전체의 AI 플레이북</strong>이 완성됩니다. 조직 단위의 <strong>지식 자산 관리 체계</strong>를 구축하는 첫 걸음이 됩니다.</div>
        </div>
      </div>
    </div>
  </div>
</section>
```

- [ ] **Step 3: Commit**
```bash
git add index.html
git commit -m "feat: 4-week curriculum timeline section"
```

---

## Task 6: Schedule (Gantt) Section

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Add Schedule CSS**

```css
  /* ─── SCHEDULE ─── */
  .schedule-section { padding:5rem 2rem; max-width:900px; margin:0 auto; }
  .gantt { display:flex; flex-direction:column; gap:12px; }
  .gantt-row { display:flex; align-items:center; gap:1rem; }
  .gantt-date { font-family:var(--mono); font-size:12px; color:var(--text-3); width:72px; flex-shrink:0; }
  .gantt-bar-wrap { flex:1; height:48px; background:rgba(255,255,255,0.02); border-radius:10px; overflow:hidden; border:1px solid var(--border-sub); }
  .gantt-bar { height:100%; border-radius:10px; display:flex; align-items:center; padding:0 16px; width:0%; overflow:hidden; white-space:nowrap; transition:width 0.9s cubic-bezier(0.16,1,0.3,1); }
  .gantt-row.visible .gantt-bar { width:100%; }
  .gantt-label { font-size:13px; font-weight:500; color:#fff; }
  .gantt-w1 { background:rgba(59,130,246,0.4); }
  .gantt-w2 { background:rgba(16,185,129,0.4); }
  .gantt-w3 { background:rgba(245,158,11,0.4); }
  .gantt-w4 { background:rgba(139,92,246,0.4); }
```

- [ ] **Step 2: Add Schedule HTML** (after curriculum section)

```html
<div class="divider"></div>
<section class="schedule-section" id="schedule">
  <div class="section-header reveal">
    <p class="section-eyebrow eyebrow-blue">Schedule</p>
    <h2 class="section-title">4주 세미나 일정</h2>
  </div>
  <div class="gantt">
    <div class="gantt-row">
      <div class="gantt-date">05.08 금</div>
      <div class="gantt-bar-wrap">
        <div class="gantt-bar gantt-w1">
          <span class="gantt-label">W1 · AI 인사이트 — AI가 바꾸는 일의 미래</span>
        </div>
      </div>
    </div>
    <div class="gantt-row">
      <div class="gantt-date">05.15 금</div>
      <div class="gantt-bar-wrap">
        <div class="gantt-bar gantt-w2">
          <span class="gantt-label">W2 · 보고서·정책 브리프 초안 AI 자동생성</span>
        </div>
      </div>
    </div>
    <div class="gantt-row">
      <div class="gantt-date">05.22 금</div>
      <div class="gantt-bar-wrap">
        <div class="gantt-bar gantt-w3">
          <span class="gantt-label">W3 · AI 활용 데이터 분석 + 시각화</span>
        </div>
      </div>
    </div>
    <div class="gantt-row">
      <div class="gantt-date">05.29 금</div>
      <div class="gantt-bar-wrap">
        <div class="gantt-bar gantt-w4">
          <span class="gantt-label">W4 · NotebookLM 지식관리 시스템 구축</span>
        </div>
      </div>
    </div>
  </div>
</section>
```

- [ ] **Step 3: Commit**
```bash
git add index.html
git commit -m "feat: schedule gantt section"
```

---

## Task 7: Tools Section

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Add Tools CSS**

```css
  /* ─── TOOLS ─── */
  .tools-section { padding:6rem 2rem; background:var(--bg-mid); border-top:1px solid var(--border-sub); border-bottom:1px solid var(--border-sub); }
  .tools-inner { max-width:960px; margin:0 auto; }
  .tools-grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(160px,1fr)); gap:1rem; margin-top:3rem; }
  .tool-card {
    background:var(--bg-card); border:1px solid var(--border);
    border-radius:12px; padding:1.5rem 1.2rem; text-align:center;
    transition:border-color 0.2s, background 0.2s, transform 0.2s;
    cursor:default;
  }
  .tool-card:hover { background:var(--bg-card-2); border-color:rgba(59,130,246,0.3); transform:translateY(-2px); }
  .tool-icon { width:48px; height:48px; border-radius:12px; margin:0 auto 0.8rem; display:flex; align-items:center; justify-content:center; font-size:22px; background:rgba(255,255,255,0.04); border:1px solid var(--border-sub); }
  .tool-name { font-size:14px; font-weight:500; color:var(--text-1); margin-bottom:4px; }
  .tool-desc { font-size:12px; color:var(--text-3); line-height:1.5; }
  .tool-type { font-size:10px; font-family:var(--mono); color:var(--text-3); letter-spacing:0.08em; text-transform:uppercase; margin-top:6px; }
```

- [ ] **Step 2: Add Tools HTML** (after schedule section)

```html
<div class="divider"></div>
<section class="tools-section" id="tools">
  <div class="tools-inner">
    <div class="section-header reveal">
      <p class="section-eyebrow eyebrow-purple">AI Toolkit</p>
      <h2 class="section-title">실습에서 사용하는 AI 도구</h2>
    </div>
    <div class="tools-grid">
      <div class="tool-card reveal stagger-1">
        <div class="tool-icon">🤖</div>
        <div class="tool-name">ChatGPT</div>
        <div class="tool-desc">범용 AI 어시스턴트, 문서 초안 및 아이디어 발굴</div>
        <div class="tool-type">LLM</div>
      </div>
      <div class="tool-card reveal stagger-2">
        <div class="tool-icon">✦</div>
        <div class="tool-name">Claude</div>
        <div class="tool-desc">긴 문서 분석·요약, 정책 브리프 자동 생성</div>
        <div class="tool-type">LLM</div>
      </div>
      <div class="tool-card reveal stagger-3">
        <div class="tool-icon">💎</div>
        <div class="tool-name">Gemini</div>
        <div class="tool-desc">멀티모달 분석, Google Workspace 연동</div>
        <div class="tool-type">LLM</div>
      </div>
      <div class="tool-card reveal stagger-4">
        <div class="tool-icon">🔍</div>
        <div class="tool-name">Perplexity</div>
        <div class="tool-desc">실시간 딥리서치, 출처 기반 정보 수집</div>
        <div class="tool-type">LLM + Search</div>
      </div>
      <div class="tool-card reveal stagger-5">
        <div class="tool-icon">📓</div>
        <div class="tool-name">NotebookLM</div>
        <div class="tool-desc">문서 기반 지식관리, RAG 질의응답, 슬라이드 자동 제작</div>
        <div class="tool-type">Agent Tool</div>
      </div>
    </div>
  </div>
</section>
```

- [ ] **Step 3: Commit**
```bash
git add index.html
git commit -m "feat: AI tools section (ChatGPT, Claude, Gemini, Perplexity, NotebookLM)"
```

---

## Task 8: Instructor + Benefits Sections

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Add Instructor + Benefits CSS**

```css
  /* ─── INSTRUCTOR ─── */
  .instructor-section { padding:6rem 2rem; background:var(--bg-mid); border-top:1px solid var(--border-sub); }
  .instructor-inner { max-width:800px; margin:0 auto; display:grid; grid-template-columns:auto 1fr; gap:3rem; align-items:start; }
  .avatar-circle {
    width:100px; height:100px; border-radius:50%;
    background:linear-gradient(135deg, var(--accent), var(--accent4));
    display:flex; align-items:center; justify-content:center;
    font-size:2.2rem; font-weight:700; color:#fff; flex-shrink:0;
    box-shadow:0 0 40px rgba(59,130,246,0.25);
    border:1px solid var(--border);
  }
  .instructor-name { font-family:var(--serif); font-size:1.6rem; font-weight:700; margin-bottom:4px; letter-spacing:-0.24px; }
  .instructor-title { font-family:var(--mono); font-size:12px; color:var(--accent); letter-spacing:0.08em; margin-bottom:1rem; }
  .instructor-bio { font-size:0.95rem; color:var(--text-2); line-height:1.85; margin-bottom:1.2rem; }
  .instructor-tags { display:flex; flex-wrap:wrap; gap:8px; margin-bottom:1rem; }
  .itag { font-size:11px; padding:4px 12px; border-radius:9999px; background:rgba(59,130,246,0.08); color:var(--accent); border:1px solid rgba(59,130,246,0.2); font-family:var(--mono); }
  .instructor-contact { font-size:13px; color:var(--text-3); font-family:var(--mono); }
  .instructor-contact a { color:var(--accent); text-decoration:none; }
  .instructor-contact a:hover { text-decoration:underline; }

  /* ─── BENEFITS ─── */
  .benefits-section { padding:6rem 2rem; max-width:1000px; margin:0 auto; }
  .benefits-grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(280px,1fr)); gap:1.5rem; margin-top:3rem; }
  .benefit-card {
    background:var(--bg-card); border:1px solid var(--border);
    backdrop-filter:var(--glass-blur); border-radius:14px; padding:1.8rem;
    transition:border-color 0.2s, background 0.2s;
  }
  .benefit-card:hover { background:var(--bg-card-2); border-color:rgba(59,130,246,0.3); }
  .benefit-num { font-family:var(--mono); font-size:2.5rem; font-weight:700; color:rgba(59,130,246,0.18); line-height:1; margin-bottom:0.8rem; }
  .benefit-title { font-size:1rem; font-weight:600; margin-bottom:0.6rem; color:var(--text-1); letter-spacing:-0.24px; }
  .benefit-desc { font-size:13px; color:var(--text-2); line-height:1.75; }
```

- [ ] **Step 2: Add Instructor + Benefits HTML** (after tools section)

```html
<div class="divider"></div>
<section class="instructor-section" id="instructor">
  <div class="instructor-inner">
    <div class="avatar-circle reveal-scale">종찬</div>
    <div>
      <p class="instructor-title reveal">강사 소개</p>
      <h2 class="instructor-name reveal">이종찬</h2>
      <div class="instructor-tags reveal">
        <span class="itag">넥스트코웍 대표</span>
        <span class="itag">AI 실무 교육</span>
        <span class="itag">워크플로우 자동화</span>
        <span class="itag">조직 AI 전환</span>
      </div>
      <p class="instructor-bio reveal">
        공공기관·연구기관의 AI 실무 도입 전문가. 전북연구원을 포함한 다수 기관에서
        연구진과 실무진을 대상으로 현장 밀착형 AI 교육을 진행해왔습니다.
        "이론보다 실무" — 모든 세션은 다음 날 바로 업무에 적용할 수 있도록 설계됩니다.
        교육 후 강의자료 PDF와 AI 플레이북을 제공하여 학습이 조직 자산으로 남도록 합니다.
      </p>
      <p class="instructor-contact reveal">
        <a href="mailto:ceo@nextcw.com">ceo@nextcw.com</a> · 010-9765-7749
      </p>
    </div>
  </div>
</section>

<div class="divider"></div>
<section class="benefits-section">
  <div class="section-header reveal">
    <p class="section-eyebrow eyebrow-green">Why Join</p>
    <h2 class="section-title">이 세미나가 다른 이유</h2>
  </div>
  <div class="benefits-grid">
    <div class="benefit-card reveal stagger-1">
      <div class="benefit-num">01</div>
      <div class="benefit-title">이론 없이 바로 실습</div>
      <div class="benefit-desc">모든 세션은 실제 연구 업무 시나리오를 기반으로 구성됩니다. 강의를 듣는 것이 아니라 직접 손으로 따라하며 익힙니다.</div>
    </div>
    <div class="benefit-card reveal stagger-2">
      <div class="benefit-num">02</div>
      <div class="benefit-title">맞춤형 커리큘럼</div>
      <div class="benefit-desc">전북연구원의 업무 프로세스 — 리서치, 보고서, 정책 브리프, 데이터 시각화 — 에 특화된 내용으로 구성되어 있습니다.</div>
    </div>
    <div class="benefit-card reveal stagger-3">
      <div class="benefit-num">03</div>
      <div class="benefit-title">조직 자산으로 남는 교육</div>
      <div class="benefit-desc">세미나 종료 후 강의자료 PDF와 연구원 AI 플레이북을 제공합니다. 개인 역량을 넘어 기관 전체의 지식 자산이 됩니다.</div>
    </div>
  </div>
</section>
```

- [ ] **Step 3: Commit**
```bash
git add index.html
git commit -m "feat: instructor profile + benefits sections"
```

---

## Task 9: FAQ + CTA + Footer

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Add FAQ + CTA + Footer CSS**

```css
  /* ─── FAQ ─── */
  .faq-section { padding:5rem 2rem; max-width:800px; margin:0 auto; }
  .faq-list { display:flex; flex-direction:column; gap:8px; margin-top:3rem; }
  .faq-item { background:var(--bg-card); border:1px solid var(--border); border-radius:12px; overflow:hidden; transition:border-color 0.2s; }
  .faq-item.open { border-color:rgba(59,130,246,0.35); background:var(--bg-card-2); }
  .faq-trigger {
    width:100%; background:none; border:none; color:var(--text-1);
    padding:1.2rem 1.5rem; display:flex; justify-content:space-between; align-items:center;
    cursor:pointer; font-size:0.95rem; font-family:var(--sans); text-align:left; gap:1rem;
    transition:background 0.2s;
  }
  .faq-item.open .faq-trigger { background:rgba(59,130,246,0.05); }
  .faq-icon { font-size:20px; color:var(--accent); flex-shrink:0; transition:transform 0.3s cubic-bezier(0.16,1,0.3,1); line-height:1; }
  .faq-item.open .faq-icon { transform:rotate(45deg); }
  .faq-body { max-height:0; overflow:hidden; transition:max-height 0.4s ease, padding 0.3s ease; padding:0 1.5rem; }
  .faq-item.open .faq-body { max-height:300px; padding:0 1.5rem 1.2rem; }
  .faq-body p { font-size:14px; color:var(--text-2); line-height:1.8; }

  /* ─── CTA ─── */
  .cta-section { padding:7rem 2rem; text-align:center; background:var(--bg-mid); border-top:1px solid var(--border-sub); position:relative; overflow:hidden; }
  .cta-orb { position:absolute; width:500px; height:500px; border-radius:50%; filter:blur(90px); background:var(--orb-blue); top:-250px; left:50%; transform:translateX(-50%); pointer-events:none; opacity:0.35; }
  .cta-inner { position:relative; z-index:1; }
  .cta-title { font-family:var(--serif); font-size:clamp(1.6rem,3vw,2.4rem); font-weight:700; margin-bottom:1rem; letter-spacing:-0.704px; }
  .cta-sub { font-size:1rem; color:var(--text-2); margin-bottom:2.5rem; }
  .cta-card {
    display:inline-flex; flex-direction:column; gap:10px;
    background:var(--bg-card); border:1px solid var(--border);
    backdrop-filter:var(--glass-blur); border-radius:14px;
    padding:2rem 3rem; text-align:left; margin-bottom:2rem;
    transition:border-color 0.2s, background 0.2s;
  }
  .cta-card:hover { background:var(--bg-card-2); border-color:rgba(59,130,246,0.35); }
  .cta-row { display:flex; gap:1rem; align-items:baseline; }
  .cta-key { font-family:var(--mono); font-size:10px; color:var(--text-3); width:64px; flex-shrink:0; letter-spacing:0.06em; text-transform:uppercase; }
  .cta-val { font-size:14px; color:var(--text-2); }
  .cta-val a { color:var(--accent); text-decoration:none; }
  .cta-val a:hover { text-decoration:underline; }
  .cta-actions { display:flex; gap:1rem; justify-content:center; flex-wrap:wrap; }

  /* ─── FOOTER ─── */
  footer {
    padding:2rem 3rem; border-top:1px solid var(--border-sub);
    display:flex; align-items:center; justify-content:space-between;
    font-size:12px; color:var(--text-3); font-family:var(--mono); flex-wrap:wrap; gap:1rem;
  }
  footer a { color:var(--text-3); text-decoration:none; }
  footer a:hover { color:var(--text-2); }
```

- [ ] **Step 2: Add FAQ + CTA + Footer HTML** (after benefits section)

```html
<div class="divider"></div>
<section class="faq-section">
  <div class="section-header reveal">
    <p class="section-eyebrow eyebrow-amber">FAQ</p>
    <h2 class="section-title">자주 묻는 질문</h2>
  </div>
  <div class="faq-list">
    <div class="faq-item reveal stagger-1">
      <button class="faq-trigger" onclick="toggleFaq(this)">
        <span>AI를 전혀 써본 적 없어도 괜찮나요?</span>
        <span class="faq-icon">+</span>
      </button>
      <div class="faq-body">
        <p>네, 전혀 문제없습니다. 1주차는 AI 입문자를 위한 튼튼한 기초를 다루는 세션입니다. ChatGPT·Claude를 처음 열어보는 분도 4주 후에는 업무에 바로 활용할 수 있도록 단계별로 진행합니다.</p>
      </div>
    </div>
    <div class="faq-item reveal stagger-2">
      <button class="faq-trigger" onclick="toggleFaq(this)">
        <span>노트북이나 특별한 장비가 필요한가요?</span>
        <span class="faq-icon">+</span>
      </button>
      <div class="faq-body">
        <p>인터넷이 연결된 노트북이면 충분합니다. 모든 AI 도구는 웹 브라우저에서 바로 사용할 수 있으며, 별도 소프트웨어 설치는 필요하지 않습니다. 태블릿보다는 키보드가 있는 노트북을 권장합니다.</p>
      </div>
    </div>
    <div class="faq-item reveal stagger-3">
      <button class="faq-trigger" onclick="toggleFaq(this)">
        <span>세미나 후 자료를 받을 수 있나요?</span>
        <span class="faq-icon">+</span>
      </button>
      <div class="faq-body">
        <p>매 세션 후 강의자료 PDF를 제공합니다. 4주 과정 종료 시에는 연구원 맞춤형 AI 플레이북을 제공하여 이후에도 팀 전체가 지속적으로 활용할 수 있도록 합니다.</p>
      </div>
    </div>
    <div class="faq-item reveal stagger-4">
      <button class="faq-trigger" onclick="toggleFaq(this)">
        <span>불참 시 어떻게 되나요?</span>
        <span class="faq-icon">+</span>
      </button>
      <div class="faq-body">
        <p>각 주차는 독립적인 주제로 구성되어 있어 한 세션을 놓쳐도 다음 세션 참여에 지장이 없습니다. 강의자료는 세션 후 공유되므로 부재 시에도 내용을 확인하실 수 있습니다.</p>
      </div>
    </div>
  </div>
</section>

<div class="divider"></div>
<section class="cta-section" id="cta">
  <div class="cta-orb"></div>
  <div class="cta-inner">
    <p class="section-eyebrow eyebrow-blue reveal" style="margin-bottom:1rem">Contact</p>
    <h2 class="cta-title reveal">세미나에 참여하세요</h2>
    <p class="cta-sub reveal">4주, 60분 — 연구원의 AI 실무 역량이 달라집니다.</p>
    <div class="cta-card reveal">
      <div class="cta-row">
        <span class="cta-key">기간</span>
        <span class="cta-val">2026년 5월 8일 – 5월 29일</span>
      </div>
      <div class="cta-row">
        <span class="cta-key">일정</span>
        <span class="cta-val">매주 금요일 AM 8:00 – 9:00</span>
      </div>
      <div class="cta-row">
        <span class="cta-key">장소</span>
        <span class="cta-val">전북연구원</span>
      </div>
      <div class="cta-row">
        <span class="cta-key">문의</span>
        <span class="cta-val">
          <a href="mailto:ceo@nextcw.com">ceo@nextcw.com</a> · 010-9765-7749
        </span>
      </div>
      <div class="cta-row">
        <span class="cta-key">강사</span>
        <span class="cta-val">이종찬 대표 · 넥스트코웍</span>
      </div>
    </div>
    <div class="cta-actions reveal">
      <a href="mailto:ceo@nextcw.com" class="btn-primary">문의하기</a>
      <a href="#curriculum" class="btn-ghost">커리큘럼 다시 보기</a>
    </div>
  </div>
</section>

<footer>
  <span>© 2026 전북연구원 × 넥스트코웍</span>
  <span>AI 세미나 2026.05 | 강사: 이종찬 · <a href="mailto:ceo@nextcw.com">ceo@nextcw.com</a></span>
</footer>
```

- [ ] **Step 3: Commit**
```bash
git add index.html
git commit -m "feat: FAQ + CTA + footer sections"
```

---

## Task 10: JavaScript + Responsive CSS

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Add responsive CSS**

```css
  /* ─── RESPONSIVE ─── */
  @media (max-width:700px) {
    nav { padding:1rem 1.5rem; }
    .nav-links { display:none; }
    .timeline-line, .timeline-line-fill { left:20px; }
    .week-card { grid-template-columns:40px 1fr; gap:1rem; }
    .week-dot { width:40px; height:40px; font-size:11px; }
    .week-content { padding:1.5rem; }
    .week-grid { grid-template-columns:1fr; }
    .instructor-inner { grid-template-columns:1fr; }
    .ba-item { flex-direction:column; text-align:center; }
    .cta-card { padding:1.5rem; }
    footer { flex-direction:column; text-align:center; }
  }
```

- [ ] **Step 2: Add full JavaScript** (before `</body>`)

```html
<script>
// ─── SCROLL PROGRESS ───
window.addEventListener('scroll', () => {
  const docH = document.documentElement.scrollHeight - window.innerHeight;
  document.getElementById('scroll-progress').style.width = (window.scrollY / docH * 100) + '%';
}, { passive: true });

// ─── CUSTOM CURSOR ───
const cursorDot  = document.getElementById('cursor-dot');
const cursorRing = document.getElementById('cursor-ring');
document.addEventListener('mousemove', e => {
  cursorDot.style.left  = e.clientX + 'px';
  cursorDot.style.top   = e.clientY + 'px';
  cursorRing.style.left = e.clientX + 'px';
  cursorRing.style.top  = e.clientY + 'px';
});

// ─── REVEAL ───
function initReveal() {
  const obs = new IntersectionObserver(entries => {
    entries.forEach(e => { if (e.isIntersecting) e.target.classList.add('visible'); });
  }, { threshold: 0.12 });
  document.querySelectorAll('.reveal,.reveal-left,.reveal-right,.reveal-scale').forEach(el => obs.observe(el));
}

// ─── TIMELINE LINE ───
function initTimelineLine() {
  const fill = document.querySelector('.timeline-line-fill');
  const tl   = document.querySelector('.timeline');
  if (!fill || !tl) return;
  const update = () => {
    const r = tl.getBoundingClientRect();
    const p = Math.min(Math.max((window.innerHeight - r.top) / (r.height + window.innerHeight), 0), 1);
    fill.style.height = (p * 100) + '%';
  };
  window.addEventListener('scroll', update, { passive: true });
  update();
}

// ─── WEEK DOT PULSE ───
function initWeekDotPulse() {
  const obs = new IntersectionObserver(entries => {
    entries.forEach(e => {
      if (e.isIntersecting) {
        const dot = e.target.querySelector('.week-dot');
        if (dot && !dot.dataset.pulsed) {
          dot.classList.add('pulse');
          dot.dataset.pulsed = '1';
          setTimeout(() => dot.classList.remove('pulse'), 700);
        }
      }
    });
  }, { threshold: 0.3 });
  document.querySelectorAll('.week-card').forEach(el => obs.observe(el));
}

// ─── COUNTER ───
function animateCounter(el) {
  const target = parseFloat(el.dataset.target);
  if (isNaN(target)) return;
  const duration = 1200;
  const start = performance.now();
  const update = now => {
    const t = Math.min((now - start) / duration, 1);
    const eased = 1 - Math.pow(1 - t, 3);
    el.textContent = Math.round(target * eased);
    if (t < 1) requestAnimationFrame(update);
  };
  requestAnimationFrame(update);
}
function initCounters() {
  const obs = new IntersectionObserver(entries => {
    entries.forEach(e => {
      if (e.isIntersecting && !e.target.dataset.done) {
        e.target.dataset.done = '1';
        animateCounter(e.target);
      }
    });
  }, { threshold: 0.5 });
  document.querySelectorAll('.counter-num').forEach(el => obs.observe(el));
}

// ─── GANTT ───
function initGantt() {
  const obs = new IntersectionObserver((entries) => {
    entries.forEach((entry, i) => {
      if (entry.isIntersecting) {
        setTimeout(() => entry.target.classList.add('visible'), i * 120);
        obs.unobserve(entry.target);
      }
    });
  }, { threshold: 0.3 });
  document.querySelectorAll('.gantt-row').forEach(el => obs.observe(el));
}

// ─── FAQ ───
function toggleFaq(btn) {
  const item = btn.closest('.faq-item');
  const isOpen = item.classList.contains('open');
  document.querySelectorAll('.faq-item.open').forEach(el => el.classList.remove('open'));
  if (!isOpen) item.classList.add('open');
}

// ─── CURSOR HOVER ───
function initCursorHover() {
  document.querySelectorAll('a,button,.tool-card,.week-content,.stat-card,.benefit-card').forEach(el => {
    el.addEventListener('mouseenter', () => {
      cursorDot.style.transform  = 'translate(-50%,-50%) scale(1.5)';
      cursorRing.style.width     = '48px';
      cursorRing.style.height    = '48px';
    });
    el.addEventListener('mouseleave', () => {
      cursorDot.style.transform  = 'translate(-50%,-50%) scale(1)';
      cursorRing.style.width     = 'var(--cursor-ring-size)';
      cursorRing.style.height    = 'var(--cursor-ring-size)';
    });
  });
}

// ─── INIT ───
document.addEventListener('DOMContentLoaded', () => {
  initReveal();
  initTimelineLine();
  initWeekDotPulse();
  initCounters();
  initGantt();
  initCursorHover();
});
</script>
```

- [ ] **Step 3: Final commit**
```bash
git add index.html
git commit -m "feat: JS interactions + responsive CSS — landing page complete"
```

---

## Self-Review Checklist

- [x] All 12 sections covered (Nav, Hero, Story, Infographic, Curriculum×4, Schedule, Tools, Instructor, Benefits, FAQ, CTA, Footer)
- [x] PDF content: 강사명(이종찬), 연락처(ceo@nextcw.com, 010-9765-7749), 도구(ChatGPT/Claude/Gemini/Perplexity/NotebookLM), 일정(5/8·15·22·29) 모두 반영
- [x] Linear design tokens: letter-spacing, font-feature-settings, rgba borders, luminance bg steps
- [x] All CSS class names consistent between CSS blocks and HTML blocks
- [x] JavaScript: all functions defined before DOMContentLoaded call, no undefined references
- [x] No TBD/TODO placeholders
- [x] Responsive breakpoint covers nav-links hidden, timeline collapsed, instructor grid stacked
