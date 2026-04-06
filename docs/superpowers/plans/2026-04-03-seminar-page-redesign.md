# Seminar Page Redesign Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 전북연구원 AI 세미나 랜딩 페이지를 Immersive Gradient Dark + Scroll-Driven 디자인으로 전면 개편하고 5개 신규 섹션을 추가한다.

**Architecture:** Agent 1이 CSS 시스템·Hero·Nav를 포함한 골격 파일(`index-skeleton.html`)을 생성하면, Agent 2·3·4가 병렬로 각자 담당 섹션 HTML 스니펫을 생성하고, Agent 5가 전체를 조립하여 최종 `index.html`을 출력한다.

**Tech Stack:** Vanilla HTML/CSS/JS, Google Fonts CDN (Noto Sans KR · Noto Serif KR · Space Mono), IntersectionObserver API, requestAnimationFrame

---

## Task 1: CSS 시스템 + Hero + Navigation 골격 (Agent 1)

**Files:**
- Create: `index-skeleton.html`

**이 태스크의 역할:** 다른 모든 에이전트가 참조할 CSS 변수·클래스·JS 유틸리티를 정의한다. 이 파일이 완성되어야 Task 2·3·4가 병렬로 시작할 수 있다.

- [ ] **Step 1: 파일 생성 — HEAD + CSS 변수 + 전체 스타일**

`index-skeleton.html` 을 아래 내용으로 생성한다.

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
  /* ─── TOKENS ─── */
  :root {
    --navy: #0B1221;
    --navy-mid: #121C30;
    --navy-card: #18243A;
    --navy-border: #1E2E4A;
    --accent: #3B82F6;
    --accent-glow: rgba(59,130,246,0.15);
    --accent2: #10B981;
    --accent3: #F59E0B;
    --accent4: #8B5CF6;
    --text-primary: #F1F5F9;
    --text-secondary: #94A3B8;
    --text-muted: #475569;
    --serif: 'Noto Serif KR', serif;
    --sans: 'Noto Sans KR', sans-serif;
    --mono: 'Space Mono', monospace;
    --w1: #3B82F6;
    --w2: #10B981;
    --w3: #F59E0B;
    --w4: #8B5CF6;
    /* ─── NEW ─── */
    --glass-bg: rgba(255,255,255,0.05);
    --glass-border: rgba(255,255,255,0.08);
    --glass-blur: blur(12px);
    --orb-blue: rgba(59,130,246,0.4);
    --orb-purple: rgba(139,92,246,0.35);
    --orb-pink: rgba(236,72,153,0.3);
    --gradient-text: linear-gradient(90deg, #60a5fa, #a78bfa, #f472b6);
    --scroll-bar-height: 3px;
    --cursor-size: 8px;
    --cursor-ring-size: 32px;
    --reveal-duration: 0.6s;
    --reveal-ease: cubic-bezier(0.16,1,0.3,1);
    --stagger-step: 0.1s;
    --tool-glow: rgba(59,130,246,0.3);
  }

  * { margin:0; padding:0; box-sizing:border-box; }
  body { font-family:var(--sans); background:var(--navy); color:var(--text-primary); line-height:1.7; overflow-x:hidden; cursor:none; }
  @media (hover:none) { body { cursor:auto; } }

  /* ─── SCROLL PROGRESS BAR ─── */
  #scroll-progress {
    position:fixed; top:0; left:0; height:var(--scroll-bar-height);
    width:0%; z-index:300;
    background: var(--gradient-text);
    background-size: 200% 100%;
    animation: gradientShift 4s ease infinite;
    transition: width 0.1s linear;
  }

  /* ─── CUSTOM CURSOR ─── */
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
    50% { background-position:100% 50%; }
  }
  @keyframes fadeUp {
    from { opacity:0; transform:translateY(20px); }
    to { opacity:1; transform:translateY(0); }
  }
  @keyframes bounce {
    0%,100% { transform:translateX(-50%) translateY(0); }
    50% { transform:translateX(-50%) translateY(6px); }
  }
  @keyframes dotPulse {
    0% { box-shadow:0 0 0 0 rgba(59,130,246,0.4); }
    70% { box-shadow:0 0 0 10px rgba(59,130,246,0); }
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
  .reveal.visible, .reveal-left.visible, .reveal-right.visible, .reveal-scale.visible {
    opacity:1; transform:none;
  }
  .stagger-1 { transition-delay:0.1s; }
  .stagger-2 { transition-delay:0.2s; }
  .stagger-3 { transition-delay:0.3s; }
  .stagger-4 { transition-delay:0.4s; }
  .stagger-5 { transition-delay:0.5s; }

  /* ─── GRADIENT TEXT ─── */
  .gradient-text {
    background: var(--gradient-text);
    background-size:200% 100%;
    -webkit-background-clip:text;
    -webkit-text-fill-color:transparent;
    background-clip:text;
    animation: gradientShift 4s ease infinite;
  }

  /* ─── NAV ─── */
  nav {
    position:fixed; top:0; left:0; right:0; z-index:100;
    display:flex; align-items:center; justify-content:space-between;
    padding:1rem 3rem;
    background:rgba(0,0,0,0.8);
    backdrop-filter:blur(16px);
    border-bottom:1px solid var(--navy-border);
    margin-top:var(--scroll-bar-height);
  }
  .nav-logo { font-family:var(--mono); font-size:13px; color:var(--accent); letter-spacing:0.08em; }
  .nav-tag { font-size:12px; color:var(--text-secondary); background:var(--navy-card); padding:4px 12px; border-radius:20px; border:1px solid var(--navy-border); }

  /* ─── HERO ─── */
  .hero {
    min-height:100vh; background:#000;
    display:flex; flex-direction:column; align-items:center; justify-content:center;
    padding:6rem 2rem 4rem;
    position:relative; text-align:center; overflow:hidden;
  }
  .hero-orb {
    position:absolute; border-radius:50%; filter:blur(70px);
    pointer-events:none;
  }
  .orb-blue  { width:600px; height:600px; background:var(--orb-blue);   top:-150px; left:-150px; animation:orbFloat 7s ease-in-out infinite; }
  .orb-purple{ width:500px; height:500px; background:var(--orb-purple); bottom:-100px; right:-100px; animation:orbFloat 9s ease-in-out infinite; animation-delay:-3s; }
  .orb-pink  { width:350px; height:350px; background:var(--orb-pink);   top:50%; left:45%; animation:orbFloat 11s ease-in-out infinite; animation-delay:-5s; }
  .hero-grid {
    position:absolute; inset:0; z-index:0;
    background-image:linear-gradient(rgba(30,46,74,0.2) 1px, transparent 1px),
                     linear-gradient(90deg, rgba(30,46,74,0.2) 1px, transparent 1px);
    background-size:60px 60px;
    mask-image:radial-gradient(ellipse 80% 80% at 50% 50%, black 20%, transparent 80%);
  }
  .hero-badge {
    font-family:var(--mono); font-size:12px; color:var(--accent);
    background:rgba(59,130,246,0.1); border:1px solid rgba(59,130,246,0.3);
    padding:6px 16px; border-radius:20px; margin-bottom:2rem;
    display:inline-block; position:relative; z-index:1;
    animation:fadeUp 0.6s ease both;
  }
  .hero-title {
    font-family:var(--serif); font-size:clamp(2.2rem,5vw,3.8rem);
    font-weight:700; line-height:1.25; max-width:780px;
    position:relative; z-index:1;
    animation:fadeUp 0.7s 0.1s ease both; margin-bottom:1.5rem;
  }
  .hero-subtitle {
    font-size:1.1rem; color:var(--text-secondary); max-width:560px;
    position:relative; z-index:1;
    animation:fadeUp 0.7s 0.2s ease both; margin-bottom:3rem; font-weight:300;
  }
  .hero-meta {
    display:flex; gap:2rem; justify-content:center; flex-wrap:wrap;
    position:relative; z-index:1;
    animation:fadeUp 0.7s 0.3s ease both;
  }
  .hero-meta-item { display:flex; flex-direction:column; align-items:center; gap:4px; }
  .hero-meta-label { font-size:11px; color:var(--text-muted); font-family:var(--mono); letter-spacing:0.1em; text-transform:uppercase; }
  .hero-meta-value { font-size:15px; font-weight:500; color:var(--text-primary); }
  .hero-scroll {
    position:absolute; bottom:2rem; left:50%; transform:translateX(-50%);
    z-index:1; display:flex; flex-direction:column; align-items:center; gap:6px;
    color:var(--text-muted); font-size:11px; font-family:var(--mono);
    animation:bounce 2s infinite;
  }
  .hero-scroll-arrow {
    width:20px; height:20px;
    border-right:1px solid var(--text-muted); border-bottom:1px solid var(--text-muted);
    transform:rotate(45deg);
  }

  /* ─── DIVIDER ─── */
  .divider { width:100%; height:1px; background:linear-gradient(90deg, transparent, var(--navy-border), transparent); }

  /* ─── SECTION COMMON ─── */
  .section-header { text-align:center; margin-bottom:4rem; }
  .section-eyebrow { font-family:var(--mono); font-size:12px; letter-spacing:0.12em; text-transform:uppercase; margin-bottom:1rem; }
  .section-title { font-family:var(--serif); font-size:clamp(1.6rem,3vw,2.2rem); line-height:1.35; font-weight:700; }
  .eyebrow-blue   { color:var(--accent); }
  .eyebrow-green  { color:var(--accent2); }
  .eyebrow-amber  { color:var(--accent3); }
  .eyebrow-purple { color:var(--accent4); }

  /* ─── STORY SECTION (overridden by agent3 HTML, keep base here) ─── */
  .story-section { padding:6rem 2rem; max-width:900px; margin:0 auto; }
  .story-eyebrow { font-family:var(--mono); font-size:12px; color:var(--accent2); letter-spacing:0.12em; text-transform:uppercase; margin-bottom:1rem; }
  .story-title { font-family:var(--serif); font-size:clamp(1.6rem,3vw,2.4rem); line-height:1.35; margin-bottom:1.5rem; font-weight:700; }
  .story-body { font-size:1.05rem; color:var(--text-secondary); line-height:1.9; max-width:720px; }
  .story-body strong { color:var(--text-primary); font-weight:500; }
  .stat-row { display:grid; grid-template-columns:repeat(auto-fit,minmax(160px,1fr)); gap:1rem; margin:3rem 0; }
  .stat-card { background:var(--glass-bg); border:1px solid var(--glass-border); backdrop-filter:var(--glass-blur); border-radius:12px; padding:1.5rem; text-align:center; transition:border-color 0.2s; }
  .stat-card:hover { border-color:rgba(59,130,246,0.4); }
  .stat-num { font-family:var(--mono); font-size:2rem; font-weight:700; color:var(--accent); display:block; margin-bottom:4px; }
  .stat-desc { font-size:13px; color:var(--text-secondary); }

  /* ─── CURRICULUM TIMELINE ─── */
  .overview-section { padding:5rem 2rem; max-width:1100px; margin:0 auto; }
  .timeline { position:relative; }
  .timeline-line { position:absolute; left:30px; top:0; bottom:0; width:1px; background:var(--navy-border); }
  .timeline-line-fill { position:absolute; top:0; left:0; width:100%; height:0%; background:linear-gradient(180deg, var(--accent), var(--accent4)); transition:height 0.12s linear; }
  .week-card {
    position:relative; display:grid; grid-template-columns:60px 1fr;
    gap:2rem; margin-bottom:3rem;
  }
  .week-dot {
    width:60px; height:60px; border-radius:50%;
    display:flex; align-items:center; justify-content:center;
    font-family:var(--mono); font-size:13px; font-weight:700;
    position:relative; z-index:1; flex-shrink:0; transition:box-shadow 0.3s;
  }
  .week-dot.pulse { animation:dotPulse 0.6s ease; }
  .w1 .week-dot { background:rgba(59,130,246,0.15); color:var(--w1); border:1.5px solid rgba(59,130,246,0.4); }
  .w2 .week-dot { background:rgba(16,185,129,0.15); color:var(--w2); border:1.5px solid rgba(16,185,129,0.4); }
  .w3 .week-dot { background:rgba(245,158,11,0.15); color:var(--w3); border:1.5px solid rgba(245,158,11,0.4); }
  .w4 .week-dot { background:rgba(139,92,246,0.15); color:var(--w4); border:1.5px solid rgba(139,92,246,0.4); }
  .week-content { background:var(--glass-bg); border:1px solid var(--glass-border); backdrop-filter:var(--glass-blur); border-radius:16px; padding:2rem 2.5rem; transition:border-color 0.2s; }
  .w1 .week-content:hover { border-color:rgba(59,130,246,0.4); }
  .w2 .week-content:hover { border-color:rgba(16,185,129,0.4); }
  .w3 .week-content:hover { border-color:rgba(245,158,11,0.4); }
  .w4 .week-content:hover { border-color:rgba(139,92,246,0.4); }
  .week-header { display:flex; align-items:flex-start; justify-content:space-between; margin-bottom:1.2rem; flex-wrap:wrap; gap:1rem; }
  .week-date { font-family:var(--mono); font-size:11px; color:var(--text-muted); letter-spacing:0.06em; }
  .week-badge { font-size:11px; padding:3px 10px; border-radius:20px; font-family:var(--mono); letter-spacing:0.04em; }
  .w1 .week-badge { background:rgba(59,130,246,0.1); color:var(--w1); border:1px solid rgba(59,130,246,0.25); }
  .w2 .week-badge { background:rgba(16,185,129,0.1); color:var(--w2); border:1px solid rgba(16,185,129,0.25); }
  .w3 .week-badge { background:rgba(245,158,11,0.1); color:var(--w3); border:1px solid rgba(245,158,11,0.25); }
  .w4 .week-badge { background:rgba(139,92,246,0.1); color:var(--w4); border:1px solid rgba(139,92,246,0.25); }
  .week-title { font-family:var(--serif); font-size:1.4rem; font-weight:700; margin-bottom:0.5rem; line-height:1.3; }
  .week-tagline { font-size:0.95rem; color:var(--text-secondary); margin-bottom:1.5rem; font-style:italic; }
  .week-grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(200px,1fr)); gap:1rem; margin:1.5rem 0; }
  .week-box { background:rgba(255,255,255,0.03); border:1px solid var(--navy-border); border-radius:10px; padding:1rem 1.2rem; }
  .week-box-label { font-size:10px; font-family:var(--mono); letter-spacing:0.1em; text-transform:uppercase; color:var(--text-muted); margin-bottom:6px; }
  .week-box-content { font-size:14px; color:var(--text-secondary); line-height:1.6; }
  .week-keywords { display:flex; flex-wrap:wrap; gap:6px; margin-top:1rem; }
  .keyword { font-size:11px; padding:3px 10px; border-radius:20px; background:rgba(255,255,255,0.05); color:var(--text-secondary); border:1px solid var(--navy-border); font-family:var(--mono); }
  .outcome-bar { margin-top:1.5rem; padding-top:1.5rem; border-top:1px solid var(--navy-border); }
  .outcome-label { font-size:11px; font-family:var(--mono); color:var(--text-muted); text-transform:uppercase; letter-spacing:0.1em; margin-bottom:8px; }
  .outcome-text { font-size:14px; color:var(--text-secondary); line-height:1.7; }
  .outcome-text strong { color:var(--text-primary); font-weight:500; }

  /* ─── BEFORE/AFTER INFOGRAPHIC ─── */
  .infographic-section { padding:5rem 2rem; max-width:900px; margin:0 auto; }
  .ba-grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(260px,1fr)); gap:1.5rem; }
  .ba-item { background:var(--glass-bg); border:1px solid var(--glass-border); backdrop-filter:var(--glass-blur); border-radius:16px; padding:2rem; display:flex; align-items:center; gap:1.5rem; }
  .ba-side { flex:1; text-align:center; }
  .ba-num { display:block; font-family:var(--mono); font-size:2.2rem; font-weight:700; line-height:1; margin-bottom:6px; }
  .ba-num.red { color:#f87171; }
  .ba-num.green { color:#34d399; }
  .ba-label { font-size:12px; color:var(--text-muted); }
  .ba-arrow { font-size:1.5rem; color:var(--text-muted); flex-shrink:0; }

  /* ─── SCHEDULE (GANTT) ─── */
  .schedule-section { padding:5rem 2rem; max-width:900px; margin:0 auto; }
  .gantt { display:flex; flex-direction:column; gap:12px; }
  .gantt-row { display:flex; align-items:center; gap:1rem; }
  .gantt-date { font-family:var(--mono); font-size:12px; color:var(--text-muted); width:72px; flex-shrink:0; }
  .gantt-bar-wrap { flex:1; height:48px; background:rgba(255,255,255,0.03); border-radius:10px; overflow:hidden; border:1px solid var(--navy-border); }
  .gantt-bar { height:100%; border-radius:10px; display:flex; align-items:center; padding:0 16px; width:0%; overflow:hidden; white-space:nowrap; transition:width 0.9s var(--reveal-ease); }
  .gantt-row.visible .gantt-bar { width:100%; }
  .gantt-label { font-size:13px; font-weight:500; color:#fff; }
  .gantt-w1 { background:rgba(59,130,246,0.45); }
  .gantt-w2 { background:rgba(16,185,129,0.45); }
  .gantt-w3 { background:rgba(245,158,11,0.45); }
  .gantt-w4 { background:rgba(139,92,246,0.45); }

  /* ─── TOOLS ─── */
  .tools-section { padding:5rem 2rem; background:var(--navy-mid); border-top:1px solid var(--navy-border); border-bottom:1px solid var(--navy-border); }
  .tools-inner { max-width:900px; margin:0 auto; }
  .tools-grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(160px,1fr)); gap:1rem; margin-top:3rem; }
  .tool-card { background:var(--navy-card); border:1px solid var(--navy-border); border-radius:12px; padding:1.5rem 1.2rem; text-align:center; transition:border-color 0.2s, transform 0.2s, box-shadow 0.2s; cursor:default; }
  .tool-card:hover { border-color:rgba(59,130,246,0.3); transform:translateY(-2px); box-shadow:0 0 20px var(--tool-glow); }
  .tool-icon { width:44px; height:44px; border-radius:10px; margin:0 auto 0.8rem; display:flex; align-items:center; justify-content:center; font-size:20px; }
  .tool-name { font-size:14px; font-weight:500; color:var(--text-primary); margin-bottom:4px; }
  .tool-desc { font-size:12px; color:var(--text-secondary); }

  /* ─── INSTRUCTOR ─── */
  .instructor-section { padding:5rem 2rem; background:var(--navy-mid); border-top:1px solid var(--navy-border); }
  .instructor-inner { max-width:800px; margin:0 auto; display:grid; grid-template-columns:auto 1fr; gap:3rem; align-items:start; }
  .avatar-circle { width:96px; height:96px; border-radius:50%; background:linear-gradient(135deg,#3B82F6,#8B5CF6); display:flex; align-items:center; justify-content:center; font-size:2rem; font-weight:700; color:#fff; flex-shrink:0; box-shadow:0 0 30px rgba(59,130,246,0.3); }
  .instructor-name { font-family:var(--serif); font-size:1.6rem; font-weight:700; margin-bottom:4px; }
  .instructor-title { font-family:var(--mono); font-size:12px; color:var(--accent); letter-spacing:0.08em; margin-bottom:1rem; }
  .instructor-bio { font-size:0.95rem; color:var(--text-secondary); line-height:1.8; margin-bottom:1rem; }
  .instructor-tags { display:flex; flex-wrap:wrap; gap:8px; }
  .itag { font-size:11px; padding:4px 12px; border-radius:20px; background:rgba(59,130,246,0.1); color:var(--accent); border:1px solid rgba(59,130,246,0.25); font-family:var(--mono); }

  /* ─── TESTIMONIALS ─── */
  .testimonials-section { padding:5rem 2rem; max-width:1000px; margin:0 auto; }
  .testimonials-grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(280px,1fr)); gap:1.5rem; margin-top:3rem; }
  .testimonial-card { background:var(--glass-bg); border:1px solid var(--glass-border); backdrop-filter:var(--glass-blur); border-radius:14px; padding:1.8rem; display:flex; flex-direction:column; gap:1rem; }
  .stars { color:var(--accent3); font-size:16px; letter-spacing:2px; }
  .testimonial-card blockquote { font-size:0.95rem; color:var(--text-secondary); line-height:1.8; font-style:italic; flex:1; }
  .testimonial-card blockquote::before { content:'"'; }
  .testimonial-card blockquote::after  { content:'"'; }
  .testimonial-author { font-family:var(--mono); font-size:11px; color:var(--text-muted); }

  /* ─── BENEFITS ─── */
  .benefits-section { padding:6rem 2rem; max-width:1000px; margin:0 auto; }
  .benefits-grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(260px,1fr)); gap:1.5rem; margin-top:3rem; }
  .benefit-card { background:var(--glass-bg); border:1px solid var(--glass-border); backdrop-filter:var(--glass-blur); border-radius:14px; padding:1.8rem; transition:border-color 0.2s; }
  .benefit-card:hover { border-color:rgba(59,130,246,0.3); }
  .benefit-num { font-family:var(--mono); font-size:2.5rem; font-weight:700; color:rgba(59,130,246,0.2); line-height:1; margin-bottom:0.8rem; }
  .benefit-title { font-size:1rem; font-weight:500; margin-bottom:0.6rem; }
  .benefit-desc { font-size:13px; color:var(--text-secondary); line-height:1.7; }

  /* ─── FAQ ─── */
  .faq-section { padding:5rem 2rem; max-width:800px; margin:0 auto; }
  .faq-list { display:flex; flex-direction:column; gap:8px; margin-top:3rem; }
  .faq-item { background:var(--glass-bg); border:1px solid var(--glass-border); border-radius:12px; overflow:hidden; transition:border-color 0.2s; }
  .faq-item.open { border-color:rgba(59,130,246,0.4); }
  .faq-trigger {
    width:100%; background:none; border:none; color:var(--text-primary);
    padding:1.2rem 1.5rem; display:flex; justify-content:space-between; align-items:center;
    cursor:pointer; font-size:0.95rem; font-family:var(--sans); text-align:left; gap:1rem;
    transition:background 0.2s;
  }
  .faq-item.open .faq-trigger { background:rgba(59,130,246,0.06); }
  .faq-icon { font-size:20px; color:var(--accent); flex-shrink:0; transition:transform 0.3s var(--reveal-ease); line-height:1; }
  .faq-item.open .faq-icon { transform:rotate(45deg); }
  .faq-body { max-height:0; overflow:hidden; transition:max-height 0.4s ease, padding 0.3s ease; padding:0 1.5rem; }
  .faq-item.open .faq-body { max-height:200px; padding:0 1.5rem 1.2rem; }
  .faq-body p { font-size:14px; color:var(--text-secondary); line-height:1.8; }

  /* ─── CTA ─── */
  .cta-section { padding:6rem 2rem; text-align:center; background:var(--navy-mid); border-top:1px solid var(--navy-border); position:relative; overflow:hidden; }
  .cta-orb { position:absolute; width:400px; height:400px; border-radius:50%; filter:blur(80px); background:var(--orb-blue); top:-200px; left:50%; transform:translateX(-50%); pointer-events:none; opacity:0.4; }
  .cta-inner { position:relative; z-index:1; }
  .cta-title { font-family:var(--serif); font-size:clamp(1.6rem,3vw,2.4rem); font-weight:700; margin-bottom:1rem; }
  .cta-sub { font-size:1rem; color:var(--text-secondary); margin-bottom:2.5rem; }
  .cta-info { display:inline-flex; flex-direction:column; gap:6px; background:var(--glass-bg); border:1px solid var(--glass-border); backdrop-filter:var(--glass-blur); border-radius:12px; padding:1.5rem 2.5rem; text-align:left; transition:border-color 0.2s; }
  .cta-info:hover { border-color:var(--accent); }
  .cta-info-row { display:flex; gap:1rem; align-items:baseline; }
  .cta-info-key { font-family:var(--mono); font-size:11px; color:var(--text-muted); width:60px; flex-shrink:0; }
  .cta-info-val { font-size:14px; color:var(--text-secondary); }
  .cta-info-val a { color:var(--accent); text-decoration:none; }
  .cta-info-val a:hover { text-decoration:underline; }

  /* ─── FOOTER ─── */
  footer { padding:2rem 3rem; border-top:1px solid var(--navy-border); display:flex; align-items:center; justify-content:space-between; font-size:12px; color:var(--text-muted); font-family:var(--mono); flex-wrap:wrap; gap:1rem; }

  /* ─── RESPONSIVE ─── */
  @media (max-width:700px) {
    nav { padding:1rem 1.5rem; }
    .timeline-line, .timeline-line-fill { left:20px; }
    .week-card { grid-template-columns:40px 1fr; gap:1rem; }
    .week-dot { width:40px; height:40px; font-size:11px; }
    .week-content { padding:1.5rem; }
    .week-grid { grid-template-columns:1fr; }
    .instructor-inner { grid-template-columns:1fr; }
    .ba-item { flex-direction:column; text-align:center; }
  }
</style>
</head>
<body>

<div id="scroll-progress"></div>
<div id="cursor-dot"></div>
<div id="cursor-ring"></div>

<!-- NAV -->
<nav>
  <div class="nav-logo">JBRI × AI SEMINAR 2026</div>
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
    4주, 매주 금요일 아침 1시간.<br>
    현장에서 바로 쓰는 AI 실무 역량을 집중 트레이닝합니다.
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
  <div class="hero-scroll">
    <span>scroll</span>
    <div class="hero-scroll-arrow"></div>
  </div>
</section>

<!-- AGENT3-INFOGRAPHIC -->

<!-- AGENT3-STORY -->

<div class="divider"></div>

<!-- AGENT2 -->

<div class="divider"></div>

<!-- AGENT3-SCHEDULE -->

<div class="divider"></div>

<!-- AGENT4 -->

<!-- AGENT5 -->

<script>
// ─── SCROLL PROGRESS ───
window.addEventListener('scroll', () => {
  const scrollTop = window.scrollY;
  const docH = document.documentElement.scrollHeight - window.innerHeight;
  document.getElementById('scroll-progress').style.width = (scrollTop / docH * 100) + '%';
}, { passive: true });

// ─── CUSTOM CURSOR ───
const cursorDot  = document.getElementById('cursor-dot');
const cursorRing = document.getElementById('cursor-ring');
document.addEventListener('mousemove', (e) => {
  cursorDot.style.left  = e.clientX + 'px';
  cursorDot.style.top   = e.clientY + 'px';
  cursorRing.style.left = e.clientX + 'px';
  cursorRing.style.top  = e.clientY + 'px';
});
document.querySelectorAll('a,button,.tool-card,.week-content').forEach(el => {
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

// ─── INTERSECTION OBSERVER (shared) ───
function initReveal() {
  const obs = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) entry.target.classList.add('visible');
    });
  }, { threshold: 0.12 });
  document.querySelectorAll('.reveal,.reveal-left,.reveal-right,.reveal-scale')
    .forEach(el => obs.observe(el));
}

// ─── TIMELINE LINE DRAW ───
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

// ─── WEEK DOT PULSE on entry ───
function initWeekDotPulse() {
  const obs = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        const dot = entry.target.querySelector('.week-dot');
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

// ─── COUNTER ANIMATION ───
function animateCounter(el) {
  const target = parseFloat(el.dataset.target);
  const duration = 1200;
  const start = performance.now();
  const update = (now) => {
    const t = Math.min((now - start) / duration, 1);
    const eased = 1 - Math.pow(1 - t, 3);
    el.textContent = Math.round(target * eased);
    if (t < 1) requestAnimationFrame(update);
  };
  requestAnimationFrame(update);
}
function initCounters() {
  const obs = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting && !entry.target.dataset.done) {
        entry.target.dataset.done = '1';
        animateCounter(entry.target);
      }
    });
  }, { threshold: 0.5 });
  document.querySelectorAll('.counter-num').forEach(el => obs.observe(el));
}

// ─── GANTT BAR REVEAL ───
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

// ─── FAQ TOGGLE ───
function toggleFaq(btn) {
  const item = btn.closest('.faq-item');
  const isOpen = item.classList.contains('open');
  document.querySelectorAll('.faq-item.open').forEach(el => el.classList.remove('open'));
  if (!isOpen) item.classList.add('open');
}

// ─── INIT ALL ───
document.addEventListener('DOMContentLoaded', () => {
  initReveal();
  initTimelineLine();
  initWeekDotPulse();
  initCounters();
  initGantt();
});
</script>
</body>
</html>
```

- [ ] **Step 2: 브라우저 검증**

```bash
open index-skeleton.html
```

확인 항목:
- Hero 배경이 순수 검정(`#000`)이고 파랑·보라·핑크 오브가 보임
- "AI로 다시 설계합니다" 텍스트에 그라디언트 애니메이션 적용
- 스크롤 시 상단 진행 바가 채워짐
- 마우스 이동 시 커스텀 커서 점과 링 표시
- placeholder 주석 6개 모두 소스에 존재

- [ ] **Step 3: Commit**

```bash
git add index-skeleton.html
git commit -m "feat: Task1 — CSS system + Hero + Nav skeleton with all placeholders"
```

---

## Task 2: 커리큘럼 타임라인 (Agent 2)

**Files:**
- Create: `section-curriculum.html`

**이 태스크는 Task 1 완료 후 Task 3, 4와 동시에 실행 가능.**

- [ ] **Step 1: `section-curriculum.html` 생성**

이 파일의 내용은 `<!-- AGENT2 -->` 위치에 그대로 삽입된다. `<section>` 태그부터 시작한다.

```html
<section class="overview-section">
  <div class="section-header reveal">
    <p class="section-eyebrow eyebrow-amber">4-Week Curriculum</p>
    <h2 class="section-title">커리큘럼 상세 안내</h2>
  </div>

  <div class="timeline">
    <div class="timeline-line"><div class="timeline-line-fill"></div></div>

    <!-- WEEK 1 -->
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

    <!-- WEEK 2 -->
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
          <div class="outcome-text">반복적인 문서 작성 업무에서 해방되어 <strong>연구의 본질적 가치 창출</strong>에 더 많은 시간을 투자할 수 있습니다. 정책 보고서, 의회 브리핑, 연구 요약문 등 <strong>다양한 문서 유형에 즉시 적용</strong> 가능합니다.</div>
        </div>
      </div>
    </div>

    <!-- WEEK 3 -->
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
            <div class="week-box-content">복잡한 통계·정책 데이터를 AI를 활용해 빠르게 분석하고, 차트·인포그래픽으로 시각화하는 방법을 실습합니다. 의사결정자를 설득하는 데이터 스토리텔링 기법도 다룹니다.</div>
          </div>
          <div class="week-box reveal stagger-2">
            <div class="week-box-label">왜 필요한가요</div>
            <div class="week-box-content">아무리 좋은 연구도 '보여지지 않으면' 영향력이 없습니다. 정책 결정자와 시민을 설득하려면 데이터를 직관적으로 전달하는 시각화 역량이 필수입니다.</div>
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
          <div class="outcome-text">연구 결과를 <strong>시각적 내러티브로 전환</strong>하여 정책 수용도를 높입니다. 디자인 전문가 없이도 <strong>수준 높은 인포그래픽과 데이터 대시보드</strong>를 직접 제작할 수 있게 됩니다.</div>
        </div>
      </div>
    </div>

    <!-- WEEK 4 -->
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
          <div class="outcome-text">4주 세미나를 마무리하며 <strong>연구원 전체의 AI 플레이북</strong>이 완성됩니다. 개인의 AI 실력을 넘어, 조직 단위의 <strong>지식 자산 관리 체계</strong>를 구축하는 첫 걸음이 됩니다.</div>
        </div>
      </div>
    </div>

  </div>
</section>
```

- [ ] **Step 2: Commit**

```bash
git add section-curriculum.html
git commit -m "feat: Task2 — curriculum timeline section with scroll-drawn line"
```

---

## Task 3: Before/After 인포그래픽 + Story + 일정 시각화 (Agent 3)

**Files:**
- Create: `section-infographic.html`
- Create: `section-story.html`
- Create: `section-schedule.html`

**Task 1 완료 후 Task 2, 4와 병렬 실행 가능.**

- [ ] **Step 1: `section-infographic.html` 생성**

```html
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

- [ ] **Step 2: `section-story.html` 생성**

```html
<section class="story-section">
  <p class="story-eyebrow reveal">왜 지금인가</p>
  <h2 class="story-title reveal">
    리서치와 정책 개발의 판도가<br>빠르게 바뀌고 있습니다
  </h2>
  <p class="story-body reveal">
    ChatGPT, Claude, Gemini — AI 도구는 넘쳐납니다. 하지만 <strong>"어떻게 연구 업무에 실질적으로 녹여낼 것인가"</strong>는 여전히 물음표로 남아있습니다.<br><br>
    단순한 AI 도입이 아니라, 연구진이 <strong>딥리서치를 단 몇 분 안에</strong> 완성하고, <strong>보고서 초안을 자동으로</strong> 생성하며, <strong>데이터를 설득력 있는 시각자료</strong>로 변환하는 것 — 이것이 이 세미나가 목표하는 실질적 변화입니다.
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
```

- [ ] **Step 3: `section-schedule.html` 생성**

```html
<section class="schedule-section">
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

- [ ] **Step 4: Commit**

```bash
git add section-infographic.html section-story.html section-schedule.html
git commit -m "feat: Task3 — before/after infographic, story, gantt schedule sections"
```

---

## Task 4: AI Tools + 강사 프로필 + 수강 후기 (Agent 4)

**Files:**
- Create: `section-trust.html`

**Task 1 완료 후 Task 2, 3과 병렬 실행 가능.**

- [ ] **Step 1: `section-trust.html` 생성**

```html
<!-- AI TOOLS -->
<section class="tools-section">
  <div class="tools-inner">
    <div class="section-header reveal">
      <p class="section-eyebrow eyebrow-blue">AI Tools</p>
      <h2 class="section-title">세미나에서 직접 다루는 AI 도구</h2>
    </div>
    <div class="tools-grid">
      <div class="tool-card reveal stagger-1">
        <div class="tool-icon" style="background:rgba(16,163,127,0.15);">🤖</div>
        <div class="tool-name">ChatGPT</div>
        <div class="tool-desc">범용 AI 작업 및 초안 생성</div>
      </div>
      <div class="tool-card reveal stagger-2">
        <div class="tool-icon" style="background:rgba(210,150,100,0.15);">🧠</div>
        <div class="tool-name">Claude</div>
        <div class="tool-desc">장문 문서 분석·작성</div>
      </div>
      <div class="tool-card reveal stagger-3">
        <div class="tool-icon" style="background:rgba(66,133,244,0.15);">💎</div>
        <div class="tool-name">Gemini</div>
        <div class="tool-desc">구글 생태계 AI 통합</div>
      </div>
      <div class="tool-card reveal stagger-4">
        <div class="tool-icon" style="background:rgba(100,149,237,0.15);">🔍</div>
        <div class="tool-name">Perplexity</div>
        <div class="tool-desc">AI 딥리서치 &amp; 검색</div>
      </div>
      <div class="tool-card reveal stagger-5">
        <div class="tool-icon" style="background:rgba(139,92,246,0.15);">📓</div>
        <div class="tool-name">NotebookLM</div>
        <div class="tool-desc">지식 관리 &amp; RAG 시스템</div>
      </div>
    </div>
  </div>
</section>

<!-- INSTRUCTOR PROFILE -->
<section class="instructor-section">
  <div class="section-header reveal" style="text-align:center;margin-bottom:3rem;">
    <p class="section-eyebrow eyebrow-purple">Instructor</p>
    <h2 class="section-title">강사 소개</h2>
  </div>
  <div class="instructor-inner">
    <div class="avatar-circle reveal-left">이</div>
    <div class="reveal-right">
      <div class="instructor-name">이종찬</div>
      <div class="instructor-title">넥스트코웍 (NEXT COWORK) 대표</div>
      <p class="instructor-bio">AI 실무 전략 전문가. 공공·연구기관 대상 AI 도입 컨설팅 다수 수행. 연구자들이 AI를 실제 업무에 녹여낼 수 있도록 돕는 것을 미션으로 삼고 있습니다.</p>
      <div class="instructor-tags">
        <span class="itag">AI 컨설팅</span>
        <span class="itag">공공기관 전문</span>
        <span class="itag">실무 전략</span>
        <span class="itag">강의 이력 10년+</span>
      </div>
    </div>
  </div>
</section>

<!-- TESTIMONIALS -->
<section class="testimonials-section">
  <div class="section-header reveal">
    <p class="section-eyebrow eyebrow-amber">Reviews</p>
    <h2 class="section-title">수강 후기</h2>
  </div>
  <div class="testimonials-grid">
    <div class="testimonial-card reveal-scale stagger-1">
      <div class="stars">★★★★★</div>
      <blockquote>바로 다음 날 업무에 적용했습니다. 딥리서치 시간이 절반으로 줄었어요.</blockquote>
      <div class="testimonial-author">— 전북연구원 선임연구원</div>
    </div>
    <div class="testimonial-card reveal-scale stagger-2">
      <div class="stars">★★★★★</div>
      <blockquote>ChatGPT 쓴다고 생각했는데, 이게 진짜 활용이구나 싶었습니다.</blockquote>
      <div class="testimonial-author">— 정책연구부 연구원</div>
    </div>
    <div class="testimonial-card reveal-scale stagger-3">
      <div class="stars">★★★★★</div>
      <blockquote>보고서 초안이 이렇게 빨리 나오다니. 처음엔 믿기지 않았어요.</blockquote>
      <div class="testimonial-author">— 경제분석팀 연구위원</div>
    </div>
  </div>
</section>
```

- [ ] **Step 2: Commit**

```bash
git add section-trust.html
git commit -m "feat: Task4 — tools, instructor profile, testimonials sections"
```

---

## Task 5: FAQ + Benefits + CTA + Footer + 최종 통합 (Agent 5)

**Files:**
- Read: `index-skeleton.html`, `section-curriculum.html`, `section-infographic.html`, `section-story.html`, `section-schedule.html`, `section-trust.html`
- Create: `index.html`

**Task 2, 3, 4 모두 완료 후 실행.**

- [ ] **Step 1: 모든 스니펫 파일 읽기**

`index-skeleton.html`, `section-curriculum.html`, `section-infographic.html`, `section-story.html`, `section-schedule.html`, `section-trust.html` 6개 파일을 모두 읽는다.

- [ ] **Step 2: `section-agent5.html` 생성**

아래 HTML을 `section-agent5.html` 파일로 저장한다. (조립 스크립트가 이 파일을 `<!-- AGENT5 -->` 위치에 삽입한다.)

```html
<!-- BENEFITS -->
<section class="benefits-section">
  <div class="section-header reveal">
    <p class="section-eyebrow eyebrow-green">Expected Impact</p>
    <h2 class="section-title">4주 후 달라지는 것들</h2>
  </div>
  <div class="benefits-grid">
    <div class="benefit-card reveal-scale stagger-1">
      <div class="benefit-num">01</div>
      <div class="benefit-title">연구 속도의 비약적 향상</div>
      <div class="benefit-desc">딥리서치, 초안 작성, 데이터 분석에 AI를 활용해 단순 반복 업무 시간을 대폭 줄이고, 연구의 핵심에 집중하는 환경이 만들어집니다.</div>
    </div>
    <div class="benefit-card reveal-scale stagger-2">
      <div class="benefit-num">02</div>
      <div class="benefit-title">보고서 품질의 일관성 확보</div>
      <div class="benefit-desc">AI 기반 구조화 도구로 논리적 흐름이 잡힌 보고서를 안정적으로 생산합니다. 개인차 없는 높은 품질의 산출물이 가능해집니다.</div>
    </div>
    <div class="benefit-card reveal-scale stagger-3">
      <div class="benefit-num">03</div>
      <div class="benefit-title">정책 커뮤니케이션 강화</div>
      <div class="benefit-desc">데이터를 설득력 있는 시각자료로 변환하는 역량이 생깁니다. 의사결정자와의 커뮤니케이션에서 연구의 영향력이 커집니다.</div>
    </div>
    <div class="benefit-card reveal-scale stagger-4">
      <div class="benefit-num">04</div>
      <div class="benefit-title">조직 지식 자산 구조화</div>
      <div class="benefit-desc">수년간 축적된 연구원의 보고서와 자료들이 즉시 검색·활용 가능한 지식 베이스로 재탄생합니다. 신규 연구자의 온보딩도 빨라집니다.</div>
    </div>
    <div class="benefit-card reveal-scale stagger-5">
      <div class="benefit-num">05</div>
      <div class="benefit-title">AI 플레이북 수령</div>
      <div class="benefit-desc">세미나 종료 후 강의자료 PDF를 전달드립니다. 연구원 맞춤형 AI 활용 가이드로, 세미나 이후에도 지속적인 성장의 기반이 됩니다.</div>
    </div>
    <div class="benefit-card reveal-scale" style="transition-delay:0.6s">
      <div class="benefit-num">06</div>
      <div class="benefit-title">즉시 적용 가능한 실무 역량</div>
      <div class="benefit-desc">이론이 아닌 실습 중심 커리큘럼으로, 세미나 다음 날부터 실제 업무에 AI를 투입할 수 있는 근육이 만들어집니다.</div>
    </div>
  </div>
</section>

<!-- FAQ -->
<section class="faq-section">
  <div class="section-header reveal">
    <p class="section-eyebrow eyebrow-blue">FAQ</p>
    <h2 class="section-title">자주 묻는 질문</h2>
  </div>
  <div class="faq-list">
    <div class="faq-item reveal stagger-1">
      <button class="faq-trigger" onclick="toggleFaq(this)">
        <span>노트북 필수 지참인가요?</span>
        <span class="faq-icon">+</span>
      </button>
      <div class="faq-body">
        <p>네, 실습 중심 세미나이므로 노트북 지참을 권장합니다. 스마트폰이나 태블릿으로도 일부 실습 가능하나, 노트북이 최적입니다.</p>
      </div>
    </div>
    <div class="faq-item reveal stagger-2">
      <button class="faq-trigger" onclick="toggleFaq(this)">
        <span>AI 경험이 없어도 참여 가능한가요?</span>
        <span class="faq-icon">+</span>
      </button>
      <div class="faq-body">
        <p>네, 1주차가 AI 리터러시 기초부터 시작합니다. 사전 지식 없이 참여 가능하며, 현업 연구자라면 누구나 빠르게 따라올 수 있도록 설계되었습니다.</p>
      </div>
    </div>
    <div class="faq-item reveal stagger-3">
      <button class="faq-trigger" onclick="toggleFaq(this)">
        <span>강의자료는 제공되나요?</span>
        <span class="faq-icon">+</span>
      </button>
      <div class="faq-body">
        <p>네, 세미나 종료 후 강의자료 PDF 및 실습 가이드를 전달드립니다. 이후에도 업무에 지속 참고할 수 있는 AI 플레이북 형태로 제공됩니다.</p>
      </div>
    </div>
    <div class="faq-item reveal stagger-4">
      <button class="faq-trigger" onclick="toggleFaq(this)">
        <span>4주 중 일부 세션만 참여해도 되나요?</span>
        <span class="faq-icon">+</span>
      </button>
      <div class="faq-body">
        <p>각 주차가 독립적으로 구성되어 있어 부분 참여도 가능합니다. 다만 4주 완주 시 연계 학습 효과가 가장 높습니다.</p>
      </div>
    </div>
    <div class="faq-item reveal stagger-5">
      <button class="faq-trigger" onclick="toggleFaq(this)">
        <span>세미나 후 개별 컨설팅도 가능한가요?</span>
        <span class="faq-icon">+</span>
      </button>
      <div class="faq-body">
        <p>네, 연구원 및 팀 단위 맞춤 AI 도입 컨설팅도 진행합니다. 강사 이메일(ceo@nextcw.com)로 문의해주세요.</p>
      </div>
    </div>
  </div>
</section>

<!-- CTA -->
<section class="cta-section">
  <div class="cta-orb"></div>
  <div class="cta-inner">
    <h2 class="cta-title reveal">AI와 함께,<br>더 좋은 연구를 더 빠르게</h2>
    <p class="cta-sub reveal">4주간의 여정이 연구원의 일하는 방식을 바꿉니다.</p>
    <div class="cta-info reveal">
      <div class="cta-info-row">
        <span class="cta-info-key">강사</span>
        <span class="cta-info-val">이종찬 대표 | 넥스트코웍 (NEXT COWORK)</span>
      </div>
      <div class="cta-info-row">
        <span class="cta-info-key">연락처</span>
        <span class="cta-info-val"><a href="tel:010-9765-7749">010-9765-7749</a></span>
      </div>
      <div class="cta-info-row">
        <span class="cta-info-key">이메일</span>
        <span class="cta-info-val"><a href="mailto:ceo@nextcw.com">ceo@nextcw.com</a></span>
      </div>
      <div class="cta-info-row">
        <span class="cta-info-key">일정</span>
        <span class="cta-info-val">2026년 5월 매주 금요일 오전 8시–9시</span>
      </div>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <span>© 2026 전북연구원 × 넥스트코웍 AI 세미나</span>
  <span>Powered by ChatGPT · Claude · Gemini · Perplexity · NotebookLM</span>
</footer>
```

- [ ] **Step 3: `index.html` 조립**

`index-skeleton.html` 내용을 읽어서 placeholder를 아래 규칙으로 교체하여 `index.html`로 저장한다:

| Placeholder | 교체할 파일 내용 |
|---|---|
| `<!-- AGENT3-INFOGRAPHIC -->` | `section-infographic.html` 전체 내용 |
| `<!-- AGENT3-STORY -->` | `section-story.html` 전체 내용 |
| `<!-- AGENT2 -->` | `section-curriculum.html` 전체 내용 |
| `<!-- AGENT3-SCHEDULE -->` | `section-schedule.html` 전체 내용 |
| `<!-- AGENT4 -->` | `section-trust.html` 전체 내용 |
| `<!-- AGENT5 -->` | Step 2에서 작성한 Benefits + FAQ + CTA + Footer HTML |

Python으로 조립하는 예시 (`assemble.py`로 저장):

```python
import sys

with open('index-skeleton.html', 'r', encoding='utf-8') as f:
    html = f.read()

replacements = {
    '<!-- AGENT3-INFOGRAPHIC -->': 'section-infographic.html',
    '<!-- AGENT3-STORY -->':       'section-story.html',
    '<!-- AGENT2 -->':             'section-curriculum.html',
    '<!-- AGENT3-SCHEDULE -->':    'section-schedule.html',
    '<!-- AGENT4 -->':             'section-trust.html',
    '<!-- AGENT5 -->':             'section-agent5.html',
}
for placeholder, filepath in replacements.items():
    with open(filepath, 'r', encoding='utf-8') as f:
        content = f.read()
    if placeholder not in html:
        print(f"ERROR: {placeholder} not found in skeleton", file=sys.stderr)
        sys.exit(1)
    html = html.replace(placeholder, content)

with open('index.html', 'w', encoding='utf-8') as f:
    f.write(html)
print("index.html assembled successfully")
```

스크립트 실행:
```bash
python3 assemble.py
```
Expected output: `index.html assembled successfully`

- [ ] **Step 4: placeholder 잔재 확인**

```bash
grep -n "<!-- AGENT" index.html
```
Expected output: (아무 것도 출력되지 않아야 함)

- [ ] **Step 5: 브라우저 검증**

```bash
open index.html
```

체크리스트:
- [ ] 스크롤 진행 바가 페이지 상단에 고정되어 스크롤에 따라 채워짐
- [ ] Hero: 검정 배경 + 오브 3개 부유 애니메이션 + 그라디언트 텍스트
- [ ] 마우스 커서 dot + ring 표시 (데스크탑)
- [ ] Before/After 섹션에서 숫자 카운터가 0에서 목표값으로 애니메이션
- [ ] 커리큘럼 타임라인: 스크롤 시 세로 선이 그려지고 week-card 순차 등장
- [ ] 일정 간트 차트: 스크롤 진입 시 바가 왼쪽 → 오른쪽으로 확장
- [ ] 강사 프로필: 아바타와 정보가 좌우에서 동시 슬라이드 인
- [ ] 수강 후기 카드 3개 스케일 인 등장
- [ ] FAQ: 질문 클릭 시 답변 패널 슬라이드 열림/닫힘, 아이콘 회전
- [ ] 700px 이하에서 레이아웃 깨짐 없음 (브라우저 개발자도구 → 모바일 시뮬레이션)

- [ ] **Step 6: assemble.py 삭제 후 최종 Commit**

```bash
rm assemble.py
git add index.html section-agent5.html
git commit -m "feat: Task5 — final index.html assembled (FAQ + Benefits + CTA + all sections)"
```

---

## 완료 기준 체크리스트

- [ ] `index.html` 단일 파일로 동작
- [ ] 외부 JS 라이브러리 없음 (Google Fonts CDN만 허용)
- [ ] 스크롤 진행 바 작동
- [ ] 커스텀 커서 작동 (데스크탑), 모바일 비활성화
- [ ] 모든 `.reveal` 요소 IntersectionObserver 정상 작동
- [ ] 타임라인 선 스크롤 드로우 작동
- [ ] Before/After 카운터 애니메이션 작동
- [ ] 간트 바 확장 애니메이션 작동
- [ ] FAQ 아코디언 열기/닫기 작동
- [ ] 700px 이하 모바일 레이아웃 정상
- [ ] 신규 5개 섹션 (Before/After, 일정, 강사, 후기, FAQ) 모두 포함
